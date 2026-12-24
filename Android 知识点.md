[TOC]

# <span id="toc">Android</span>

## Activity 启动流程

**1. 发起端（App → SystemServer）：**  
调用 `startActivity` 后，通过 `Instrumentation` 获取 AMS 的 Binder 代理，发起跨进程（IPC）请求。

**2. 系统端（AMS 决策与孵化）：**  
AMS 接收后~~校验 Intent 和权限，回调旧 Activity 的 `onPause`~~，并根据启动模式（LaunchMode）计算目标栈。**若主进程不存在**，AMS 会(通过 Socket) 向 Zygote 发起 fork 请求创建主进程。

**3. 应用端（事务回调与生命周期）：**  
主进程启动后执行 `ActivityThread.main()` 向 AMS 注册。AMS 通过反向 Binder 回调启动事务，主进程通过 **Handler H** 从 Binder 线程切到主线程，最终由 `Instrumentation` 反射创建 Activity，并顺序执行 `onCreate` → `onStart` → `onResume`。
## onSaveInstanceState，onRestoreInstanceState 的调用时机

`onSaveInstanceState()` 在 Activity 被非主动销毁前调用（`onPause() -> onSaveInstanceState() -> onStop()`）。

`onRestoreInstanceState()` 在重建后的 Activity `onStart()` 之后、`onResume()` 之前被调用，用于恢复状态。

## onCreate 和 onRestoreInstance 恢复数据的区别

`onCreate` 负责初始化和恢复非视图数据，`onRestoreInstanceState` 专注于在视图就绪后恢复视图状态。

## Activity A 跳转 Activity B，再按返回键，生命周期执行的顺序

Activity A 的 onPause → Activity B 的 onCreate → onStart → onResume → Activity A 的 onStop。如果 B 是透明主题或是个 DialogActivity，则不会回调 A 的 onStop。

Activity B 的 onPause -> ActivityA 的 onRestart - onStart - onResume -> Activity B 的 onStop - onDestroy。

## onStart 和 onResume、onPause 和 onStop 的区别

onStart 表示 Activity 可见，但不可交互。

onResume 表示获取到焦点，可以与 Activity 交互。

onPause 表示 Activity 失去焦点，但仍然可见。

onStop 表示完全不可见。

> 1. 当前 Activity 中弹出一个普通的 `AlertDialog` 或 `DialogFragment`，**当前 Activity 不会回调 onPause**，因为 Dialog 是 Activity 的一部分，并没有导致失去焦点。
> 2. 启动了一个**透明或半透明**的 Activity，**只走 onPause 不走 onStop**。

## Activity 之间传递数据的方式 Intent 是否有大小限制；如果超出了限制，如何解决。

Intent 传输数据的限制源于 Binder 的事务缓冲区，大小约为 1MB 且为进程内所有 Binder 调用共享，一旦超过，会抛出 `TransactionTooLargeException`。

对于大数据传输，可使用以下方案
- **轻量化传参**：在 Intent 中仅传递数据的 **ID 或路径**，目标 Activity 启动后通过单例、ViewModel 加载。
- **持久化方案**：利用文件、SP、SQLite 数据库存储，适用于数据量极大的场景。

## Activity 的启动模式和使用场景。onNewIntent 方法什么时候会执行

standard : 默认模式，每次启动都创建新实例。

singleTop：栈顶复用模式。若 Activity 已在栈顶则会复用并回调 onNewIntent，如果不在会创建一个新的实例，**常用于通知栏跳转**。

singleTask：栈内复用模式。若栈中存在这个 Activity 的实例，不管它是否位于栈顶，都会被复用，并将它上方的 Activity 清空，回调 onNewIntent，**常用于 App 主页**。还可以设置 taskAffinity 属性，默认为包名，相同的 taskAffinity 会在同一个任务栈，不同则在不同栈中。

singleInstance：单实例模式。该 Activity 独占一个任务栈，且该栈内**永远只有这一个实例**。常用于**通话**、**闹钟**等系统级应用，这些功能在整个系统中应该是全局唯一的。

在 onNewIntent 方法中，建议先手动调用 setIntent(intent) 更新 Activity 的 Intent，确保之后调用 getIntent 能够获取到最新的 Intent 数据。

## 除了 Manifest 设置，还有别的方法改变启动模式吗?

可以通过 Intent 的 **Flags**。

FLAG\_ACTIVITY_NEW_TASK + FLAG_ACTIVITY_CLEAR_TOP = singleTask

FLAG_ACTIVITY_SINGLE_TOP  = singleTop

代码中设置 Flags 的优先级高于 Manifest 中的静态设置。

## Activity 的显式启动和隐式启动

显式启动通过指定类名实现，简单高效，常用于应用内部。

隐式启动则通过 intent-filter 匹配 `Action`、`Category` 和 `Data` 实现。匹配时有三个核心细节：

1. **Action** 匹配其中一个即可。
2. **Category** 必须被 filter 完全包含(filter 可以超出 Intent 的 category 数量)。Filter 中**必须**声明 `DEFAULT` 类别，匹配才能成功。因为 `startActivity()` 方法在执行时，会自动为 Intent 补上一个 `android.intent.category.DEFAULT`。
3. **Data** 需匹配 URI 协议。

隐式启动需要先通过 `intent.resolveActivity` 进行检查是否存在，对于设置了 Filter 的 Activity，还需要注意其 `exported` 属性带来的安全风险。

## Android Scheme 使用场景，协议格式，如何使用

Scheme 是一种基于 URI 的页面跳转协议，主要用于 H5 唤起原生页面、Push/短信跳转以及 App 间的页面调用。

**格式**

\<scheme>://\<host>:\<port>/\<path>?\<query>

**使用**

在 manifest 中配置能接受 Scheme 方式启动的 Activity

```
<intent-filter> 
    <!--必有项-->
    <action android:name="android.intent.action.VIEW"/>
    <!--如果希望该应用可以通过浏览器的连接启动，则添加该项-->
    <category android:name="android.intent.category.BROWSABLE"/>
    <!--表示该页面可以被隐式调用，必须加上该项-->
    <category android:name="android.intent.category.DEFAULT"/>
    <!--协议部分-->
    <data android:scheme="urlscheme" android:host="auth_activity">
 </intent-filter> 
 
```

上面的 Scheme 协议为：urlscheme://auth_activity，在 Activity 启动后，通过 `getIntent().getData()` 解析参数

## **Deep Link**、App Links 和 Scheme 之间的关系是什么

**Deep Link** 是一个统称，指的是跳转到 App 内部页面的技术。

**Scheme** 是 Deep Link 的基础实现，可自定义协议，但缺点是当多个 App 注册相同协议时会弹出选择框，且安全性较低。

**App Links** 是 Android 6.0 推出的高级 Deep Link。使用标准的 **HTTP/HTTPS 链接**，并通过服务器端的 **assetlinks.json** 文件进行域名所有权验证，可直接唤起 App 而无需用户选择。

## Android 系统为什么会触发 ANR，它的机制是什么

ANR 的本质是**主线程在规定时间内没有完成特定的任务**。

其触发场景主要分为四类：

1. **输入事件**（如点击、触摸）超过 5s；
2. **广播**在前台 10s 或后台 60s 未处理完；
3. **服务**在前台 20s 或后台 200s 未处理完；
4. **ContentProvider** 在 10s 内未响应。

**底层机制**可以理解为一种‘埋炸弹’机制：系统在发起请求时会发送一个延时消息，如果应用及时处理完并回执，系统就‘拆除炸弹’；否则，延时消息触发，系统就会收集 `traces.txt` 文件并弹出 ANR 警告。

## Activty 间(传递/存储)数据的方式

内存传递
- **Intent + Bundle**：最基础，适合少量、简单数据
- **ViewModel (Shared)**：Jetpack 架构组件，适合 Activity 与其内部 Fragment，或多个 Fragment 间共享数据。
- **单例 / 全局缓存**：适合传递大对象或复杂对象，但需注意内存管理和进程回收后的空指针检查。

持久化传递
- **SharedPreferences / DataStore**：适合存储用户的配置信息、登录状态等。
- **数据库 (Room/SQLite)**：适合结构化的大量数据。
- **文件 (File)**：适合图片、音视频等二进制大数据。

跨进程传递
- **ContentProvider**：Android 官方推荐的跨应用数据共享方式。
- **AIDL / Messenger**：基于 Binder 的跨进程调用。

## 跨 App 启动 Activity 的方式，注意事项

跨 App 启动 Activity 主要有三种方式：

1. **隐式 Intent**：通过 Action 和 Data 匹配，是最常用的解耦方式。
2. **显式 Intent**：通过 `ComponentName` 指定包名和类名，前提是已知对方精确路径。
3. **Scheme 协议**：通过自定义 URI 唤起，适用于 H5 或第三方 App 跳转。

**在实践中，有以下注意事项：**

1. **权限：** **目标 Activity** 必须声明 `android:exported="true"`。如果对方设置了自定义权限，调用方还必须在 Manifest 中申请该权限。
2. **软件包可见性**：在 Android 11 及以上版本，必须在 `<queries>` 标签中声明**目标包名或Action**，否则无法检测到目标 App。
3. **稳定性保护**：跨 App 调用极易因对方未安装或版本更迭导致崩溃，必须配合 `resolveActivity` 检查或 `try-catch ActivityNotFoundException`。

## AppCompatActivity、FragmentActivity、ComponentActivity 区别和最新的变化

| 特性       | `ComponentActivity`                             | `FragmentActivity`                      | `AppCompatActivity`                                |
| -------- | ----------------------------------------------- | --------------------------------------- | -------------------------------------------------- |
| **核心定位** | Jetpack 架构组件的基石                                 | 支持 `Fragment` 的 Activity                | 提供 Material Design 和向下兼容特性的 Activity               |
| **主要功能** | 提供 `Lifecycle`、`ViewModel`、`SavedState` 等现代架构支持 | 包含 `FragmentManager`，管理 `Fragment` 生命周期 | 支持 `ActionBar`、`AppCompat` 主题、`Material Design` 组件 |
| **继承关系** | 直接继承自 `Activity`                                | 继承自 `ComponentActivity`                 | 继承自 `FragmentActivity`                             |
| **适用场景** | **Jetpack Compose 项目** 的首选                      | 需要**使用 `Fragment`** 的 View 系统项目         | **绝大多数传统 View 系统项目**的默认选择                          |

### 该如何选择？

- **选 `ComponentActivity`，如果...**
    
    - 你的项目是一个**纯 Jetpack Compose** 项目。它是为 Compose 设计的轻量级基础，没有任何传统 View 系统的负担。
        
- **选 `AppCompatActivity`，如果...**
    
    - 你的项目是基于**传统 XML 布局的 View 系统**。这是绝大多数现有项目和传统开发模式的标准选择，它能保证你的应用在不同 Android 版本上拥有一致的 Material Design 外观和体验。
        
- **`FragmentActivity` 还用吗？**
    
    - **通常不需要直接使用**。在绝大多数情况下，`AppCompatActivity` 已经继承自 `FragmentActivity`，功能上完全覆盖。除非你有极其特殊的理由，否则直接用 `AppCompatActivity` 或 `ComponentActivity` 即可。

## Android 版本迭代对于 Activity 的更新和变化有哪些？

**1. 生命周期优化（Android 12 核心变化）**

> - **根 Activity 返回不再销毁**：点击返回键从桌面返回时，根Activity（Launcher Activity）不再执行`onDestroy()`，只执行到`onStop()`。
>     
> - **效果**：再次打开变为“热启动”，速度更快；`ViewModel`中的数据得以保留。
>     
> - **开发要求**：不要重写`onBackPressed()`并手动调用`finish()`，应使用`OnBackPressedCallback`。

**2. 返回导航重构（Android 13+ 重大变更）**

> - **`onBackPressed()`废弃**：Android 13 起，返回事件处理转为“预先处理”模型。
>     
> - **新方案**：使用`OnBackPressedCallback`(AndroidX)处理返回逻辑。
>     
> - **原因**：更好地支持手势导航，提供更一致的返回体验。

**3. 启动管控与适配（Android 10 ~ 14）**

> - **后台启动限制（Android 10）**：应用在后台不能随意启动 Activity，必须由用户交互直接触发。
>     
> - **架构拆分（Android 10）**：`ActivityTaskManagerService`(ATMS) 从`ActivityManagerService`中拆分出来，独立管理 Activity 和 Task。
>
> - **强制声明`android:exported`（Android 12）**：任何带`<intent-filter>`的 Activity 必须显式声明`exported`属性，否则无法安装。
> 
> - **隐式 Intent 限制（Android 14）**：隐式 Intent 只能启动已导出的组件，启动未导出的 Activity 必须使用显式 Intent。

## Service 的生命周期

**startService:** onCreate -> onStartCommand -> onDestroy

**bindService:** onCreate -> onBind -> onUnBind -> onDestroy

**startService + bindService 混合模式:**

- 启动流程: onCreate -> onStartCommand -> onBind -> onUnBind -> onDestroy
- 销毁流程: 必须**同时满足**两个条件，Service 才会执行 `onDestroy()`：
1. 调用了 `stopService()` 或 `stopSelf()`。
2. **所有**绑定的客户端都执行了 `unbindService()`。

## 为什么要有两种启动方式

| 特性             | startService               | bindService                  |
| :------------- | :------------------------- | :--------------------------- |
| **场景**         | 执行后台独立任务                   | 需要与 Service 进行交互/通信          |
| **与启动者关系(关键)** | **解耦**。启动者销毁后，Service 依然运行 | **绑定**。启动者销毁，Service 自动解绑并销毁 |
| **数据交互**       | 只能通过 Intent 传值，交互不便        | 通过 `IBinder` 接口进行双向通信        |
| **停止方式**       | `stopService` / `stopSelf` | `unbindService`              |

## Service 的 onStartCommand 方法有几种返回值含义

**START\_STICKY**

Service 被系统杀掉后，尝试重新创建并回调 `onStartCommand`，但 Intent 为 null。

**START\_NOT\_STICKY**

被杀掉后不重启。

**START_REDELIVER_INTENT**

重启并重传最后的 Intent。

## 能否在 Service 执行耗时操作？如何处理耗时操作？

Service 默认运行在应用的主线程中，因此**不能直接在其中执行耗时操作**，否则会阻塞 UI 导致 ANR。

针对耗时任务，有以下几种处理方案:

1. **简单异步**：在 Service 内部手动开启子线程或使用 `HandlerThread`。
2. **持久化后台任务**：官方目前强烈推荐使用 **Jetpack WorkManager**，它能保证任务在进程被杀或重启后依然可靠执行，并能灵活配置约束条件。
3. **长时运行任务**：如果任务需要长时间保持，必须开启**前台服务(Foreground Service)并绑定通知**，以防止被系统回收。

## Service 与 Activity 怎么实现通信

在**同进程**内，最标准的方式是使用 `bindService`。Activity 通过 `ServiceConnection` 获取 Service 提供的 `Binder` 对象，从而直接调用其方法。如果需要 Service 主动通知 Activity，通常会在 Binder 中定义一个设置回调接口的方法，让 Activity 注入一个 Listener。

对于**解耦要求较高**的场景，使用 `LiveData` 或 `SharedFlow` 这种观察者模式，让 Activity 自动感知 Service 的数据变化。

如果涉及**跨进程通信**，根据复杂度选择 `Messenger` 或 `AIDL`。

## 为什么不直接在 Activity 里 new 一个 Service 对象来通信？

Service 是 Android 的四大组件之一，必须由系统(AMS)负责实例化并管理其生命周期，手动 `new` 出来的只是一个普通 Java 对象，它没有 Context 环境，无法调用 `startService` 等系统方法，不是真正的 Service。

## Android 版本迭代对于 Service 的更新和变化有哪些？

**为了应对越来越严苛的系统限制，Android 官方推荐的后台任务解决方案，已经从直接使用 `Service`，演进为以 `WorkManager` 为主、`ForegroundService` 为辅的组合模式。** 而 `ServiceCompat`只是为了在过渡期保持兼容性的工具。

### 核心概念对比

| 概念                      | 核心定位                                         | 关键特点                                           | 当前状态 (2026年)                      |
| ----------------------- | -------------------------------------------- | ---------------------------------------------- | --------------------------------- |
| **`Service`**           | Android 四大组件之一，用于执行后台任务的基础组件。                | 分为**后台服务**和**前台服务**。普通后台服务在后台运行极易被系统限制。        | **不推荐**直接使用普通后台服务。                |
| **`ForegroundService`** | 一种特殊的前台服务，用于执行用户可感知的、高优先级的任务。                | 必须显示一个持续运行的通知，系统优先级高，不易被杀死。                    | **保留使用**，但仅限特定场景，且使用条件日益严格。       |
| **`WorkManager`**       | Android Jetpack 组件，用于处理**可延期**的后台任务。         | 自动选择最佳执行方式(JobScheduler 等)，保证任务执行，设备重启后任务仍可恢复。 | **官方首选**的通用后台任务解决方案。              |
| **`ServiceCompat`**     | AndroidX 库中的辅助类，用于在旧版 API上兼容使用新版本Service 特性。 | 提供如`startForeground()`等方法的向后兼容版本。              | **过渡工具**，在新项目中直接使用AndroidX 核心库即可。 |
### 关系演变：为何用 WorkManager 取代普通 Service？

随着 Android 系统对省电和隐私的重视，普通后台`Service`的使用受到了越来越多的限制。这个演变过程大致如下：

1. **Android 8.0 (API 26) 的分水岭**：系统规定，应用进入后台后，其普通后台`Service`会在几分钟内被强制停止。此后，后台任务要么转为**前台服务**（`ForegroundService`），要么使用`JobScheduler`等系统调度器。
    
2. **Android 12 (API 31) 的收紧**：系统进一步限制了应用在**后台**启动`ForegroundService`的能力。
    
3. **Android 14 (API 34) 的规范化**：要求所有`ForegroundService`必须在`AndroidManifest.xml`中**显式声明其服务类型**（如`mediaPlayback`、`location`等），并申请对应的权限。

**结论**：在严格的限制下，直接启动一个普通的后台`Service`已基本不可行。而`WorkManager`作为一个高层次的封装，能自动处理这些复杂的版本兼容问题，因此成为首选。

### 最新的推荐用法

#### 1. 大多数情况：使用 `WorkManager`

对于绝大多数不需要用户立即感知的后台工作(如数据同步、日志上传、图片处理等)，`WorkManager`是最佳选择。

- **优势**：它会根据系统情况(如网络、电量)智能调度，保证任务一定会被执行，并且兼容从Android 4.0 (API 14) 开始的所有版本。
#### 2. 特定场景：使用 `ForegroundService`

只有**当任务对用户高度可见且必须立即执行时**，才应使用前台服务。常见场景包括：

- 音乐/视频播放 (`mediaPlayback`)
    
- 导航或位置追踪 (`location`)
    
- 语音/视频通话 (`phoneCall`)
    
- 屏幕录制或投影 (`mediaProjection`)

### 如何正确使用 `ForegroundService`

1.**声明权限和类型**

在 `AndroidManifest.xml` 中，除了声明服务，**必须**加上 `android:foregroundServiceType` 属性。同时，需要根据你的服务类型申请对应的权限。

```xml
<!-- 1. 申请前台服务权限 -->
<uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
<!-- 2. 若你的类型是 location，需额外申请；如果是 mediaPlayback 则申请对应权限 -->
<uses-permission android:name="android.permission.FOREGROUND_SERVICE_LOCATION" />
<!-- 3. 如果通知需要显示（Android 13+），还需申请通知权限 -->
<uses-permission android:name="android.permission.POST_NOTIFICATIONS" />

<application ...>
    <!-- 4. 声明 Service，并显式指定类型（Android 14 强制要求），foregroundServiceType 必须和实际做的事匹配，如果不匹配，系统会抛出 ForegroundServiceTypeNotAllowedException。
     -->
    <service
        android:name=".MyForegroundService"
        android:foregroundServiceType="location"   
        android:exported="false" />
</application>
```

2.**编写 Service 类**

写法和普通 `Service` 完全一样，只是必须在 `onCreate` 或 `onStartCommand` 中调用 `startForeground()`。

```kotlin
import android.app.Service
import android.content.Intent
import android.os.IBinder

class MyForegroundService : Service() {

    override fun onBind(intent: Intent?): IBinder? {
        return null // 不绑定，仅启动
    }

    override fun onCreate() {
        super.onCreate()
        // 1. 创建通知（必须，因为前台服务强制显示通知）
        createNotification()
    }

    override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
        // 执行你的后台任务（如上传文件、播放音乐、记录位置等）
        return START_STICKY // 或 START_NOT_STICKY，根据需要
    }

    private fun createNotification() {
        // 2. 对于 Android 8.0+，必须创建通知渠道
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
            val channel = NotificationChannel(
                "foreground_channel_id",
                "后台任务通知",
                NotificationManager.IMPORTANCE_LOW
            )
            val manager = getSystemService(NotificationManager::class.java)
            manager.createNotificationChannel(channel)
        }

        // 3. 构建通知（Android 13+ 需用户授予 POST_NOTIFICATIONS 权限）
        // 如果用户拒绝了 POST_NOTIFICATIONS 权限，你的通知将不显示，此时启动前台服务会失效。                    所以启动前最好先检查并申请该权限。 
        val notification = NotificationCompat.Builder(this, "foreground_channel_id")
            .setContentTitle("任务运行中")
            .setContentText("正在处理...")
            .setSmallIcon(R.drawable.ic_notification)
            .setPriority(NotificationCompat.PRIORITY_LOW)
            .build()

        // 4. 核心：将 Service 提升为前台状态（传入唯一 ID 和通知）
        startForeground(1001, notification)
    }

    override fun onDestroy() {
        super.onDestroy()
        // 5. 退出时移除前台状态（可选，通常调用 stopForeground(true)）
        stopForeground(true)
    }
}
```

3.**启动 Service**

启动时**必须**使用 `startForegroundService()`，否则在 Android 8.0 以上会报错。服务启动后，必须在 **5 秒内**调用 `startForeground()`，否则系统会触发 ANR（应用无响应）。

```kotlin
// 在 Activity 或 Fragment 中启动
val intent = Intent(this, MyForegroundService::class.java)
if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
    startForegroundService(intent)
} else {
    startService(intent)
}

//更简洁的做法是直接使用 ContextCompat：
ContextCompat.startForegroundService(this, Intent(this, MyForegroundService::class.java))
```

4.**停止 Service**

任务完成后，在 Service 内部调用 `stopSelf()`，或者外部调用 `stopService(intent)` 即可。

## 广播的分类和使用场景

Android 广播主要分为四类：

1. **普通广播**：完全异步，效率高但不可拦截。
2. **有序广播**：按优先级同步传递，支持拦截和数据修改，常用于系统级拦截场景。
3. **本地广播**：仅限应用内通信，安全性高。但目前 `LocalBroadcastManager` 已被官方废弃，建议使用 `LiveData` 或 `Flow` 替代。
4. **粘性广播**：已废弃，不再推荐使用。

**在实际开发中，需要特别注意 Android 8.0 之后的限制：**  
绝大多数隐式广播不再支持静态注册，必须改为动态注册，以减少系统功耗。

## **广播接收者的 onReceive 方法里能做耗时操作吗？**

不能，`onReceive` 运行在主线程，且生命周期极短（通常只有 10 秒左右）。如果执行耗时操作会触发 **ANR**。

**正确做法**：

- 短时间异步 → `goAsync()` + 子线程 + `finish()`；
    
- 可延期任务 → **`WorkManager`**（首选）；
    
- 必须立即执行且用户可感知 → 前台服务，但注意 Android 12+ 后台启动限制和 Android 14 类型声明。

## goAsync 的异步机制是什么

系统判断“广播处理完毕”的标志，就是 `onReceive()` 返回，一旦返回，系统可能立刻杀掉进程。**在这个方法里新开的线程也会被杀掉，普通写法是无效的**，`goAsync()` 的本质是：**把广播的生命周期从“onReceive 返回即结束”延长到“手动调用 finish 才结束”。**

```kotlin
class MyReceiver : BroadcastReceiver() {
    override fun onReceive(context: Context, intent: Intent) {
        // ① 申请延长生命周期，拿到凭证
        val pendingResult = goAsync()

        // ② 切换到子线程执行耗时操作
        CoroutineScope(Dispatchers.IO).launch {
            try {
                // ③ 在这里做耗时操作（网络请求、读写文件等）
                doHeavyWork()
            } finally {
                // ④ 无论成功失败，都必须调用 finish()
                pendingResult.finish()
            }
        }
    }
}
```

必须用 `try/finally` 保证 `finish()` 一定被调用，因为如果 `doHeavyWork()` 抛异常，而 `finish()` 没执行，系统会认为广播一直没处理完。

`goAsync()` **不是无限延长**，它仍然受广播 ANR 限制，超过这个时间不调用 `finish()`，系统会认为 ANR，直接杀掉进程。所以 `goAsync()` 只适合**短时间异步任务**（几秒内能完成）。如果任务可能超过 10 秒，应该用 `WorkManager`。

| 广播类型 | 超时阈值   |
| ---- | ------ |
| 前台广播 | 约 10 秒 |
| 后台广播 | 约 60 秒 |
## 广播动态注册和静态注册的区别

**静态注册**

写在 Manifest 中，App 未启动也能接收（受 8.0 限制），常驻系统，耗电。

**动态注册**

在代码中调用 `registerReceiver`，生命周期跟随 Context(如 Activity)，灵活性高，必须记得在 `onDestroy` 中 `unregister` 防止内存泄漏。

## **广播的发送是同步还是异步**

对发送者来说，`sendBroadcast` 是**异步**的。它把 Intent 交给 AMS 后就立即返回了，不会等待接收者执行完。

## 广播原理

Android 广播的底层实现是一套典型的 **Binder 跨进程通信机制**。

1. 接收方通过 Binder 向系统服务 **AMS** 注册其 `IntentFilter`；

2. 当发送方调用 `sendBroadcast` 时，请求会跨进程传给 AMS。AMS 负责在全局注册表中进行**匹配**，并将匹配到的接收者放入 **BroadcastQueue** 队列中。

3. AMS 通过接口跨进程回调应用进程。应用进程在收到回调后，利用内部的 **Handler** 机制将逻辑切换到**主线程**，最终触发 `onReceive` 方法。

## Android 版本迭代对于 Broadcast 的更新和变化有哪些？

**1. 静态注册限制（8.0+）：**

仅允许系统核心广播静态声明，普通广播必须使用 `registerReceiver()` 动态注册。

**Android 14+** 动态注册时也必须强制指定`RECEIVER_EXPORTED` 或 `RECEIVER_NOT_EXPORTED`标记。

**2. 内部通信替代（废弃）：** 

LocalBroadcastManager 已废弃，因其存在生命周期泄漏风险且性能差，现完全由 **`LiveData` 或 `Flow`** 替代同进程通信。

**3.高危权限加锁：**

   **系统广播**携带的敏感数据，必须解锁对应权限才能接收。
   
- **位置**：接收位置更新的广播(ACTION_LOCATION_CHANGED)，前台需 `ACCESS_FINE/COARSE_LOCATION`，后台需额外 `ACCESS_BACKGROUND_LOCATION`(且 Android 11 后引导受限，需用户去设置页手动开)。
    
- **通知（13+）**：应用发送通知需 `POST_NOTIFICATIONS` 运行时权限；接收系统通知广播(`ACTION_NOTIFICATION_POSTED`) 则不需要该权限。

## 什么是 ContentProvider

是 Android 跨进程共享数据的标准组件。它通过 **URI** 唯一标识数据资源，并向外部提供统一的 CRUD 接口，屏蔽了底层如 SQLite 或文件存储的实现细节。

**工作流程**

1. **服务端**：继承 `ContentProvider` 并实现核心方法，利用 `UriMatcher` 进行路由解析，并在 Manifest 中声明唯一的 `authorities`。
2. **客户端**：通过 `ContentResolver` 配合 URI 发起请求。

## 外部应用怎么定位到你的 ContentProvider？

外界进程通过 `URI` 找到对应的`ContentProvider` & 其中的数据，再进行数据操作，`URI`分为**系统预置&自定义**，分别对应**系统内置的数据**(如通讯录、日程表等等)和**自定义数据库**。

### URI

定义：`Uniform Resource Identifier`，即统一资源标识符，唯一标识 `ContentProvider` 和其中的数据。

格式：`content://authority/path/id`

- `content://`：标准前缀。
- `authority`：授权信息，通常是包名，用于唯一标识一个 Provider。
- `path`：数据表名或路径。
- `id`：可选，指向某条具体数据。

URI 模式存在匹配通配符 * & ＃
```text
 *： 匹配任意长度的任何有效字符的字符串
＃：匹配任意长度的数字字符的字符串
```

### MIME 数据类型

作用：指定某个扩展名的文件用某种应用程序来打开。
如指定`.html`文件采用`text`应用程序打开、指定`.pdf`文件采用`flash`应用程序打开。

**`ContentProvider` 根据 `URI` 返回 `MIME` 类型**。

> ContentProvider.geType(uri);

每种`MIME`类型 由 2 部分组成 = 类型 + 子类型。

> text / html 
> // 类型 = text、子类型 = html 
> 
> text/css、text/xml、application/pdf

## ContentProvider 类

`ContentProvider`主要以 **表格的形式** 组织数据，每个表格中包含多张表，每张表包含行 & 列，分别对应记录 & 字段。

进程间共享数据的本质是：**添加、删除、获取、修改** 数据，所以`ContentProvider`的核心方法也主要是上述 4 个作用。

```java
<-- 4个核心方法 -->
  public Uri insert(Uri uri, ContentValues values) 
  // 外部进程向 ContentProvider 中添加数据

  public int delete(Uri uri, String selection, String[] selectionArgs) 
  // 外部进程 删除 ContentProvider 中的数据

  public int update(Uri uri, ContentValues values, String selection, String[] selectionArgs)
  // 外部进程更新 ContentProvider 中的数据

  public Cursor query(Uri uri, String[] projection, String selection, String[] selectionArgs,  String sortOrder)　 
  // 外部应用 获取 ContentProvider 中的数据

/*
上述 4 个方法由外部进程回调，并运行在 ContentProvider 进程的 Binder 线程池中。
  a. 若 ContentProvider 的数据存储方式是使用 SQLite & 一个，则不需要，因为 SQLite 内部实现好了线程同步，若是多个 SQLite 则需要，因为 SQL 对象之间无法进行线程同步。
  b. 若 ContentProvider 的数据存储方式是内存，则需要自己实现线程同步。
*/

<-- 2个其他方法 -->
public boolean onCreate() 
// ContentProvider 创建后或打开系统后其它进程第一次访问该 ContentProvider 时由系统进行调用
// 注：运行在 ContentProvider 进程的主线程，故不能做耗时操作

public String getType(Uri uri)
// 得到数据类型，即返回当前 Url 所代表数据的 MIME 类型
```

`Android`为常见的数据(如通讯录、日程表等)提供了内置了默认的 `ContentProvider`，但也可根据需求自定义 `ContentProvider`，但必须重写上述 6 个方法。**`ContentProvider` 类并不会直接与外部进程交互，而是通过`ContentResolver` 类。**

`Android` 提供了 3 个用于辅助`ContentProvider`的工具类：

- `ContentUris`
- `UriMatcher`
- `ContentObserver`

### ContentUris 类

- 作用：操作 `URI`

- 具体使用  

  核心方法有两个：`withAppendedId()` &`parseId()`

```java
// withAppendedId() 作用：向 URI 追加一个 id
Uri uri = Uri.parse("content://cn.scu.myprovider/user") 
Uri resultUri = ContentUris.withAppendedId(uri, 7);  
// 最终生成后的Uri为：content://cn.scu.myprovider/user/7

// parseId() 作用：从 URL 中获取 ID
Uri uri = Uri.parse("content://cn.scu.myprovider/user/7") 
long personid = ContentUris.parseId(uri); 
//获取的结果为:7
```

### UriMatcher 类

作用
1. 在`ContentProvider` 中注册`URI`
2. 根据 `URI` 匹配 `ContentProvider` 中对应的数据表

```java
// 步骤 1：初始化 UriMatcher 对象
  UriMatcher matcher = new UriMatcher(UriMatcher.NO_MATCH); 
 //常量 UriMatcher.NO_MATCH  = 不匹配任何路径的返回码
 // 即初始化时不匹配任何东西
 
 // 步骤 2：在 ContentProvider 中注册 URI( addURI() )
    int URI_CODE_a = 1；
    int URI_CODE_b = 2；
    matcher.addURI("cn.scu.myprovider", "user1", URI_CODE_a); 
    matcher.addURI("cn.scu.myprovider", "user2", URI_CODE_b); 
    // 若 URI 资源路径 = content://cn.scu.myprovider/user1 ，则返回注册码 URI_CODE_a
    // 若 URI 资源路径 = content://cn.scu.myprovider/user2 ，则返回注册码 URI_CODE_b

// 步骤 3：根据 URI 匹配 URI_CODE，从而匹配 ContentProvider 中相应的资源( match() )
@Override   
    public String getType(Uri uri) {   
      Uri uri = Uri.parse(" content://cn.scu.myprovider/user1");   
      switch(matcher.match(uri)){   
     // 即 matcher.match(uri) == URI_CODE_a
      case URI_CODE_a:   
        return tableNameUser1;   
      case URI_CODE_b:   
        return tableNameUser2;
    }   
}

```

## ContentResolver 类

统一管理不同 `ContentProvider`间的操作，通过 `URI` 即可操作不同的`ContentProvider` 中的数据。

`ContentResolver` 类提供了与`ContentProvider`类相同名字 & 作用的 4 个 CRUD 方法。

```java
// 使用 ContentResolver 前，需要先获取 ContentResolver
// 可通过在所有继承 Context 的类中 通过调用 getContentResolver() 来获得 ContentResolver
ContentResolver resolver =  getContentResolver(); 

// 设置 ContentProvider 的 URI
Uri uri = Uri.parse("content://cn.scu.myprovider/user"); 
 
// 根据 URI 操作 ContentProvider 中的数据
// 此处是获取 ContentProvider 中 user 表的所有记录 
Cursor cursor = resolver.query(uri, null, null, null, "userid desc"); 

```

## ContentObserver 类

观察 `Uri`引起 `ContentProvider` 中的数据变化 & 通知外界(即访问该数据访问者)

```java
// 步骤 1：注册内容观察者 ContentObserver
    getContentResolver().registerContentObserver(uri)；

// 步骤 2：当该 URI 的 ContentProvider 数据发生变化时，通知外界
    public class UserContentProvider extends ContentProvider { 
      public Uri insert(Uri uri, ContentValues values) { 
      db.insert("user", "userid", values); 
      getContext().getContentResolver().notifyChange(uri, null); 
      // 通知访问者
   } 
}

// 步骤 3：解除观察者
 getContentResolver().unregisterContentObserver(uri)；
 // 同样需要通过 ContentResolver 类进行解除
```

## ContentProvider 的 onCreate() 什么时候执行

它在 **Application.onCreate() 之前**执行（在 `attachBaseContext` 之后）。系统启动进程后，会先加载并初始化所有的 ContentProvider。所以不要在 Provider 的 `onCreate` 里做耗时操作。

## AIDL 也能跨进程，为什么要用 ContentProvider

AIDL 适合跨进程的方法调用(行为)；而 ContentProvider 专门为**结构化数据共享**设计，它内置了对数据库、文件的支持，且配合 `CursorLoader` 或 `ContentObserver` 能更方便地处理 UI 与数据的绑定。

## ContentProvider、ContentResolver、ContentObserver 之间的关系

**ContentProvider** 是数据的**提供方**，它封装了底层存储并通过 URI 暴露接口。

**ContentResolver** 是数据的**消费方接口**，它充当客户端代理，负责根据 URI 寻找并操作对应的 Provider，实现了调用方与提供方的解耦。

**ContentObserver** 则是**反馈机制**，它允许客户端监听特定 URI 的数据变化。

## Android 版本迭代对于 ContentProvider 的更新和变化有哪些？

**1. 工具补全阶段（7.0~8.0）**

> - **7.0 引入 FileProvider**：禁止`file://` URI跨应用传递，强制用`content://`，这是最常用的安全文件共享方案。
>     
> - **8.0 增强数据加载能力**：新增分页查询和`refresh()`刷新接口，支持大数据集分批加载。
>     

**2. 隐私管控阶段（10~11）**

> - **10 推行分区存储**：访问外部媒体文件必须通过`MediaStore`（本质上就是系统`ContentProvider`），不能直接用文件路径，`DATA`字段被废弃。
>     
> - **11 引入包可见性限制**：访问其他应用的 Provider，必须在`<queries>`中显式声明，否则无法找到。
>     

**3. 强制规范阶段（12~14）**

> - **12 强制声明`android:exported`**：只要有 intent-filter，必须显式写 true 或 false，否则无法安装。
>     
> - **14 收紧元数据访问**：调用`getType()`获取 MIME 类型，现在强制要求持有读权限。
>

## RecyclerView 每一级缓存具体作用是什么，分别在什么场景下会用到哪些缓存

RecyclerView 的缓存机制本质上是为了**减少数据绑定**和**减少反射创建 View** 的开销。

第一级：Scrap (屏幕内缓存)

- **包含**：`mAttachedScrap` 和 `mChangedScrap`。
- **作用**：在 **布局过程中(onLayoutChildren)** 临时存放。
- **场景**：
    - `mAttachedScrap`：处理普通的 `notifyDataSetChanged` 或滑动时的布局计算。
    - `mChangedScrap`：专门用于**动画**。比如 `notifyItemChanged` 时，受影响的 ViewHolder 会先进这里。
- **性能：不需要重新绑定数据**。它们直接复用，不走 `onBind`。

第二级：mCachedViews (屏幕外缓存)

- **作用**：缓存 **刚滑出屏幕** 的 ViewHolder。默认大小为 2。
- **场景**：**快速回滚**。比如你往下滑了两个条目，马上又往上滑，这两个条目会直接从这里拿。
- **性能：不需要重新绑定数据**。它是按 **position(位置)** 匹配的。只要位置对得上，直接拿来用，不走 `onBind`。Cache 是强引用，它持有的 ViewHolder 越多，占用的内存就越高，所以 2 是为了平衡内存和性能。

第三级：ViewCacheExtension (自定义缓存)

- **作用**：留给开发者自定义。
- **现状**：极少使用。

第四级：RecycledViewPool (缓存池)

- **作用**：当 `mCachedViews` 满了(超过 2 个），最旧的 ViewHolder 会被推入此池。
- **结构**：`SparseArray`，按 **ViewType** 存储，每种类型默认存 5 个。
- **场景**：**大量滑动** 或 **多个 RecyclerView 共享缓存**。
- **性能：必须重新绑定数据**。它只缓存了 View 的结构(ViewHolder 实例)，但不保证数据正确，所以必须回调 `onBindViewHolder`。

## 为什么 mCachedViews 按 Position 找，而 Pool 按 ViewType 找？

因为 `mCachedViews` 里的 View 刚离开屏幕，数据还是热的，按位置找可以完全跳过绑定逻辑。而 `Pool` 里的 View 可能已经离开很久了，数据已经失效，只能保证“长得一样”（ViewType 相同），所以必须重新绑定。

## RecyclerView 复用 ViewHolder 的过程

当 RecyclerView 需要一个 ViewHolder 时，查找顺序如下：

1. **mAttachedScrap** (位置匹配，无需 onBind)
2. **mCachedViews** (位置匹配，无需 onBind)
3. **mViewCacheExtension** (自定义)
4. **RecycledViewPool** (类型匹配，**需要 onBind**)
5. **onCreateViewHolder** (全部失效，彻底新建)

## RecyclerView 性能优化

### 一、 减少布局与测量开销

1. **setHasFixedSize(true)**：固定高度时跳过 requestLayout。
2. **布局扁平化**：使用 ConstraintLayout 等手段减少 View 层级。
3. **共享缓存池**：多个列表间共享 `RecycledViewPool`。
### 二、 优化数据绑定逻辑

1. **避免耗时操作**：`onBind` 只做纯赋值，不计算、不解析。
2. **监听器复用**：在 `onCreate` 中设置点击事件，不在 `onBind` 中 new 对象。
3. **Payload 局部刷新**：只刷新变动的 UI 元素，不刷新整个 Item。
### 三、 提升滑动流畅度

1. **DiffUtil 异步计算**：使用 `ListAdapter` 避免全局刷新带来的卡顿。
2. **图片加载策略**：滑动时暂停加载（Glide.pauseRequests），停止后恢复。
3. **加大预取与缓存**：调大 `mCachedViews` 数量。
### 四、 内存与资源管理

1. **及时释放资源**：在 `onViewDetachedFromWindow` 中释放动画或视频资源。
2. **分页预加载**：在滑动到底部前提前加载下一页。

## Fragment 的生命周期 & 结合 Activity 的生命周期

onAttach → onCreate → onCreateView  → onViewCreated → onStart → onResume → onPause → onStop → onDestroyView → onDestroy → onDetach。

| Activity 状态   | 触发的 Fragment 生命周期                                  |
| :------------ | :------------------------------------------------- |
| **onCreate**  | onAttach → onCreate → onCreateView → onViewCreated |
| **onStart**   | **onStart**                                        |
| **onResume**  | **onResume**                                       |
| **onPause**   | **onPause**                                        |
| **onStop**    | **onStop**                                         |
| **onDestroy** | **onDestroyView → onDestroy → onDetach**           |

**onAttach**

当 Fragment 和 Activity 建立关联时调用

**onCreateView**

当 Fragment 创建视图调用，在 onCreate 之后。

**onViewCreated**

在 `onCreateView` 成功返回 View **之后立即调用**的，是进行 `findViewById` 或 **ViewBinding 绑定**的最佳时机

**onDestroyView**

在 Fragment 中的布局被移除时调用。

**onDetach**

当 Fragment 和 Activity 解除关联时调用。

Fragment 最特殊的地方在于它有**两个生命周期**：

1. **Fragment 视图的生命周期**（onCreateView 和 onDestroyView）
2. **Fragment 实例的生命周期**（onCreate 和 onDestroy）

## add 和 replace 的区别

- `add`：直接叠加一个 Fragment，原 Fragment 不会销毁，其生命周期不走 `onPause/onStop`。
>  **Fragment** 只是 Activity 内部的一个 View 层级结构，add 新 Fragment 时旧 Fragment 依然保留在层级中，且宿主 Activity 仍处于 `Resumed` 状态，所以旧 Fragment 也会保持 `Resumed`。
- `replace`：移除旧的再加新的。旧 Fragment 会走 `onDestroyView`，如果没被加到回退栈，还会走 `onDestroy`。

## Activity 和 Fragment 的通信方式？Fragment 之间如何进行通信？

1. 初始化传参 (Activity → Fragment)
    **setArguments(Bundle)**：最基础、最稳健。
2. 双向实时通信 (Fragment ↔ Activity / Fragment)
   **共享 ViewModel + LiveData (首选)**：
    - **优势**：生命周期安全、代码简洁、支持复杂数据流。

   **接口回调 (经典)**：
    - **优势**：逻辑直观，适合简单的事件通知。

## 为什么使用 Fragment.setArguments(Bundle) 传递参数，而不是构造函数？

在 Fragment 重建时，通过 setArguments 设置的参数会被系统自动保存并在重建时恢复，而构造参数会丢失。

## FragmentPageAdapter 和 FragmentStatePageAdapter 区别

FragmentPagerAdapter (视图销毁，实例保留)

> 只销毁 Fragment 的视图，但保留实例在内存中。这种方式适合页面较少的场景。

FragmentStatePagerAdapter (完全销毁，状态保存)

> 完全销毁 Fragment 实例，但在销毁前会保存其状态。这种方式适合页面较多或动态生成的场景。

目前官方已经废弃了它们，转而推荐使用 **ViewPager2**。ViewPager2 统一使用 **FragmentStateAdapter**。

## Fragment 懒加载

实现懒加载的核心目标是：**只有当 Fragment 对用户可见，且视图已创建，且是第一次加载时，才触发数据请求**。

**add + show/hide 模式**，每个 Fragment 第一次加载会走 `onResume`，后续切换会走 `onHiddenChanged`，在 `onHiddenChanged` 和 `onResume` 中分别使用`isFirstLoad` 标记位，防止重复加载。

> show/hide 方法控制 Fragment 时，Fragment 生命周期将不再执行，通过 onHiddenChanged 回调监听切换事件。

show/hide 模式懒加载公式：`onResume` (配合 `!isHidden`) + `onHiddenChanged` (配合 `!hidden`) + `isFirstLoad` 标记位。

**Fragment + ViewPager2 模式**，ViewPager2 默认使用了 `setMaxLifecycle` 机制，只有当前可见的 Fragment 才会进入 `RESUMED` 状态，不可见的 Fragment 会被限制在 `STARTED` 状态。

> 所以直接在 `onResume` 中判断 `isFirstLoad` 即可实现懒加载。

两种模式 isFirstLoad 使用后需要置为 false。

## ViewPager2 与 ViewPager 区别

ViewPager2 是对 ViewPager 的彻底重构，最本质的变化是它**基于 RecyclerView 实现**。

带来了三个核心优势：
第一，**性能更强**，它复用了 RecyclerView 的 ViewHolder 机制和 `DiffUtil` 局部刷新；  
第二，**功能更全**，原生支持垂直滑动和 RTL 布局；  
第三，**懒加载更简单**，它通过 `setMaxLifecycle` 确保只有当前可见 Fragment 才会触发 `onResume`。

## ViewPager 如何实现无限循环

方案 A：伪无限循环(设置最大值)

- **做法**：`getCount()` 返回 `Integer.MAX_VALUE`，初始位置设在中间 `MAX_VALUE / 2`。
- **优点**：实现极其简单。
- **缺点**：虽然理论上滑不到头，但并不是真正的循环，初始位置计算稍显暴力。

方案 B：首尾添加辅助页(真正的循环)

- **做法**：
    1. 假设有 3 张图 (1, 2, 3)，在首尾各加一张，变为：**(3), 1, 2, 3, (1)**。
    2. 当滑动到最后的 (1) 时，静默跳转（`setCurrentItem(1, false)`）到真正的 1。
    3. 当滑动到最前的 (3) 时，静默跳转到真正的 3。
- **优点**：真正的无限循环，用户感知不到跳转。
- **缺点**：逻辑稍复杂，需要处理好 `onPageScrollStateChanged` 的跳转时机。

## **ViewPager2 怎么禁止用户滑动？**

设置 setUserInputEnabled(false)。

## 动画有哪几种类型，区别是什么

帧动画

*   通过顺序播放一系列图片来实现动画效果，使用 `AnimationDrawable` 实现，如果图片过多、过大，容易导致 `OOM`，复杂的帧动画通常推荐用 **Lottie** 或 **SVGA** 替代。

补间动画

*   它通过不断调用 `View.draw()` 并应用 **Transformation(变换矩阵)** 来实现。它改变的是 View 的**绘制位置**，而不是 View 的**真实位置**。包括位移、缩放、旋转、透明四种效果。

属性动画

*   通过反射不断调用对象的 `setXXX()` 方法来修改属性值，核心类是 `ValueAnimator` 和 `ObjectAnimator`。

## 补间动画和属性动画的区别

- 视觉和真实的区别(核心)。补间动画只是改变显示效果，不会改变 View 的属性，而属性动画会改变对象的属性。

- 作用对象不同。补间动画只能作用在 View 上，属性动画可以作用在任意对象上。

- 扩展性不同。补间动画只能实现位移、缩放、旋转和透明度四种动画操作，而属性动画支持自定义 **Interpolator(插值器)** 和 **TypeEvaluator(估值器)**。只要对象有 `set` 和 `get` 方法，就能做动画。

在现代开发中，除非是极其简单的 View 变换，否则优先使用属性动画。而对于复杂的业务动画，考虑使用 **Lottie** 或 **SVGA** 实现。

## **属性动画会导致内存泄漏吗？**

**会**。如果设置了无限循环动画(`INFINITE`)，在 Activity 销毁时没有调用 `animator.cancel()`，由于 Animator 持有 View 的引用，而 View 持有 Activity 的引用，会导致 Activity 无法被回收。

## ObjectAnimator 和 ValueAnimator 两种属性动画的区别

**ValueAnimator** 是属性动画的核心，它只负责根据时间曲线计算数值。它不与任何对象绑定，开发者需要**通过 `onAnimationUpdate` 监听器手动将数值应用到目标上**。它的优点是**高度灵活**，适合处理**复杂的逻辑或非属性的数值变化**。

**ObjectAnimator** 则是对 `ValueAnimator` 的封装。它通过**反射机制**，根据传入的属性名自动调用对象的 `set` 方法来更新状态。它的优点是**代码简洁**，是开发中最常用的动画实现方式。

如果只是简单的 View 变换（如透明度、位移），优先使用 `ObjectAnimator`；如果需要在一个动画循环里同时操作多个不相关的对象，或者对象没有提供 `set` 方法，选择 `ValueAnimator`。

## Activity/Fragment 跳转动画的实现方式

### Activity 跳转动画

在 `startActivity()` 或 `finish()` 之后立即调用  `overridePendingTransition`

```java
// 在 A 中跳转到 B
Intent intent = new Intent(A.this, B.class);
startActivity(intent);
overridePendingTransition(R.anim.enter_alpha, R.anim.exit_alpha);
```
- **参数含义：**
    - `enterAnim`: 进入页面的动画（B 页面如何进来）。
    - `exitAnim`: 退出页面的动画（A 页面如何离开）。
- **注意：** 在 Android 14 (API 34) 中，此方法已被废弃，建议使用 `overrideActivityTransition`。
###  Fragment 跳转动画

 在切换 Fragment 的事务中设置 `FragmentTransaction.setCustomAnimations`
 
```java
parentFragmentManager.beginTransaction()
    .setCustomAnimations(
        R.anim.slide_in,  // B 进入
        R.anim.fade_out,  // A 退出
        R.anim.fade_in,   // 返回时：A 进入
        R.anim.slide_out  // 返回时：B 退出
    )
    .replace(R.id.container, fragmentB)
    .addToBackStack(null)
    .commit()
```

## TimeInterpolator 插值器

用于控制动画的执行速率。解决的是 **“快慢”** 问题。它将“时间流逝的百分比”转变为“动画进度的百分比”

Android 系统提供了一些内置的插值器，LinearInterpolator（匀速）、AccelerateDecelerateInterpolator（先加速后减速）等

可以通过实现 TimeInterpolator 接口来自定义插值器

```java
public class MyInterpolator implements TimeInterpolator {
    @Override
    public float getInterpolation(float input) {
        // 入参 input 是匀速流逝的时间，返回值为 fraction，提供给估值器计算使用。
        return input; 
    }
}
```

## TypeEvaluator 估值器

解决的是 **“具体数值”** 问题。它将“动画进度的百分比”转变为“具体的属性值”。

Android 内置了几种实现：
- IntEvaluator: 用于计算整数值的变化。
- FloatEvaluator: 用于计算浮点数值的变化。
- ArgbEvaluator: 专门用于颜色值（ARGB）的插值计算，能够平滑地在两种颜色间过渡。

**自定义 TypeEvaluator**

1.创建类并实现 `TypeEvaluator<T>` 接口：T 是你想要进行插值计算的数据类型。
2.重写 evaluate 方法。
3.应用自定义 TypeEvaluator。
>在 `evaluate` 方法中，最基本的线性计算逻辑是：  
`result = startValue + fraction * (endValue - startValue)`

## 图片宽高和图片分辨率的关系是什么

在计算机图形学中，我们需要区分三个概念：

1. **像素尺寸 (Pixel Dimensions)：** 图片的宽度和高度（例如 800px × 600px）。它决定了图片的**数据量**。
2. **物理尺寸 (Physical Size)：** 图片在屏幕或纸张上显示的实际大小（例如 5英寸 × 3英寸）。
3. **像素密度 (PPI/DPI)：** 每英寸包含的像素数量。**它是连接像素尺寸和物理尺寸的桥梁**。

它们之间有一个核心公式：

> **像素尺寸 = 物理尺寸 × 像素密度 (PPI)**

**像素尺寸是绝对的，而物理大小是相对的**。同一张图片，在像素密度越高的屏幕上，显示的物理面积就越小，但画面越细腻

## 图片的大小与加载图片时所占用的内存有关系吗

图片在内存中占用的空间与它在磁盘上的文件大小(压缩包大小)**没有直接关系**，而是由图片**分辨率**和**像素格式**决定的，图片在磁盘上通过 JPEG 或 PNG 算法进行了压缩，但显示时必须解压成位图。 在实际开发中（如 Android/iOS），如果显示区域比原图小，我们会进行“采样缩放”（Downsampling），只加载缩放后的像素到内存中，从而节省空间。

内存占用的计算公式 = **图片实际加载的宽 × 图片实际加载的高 × 每像素字节数**。

**内存占用 = (原始宽 × 缩放比例) × (原始高 × 缩放比例) × 每像素字节数**。

缩放比例 = 设备密度 / 资源目录密度。网络图片**没有资源目录，系统不缩放(1:1 加载)**。

## 质量压缩图片后，其加载到内存中的大小是不变的吗

质量压缩只是改变了图片在**磁盘上**的压缩率（即文件大小，KB）。它的原理是丢弃掉图像中的一些视觉细节来换取更高的压缩比，从而减小 KB 数。但是，一旦这张图片被解码成 Bitmap 加载到内存中，系统依然会按照图片的**原始宽高**和**指定的像素格式**（如 ARGB_8888）来分配内存空间。

## JPEG、PNG、WEBP 三种图片格式有什么区别

这三种格式的选择本质上是在**压缩率、透明度、解码性能**之间做权衡。

1. **JPEG** 是有损压缩，不支持透明，但兼容性最好，解码最快，适合复杂的摄影图。
2. **PNG** 是无损压缩，支持透明，边缘清晰，适合图标和文字，但体积最大。
3. **WebP** 支持有损/无损和透明，体积比 JPEG 还要小 30% 左右。

在 Android 工程中基本推行 **WebP 全量化**。但 WebP 的解码算法更复杂，对 CPU 的消耗比 JPEG 高。

最新的 **AVIF** 压缩率比 WebP 还要高 20% 以上，是未来的趋势，目前 Android 12 及以上版本已经原生支持了。

## Android ImageView 的 layout_width 和 layout_height 设为 200dp/200dp，就表示它的分辨率是 200X200 吗

不，ImageView 的 200dpX200dp 只是定义了一个"容器"的大小，它并不会自动改变图片的分辨率。

1.  200dp 在高清屏上(如 3x)会被转换为 600px。但如果你直接加载一张 2000px 的大图，Android 默认依然会在内存中创建一个完整的 2000px 的 Bitmap，这会导致严重的内存浪费甚至 OOM。
2. Glide 会自动获取 ImageView 的 `layout_width/height`（即那 200dp 转换后的像素值）。它在解码图片前，会计算出一个**采样率（inSampleSize）**，只从原图中读取必要的像素点。即使原图是 2000px，Glide 最终加载进内存的 Bitmap 可能只有 600px 左右。

## 什么是采样率，为什么重新采样可以减少图片内存占用

重新采样本质上是**改变图片的像素总数**。

在 Android 开发中，它主要通过 `inSampleSize` 实现。它改变的是图片的**像素分辨率**和**内存占用**。

它的核心意义在于：**让 Bitmap 的分辨率去适配 View 的物理像素大小**。通过在解码阶段丢弃多余的像素信息，可以成倍地降低内存开销。像 Glide 这样的库，通过自动计算 View 尺寸并进行精准的重新采样，才保证了我们在加载大量高清图时依然能保持丝滑且不崩溃。

Glide 结合了 **倍数缩放(1)**、**精准缩放(2)** 两种方式:

1. 使用 `inSampleSize` 将大图解码成一个**接近**目标尺寸但略大于它的 Bitmap。这一步保证了内存不会溢出。
2. 使用 `createScaledBitmap` 将这个稍微大一点的 Bitmap 裁剪或拉伸到 ImageView 的**精确像素尺寸**。

## Glide into 传递几种 Target 的区别

在 Glide 4 中，这三者的区别主要在于**应用场景**和**资源安全性**：

1. **`SimpleTarget`** 已经被废弃了，因为它容易引发内存泄漏和资源复用问题。
2. **`CustomTarget`** 适用于**非 View 展示场景**（比如后台下载图片处理）。使用它时**必须手动指定尺寸**，**并且一定要在 `onLoadCleared` 中释放对 Bitmap 的引用**，否则会导致 Bitmap 复用冲突显示错乱或程序崩溃。
3. **`CustomViewTarget`** 是为**自定义 View** 量身定制的。它的优势在于能**自动测量 View 的大小进行采样**，并且能监听 View 的 Attach/Detach 状态。当 View 被销毁或移除时，它会自动取消加载，是处理自定义 View 图片加载最安全的方式。

简单来说，**要拿数据用 `CustomTarget`，要给自定义 View 显示用 `CustomViewTarget`**。

## 像素格式 ARGB_8888、RGB565 有什么区别

ARGB_8888 和 RGB565 的本质区别在于**每个像素占用的内存大小**。

ARGB_8888 每个像素占 **4 字节**，支持透明度，色彩最细腻，是目前的系统默认格式。

RGB565 每个像素只占 **2 字节**，内存直接减半。它不支持透明度，且由于每种颜色的色阶较少，在显示渐变色时可能会有‘色彩断层’。之所以叫 565，是因为人眼对绿色更敏感，所以给绿色分配了 6 位。

在优化内存时，如果一张图不需要透明度(比如用户头像、照片预览)，可考虑将其解码格式设为 RGB565，这样能瞬间释放一半的 Bitmap 内存压力。

## Glide into 方法直接传递 View 和传递 Target 有什么区别，使用场景是什么

`into` 全自动模式
- 自动获取 View 宽高，重新采样。
- 自动监听 View 生命周期，当 View 被销毁时，加载任务自动取消。
- 自动设置资源， 加载成功后，它会自动设置资源到图片上。
- 自动处理回收，自动处理 `onLoadCleared`，确保旧的 Bitmap 安全回到复用池。

`Target` 手动定制模式。

**如何选择 into 传递什么对象**

 **场景 A：标准 UI 显示**
- **需求：** 图片直接显示在 `ImageView` 中。
- **选择：** **`into(ImageView)`**。
- **理由：** 最简单、最安全、内存管理最自动化。

**场景 B：自定义 UI 绘制**
- **需求：** 图片显示在自定义 View 中(比如通过 `onDraw` 绘制），或者需要监听 View 的生命周期。
- **选择：** **`into(CustomViewTarget)`**。
- **理由：** 它能自动测量 View 尺寸，且能随 View 的 Attach/Detach 自动开始/停止加载。

**场景 C：纯数据处理 / 非 View 场景**
- **需求：** 只需要拿到 Bitmap 对象去做处理（如保存文件、滤镜加工、显示在通知栏）。
- **选择：** **`into(CustomTarget)`**。
- **理由：** 它最轻量，不强制绑定 View。但记得手动传尺寸和处理 `onLoadCleared`。

## Glide 图片缓存策略是什么

当 Glide 加载一个 URL 时，它会按以下顺序找图：

1. **Active Resources (活动资源)：** 检查当前是否有页面正在显示这张图。如果正在显示，直接从这个弱引用集合中获取。这保证了同一张图在多个地方显示时，内存中只有一份。
2. **Memory Cache (内存缓存/LRU)：** 如果活动资源里没有，去 LRU 缓存里找。这里存放的是最近使用过但当前没在显示的图片。
3. **Disk Cache - Resource (资源磁盘缓存)：** 如果内存没有，去磁盘找。这里存的是**已经根据 ImageView 大小缩放、转换过**的图片。直接加载它最快，不需要重新计算。
4. **Disk Cache - Data (原始磁盘缓存)：** 如果上面没有，找**原始下载的图片文件**。拿到后需要重新进行缩放和解码。
5. **Network (网络下载)：** 以上全无，才去网络下载。

## Bitmap 的压缩方式

### 磁盘大小压缩

**质量压缩**

```java
  private Bitmap compressWithQuality(Bitmap bitmap, int quality) {
      ByteArrayOutputStream byteArrayOutputStream = new ByteArrayOutputStream();
      // 把压缩后的数据存放到 ByteArrayOutputStream 中
      bitmap.compress(Bitmap.CompressFormat.JPEG, quality, byteArrayOutputStream);
      byte[] bytes = byteArrayOutputStream.toByteArray();
      Bitmap result = BitmapFactory.decodeByteArray(bytes, 0, bytes.length);
      return result;
  }
```

通过降低图片位深和透明度(丢弃部分像素信息)来减小**文件大小**，常用在上传限制大小的场景，**PNG 是无损压缩**，设置 `quality` 无效。

**格式转换**

将 PNG 转换为 WebP。

### 内存占用压缩

**重新采样**

在图片**加载进内存之前**，通过设置 `BitmapFactory.Options.inSampleSize` 来减少像素点。

如果 `inSampleSize = 2`，则宽变成 1/2，高变成 1/2，总像素变成 1/4，内存占用也变成 1/4。

流程:
1. `inJustDecodeBounds = true` 获取原始宽高。
2. 计算 `inSampleSize`。
3. `inJustDecodeBounds = false` 真正加载。

**像素格式压缩 (RGB_565)**

减少图片单位像素所占的字节数，减少内存大小

**缩放压缩 createScaledBitmap**

图片**已经加载到内存后**，通过矩阵变换生成一张新的、尺寸更小的图片，因为是"后处理"，如果原图极大，在调用缩放方法之前可能就已经 OOM 了。

```java
private Bitmap compressWithCreatedScaledBitmap(Bitmap bitmap, int dstWidth, int dstHeight) {
 Bitmap result = Bitmap.createScaledBitmap(bitmap, dstWidth, dstHeight,  true); 
 return result;
}
```

## LruCache & DiskLruCache

LruCache 是内存缓存，基于 LRU 算法，利用了 `LinkedHashMap` 的**访问顺序(accessOrder)特性**。当缓存达到预设的内存上限时，会自动移除链表头部的最近最少使用的对象。如果是缓存 Bitmap，必须重写 `sizeOf()`方法返回 `bitmap.getByteCount()`，表示每张图占用的内存大小，否则缓存大小计算会出错，导致 OOM。

DiskLruCache 是磁盘缓存，不直接属于 Android SDK，但是 Google 官方推荐的磁盘缓存方案。

## 图片文件夹加载优先级

Android 系统定义的屏幕像素密度基准值是 160dpi，该基准值下 1dp 就等于 1px，依此类推 320dpi 下 1dp 就等于 2px

记载图片时根据设备的分辨率先去对应 DPI 的文件夹寻找，如果该文件夹内没找到，优先从**高密度**文件夹寻找

![image](https://raw.githubusercontent.com/V-zhangyunxiang/PicCloud/refs/heads/master/data/%E5%88%86%E8%BE%A8%E7%8E%87%20dpi.png) 

例如对于 320dpi 的设备来说，应用在选择图片时就会优先从 `drawable-xhdpi` 文件夹拿，如果该文件夹内没找到图片，就会依照 `xxhdpi -> xxxhdpi -> hdpi -> mdpi -> ldpi` 的顺序进行查找，优先使用高密度版本，然后从中选择最接近当前屏幕密度的图片资源

## MVC & MVP & MVVM 介绍下概念

MVC(Model-View-Controller)-**传统模式**

- **Model**：数据模型与业务逻辑。
- **View**：XML 布局文件。
- **Controller**：Activity/Fragment。

Activity 既负责 View 的显示，又负责 Controller 的逻辑。这导致 **Activity 代码极其臃肿，V 和 C 耦合严重**。

MVP(Model-View-Presenter)-**接口驱动模式**

- **View**：Activity/Fragment 只负责 UI 显示。
- **Presenter**：中间人，通过**接口**分别与 View 和 Model 通信。
- **Model**：提供数据。

通过 Presenter + DataManager 组合将 UI 展示和业务逻辑分离，P 层持有 View 和 DataManager 层的对象，DataManager 层持有 Model 层的接口对象。缺点是每个页面都要定义一堆 IView、IPresenter 接口。

MVVM(Model-View-ViewModel)-**数据驱动模式**

- **Model**：数据源(Repository)。
- **View**：Activity/Fragment，通过 **观察者模式** 订阅数据。
- **ViewModel**：持有 UI 状态和业务逻辑，**不持有 View 的引用**。

使用 ViewModel 代替 Presenter，管理 UI 状态和业务逻辑，View 通过 LiveData 等方式订阅 ViewModel 的数据源，当数据发生变化时，ViewModel 通知 View 刷新视图，不持有 View 引用，低耦合且自动管理生命周期。

## APK 打包流程

1. **AAPT2** 负责编译资源并生成 `R.java` 和资源索引表。
2. Java 或 Kotlin 源码被编译成 `.class` 字节码。
3. 使用 **R8** 工具将 `.class` 转为 **`.dex`** 的同时，完成代码压缩、混淆和优化。
4. 将所有 dex、资源和 so 库打包成初始 APK。
5. 先通过 **zipalign** 进行字节对齐以优化内存性能，再使用 **apksigner** 进行签名。

## D8/R8 区别是什么，有关联吗

D8 和 R8 是 Android 构建流程中的两个核心工具，协同工作以优化 APK 的构建速度和输出质量。

- **D8**：Dex 编译器。将 Java 字节码（.class）转换为 Dalvik 可执行格式（.dex）。它替代了旧的 dx 工具，具有更快的编译速度和更小的 Dex 体积，并支持 Java 8 语言特性。
- **R8**：代码资源缩减、混淆和优化工具。**它将 D8 的 Dex 转换功能与代码优化/混淆整合在了一起**，实现更小的 APK 体积、更快的运行速度、更强的代码安全性，替代传统的 `ProGuard`。

getDefaultProguardFile('proguard-android-optimize.txt') : AGP 提供的默认混淆规则（位于 Android SDK 目录），包含通用优化规则（如保留 Android 系统类、四大组件），无需修改。

proguard-rules.pro：项目自定义混淆规则文件（位于模块根目录），用于保留业务类、第三方库类。

## Android 签名机制的作用，V2 相比于 V1 签名机制的变化

Android 的签名机制是用来确保应用程序的完整性和可靠性的。

- V2 签名是对**整个 APK 文件的二进制内容**进行校验，任何改动都会导致签名失效。V1 **校验范围不完整**，只保护文件内容，不保护 ZIP 容器的元数据。
- V2 签名直接校验**整个文件的哈希值，无需解压**，安装速度显著提升。V1 需要解压 APK 逐个校验文件，安装速度慢。

## Android 系统启动流程

1. Linux 内核启动并开启 **init 进程**。
2. init 启动 **Zygote**，Zygote **预加载**系统资源，并通过 **Socket** 机制监听孵化请求。
3. Zygote 孵化 SystemServer，SystemServer 初始化 AMS 等多个系统服务。
4. 当 AMS 检测到系统就绪后，**它会通过 Zygote 孵化出第一个 App 进程-Launcher(有系统权限)**，展示桌面。

## Zygote 的 IPC 通信为什么使用 socket 而不用 binder

 Binder 通信需要线程池支持， fork 操作在多线程环境可能会出现死锁，Socket 单线程通信在孵化时更简单可靠。

## 孵化应用进程为什么不交给 SystemServer 来做，而专门设计一个 Zygote

- **性能优化**。Zygote 在启动时就预加载了大量的系统资源，应用进程可以通过 fork 从 Zygote 中快速创建，避免重复加载资源，提高了性能。
- **规避多线程死锁风险**。`SystemServer` 是一个**拥有几十个线程的复杂进程**，在多线程环境下执行 `fork` 极易导致子进程因无法获取父进程中未释放的锁而产生死锁。

## 什么是序列化，为什么需要序列化和反序列化

**概念**

序列化是将**内存对象**转化为**可传输或可存储格式**的过程。

## Serializable 和 Parcelable 的区别

**Serializable** 是 Java 序列化方式，基于反射实现，虽然实现简单，但性能开销大，产生大量临时对象会导致频繁的 GC。优点是稳定性高，适合持久化存储。

**Parcelable** 来自 Android SDK，在内存中读写，性能优于 Serializable，适合 Activity 间传参或跨进程通信。但由于与 Android 版本耦合不适合持久化存储。

## 什么是 serialVersionUID，为什么要显示指定 serialVersionUID 的值

serialVersionUID 用来判断序列化对象是否一致。

当没有指定 serialVersionUID 的值的时候，JVM 会根据类结构自动生成 serialVersionUID，**增加或删除了一个字段**，自动生成的 ID 就会改变。反序列化旧数据时，系统发现 ID 不一致，会直接抛出 **`InvalidClassException`**。

## Art & Dalvik 及其区别

Art 和 Dalvik 是两种不同的运行时环境

4.4.4 以前，Android 使用 Dalvik 虚拟机，**应用的每次运行都需要即时编译**，安装速度快。缺点是 CPU 使用频率高，应用响应速度慢

5.0 开始，Android 使用 ART 虚拟机，**应用在首次安装时用就将字节码转换为机器码**，避免了后续重复编译，降低了 CPU 使用频率，应用响应速度快，已成为主流。缺点是安装时间更长、存储空间占用更大

## 热修复原理

Android 类加载器 `PathClassLoader` 继承自 `BaseDexClassLoader`，其内部维护了一个 `DexPathList` 对象。`DexPathList` 中包含一个 `Element[] dexElements` 数组，每个 `Element` 对应一个 Dex 文件。需要加载一个类时，`PathClassLoader` 会遍历 `dexElements` 数组，一旦在某个 Dex 中找到类，立即返回，**停止后续遍历**。

**修复过程**

- 将修复好的类打包成一个单独的 Dex 文件（补丁 Dex）。
    
- 通过反射获取当前 `PathClassLoader` 的 `dexElements` 数组。
    
- 将补丁 Dex 对应的 `Element` 插入到数组的**最前面**。
    
- 这样，当系统再次加载有问题的类时，会优先在补丁 Dex 中找到修复后的版本，从而屏蔽旧的错误类，实现“修复”。

## 什么是模块化和组件化

见[[Android 组件化知识点#模块化&组件化]]

## 项目仓库 **Mono-Repo(单仓)** 和 **Multi-Repo(多仓)** 的应用场景，怎么选择

- **Mono-Repo**
   所有项目代码(多个模块)都存放在一个统一的代码仓库中，通过构建工具(如 Gradle）的 `:module-name` 进行源码依赖，一次提交可以跨多个模块进行修改。
 - **Multi-Repo**
   每个独立的模块都拥有自己单独的代码仓库，通过远程二进制依赖各仓库组件，每个模块有自己独立的版本和发布节奏。
   
建议采用“**主干 Mono-Repo + 外部依赖**”的模式。
 - 将 **稳定、变更不频繁、被多个项目使用** 的底层库放到独立的 Multi-Repo 中，以二进制形式依赖。    
- 将 **当前 App 强相关、高频变更** 的业务组件和模块放在一个主 Mono-Repo 中，使用源码依赖。
   
## ARouter 等路由通信的原理是什么 

1. 在**编译期**利用 APT 生成路由映射表。
2. 在**运行期**通过**分组加载机制**将映射关系存入内存。
3. 发起跳转时，它会**根据路径匹配到目标 Class**，并支持通过**拦截器**实现全局的权限控制。
> 为了防止一次性加载几千个路由导致启动卡顿，ARouter 采用了**分组逻辑**。只有当你跳转到某个组，才会加载该组下的所有路由信息。

## Jetpack 架构组件(AAC)

Jetpack AAC 组件是实现 MVVM 架构的官方标准方案。

     MyViewModel model = ViewModelProvider.of(this).get(MyViewModel.class);

**LiveData**

**作用**：感知生命周期的可观察数据容器。

**特点**

- 只有当观察者的状态是 `STARTED` 或 `RESUMED` 时，它才会发送数据。
- 生命周期进入 `DESTROYED` 时，它会自动移除观察者，**彻底杜绝内存泄漏**。

**ViewModel**

**作用**：存储 UI 相关数据，且不受配置更改影响。

**特点**

- **不能持有 View 或 Activity 的引用**。如果需要 Context，应继承 `AndroidViewModel` 使用 `getApplication()`。

**LifeCycle**

**作用**：将生命周期状态抽象为 **State**(状态)和 **Event**(事件)，通过观察者模式让普通类也能感知 Activity 的状态。

**特点**

- **LifecycleOwner**：被观察者（Activity/Fragment）。
- **LifecycleObserver**：观察者。


**使用示例**
### 1. ViewModel + LiveData (数据层)

`CounterViewModel` 负责持有数据和业务逻辑。

```kotlin
class CounterViewModel : ViewModel() { 
// 1. 定义私有的 MutableLiveData，防止外部随意修改 
private val _count = MutableLiveData<Int>() 
// 2. 暴露只读的 LiveData 给外部观察 
val count: LiveData<Int> get() = _count 

init { 
   _count.value = 0 // 初始化 
} 

fun increment() { 
// 3. 修改数据（如果在子线程用 postValue）
  _count.value = (_count.value ?: 0) + 1 
 } 
}
```

### 2. Lifecycle (生命周期监听层)

```kotlin
// 实现 DefaultLifecycleObserver 接口
class MyTimerObserver : DefaultLifecycleObserver {
    override fun onStart(owner: LifecycleOwner) {
        // 当 Activity 启动时，开始计时逻辑
        Log.d("Lifecycle", "计时器开始...")
    }

    override fun onStop(owner: LifecycleOwner) {
        // 当 Activity 停止时，自动暂停计时，防止内存泄漏
        Log.d("Lifecycle", "计时器暂停...")
    }
}
```

### 3.Activity 串联

```kotlin
class MainActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        // --- Lifecycle 串联 ---
        // 将观察者绑定到当前 Activity 的生命周期
        lifecycle.addObserver(MyTimerObserver())

        // --- ViewModel 串联 ---
        // 获取 ViewModel 实例（屏幕旋转时，此实例不会销毁）
        val viewModel = ViewModelProvider(this).get(CounterViewModel::class.java)

        // --- LiveData 串联 ---
        // 观察数据变化。'this' 作为 LifecycleOwner 传入
        // 只有在 Activity 活跃时（Started/Resumed）才会收到回调
        viewModel.count.observe(this) { newCount ->
            // 自动更新 UI，无需手动判空或检查 Activity 是否还在
            findViewById<TextView>(R.id.tv_count).text = "当前计数: $newCount"
        }

        // 按钮点击触发逻辑
        findViewById<Button>(R.id.btn_add).setOnClickListener {
            viewModel.increment()
        }
    }
}
```

## Android 的 16KB so 升级是什么意思，如何适配

NDK 提供的 **C++ 标准库（libc++）有两种分发和链接形式**。

- **`c++_static` (静态链接)**：会把 C++ 标准库的代码**完整地打包**进你生成的**每一个** `.so` 文件里。
    
- **`c++_shared` (动态链接)**：你的 `.so` 文件**只保留对外部标准库的引用**，而真正的标准库代码会以独立的 `libc++_shared.so` 文件形式，在 App 打包时一并放入 APK。

使用 `c++_shared` 则能确保整个 App 进程**只有一份** C++ 标准库实例。16KB 适配的“检查对象”是所有需要被系统动态加载的 `.so` 文件，而 .so 动态库由系统的 `dynamic linker`（动态链接器）在运行时加载。

**什么是“16KB so 升级”？**

在 Linux 内核（Android 的基础）中，内存是以“页”为单位进行管理的。过去 15 年，Android 设备一直固定使用 **4KB** 的页面大小。

- **升级含义**：所谓的“16KB so 升级”，是指开发者必须重新编译应用中的 Native 动态链接库（`.so` 文件），使其在内存中按照 **16KB（16384 字节）** 的边界进行对齐。
- **核心目的**：
    1. **性能飞跃**：根据 Google 实测，16KB 页面可使应用启动速度平均提升 **3.16% - 30%**，系统整体响应效率提升 **5% - 10%**。
    2. **降低开销**：减少了 CPU 管理内存页表（TLB）的频率，显著降低了高负载下的功耗。
- **强制时间线**：自 **2025 年 11 月 1 日**起，所有提交至 Google Play 且针对 Android 15+ 的新应用和更新，**必须**支持 16KB 页面大小，否则将无法上架或在现代设备上崩溃
---
**哪些应用需要适配？**

1. **纯 Java/Kotlin 应用**：如果你的项目不包含任何 `.so` 文件，且不依赖包含 Native 代码的第三方 SDK，则**无需手动适配**，系统会自动处理。
2. **含 Native 代码的应用**：只要你的项目中 `lib/` 目录下存在 `.so` 文件（无论是自己写的 C/C++ 代码，还是集成的第三方 SDK 如 FFmpeg、OpenSSL、地图 SDK 等），都**必须适配**16KB。
---

**如何进行 16KB 适配？**

适配工作主要分为 “**编译 + 打包对齐**” 和 “**代码逻辑修正**” 两个部分：

**1.升级构建环境与工具链**
   1. **NDK 版本**：**r27 或更高版本，已经将 16KB 对齐作为默认编译选项**，无需再手动添加任何链接器参数。
   2. **Android Gradle 插件 (AGP)**：升级至 **8.5.1 或更高版本，在打包时会自动将未压缩的 `.so` 文件按 16KB 边界进行 ZIP 对齐**。

**两者是缺一不可的**：NDK 负责生成“合格”的 `.so` 文件，AGP 负责把“合格”的文件放到 APK 中“合格”的位置。

**2.修改编译配置（针对自己的代码）**

你需要告诉链接器（Linker）使用 16KB 的最大页面大小。

- **CMake 项目**：在 `CMakeLists.txt` 中添加以下标志：
```java
# 强制 16KB (16384 字节) 对齐
set(CMAKE_SHARED_LINKER_FLAGS "${CMAKE_SHARED_LINKER_FLAGS} -Wl,-z,max-page-size=16384")
```
- **ndk-build 项目**：在 `Android.mk` 中添加：
```java
LOCAL_LDFLAGS += -Wl,-z,max-page-size=16384
```

**3.修正 Native 代码中的硬编码假设**

检查 C/C++ 源码中是否存在对页面大小为 `4096` 的硬编码。

- **错误做法**：直接使用 `4096` 或 `PAGE_SIZE` 宏进行内存偏移计算。
- **正确做法**：使用系统函数动态获取页面大小。
```c++
// 推荐方式
long pageSize = sysconf(_SC_PAGESIZE); 
// 或者
int pageSize = getpagesize();
```
 
 **4.更新第三方 SDK**

这是最难控制的一环。需要检查项目中所有的第三方 `.so` 库。如果它们未进行 16KB 对齐，应用在 16KB 模式下会报 `dlopen failed` 错误，需要联系 SDK 供应商获取已适配 16KB 的新版本，或者寻找开源库的最新源码重新编译。

## 从 android.support  迁移到 AndroidX 如何适配
### 什么是 AndroidX？

**AndroidX**（Android Extension Library）是 Google 推出的一套用于替代旧版 `android.support`（Support 库）的全新开源架构库，它是 Android Jetpack 的核心组成部分。

要理解 AndroidX，我们需要先了解它的“前身”——**Support 库**：
*   **历史包袱**：早期 Android 系统版本碎片化严重，为了让新功能（如 Material Design、Fragment 等）能在老版本手机上运行，Google 推出了 `android.support.v4`、`v7` 等兼容库。但随着时间推移，Support 库的命名变得极其混乱(例如 v7 库实际上早就要求最低 API 14 了)，且所有库的依赖版本必须严格一致，导致开发者经常遭遇版本冲突。
*   **AndroidX 的诞生**：为了彻底解决这些问题，Google 对 Support 库进行了全面重构和整理，推出了 **AndroidX**。
*   **核心优势**：
    1.  **包名统一**：所有类库的包名统一从 `android.support.*` 变更为 `androidx.*`，结构更加清晰。
    2.  **独立版本控制**：AndroidX 中的每个库（如 `androidx.fragment`、`androidx.recyclerview`）都可以独立更新和维护，不再强制要求所有库版本号一致。
    3.  **官方唯一主推**：**Support 库在版本 28.0.0（对应 Android 9.0）之后已经彻底停止更新**，所有的新功能、新组件（如 Compose、Room、ViewModel 等）全部只在 AndroidX 中提供。

### 如何从 Support 库迁移到 AndroidX？

如果你的老项目仍在使用 `android.support`，迁移过程虽然涉及面广，但 Google 提供了非常完善的自动化工具。请按照以下 4 个核心步骤进行适配：

**1.升级编译版本 (前提准备)**

在迁移之前，必须确保你的项目编译目标版本足够高。打开项目底层的 `build.gradle` 文件，将 `compileSdkVersion`（或现代 AGP 中的 `compileSdk`）修改为 **28 或更高版本**（建议直接升级到当前最新的稳定版本，如 34 或 35），因为 AndroidX 的底层二进制文件是与 Support 28.0.0 对齐的。

**2.修改 gradle.properties 开启 AndroidX**

在项目的根目录下找到 `gradle.properties` 文件，添加以下两行极其关键的配置：
```properties
# 强制要求项目使用 AndroidX 相关的包，而非 Support 包
android.useAndroidX=true

# 开启 Jetifier 工具。它的作用是：如果你引入的第三方旧 SDK 还在使用 Support 库，
# 编译时它会自动将这些旧 SDK 里的 Support 引用动态替换为 AndroidX 的引用，但拖慢编译速度。
android.enableJetifier=true
```

**3.使用 Android Studio 一键迁移**

Android Studio 提供了官方的自动化重构工具，可以帮你完成 90% 以上的迁移工作：
1. 在 Android Studio 的顶部菜单栏中，依次点击 **`Refactor`** -> **`Migrate to AndroidX...`**。
2. 此时 IDE 会弹出一个提示框，强烈建议你勾选“备份项目为 Zip 文件”（以防迁移失败代码混乱）。
3. 点击 `Migrate` 后，IDE 会在底部弹出一个 `Refactoring Preview`（重构预览）窗口。
4. 点击 **`Do Refactor`**。IDE 会自动扫描全局代码，将所有的 `android.support.*` 导包替换为 `androidx.*`，并将 `build.gradle` 中的旧依赖替换为对应的 AndroidX 依赖。

## 框架原理

### OkHttp 源码流程

1.**创建 OkHttpClient 实例**

首先需要创建一个 OkHttpClient 实例。在构建过程中，可以通过 Builder 模式设置各种参数，如超时时间、缓存策略、拦截器等

2.**构建 Request 实例**

创建一个 Request 对象，它包含了请求的 URL、HTTP 方法（GET、POST 等）、请求头以及请求体等信息

3.**创建 Call 实例**

**使用 OkHttpClient 的 newCall 方法，将 Request 对象转换成一个 Call 对象**。Call 是一个抽象概念，代表一个待执行的 HTTP 请求。

4.**执行请求**

**Dispatcher** 调度器介入。

- **同步请求**: 通过调用 Call 对象的 execute 方法来执行请求，此方法会阻塞直到响应返回或者抛出异常

-  **异步请求**: 通过调用 Call 对象的 enqueue 方法来发起异步请求，当请求完成或失败时，Callback 的相应方法会被调用

5.**拦截器责任链**

OkHttp 使用责任链模式来组织拦截器，使得每个拦截器都能有机会处理请求或响应。

> 举例：我要请假先由主管审核，小于 3 天主管处理，主管设置了下一个处理人，大于 3 天主管处理不了则传递给经理审核，依次类推。

### OkHttp 的优势是什么？为什么底层用 Socket 而不是封装 HttpURLConnection？

**OkHttp 的优势**：连接池复用、拦截器链可扩展、支持 HTTP/2 和 WebSocket 等更多协议、超时和取消更精细、重试路由智能、跨平台行为一致。

**为什么底层用 Socket 而不是封装 HttpURLConnection**：因为 `HttpURLConnection` 本身也是用 Socket，但它把 Socket 藏起来了。OkHttp 要实现连接池、HTTP/2 多路复用、真正的取消、TLS 精细控制、拦截器扩展，就必须**自己持有并管理 Socket**。封装 `HttpURLConnection` 的话，上面这些能力一个都做不了。

### App Interceptor 和 Network Interceptor 区别

- **App Interceptor（应用拦截器）**：位于责任链最顶端。只会被调用一次，不关心重试或重定向。
- **Network Interceptor（网络拦截器）**：位于 `Connect` 和 `CallServer` 之间。如果发生重定向，它会被调用多次；它能看到最真实的、即将发往服务器的网络字节流。

### LeakCanary 源码流程

1. LeakCanary 监听 Activity/Fragment 的 onDestroy 生命周期，当组件销毁后，把该对象创建一个弱引用并关联到一个引用队列。
2. 在 5 秒或手动触发 GC 后，如果该对象仍未出现在引用队列中，系统就认为它发生了泄漏。
3. 当泄漏对象达到阈值，会触发一次堆转储并解析，计算出从 GC Roots 到泄漏对象的最短引用路径，生成一份详细的泄露报告。

## 性能优化(简约版)

### 内存

1. 防止内存泄露

   **根本原因是长生命周期对象持有短生命周期对象**。常见场景有:

- 长生命周期对象(如单例、静态变量)严禁持有 Activity Context，统一使用 `ApplicationContext`。
- 非静态内部类/匿名内部类默认持有外部类引用，将使得外部类无法被垃圾回收器（GC）回收，需改为**静态内部类 + 弱引用，并在外部类结束生命周期时，清空 Handler 内的消息队列**或**在外部类结束生命周期时，强制结束线程**。
- 资源对象使用后未关闭(如 Receiver、File、Bitmap、自定义 Listener)，这些资源将不会被回收，必须在对应的生命周期(如 `onStop/onDestroy`)释放。
- 无限循环的属性动画如果没有在 `onDestroy` 中 `cancel`，Animator 会持有 View 的引用，View 持有 Activity，需要在 Activity 退出时主动取消动画。
- 不要在 XML 中直接写 WebView，而是动态 `add`，先从父容器 `remove`，再调用 `webView.removeAllViews()`，最后 `webView.destroy()`。
- 在 `onDestroyView` 中必须置空 `_binding`引用。
- 使用 **LeakCanary** 线下监控，早发现早修复。

2. 避免大图加载和内存抖动。

   2.1 图片优化(大头)

- **采样压缩**：使用 `inSampleSize` 仅加载 View 大小的像素。
- **像素格式优化**：非透明图使用 `RGB_565` 替代 `ARGB_8888`。
- **使用更优的图片格式**：使用 `WebP` 格式。
- **缓存管理**：合理设置 `LruCache` 大小。

  2.2 严禁在**onDraw 或循环中创建大量对象**，避免内存抖动。

### 布局 + 绘制

  *   减少布局层级，如 **`ConstraintLayout`** 约束布局。
  *   使用 &lt;include/&gt; + &lt;merge/&gt; 标签复用公共布局**消除冗余的父容器**。
  *   使用 &lt;ViewStub/&gt; 在合适时机加载布局。
  *   避免嵌套使用 wrap_content，用固定值或 `match_parent`。
---
  *   onDraw 中避免创建局部对象、执行耗时操作。
  *   移除默认的 Window 背景，移除 View 中的重复背景。

### 启动速度

- 将非必须在主线程执行的 SDK 初始化通过**线程池**异步加载。
- 利用 **`IdleHandler`**。当主线程空闲时再去执行一些次要的初始化任务。
- 减少应用启动时的任务数量。

### 包体积

- 开启 `minifyEnabled`(代码混淆、压缩、优化) + `shrinkResources`(移除未引用资源)。
   > **`shrinkResources` 会移除未引用的资源文件，并对 `values/` 下的冗余键值对进行合并与占位符优化。**
- 图片统一使用 Webp 格式并压缩，只保留 `xxhdpi` 或 `xxxhdpi`目录的本地资源。本地图片网络化。
- 只保留 **`arm64-v8a`** abi 架构，动态下发 so。

## 事件分发机制

![View 树结构|429](https://github.com/V-zhangyunxiang/PicCloud/blob/master/data/View%20%E6%A0%91.png?raw=true) 
![image|660](https://github.com/V-zhangyunxiang/PicCloud/blob/master/data/%E4%BA%8B%E4%BB%B6%E5%88%86%E5%8F%91.png?raw=true) 

**核心点: 每一个状态(如 `DOWN` 或 `MOVE`)产生时，都会触发一次完整的方法分发流程**。

Android 事件分发机制遵循 **"责任链模式"**，主要由 `dispatchTouchEvent`、`onInterceptTouchEvent` 和 `onTouchEvent` 三个方法协作完成。

事件往下传递流程

> Activity －> PhoneWindow －> DecorView －> ViewGroup －> ... －> View

如果没有任何 View 消费掉事件，那么这个事件会按照反方向回传，最终传回给 Activity，如果最后 Activity 也没有处理，本次事件会被抛弃。

| 类型   | 相关方法                                 | Activity | ViewGroup | View |
| ---- | ------------------------------------ | :------: | :-------: | :--: |
| 事件分发 | dispatchTouchEvent                   |     √    |     √     |   √  |
| 事件拦截 | onInterceptTouchEvent                |     X    |     √     |   X  |
| 事件消费 | onTouchEvent(dispatchTouchEvent 内调用) |     √    |     √     |   √  |

| 事件             | 简介                      |
| :------------- | :---------------------- |
| ACTION\_DOWN   | 手指 **初次接触到屏幕** 时触发      |
| ACTION\_MOVE   | 手指 **在屏幕上滑动** 时触发，会多次触发 |
| ACTION\_UP     | 手指 **离开屏幕** 时触发         |
| ACTION\_CANCEL | 事件 **被上层拦截** 时触发        |
### ViewGroup 分发流程

在 **ViewGroup** `dispatchTouchEvent` 中，每次事件都会先调用 `onInterceptTouchEvent`，默认返回 `false`，会遍历所有的子 View，调用其 `dispatchTouchEvent`。如果返回 `true`，事件留给自己的 `onTouchEvent` 处理。

>   最顶层的子 View 开始往下遍历，对每个子 View 做两个判断：  
  1. **View 是否可见**。
  2. **触摸坐标是否在 View 的矩形范围内**。

###  View 分发流程

在 **View** 中，`dispatchTouchEvent` 会先检查是注册了 `OnTouchListener.onTouch`方法，如果有且返回 `true`，事件消费结束；否则走 `onTouchEvent`，其中 `ACTION_UP` 时会触发 `onClick`。

View `dispatchTouchEvent` 事件分发顺序：**`OnTouchListener.onTouch` > `onTouchEvent`(内部：`onLongClick` > `onClick`)**。

### 理解 ACTION 事件和 Event 方法的关系

整个事件分发，只需分清楚**“DOWN 阶段”**和**“非 DOWN 阶段（MOVE/UP/CANCEL）”**，只需要搞清楚 **`ACTION_DOWN`** 时发生了什么，后续的 `MOVE` 和 `UP` 基本上是照着 DOWN 的结果执行的。

用一句话总结：

> **DOWN 负责"找到接收者"，MOVE 和 UP 负责"直奔那个确定的接收者"。**

只需要按这个顺序思考：

第一步：DOWN 时，谁的 onTouchEvent 返回了 true？
    → 找到这个"认领者"

第二步：认领者找到了吗？
    → 找到了：MOVE 和 UP 直接给它，不用再想
    → 没找到：MOVE 和 UP 直接给 Activity，不用再想

第三步（可选）：有没有父布局会中途拦截？
    → 有：子 View 收到 CANCEL，后续给父布局
    → 没有：按第二步结论执行

### 几个重要点

- 如果某个 View(或 ViewGroup) 在 **`ACTION_DOWN`** 时，**`onTouchEvent` 返回了 `true`，系统认为它认领了这个序列，后续的 `MOVE` 和 `UP` 都会优先传给它**；如果一个 View 在 `ACTION_DOWN` 时返回 `false`，系统就认为它不想要这个事件序列，后续的 `ACTION_MOVE` 和 `ACTION_UP` 都不会再传给它。
- `dispatchTouchEvent` 的返回值不是开发者直接控制的，而是由内部逻辑(其它 Event 方法)的执行结果决定的。
- ViewGroup 一旦在某个事件中调用了 `onIntercept` 返回 `true`，后续**同一序列(三个 Action 合在一起 = 一个事件序列)**的事件**不再询问** `onIntercept`，直接交给自己的 `onTouchEvent`。
 - 子 View 可以使用 `getParent().requestDisallowInterceptTouchEvent(true);` 阻止父布局拦截后续事件。

### 一个 View B、View A，View A 50% 透明度是盖在 View B 的上面的蒙层，View B 上有一个 Button B，如何在点击 Button B 时有响应

设置 View A `android:clickable="false"`，表明它不消耗触摸事件，那么触摸事件会穿透 View A 传递给下方的 View，Button B 就能接收到点击事件并正常响应。

### 滑动冲突

当一个可以滑动的父布局里，嵌套了一个也可以滑动的子 View，手指滑动时，系统不知道该让谁滚动。

**外部法是父布局主动抢**，**内部法是子 View 主动护**。

1.外部拦截法，重写 ViewGroup 的 onInterceptTouchEvent 方法，符合事件分发原生逻辑，**优先使用**。

```java
   public class MyExternalInterceptorLayout extends FrameLayout {
   
   private int mLastX, mLastY;

    @Override
    public boolean onInterceptTouchEvent(MotionEvent ev) {
        boolean intercepted = false;
        int x = (int) ev.getX(); 
        int y = (int) ev.getY();
        
        switch (ev.getAction()) {
            case MotionEvent.ACTION_DOWN:
               // DOWN 事件绝对不能拦截
               // 否则子 View 永远收不到事件
             intercepted = false;
             break;
            case MotionEvent.ACTION_MOVE:
               int dx = Math.abs(x - mLastX); 
               int dy = Math.abs(y - mLastY);
               // 判断滑动方向：如果是竖向滑动，父布局拦截
                if (dy > dx) {
                    intercepted = true; // 父 View 处理
                } else {
                   intercepted = false; // 子 View 处理
                }
            case MotionEvent.ACTION_UP: 
            intercepted = false; //防止子 View 的 onClick 失效
            break; 
        }
        
        mLastX = x;
        mLastY = y;
        return intercepted;
    }
}
```

2.内部拦截法

父布局需要拦截除 DOWN 外所有事件，子 View 在需要时调用 `requestDisallowInterceptTouchEvent(true)` 阻止父布局拦截。

```java
public class MyScrollView extends ViewGroup {
    @Override
    public boolean onInterceptTouchEvent(MotionEvent ev) {
        // DOWN 不拦截（否则子 View 拿不到入场券）
        // 其他事件默认拦截（等子 View 通知我要不要放行）
        if (ev.getAction() == MotionEvent.ACTION_DOWN) {
            return false;
        }
        return true; // MOVE 和 UP 默认拦截，一旦子 View 放开拦截权，父 View 立刻接管。
    }
}
```

```java
public class MyChildView extends View {

    private int mLastX, mLastY;

    @Override
    public boolean dispatchTouchEvent(MotionEvent event) {
        int x = (int) ev.getX(); 
        int y = (int) ev.getY();
        
        switch (event.getAction()) {
          case MotionEvent.ACTION_DOWN:
          // 按下时，先告诉父布局：你别拦截，我来处理
          getParent().requestDisallowInterceptTouchEvent(true); 
          break;
          case MotionEvent.ACTION_MOVE:
                int dx = Math.abs(x - mLastX); 
                int dy = Math.abs(y - mLastY);
                if (dy > dx) {
                // 竖向滑动，子 View 不需要，放开拦截权给父布局
                getParent().requestDisallowInterceptTouchEvent(false); 
                } else {
                  // 横向滑动，子 View 自己处理，继续阻止父布局拦截   
              getParent().requestDisallowInterceptTouchEvent(true);
                }
                break;
          case MotionEvent.ACTION_UP:
             break;
        }
       
        mLastX = x; 
        mLastY = y; 
        return super.dispatchTouchEvent(ev);
    }
}
```

## 消息机制

### 什么是 Handler

Handler 本质上是**线程间通信**的机制，可以实现任意两个线程之间的通信。

### 为什么要用 Handler

Android UI 是单线程模型，所有 UI 操作必须在主线程执行，所以子线程想要更新 UI 需要通过 Handler 发送消息到主线程，否则会触发异常。

### 为什么 Android UI 要设计为单线程

多个线程同时对同一个 UI 控件进行更新，容易发生不可控的错误，想解决这个问题就需要加锁，但加锁意味着耗时，导致 UI 卡顿。

### 子线程能不能更新 UI

可以。

*   在子线程更新在子线程创建的 View。
*   `checkThread` 方法是在 onResume 之后执行的，所以如果在 onCreate 中开子线程更新 UI，如果执行速度够快，有可能不报错但不可靠。

### 子线程中更新 UI 的方式

- handler.post / postDelay。
- activity.runOnUiThread。
- view.post / postDelay。
- kotlin 协程。

### Handler 常见的使用方式有哪些

```java
// 方式 A：sendMessage + handleMessage（处理复杂数据）
Handler handler = new Handler(Looper.getMainLooper()) {
    @Override
    public void handleMessage(Message msg) {
        switch (msg.what) {
            case 1:
                // 处理消息
                break;
        }
    }
};
// 发送
Message msg = Message.obtain();
msg.what = 1;
msg.obj = "数据";
handler.sendMessage(msg);
handler.sendMessageDelayed(msg, 2000); // 2秒后处理

// 方式 B：post Runnable（处理简单逻辑，更常用）
handler.post(() -> {
    // 直接写逻辑，不需要 handleMessage
    textView.setText("更新UI");
});

// 方式 C：延时发送
handler.postDelayed(() -> { }, 2000);
```

### Message对象创建的方式有哪些 & 区别

new Message()

Message.obtain() 及其衍生方法

**obtain 作用**

它通过一个**单链表结构的消息池**(最大容量 50)复用已回收的 Message 对象，避免频繁 GC。消息被 Looper 分发处理后，会自动清空内容并归还回消息池中。

### Looper.prepare 作用是什么

- 创建 Looper 对象，将创建的 Looper 对象保存当前线程的 ThreadLocal 中。
- 创建 MessageQueue 对象。

### 为什么 ThreadLocal 能隔离线程

ThreadLocal 是一个创建线程局部变量的类，该变量只能被当前线程访问，其他线程无法访问。内部数据结构为 ThreadLocalMap，key 是 ThreadLocal，value 是 Looper 对象。

### 为什么子线程中不能直接 new Handler，而主线程可以使用

因为子线程没有 Looper，主线程的 Looper 在 ActivityThread.main 方法中通过 prepareMainLooper 已经创建，子线程需要调用 Looper.prepare 和 Looper.loop 才能使用 Handler。

### Looper.loop 过程做了什么

获得当前线程 Looper 对象，取出 MessageQueue 队列，通过 next 方法循环遍历队列中的 Message，通过 msg.target.dispatchMessage 将消息分发给对应的 Handler，没有消息时进入休眠释放 CPU 资源，有消息时再唤醒线程。

### Looper 如何区分多个 Handler 的

通过 msg.target 来区分，发送消息时 msg.target 被当前 Handler 赋值，分发消息时使用 msg.target 进行分发。

### Looper、线程、Handler 之间的关系是什么

线程和 Looper 是一对一，一个线程最多只能有一个 Looper。

Looper 和 Handler 是一对多，一个 Looper 可以被多个 Handler 绑定，所有 Handler 发送的消息都进入同一个 MessageQueue。

Handler 和 Looper 是多对一，**每个 Handler 实例只绑定一个 Looper**，不能绑定多个。

![[Handler 核心概念.png|456]]

### handler postDealy 假设先 postDelay 10s，再 postDelay 1s，队列怎么处理这 2 条消息

尽管 10s 的消息先被添加，但因为其执行时间晚于 1s 的消息，所以它在队列中排在 1s 的消息之后，当 1s 延迟时间到达后，先处理 1s 的消息，等到 10s 消息时间到达后，再处理 10s 的消息。

### IdleHandler 概念及使用场景

IdleHanlder 是 MessageQueue 类的接口，当 MessageQueue 处于空闲时回调，常用于延迟执行初始化任务。

```java
// 正确使用方式
Looper.myQueue().addIdleHandler(new MessageQueue.IdleHandler() {
    @Override
    public boolean queueIdle() {
        // 执行空闲时的任务（如预加载数据）
        preloadData();
        /** 返回 true：保留，下次空闲时继续回调 
            返回 false：执行一次后自动移除 
        */
        return false; // 只执行一次，执行完自动移除
    }
});
```

### Looper 在主线程中死循环，为啥不会 ANR？

- 保证主线程永不退出，所有的 Activity 生命周期、UI 绘制、用户输入，本质上都是一条条消息，在这个循环里被依次处理。

- 当 MessageQueue 中当前没有消息时，底层通过 Linux epoll 机制挂起主线程，释放 CPU 资源，有新消息时再次被唤醒。
> **为什么用 epoll 而不是 wait/notify**?
> 需要监听 Native 层事件，`wait/notify` 只能在 Java 层使用，无法被 Native 层唤醒。

### Handler 导致的内存泄露原因及其解决方案

1.  非静态内部类会持有一个外部类的隐式引用，可能会造成外部类无法被回收。所以使用静态内部类避免内存泄露，并使用弱引用持有外部类的对象。

2.  延时消息，Activity 关闭了但消息还没处理完，需要在 Activity 的 onDestroy 中调用 handler.removeCallbacksAndMessages(null) 移除 Callback 和 Message。

### 同步屏障机制

1. **开启屏障 (postSyncBarrier)**  
    调用 `queue.postSyncBarrier()` 会在消息队列插入一个特殊的**屏障消息**（其 `target` 属性为 `null`）。
2.  **发送异步消息**  
    创建 Handler 时设置 `async` 为 `true`，该 Handler 发送的**所有消息自动标记为异步消息**(Asynchronous Message)。也可以通过 msg.setAsynchronous(true) 单独设置某一条消息为异步。
3. **屏障的作用**  
    当 `MessageQueue` 遍历到屏障消息时，**暂停处理所有普通的同步消息**，查找并优先处理**异步消息**。如果没有异步消息，线程会进入休眠，直到有异步消息到来或屏障被移除。
4. **关闭屏障 (removeSyncBarrier)**  
    通过 `queue.removeSyncBarrier(token)` 移除屏障后，消息队列恢复正常逻辑，按时间顺序处理之前被拦截的同步消息。

`postSyncBarrier` 和 `removeSyncBarrier` 都是 `@hide` 的系统 API，普通开发者无法直接调用，因为如果屏障插入后忘记移除，会导致所有同步消息永久阻塞。

### Looper.quit 和 quitSafely 的区别

quitSafely 不再接收新的消息，等待队列中的消息全部处理完毕后，才会停止循环。

quit 会立即停止循环，移除队列中的所有消息。

### 如何从主线程往子线程发送消息

1. **在子线程中准备 Looper 和 Handler**

   ```java
   class MyWorkerThread extends Thread {
       Handler mHandler;
       
       @Override
       public void run() {
           Looper.prepare(); // 准备 Looper
           mHandler = new Handler() {
               @Override
               public void handleMessage(Message msg) {
                   // 在这里处理从主线程接收到的消息
                   switch (msg.what) {
                       case MY_MESSAGE_ID:
                           Object data = msg.obj;
                           // 处理data
                           break;
                       default:
                           super.handleMessage(msg);
                           break;
                   }
               }
           };
           Looper.loop(); // 开始Looper 的消息循环
       }
   }
   ```

2. **在主线程中发送消息到子线程的 Handler**

   ```java
   MyWorkerThread myWorkerThread = new MyWorkerThread();
   myWorkerThread.start();
   // 等待 Looper 准备好
   while (!myWorkerThread.mHandler.hasMessages(0)) {
       // 等待子线程的 Handler 可用
   }
   // 发送消息到子线程
   Message msg = new Message();
   msg.what = MY_MESSAGE_ID;
   msg.obj = "我是从主线程发送的消息";
   myWorkerThread.mHandler.sendMessage(msg);
   ```

## View 绘制

### View 绘制流程

**基本概念**

视图的结构顺序是 Windows(抽象类) - PhoneWindow- DecorView。

PhoneWindow 继承自 Window，是 Window 的唯一实现类，内部包含了一个 DecorView 对象。

DecorView 是顶层根视图，是一个 FrameLayout，内部包含了一个竖向的 LinearLayout ，LinearLayout 内包含了一个 titlebar 和 ContentView。

绘制流程可以分成 2 个阶段，DecorView 的创建和渲染。

**创建阶段**

调用 `setContentView()` 时，`PhoneWindow` 会先通过 `installDecor()` 实例化 `DecorView`（这也是 `requestFeature()` 必须在它之前调用的原因）。随后，`LayoutInflater` 使用 `XmlResourceParser` 以 Pull 方式递归解析 XML 布局，**对于原生组件通过硬编码映射直接 `new` 创建，对于自定义 View 则通过反射完成实例化**，最终构建出完整的 View 树并添加到 `DecorView` 内部的 `mContentParent` 中。

**绘制阶段**

在 `onResume` 之后，会调用 `WindowManagerGlobal.addView()`，在这里**创建 ViewRootImpl**。ViewRootImpl 是整个 View 树的管理者，负责协调绘制和与 WMS 的通信。

ViewRootImpl 通过 `setView()` 触发 `requestLayout()`，进而调用 `scheduleTraversals()`。这个方法做两件事：

1. **插入同步屏障**：保证绘制任务（异步消息）优先于普通同步消息执行；
    
2. **通过 Choreographer 注册 VSync 回调**，等待下一个 VSync 信号。

当 VSync 信号到来时，触发 `doTraversal()`，**移除同步屏障**，触发 `performTraversals()`，依次执行: 

- **Measure**：通过 `MeasureSpec` 递归测量每个 View 的宽高；
- **Layout**：递归确定每个 View 的位置（left/top/right/bottom）；
- **Draw**：按照背景→自身→子 View→前景的顺序完成绘制。
### MeasureSpec 是什么

MeasureSpec 是一个有 32 bit 的 Int 值，高 2 位表示测量模式 Mode，低 30 位表示数值大小 Size。

它有 3 种模式：

**MeasureSpec.EXACTLY**

- 触发条件：子 View 设置了**精确数值**（如 `100dp`）或 **`match_parent`**。
- 含义：父容器已经确定了子 View 的精确大小，子 View 的最终大小就是 SpecSize。

**MeasureSpec.AT\_MOST**

- 触发条件：子 View 设置了 **`wrap_content`**。
- 含义：子 View 不能超过父容器给定的 SpecSize，但可以比它小。

**MeasureSpec.UNSPECIFIED(不常用)**

触发条件：`ScrollView`、`ListView` 等可滚动容器在测量子 View 时使用，表示对子 View 没有任何限制，子 View 想多大就多大。

```java
两者互相转换。
// 获取测量模式（Mode）
int specMode = MeasureSpec.getMode(measureSpec)
// 获取测量大小（Size）
int specSize = MeasureSpec.getSize(measureSpec)

// 通过 Mode 和 Size 生成新的 SpecMode
int measureSpec=MeasureSpec.makeMeasureSpec(size, mode);
```

### 子 View 的 MeasureSpec 和最终大小是如何确定的

**子 View 的 MeasureSpec 是由自身 LayoutParams 和父 View 的 MeasureSpec 共同决定的**。公式如下所示:

MeasureSpec ≠ View 的最终大小。
MeasureSpec = 父容器给子 View 的"约束条件" 。
View 的最终大小 = 子 View 在约束条件内"自己决定"的结果。

![img](https://upload-images.jianshu.io/upload_images/944365-c474d16d76c4ee2e.png?imageMogr2/auto-orient/strip|imageView2/2/w/1200/format/webp)
文字版总结:
① 子 View `LayoutParams` 是固定值：无论父布局是什么模式，子 View 都是 EXACTLY。
② 子 View `LayoutParams` 是 match_parent：子 View 继承父布局的模式和大小。
③ 子 View `LayoutParams` 是 wrap_content：子 View 模式为 AT_MOST，大小不超过父布局。

### 自定义 View 设置 wrap_content 为什么不起作用

在 onMeasure 默认的实现中，当 View 的测量模式是 AT_MOST 和 EXACTLY 时，View 的大小会被设置成**父容器**的 specSize，导致 wrap_content 看起来和 match_parent 效果相同。

**解决方案**：可以重写 onMeasure 自定义其大小 /在 XML 中给其一个确定值

```java
@Override
protected void onMeasure(int widthMeasureSpec, int heightMeasureSpec) {
    super.onMeasure(widthMeasureSpec, heightMeasureSpec);
    // 获取宽-测量规则的模式和大小
    int widthMode = MeasureSpec.getMode(widthMeasureSpec);
    int widthSize = MeasureSpec.getSize(widthMeasureSpec);
    // 获取高-测量规则的模式和大小
    int heightMode = MeasureSpec.getMode(heightMeasureSpec);
    int heightSize = MeasureSpec.getSize(heightMeasureSpec);
    
    // 设置 wrap_content 的默认宽/高值。
    // 默认宽/高的设定并无固定依据，根据需要灵活设置。
    // 类似 TextView，ImageView 等针对 wrap_content 均在 onMeasure 对设置默认宽/高值有特殊处理。
    int mWidth = 400;
    int mHeight = 400;
  // 当布局参数设置为 wrap_content 时，设置默认值
    if (getLayoutParams().width == ViewGroup.LayoutParams.WRAP_CONTENT && getLayoutParams().height == ViewGroup.LayoutParams.WRAP_CONTENT) {
        setMeasuredDimension(mWidth, mHeight);
    // 宽/高任意一个布局参数为 = wrap_content 时，都设置默认值。
    } else if (getLayoutParams().width == ViewGroup.LayoutParams.WRAP_CONTENT) {
        setMeasuredDimension(mWidth, heightSize);
    } else if (getLayoutParams().height == ViewGroup.LayoutParams.WRAP_CONTENT) {
        setMeasuredDimension(widthSize, mHeight);
}
```

### 为什么 onCreate 获取不到 View 的宽高

因为 View 的绘制流程在 `onResume` 之后才开始，onCreate 阶段 Layout 还未执行。

### 如何在 onCreate 中正确获取 View 的宽高

- View.post 方法，等待 View 测量完成后执行。
- 使用 `ViewTreeObserver.OnGlobalLayoutListener` 监听布局完成事件。
- 手动调用 measure 方法，主动测量。

### getWidth 方法和 getMeasureWidth 区别

getMeasureWidth 获取的是测量结束后的值。而 getWidth 获取的是布局结束后的值，等于 `right - left`，是实际宽度。

### View\.post 与 Handler.post 的区别

- View.post 需要等待 View 被添加到窗口后才会回调，保证了执行时 View 已完成测量和布局，所以能正确获取宽高。

- Handler.post 没有这样的保证，只要 Looper 在运行就会执行。

### invalidate 和 postInvalidate 的区别，与 requestLayout 区别。

**invalidate 和 postInvalidate** 都只触发 `onDraw` 重绘，不重新测量和布局。区别是 `invalidate` 必须在主线程调用，`postInvalidate` 可以在子线程调用。

**requestLayout** 用于 View 的大小或位置发生变化时，会重新触发 `onMeasure` 和 `onLayout`。但 `onDraw` 不一定触发，只有当尺寸或位置真正改变时才会重绘。

### Window、Surface、Canvas 之间的关系是什么

Window 是屏幕上的矩形区域，每个 Window 对应一个 Surface(内存缓冲区)，Canvas 是在 Surface 上绘制的工具。

### SurfaceFlinger、Choreographer 和 Surface 之间的关系是什么

Choreographer 监听 VSync 信号，SurfaceFlinger 在下一个 VSync 信号时收集**所有 Surface 的内容进行合成**，提交给显示硬件。

### 什么是 SurfaceView，作用是什么

**SurfaceView** 的核心价值是拥有**独立的 Surface 和渲染线程**，适合游戏、视频等高频绘制场景，它利用**双缓冲机制**避免画面撕裂。但它的 Surface 在 View 层级的下方，不支持动画变换。

> 双缓冲机制是一种图形渲染技术，它为每个 Surface 分配了两个缓冲区，通过将前台和后台缓冲区快速交换实现图形流畅展示。

### SurfaceView 和 Surface 之间的关系是什么

`SurfaceView` 通过内部维护的 `Surface` 来接收图像数据，当应用程序向 `Surface` 写入图像数据时，`SurfaceView `负责将这些数据展示。通过 `SurfaceHolder` 接口与 `Surface` 进行交互，提供了控制 `Surface` 的方法，注册 `SurfaceHolder.Callback` 监听器，监听 `Surface` 的创建、销毁或变更。

### 屏幕刷新率 HZ 和帧率 FPS 的关系

- **帧率**是产生画面的速度。
- **刷新率**是显示画面的速度。
- 两者匹配时，你得到最流畅和无延迟的体验。
- 当帧率超过刷新率，多余的信息被浪费。
- 当帧率低于刷新率，画面可能会被重复显示。

## Binder 机制

### Android 中进程和线程的区别

每个进程都拥有独立的内存空间和资源，线程是进程的一部分，一个进程可以包含多个线程，同一进程内的所有线程共享该进程的内存空间和资源。

### **什么是多进程，目的是什么**

在Android中，默认情况下，每个应用都运行在自己的单一进程中。但我们可以通过配置，让应用的不同组件（如 Activity、Service 等）运行在独立的进程中。其主要目的有：

1. **增加应用的内存上限**
    - 系统为每个进程分配的内存上限是独立的，如果一个应用需要大量内存（例如处理大图片、视频编辑），可以将内存密集型的组件（如图库Activity、渲染Service）放到单独的进程，从而突破**单进程的内存限制**，避免`OutOfMemoryError`。
2. **隔离关键组件，提升稳定性**
    - 将核心、关键的业务(如音乐播放的Service)与不稳定的、复杂的业务(如网页浏览的Activity)分离开，隔离崩溃的影响。
3. **保活与进程优先级**
     - 后台进程(如一个播放音乐的服务)的优先级比空进程(没有任何活动组件的进程)高。
     - 通过将后台服务设置为前台服务（`startForeground`）并放在独立进程中，可以降低其被系统杀死的概率。即使这个后台进程被杀死，主UI进程也可能不受影响，用户体验更好。

### 多进程会带来哪些问题
1.Application 多次创建
- 每个进程都会独立创建`Application`实例，`onCreate()`执行多次。
- **注意**：需根据进程名区分初始化逻辑，避免重复加载库或资源。
2.静态成员与单例失效
- 静态变量、单例等属于进程私有，无法跨进程共享。
- **注意**：跨进程数据必须通过 IPC（如`ContentProvider`、AIDL）传递。
3.SharedPreferences 并发读写风险
- SP 基于 XML 文件，无跨进程锁，多进程同时写入会导致数据损坏或丢失。
- **注意**：改用`ContentProvider`、MMKV 或数据库 + `ContentProvider`。
4.数据库并发问题
- 多进程直接操作同一 SQLite 文件可能引发 `SQLiteDatabaseLockedException`。
- **注意**：通过 `ContentProvider` 封装数据库，确保线程安全和进程安全。
 5.内存开销增大
- 每个进程有独立内存空间和虚拟机，重复加载资源导致内存占用翻倍。
- **注意**：子进程应只加载必要资源，避免滥用多进程。
6.进程创建耗时
- 首次启动独立进程组件时，需 fork 新进程、初始化虚拟机，可能引发界面延迟。
- **注意**：预创建进程或推迟非关键启动，避免阻塞UI。
7.IPC 通信复杂度
- Binder 调用需处理序列化、异常、事务大小限制（1MB）等问题。
- **注意**：避免在主线程同步调用耗时IPC，传输大对象改用文件描述符。
8.进程被系统回收
- 独立进程可能因优先级低被杀死，导致服务中断。
- **注意**：前台服务提升优先级，设计合理的恢复机制（如重启服务）。
9.调试困难
- 日志交错，断点需附加到正确进程。
- **注意**：日志添加进程 ID/名，使用`adb shell ps`查看进程列表。

### **如何开启多进程**

在`AndroidManifest.xml`中为组件添加`android:process`属性。
```xml
<activity
    android:name=".GalleryActivity"
    android:process=":gallery" /> <!-- 私有进程 -->

<service
    android:name=".RemoteService"
    android:process="com.yourapp.remoteservice" /> <!-- 全局进程 -->
```
- `:gallery`：冒号开头，表示这是一个**私有进程**，进程名是`包名:gallery`。其他应用组件不能和它跑在同一个进程里。
- `com.yourapp.remoteservice`：完整包名形式，表示这是一个**全局进程**。允许其他应用通过相同的`sharedUserId`和签名，和它跑在同一个进程里，以实现数据共享。
- 为了完成协同工作，这些进程之间需要一种通信方式 —— **IPC(进程间通信)**。

### 什么是 IPC(进程间通信）

IPC 是一套技术方案的总称，用于实现**不同进程之间的数据交换和方法调用**。在 Linux 系统中，传统的 IPC 方式有 Socket、管道、消息队列、共享内存等。

### 什么是 Binder

Android 系统中特有的一种高性能的进程间通信机制，基于 C/S 架构，Android 的四大组件、系统服务（如 ActivityManagerService）之间的通信底层都依赖于 Binder，**是 Android 整个系统的“血管”**。

**传统的 IPC 方式过程**

进程间的内存隔离是通过用户空间与内核空间的划分实现的。每个进程拥有独立的用户空间，无法直接访问彼此数据；而内核空间是所有进程共享的，作为可信的中转区域。  

因此，一次典型的 IPC 通信需要两次数据拷贝：发送方将数据从用户空间拷贝到内核空间；接收方再从内核空间拷贝到自己的用户空间。这两次拷贝带来了额外的性能损耗，是传统 IPC 的性能瓶颈。

**为什么 Android 选择 Binder 作为 IPC 的方式，Binder 的优点是什么**

性能

> Binder 在内核空间引入一个 **Binder 驱动**，将用户空间的一块内存与内核空间缓冲区进行了映射，发送方将数据从用户空间拷贝到内核空间缓冲区，接收方通过内存映射直接读取，只需一次拷贝。

安全

> Binder 为每个进程分配了唯一 UID 用来鉴别身份，支持权限控制。

### Binder 服务获取过程

在 Binder 通信中，服务端首先向 ServiceManager 注册自身服务（提供服务名和 Binder 实体引用）；客户端发起服务请求时，Binder 驱动将请求转发给 ServiceManager 查询；ServiceManager 返回对应服务的 Binder 实体引用后，驱动在客户端进程中创建该引用的代理对象，供客户端后续跨进程调用。

### 什么是 AIDL

是一种**接口定义语言**，它允许我们定义客户端和服务端之间通信的接口。直接使用 Binder进行 IPC 需要编写大量的模板代码，AIDL则通过一个`.aidl`文件自动生成这些模板代码，大大简化了开发工作，**是 Binder 的一种便捷使用方式**。

### AIDL 的使用步骤

1. 创建 AIDL 接口

   在 Android Studio，在服务端模块的 **`aidl` 目录下创建一个新的 AIDL 文件**。

   ```java
   package com.example.mathservice;
   
   // Declare any non-default package here if used in .aidl file
   import com.example.mathservice.Person;
   
   // Interface definition for the math service.
   interface IMathService {
       // Adds two integers and returns the sum.
       int add(int a, int b);
   
       // Demonstrates passing and returning a custom Parcelable object.
       Person getPerson();
   }
   ```

2. 创建 Parcelable 对象

   AIDL 接口中如果涉及到了自定义对象，确保该对象实现了`Parcelable`接口

   ```java
   package com.example.mathservice;
   
   import android.os.Parcel;
   import android.os.Parcelable;
   
   public class Person implements Parcelable {
       private String name;
       private int age;
   
       public Person(String name, int age) {
           this.name = name;
           this.age = age;
       }
   
       // Parcelable implementation methods (Constructor, describeContents, writeToParcel, CREATOR)
       // ... (Omitted for brevity, but you should implement these)
   }
   ```

3. 实现服务端

   ```java
   package com.example.mathservice;
   
   import android.app.Service;
   import android.content.Intent;
   import android.os.IBinder;
   import android.os.ParcelFileDescriptor;
   import android.util.Log;
   
   public class MathService extends Service {
       private final IBinder mBinder = new IMathService.Stub() {
           public int add(int a, int b) {
               Log.d("MathService", "Adding " + a + " + " + b);
               return a + b;
           }
   
           public Person getPerson() {
               return new Person("Alice", 30); // Example Person object
           }
       };
   
       @Override
       public IBinder onBind(Intent intent) {
           return mBinder;
       }
   }
   ```

4. 客户端绑定服务

   ```java
   package com.example.clientapp;
   
   import android.content.ComponentName;
   import android.content.Context;
   import android.content.Intent;
   import android.content.ServiceConnection;
   import android.os.Bundle;
   import android.os.IBinder;
   import android.os.RemoteException;
   import android.widget.TextView;
   import androidx.appcompat.app.AppCompatActivity;
   
   import com.example.mathservice.IMathService;
   import com.example.mathservice.Person;
   
   public class MainActivity extends AppCompatActivity {
       private TextView mResultText;
       private IMathService mMathService;
   
       @Override
       protected void onCreate(Bundle savedInstanceState) {
           super.onCreate(savedInstanceState);
           setContentView(R.layout.activity_main);
   
           mResultText = findViewById(R.id.result_text);
   
           Intent intent = new Intent();
           intent.setComponent(new ComponentName("com.example.mathservice", "com.example.mathservice.MathService"));
           bindService(intent, connection, Context.BIND_AUTO_CREATE);
       }
   
       private ServiceConnection connection = new ServiceConnection() {
           @Override
           public void onServiceConnected(ComponentName className, IBinder service) {
               mMathService = IMathService.Stub.asInterface(service);
               try {
                   int result = mMathService.add(5, 7);
                   mResultText.setText("Result: " + result);
   
                   Person person = mMathService.getPerson();
                   // Display person details or use them as needed
               } catch (RemoteException e) {
                   e.printStackTrace();
               }
           }
   
           @Override
           public void onServiceDisconnected(ComponentName arg0) {
               mMathService = null;
           }
       };
   }
   ```

### 如何优化多模块都使用 AIDL 的情况

使用 Binder 连接池只需创建一个 Service 类，Stub 实现类中通过 binderCode 标识码返回对应 AIDL 实例。

1.定义各业务 AIDL。
```java
// 业务1：用户服务
interface IUserService {
    String getUserInfo();
}

// 业务2：订单服务
interface IOrderService {
    String getOrderList();
}
```

2.定义连接池 AIDL。
```java
// IBinderPool.aidl
interface IBinderPool {
  IBinder queryBinder(int binderCode);
}
```

3.实现连接池 Service。
```java
public class BinderPoolService extends Service {

    // 业务标识码常量
    public static final int BINDER_USER = 1;
    public static final int BINDER_ORDER = 2;

    private IBinder mBinderPool = new BinderPoolImpl();

    @Override
    public IBinder onBind(Intent intent) {
        return mBinderPool;
    }

    // 连接池的核心实现
    static class BinderPoolImpl extends IBinderPool.Stub {
        @Override
        public IBinder queryBinder(int binderCode) {
            switch (binderCode) {
                case BINDER_USER:
                    // 返回用户服务的 Binder
                    return new UserServiceImpl();
                case BINDER_ORDER:
                    // 返回订单服务的 Binder
                    return new OrderServiceImpl();
                default:
                    return null;
            }
        }
    }
}
```
***
# 主题

## style 和 theme 的关系是什么

- **`Style` (样式)**：是**一组 View 属性的集合**。它的作用是**复用**。它直接应用于**单个 View**，用来定义这个 View 的长相。例如，定义一个 `Button` 的样式，包含它的背景色、文字颜色、圆角等。
- **`Theme` (主题)**：是**一组资源的集合**（这些资源包括颜色、字体、形状，甚至也包括 Style）。它的作用是**定义全局的视觉风格**。它被应用到整个 **Activity** 或 **Application**，所有隶属于它的 View 都可以访问其中定义的资源。
   - **关键**：Theme 中定义的属性，可以被 View 通过 `?attr/` 语法来引用。

**它们的关系是：**
1. **Theme 包含 Style**：一个 Theme 内部会引用很多预定义好的 Style（例如，它规定按钮的样式应该是 `Widget.MaterialComponents.Button` 这个 Style）。
2. **Theme 为 Style 提供“素材”**：Style 中经常会引用来自 Theme 的属性值（例如 `?attr/colorPrimary`），而不是一个固定的颜色值。这样，Style 的外观会随着应用 Theme 的改变而动态变化。
3. **应用层级不同**：Style 用在单个 View 上 (`<Button style="..."/>`)，Theme 用在 `AndroidManifest.xml` 的 `<application>` 或 `<activity>` 标签上。

`Style` 和 `Theme` 是 **“批量操作”** 和 **“动态换肤”** 的利器。

## Theme.AppCompat 和 MD1、2 、3 之间的区别和关系是什么

Theme.AppCompat
- **来源**：来自 AndroidX AppCompat 库（`androidx.appcompat:appcompat`）。
- **本质**：一个**向后兼容的基础主题**。它最早是为了在低版本 Android 系统上实现 Material Design 之前的视觉风格（如 Holo）而设计的，后来随着 Material Design 的演进，它成为了所有 Material 主题的“地基”。

Material Design 2（MD2）
- **来源**：来自 Material Components 库（`com.google.android.material:material`，版本通常低于 1.5.0）。
- **实现主题**：`Theme.MaterialComponents` 及其变体（如 `Theme.MaterialComponents.DayNight`）。
- **本质**：实现了 **Material Design 2 设计语言**的第一代官方主题。它**在 AppCompat 的基础上**增加了 MD2 特有的视觉属性(如颜色角色、组件样式、形状系统等)。

Material Design 3（MD3）
- **来源**：同样来自 Material Components 库（版本 1.5.0+ 开始引入 MD3 主题）。
- **实现主题**：`Theme.Material3` 及其变体（如 `Theme.Material3.DayNight`）。
- **本质**：实现了 **Material Design 3 设计语言**的最新官方主题。它**在 AppCompat 的基础上**增加了 MD3 特有的新特性，例如动态颜色、新的颜色系统、更新的组件样式、新的组件等。

**三者的关系**

三者实际上是**层层继承**的：

- `Theme.AppCompat` 是最基础的兼容性主题，它本身继承自系统原生主题(如 `Theme` 或 `Theme.Material`，取决于 API 级别)。
- `Theme.MaterialComponents`(MD2 主题)**直接继承自 `Theme.AppCompat`**，并在此基础上添加 MD2 特定的属性定义和默认值。
- `Theme.Material3`(MD3 主题)**同样直接继承自 `Theme.AppCompat`(或其特定的变体)，而非继承自 `Theme.MaterialComponents`**。这意味着 MD3 和 MD2 是并列的两个分支，它们都建立在 AppCompat 的兼容性基础上，但各自实现不同的设计规范。

## Android Theme 的发展历程，目前使用的策略是什么

### 1. Theme 系列（最古老，API 1+）
- **代表主题**：
    - `android:Theme`（深色基础版）
    - `android:Theme.Light`（浅色版）
    - `android:Theme.Translucent`（透明背景）
    - `android:Theme.Dialog`（对话框风格）
    - `android:Theme.NoTitleBar.Fullscreen`（全屏无标题）
 仅在 Android 1.0 到 2.3 时代使用，现在已经完全过时。
 
### 2. Holo 主题（Android 3.0+，API 11+）
- **代表主题**：
    - `android:Theme.Holo`
    - `android:Theme.Holo.Light`
    - `android:Theme.Holo.Light.DarkActionBar`
Holo 主题从 API 11 开始可用，无法在更低版本上直接使用。

### 3. DeviceDefault 主题（Android 4.0+，API 14+）

DeviceDefault 是一个特殊的主题类别，它的特点是：**在不同厂商的设备上，自动呈现该厂商定制的系统风格**。

- **代表主题**：
    - `android:Theme.DeviceDefault`
    - `android:Theme.DeviceDefault.Light`
    - `android:Theme.DeviceDefault.Dialog`
让应用能够融入各厂商（如三星、HTC、小米）的定制系统 UI，而不是强加 Google 的 Holo 风格。

### 4. Material 主题（Android 5.0+，API 21+）
这就是 Material Design 1（MD1）的系统原生实现。

- **代表主题**：
    - `android:Theme.Material`
    - `android:Theme.Material.Light`
    - `android:Theme.Material.Light.DarkActionBar`
只能在 API 21+ 的设备上使用，无法覆盖低版本用户。

### 使用策略
- 在 Material Design 普及之前，Android 主要有三大系统主题体系：最古老的 `Theme`，Holo 主题，以及 DeviceDefault，到了 Android 5.0，Google 推出了原生的 `Material` 主题。

- `Theme.AppCompat` 是一个"通用兼容层"，它能自动处理从最早期的 `Theme` 到 `Material`（MD1）的版本兼容，因为这些都是系统内置的。但它本身不包含 MD2 和 MD3 的完整设计实现。要使用 MD2 或 MD3，必须显式继承对应的 `Theme.MaterialComponents` 或 `Theme.Material3`，并引入 Material Components 库。

# Java

## JVM

###  JVM 的内存模型

 一、线程私有区域 (生命周期随线程)

**1. 程序计数器 (Program Counter Register)**
*   **核心作用**：记录当前线程执行字节码的**行号**。
*   **关键点**：
    *   **唯一无 OOM**：JVM 中唯一不会报 `OutOfMemoryError` 的区域。
    *   **线程切换**：保证线程切换后能恢复到正确的执行位置。

**2. 虚拟机栈 (Java Virtual Machine Stack)**
*   **核心作用**：描述 Java 的方法执行。
*   **存储内容**：局部变量表（基本数据类型、对象引用）、操作数栈、动态链接、方法出口。
*   **核心点**：**栈内存不需要 GC(垃圾回收)**。每个方法执行都会创建一个**栈帧**，栈帧随方法调用入栈，随方法结束出栈，自动释放。
*   **异常**：
    *   `StackOverflowError`（栈深度过大，如死递归）。
    *   `OutOfMemoryError`（无法申请到足够内存）。

**3. 本地方法栈 (Native Method Stack)**
*   **核心作用**：与虚拟机栈类似，区别在于它服务于 **Native 方法**（C/C++编写的底层方法）。
---
 二、 线程共享区域 (生命周期随虚拟机)

**1. 堆 (Heap)**
*   **核心作用**：**最大**的一块内存，**GC(垃圾回收)的主要场所**。
*   **存储内容**：几乎所有的**对象实例**和**数组**。
*   **分代模型**（经典）：
    *   **年轻代 (Young Gen)**：
        *   **Eden 区**：新对象出生地。
        *   **Survivor 区 (From/To)**：存放 GC 后存活的对象（通常比例 8:1:1）。
    *   **年老代 (Old Gen)**：存放生命周期长的对象或大对象。

**2. 方法区 (Method Area)**
*   **核心作用**：存储已被虚拟机加载的**类信息**。
*   **存储内容**：常量、静态变量、即时编译器编译后的代码、**运行时常量池**。
*   **版本演变**（面试高频）：
    *   **JDK 1.7 及之前**：称为“永久代” (PermGen)，位于堆内存中。
    *   **JDK 1.8 及之后**：称为**元空间(Metaspace)**，使用**本地内存 (Native Memory)**，不再受 JVM 堆大小限制，只受本机物理内存限制。

---
**3.记忆口诀（一分钟速记）**

*   **私有区**：**栈**管运行（无GC），**计数器**指路（无OOM）。
*   **共享区**：**堆**存对象（GC主战场），**方法区**存类信息（1.8变元空间）。
*   **分代**：新对象在 Eden，幸存者去 Survivor，老家伙进 Old。

### Android 的内存有哪些分类，Java Heap 和 Native Heap 是什么区别

Android 应用进程运行在 Linux 用户空间，其内存主要被划分为两类：**Java Heap** 和 **Native Heap**。

1.核心分类对比

这是开发者最需要关注的两大块内存区域。

A. Java Heap (Java 堆内存)
*   **定义**：由 ART (Android Runtime) 虚拟机分配和管理的内存区域。
*   **存放内容**：
    *   所有的 Java 类对象实例（`new Object()`, `ArrayList`, `Activity` 实例等）。
    *   Kotlin 中创建的对象（最终也是编译为 Java 字节码运行）。
*   **管理方式**：**托管式（Managed）**。
    *   开发者负责分配（`new`），**垃圾回收器（GC）** 负责回收。
    *   GC 会定期扫描，标记不再引用的对象并释放内存。
*   **内存上限 (Hard Limit)**：**有严格限制**。
    *   系统根据设备物理内存大小（RAM）和屏幕分辨率，为每个 App 设定了一个阈值（Heap Size Limit）。
    *   常见阈值：192MB, 256MB, 512MB 等。
    *   **OOM 表现**：一旦 Java 对象总大小超过此阈值，直接抛出 `java.lang.OutOfMemoryError`，导致应用崩溃。
    *   注：可以通过在 Manifest 中设置 `android:largeHeap="true"` 来申请更大的 Java 堆阈值，但应谨慎使用。

B. Native Heap (Native 堆内存)
*   **定义**：C/C++ 代码通过 JNI (Java Native Interface) 直接向操作系统内核申请的内存。
*   **存放内容**：
    *   **C/C++ 库数据**：`.so` 库中通过 `malloc` / `new` 分配的内存。
    *   **Bitmap 像素数据 (Android 8.0+)**：这是最大的变化。为了减轻 Java 堆的 GC 压力，Bitmap 的像素缓冲区（byte[]）被移到了 Native 层，但 Java 层仍持有其引用。
    *   **NIO DirectByteBuffer**：用于高效 I/O 操作的缓冲区。
    *   **Webview & 浏览器内核**：复杂的网页渲染数据。
    *   **音视频编解码缓冲区**：FFmpeg 等库使用的内存。
*   **管理方式**：**手动管理 (Manual)**。
    *   原则上需要开发者手动调用 `free` / `delete`。
    *   特例：对于 Bitmap 和 DirectBuffer，Android 使用了 `NativeAllocationRegistry` 机制，使得 Java 对象被 GC 时，能辅助触发 Native 内存的回收，但机制较为复杂，不如纯 Java 回收及时。
*   **内存上限**：**无特定阈值，受系统总物理内存限制**。
    *   **64位进程**：几乎只受限于设备的总物理内存（RAM + Swap/zRAM）。
    *   **32位进程**：受限于虚拟地址空间（通常只有 3GB - 4GB），这是老旧设备上 Native OOM 的主要原因。
*   **OOM 表现**：通常导致进程直接被系统信号杀死（Signal 6 SIGABRT 或 Signal 11 SIGSEGV），Logcat 中可能看不到明显的 Java 堆栈信息，排查难度大。
---

2.对比总结表

| 特性            | Java Heap (Java 堆)                 | Native Heap (Native 堆)                |
| :------------ | :--------------------------------- | :------------------------------------ |
| **主要使用者**     | Java / Kotlin 业务代码                 | C/C++ 底层库, 图形引擎, 系统框架                 |
| **分配方式**      | `new` 关键字                          | `malloc()`, `calloc()`, `new`, `mmap` |
| **回收机制**      | **GC 自动回收** (会触发 STW 暂停)           | **手动释放** 或 依赖底层引用机制                   |
| **内存瓶颈**      | **虚拟机设定的阈值** (如 256MB)             | **物理内存总量** 或 **虚拟地址空间** (32位)         |
| **崩溃形式**      | `java.lang.OutOfMemoryError` (可捕获) | Native Crash / System Kill (难以捕获)     |
| **Bitmap 存储** | Android 8.0 之前                     | **Android 8.0 及之后** (主要占用源)           |

---

3.其他关键内存区域

除了堆内存，dumpsys meminfo 还会显示以下重要分类：

1.  **Code (代码区)**
    *   **内容**：映射到内存中的 `.dex` 、`.so`、`.jar` 等可执行文件。
    *   **特点**：通常是只读的。如果应用引用了大量庞大的第三方 SDK，这部分内存会显著增加。

2.  **Stack (栈内存)**
    *   **内容**：每个线程（Thread）运行时的方法调用链、局部变量、基本数据类型。
    *   **特点**：每个线程有独立的栈空间（通常默认为 1MB 左右）。
    *   **异常**：递归过深或死循环会导致 `java.lang.StackOverflowError`。

3.  **Graphics (图形内存)**
    *   **内容**：用于渲染 UI 的内存（如 OpenGL 纹理、SurfaceFlinger 缓冲区）。
    *   **重要性**：游戏、地图、相机应用的大户。部分由 GPU 管理，部分计入 Native 堆。
    *   **风险**：如果泄漏，会导致花屏、黑屏或系统界面卡死。

### Graphics (图形内存) 属于 Native Heap (Native 堆) 吗？

在 Android 的内存管理视角下，**Graphics 通常不属于 Native Heap**。它们是两个独立统计的内存类别，尽管在物理硬件上(特别是手机上)它们都消耗着同一个系统 RAM。

 **物理硬件：Unified Memory Architecture (UMA)**

虽然逻辑上分开，但它们的关系非常紧密：

*   **PC 架构:** 有独立的显卡和显存 (VRAM)。比如 16GB 内存条 + 8GB 显卡显存。Native Heap 用内存条，Graphics 用显卡显存。
*   **手机架构 (SoC):** 采用 **统一内存架构 (UMA)**。CPU 和 GPU **共享** 同一块物理 RAM。

**这意味着：**

Native Heap 用多了，留给 Graphics 的就少了；反之亦然。它们在同一个池子里抢水喝。

**3.总结对比表**

| 特性                      | Native Heap                 | Graphics                                   |
| :---------------------- | :-------------------------- | :----------------------------------------- |
| **主要内容**                | C++ 对象, Bitmap (8.0+), 逻辑数据 | OpenGL 纹理, Mesh, Render Targets            |
| **分配器**                 | `malloc` / `new`            | GPU Driver                                 |
| **系统调用**                | `brk` 或 `mmap` (匿名映射)       | `ioctl` -> `mmap` (设备文件映射 / ION / DMA-BUF) |
| **Android Profiler 分类** | **Native**                  | **Graphics**                               |

### 内存上限 512M 如何理解，是这个 app 使用过程中内存占用的上限吗

**是的，这是该 App Java 堆内存（Java Heap）的上限。**

 **1.什么是“Java 堆内存上限”？**

Android 系统为了保证手机流畅，不能让一个 App 把所有物理内存(比如手机的 8GB 或 12GB RAM)都吃光。因此，系统会给每个 App 设定一个**配额**。

*   **这个 512MB 就是系统给这个 App 划定的“Java 对象专用资金池”的最高额度。**
*   **包含什么：** 你在代码里创建的几乎所有对象(比如 `new String()`, `new ArrayList()`, `new Bitmap()` 等 Java 对象)都必须住在这个池子里。
*   **不包含什么：** App 运行所需的代码本身（Code）、加载的 C++ 本地库(Native Heap)、显存(Graphics)等，通常**不**算在这个 512MB 里(或者是分开计算的，取决于 Android 版本)。

**结论：** 这 512MB 是 App 存放数据的核心仓库。一旦这个仓库塞满了，哪怕手机还有 4GB 的总空闲内存，App 也会因为“仓库爆仓”而崩溃（OOM）。

 **2.为什么是 512MB？**

这个数字不是 App 自己定的，而是**手机厂商在出厂时写在系统里的**。

*   **配置项：** `dalvik.vm.heapgrowthlimit`
*   **动态调整：** 这个值取决于手机的配置。
    *   老旧手机可能只有 192MB 或 256MB。
    *   配置较好的手机，系统会大方地给 **512MB** 的额度。

**场景还原：**
App 就像一个气球。
*   它一直在吹大（申请内存）。
*   吹到了 **512MB**（Target Footprint），碰到了天花板（Growth Limit）。
*   此时，App 还要再往里吹 **7MB** 的气（申请 `7423248 byte`）。
*   气球无法再变大，也没有空间容纳这口气，于是 **“嘭”** 的一声，炸了（OOM 崩溃）。

**3.常见疑问解答**

**Q: 开发者能突破这个 512MB 限制吗？**
**A:** 可以，但有限制。
开发者可以在 `AndroidManifest.xml` 中开启 `android:largeHeap="true"` 选项。
*   **开启前：** 受 `heapgrowthlimit` 限制（比如你的 512MB）。
*   **开启后：** 受 `heapsize` 限制（通常会比 512MB 更大，比如 768MB 或 1GB）。
*   **但是：** 即使开启了，如果代码写得烂（有内存泄漏），给多大内存最终都会填满崩溃。

### 类加载过程，类加载器，双亲委派及其优势

1.**类加载过程**

​      加载 - 验证 - 准备 - 解析 - 初始化。

​     **加载**

​     将外部的 class 文件加载到虚拟机，存储到方法区。

​     **验证**

​     验证 class 文件的合法性。

​    **准备**

​    为静态变量分配内存，并设置初始值。

​    **解析**

​    将常量池内的符号引用转为直接引用。

​    **初始化**

​    初始化静态变量、静态代码块类记载器。

2.**JVM 类加载器**

​      两个类相等的前提是：**同一个类文件 + 同一个类加载器**。

​     **启动类加载器**

​     加载 \<JAVA\_HOME>\lib 目录中的类。

​     **扩展类加载器**

​     加载 \<JAVA\_HOME>\lib\ext 目录中的类库。

​     **应用程序类加载器**

​     加载用户类路径（ClassPath）上所指定的类库。

​     **自定义类加载器**

​     实例化 ClassLoader 类，重写 loadClass 方法。

3.**双亲委派模型**

   当一个类加载器收到加载请求时，它首先不会立即尝试加载这个类，而是把这个请求委托给它的父类加载器去完成，如果父类加载器能够完成加载，则成功返回；如果父类加载器无法加载，则子加载器才会尝试自己加载。

​       **作用**

​      保证了类的唯一性和核心类的安全性。

### 对象创建、存储、访问过程

#### 1.对象创建

  1.  JVM 先检查类是否已加载，未加载则触发类加载流程。

  2.  加载完成后分配内存，分配方式取决于堆是否规整:

  - Java 堆内存是规整的
    已使用的内存在一边，未使用内存在另一边，中间放一个指针作为分界点，分配内存时将指针向空闲方向移动一段与对象大小相等的距离，称为**指针碰撞**。

  - Java 堆内存是不规整的
    维护着一个记录可用内存块的列表，在分配时从列表中找到一块足够大的空间划分给对象实例，并更新列表上的记录，称为**空闲列表**。

#### 2.对象的内存布局

对象在 Java 内存中的存储布局可分为三块

**对象头**

* 存储自身的运行时数据(Mark Word)，被设计成 1 个非固定的数据结构以便在极小的空间存储尽量多的信息。

*  类型指针
   确定这个对象是哪个类的实例，如果对象是数组，那么在对象头中还必须有一块用于记录数组长度的数据。

**实例数据**

存储对象定义的各类型字段内容。

**对齐填充**

占位符，对象的大小必须是 8 字节的整数倍，对象头部分正好是 8 字节的倍数，当实例数据部分没有对齐时，通过对齐填充来补全。

#### 3.对象的访问定位

Java 通过**栈上的对象引用访问堆上的对象实例**。有 2 种访问对象的方式

**句柄**

划出一块内存作为句柄池，栈中存的是对象的句柄地址，通过句柄地址再去访问对象实例。优点是对象被移动时，只需要改变句柄地址，引用本身不需要修改。但需要二次寻址，速度慢。

**直接指针**

栈中存的是对象地址，直接定位访问对象。访问速度快，但对象被移动时需要修改引用地址。

### 如何判断对象是否要回收，有哪些垃圾回收算法

**判断一个 Java 对象是否存活有 2 种方式**

*   **引用计数法**
    每当有一个地方引用它，计数器 + 1，引用失效 - 1，当计数器为 0 时，表示该对象死亡可回收。
    
    优点：简单高效。
    缺点：无法解决互相引用问题。

*   **可达性分析法**
    当一个对象到 GC Roots 没有任何引用链相连时，则判断该对象不可达，会被标记等待回收。
    
    可作为 GC Root 的对象有：
     1.虚拟机栈中引用的对象。
     2.本地方法栈中 JNI 引用对象。
     3.方法区中常量、静态变量引用的对象。

**垃圾回收算法**

不同的内存区域采用不同的垃圾收集算法，不同的算法决定了回收的效率。

*   **标记-清除**

    标记出所有需要回收的对象，统一清除被标记的对象。

    优点：实现简单。
    缺点：产生大量不连续的碎片，当需要较大空间时，需要多次触发回收。

*   **复制算法**

    将内存分为大小相等的两块，每次使用其中一块，当使用的这块内存用完，就将这块内存上还存活的对象，复制到另一块未用过的内存上，清理掉使用的那一半内存。

    优点：避免了了不连续内存碎片的问题。
    缺点：浪费空间。

*   **标记-整理**

    **在标记-清除基础上**，标记后让所有存活的对象都向一端移动，统一清除端以外的对象。

    优点： 避免了不连续碎片问题，避免了复制算法的空间浪费。
    缺点：移动需要更新引用，开销大。

*   **分代收集算法(主流)**

    年轻代、年老代占比为 1:2。

    **年轻代对象存活时间短，回收频率高，采用复制算法**，Eden:From:To = 8:1:1，新生代 Eden + From Survivor 空间不足时，执行 Minor GC，仍然存活的对象复制到 To Survivor 区域，然后一次性清理 Eden、From Survivor 区域，**From Survivor、To Survivor 角色是动态切换的**。

    **Eden、From Survivor 区域上存活对象所需内存大小 > To Survivor 区域怎么办？**

    存不下来的对象会通过**内存分配担保机制**暂时保存在年老代。

    **年老代对象存活时间长，回收频率低，采用标记-清除或标记-整理算法**，老年代空间不足时，执行 Major GC。**大对象、年龄达到阈值(默认 15)的对象都分配到老年代**。

## 基础

### Java 1.7 和 1.8 特性

**1.7**

switch 支持 string

创建泛型实例，可以通过类型推断简化代码，new后面的 <> 内不用再写泛型

单个 catch 捕捉多个异常，异常之间用 | 隔开

**1.8**

lambda 表达式

接口可以添加 default 方法

允许使用双引号调用方法或者构造函数

### 对象的初始化顺序

父类的静态块 -> 子类的静态块 - 父类的构造块 -> 父类的构造方法 -> 子类的构造块 -> 子类的构造方法

**静态优于非静态，父类优于子类**

### 抽象类和接口的区别

抽象类对事物的属性和行为抽象，含抽象方法的一定是抽象类，但抽象类不一定含有抽象方法，必须通过子类继承，子类必须重写父类的所有抽象方法。

接口对事物某个行为抽象，可被多个类实现，属性都是全局常量，方法都是抽象的且为 public。接口不可被实例化，需通过子类实现。接口可继承接口。

### 四种引用类型区别

强引用：默认引用，不会被垃圾回收器回收。可以赋 null 值，让其被 GC 回收。

软引用：当内存不足时会被回收。常用于缓存场景。

弱引用：下次 GC 时被回收。常用于防止内存泄漏。

虚引用：任何时候都可能被回收。常用于跟踪对象的 GC 情况。

除了强引用，其它 3 种都可以与引用队列结合使用，**当引用对象被回收时，引用本身会被放入队列。**

### 移除 List 中的元素为什么要使用迭代器而不是 for 循环

 ArrayList 内部用 `modCount` 记录修改次数，直接使用 `list.remove()` 会让 `modCount` 和迭代器的 `expectedModCount` 不一致，触发快速失败机制。但迭代器的 `remove()` 方法，它会同步更新 `expectedModCount`。

### 什么是反射

**作用**

**运行时**获取类的完整信息。

**缺点**

1. 执行效率低
  - 方法查找需要字符串匹配。
  - 无法被 JIT 编译器内联优化。
  - 需要装箱和拆箱。
2. 破坏封装性，绕过了编译器的权限检查，可以访问 private 字段和方法。
3. 类型不安全，编译期无法检查，运行时才报错。

### 反射的实现方式有哪些

反射机制的实现主要通过操作`java.lang.Class`类，泛型形式为`Class<T>`，存放着对象的**运行时信息**。

- 对象.getClass

  ```java
  Boolean carson = true; 
  Class<?> classType = carson.getClass(); 
  System.out.println(classType);
  //输出结果：class java.lang.Boolean  
  ```

- 类名.class

  ```java
  Class<?> classType = Boolean.class; 
  System.out.println(classType);
  //输出结果：class java.lang.Boolean  
  ```

- Class.forName("包括包名的类名")

  ```java
  try {
      Class<?> clazz = Class.forName("com.example.MyClass");
  } catch (ClassNotFoundException e) {
      e.printStackTrace();
  }
  ```

### 反射有哪些常用 API 方法

getDeclaredXXX 获取的是**类自身**声明的所有方法，包含 public、protected 和 private 方法。

getXXX 获取的是**类自身和父类**的所有 public 方法。

```java
Class<?> clazz = Class.forName("com.example.User");

// 1. 创建实例
Object obj = clazz.newInstance(); // 已废弃
Object obj2 = clazz.getDeclaredConstructor().newInstance(); // 推荐

// 2. 获取字段
Field field = clazz.getDeclaredField("name"); // 包括 private
field.setAccessible(true); // 突破访问限制
field.set(obj2, "张三"); // 修改字段值
Object value = field.get(obj2); // 获取字段值

// 3. 获取方法
Method method = clazz.getDeclaredMethod("setName", String.class);
method.setAccessible(true); // 突破访问限制
method.invoke(obj2, "李四"); // 调用方法

// 4. 获取注解
Annotation annotation = clazz.getAnnotation(MyAnnotation.class);
```

### 什么是泛型，为什么要用泛型

适配广泛的类型，即参数化类型。

**类型**

泛型类、方法、接口。

**作用**

- 在编译期间对类型进行检查。

- 不需要强制类型转换。

### 什么是泛型擦除，为什么需要泛型擦除

Java 编译过程中，编译器会丢弃掉所有的类型参数信息。

**作用**

泛型是在 Java 5 中引入的特性，为了确保与旧版本的代码兼容。

泛型擦除简化了虚拟机的实现，不需要对  JVM 进行大规模改动来支持泛型。

### 泛型擦除的局限性有哪些

- 不能用基本类型作为泛型参数，必须用包装类。
- 运行时无法获取泛型的具体类型。
- 不能用 instanceOf 判断泛型类型。

### 什么时候用 `? extends T`，什么时候用 `? super T`，为什么？

1.`?` 无界通配符

表示任意类型，只能读(读出来是 Object)，不能写。

2.`? extends T` 上界通配符

`?` 是 T 或 T 的**子类**(上界是 T)，因为不知道存入的是什么子类，所以只能读不能写。

3.`? super T` 下界通配符

`?` 是 T 或 T 的**父类**(下界是 T)，可写不可精确读(读出来是 Object)。

### 单例写法

```java
静态内部类
public class Singleton {

    private Singleton() {}

    private static class InstanceHelp {
        private static final Singleton INSTANCE = new Singleton();
    }

    public static Singleton getInstance() {
        return InstanceHelp.INSTANCE;
    }
}

双重检查
public class Singleton {
    private static volatile Singleton single;
    private Singleton() {}
    
     public static Singleton getInstance() {
        if(single == null){
           synchronized(Singleton.class){
               if(single == null){
                   single == new Singleton();
               }
           }
        }
        return single;
    }
}
```

## 集合

### Collection

一个接口，是所有集合的父接口，包含 List、Set、Queue。

### ArrayList 和 LinkedList 区别

**存储的元素是有序的，可以重复**。

- ArrayList 基于数组，支持随机访问，查询快增删慢，需要移动大量元素，默认大小为 10。扩容操作需要调用把原数组整个复制到新数组中，大小是原有的 1.5 倍。非线程安全。

- LinkedList 基于双向链表，增删时只需要修改指针，增删快查询慢。非线程安全。

### HashSet 与 TreeSet 区别

**Set 中元素是无序的，不可以重复**。

**HashSet**

基于哈希表，无序。对象的 hashCode 和 equals 都不同才判断是不同对象。

**LinkedHashSet 使用双向链表维护元素的插入顺序，存入和输出时顺序一致**。

**TreeSet**

基于红黑树，可排序，非线程安全。

根据比较方法的返回结果是否为 0 来判断对象是否相同，0 表示相同则不存，非 0 表示不同则存。

**排序方式**

- 元素自身具备比较功能，即自然排序，需要实现 Comparable 接口，并覆盖其 compareTo 方法。

- 元素自身不具备比较功能，则需要实现 Comparator 接口，并覆盖其 compare 方法。

### HashMap 与 TreeMap 区别

- HashMap 按照 key 的 hashCode 值确定位置，是无序的 (存入时的顺序与输出时的顺序不一致)。
  LinkedHashMap 使用双向链表来维护元素的顺序，存入和输出时顺序一致。

- TreeMap 按照 key 升序排列，实现 Comparator 接口，重写 compare 方法可自定义排序。

### HashMap 原理

**特点**

实现了 cloneable、Serializable 接口，允许键值为 null，无序，非线程安全。

HashMap 采用 **数组+链表** 来存储键值对，包含了一个 Entry 类型的数组 table，Entry 链表存储着键值对，有 next 指针指向下一个 Entry，初始化容量 16，负载因子 0.75。

**put**

使用 key 计算 hashCode 并使用扰动函数处理，再用 `hash & (n-1)` 位运算确定数组下标， key 和 hashCode 不存在时，插入链表头部，存在时则替换旧值。当链表长度 >= 8 **且数组长度 >= 64** 时转为红黑树。

**get**

根据 key 计算 hash 值，通过 hash 值寻找 table 的位置，遍历该位置的链表，查找 key 和 hashCode 是否存在，存在则返回 value，不存在则返回 null。

**扩容**

当数组长度超出了阈值时，创建一个长度为原来 2 倍的新数组，重新计算 hash 值确定每个数据的位置，并重新设置 hashMap 的扩容阀值。

#### 为什么不直接采用经过 hashCode 计算的值，还要用扰动函数额外处理

扰动函数让高位也参与运算，减少碰撞。

#### 为什么用位运算而不是取模

位运算比取模运算快得多。

#### 为什么数组长度必须是 2 的次幂

- 让位运算精准等于取模，保证哈希分布均匀。
- 扩容时可以高效迁移。

#### JDK 1.8 HashMap 改动

- 引入红黑树优化长链表查询。
- 头插法改尾插法解决多线程扩容死循环。
- 先插入后扩容避免无意义扩容。

#### 与 ConcurrentHashMap 的区别

- ConcurrentHashMap 对整个桶数组进行了分段，每一个分段上都用 Lock 锁进行保护，线程安全且粒度更细。

- 不允许 null 键值。

## 多线程

### Java 中创建线程的方式有哪些

#### 继承 Thread 类

多个线程各自完成各自任务，各线程互相独立，但由于 Java 单继承机制，局限性高

```java
public class MyThread extends Thread {
    @Override
    public void run() {
        // 线程执行的代码
    }

    public static void main(String[] args) {
        MyThread myThread = new MyThread();
        myThread.start(); // 启动线程
    }
}
```

#### 实现 Runnable 接口

各线程协作完成一个任务，可被多个 Thread 对象共享 Runnable 资源，避免了单继承的局限性

```java
public class MyRunnable implements Runnable {
    @Override
    public void run() {
        // 线程执行的代码
    }

    public static void main(String[] args) {
        Thread thread = new Thread(new MyRunnable());
        thread.start(); // 启动线程
    }
}
```

#### 使用线程池

缓存了一定数量的线程，线程的创建和销毁开销很大，线程池通过复用线程降低了开销，提高对线程的使用效率。

线程池中有 6 个核心参数：

![[线程池配置.png]]

ThreadPoolExecutor 类 = 线程池的真正实现类，开发者可根据不同需求配置核心参数，从而实现自定义线程池。

**常驻线程池的核心线程数如何设置？**

- **CPU 密集型任务**：核心线程数 = CPU 核心数 + 1。
- **IO 密集型任务**：核心线程数 = CPU 核心数 × 2。

```java
ThreadPoolExecutor executor = new ThreadPoolExecutor(
    2,                                    // corePoolSize：核心线程数
    5,                                    // maximumPoolSize：最大线程数
    60,                                   // keepAliveTime：非核心线程空闲存活时间
    TimeUnit.SECONDS,                     // 时间单位
    new LinkedBlockingQueue<>(10),        // workQueue：等待队列
    Executors.defaultThreadFactory(),     // threadFactory：线程工厂
    new ThreadPoolExecutor.AbortPolicy()  // handler：拒绝策略
);

public class MyRunnable implements Runnable {
    @Override
    public void run() {
        // 线程执行的代码
    }

    public static void main(String[] args) {
        // 创建一个固定大小的线程池
        ExecutorService executorService = Executors.newFixedThreadPool(5); 
        for (int i = 0; i < 10; i++) {
            executorService.submit(new MyRunnable()); // 提交任务到线程池
        }
        executorService.shutdown(); // 关闭线程池
    }
}
```

任务提交后按照**核心线程→任务队列→非核心线程→拒绝策略**的顺序处理。

1. 优先使用核心线程（常驻），因为它们是预先创建好的，响应最快。
2. 当池中的线程数 > 核心线程数，任务队列未满时，任务先入队列排队等待执行。
3. 当任务队列已满时，如果线程池中的线程数 < 最大线程数，会创建一个非核心线程处理任务。
4. 若最大线程数也满了，则该任务无法执行，执行对应拒绝策略。

根据参数的不同配置，Java 中最常见的线程池有 4 类(工厂方法)：

- 定长线程池（`FixedThreadPool`）
- 定时线程池（`ScheduledThreadPool` ）
- 可缓存线程池（`CachedThreadPool`）
- 单线程化线程池（`SingleThreadExecutor`）

![[默认线程池区别.png]]

不允许使用 `Executors` 创建线程池，原因就是无界队列和无限线程。

### 实现线程同步的方式有哪些

#### synchronized

- 对象锁 & 实例方法

  同一个实例的多个 synchronized 方法互斥。
  
  不同实例之间不互斥。
  
  非 synchronized 方法不需要锁，任何时候都可以访问。

修饰方法时存在缺陷：若修饰 1 个大的方法，将会大大影响效率。使用 `Synchronized`关键字声明代码块，灵活性高，可针对任意代码块 & 任意指定上锁的对象。

---
* synchronized 修饰代码块 

  修饰代码块时，需要指定锁对象，同一时刻只有持有该锁对象的线程才能执行该代码块。

---
- 类锁 & 静态方法

  类锁锁的是 `类名.class` 对象，全局唯一。静态 synchronized 方法和非静态 synchronized 方法之间不互斥。
---

区别：

![[锁类型.png]]

代码示例：
  ```java
  public void Method(){ 
    synchronized (this){ 
     System.out.println("我是对象锁"); 
     try{ 
           Thread.sleep(500); 
        } catch (InterruptedException e){ 
           e.printStackTrace(); 
          } 
       } 
     } 
  
  public void Method2(){ 
    synchronized (Test.class){ 
     System.out.println("我是类锁"); 
     try{ 
           Thread.sleep(500); 
        } catch (InterruptedException e){ 
           e.printStackTrace(); 
          } 
      } 
   } 
  ```

#### Lock

**Lock**：接口，定义了锁的基本操作（`lock()`、`unlock()`、`tryLock()`、`newCondition()` 等）。

**ReentrantLock**：`Lock` 最常用的实现，**可重入**（同一线程可重复获取同一把锁，内部维护持有计数）。底层基于 AQS（AbstractQueuedSynchronizer）实现。

**Condition**：**必须通过某把锁的 `newCondition()` 创建**，它把“等待/通知”机制从 `Object` 的 `wait/notify` 中解耦出来。关键优势是：**一把锁可以创建多个 Condition，实现多路等待队列**，而 `synchronized` 只能有一个等待集。

```java
// Lock 的完整使用方式
Lock lock = new ReentrantLock();

lock.lock(); // 获取锁
try {
    // 临界区代码
} finally {
    lock.unlock(); // 必须在 finally 中释放，防止死锁
}

// Lock 的高级特性
ReentrantLock reentrantLock = new ReentrantLock();

// 1. 可中断锁
lock.lockInterruptibly(); // 等待过程中可被中断

// 2. 超时锁
boolean acquired = lock.tryLock(3, TimeUnit.SECONDS); // 等待 3 秒，超时放弃

// 3. 公平锁（按等待顺序获取锁）
Lock fairLock = new ReentrantLock(true);

// 4. 多 Condition（精确唤醒）
Condition condition = lock.newCondition();
condition.await();     // 释放锁并进入等待。
condition.signal();    // 唤醒该条件队列中等待最久的一个线程。
condition.signalAll(); // 唤醒全部，更安全但开销更大。
```

#### synchronized 与 Lock 的区别

*   synchronized 是 Java 中的关键字，Lock 是一个接口。
*   synchronized 会自动释放锁，Lock 必须手动释放锁。
*    synchronized 不能中断锁，Lock 可以用 interrupt 来中断等待。
*   synchronized 是非公平锁，它无法保证等待的线程获取锁的顺序(非先到先得)，Lock 可以设置是否为公平锁。

#### CAS 

CAS 叫做比较并交换，是一种非阻塞同步，乐观锁。

CAS 指令需要有 3 个操作数，分别是内存地址 V、旧的预期值 A 和新值 B。当执行操作时，只有当 V 的值等于 A，才将 V 的值更新为 B。**原子类 Atomic 应用了 CAS 原理**。

> **比较的是：内存里的“当前实时值” 是否等于 我拿到的“旧值副本”。**

1. 线程 A 执行 `CAS(V, 100, 90)`，发现 V(100) == A(100)，**比较成功**，更新为90。
    
2. 线程 B 执行 `CAS(V, 100, 90)`，此时它去 **“比较”** 内存 V，发现 V 的当前值已经变成了 **90**，而自己手里的旧预期值 A 还是 **100**。
    
3. **比较失败（V != A）**！说明数据在你计算的过程中被别人动过了。
    
4. 线程 B 放弃这次更新，**要么重试（自旋）**，重新读最新的余额（90），再算新值（80），重新比较；**要么报错**。

**ABA 问题**

某个值原始值为 A，被修改成了 B，然后又被改成了 A，CAS 认为该值没有变更过，可以通过**添加版本号**来加强验证解决 ABA 问题。

### 并发的三大特性

**原子性**

一个操作要么全部执行并且执行的过程不会被任何因素打断，要么就都不执行。

**可见性**

当一个线程修改了共享属性的值，其他线程能够立即看得到修改的值。

**有序性**

程序运行的顺序和代码编写的顺序一致，但为了提高性能，编译器会对代码进行重新排序，重新排序的结果要和单线程执行程序顺序一致。指令重排序不会影响单个线程的执行，但是会影响到多线程并发执行的正确性。

### 什么是 volatile，与 synchronized 的区别

**volatile 作用**

默认情况下线程中变量的修改，对于其他线程并不是立即可见，使用 volatile 修饰变量后：

1. 保证可见性。修改后立即写入主内存，其他线程立即可见。

2. 保证有序性。禁用指令重排。

**重要区别**

volatile 不能保证线程的原子性，且只能用于变量中。

### volatile 关键字这么好，可不可以每个地方都使用

不行，只有当需要保证线程安全时才去使用它，否则频繁读写主内存消耗性能。

### 多线程环境下 i++ 这种操作使用 volatile 能保证结果准确吗

由于 Java 运算的非原子性，volatile 不能保证运算的原子性，所以是不安全的。

### sleep 与 wait 区别

| 维度       | `Thread.sleep()`                          | `Object.wait()`                                               |
| -------- | ----------------------------------------- | ------------------------------------------------------------- |
| **归属**   | `Thread` 的静态方法                            | `Object` 的实例方法                                                |
| **调用条件** | 任意地方都可调用                                  | 必须在 `synchronized` 块/方法中，持有该对象锁                               |
| **锁释放**  | ❌ 不释放任何锁                                  | ✅ 释放当前对象的监视器锁                                                 |
| **线程状态** | `RUNNABLE` → `TIMED_WAITING` → `RUNNABLE` | 无超时：`WAITING`；带超时：`TIMED_WAITING`；被唤醒后：`BLOCKED` → `RUNNABLE` |
| **唤醒方式** | 时间到自动醒                                    | 被 `notify()` / `notifyAll()` 唤醒，或超时、中断                        |
| **中断响应** | 抛 `InterruptedException`，清除中断标志           | 同样抛 `InterruptedException`，清除中断标志；但抛异常前会重新获取锁                 |
| **典型用途** | 单纯暂停执行、模拟延时                               | 线程间条件等待/通知                                                    |

### notify 和 notifyAll 区别

notify 随机唤醒一个 wait 的线程。

notifyAll 唤醒所有在 wait 的线程。

### 两道经典题

- 2 个线程交替打印 1-100

```java
class MyRunnable implements Runnable {
    private int number = 1;
    @Override
    public void run() {
        while (true) {
            synchronized (this) {
                // 唤醒另一个等待的线程
                notify();  
                if (number <= 100) {
                    System.out.println(Thread.currentThread().getName() + ": " + number);
                    number++;
                    try {
                     //当前线程等待并释放锁
                     wait();
                    } catch (InterruptedException e) {}
                } else {
                  break;
                }
            }
        }
    }
}

public static void main(String[] args) {
     MyRunnable myRunnable = new MyRunnable();
     Thread t1 = new Thread(myRunnable, "线程 1");
     Thread t2 = new Thread(myRunnable, "线程 2");
     t1.start();
     t2.start();
}
```

2 个线程交替打印 1-100 的奇偶数

```java
class MyRunnable implements Runnable {
    private int number = 1;
    @Override
    public void run() {
        while (true) {
            synchronized (this) {
                // 唤醒另一个等待的线程
                notify();  
                if (number <= 100) {
                    System.out.println(Thread.currentThread().getName() + ": " + number);
                    number++;
                    try {
                     //当前线程等待并释放锁
                     wait();
                    } catch (InterruptedException e) {}
                } else {
                  break;
                }
            }
        }
    }
}

public static void main(String[] args) {
     MyRunnable myRunnable = new MyRunnable();
     Thread t1 = new Thread(myRunnable, "奇数");
     Thread t2 = new Thread(myRunnable, "偶数");
     t1.start();
     t2.start();
}
```

- 生产者消费者模型

  - BlockingQueue

  - wait + notify
```java
class BreadFactory {
    private int breadCount = 0;  // 面包数量
    private final int MAX_BREAD = 5;  // 最大容量
    
    // 生产者方法
    public synchronized void produce() {
        while (breadCount >= MAX_BREAD) {
            try {
                System.out.println(Thread.currentThread().getName() + ": 面包满了，等待消费...");
                wait();  // 生产者等待
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        }
        breadCount++;
        System.out.println(Thread.currentThread().getName() + ": 生产了一个面包，当前数量: " + breadCount);
        notifyAll();  // 唤醒可能等待的消费者
    }
    
    // 消费者方法
    public synchronized void consume() {
        while (breadCount <= 0) {
            try {
                System.out.println(Thread.currentThread().getName() + ": 没有面包了，等待生产...");
                wait();  // 消费者等待
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        }
        breadCount--;
        System.out.println(Thread.currentThread().getName() + ": 消费了一个面包，当前数量: " + breadCount);
        notifyAll();  // 唤醒可能等待的生产者
    }
}

public class BakeryTest {
    public static void main(String[] args) {
         //创建资源对象
        BreadFactory bf = new BreadFactory();
        
        // 生产者线程，run 方法的 lambda 表达式写法。
        Thread producer = new Thread(() -> {
            for (int i = 0; i < 10; i++) {
                bf.produce();
                try {
                    Thread.sleep(100);  // 模拟生产时间
                } catch (InterruptedException e) {
                    e.printStackTrace();
                }
            }
        }, "生产者");
        
        // 消费者线程，run 方法的 lambda 表达式写法。
        Thread consumer = new Thread(() -> {
            for (int i = 0; i < 10; i++) {
                bf.consume();
                try {
                    Thread.sleep(150);  // 模拟消费时间
                } catch (InterruptedException e) {
                    e.printStackTrace();
                }
            }
        }, "消费者");
        
        producer.start();
        consumer.start();
    }
}
```

# Kotlin

## kotlin 与 Java 相比有哪些优点和缺点

优点

- Kotlin 引入了可空类型，减少了空指针异常的风险。
- 函数式编程提供了更强大的扩展性和灵活性，减少了样板代码。
- 类型推断减少了代码中的类型声明。
- 支持扩展函数、属性。
- 支持原生的协程，提供了轻量级的并发解决方案。
- KTX 扩展。

缺点

- 编译速度可能不如 Java。
- 会生成比 Java 更多的字节码，对 APK 体积有一定影响。

## 数据类 (data class) 的作用是什么，与普通类相比有何优势

`data class` 是 Kotlin 中专门用来**承载数据**的类。它的核心作用是：**编译器自动帮你生成一组处理数据时最常用的方法**，让你不用手写样板代码。

```kotlin
data class User(val name: String, val age: Int)
```

上面一行代码，相较于普通类，编译器会自动生成以下方法：

| 方法             | 作用                                          |
| -------------- | ------------------------------------------- |
| `equals()`     | 按属性值比较两个对象是否相等                              |
| `hashCode()`   | 基于属性值生成哈希码，配合 `equals()` 用于 HashMap、HashSet |
| `toString()`   | 输出 `User(name=Tom, age=20)` 这种可读字符串         |
| `copy()`       | 复制对象并可选择修改部分属性，生成新对象                        |
| `componentN()` | 支持解构声明，如 `val (name, age) = user`           |

**限制：**

- `data class` 不能是 `abstract`、`open`、`sealed`、`inner`。
    
- 主构造函数必须至少有一个参数，且所有参数必须是 `val` 或 `var`。
    
- 不能继承其他类（只能实现接口）。

`data class` **可以包含方法和业务逻辑**，只有当你的类**以行为为主、数据只是附带**，或者需要**继承、复杂状态管理时，才用普通类**。

## 扩展函数的原理是什么

扩展函数可以在不修改原有类定义的情况下，为类添加新的函数和属性。

编译器将其转换为静态方法，目标对象作为第一个参数传入，所以不会修改原有类的字节码。

**局限性**

- 无法访问私有成员
- 不能被子类重写
- 函数同名时，成员函数优先级高于扩展函数

## 高阶函数是什么，inline 在其中的作用是什么

满足以下条件之一的函数：

- **接收一个或多个函数作为参数**。

- **返回一个函数**。

 **Lambda 本质上是函数类型的实例**。在 JVM 上，它通常会被编译成一个对象（如 `Function1`、`Function2`），因此普通高阶函数**每次调用都可能产生额外的对象分配和方法调用开销**。

**内联（inline）** 是编译期的一种优化手段，把被调用函数的**函数体代码**直接“复制粘贴”到调用处，而不是通过函数调用的方式跳转过去执行。

**Lambda 参数内联**：把 Lambda 的代码直接替换到函数体内该 Lambda 调用处，Lambda 的代码也被“复制粘贴”进去了，不再需要创建 Lambda 对象，也不再需要 `invoke()` 调用。

**“局部”和“非局部”描述的是返回动作的影响范围**，Lambda 内**用 `return@label` 只退出自己**，是局部；**用 `return` 跳出 Lambda 并退出外层函数**，作用范围超出了局部，所以叫非局部。

| 关键字               | 修饰目标           | 核心作用                                                                                 |
| ----------------- | -------------- | ------------------------------------------------------------------------------------ |
| **`inline`**      | **函数**         | 在编译时将函数体（包括 Lambda 参数）直接“复制粘贴”到调用处，以消除高阶函数带来的运行时开销。                                  |
| **`crossinline`** | **函数类型参数（形参）** | 对某个 Lambda 参数进行“加固”，**禁止其使用非局部返回（`return`）**，但允许该参数在另一个执行上下文（如另一个 Lambda 或对象）中被间接调用。 |

- **`inline`**：函数体内联，所有 Lambda 参数也内联(**有两层内联**)，允许非局部返回。
- **`crossinline`**：被标记的 Lambda 参数内联，但禁止非局部返回，适合跨上下文调用。
- **`noinline`**：被标记的 Lambda 参数不内联，禁止非局部返回，当成普通对象用。

## Kotlin与 Java 代码互操作的方式和注意事项

Java 返回值在 Kotlin 中是平台类型，既可能是 String 也可能是 String? ，需要开发者自己判断是否为 null。

@JvmStatic：让伴生对象的方法可以像 Java 静态方法一样调用。

@JvmField：暴露属性为 Java 字段(跳过 getter/setter)。

@JvmOverloads： 注解生成带有重载方法的类，以便 Java 代码调用。

## Kotlin 的 out T、in T 和 Java 通配符的区别

**Kotlin 的协变（`out`）与逆变（`in`）在概念和作用上，完全等同于 Java 的上界通配符（`? extends T`）和下界通配符（`? super T`）。**

| 概念     | Kotlin 关键字 | Java 通配符      | 核心记忆口诀             | 角色比喻                                        |
| ------ | ---------- | ------------- | ------------------ | ------------------------------------------- |
| **协变** | `out`      | `? extends T` | **生产者 (Producer)** | 只能往外取（读），不能往里放（写）                           |
| **逆变** | `in`       | `? super T`   | **消费者 (Consumer)** | 只能往里放（写），不能往外取（读）——或者取出来只能是 `Object`/`Any?` |

- **协变（`out`）的最底层是 `Nothing`**：`List<out Number>` 可以接收 `List<Nothing>`，因为 `Nothing` 是所有类型的子类。
    
- **逆变（`in`）的最顶层是 `Any?`**：`Comparable<in Number>` 可以接收 `Comparable<Any?>`，因为 `Any?` 是所有类型的父类，能比较任意对象当然能比较 `Number`。

**Java（使用处型变）**：你只能在**使用泛型的时候**加通配符。如果类本身没写通配符，每次使用都得重复写，非常啰嗦。

**Kotlin（声明处型变 + 使用处型变）**：你可以在**定义类的时候**就加上 `out` 或 `in`。这样在后续使用中，泛型关系自动生效，无需额外声明。

## kotlin 中为什么没有 ? 无界通配符？

**Kotlin 并不是没有无界通配符，它只是换了个写法——用 `*`（星投影）替代了 Java 的 `?`**。根本原因是 **`?` 在 Kotlin 中已经名花有主**，被用来表示可空类型了。

**`*` 的读写规则遵循 PECS：只能读（返回 `Any?`），不能写（除 `null` 外）。**

**Kotlin 的声明处型变（`out`/`in`）让大部分场景不需要显式通配符，直接写 `List<Any?>` 即可**。

## Kotlin 的委托是什么

Kotlin 委托分两种

- 类委托(接口委托)：把接口的实现委托给另一个对象。

- 属性委托：把属性的 get/set 逻辑委托给另一个对象。

  > 自定义属性委托：需要实现 getValue/setValue。

Kotlin 内置的三种属性委托

1.lazy（懒加载）

2.Delegates.observable（可观察）

3.Delegates.vetoable（可拦截）

## 协程是什么，与线程的关系是什么，如何在 Android 中使用协程

### 两者关系

协程是 Kotlin 提供的**用户态轻量级并发单元**，运行在线程之上，它允许在单线程内通过**暂停-恢复机制实现高效的并发效果**。

**核心特点**

 - **用同步的写法处理异步逻辑**。告别回调地狱。
 - **结构化并发**。父协程取消时，所有子协程自动取消，不会有**协程泄漏**的问题。

### 线程的缺点

线程相对于协程，主要有**四个缺点**：

1. **资源开销大**：每个线程默认约 1MB 栈内存，**创建、销毁需系统调用**，数量受限；而协程只有几十到几百字节堆内存，可以轻松创建数十万个。
    
2. **切换成本高**：线程是“内核态线程”，切换由**操作系统内核调度**；协程是“用户态任务”，切换由**用户态代码控制**，不依赖内核。
    
3. **阻塞式等待**：线程遇到 IO 会真正阻塞，占用线程资源，为了支持高并发只能不断创建新线程；协程是挂起，不阻塞线程，少量线程就能支撑大量并发。
    
4. **缺乏结构化并发**：线程启动后难以取消、错误默认不传播、生命周期需手动管理，容易内存泄漏；协程有父子 Job 层级，取消和异常会自动传播，生命周期由 CoroutineScope 统一管理。

总结一句话：**线程是重量级、被动的执行单元；协程是轻量级、协作式的，用少量线程实现高并发，并且代码更安全、更简洁。**

### 在 Android 中的使用方式

- 在 Activity 或 Fragment 中使用 lifecycleScope。

- 在 ViewModel 中使用 ViewModelScope。

- 自定义 CoroutineScope。手动创建 CoroutineScope 来管理协程，需要手动控制其生命周期，包括启动和取消协程(一般不推荐)。

  ```java
  class MySingleton {
      // 创建一个协程作用域，使用 IO 调度器，并持有顶级的 Job 以便于手动控制生命周期
      private val coroutineScope = CoroutineScope(Job() + Dispatchers.IO)
  
      // 示例方法，演示如何在单例中启动协程
      fun performBackgroundTask() {
          coroutineScope.launch {
              try {
                  // 这里执行你的后台任务，例如网络请求、数据库操作等
                  val result = withContext(Dispatchers.IO) {
                      // 模拟耗时操作
                      delay(1000)
                      "Task completed"
                  }
                  // 如果需要在主线程更新 UI，可以切换到主线程
                  withContext(Dispatchers.Main) {
                      // 更新UI逻辑
                      println(result)
                  }
              } catch (e: Exception) {
                  // 异常处理
                  println("An error occurred: ${e.message}")
              }
          }
      }
  
      // 当不再需要此单例时，应该取消所有关联的协程以避免内存泄漏
      fun cleanUp() {
          coroutineScope.cancel()
      }
  }
  ```

## 协程中 CoroutineScope、CoroutineContext、Job、Dispatchers 概念如何理解

### CoroutineScope-协程作用域

所有协程都必须通过一个 Scope 来启动。

核心作用是**管理协程的生命周期**，用于定义协程的运行范围（即协程能在什么范围内启动、运行和销毁）。

启动协程会创建一个新的 **Job**，这个新 Job 会成为父 Job 的**子项**。正是这种父子关系，构成了结构化并发的基础：取消父协程/Scope，会递归地取消所有子协程。

```kotlin
fun loadData() {
    viewModelScope.launch { // 1. 在主线程启动一个父协程
        try {
            // 2. 使用 coroutineScope 组织并发任务
            val (resultA, resultB) = coroutineScope {
                // 3. 启动并发子协程，无需指定Dispatcher
                val deferredA = async { repository.getDataA() }
                val deferredB = async { repository.getDataB() }
                // 4. 等待所有结果
                Pair(deferredA.await(), deferredB.await())
            }
            // 5. 在主线程处理结果
            _uiState.value = UiState.Success(resultA, resultB)
        } catch (e: Exception) {
            // 精准捕获 coroutineScope 内部抛出的任何异常
            _uiState.value = UiState.Error(e.message)
        }
    }
}
```

### CoroutineContext-协程上下文

本质是**一组键值对(Element)的集合**，用于存储协程运行所需的所有配置信息。集合里的每一个元素都是一个 `Element`，最重要的几个 `Element` 包括:

- **Job**: 控制协程的生命周期。
    
- **CoroutineDispatcher**: 决定协程在哪个线程上运行。
    
- **CoroutineName**: 给协程起个名字，方便调试。
    
- **CoroutineExceptionHandler**: 协程的全局异常处理器，统一捕获协程中的异常。

**关键特性：** CoroutineContext 有一个非常重要的特性：**叠加**（通过 `+` 操作符）。当两个 Context 相加时，如果它们有相同 `Key` 的 Element（比如两个 Job），那么右边的会覆盖左边的。

### Context 与 Scope 的关系是什么

CoroutineScope 本质是对 CoroutineContext 的“包装”，它的核心字段就是 coroutineContext。协程会继承 Scope 的 Context (也可在启动时指定新的 Context 覆盖)。Scope = Context + 协程启动器(launch/async)，Context 是配置数据，Scope 是使用这些数据管理协程的工具。

### Job-任务句柄

是协程的“任务句柄”。启动一个协程，会返回一个 Job 对象，通过它可以**跟踪协程状态、控制协程生命周期**。

- 取消协程(`job.cancel()`)。协作式取消，需协程内部配合。
    
- 等待协程执行完毕(`job.join()`)。类似 Java 的 Thread.join()，但 join() 是 suspend 函数，不阻塞线程）。
    
- 查询协程的状态(是否活跃、是否完成、是否取消等)。

**协程的状态是一个有限状态机**，包括：

New：协程已创建但未启动（仅通过 CoroutineStart.lazy 启动时会短暂处于此状态）。  

Active：协程正在运行（大多数协程的主要状态）。  

Completed：协程正常执行完毕（无异常）。  

Cancelling：协程正在被取消（处于取消过程中，资源释放阶段）。  

Cancelled：协程已被取消（最终状态）。

状态流转图：New → Active → Completed 或 Active → Cancelling → Cancelled。

**包含 2 种类型：**

- 普通 `Job`：父协程取消会“递归取消所有子协程”，子协程失败会导致父协程取消，进而取消所有兄弟协程。异常会向上传播，形成“一损俱损”的效果。
- `SupervisorJob`：父协程取消会“递归取消所有子协程”，但**子协程失败不影响父协程和其他兄弟协程，各子协程独立**。

**Job vs SupervisorJob**

| 方面       | Job             | SupervisorJob |
| -------- | --------------- | ------------- |
| 子 Job 失败 | 取消父 Job 和兄弟 Job | 仅影响该子 Job     |
| 父 Job 取消 | 取消所有子 Job       | 取消所有子 Job(相同) |
| 异常处理     | 自动传播            | 必须逐个处理子 Job   |
| 使用场景     | 应该一起失败的相关任务     | 独立任务          |
| 典型场景     | 数据库事务           | 多个 API 调用     |
###  Dispatchers-调度器

**决定了协程运行的线程**，未显式指定调度器时，则运行在当前线程中。

- `Dispatchers.Default`: **CPU 密集型**任务。它使用一个与 CPU 核心数相关的线程池。例如：排序、复杂计算。
    
- `Dispatchers.IO`: **I/O 密集型**任务。例如：网络请求、读写文件、数据库操作。它使用一个共享的、更大的线程池。
    
- `Dispatchers.Main`: **在主线程（UI线程）上运行**，用于更新 UI。
    
- `Dispatchers.Unconfined`: 一个特殊的调度器，不限制任何特定线程，**不常用**。

##  协程启动器 launch 和 async 的区别

**用于在 CoroutineScope 中启动协程**。

**launch-无返回值**

**执行一段“一劳永逸”的工作**，不关心最终结果。异常会抛到作用域的异常处理器。

**async-有返回值**

**执行一段工作并“异步获取”它的返回值**。通过调用 `Deferred.await()` 来获取结果（`T` 是结果的类型）,**`await()` 是一个挂起函数，会暂停当前协程，任务完成后返回结果**。异常会被 Deferred 捕获，在调用 await() 时抛出。

Deferred 是 Job 的子类，代表“有返回值的协程任务”，用于获取协程执行的结果（类似 Java 的Future）。**Future.get() 是阻塞式的（会卡住当前线程），而 Deferred.await() 是暂停式的，效率更高。**

## withContext 函数的作用是什么

**是一个“带返回值的线程切换工具”**，本质是一个 suspend 函数，用于在指定的 Dispatcher（线程）上执行代码块，并自动将结果返回给原线程（调用 withContext 的线程）。

```kotlin
scope.launch(Dispatchers.Main) { // 初始在主线程
    // 切换到 IO 线程执行（自动暂停当前协程）
    val data = withContext(Dispatchers.IO) { 
        fetchDataFromNetwork() // IO 线程执行网络请求
    }
    // 自动切回主线程（原 Dispatcher），继续执行
    updateUI(data) // 主线程更新 UI
}
```

如果不使用 withContext，而是直接用 launch 启动新协程切换线程，需要通过 Job.join() 或Deferred.await() 等待结果，代码更繁琐：

```kotlin
scope.launch(Dispatchers.Main) {
    //用 async 切换线程，需手动 await
    val deferred = async(Dispatchers.IO) {
     fetchDataFromNetwork() 
     }
    val data = deferred.await() // 需显式等待
    updateUI(data)
}
```

**withContext 的优势** 

自动恢复原线程：无需手动管理线程切换的“来回”，代码更线性。  

更简洁的返回值处理：直接将子线程结果作为函数返回值，避免 Deferred 的显式声明。  

性能优化：withContext 会复用当前协程的状态机，比启动新协程（launch/async）更轻量。

## delay 函数的作用是什么？

delay(timeMillis) 是协程中用于“非阻塞等待”的 suspend 函数，作用是让当前协程暂停指定时间，时间到后自动恢复执行。

##  什么是 suspend 函数？

suspend 函数是被 Kotlin 编译器标记为“可暂停执行”的特殊函数，它可以在执行过程中“暂停”，让出线程给其他任务，稍后再从暂停点“恢复”执行。

## 为什么 suspend 函数只能在协程或其他 suspend 函数中调用

因为“暂停-恢复”依赖协程的状态机和上下文，而这些机制只有在协程内部才存在，协程本质是一个“状态机”，能保存暂停时的状态，普通函数没有状态机支持，无法处理“暂停-恢复”。因此，Kotlin 编译器会强制检查：若在非协程/非 suspend 函数中调用 suspend 函数，会直接报错。

## suspend 函数和普通函数的区别是什么

- suspend 函数**可中途暂停，后续恢复**，普通函数是一次性执行到底的(除非抛异常)。
- suspend 函数**暂停时不占用线程**，普通函数执行时会一直占用线程直到返回。

## suspend 函数的底层实现原理是什么

Kotlin 编译器通过“CPS 转换”和“状态机生成”实现的，核心是将函数拆分为多个可断续执行的片段。

编译器会为 suspend 函数添加一个 Continuation 参数（续体），用于保存“暂停后需要继续执行的逻辑”。若 suspend 函数内部有多个暂停点（如多次调用 suspend 函数），编译器会将函数拆分为多个“状态”，每个状态对应一个暂停点前后的逻辑。

## 如何让多个协程“并行执行”？如何让多个协程“串行执行”？

1.并行执行（多个任务同时运行）

核心思路：同时启动多个协程，通过 join()（无返回值）或 await()（有返回值）等待所有任务完成。 

1.1 无返回值场景：用 launch 启动多个协程，调用 Job.join() 等待全部完成。

```kotlin
scope.launch {
    // 启动 3 个并行协程
    val job1 = launch { task1() }
    val job2 = launch { task2() }
    val job3 = launch { task3() }

    // 等待所有协程完成（并行执行，总耗时≈最长任务的时间）
    job1.join()
    job2.join()
    job3.join()
    println("所有任务完成")
}
```

1.2 有返回值场景：用 async 启动多个协程，调用 Deferred.await() 收集结果。

```kotlin
scope.launch {
    // 启动 3 个并行协程（带返回值）
    val deferred1 = async { task1() } // 返回结果1
    val deferred2 = async { task2() } // 返回结果2
    val deferred3 = async { task3() } // 返回结果3

    // 等待所有结果（并行执行）
    val result1 = deferred1.await()
    val result2 = deferred2.await()
    val result3 = deferred3.await()

    println("合并结果：$result1, $result2, $result3")
}
```

2.串行执行（多个任务按顺序执行）  

核心思路：在单个协程中按顺序调用 suspend 函数，或等待前一个协程完成后再启动下一个。

方式 1：顺序调用 suspend 函数（最简洁）

```kotlin 
scope.launch {
    // 按顺序执行（前一个完成后才开始下一个）
    val result1 = task1() // suspend函数1
    val result2 = task2(result1) // suspend函数2，依赖1的结果
    val result3 = task3(result2) // suspend函数3，依赖2的结果

    println("最终结果：$result3")
}
```

方式 2：先启动协程，再等待完成后启动下一个

```kotlin
scope.launch {
    // 启动第一个协程并等待完成
    launch { task1() }.join()

    // 第一个完成后，启动第二个
    launch { task2() }.join()

    // 第二个完成后，启动第三个
    launch { task3() }.join()

    println("所有任务按顺序完成")
}
```

## 如何正确取消一个协程？协程取消的机制是什么？

协程的取消是“协作式”的，即需要**被取消的协程主动配合检查取消状态**，才能真正停止执行。

所有协程启动后返回的 Job（或 Deferred）对象，调用其 cancel() 方法即可触发取消。

```kotlin
val job = scope.launch {
    repeat(10) { i ->
        println("执行第${i}次")
        delay(500) // 模拟耗时操作
    }
}

// 1 秒后取消协程
scope.launch {
    delay(1000)
    job.cancel()
    println("协程已取消")
}
```

**输出：**

执行第0次
执行第1次
协程已取消（1 秒后）`

**协作式取消的机制**

当调用 job.cancel() 时，协程的状态会变为 Cancelling，但不会立即停止，而是需要内部逻辑配合。

**取消标记**：协程内部可通过 isActive 属性检查是否被取消。

**suspend 函数触发**：当协程执行到 suspend 函数（如 delay、withContext）时，这些函数会先检查取消状态，若已取消则抛出 CancellationException，终止协程。

**为什么“需要任务配合”？**

如果协程内部执行的是纯计算任务且未调用任何 suspend 函数，也未检查 isActive，则即使调用cancel()，协程也会继续执行直到完成。

**正确的配合方式：**  

在循环中**检查 isActive 或 定期调用 suspend 函数**（如 yield()，主动让出线程并检查取消）。

```kotlin
val job = scope.launch {
    var i = 0
    while (isActive) { // 检查取消状态
        i++
        println("i = $i")
        yield() // 主动让出线程，同时检查取消
    }
}
```

## 哪些情况下协程是不可取消的？如何处理“必须执行完”的任务？

**协程不可取消的常见场景：**

1. 正在执行非 suspend 的计算密集型任务：若协程内部是**纯计算逻辑（无 suspend 函数）且未检查 isActive**，则无法被取消。  

2. 在 finally 块中执行的代码：协程被取消时，finally 块会继续执行（用于资源释放），此时 isActive 为 false，但代码仍会完成。  

3. 使用 NonCancellable 上下文：若在 withContext(NonCancellable) 中执行代码，即使协程被取消，该代码块也会执行完毕。

**处理“必须执行完”的任务：**

1. 利用 finally 块：协程被取消时，finally 块会保证执行，适合简单的资源释放。

2. 使用 NonCancellable 上下文：若 finally 块中包含 suspend 函数（如网络请求释放资源），直接调用会失败（因协程已取消，无法执行 suspend 函数），需用 withContext(NonCancellable) 包裹，临时恢复可取消性。

## 协程中如何处理异常

核心依赖“异常传播机制”和“统一异常处理器”，但 launch 与 async 因设计目标不同，在异常处理上存在关键差异，需针对性处理。

**协程异常处理的核心方式：**  

**局部 try-catch**：在协程内部直接捕获异常（最通用，类似 Java 的 try-catch）。  

**CoroutineExceptionHandler**：通过协程上下文配置**全局异常处理器**，统一捕获作用域内的未处理异常。

![[异常处理 lanuch VS async.png]]

## CoroutineExceptionHandler 的作用是什么

作用是**统一捕获作用域内未被局部处理的异常**，避免异常直接崩溃程序或被静默忽略，类似 Java 中的“全局异常处理器”。

**如何使用：**  

1、创建 CoroutineExceptionHandler 实例，定义异常处理逻辑。  

2、将其添加到协程作用域的上下文(CoroutineContext)中。

```kotlin
// 1、创建异常处理器
val globalHandler = CoroutineExceptionHandler { coroutineContext, exception ->
    val coroutineName = coroutineContext[CoroutineName]?.name ?: "未知协程"
    println("[$coroutineName] 发生异常：${exception.message}")
    // 可添加日志上报、UI 提示等逻辑
}

// 2、关联到协程作用域
val scope = CoroutineScope(Job() + Dispatchers.Main + globalHandler + CoroutineName("MainScope"))

// 3、启动协程（未局部处理的异常会被全局捕获）
scope.launch(CoroutineName("Task1")) {
    throw RuntimeException("网络请求超时") // 被 globalHandler 捕获
}

scope.launch(CoroutineName("Task2")) {
    try {
        throw RuntimeException("局部处理的异常") // 局部已捕获，不会触发全局处理器
    } catch (e: Exception) {
        println("局部处理：${e.message}")
    }
}
```

## 如何避免协程泄漏

指“协程已失去存在意义（如关联的页面已销毁），但仍在后台运行并占用资源”的现象。

**导致协程泄漏的常见操作：**

1. 协程未与生命周期绑定：如 Activity 销毁后，在其内部启动的协程仍在执行（未取消），导致Activity 实例被协程持有而无法回收（内存泄漏）。

2. 长时间运行的协程未设置取消条件：如无限循环的协程未检查 isActive，调用 cancel() 后仍继续运行，永远占用资源。

3. 使用全局作用域（GlobalScope）启动协程：GlobalScope 的生命周期与应用一致，若在此作用域启动协程且未手动取消，协程会一直运行到应用退出（即使相关业务已结束）。

**避免协程泄漏的核心方法：**

1.Android 中优先使用 viewModelScope（绑定 ViewModel 生命周期）、lifecycleScope（绑定Activity/Fragment 生命周期），这些作用域会在组件销毁时自动取消所有协程。

2.自定义作用域时，在相关生命周期结束时主动取消（如 onDestroy 中）。

3.除非确需“与应用同生命周期”的任务（如后台日志收集），否则禁止使用 GlobalScope，改用业务相关的局部作用域。

4.长时间运行的协程需定期检查 isActive 或调用 suspend 函数（如 delay、yield），确保能被及时取消。

## 如何让协程运行在自定义的 Java 线程池中

**大多数场景下直接用 `Dispatchers.IO` / `Dispatchers.Default` 就够了**，每个枚举值（`Default`、`IO`）是**独立的对象**，各自维护自己的**全局共享线程池**；`Main` 和 `Unconfined` 则没有自己的线程池。这会带来几个问题

1. **无法精细控制资源**：你没法限制“某个模块最多只能用 2 个线程”。
    
2. **无法隔离**：一个模块的慢任务可能把线程池占满，影响其他模块。
    
3. **无法定制线程属性**：线程名、优先级、拒绝策略都是固定的。

想实现这几种情况时才考虑使用自定义线程池。

将 Java `ExecutorService` 转换为协程调度器的标准方法是**使用扩展函数 `asCoroutineDispatcher()`**。

```kotlin
import kotlinx.coroutines.asCoroutineDispatcher
import java.util.concurrent.Executors

// 1. 创建自定义 Java 线程池
val myThreadPool = Executors.newFixedThreadPool(4)

// 2. 使用扩展函数转换为 CoroutineDispatcher
val myDispatcher = myThreadPool.asCoroutineDispatcher()

// 3. 在协程中使用
viewModelScope.launch(myDispatcher) {
    // 这段代码将运行在你的自定义线程池上
    // ...
}
```

## Kotlin Flow 是什么? 协作流程是怎样的?

Kotlin Flow 是一种**基于协程的响应式数据流**方案，用于**异步发射一系列数据**（支持多值发射），并通过操作符处理数据，最终被收集消费，它本质是“冷流”（默认特性），且完全融入 Kotlin 协程生态。

**协作流程：**  

1、下游调用 collect（或其他末端操作符）触发数据流启动。 

2、上游开始发射数据（如 emit(1)）。  

3、数据依次经过中间操作符处理（如 map 转换）。  

4、处理后的数据被下游收集并消费。  

5、当收集结束（如协程取消），上游停止发射，整个链路终止。

## Flow 基础使用方式

### 创建

1.**flow{ ... }**：最灵活的构建器，用于**自定义发射逻辑**（支持复杂操作，如网络请求、循环发射），内部可调用挂起函数（如 delay、网络请求）。

适用场景：需要动态生成数据（如从数据库分页加载、定时发射数据）。

代码示例：

```kotlin
val timerFlow = flow {
    for (i in 1..3) {
        delay(1000) // 挂起函数，每秒发射一次
        emit(i) // 发射 1,2,3
    }
}
```

2.**flowOf(vararg elements)**：**用于发射已知的固定数据序列（不可变）**。

适用场景：测试、模拟数据，或发射少量静态数据。  

代码示例：  

val stringFlow = flowOf("A", "B", "C") // 直接发射三个字符串。

3.**asFlow()**：扩展函数，**将其他类型（如 List、Sequence、Channel）转换为 Flow**。  

适用场景：将现有数据结构（如列表）转换为数据流，复用 Flow 操作符。 

代码示例：

val listFlow = listOf(10, 20, 30).asFlow() // 列表转 Flow

val channelFlow = Channel<>().asFlow() // Channel 转 Flow

### 收集

通过“末端操作符”触发收集，最常用的是 collect，其他还有 toList（收集为列表）、first（取第一个数据）等。

collect 的强制要求：collect 是挂起函数，必须在协程作用域中调用（如 CoroutineScope、lifecycleScope、viewModelScope），**收集过程默认在当前协程的线程中执行**（如需切换线程，需配合 flowOn 或 withContext）。

```kotlin
// 1. 在 ViewModel 中创建 Flow（上游在 IO 线程）
val userFlow = flow {
    // 模拟网络请求（IO 线程）
    val user = apiService.getUser()
    emit(user)
}.flowOn(Dispatchers.IO)  // 指定上游在 IO 线程执行

// 2. 在 Activity/Fragment 中收集（主线程，可直接更新 UI）
lifecycleScope.launch {  // lifecycleScope 默认在主线程
    userFlow.collect { user ->
        // 直接更新 UI（如 TextView）
        tvName.text = user.name
    }
}
```

### 终止条件

Flow 是“可终止的数据流”。

1.自然终止条件：  

上游发射完所有数据并正常结束（如 flow { emit(1); emit(2) } 发射完 1、2 后自动终止）。  

下游收集过程中抛出未捕获的异常（如 collect 中 throw Exception，会终止整个链路）。  

2.主动停止方式：

操作符控制：使用 take(n) 限制只接收前 n 个数据，接收完后自动终止。

取消协程：Flow 收集依赖协程，取消协程会立即终止收集，上游也会停止发射（适用于“用户主动退出页面”等场景）。

### 注意事项

构造 Flow 对象（写 `flow { }`、调用 `map` 等）不需要协程，因为这些操作只是保存 lambda、构造对象，不会执行任何 suspend 逻辑。真正执行 Flow 内部代码（`emit`、`transform`）是在 `collect` 时，而 `collect` 是 suspend 函数，必须在协程中调用，所以 `emit` 和 `transform` 自然也就在协程中执行了。

## Flow 操作符

### 转换类操作符

转换类操作符用于**将上游数据加工为新数据**。

| 操作符            | 一句话                         | 输入 → 输出                              |
| -------------- | --------------------------- | ------------------------------------ |
| `map`          | **1 个值 → 1 个值**，做同步变换       | `Flow<A>` → `Flow<B>`                |
| `transform`    | **1 个值 → N 个值**，可 emit 任意次  | `Flow<A>` → `Flow<B>`（N 不固定）         |
| `flatMapMerge` | **1 个值 → 1 个新 Flow**，并发展开合并 | `Flow<A>` → `Flow<B>`（A 映射为 Flow<B>） |

**核心区别就一点**：**每个上游值，产出了几个下游值？**

`map`：**固定 1 个**
`transform`：**0 到 N 个，你随意**
`flatMapMerge`：**展开成一个新的 Flow，并发收集**

1.map(transform: (T) -> R)：最简单的转换，**一对一映射（一个输入对应一个输出）**。  

2.transform(block: suspend TransformScope<>.(T) -> Unit)：最灵活的转换，支持多值发射、空发射或改变类型（**一个输入可对应 0~N 个输出(通过 emit 发射多次)**）。  

3.flatMapConcat/flatMapMerge/flatMapLatest：**将上游数据转换为子 Flow，并合并子 Flow 的数据（一对多映射，输入→子Flow→合并结果）**，三者的区别在于子 Flow 的执行顺序：  

flatMapConcat：串行执行子 Flow（前一个子 Flow 完成后再执行下一个）。  

flatMapMerge：并行执行子 Flow（同时启动多个子 Flow，数据按发射顺序合并）。  

flatMapLatest：只保留最新的子 Flow（新子 Flow 启动时，取消前一个未完成的子 Flow）。  

### 过滤类操作符

过滤类操作符用于**筛选上游数据**，只保留符合条件的数据。

1.filter(predicate: (T) -> Boolean)：保留满足条件（返回 true）的数据。

2.take(count: Int)：只保留前 count 个数据，接收完后自动终止 Flow。

3.distinctUntilChanged()：过滤**连续重复**的数据（只保留与前一个不同的数据），适用于状态监听，避免重复刷新。

### 末端操作符

末端操作符是触发 Flow 执行的“开关”，Flow 是惰性的，只有调用末端操作符后，上游发射和中间操作才会实际执行，**末端操作符都是挂起函数，必须在协程中调用**。

1.collect(action: suspend (T) -> Unit)：最基础的末端操作符，持续收集所有数据。

2.toList()：将所有数据收集到一个列表中，Flow 终止后返回列表。

3.first()：获取第一个数据，拿到后立即终止 Flow（忽略后续数据）。

4.single()：要求 Flow 只发射一个数据，否则抛出异常（确保数据唯一性）。

5.count()：统计数据总数，Flow 终止后返回数量。

### 三者关联

![[Flow 3 步流程.png]]

## 如何为 Flow 配置线程，与 withContext 有什么区别

核心通过 **flowOn 操作符控制上游线程**，配合**收集所在协程的上下文控制下游线程**。

flowOn 的作用：指定“当前操作符之前的上游代码”运行的线程（包括发射逻辑和之前的操作符），不影响下游代码的线程。若有多个 flowOn，最后一个 flowOn 决定上游最终线程。

**与 withContext 的区别：**  

flowOn 影响的是“上游整个链条”的线程（从发射源到当前操作符之前的所有逻辑）。

withContext 仅影响“其代码块内部”的线程，不改变上下游的线程。

**Flow 的线程模型设计遵循“生产者-消费者分离”原则**：  

上游（生产者）负责产生数据，可能涉及 IO 操作（如网络请求、数据库读取），需要在后台线程执行，由 flowOn 统一指定。

下游（消费者）负责处理数据（如更新 UI），通常需要在主线程执行，由收集所在的协程上下文（如 lifecycleScope 默认主线程）决定。

## 协程不是已经能处理异步了吗，为什么还要 Flow？

### 基础概念

**`suspend` 函数解决的是“一次异步返回一个结果”，`Flow` 解决的是“异步返回多个结果（数据流）”。**

可以把协程体系分为三个层次：

|层次|工具|解决的问题|
|---|---|---|
|**单次异步**|`suspend` 函数|一次异步调用，返回一个结果|
|**多次异步（流）**|`Flow`|异步返回多个结果，可组合、可变换|
|**并发协调**|`launch` / `async` / `coroutineScope`|启动多个协程，协调它们的生命周期和结果|

所以 **Flow 不是协程的替代品，也不是协程的“附加功能”，而是协程体系中处理“异步数据流”的标准工具**。

### Flow vs RxJava Observable

| 维度        | RxJava `Observable`                                | Kotlin `Flow`                       |
| --------- | -------------------------------------------------- | ----------------------------------- |
| **所属体系**  | 独立的响应式框架                                           | Kotlin 协程库的一部分                      |
| **背压支持**  | 需要区分 `Observable` / `Flowable`                     | `Flow` 天然支持背压（挂起代替缓冲）               |
| **线程切换**  | `subscribeOn` / `observeOn`                        | `flowOn`（只影响上游）                     |
| **取消机制**  | 通过 `Disposable` 手动管理                               | 跟随协程作用域，自动传播                        |
| **错误处理**  | `onErrorReturn` 等操作符                               | `try-catch` + `catch` 操作符           |
| **操作符数量** | 极其丰富（数百个）                                          | 够用（几十个核心操作符）                        |
| **学习曲线**  | 陡峭（多种类型：`Single`/`Maybe`/`Completable`/`Flowable`） | 平缓（只有 `Flow` 一种）                    |
| **与协程集成** | 需要适配器                                              | 原生，无缝集成                             |
| **冷热流**   | `Observable` 默认冷，`Subject` 热                       | `Flow` 冷，`StateFlow`/`SharedFlow` 热 |
**Flow 是 RxJava 的推荐替代方案，是处理异步流的首选方案**。

### 不用 Flow，基础协程够用吗？

**对于很多场景，够用。**

**问自己一个问题：“这个数据会变化多次吗？”**

- 只会返回一次 → `suspend` 函数就够了
    
- 会持续变化、需要监听 → 用 `Flow`

**持续性异步数据流，就是「一个不会自己结束的管道，数据随时间异步地、一个接一个地从中流出，你随时可以开始接收，也随时可以停止接收」。**

## Flow 冷流的特点是什么？与热流的区别？

1.冷流的核心特点可概括为“按需工作，一对一绑定”。

不收集则不发射：冷流的上游只有在被下游收集时才会启动工作，没有收集者时，上游不会执行任何发射逻辑。  

收集者独立：每个收集者都会触发上游重新执行发射逻辑（即多个收集者会对应多个独立的上游实例），彼此数据不共享。

2.热流是指“独立于收集者工作，数据可被多收集者共享”的数据流。

发射不依赖收集：热流的上游会主动发射数据，无论是否有收集者（启动后持续工作）。  

多收集者共享数据：所有收集者共享同一个上游实例，接收的数据是相同的（除非配置了重放策略）。

![[冷流 VS 热流.png]]

## 哪些 Flow 实现是热流，它们的区别是什么

**StateFlow 和 SharedFlow 是官方提供的热流实现。**

![[StateFlow VS SharedFlow.png]]

1.**StateFlow 是专为“状态管理”设计的热流，持有当前状态的可观察容器**。不适合发送一次性事件（如弹窗、导航），因为其“粘性发射”会导致**新页面重建时重复接收旧事件**。

核心特点如下：

**持有最新状态**：始终存储一个“当前值”，新收集者会立即收到这个最新值（粘性发射）。  

**自动去重**：若新发射的值与当前值相同（equals 判断），则不会通知收集者（避免无效刷新）。  

**多收集者状态共享**：所有收集者共享同一状态，状态更新时同时收到通知。

2.**SharedFlow 是更灵活的热流，适用于事件分发场景**。

一次性事件的核心要求是“只被消费一次”，且“新收集者不应收到旧事件”。

核心特性如下：

**无默认值**：不持有状态，**只负责转发数据**。  

**可配置重放策略**：通过 replay 参数设置对新收集者重放的历史数据量（默认 0，即不重放）。  

**缓冲区与溢出策略**：通过 bufferCapacity 和 onBufferOverflow 控制数据积压时的处理逻辑（如丢弃旧数据/新数据）。

```kotlin
// 创建 SharedFlow
val eventFlow = MutableSharedFlow<String>(  
    replay = 1, // 新收集者会收到最后1条数据  
    extraBufferCapacity = 3,  
    onBufferOverflow = BufferOverflow.DROP_OLDEST // 缓冲区满时丢弃旧数据  
)
```

replay: Int：对新收集者重放的历史事件数量（默认 0）。

extraBufferCapacity: Int：缓冲区大小（默认 0），用于暂存未被收集的事件。

onBufferOverflow：缓冲区满时的处理策略（默认 SUSPEND）。

## 冷流和热流如何切换

**1. `shareIn`：转为 `SharedFlow` (通用广播)**

`shareIn` 将冷流转换为一个 `SharedFlow`。它**不需要初始值**，你可以通过 `replay` 参数控制向新订阅者重放多少个历史数据。适合**事件流**或**不需要初始状态**的共享数据。

```kotlin
val sharedFlow: SharedFlow<Location> = locationSource
    .shareIn(
        scope = viewModelScope, // 热流依赖的协程作用域
        started = SharingStarted.WhileSubscribed(5_000), // 启动/停止策略
        replay = 1 // 向新订阅者重放最近 1 个值
    )
```

**2. `stateIn`：转为 `StateFlow` (状态持有)**

`stateIn` 将冷流转换为 `StateFlow`。它**必须提供一个 `initialValue`**，并且会自动向新订阅者重放**最新的状态值**，同时对相同的值进行去重。这是 **UI 状态管理**的标准做法。

```kotlin
val uiState: StateFlow<UiState> = repository.userFlow
    .map { user -> UiState.Success(user) }
    .stateIn(
        scope = viewModelScope,
        started = SharingStarted.WhileSubscribed(5_000),
        initialValue = UiState.Loading // 必需：初始状态
    )
```

`started` 参数决定了热流的上游生产者**何时启动、何时停止**，对性能和资源管理至关重要。

| 策略                    | 行为                        | 适用场景                           |
| --------------------- | ------------------------- | ------------------------------ |
| **`Eagerly`**         | 立即启动，不管有无订阅者              | 需要立即开始预热、且数据必须始终可用的场景          |
| **`Lazily`**          | 第一个订阅者出现时启动，之后**永不停止**    | 数据需要长期缓存，但可以容忍延迟初始化的场景         |
| **`WhileSubscribed`** | 有订阅者时启动，**无订阅者时停止**（可设超时） | **最推荐用于 UI 状态**，能在界面不可见时自动释放资源 |
`WhileSubscribed(5_000)` 是 Android 开发中的常用配置：当界面停止收集后，上游会**延迟 5 秒**再停止，以应对屏幕旋转等短暂的配置变更，避免不必要的重建。

**不要**在函数内部每次都创建一个新的热流实例。`shareIn`/`stateIn` 应该**作为属性声明并复用**，否则每次调用都会创建一个新的共享流。

## 什么是背压？Flow 如何处理背压？不同策略区别是什么？

### 基础概念

背压是**生产者-消费者模型**中的一个根本问题：

> **生产者生产的速度 > 消费者消费的速度时，该怎么办？**

如果不管，会有两种后果：

- **不缓冲**：生产者必须等消费者，否则数据堆积在内存里 → 内存溢出。
    
- **无限制缓冲**：数据堆积在队列里，内存持续增长 → OOM。

背压的本质是：**当消费者来不及处理时，如何让生产者慢下来，或者有策略地丢弃数据，从而避免内存失控。**

**Flow 天生就有最基础的背压机制：挂起**。生产者与消费者在同一协程中串行执行，消费者慢，生产者就自动被挂起等待。不会丢失任何数据，也不会内存堆积。但**缺点是生产者和消费者不能并发**。

### 三种策略

| 维度          | `buffer()` | `conflate()` | `collectLatest()` |
| ----------- | ---------- | ------------ | ----------------- |
| **机制**      | 加缓冲区       | 缓冲区=1，覆盖旧值   | 新值取消旧处理           |
| **是否丢数据**   | ❌ 不丢       | ✅ 丢弃中间值      | ✅ 中断未完成处理         |
| **消费者拿到的值** | 所有值，按顺序    | 只拿到最新值       | 只完整处理最新值          |
| **生产者是否阻塞** | 缓冲区满时阻塞    | 不阻塞（覆盖旧值）    | 不阻塞（依赖下游）         |
| **并发程度**    | 生产者与消费者并发  | 生产者与消费者并发    | 取决于上游             |
| **适用场景**    | 所有数据都要处理   | 只关心最新状态      | 旧处理应被取消           |
| **典型例子**    | 批量日志上传     | UI 滚动位置更新    | 搜索框实时搜索           |

## 收集 Flow 如何避免内存泄漏

Android 推荐用 **lifecycleScope + repeatOnLifecycle** 绑定生命周期。

repeatOnLifecycle 的优势：当生命周期状态低于指定阈值（如 STARTED）时，会完全取消收集（上游停止发射），状态恢复时，重新启动收集。

```kotlin
// Activity/Fragment 中收集 Flow
lifecycleScope.launch {
    // 当生命周期处于 STARTED 及 以上时才收集，否则取消
    repeatOnLifecycle(Lifecycle.State.STARTED) {
        viewModel.uiState.collect { state ->
            // 更新 UI（只在页面可见时执行）
        }
    }
}
```

## 如何自定义 Flow？

自定义 Flow 通过 flow 构建器实现，核心是在 flow { ... } 块中用 emit 发射数据，适合封装复杂数据流（如结合回调、监听系统服务）。

```kotlin
import kotlinx.coroutines.channels.awaitClose
import kotlinx.coroutines.flow.callbackFlow

// 1. 系统网络回调（传统回调方式）
val connectivityManager = getSystemService(Context.CONNECTIVITY_SERVICE) as ConnectivityManager

// 2. 转换为 Flow
fun getNetworkStateFlow(): Flow<Boolean> = callbackFlow {
    // 发射初始状态
    trySend(isNetworkAvailable())

    val callback = object : ConnectivityManager.NetworkCallback() {
        override fun onAvailable(network: Network) {
            trySend(true)
        }

        override fun onLost(network: Network) {
            trySend(false)
        }
    }

    connectivityManager.registerDefaultNetworkCallback(callback)

    // Flow 取消时注销回调（避免内存泄漏）
    awaitClose {
        connectivityManager.unregisterNetworkCallback(callback)
    }
}

// 3. 使用自定义 Flow
lifecycleScope.launch {
    getNetworkStateFlow().collect { isConnected ->
        println("网络状态：${if (isConnected) "可用" else "不可用"}")
    }
}
```

关键：用 awaitClose 在 Flow 取消时释放资源（如注销监听、关闭连接），确保自定义 Flow 的安全性。

## Channel

Channel 是 Kotlin 协程生态中用于**协程间异步通信**的核心工具，本质是“带协程挂起特性的队列”，支持在不同协程之间安全传递多值数据，且发送/接收操作均为挂起函数。


# 网络

## HTTP 不同版本有什么区别

### HTTP 1.0

1. 短连接。一次请求-响应完成后，TCP 连接立即关闭，不会长期保留通道。

2. 无状态。HTTP 协议本身不存储任何客户端的上下文信息，服务器不会记住上一次请求的用户身份、操作记录，每一次请求都是完全独立的，服务器收到请求→处理→响应后，就彻底遗忘该客户端，若需要保持登录、会话状态，必须依赖 Cookie、Session、Token 等额外机制实现。

### HTTP 1.1

1.  新增了 Keep-Alive 复用 TCP 通道，但通信模型依然是「客户端请求→服务器响应」，服务器仍然无法主动推送。

2.  管道机制。同一个 TCP 连接里面，客户端可以同时发送多个请求。但**响应必须按发送顺序返回**，如果前面的请求处理缓慢，会产生队头堵塞问题。但由于队头阻塞问题严重，且服务器实现复杂，**现代浏览器和服务器实际上都禁用了管道机制**。并发策略是通过**浏览器多开 TCP 连接**来实现的。

### HTTP 2.0

1.  多路复用。允许在**单个 TCP 连接上并行**发送多个请求和响应，服务端不用按照顺序返回，避免了队头堵塞。

2. 使用二进制传输，比文本格式速度更快。

3.  头部压缩。压缩请求头信息，且相同的信息只发送一次。

4.  服务端推送。**可以“猜测”并主动将 CSS、JS 等资源推送给浏览器缓存**，但并不能随时主动推送。

### HTTP 3.0

**弃用了 TCP，转而使用基于 UDP 的 QUIC 协议**，极大提升了弱网环境下的速度和稳定性。也包含多路复用、二进制传输、头部压缩、服务端推送等特性。

## HTTP 状态码分类有哪些

1.  1xx 信息性状态码，表示接收的请求正在处理，这类状态码用于提供关于请求的一些信息性响应，而不是指示成功或失败
2.  2xx 成功状态码，表示请求正常处理完毕
3.  3xx 重定向状态码，表示要对请求进行重定向操作，301 永久重定向，302 临时重定向
4.  4xx 客户端错误状态码，表示服务器无法处理请求
5.  5xx 服务器错误状态码，表示服务器处理请求时出错

## HTTP 请求有哪些类型

GET、POST、PUT、DELETE、HEAD 等

1.  GET 用于向指定的 URL 请求资源，请求参数和对应的值附加在 URL 后面

2.  POST 主要用于向指定的 URL 提交数据，通常用于表单发送

3.  PUT 用于将信息放到请求的 URL 上，是幂等操作，即多次执行相同

4.  DELETE 用于请求服务器删除 Request-URL 所标识的资源

5.  HEAD 与 GET 请求相一致，只不过响应体将不会被返回

## 在浏览器中输入一个网址会发生什么

1.  浏览器会向 DNS 发送一个查询，将输入的网址转换成对应的 IP 地址。

2.  浏览器获得了服务器的 IP 地址后，它会向该地址发送一个请求，以建立一个 TCP 连接。

3.  连接建立后，浏览器会向服务器发送一个 HTTP 请求。

4.  服务器收到你的请求后，生成一个 HTTP 响应发回到浏览器。

5.  浏览器收到响应后解析 HTML、CSS、JS 等代码，显示到网页上。

## HTTPS 是什么，传输流程是什么

HTTPS 依赖于 SSL/TLS 协议通过将 HTTP 的内容进行加密，使用非对称加密方式 + 对称加密混合的方式传输，确保数据在传输过程中的安全性。

**核心概念**

1. 非对称加密(公钥/私钥)：**用于握手阶段协商密钥，公钥公开、私钥保密**，无法反向破解，性能较低。

2. 对称加密：用于数据传输阶段，加解密速度极快，适合大量数据传输。

3. 数字证书(CA签发)：防止公钥被篡改，验证服务器真实身份。

**流程如下:**

1.  客户端向服务器发起 HTTPS 请求，连接到服务器的 443 端口。
2.  **服务器返回一个 CA 数字证书**(包含公钥、域名、有效期)。
3.  客户端**校验证书的合法性**，验证通过后**生成一个随机值**，使用**证书中的公钥将这个随机值加密**后发送给服务端。
4.  服务器**使用私钥解密**这个随机值，然后**使用这个随机值作为对称加密的密钥**，用其将数据加密后传送给客户端。
5.  客户端使用这个随机值解密服务器传送来的信息，获取到明文的 HTTP 数据。

## HTTP 和 HTTPS 的区别

HTTPS 并不是一套独立的全新协议，它是在原有 HTTP 明文传输的基础上，在传输层与应用层之间增加 TLS/SSL 安全握手与加密通道，HTTP 的请求方式、语义、接口规范完全保留，只是数据传输链路被加密保护。

标准端口区分：HTTP 默认 80 端口，HTTPS 默认 443 端口。

![[Http VS Https.png]]

**适用场景**

  - HTTP：仅用于内网测试、局域网内部系统、非敏感静态资源、老旧内网设备交互，公网正式线上环境目前基本不再单独使用，主要受 Android 系统安全策略与行业规范限制。
  - HTTPS：所有公网正式上线的 App，尤其是涉及账号登录、密码、支付、个人信息等敏感数据的业务，目前行业标准为全站 HTTPS，是 Android 线上应用的唯一主流选择。

## 什么是 Socket 通信

Socket(套接字)不是网络协议，而是一套「编程接口」，是应用程序访问底层 TCP/UDP 传输协议的通用入口，两端设备通过 Socket 建立数据通道，完成字节流的收发，由 **IP 地址 + 端口号**唯一标识一台设备，是底层网络通信的基础，HTTP、WebSocket 等协议底层本质也都依赖 Socket 实现。

## Socket 有哪些分类

按照底层依托的传输层协议，分为两类，特性与用途差异极大。

**TCP Socket:** 基于 TCP 协议，面向**有连接、可靠传输**，通信前必须先完成**三次握手建立专属连接**，传输过程保证**数据有序、不丢失、不重复**，适用于对数据完整性要求高的场景(即时消息、文件传输、指令交互)。

**UDP Socket:** 基于 UDP 协议，面向**无连接、不可靠传输**，无需提前建立连接，直接向目标 IP + 端口发送数据包，开销小、延迟低，但不保证数据一定送达、顺序不乱，适用于对实时性要求高于可靠性的场景(直播弹幕、局域网设备发现、语音通话)。

![示意图](https://imgconvert.csdnimg.cn/aHR0cHM6Ly9pbWdjb252ZXJ0LmNzZG5pbWcuY24vYUhSMGNEb3ZMM1Z3Ykc5aFpDMXBiV0ZuWlhNdWFtbGhibk5vZFM1cGJ5OTFjR3h2WVdSZmFXMWhaMlZ6THprME5ETTJOUzAxTTJZMFlqTmlZekZsWkRSa01UZGxMbkJ1Wnc "示意图")

## TCP 三次连接、四次断开过程是什么

**三次握手过程**

1.  客户端发送连接请求报文段，请求建立连接，SYN=1，ACK=0

2.  服务器收到请求后向客户端发送确认信息，表示同意建立连接，SYN=1，ACK=1

3.  客户端收到服务端的同意信息后再次向服务端发送确认信息，表示连接已经建立，ACK=1

**为什么要三次握手**

1.  可以确认对方的接收与发送能力正常
2.  防止已失效的请求报文段传送到服务端
3.  帮助双方同步初始的序列号，从而确定数据包的传输顺序。

**四次挥手**

1.  客户端发送终止请求，请求关闭连接，进入 FIN\_WAIT\_1 状态，FIN=1，ACK=0

2.  服务器收到请求并回送一个确认报文，服务端进入**CLOSE_WAIT**状态，FIN=1，ACK=1，客户端收到后进入 FIN\_WAIT\_2 状态

3.  当服务端处理完所有数据后，发送终止请求报文给客户端，进入**LAST_ACK**状态

4.  客户端收到报文后发送确认报文给服务端，进入**TIME_WAIT**状态，客户端关闭连接，服务端收到报文后也关闭连接，TCP 关闭

**四次挥手的原因**

因为 TCP 连接是全双工的，因此需要保证通信双方都能断开连接

**为什么客户端关闭连接前要等待 2MSL 时间**

保证客户端发送的最后 1 个断开连接的确认报文能到达服务端，让服务端能断开连接

## TCP 是如何保证传输的可靠性的

1.  **序列号**：TCP 会为每个发送的数据包分配一个唯一的序列号。接收方会根据序列号对接收到的数据包进行排序，确保数据的顺序正确。如果接收方发现数据包的序列号不连续，它会要求发送方重新发送缺失的数据包。

2.  **确认应答**：接收方在成功接收到数据包后，会向发送方发送一个确认应答（ACK）。发送方会根据确认应答来判断数据包是否成功传输。如果发送方在一定时间内没有收到确认应答，它会认为数据包丢失，并重新发送该数据包。

3.  **流量控制**：TCP 使用滑动窗口机制进行流量控制，接收方会根据自己的处理能力，告诉发送方一个窗口大小，发送方只能在这个窗口大小内发送数据。当接收方的处理能力下降时，它会减小窗口大小，从而限制发送方的发送速度。如果网络状况良好，窗口可以变大，发送更多的数据。

4.  **校验和**：TCP 在发送数据时，会对每个数据包进行校验和的计算。接收方在收到数据包后，会对数据包进行同样的校验和计算，然后与发送方的校验和进行比对。如果校验和不一致，接收方会丢弃该数据包，并要求发送方重新发送，这样可以确保数据在传输过程中没有被损坏。

## 长连接与短连接的区别是什么？

| 对比维度           | 📡 长连接(如 WebSocket)                        | ⚡ 短连接(如 Http/Https)               |
| -------------- | ------------------------------------------ | --------------------------------- |
| **生命周期**       | 建立后长久保持，直到主动断开或网络异常                        | 请求发起时建立，响应返回后立即关闭                 |
| **通信模式**       | **双向通信**。服务器可以随时“主动”推数据给客户端                | **单向请求-响应**。必须由客户端发起，服务器被动应答      |
| **实时性**        | **高**。消息到达服务器端即可立刻下发，延迟在毫秒级                | **低**。如果想获取新消息，客户端必须不断轮询，浪费资源且延迟高 |
| **资源消耗(客户端)**  | 占用内存和系统线程，且需定期发心跳包（耗电、耗流量）                 | 资源占用极低，用完即释放                      |
| **资源消耗(服务器端)** | 占用大量文件描述符和内存，需要维护海量连接状态                    | 资源占用极低，无状态，便于横向扩容                 |
| **抗网络波动性**     | **弱**。移动网络切换（WiFi<->4G）、信号弱时极易断开，需要复杂的重连机制 | **强**。每次独立请求，不受前一次网络状态影响          |
| **典型应用场景**     | **即时通讯(IM)、实时定位、股票行情、推送服务**                | 普通 API 数据获取、网页浏览、文件下载             |
> HTTP 是「一问一答、说完就断」，WebSocket 是「永久连线、双方互聊」。

## 在 Android 中如何自建长连接，有哪些常见的实现方式

在 Android 中自建长连接，主流实现方式可以分为四个梯队，按从“简单通用”到“复杂专业”的顺序分别是：**WebSocket、MQTT、原生 TCP Socket 和 Netty**。

这四种方式各有优劣，适用于不同的业务场景。

### 主流实现方式对比

| 实现方式 | 核心特点 | 优势 | 劣势 | 适用场景 |
| :--- | :--- | :--- | :--- | :--- |
| **WebSocket** | 基于 TCP 的全双工协议，通过 HTTP 升级握手建立连接。 | **开发简单**，OkHttp 等主流库原生支持；**兼容性好**，使用 80/443 端口，不易被防火墙屏蔽。 | 需处理协议升级；报文头部相对较重，有额外开销。 | **即时通讯 (IM)**、**实时推送**、**股票行情**、**在线游戏**等需要高频双向通信的场景。 |
| **MQTT** | 轻量级的**发布/订阅**消息协议，专为低带宽、高延迟、不稳定的网络环境设计。 | **极低功耗**，报文头最小仅 2 字节；**弱网友好**，支持三种 QoS 级别，确保消息可靠送达；**内置心跳和遗嘱**机制。 | **需要部署 Broker 服务器**；协议本身有一定复杂度。 | **物联网 (IoT)**、**智能硬件**、**车联网**、**传感器数据上报**等对功耗和网络要求苛刻的场景。 |
| **原生 TCP Socket** | 直接使用 `java.net.Socket` 和 `ServerSocket` 进行编程。 | **最高灵活性**，可**完全自定义**二进制协议；**性能最优**，无任何额外封装开销。 | **开发成本极高**，需自行处理粘包/拆包、心跳、断线重连等所有底层细节。 | **自定义二进制协议**、**金融交易系统**等对协议和性能有极端要求的场景。 |
| **Netty** | 基于 Java NIO 的**高性能、异步事件驱动**的网络框架。 | **高性能、高并发**；**协议高度可定制**，支持 TCP/UDP/HTTP/WebSocket 等；社区成熟，有 ANetty 等 Android 封装库。 | **学习曲线陡峭**，需深入理解 NIO 和事件驱动模型；**增加 APK 体积**（约 4MB+）。 | **即时通讯服务器**、**游戏服务端**、**物联网网关**等需要处理海量连接的高性能场景。 |

### 核心实现步骤(以最通用的 WebSocket 为例)

无论选择哪种方式，实现一个稳定的长连接都需要完成以下核心步骤。以 Android 上最常用的 **OkHttp + WebSocket** 为例：

1.  **引入依赖**：在 `build.gradle` 中添加 OkHttp 依赖。
2.  **建立连接**：使用 `OkHttpClient` 的 `newWebSocket()` 方法创建连接，并传入 `WebSocketListener` 监听连接状态和消息。**所有回调在子线程，更新 UI 必须切换到主线程**。回调方法如下：
>    onOpen：连接成功
 >   onMessage：接收服务端消息
>    onFailure：连接失败/断开
3.  **实现心跳**：**这是保证连接存活的关键**。OkHttp 提供了 `pingInterval` 方法设置自动心跳间隔，这是最简单的保活方式。
4.  **实现重连**：在 `onClosed()` 或 `onFailure()` 回调中，使用 **指数退避算法(1s → 2s → 4s → 8s)** 等策略尝试重新建立连接。**WiFi / 移动网络切换时，主动断开旧连接并重建**。标记连接状态，防止重复重连。
5.  **管理生命周期**：在 Activity 或 Service 的 `onDestroy()` 等方法中主动关闭连接，避免资源泄漏。
6. **通信**：发送消息：调用 webSocket.send("内容")；断开连接：webSocket.close(1000, "退出")。

### 总结与选型建议

*   **追求开发效率和通用性**：**WebSocket** 是最佳选择。它简单、现代，能满足大部分 App 的实时通信需求。
*   **面向 IoT 或弱网环境**：**MQTT** 是专业之选，它的低功耗和高可靠性是其他方案无法替代的。
*   **需要极致的性能和完全的自定义协议**：可以考虑 **原生 TCP Socket** 或 **Netty**。但这要求团队有深厚的网络编程功底，并准备好应对高昂的开发和维护成本。

自建长连接在 Android 系统（尤其是国内定制系统）上，最大的挑战往往是**应用后台存活**和**省电策略**。你需要配合使用**前台服务 (Foreground Service)** 等方式，并针对不同厂商做适配，才能保证长连接的稳定性。

## Socket.IO 一种更高效的 WebSocket 实现

**[Socket.IO](https://socket.io/) 是一个基于事件驱动的实时双向通信库**，它在 WebSocket 的基础上提供了更高级、更易用的功能封装，**是 WebSocket 的一个“增强版”工具库**。它通过提供自动重连、事件机制、降级方案等特性，极大地降低了开发稳定实时通信功能的复杂度。

 **重要提示**
 
- **线程安全**：Socket.IO 的回调函数运行在**非 UI 线程**，更新界面必须通过 `runOnUiThread`、`Handler` 等方式切换到主线程。
    
- **网络安全**：从 Android 9 (API 28) 开始，默认禁止明文流量。如果服务器地址是 `http://` 而非 `https://`，需要在 `AndroidManifest.xml` 中进行配置以允许明文传输。
    
- **电量消耗**：Socket.IO 会与服务器保持长连接，这会消耗电量。官方文档明确指出，**它不适用于需要后台常驻的服务场景，对于后台推送，应使用 FCM 等专用方案**。

## 流媒体通信在 Android 里主要应用在哪些业务场景

流媒体的核心特征是**边下载、边解码、边播放**，无需等待完整文件加载完毕，专门针对音视频大数据流设计，在 Android 端主流业务场景如下:

**一、在线音视频点播**

短视频、长视频、影视剧、网课、有声读物、在线音乐等，是最普遍的场景，多使用 HLS 协议。

**二、实时直播业务**

娱乐直播、电商直播、游戏直播、户外直播，**对延迟有一定要求**，主流采用 RTMP、HLS。

**三、实时互动音视频**

直播间连麦、多人语音/视频通话、在线会议，**除流媒体播放外，还会搭配实时传输协议。**

**四、安防与物联网音视频**

家用智能摄像头、工地监控、车载摄像头、门禁可视对讲，需要**实时预览、视频回看**，是安防类App 核心能力。

**五、车载与大屏流媒体**

车机在线视频、车载电台、电视盒子投屏播放，属于嵌入式 Android 设备的典型场景。

## HLS、RTMP、RTP 三大主流流媒体协议

流媒体协议的延迟、稳定性完全由**底层传输协议 + 数据封装**方式决定。

**一、底层协议归属**

HLS：基于 HTTP(TCP)，苹果推出，Android 全兼容。

RTMP：基于 TCP，Adobe 私有协议。

RTP：基于 UDP(配合 RTCP 做质量控制)，专用实时传输协议。

**二、延迟数据（Android 端典型表现）**

HLS：3~10秒（高延迟）

RTMP：1~3秒（中低延迟）

RTP：200ms~1秒（超低延迟）

**三、延迟差异的核心根源**

**3.1、HLS 高延迟原因**

**TCP 保证可靠性 + 切片传输(将视频切成 5-10 秒的 ts 文件)，客户端必须加载 1-2 个切片才能播放**，天然高延迟。

**3.2、RTMP 中低延迟原因**

**TCP 长连接 + 流式连续传输，无切片，实时推流实时播放**，仅受 TCP 重传机制影响。

**3.3、RTP 超低延迟原因**

**基于 UDP 无连接、无重传、无流量控制**，牺牲可靠性换极致实时性，适合视频通话、安防监控。

**四、总结**

求兼容、稳定、低成本 → HLS

求低延迟、实时互动 → RTMP

## Android 端做音视频流媒体播放，常用的系统/三方播放器组件有哪些

**一、系统自带播放器(轻量、无依赖)**

MediaPlayer：底层播放器，支持本地/网络音视频，支持 HLS/MP4，功能简陋。

VideoView：基于 MediaPlayer 封装的 UI 控件，直接布局使用，适合简单播放场景。

**二、企业级三方播放器(主流选型)**

**2.1、ExoPlayer**

Google 官方开源，支持 HLS/RTMP/DASH，自定义能力强，Android 开发首选。

**2.2、ijkPlayer**

基于 FFmpeg，全格式支持，兼容低版本 Android，适合安防、直播场景。

**2.3、GSYVideoPlayer**

基于 ExoPlayer/ijkPlayer 封装，UI 完善，支持手势、缓存、小窗口，开箱即用。

**2.4、VLC**

专业级播放器，支持极低延迟流媒体，适合监控场景。

## 流媒体播放出现卡顿、花屏、音画不同步，有哪些优化手段

- 协议切换：高延迟 HLS → 低延迟 RTMP/UDP。
- **自适应码率**：根据网络带宽切换清晰度(480P/720P)。
- **CDN 加速**：使用就近 CDN 节点，降低拉流延迟。
- **硬件解码**：开启 GPU 硬解，降低 CPU 占用。
- 缓冲优化：调整预缓冲大小，弱网增加缓冲时长。

90% 的问题通过 **硬解+自适应码率+CDN** 即可解决，专业场景使用 ijkPlayer/ExoPlayer 自定义配置。
## WebView 对外通信本质依赖什么网络协议

### 底层依赖协议

WebView 是 Android 内置的网页渲染引擎，对外加载资源、发起网络请求的底层完全依赖HTTP/HTTPS 协议，和手机浏览器原理一致。如果网页内部使用 WebSocket、流媒体等能力，也是网页自身基于标准网络协议实现，WebView 仅做载体转发，底层仍依托系统网络栈。
### 核心交互能力

**网络资源加载能力**

加载远程网页、HTML、CSS、JS、图片、视频等静态/动态资源，执行网页内部的接口请求、资源拉取，实现纯 H5 页面的网络访问。

**Java 与 JavaScript 双向跨语言通信**

区别于普通浏览器最核心的能力，也是 Android 混合开发(H5 + 原生)的基石。

1. 原生 Java 代码调用网页中的 JS 方法。
2. 网页 JS 代码调用 Android 原生 Java 方法。

借助该能力可以实现 H5 调用原生相机、定位、文件、蓝牙等系统能力，原生也可以向 H5 传递数据、控制网页逻辑。

## 什么是局域网 IP 直连通信，Android 的实现形式有哪些

**一、局域网 IP 直连通信定义**

局域网 IP 直连，指多台设备接入同一个路由器/WiFi 局域网，依靠内网 IP 地址寻址，不经过公网服务器中转，设备之间直接点对点通信。

核心特点：延迟极低、带宽高、不消耗公网流量、部署简单，主要用于设备联动、本地数据交互，广泛应用于智能家居、设备互联、文件传输场景。

**二、Android 主流实现形式**

**局域网 TCP/UDP Socket**

最基础、使用最广的方案，设备获取内网 IP 后，通过指定端口建立 Socket 连接，实现消息收发、大文件传输、指令控制，灵活性最高。

**UDP 广播/组播**

基于 UDP 实现的批量通信，主要用于**局域网设备发现**: 一台设备发送广播包，局域网内所有监听端口的设备都能接收，常用于设备上线探测、状态通知。

**WiFi Direct(WiFi P2P)**

又称 WiFi 点对点，无需依赖无线路由器，两台/多台 Android 设备可自行组建独立局域网，实现直连通信，典型场景：手机互传文件、无线投屏、多设备联机。

# 跨端

## RN 跨端的原理是什么？JS 引擎在其中的作用是什么？

**跨端原理**

1. **统一代码层**  
    通过 React Native（或 Vue/React 等 JS 框架）编写业务逻辑，形成统一的 JS 层代码。
2. **端上容器**  
    在 iOS、Android 以及 Web 端分别实现容器（Container），这个容器负责加载、运行 JS 代码，生成原生 UI 结构，提供 JS 与原生之间的通信。
3.  **JS 引擎的作用**  
    **容器内嵌 JS 引擎**（如 Hermes、JavaScriptCore、V8 等），负责解释和执行 JS 代码(Bundle 形式)。JS 引擎是跨端的核心，因为它保证了业务 JS 代码能在各端一致运行。
4. **Bridge 桥接机制**  
    JS 代码如需调用原生能力（如摄像头、定位、支付等），通过 Bridge 机制，JS 调用会被转发到原生实现，原生再将结果回传 JS。这样业务侧只需关注 JS 层逻辑，平台差异通过 Bridge 屏蔽。
5. **资源和包管理**  
    业务代码、资源文件以独立包（MiniApp/Bundle）形式下发，容器动态加载。

**常见的 JS 引擎**
1. **JavaScriptCore（JSC）**
    - **平台**：iOS（原生自带）、Android（可集成）
    - **特点**：苹果开源的 JS 引擎，性能稳定，React Native 默认在 iOS 使用。
2. **V8**
    - **平台**：Android（主要）、Node.js、Chrome 浏览器
    - **特点**：Google 开源，性能极强，支持 JIT 编译，广泛用于 Web 和 Node.js，也可嵌入原生 App。
3. **Hermes**
    - **平台**：React Native（主推 Android，部分 iOS 支持）
    - **特点**：Facebook 开源，专为移动端优化，支持 AOT 编译，内存占用低，启动快，提升 RN 体验。
4. **QuickJS**
    - **平台**：轻量级嵌入式场景（如 IoT、微端应用）
    - **特点**：极小的体积，支持 ES2020，适合资源受限场景。

## JS 引擎和渲染引擎在跨端动态容器中的区别和联系

| 特征       | JS 引擎 (The Brain)                                     | 渲染引擎 (The Painter)                                                   |
| -------- | ----------------------------------------------------- | -------------------------------------------------------------------- |
| **主要职责** | 解析并执行 JavaScript 代码，处理业务逻辑、状态管理、事件循环。                 | 解析布局指令（如 Flexbox）、计算几何位置、处理绘制、合成像素并显示。                               |
| **处理对象** | AST（抽象语法树）、字节码、内存中的变量与函数。                             | DOM/组件树、CSS/样式表、Layer（图层）、GPU 指令。                                    |
| **代表产品** | V8 (Chrome/Node), JSC (Safari), Hermes (RN), QuickJS. | Blink (Chrome), WebKit (Safari), **Yoga (RN 布局引擎)**, Skia (Flutter). |
| **在跨端中** | 决定“**要做什么**”（如：点击按钮后数据加一）。                            | 决定“**长什么样**”（如：按钮在屏幕中心，红色背景）。                                        |
在动态容器中，两者不是孤立的，必须通过**通信机制**（Bridge 或 JSI）进行协作：

1. **逻辑驱动 UI**：JS 引擎执行业务逻辑后，产生 UI 更新指令（如 React 的 Virtual DOM Diff），通过**桥接层**发送给渲染引擎。
2. **事件反馈**：渲染引擎捕捉到用户的物理触摸事件，将其包装后传递回 JS 引擎，触发对应的 JS 回调函数。
3. **布局计算(关键点)**：
    - 在 **WebView** 中，布局计算完全由渲染引擎（如 WebKit）内部完成。
    - 在 **React Native** 中，JS 引擎不负责布局，它将样式信息发给 **Yoga 引擎**（C++ 实现的 Flex 布局引擎），Yoga 计算出精确坐标后，再交给原生系统进行渲染。

## FlexBox 是什么跨端方式，为什么可以不依赖 JS 引擎？

Flexbox 是一个跨平台的动态布局框架。可以做到一次布局，多端使用，相比 RN、Weex 等框架，MTFlexbox 实现更轻量，运行更稳定，加载渲染速度更快。

MTFlexbox 不对 JS 引擎产生依赖，布局的解析、创建和渲染均基于双端的 Native API ，在性能以及稳定性上有天然的优势。

RN / Weex 的方式：
DSL/JSX → JS 引擎执行 → Bridge → Native 组件
> JS 引擎这一层是性能瓶颈，也是不稳定的来源。

MTFlexbox 的方式：
DSL 模板 → Native 解析器直接解析 → FlexBox 算法 → Native 组件
> 纯 Native 处理，没有 JS 引擎这一层。

**DSL 模板是什么**

开发者写的不是 Java/Kotlin/Swift 代码，而是一份**声明式的布局描述文件**，就是一份**纯粹的布局描述**，双端都能读懂。

```xml
<FlexBox direction="row" justifyContent="center">
    <Image src="{{imageUrl}}" width="100" height="100"/>
    <FlexBox direction="column" flex="1">
        <Text text="{{title}}" fontSize="16" color="#333"/>
        <Text text="{{subTitle}}" fontSize="12" color="#999"/>
    </FlexBox>
</FlexBox>
```

| | RN / Weex | MTFlexbox |
|------|------|------|
| **跨端的载体** | JS 代码 | DSL 模板文件 |
| **解析方式** | JS 引擎执行 | Native 直接解析 |
| **业务逻辑** | JS 写，JS 引擎执行 | Native 写 |
| **布局计算** | Yoga（C++） | Flexbox 算法（C++） |
| **最终渲染** | Native 组件 | Native 组件 |
| **跨端范围** | UI + 业务逻辑 | 只有 UI 布局 |
Flexbox 跨端的本质是：**用一份 DSL 模板描述 UI 布局，双端 Native 各自解析渲染**，完全绕过了 JS 引擎这一层，所以比 RN/Weex 更轻量、更稳定。它只解决了 **UI 布局跨端**的问题，业务逻辑跨端不在它的范围内。

## RN、Flutter、MTFlexBox 三者的区别是什么

**核心定位**

| | RN | Flutter | MTFlexBox |
|------|------|------|------|
| **出品方** | Meta | Google | 美团 |
| **核心定位** | 业务逻辑 + UI 跨端 | 业务逻辑 + UI 跨端 | 仅 UI 布局跨端 |
| **开发语言** | JavaScript / TypeScript | Dart | DSL 模板 + Native |
| **业务逻辑** | JS 编写 | Dart 编写 | 各端 Native 编写 |


**渲染方式**

这是三者**最本质的区别**：

```
RN：
  JS 代码 → JS 引擎 → Bridge → 调用 Native 组件渲染
                                    ↑
                           依赖系统的 TextView / UILabel 等

Flutter：
  Dart 代码 → Dart VM → Skia/Impeller 自己绘制每个像素
                                    ↑
                           只向系统要一块画布，其余全自己画

MTFlexBox：
  DSL 模板 → Native 解析器 → Flexbox 算法 → 调用 Native 组件渲染
                                    ↑
                           和 RN 一样依赖 Native 组件，但没有 JS 引擎
```


**详细对比**

| | RN | Flutter | MTFlexBox |
|------|------|------|------|
| **渲染方式** | 依赖 Native 组件 | 自绘引擎（Skia） | 依赖 Native 组件 |
| **是否需要 JS 引擎** | ✅ 需要 | ❌ 不需要 | ❌ 不需要 |
| **UI 一致性** | 各端可能有差异 | 像素级完全一致 | 各端可能有差异 |
| **接近原生体验** | ✅ 是（用原生组件） | ⚠️ 需要模拟 | ✅ 是（用原生组件） |
| **业务逻辑跨端** | ✅ 支持 | ✅ 支持 | ❌ 不支持 |
| **UI 布局跨端** | ✅ 支持 | ✅ 支持 | ✅ 支持 |
| **性能** | 中（Bridge 开销） | 高（自绘，无 Bridge） | 高（纯 Native） |
| **包体积** | 中 | 大（带渲染引擎） | 小 |
| **稳定性** | 中（JS 引擎风险） | 高 | 高 |
| **上手难度** | 中（会 JS 即可） | 高（需学 Dart） | 低（DSL 简单） |
| **动态化能力** | ✅ 强（JS 动态下发） | ⚠️ 弱 | ✅ 中（DSL 下发） |


**适用场景**

```
RN
├── 需要业务逻辑跨端
├── 团队有 JS/React 背景
├── 需要动态下发更新
└── 典型案例：Facebook、微软 Office

Flutter  
├── 追求极致 UI 一致性
├── 复杂动画和自定义 UI
├── 新项目从零开始
└── 典型案例：闲鱼、豆包、Google Pay

MTFlexBox
├── 已有 Native 项目，只想让 UI 布局跨端
├── 不想引入 JS 引擎，追求轻量稳定
├── 业务逻辑复杂，不适合迁移到 JS
└── 典型案例：美团 App 内的动态卡片
```

---
**一句话区分**

> **MTFlexBox**：只管怎么排版，业务你自己写。
> **RN**：用 JS 把业务和 UI 都跨端了，但依赖 Native 组件渲染。
> **Flutter**：把业务和 UI 都跨端了，而且连渲染也自己做。Flutter **几乎完全脱离了 Android View 绘制机制**，它只向系统借了一块 `SurfaceView` 画布，所有的 UI 组件、布局计算、绘制、事件分发全部由 Flutter 引擎自己接管，直接操作 GPU 渲染像素，和 Android View 那套 measure/layout/draw 流程完全无关。

# 设计模式

## 设计原则

在业界，最核心、最通用的就是 **SOLID 五大原则**。其他原则(如迪米特法则、合成复用原则)大多是 SOLID 在特定场景下的延伸。

| 原则              | 英文 / 官方定义                                           | **一句话人话（速记）**                                     | **异常好记的场景（Android 举例）**                                                                                                            |
| --------------- | --------------------------------------------------- | ------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| **S**  <br>单一职责 | **Single Responsibility**  <br>一个类只能有一个引起它变化的原因。    | **“一个类只干一件事。”**  <br>（类过大 => 代码纠缠 => 改一处坏一片）      | **坏例子**：`UserActivity` 里同时写了网络请求、JSON解析、数据库存储和界面刷新。  <br>**好例子**：拆分为 `UserRepository`（数据）、`UserViewModel`（逻辑）、`UserFragment`（UI）。  |
| **O**  <br>开闭原则 | **Open-Closed**  <br>对扩展开放，对修改关闭。                   | **“尽量加新类，少改老类。”**  <br>（成熟的旧代码改起来风险极高）            | **场景**：需要支持多种支付（微信、支付宝）。  <br>**实现**：定义 `IPay` 接口，新增支付方式时新建类实现接口，**绝不修改**调用支付的核心业务类。                                               |
| **L**  <br>里氏替换 | **Liskov Substitution**  <br>子类必须能替换父类且程序行为不变。      | **“爹能去的地方，儿子都能去，且不出乱子。”**  <br>（子类别重写父类的非抽象方法搞特殊） | **坏例子**：父类是 `Bird`（会飞），子类是 `Ostrich`（鸵鸟）却重写了飞的方法并抛出异常。此时用父类接收鸵鸟就崩溃了。  <br>**好例子**：`RecyclerView.ViewHolder` 的所有子类都能正常被 Adapter 复用。 |
| **I**  <br>接口隔离 | **Interface Segregation**  <br>不应该强迫客户端依赖它不用的接口。    | **“接口别贪大，按功能拆分。”**  <br>（胖接口导致实现类被迫实现一堆空方法）       | **坏例子**：一个 `OnItemClickListener` 接口里包含了 `onClick`、`onLongClick`、`onDoubleClick`，导致每个页面都得实现三个方法。  <br>**好例子**：拆成三个独立的小接口。           |
| **D**  <br>依赖倒置 | **Dependency Inversion**  <br>依赖抽象(接口/抽象类)，而不是依赖实现。 | **“不要直接 new 细节，要依赖接口。”**  <br>（解耦神器）              | **典型体现**：Android 中的 **MVVM** 模式。  <br>View 不直接依赖具体的 OkHttp 或 Retrofit，而是依赖 `UserRepository` 接口。换网络库时，**View 层一行代码都不用改**。           |

另一个常用的原则：

| 合成复用原则<br> | “多用组合，少用继承。”(继承是强耦合，组合是松耦合) | 坏例子：为了复用代码，让 `Dog` 继承 `Animal`，再继承 `LivingThings`...(继承链爆炸)。  <br>好例子：在 `Dog` 类里 **组合** 一个 `EatBehavior` 和 `RunBehavior` 对象，想怎么拼就怎么拼。 |
| ---------- | --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |

## 几个常用模式

### 单例模式

### 建造者模式

### 组合模式

组合/聚合模式的核心解耦价值是“**依赖抽象而非具体”，通过让类持有其他类的接口实例(而非具体实现类)**，实现功能复用，**复杂功能通过组合多个单一职责的组件实现，每个组件仅专注于自身功能**，彼此间无依赖。而**继承关系在编译期就已固定，无法动态变更**，一旦父类或继承层级需要调整，所有子类都可能受到牵连。

### 观察者模式

观察者模式的核心是“定义对象间的一对多依赖关系，**当被观察者(Subject)的状态发生变更时，所有依赖它的观察者(Observer)会自动收到通知并更新”**，其本质是通过“解耦观察者与被观察者”，让两者仅通过抽象接口交互，无需感知对方的具体实现。

其核心机制可概括为“角色定义→注册订阅→状态变更→通知更新→取消订阅”五步。需遵循“**框架优先、手动为辅**”的原则，**简单场景(如 UI 数据同步)优先用 LiveData，复杂异步场景(如多线程数据流)优先用 RxJava/Flow，跨组件通信优先用 BroadcastReceiver/EventBus**，避免重复造轮子。同时，需**警惕“内存泄漏”“过度通知”等**问题，通过“取消订阅”“生命周期感知”“频率控制”等手段，确保观察者模式的安全、高效运行。

```kotlin
// 简化版观察者实现
interface Observer {
    fun onDataChanged(data: String)
}

// 被观察者（数据持有者）
class DataObservable {
    private val observers = mutableListOf<Observer>()

    // 注册订阅
    fun addObserver(observer: Observer) = observers.add(observer)

    // 数据更新，自动通知
    fun setData(data: String) = observers.forEach { it.onDataChanged(data) }
}

// UI层（观察者，仅订阅，不主动查询数据）
class MyActivity : Observer {
    init {
        DataObservable().addObserver(this)
    }

    override fun onDataChanged(data: String) {
        // 更新 UI，无数据层耦合
    }
}
```

### 策略模式

将一组可互换的业务算法/逻辑封装成独立策略类，使策略与使用策略的业务代码分离，策略可动态替换，遵循单一职责+开闭原则。

```kotlin
// 1. 抽象策略接口（约定规则）
interface PayStrategy {
    fun pay(amount: Float)
}

// 2. 具体策略实现（相互独立，无耦合）
class WechatPay : PayStrategy {
    override fun pay(amount: Float) = println("微信支付：$amount")
}

class AliPay : PayStrategy {
    override fun pay(amount: Float) = println("支付宝支付：$amount")
}

// 3. 策略上下文（调用方，仅依赖接口）
class PayContext(private val strategy: PayStrategy) {
    fun executePay(amount: Float) = strategy.pay(amount)
}

// 使用：动态切换策略，无代码侵入
PayContext(WechatPay()).executePay(100f)
PayContext(AliPay()).executePay(100f)
```

### 工厂模式

将对象的创建与对象的使用分离，调用方不直接 new 对象，而是通过工厂类获取实例。

分为：简单工厂、工厂方法、抽象工厂，核心解耦点：屏蔽对象创建细节，调用方仅依赖抽象产品。

```kotlin
// 简化版观察者实现
interface Observer {
    fun onDataChanged(data: String)
}

// 被观察者（数据持有者）
class DataObservable {
    private val observers = mutableListOf<Observer>()

    // 注册订阅
    fun addObserver(observer: Observer) = observers.add(observer)

    // 数据更新，自动通知
    fun setData(data: String) = observers.forEach { it.onDataChanged(data) }
}

// UI层（观察者，仅订阅，不主动查询数据）
class MyActivity : Observer {
    init {
        DataObservable().addObserver(this)
    }

    override fun onDataChanged(data: String) {
        // 更新UI，无数据层耦合
    }
}
```