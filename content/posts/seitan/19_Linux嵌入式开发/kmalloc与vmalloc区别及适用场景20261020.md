+++
title = 'kmalloc与vmalloc区别及适用场景'
date = 2026-10-20T00:00:00+08:00
draft = false
categories = ['嵌入式']
tags = ['Linux', '内核', '内存管理', 'kmalloc', 'vmalloc']
+++

# kmalloc与vmalloc区别及适用场景

## 题目

围绕内核动态内存分配的系列问题：kmalloc 和 vmalloc 有什么区别？各自适合什么场景？为什么 DMA 一般要求用 kmalloc 分配的内存而不用 vmalloc？它们底层分别经过哪些分配器？

## 考察点

对内核内存分层供给链的理解：物理连续性从哪来、vmalloc 的页表映射代价、GFP 标志与调用上下文的约束，以及能否把接口选择落实到 DMA、大缓冲等真实场景。

## 回答要点

### 1. 一句话区分与总对比

- **kmalloc**：k = **k**ernel（内核），即 kernel memory allocation，内核态内存分配的默认入口。从 slab/slub 分配器拿内存，返回的虚拟地址和物理地址**都连续**，速度快，适合小块（几字节到几 MB）；
- **vmalloc**：v = **v**irtual（虚拟），即 virtual memory allocation——名字本身就点明了它的做法：用**虚拟地址的连续**替代物理连续。从伙伴系统逐页要物理页，再修改页表把它们拼成一段**虚拟连续、物理不连续**的区域，适合大块缓冲（几 MB 以上），代价是页表开销和 TLB 压力。

两个名字连起来读正好是一对：kmalloc 强调"给内核用的物理连续内存"，vmalloc 强调"虚拟连续就够、物理可以散"。

| 维度 | kmalloc | vmalloc |
|---|---|---|
| 物理连续 | 连续 | 不连续 |
| 虚拟连续 | 连续 | 连续 |
| 大小上限 | 常用上限约 4 MB（`KMALLOC_MAX_SIZE`），再大就不合适 | 受 `VMALLOC_START~VMALLOC_END` 区间限制（x86_64 约 32 TB），可到几百 MB |
| 底层分配器 | kmalloc-xx 专用 cache → slub → 伙伴系统 | 逐页 `alloc_page`（伙伴系统）+ 页表映射 |
| 所在虚拟区域 | 直接映射区（`PAGE_OFFSET` 起） | vmalloc 区（与 `ioremap` 共用区间） |
| 地址转换 | `virt_to_phys()` 直接线性换算 | 不能用 `virt_to_phys()`，需逐页 `vmalloc_to_page()` |
| 性能 | 快：slub per-CPU 快路径，访问无额外 TLB 压力 | 慢：建页表一次开销 + 每次访问跨页可能 TLB miss |
| 能否用于 DMA | 可以（物理连续，设备看得懂） | 一般不行（设备只认物理连续地址，除非有 IOMMU/SMMU） |
| 典型场景 | 驱动小缓冲、描述符、skb 结构 | 帧缓冲、视频缓冲、内核模块镜像、大数据表 |

### 2. kmalloc：slub 的前端，快在"物理连续 + 专用 cache"

kmalloc 按**2 的幂对齐的 size 档位**从一组预建的 slab cache（`kmalloc-8/16/32/.../8k`）里取对象，per-CPU freelist 命中时几条指令就完成分配（详见[伙伴系统与slab分配器原理](../19_Linux嵌入式开发/伙伴系统与slab分配器原理20261020.md)）。

返回地址位于内核**直接映射区**：虚拟地址 = 物理地址 + `PAGE_OFFSET`，所以 `virt_to_phys()` 只是做一次减法——这也正是它能交给 DMA 的原因：连续且换算 trivial。

第二个必须讲清的维度是 **GFP 标志**，它决定了"这次分配能不能睡"：

| 标志 | 行为 | 允许的上下文 |
|---|---|---|
| `GFP_KERNEL` | 内存不足时可能回收、换页，**会睡眠** | 仅进程上下文 |
| `GFP_ATOMIC` | 不睡，从预留内存里硬挤，可能失败 | 中断、软中断、持自旋锁时 |
| `GFP_DMA` | 限定从 ISA 可寻址的 16 MB 以下分配 | 老式 DMA 设备用 |

```c
char *buf = kmalloc(SZ_4K, GFP_KERNEL);    // 进程上下文：可睡眠，尽量满足
char *irq_buf = kmalloc(128, GFP_ATOMIC);  // 中断上下文：不睡眠，必须检查 NULL
if (!irq_buf)
    return -ENOMEM;
```

在中断处理函数里写 `GFP_KERNEL` 是经典错误：分配路径睡眠，而中断上下文不允许睡眠。

### 3. vmalloc：用页表"拼"出来的连续

vmalloc 的做法：向伙伴系统逐页申请（每页物理上可能相距很远），再在 `VMALLOC_START~VMALLOC_END` 区间找一段空闲虚拟地址，逐页改页表映射上去。结果是**虚拟连续、物理离散**。

代价有两个：

1. **分配时**：建立页表、逐页 flush TLB，比 kmalloc 慢一个量级；
2. **运行时**：地址跨页边界时 TLB miss 概率更高，对性能敏感的热路径不建议用。

收益也明确：**不要求物理连续，就绕开了伙伴系统的外碎片问题**——系统跑久了以后想找 8 MB 物理连续内存可能失败，但找 2048 个离散页几乎总能成功。所以大缓冲（帧缓冲、图像 buffer、几 MB 的表）首选 vmalloc。

```c
/* 内核模块里对比两种分配（dmesg 查看输出） */
#include <linux/module.h>
#include <linux/slab.h>
#include <linux/vmalloc.h>
#include <linux/io.h>

static int __init alloc_demo_init(void)
{
    char *kbuf, *vbuf;

    kbuf = kmalloc(4096, GFP_KERNEL);
    if (kbuf) {
        pr_info("kmalloc: va=%px pa=%llx\n",
                kbuf, (unsigned long long)virt_to_phys(kbuf));
        kfree(kbuf);
    }

    vbuf = vmalloc(SZ_1M);
    if (vbuf) {
        struct page *pg = vmalloc_to_page(vbuf);   /* 只能逐页转 */
        pr_info("vmalloc: va=%px, first page=%p\n", vbuf, pg);
        vfree(vbuf);
    }
    return 0;
}

static void __exit alloc_demo_exit(void) {}
module_init(alloc_demo_init);
module_exit(alloc_demo_exit);
MODULE_LICENSE("GPL");
```

对 vmalloc 地址调 `virt_to_phys()` 不会报错，但会按直接映射区公式算出一个**错误**的物理地址——这是比"崩溃"更难查的坑。

### 4. 底层链路：两条路最终都落到伙伴系统

```
kmalloc(size, gfp)                  vmalloc(size)
      │                                   │
      ▼                                   ▼
kmalloc-xxx cache（slub）          逐页 alloc_page()
      │ 命中 per-CPU freelist              │
      │ 未命中 → 从伙伴系统补整页           ▼
      ▼                              在 VMALLOC 区间找空洞
伙伴系统（buddy，2^order 页）  ──►   逐页建立页表映射
                                        │
                                        ▼
                                  物理离散、虚拟连续
```

所以说"kmalloc 快、vmalloc 慢"只是表象，本质差别是：**kmalloc 要的物理连续性由 slub 提前备好，vmalloc 用页表映射换掉了物理连续性这个稀缺条件**。

### 5. 场景选型清单

| 需求 | 选择 | 原因 |
|---|---|---|
| 驱动里几十字节~几 KB 的小对象 | `kmalloc` | slub 快路径，开销最小 |
| DMA 缓冲（无 IOMMU 的设备） | `kmalloc` 或 `dma_alloc_coherent` | 设备需要物理连续地址 |
| 几 MB 以上的大缓冲 | `vmalloc` | 避开物理连续要求，绕开外碎片 |
| 进程上下文拿不到也要试 | `kvmalloc` | 先试 kmalloc，失败降级 vmalloc |
| 中断上下文里分配 | `kmalloc(..., GFP_ATOMIC)` | 不允许睡眠 |

`kvmalloc()` 是内核提供的一次封装：小块直接 kmalloc，失败或尺寸大时自动退到 vmalloc——不确定该用哪个时它常常就是正确答案。

### 6. 与用户态 malloc 的关系

用户态 `malloc` 由 glibc 在用户空间实现（brk/mmap），永远只给虚拟地址，物理映射由内核缺页时按需补上；内核里没有这层库，kmalloc/vmalloc 就是内核开发者手边的"malloc"。三者一句对比：**malloc 给的连续是纯虚拟的、连物理页都可以暂缓分配；kmalloc 给的是虚实都连续；vmalloc 给的是虚拟连续、物理凑合**。

## 扩展问题

- slub 的 per-CPU 快路径与 slab 着色 → 详见[伙伴系统与slab分配器原理](../19_Linux嵌入式开发/伙伴系统与slab分配器原理20261020.md)
- DMA 场景下为什么更推荐 `dma_alloc_coherent` → 详见《Linux中断与DMA机制》《ARM多核cache一致性保证与问题分析》
- 虚拟地址空间各区布局（直接映射区、vmalloc 区在哪）→ 详见《64位系统虚拟地址空间布局》
- 用户态 malloc 与 brk/mmap 的分工 → 详见《malloc与new的区别及动态内存管理》
