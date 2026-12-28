# 08 考前冲刺速查表（API、数据结构、公式与 15 大红线避坑）

> [!TIP]
> **适用场景**：考前最后一晚集中记忆、刷题随手查证、入考场前 10 分钟排雷。所有函数名、参数顺序、错误码与 ISR 禁忌均已严格对照教材第 11 章参考手册与 V2.52 源码核验。

---

## 一、全书核心 API 速查与“ISR 可调用性”红黑总表（100% 必考！）

> **总口诀记忆 ISR 禁忌**：
> - **凡是可能阻塞等待（`Pend`）、延时（`Dly`）、创建/删除（`Create`/`Del`）、涉及任务所有权与提权（全部 `OSMutex*`）或查询（多数 `Query`）的 API，绝对禁止在 ISR 中调用！**
> - **凡是无等待发送通知（`Post` / `PostFront` / `OSFlagPost`）、非阻塞获取（`Accept` / `OSMemGet`）、非阻塞释放（`OSMemPut` / `OSQFlush`）、时间控制（`OSTimeTick` / `OSTimeGet/Set` / `OSTimeDlyResume`）以及 `OSIntEnter` / `OSIntExit`，均可在 ISR 中安全调用！**

### 1. 内核控制与中断类
| API 原型 | 核心功能 | ISR 中能否调用 | 是否触发任务调度 |
| :--- | :--- | :---: | :---: |
| `void OSInit(void)` | 初始化全部内核变量与 4/5 大空闲链表，创建空闲/统计任务 | 否（仅 `main` 开头） | 否 |
| `void OSStart(void)` | 启动首个最高优先级就绪任务（永不返回） | 否（仅 `main` 末尾） | 启动首个任务 |
| `void OSStatInit(void)` | 延时 2 拍 + 1 秒测 `OSIdleCtrMax`（仅在唯一首任务调用） | 否 | 是（内部延时） |
| `void OSSchedLock(void)` | `OSLockNesting++`（最多 255 层），禁止切换但不断中断 | 否（无意义） | 否 |
| `void OSSchedUnlock(void)` | `OSLockNesting--`，归零后立刻触发调度 | 否 | 归零时是 |
| `void OSIntEnter(void)` | 通知内核进入中断（`OSIntNesting++`） | **仅 ISR** | 否 |
| `void OSIntExit(void)` | 退出中断（`--OSIntNesting`），归零且有高优任务调 `OSIntCtxSw` | **仅 ISR** | 归零时可能 |
| `INT16U OSVersion(void)` | 返回版本号 × 100（如 `200` / `252`） | 可 | 否 |

### 2. 任务管理类（`OS_TASK.C`）
| API 原型 | 核心功能 | ISR 中能否调用 | 是否触发任务调度 |
| :--- | :--- | :---: | :---: |
| `INT8U OSTaskCreate(task, pdata, ptos, prio)` | 创建基础任务（`OSStart` 前不调度） | **否** | `OSRunning==1` 时是 |
| `INT8U OSTaskCreateExt(task, pdata, ptos, prio, id, pbos, stk_size, pext, opt)` | 创建扩展任务（支持栈检、清零、TCB 扩展、FP） | **否** | `OSRunning==1` 时是 |
| `INT8U OSTaskStkChk(prio, *pdata)` | 从栈底扫描连续 0，计算 `OSFree/OSUsed`（字节） | 否 | 否 |
| `INT8U OSTaskDel(prio)` | 删除任务退回睡眠态（禁删空闲任务，可 `OS_PRIO_SELF`） | **否** | 是 |
| `INT8U OSTaskDelReq(prio)` | 协作式请求删除任务 / 自查删除标志 | 可（一般任务级） | 否 |
| `INT8U OSTaskChangePrio(oldprio, newprio)` | 动态修改优先级（同步更新就绪表或 ECB 等待表） | **否** | 是 |
| `INT8U OSTaskSuspend(prio)` | 挂起任务（置 `OS_STAT_SUSPEND`，禁挂空闲任务） | 否 | **仅挂起自己时是** |
| `INT8U OSTaskResume(prio)` | 取消挂起（需 `OSTCBStat==RDY && OSTCBDly==0` 才就绪） | 可 | 若就绪则是 |
| `INT8U OSTaskQuery(prio, *pdata)` | 复制指定任务 `OS_TCB` 副本（可查空闲任务） | 否 | 否 |

### 3. 时间管理类（`OS_TIME.C`）
| API 原型 | 核心功能 | ISR 中能否调用 | 是否触发任务调度 |
| :--- | :--- | :---: | :---: |
| `void OSTimeTick(void)` | 遍历 `OSTCBList` 递减 `OSTCBDly`、`OSTime++` | **是（主在 `OSTickISR`）** | 否（由 `OSIntExit` 切） |
| `void OSTimeDly(INT16U ticks)` | 当前任务延时 `1~65535` 拍（`0` 不延时） | **否** | `ticks > 0` 时是 |
| `INT8U OSTimeDlyHMSM(h, m, s, ms)` | 按时分秒毫秒延时（超 65535 拍自动拆成 `32768` 对） | **否** | 是 |
| `INT8U OSTimeDlyResume(prio)` | 清零 `OSTCBDly` 提前取消延时（也可破超时等待） | **是** | 若就绪则是 |
| `INT32U OSTimeGet(void)` / `void OSTimeSet(ticks)` | 关中断原子读写 32 位系统节拍计数 `OSTime` | **是** | 否 |

### 4. 通信与同步类（`OS_SEM` / `OS_MBOX` / `OS_Q` / `OS_MUTEX` / `OS_FLAG`）
| API 原型 | 核心功能 | ISR 中能否调用 | 是否触发任务调度 |
| :--- | :--- | :---: | :---: |
| `OS_EVENT *OSSemCreate(INT16U cnt)` | 创建信号量（0 同步 / 1 互斥 / N 计数） | **否** | 否 |
| `void OSSemPend(pevent, timeout, *err)` | 阻塞等待信号量（`timeout=0` 永久等） | **否** | `Cnt==0` 时是 |
| `INT8U OSSemPost(pevent)` | 唤醒最高优先级等待任务（不加 Cnt）或 `Cnt++` | **是** | 有等待任务且在任务级时是 |
| `INT16U OSSemAccept(pevent)` | 非阻塞获取信号量（返回减 1 前原值，无则 0） | **是** | 否 |
| `OS_EVENT *OSMboxCreate(void *msg)` | 创建邮箱（`NULL` 为空，非空可作二值信号量） | **否** | 否 |
| `void *OSMboxPend(pevent, timeout, *err)` | 阻塞等待邮箱消息 | **否** | 空邮箱时是 |
| `INT8U OSMboxPost(pevent, void *msg)` | 发非空指针到邮箱（满返 `OS_MBOX_FULL`） | **是** | 有等待任务且在任务级时是 |
| `void *OSMboxAccept(pevent)` | 非阻塞取消息并清空邮箱（空返 `NULL`） | **是** | 否 |
| `OS_EVENT *OSQCreate(void **start, INT16U size)` | 创建消息队列（需同时获 ECB 和 `OS_Q`） | **否** | 否 |
| `void *OSQPend(pevent, timeout, *err)` | 阻塞从 `OSQOut` 取消息 | **否** | 队空时是 |
| `INT8U OSQPost(pevent, void *msg)` | FIFO 从 `OSQIn` 尾插消息（满返 `OS_Q_FULL`） | **是** | 有等待任务且在任务级时是 |
| `INT8U OSQPostFront(pevent, void *msg)` | LIFO 从 `OSQOut-1` 头插紧急消息 | **是** | 有等待任务且在任务级时是 |
| `void *OSQAccept(pevent)` / `OSQFlush(pevent)` | 非阻塞取消息 / 重置 `In=Out=Start, Entries=0` | **是** | 否 |
| `OSMutexCreate/Pend/Post/Accept/Del/Query` *(V2.52)* | 带 PIP 优先级继承的互斥型信号量 | **全部严格禁止！** | Pend/Post/Del 时可能 |
| `OSFlagCreate/Pend/Del/Query` *(V2.52)* | 事件标志组创建 / AND-OR 阻塞等待 | **否** | Pend/Del 时可能 |
| `OSFlagPost(pgrp, flags, opt, *err)` *(V2.52)* | 置位/清零标志位并**唤醒全部满足条件任务** | **是** | 有任务被唤醒且在任务级时是 |
| `OSFlagAccept(pgrp, flags, wait_type, *err)` *(V2.52)* | 非阻塞检测事件标志组 | **是** | 否 |

### 5. 动态内存管理类（`OS_MEM.C`）
| API 原型 | 核心功能 | ISR 中能否调用 | 是否触发任务调度 |
| :--- | :--- | :---: | :---: |
| `OS_MEM *OSMemCreate(addr, nblks, blksize, *err)` | 建固定块分区（`nblks>=2`, `blksize>=sizeof(void*)`） | **否** | 否 |
| `void *OSMemGet(pmem, *err)` | O(1) 取 1 块，无空闲立刻返 `NULL`（**绝不阻塞**） | **是** | 否 |
| `INT8U OSMemPut(pmem, pblk)` | O(1) 头插归还（**不校验分区归属，防还错！**） | **是** | 否 |
| `INT8U OSMemQuery(pmem, *pdata)` | 查空闲块数、已用块数等 | 可（一般任务级） | 否 |

---

## 二、核心常量、状态字、错误码与必背公式汇总

### 1. 任务状态位 `OSTCBStat` 与事件类型 `OSEventType`
- **`OSTCBStat` 位掩码**：`OS_STAT_RDY = 0x00`、`OS_STAT_SEM = 0x01`、`OS_STAT_MBOX = 0x02`、`OS_STAT_Q = 0x04`、`OS_STAT_SUSPEND = 0x08`；V2.52 新增 `OS_STAT_MUTEX = 0x10`、`OS_STAT_FLAG = 0x20`。（**注意：延时 `OSTCBDly` 没有对应 `OSTCBStat` 位！**）
- **`OSEventType`**：`UNUSED=0`、`MBOX=1`、`Q=2`、`SEM=3`、`MUTEX=4`、`FLAG=5`。
- **高频错误码（全面对齐课件 04–05 讲）**：`OS_NO_ERR(0)`、`OS_ERR_EVENT_TYPE(1)`、`OS_ERR_PEND_ISR(2)`、`OS_ERR_POST_NULL_PTR(3)`、`OS_TIMEOUT(10)`、`OS_TASK_NOT_EXIST(11)`、`OS_MBOX_FULL(20)`、`OS_Q_FULL(30)`、`OS_PRIO_EXIST(40)`、`OS_PRIO_ERR(41)`、`OS_PRIO_INVALID(42)`、`OS_SEM_OVF(50)`、`OS_TASK_DEL_ERR(60)`、`OS_TASK_DEL_IDLE(61)`、`OS_TASK_DEL_REQ(62)`、`OS_TASK_DEL_ISR(63)`、`OS_TIME_NOT_DLY(80)`、`OS_TIME_INVALID_MINUTES/SECONDS/MILLI(81/82/83)`、`OS_TIME_ZERO_DLY(84)`、`OS_TASK_SUSPEND_PRIO/IDLE(90/91)`、`OS_TASK_RESUME_PRIO/NOT_SUSPENDED(100/101)`、`OS_MEM_NO_FREE_BLKS(113)`、`OS_ERR_NOT_MUTEX_OWNER(120)`、`OS_TASK_OPT_ERR(130)`。
- **第 1 讲必背硬核数字与关键词**：嵌入式计算人机比 **`100:1`**（**`95%`** 以上嵌入式）；嵌入式系统 **4 构成**（微处理器、外围硬件、嵌入式 OS、特定应用）；按核 4 类（**MCU/MPU/DSP/SoC**）；嵌入式 OS **4 特点**（**微内核、可裁剪、低资源占用、低功耗**）；实时系统最重要设计原则（**保证系统行为的可预测性**）；$\mu\text{C/OS-II}$ 3 大特征（**源码公开、可移植 portable、可固化 ROMable**）。

### 2. 全书 6 大必背核心公式
1. **就绪表 / 等待表位图双向映射**：
   $$y = \text{prio} \gg 3, \quad x = \text{prio} \;\&\; \text{0x07}, \quad \text{prio} = (y \ll 3) + x = 8y + x$$
2. **RMS 可调度性充分条件**：
   $$\sum_{i=1}^{n} \frac{E_i}{T_i} \le n\left(2^{1/n} - 1\right) \quad (n=1:1.000,\; 2:0.828,\; 3:0.779,\; 4:0.756,\; 5:0.743,\; \infty:0.693)$$
3. **CPU 利用率公式**：
   $$\text{OSCPUUsage} = 100 - \frac{100 \times \text{OSIdleCtr}}{\text{OSIdleCtrMax}} \;(\%)$$
4. **可剥夺内核中断三时间**：
   - 中断延迟 $= \max(\text{最长指令}, \text{用户关中断}, \text{内核关中断}) + \text{跳转 ISR 首指令}$
   - 中断响应 $= \text{中断延迟} + \text{保存 CPU 寄存器} + OSIntEnter()$
   - 中断恢复 $= OSIntExit()\text{判调度} + \text{恢复最高优先级任务寄存器} + \text{中断返回指令}$
5. **RAM 总需求**：
   - 无独立中断栈：$\text{应用 RAM} + \text{内核 RAM} + \sum(\text{任务栈} + \text{最大中断嵌套栈})$
   - 有独立中断栈：$\text{应用 RAM} + \text{内核 RAM} + \sum\text{任务栈} + \text{最大中断嵌套栈}$
6. **`OSTimeDlyHMSM` 毫秒四舍五入拍数**：
   $$\text{ticks}_{\text{ms}} = \left\lfloor \frac{f_{\text{tick}} \cdot \left(\text{milli} + \lfloor 500 / f_{\text{tick}} \rfloor\right)}{1000} \right\rfloor$$

---

## 三、15 大期末考试致命红线避坑清单（进考场前逐条核对！）

1. **红线 1**：$\mu\text{C/OS-II}$ **不支持**时间片轮转，各任务优先级必须唯一，**数字越小优先级越高**。
2. **红线 2**：`OSInit()` 必须最先调用；在 `OSStart()` 之前**至少建立 1 个用户任务**（若开统计任务则**只能**建立 1 个起始任务，在其中先开节拍再调 `OSStatInit()`，然后才能建其他任务）。
3. **红线 3**：**绝对不能在 `OSInit()` 与 `OSStart()` 之间允许时钟节拍中断**，必须在 `OSStart()` 后启动的第一个任务中开启！
4. **红线 4**：`OSSchedLock()` 上锁期间**中断依然打开**，但**严禁调用任何会使当前任务阻塞/挂起的 API**，否则系统永久死锁。
5. **红线 5**：从就绪表/等待表移除任务时，**只有当 `OSRdyTbl[y]` 整字节清零（`== 0`）时**，才能清除 `OSRdyGrp` 的第 `y` 位！
6. **红线 6**：`OSTaskStkSize` 与 `OS_TASK_IDLE_STK_SIZE` 的单位是 **`OS_STK` 元素个数，不是字节数**！
7. **红线 7**：递减栈（`OS_STK_GROWTH == 1`）给 `OSTaskCreate` 传 `&Stk[SIZE - 1]`，递增栈（`== 0`）传 `&Stk[0]`。
8. **红线 8**：`OSTimeDly(1)` 实际延时在 **`0 ~ 1` 拍之间**；要求至少延时 $N$ 拍必须调用 `OSTimeDly(N + 1)`；延时超过 `65535` 拍的 `OSTimeDlyHMSM` 不能被一次 `OSTimeDlyResume` 终止。
9. **红线 9**：任务挂起（`OS_STAT_SUSPEND`）是**独立附加属性**——唤醒延时或收到事件后，若仍处于挂起态不会就绪；`OSTaskResume()` 后若 `OSTCBDly != 0` 也不会就绪！
10. **红线 10**：`OSSemPost()` 发现有等待任务时，直接唤醒最高优先级等待者，**信号量计数值 `OSEventCnt` 保持 `0` 不加 1**！
11. **红线 11**：**严禁向消息邮箱或消息队列发送 `NULL` 指针**；判消息队列满/空绝不能靠 `OSQIn == OSQOut`，必须靠 `OSQEntries == OSQSize` / `== 0`。
12. **红线 12**：**ISR 中严禁调用任何 `Pend()`、`Dly()`、`Create()`、`Del()` 以及任何 `OSMutex*()` 函数**；**NMI 中严禁调用任何内核服务**！
13. **红线 13**：`OSMemCreate()` 要求 `nblks >= 2` 且 `blksize >= sizeof(void *)`；`OSMemGet()` 不阻塞可在 ISR 中调用；`OSMemPut()` 不识别分区归属，还错分区会破坏内存；配合计数信号量释放时必须**先 `OSMemPut` 后 `OSSemPost`**！
14. **红线 14**：临界区方法 1 会破坏原有中断开关态；方法 2 压栈可能破坏编译器 SP 偏移寻址；**方法 3（`OS_CPU_SR cpu_sr`）最安全**；且任何方法下都不应在关中断期间调 `Pend`/`Dly`！
15. **红线 15**：`OSIntCtxSw()` **不再保存旧任务寄存器**（ISR 入口已存），其核心任务是**修正 SP 抛弃 `OSIntExit/OSIntCtxSw` 压入栈的多余返回地址和状态字**，故是唯一与编译器强相关的函数。
