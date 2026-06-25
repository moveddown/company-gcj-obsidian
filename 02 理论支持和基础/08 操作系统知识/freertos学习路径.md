
## 第一阶段：先会用任务

先理解这几个概念：

```
任务 Task优先级 Priority调度器 Scheduler时间片 Time Slice阻塞 Blocked就绪 Ready运行 Running延时 vTaskDelay
```

你第一个实验只需要做两个任务：

```
Task1：每 500ms 翻转 LED1Task2：每 1000ms 翻转 LED2
```

你需要掌握：

```
xTaskCreate()vTaskStartScheduler()vTaskDelay()
```

核心理解：

```
裸机是 while(1) 里面轮询。FreeRTOS 是多个 while(1) 分散到多个任务里，由调度器切换运行。
```

---

## 第二阶段：学任务之间通信

然后学：

```
队列 Queue二值信号量 Binary Semaphore计数信号量 Counting Semaphore互斥量 Mutex事件组 Event Group
```

推荐顺序：

```
Queue → Binary Semaphore → Mutex → Event Group
```

典型实验：

```
串口接收到数据 → 放入队列 → 解析任务处理按键中断触发 → 释放信号量 → 按键任务处理多个状态标志 → 用事件组等待多个任务访问同一个串口打印 → 用互斥量保护
```

你之前学过环形缓冲区、事件队列、状态机，所以 FreeRTOS 的队列和任务通信会比较容易理解。

---

## 第三阶段：学中断和 FreeRTOS 的关系

这是嵌入式里很重要的一块。

你需要重点理解：

```
中断里不能随便调用普通 FreeRTOS API中断里要用 xxxFromISR 版本中断里通常只做通知，不做复杂处理
```

例如：

```
xQueueSendFromISR()xSemaphoreGiveFromISR()vTaskNotifyGiveFromISR()
```

典型思路是：

```
中断只负责“告诉任务有事发生”任务负责真正处理事情
```

例如串口接收：

```
USART 中断 / DMA 空闲中断        ↓把数据指针、长度、事件发给任务        ↓解析任务处理协议
```

这比在中断里直接解析协议更稳。

---

## 第四阶段：学任务通知

任务通知是 FreeRTOS 里非常实用的机制。

它比信号量、队列更轻量，适合：

```
一个中断唤醒一个任务一个任务通知另一个任务简单事件标志简单计数信号
```

很多实际项目会大量使用：

```
xTaskNotify()xTaskNotifyFromISR()ulTaskNotifyTake()xTaskNotifyWait()
```

它可以理解成：

```
每个任务自带一个轻量级邮箱/信号量/事件标志
```

---

## 第五阶段：学软件定时器

FreeRTOS 软件定时器不是硬件定时器。

硬件定时器是 STM32 TIM 外设。

FreeRTOS 软件定时器是由系统 tick 驱动的定时回调。

常用 API：

```
xTimerCreate()xTimerStart()xTimerStop()
```

适合做：

```
按键消抖超时检测周期性软件任务状态机超时
```

但是注意：

```
软件定时器回调里不要做耗时操作不要阻塞不要死循环
```