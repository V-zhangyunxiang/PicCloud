# ANR 分析步骤

系统在超时后才 dump 线程栈。先对上这次 ANR 的类型和进程，再按责任线程的**状态 + 栈顶**往下追。

---

## 可复用步骤

1. **对上现场**：logcat / ANR 报告里看 `Reason`（Input / Broadcast / Service…）、包名、PID、时间。Input 看主线程；Broadcast 看跑 `onReceive` 的线程（默认主线程，`goAsync` 再看工作线程）。
2. **看责任线程两行状态**：首行末尾是 Java 状态（`Native` / `Runnable` / `Blocked` / `Waiting`）；`state=` 是内核状态（`R` / `S` / `D`）。
3. **看栈顶离业务最近的一帧**：自己在跑耗时、在等锁、在等 Binder、在等子线程、还是 `nativePollOnce` 空闲。
4. **栈在等别人，就换线程**：`waiting to lock ... held by thread N` 去找 `tid=N`；`Future.get` / `join` / `await` 去找被等的工作线程。
5. **再用 CPU 段收口**：ANR 日志里的 `CPU usage from ...`。应用 user 打满偏计算；`iowait` 高偏整机 IO；应用占用不高但 TOTAL / `system_server` 高，先怀疑系统调度。

`utm`/`stm` 是线程活着以来的累计 CPU，只能当旁证。

---

## 要盯的字段

| 看什么 | 关键值 | 怎么读 |
| --- | --- | --- |
| Java 状态（首行末尾） | `Runnable` | 多半在跑代码，看是不是耗时逻辑 |
| | `Blocked` | 在抢监视器，找 `held by thread N` |
| | `Waiting` / `TimedWaiting` | `wait` / `park` / `join` / `get`，找它在等谁 |
| | `Native` | 可能在 JNI、Binder，也可能在 `nativePollOnce` |
| 内核状态 | `state=R` | 在跑或可运行 |
| | `state=S` | 在睡，等事件或锁常见 |
| | `state=D` | 不可中断睡眠，常见磁盘/驱动等待 |
| 锁 | `locked <0x..>` | 持有这把锁 |
| | `waiting to lock <0x..> held by thread N` | 死锁/锁竞争主线索 |
| 空闲 | 栈顶 `MessageQueue.nativePollOnce` | dump 时主线程已空闲，**不能直接结案** |
| 线程号 | `tid` | 对应 `held by thread N`；主线程通常 `tid=1` |

---

## 例 1：主线程自己在做耗时

Reason：`Input dispatching timed out`。

```
"main" prio=5 tid=1 Runnable
  | state=R utm=120 stm=8
  at android.database.sqlite.SQLiteConnection.nativeExecuteForCursorWindow(Native method)
  at com.example.app.UserDao.queryAll(UserDao.java:42)
  at com.example.app.MainActivity.onResume(MainActivity.java:88)
```

**怎么看：** `Runnable` + `state=R`，栈顶已是 SQLite / 自己的 Dao。罪魁是主线程同步查库。网络、读文件同类：栈顶常见 `socketRead0`、`FileInputStream.read`。

---

## 例 2：主线程在等锁（单向竞争，不是死锁）

```
"main" prio=5 tid=1 Blocked
  at com.example.app.Cache.get(Cache.java:30)
  - waiting to lock <0x0a1b2c3d> (a com.example.app.Cache) held by thread 15

"pool-1-thread-2" prio=5 tid=15 Native
  at java.net.SocketInputStream.socketRead0(Native method)
  at com.example.app.Cache.refresh(Cache.java:61)
  - locked <0x0a1b2c3d> (a com.example.app.Cache)
```

**怎么看：** 主线程 `Blocked`，`held by thread 15`。去找 `tid=15`：工作线程拿着同一把锁在等网络。根因是**持锁做 IO**，主线程只是受害者。

---

## 例 3：死锁

```
"main" prio=5 tid=1 Blocked
  at com.example.app.Foo.doA(Foo.java:20)
  - waiting to lock <0x0a1b2c3d> (a java.lang.Object) held by thread 15
  - locked <0x0d2e3f4a> (a java.lang.Object)

"Worker-1" prio=5 tid=15 Blocked
  at com.example.app.Foo.doB(Foo.java:50)
  - waiting to lock <0x0d2e3f4a> (a java.lang.Object) held by thread 1
  - locked <0x0a1b2c3d> (a java.lang.Object)
```

**怎么看：** 两边都是 `Blocked`，互相 `waiting to lock` 对方已 `locked` 的对象，形成环。Java 状态应是 `Blocked` + `waiting to lock`；`Object.wait()` 会先放锁，不能拿来当死锁样例。

---

## 例 4：主线程在等子线程结果

```
"main" prio=5 tid=1 Waiting
  at sun.misc.Unsafe.park(Native method)
  at java.util.concurrent.FutureTask.get(FutureTask.java:xxx)
  at com.example.app.MainActivity.load(MainActivity.java:50)

"OkHttp Dispatcher" prio=5 tid=22 Native
  | state=S
  at java.net.SocketInputStream.socketRead0(Native method)
```

**怎么看：** 主线程 `Waiting` + `Future.get`，自己没在算。必须再看工作线程：这里卡在 `socketRead0`。只报主线程栈，只能看到「在等」，看不到慢在哪。

---

## 例 5：dump 时主线程已空闲

```
"main" prio=5 tid=1 Native
  | state=S
  at android.os.MessageQueue.nativePollOnce(Native method)
  at android.os.Looper.loop(Looper.java:xxx)
```

**怎么看：** 这表示**拍栈那一刻**主线程在等下一条消息，不等于这次 ANR 不是主线程导致的。继续查：

- Reason 若是 Broadcast / Service：去看 Receiver 线程、`goAsync` 工作线程、是否卡在 `handleBindApplication` 启动。
- Reason 若是 Input：看 CPU 段是否整机很忙；想 dump 是否偏晚；后台改 View 可能导致 sync barrier 泄漏，界面冻住但栈仍是 idle。

---

## 例 6：整机 CPU / IO 把应用拖超时

主线程可能仍是例 5 的 idle 栈，但 ANR 日志里：

```
CPU usage from 2000ms to 50ms ago:
  15% 1234/com.example.app: 10% user + 5% kernel
  40% 567/system_server: ...
  92% TOTAL: 40% user + 20% kernel + 25% iowait + ...
```

**怎么看：** 本应用占用不高，`TOTAL` 和 `iowait` 很高 → 更像整机压力。若本应用 `user` 长期接近或超过单核满载、主线程或某工作线程 `state=R` 且栈在自己的计算里 → 再按例 1 收。

---

## 常见超时（AOSP 参考，OEM 可能不同）

| 类型 | 常见阈值 |
| --- | --- |
| Input | 5 秒 |
| Broadcast | 前台优先级约 10 秒，后台约 60 秒（Android 14+ 在 CPU 饿死时会放宽） |
| Service `onCreate`/`onStartCommand`/`onBind` | 前台 Service 约 20 秒，后台约 200 秒 |

无 root 时不要依赖直接读 `/data/anr/traces.txt`。用 `adb bugreport`，或 `dumpsys activity lastanr-traces`，或 `dumpsys dropbox --print data_app_anr`。新系统目录里常见多个 `anr_*` 文件。
