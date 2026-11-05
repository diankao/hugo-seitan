+++
title = '线程状态模型对比：FreeRTOS、OS教材与Java'
date = 2026-10-19T00:00:00+08:00
draft = false
categories = ['嵌入式']
tags = ['FreeRTOS', '线程状态', '进程状态', 'Java线程', '操作系统']
+++

# 线程状态模型对比：FreeRTOS、OS教材与Java

## 题目

FreeRTOS 的任务只有 4 个状态，操作系统教材里进程有 5 个状态，Java 的 Thread 却定义了 6 个状态。为什么状态数不一样？三套模型之间是什么关系？

## 考察点

对进程/线程状态模型的理解深度：能否跳出"背状态图"，从"状态模型服务于哪个观察者、他要据此做什么决定"的角度解释各系统的切分差异。

## 回答要点

### 1. 三套模型是同一副骨架的不同切法

不管哪个系统，一个执行流的本质处境只有三种，加上生死边界：

1. **正在 CPU 上跑**
2. **能跑，但在排队等 CPU**
3. **跑不了，在等某个条件**（时间到、事件来、被人叫）
4. （生的边界）**创建了还没开始** / （死的边界）**结束了**

三套模型全是这副骨架的不同切法：

| 本质处境 | FreeRTOS（4 态） | OS 教材（5 态） | Java（6 态） |
|---|---|---|---|
| 创建了没开始 | （无） | New | NEW |
| 等 CPU | Ready | Ready | RUNNABLE（合并） |
| 正在 CPU 上 | Running | Running | RUNNABLE（合并） |
| 等时间/事件，能自动醒 | Blocked | Blocked | TIMED_WAITING、BLOCKED |
| 无限期等待，必须有人叫 | Suspended | （并入 Blocked） | WAITING |
| 已结束 | （删除，不画） | Terminated | TERMINATED |

核心结论：**状态从来不是客观物理，是按观察者需求做的分类**。切割的依据是——这套状态是给谁看的、他要据此做什么决定。状态数的差异不代表谁更先进，只代表每个系统在它自己的观察者需要做决定的那条线上切了一刀。

### 2. FreeRTOS 只给 4 态：唯一的观察者是调度器，它只关心"能不能跑"

FreeRTOS 里状态的本质就是**任务控制块挂在哪条链表上**（就绪链表、延时链表、挂起链表）。调度器选人时只看就绪链表，完全不关心任务为什么不能跑，所以等待类只按**唤醒机制**分两种：

- **Blocked（阻塞态）**：能自己醒——`osDelay` 到点、队列数据来了，内核自动把你挂回就绪链表
- **Suspended（挂起态）**：必须手动叫醒——`vTaskSuspend` 冻住你，tick 叫不醒，只有 `vTaskResume` 能救

```c
void vTaskWork(void *arg)
{
    for (;;) {
        do_something();
        vTaskDelay(pdMS_TO_TICKS(100));   // 阻塞态：到点自动回就绪，无需别人插手
    }
}

// 另一个任务里：
vTaskSuspend(xHandle);    // 目标任务进挂起态，tick 叫不醒
vTaskDelay(pdMS_TO_TICKS(1000));
vTaskResume(xHandle);     // 只有 vTaskResume 能把它救回就绪态
```

至于 New/Terminated：`xTaskCreate` 一步到位、建完直接进就绪链表，"新建"短到不构成可观察状态，所以不画；删除同理，`vTaskDelete` 一次调用就回收任务控制块，不作为状态存在。

状态转换图：

```mermaid
stateDiagram-v2
    [*] --> 就绪: xTaskCreate
    就绪 --> 运行: 调度器选中（最高优先级）
    运行 --> 就绪: 被更高优先级抢占
    运行 --> 阻塞: osDelay / 等队列 / 等信号量
    阻塞 --> 就绪: 超时到 / 事件到来
    运行 --> 挂起: vTaskSuspend
    就绪 --> 挂起: vTaskSuspend
    阻塞 --> 挂起: vTaskSuspend
    挂起 --> 就绪: vTaskResume
```

阻塞进的是延时链表，按唤醒时刻升序排列，tick 中断里逐个检查到点任务。

### 3. OS 教材给 5 态：观察者是"系统资源管理者"，进程的生死本身就是管理对象

- **New 是真实状态**：通用操作系统里进程的诞生要经过准入（资源够不够、要不要放进来），可能排很久的队
- **Terminated 也是真实状态**：进程死了还有后事——退出码要存着等父进程 `wait()` 来收（僵尸进程就是这么来的）
- **等待只给一个 Blocked**：在调度决策层面，"等键盘"和"等磁盘"没有区别——等完了都是去 Ready 排队

```c
// Terminated 之后还有后事：子进程退出，PCB 残留等父进程收尸
pid_t pid = fork();
if (pid == 0) {
    exit(0);            // 进入 Terminated，但 PCB 还在等父进程 wait()
}
// 父进程不调 waitpid()，子进程就是僵尸进程——RTOS 里没有这回事
```

教材还有 7 态模型，把挂起/对换到外存也画进去（就绪挂起、阻塞挂起）——可见状态数本来就是按需增删的。

### 4. Java 给 6 态：观察者是排障的程序员，最需要知道"线程为什么卡住"

Java 把"等待"拆得最细：

| 状态 | 触发条件 |
|---|---|
| BLOCKED | 抢 `synchronized` 锁没抢到 |
| WAITING | 无限期等人叫——`wait()` / `join()` / `park()` |
| TIMED_WAITING | 带超时——`sleep(ms)` / `wait(ms)` / `join(ms)` |

```java
Thread t = new Thread(() -> {
    synchronized (lock) {
        try {
            lock.wait();              // WAITING：无限期等人叫
        } catch (InterruptedException e) {}
    }
});
t.start();
System.out.println(t.getState());     // WAITING（抢锁途中是 BLOCKED，sleep 时是 TIMED_WAITING）
```

`jstack` 一打，死锁、锁饥饿立刻现形——拆细"为什么等"就是为了给排障的人看。

但反过来，Java 把 Running 和 Ready **合并**成了 RUNNABLE——因为 JVM 底下垫着操作系统线程，此刻到底在不在 CPU 上，JVM 既看不见也不该管（那是 OS 调度器的私事）。

### 5. 一句话总结

| 对比 | 细分了什么 | 合并/砍掉了什么 | 原因 |
|---|---|---|---|
| Java 相对 OS | 细分了"为什么等"（WAITING/BLOCKED/TIMED_WAITING） | 合并了"是否在跑"（RUNNABLE） | 程序员要排障；JVM 看不见 CPU |
| FreeRTOS 相对 OS | 只按"谁能叫醒你"二分等待（Blocked/Suspended） | 砍掉生死边界（创建即就绪） | 调度器只关心能不能跑、谁能叫醒 |

**三套模型共享同一副骨架，切分差异只反映各自观察者的决策需求**——FreeRTOS 的调度器只问"能不能跑"，教材的资源管理者要管生死，Java 程序员要问"为什么卡住"。

## 扩展问题

- 教材五态/七态详解、Linux `TASK_*` 状态与僵尸进程 → 详见《进程状态转换与内核对象》
- FreeRTOS 就绪链表与抢占式调度的优先级规则 → 详见《FreeRTOS任务抢占与调度机制》《FreeRTOS优先级设计与调度机制》
- 状态切换时上下文如何保存恢复 → 详见《RTOS任务切换上下文保存与恢复》
- 为什么教材描述与各系统实现对不上 → 详见《教材Unix视角与各系统实现差异》
- Linux CFS 与 Windows 的线程调度对比 → 详见《线程调度机制对比CFS与Windows优先级》
- uCOS 的任务控制块与状态组织 → 详见《uCOS任务控制块与消息队列》
