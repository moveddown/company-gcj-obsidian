
> [!note] 参考资料
>
> ## FreeRTOS 学习资料推荐
>
> ### 官方文字资料
>
> - [FreeRTOS 官方文档](https://www.freertos.org/Documentation/00-Overview)
>   - 适合入门和查 API，重点看 Kernel、API Reference、任务、队列、信号量、事件组、软件定时器等章节。
>   - 最新 API 细节优先以官方文档为准。
>
> - [FreeRTOS Kernel Book](https://github.com/FreeRTOS/FreeRTOS-Kernel-Book)
>   - 官方维护的文字书籍，适合系统学习 FreeRTOS 内核。
>   - 建议重点看任务调度、任务间通信、同步机制、中断配合、内存管理。
>
> - [FreeRTOS-Kernel 官方源码](https://github.com/FreeRTOS/FreeRTOS-Kernel)
>   - 只包含内核源码和 port 层，适合后期读源码。
>   - 推荐阅读顺序：`list.c` -> `tasks.c` -> `queue.c` -> `timers.c` -> `portable/MemMang/heap_4.c`。
>
> - [FreeRTOS 官方完整仓库](https://github.com/FreeRTOS/FreeRTOS)
>   - 包含官方 Demo，适合边学习边运行示例。
>   - 初学建议先从 `FreeRTOS/Demo` 中找接近自己芯片或开发环境的工程。
>
> ### 中文辅助资料
>
> - [野火 FreeRTOS 在线文档](https://doc.embedfire.com/rtos/freertos/zh/latest/zero_to_one/first_sight.html)
>   - 中文讲解较细，适合 STM32 背景入门。
>   - 注意部分内容基于较早版本 FreeRTOS，概念可以参考，具体 API 以官方文档为准。
>
> - [野火 FreeRTOS PDF 资料](https://github.com/Embedfire-freertos/ebf_freertos_tutorial_pdf)
>   - 适合离线阅读，内容偏工程实践。
>
> ### 开源示例项目
>
> - [FreeRTOS Lab Project Tutorials](https://github.com/FreeRTOS/Lab-Project-FreeRTOS-Tutorials)
>   - 官方教程项目，适合配合文档做练习。
>
> - [FreeRTOS Community Supported Demos](https://github.com/FreeRTOS/FreeRTOS-Community-Supported-Demos)
>   - 社区维护 Demo，可参考不同芯片和平台的接入方式。
>   - 注意社区代码不一定经过 FreeRTOS 官方完整审核，适合作为参考，不建议直接照搬到项目。
>
> - [ST X-CUBE-FREERTOS](https://github.com/STMicroelectronics/x-cube-freertos)
>   - 如果使用 STM32 / STM32CubeMX / HAL，可以参考 ST 的 FreeRTOS 集成方式。
>
> ### 建议学习顺序
>
> 1. 任务基础：`xTaskCreate`、任务优先级、阻塞态、`vTaskDelay`、`vTaskDelayUntil`。
> 2. 任务通信：Queue、Binary Semaphore、Mutex、Counting Semaphore。
> 3. 事件与通知：Event Group、Task Notification。实际项目中 Task Notification 很常用，开销较小。
> 4. 中断配合：`xxxFromISR` API、中断优先级、临界区。
> 5. 内存管理：`heap_1` 到 `heap_5`，重点理解 `heap_4.c`。
> 6. 源码阅读：先看 `list.c` 理解链表，再看 `tasks.c` 调度，最后看 `queue.c` 和 `timers.c`。
>
> ### 最小资料组合
>
> 如果只选三份资料，建议：
>
> 1. `FreeRTOS Kernel Book`
> 2. `FreeRTOS/FreeRTOS` 官方 Demo
> 3. 野火 FreeRTOS 中文文档

> [!question] 学习路径
> 直接点击跳转记录[[02 理论支持和基础/08 操作系统知识/freertos学习路径|学习路径建议]]







# 基础知识


内核源码文件
```text
tasks.c          任务调度核心
queue.c          队列、信号量、互斥量底层实现
timers.c         软件定时器
event_groups.c   事件组
list.c           链表，FreeRTOS 内部大量使用
stream_buffer.c  流缓冲区、消息缓冲区
```

区分一下任务，节点，链表
![[Pasted image 20260625173745.png]]
![[Pasted image 20260625173907.png]]
