# Hook 和 AOP 是什么关系？
# aspectJ 和 Lancet 有什么区别和关系？
# 编译时运行时有什么区别？

这几个概念容易混淆，是因为它们分属**不同的抽象层次**：Hook 和 AOP 是**思想/目标**，而 AspectJ、Lancet 以及“编译时/运行时”是**实现这些思想的具体技术路径与时机**。

## 🎯 Hook vs. AOP：思想与目标的关系

**AOP (面向切面编程)** 是一种**编程思想**，目标是解决“横切关注点”问题，比如日志、埋点、权限检查。这些逻辑散落在各处，AOP 允许你将它们“抽”出来，定义成一个“切面”，然后**无侵入地**应用到多个方法上，降低耦合度。AOP 是一种设计理念，本身不规定如何实现。

**Hook (钩子)** 则是一种**技术手段**，核心机制是**拦截**。它在程序执行的某个环节“下钩子”，截获目标方法（或函数）的调用，从而在**原逻辑前后**插入自定义代码，或直接替换原逻辑。

**它们的关系是**：**Hook 是实现 AOP 目标的一种常见技术手段，但 AOP 的实现不限于 Hook**。反过来，Hook 的用途也不止于 AOP，还可用于热修复、插件化等。一个关键区别在于作用范围：**Hook 通常能触及系统或第三方库的代码**，而常规的 AOP 框架（如 AspectJ）主要作用于**自己工程内的代码**。

## ⚔️ AspectJ vs. Lancet：AOP 的具体实现框架

两者都是 Android 上实现 AOP 的**编译时框架**，但定位和复杂度不同。

**AspectJ**
- **定位**：功能完整的、**重量级** AOP 框架，是 AOP 思想在 Java 中的标准实现之一。
- **核心**：依赖其**专用编译器 (`ajc`)**，在**编译期**将切面代码织入（Weave）到目标类中，不依赖 Gradle Transform + ASM 这条链路。
- **特点**：表达力强，功能全面。但语法相对复杂（需要理解 PointCut、Advice、Aspect 等概念），且**增量编译较慢**。

**Lancet**
- **定位**：饿了么开源的**轻量级** Android AOP 框架。
- **核心**：基于**注解**和 **Gradle Transform API + ASM**，它利用 Gradle Transform API 拿到字节码，再用 ASM 去修改，在**编译期**直接修改字节码。
- **特点**：**简单易用**，编译速度快，支持增量编译。本质上它封装了字节码操作，让开发者用简单注解就能完成插桩。**灵活性不如 AspectJ**，但覆盖了常见的 AOP 场景。

**总结**：**AspectJ 像一把功能齐全的“瑞士军刀”，而 Lancet 像一把为 Android 场景优化的“专用工具”**。对于大多数常规的埋点、日志等需求，Lancet 因其简单和编译速度往往是更优先的选择；当需要 AspectJ 特有的复杂切面逻辑时，才考虑 AspectJ。

## ⏱️ 编译时 vs. 运行时：AOP/Hook 的发生时机

这是区分这些技术的核心维度。

**编译时 (Compile-time)**
指代码**打包成 APK 之前**的阶段。AOP 框架（如 **AspectJ, Lancet**）在这个阶段，通过修改 `.class` 字节码，将增强逻辑**永久性地写入**目标方法中。

- **特点**：**无运行时开销**，性能好；增强逻辑在安装包中就是“固定”的，**稳定性高**，可上线使用。
- **局限**：**无法 Hook 系统类**（如 `android.util.Log`），因为系统类的字节码不在你的编译范围内。

**运行时 (Runtime)**
指 App **已经在设备上运行**的阶段。**Hook 技术**（特别是 **ART Hook**，如 Epic 框架）在这个阶段，通过**反射或修改虚拟机内部结构**（如替换方法的 `ArtMethod` 入口地址）来动态拦截方法。

- **特点**：**能力强大**，可以 **Hook 系统方法和第三方库**；**动态灵活**，无需重新编译即可改变行为。
- **局限**：**稳定性是最大问题**。Android 运行时（ART）版本差异大，内部结构频繁变化，导致 Hook 实现复杂且容易失效。因此，这类运行时 Hook 通常**仅用于线下调试、性能分析等场景，不建议大规模上线**。

## 🔗 概念全景：一张图串起来

可以将它们串联成这样一个逻辑链条：

> **思想/目标 (AOP)**  →  **实现手段 (Hook / 编译时织入)**  →  **发生时机 (编译时 / 运行时)**  →  **具体工具/框架**

- **AOP** 是你要达成的**目标**：优雅地插入横切逻辑。
- 达成目标有两条主要**路径**：
    1.  **编译时织入**（更准确地说，是静态的**代码增强**）。它在打包前修改字节码，把逻辑“写死”进去。**AspectJ 和 Lancet 都属于这一类**。它们追求的是**稳定与性能**。
    2.  **运行时 Hook**。它在 App 运行后动态拦截方法。**Epic (ART Hook) 属于这一类**。它追求的是**能力与灵活性**，但牺牲了稳定性。

所以，通常的选型逻辑是：如果需求是**可上线**的、常规的 AOP 场景（如埋点），就在**编译时**框架（**Lancet** 或 **AspectJ**）中选择；如果需要**线下调试**、**Hook 系统行为**，才考虑**运行时 Hook** 方案。

# Gradle Transform API + ASM 是什么，两者是绑定使用的吗

Gradle Transform API 和 ASM 是一对“**搬砖工与雕刻刀**”的组合，它们的关系并非强制绑定，而是在 Android 编译期修改字节码这条路上，一个负责“把材料运到你面前”，另一个负责“在材料上精雕细琢”。

## 🚚 Gradle Transform API：编译流水线上的“搬运工”

你可以把 Android 的构建过程想象成一条流水线：Java/Kotlin 代码先被编译成 `.class` 字节码文件，最后再打包成 `.dex` 文件供 Android 运行。**Transform API 就是官方在这两个环节之间开放的一个“拦截点”**。

它的本质是一个 **Gradle Task**。你通过编写一个自定义的 Gradle 插件，在其中注册一个 `Transform`，Gradle 就会在 `Class → Dex` 这个精确时机，把所有参与构建的 `.class` 文件（包括你的代码、第三方库的 JAR/AAR）**传递给你**，让你有机会在打包成 Dex 之前对它们做点什么。

所以，Transform API **只负责“递材料”**，它自己并不具备修改字节码的能力。你拿到材料后，用什么工具去改，它不管。这也回答了你的问题：**它们不是绑定使用的**。理论上，你完全可以在 Transform 的 `transform()` 方法里，**用 Javassist、ByteBuddy 等其他字节码工具来修改 class 文件**，ASM 只是其中最主流、最高效的选择之一。

> **一个重要的现状**：Transform API 从 AGP 7.0 开始被标记废弃，并在 **AGP 8.0 中被正式移除**。官方用新的 **Instrumentation API**（如 `AsmClassVisitorFactory`）来替代它，但核心思想一脉相承：都是在编译期提供一个修改字节码的入口。Lancet 等老框架基于旧的 Transform API，这也是它逐渐无人维护的原因之一。

## 🔪 ASM：直接操作字节码的“雕刻刀”

如果说 Transform API 递过来的是已经编译好的 `.class` 文件（一堆十六进制字节码），那么 **ASM 就是一个专门用来读写和修改这些字节码的 Java 库**。

它的核心原理是基于 **“访问者模式”（Visitor Pattern）**。你可以把 ASM 想象成一位拿着放大镜逐字阅读字节码的“校对员”：
1.  **`ClassReader`**：负责读取原始 `.class` 文件的字节码，然后像“报告”一样，把类名、方法、字段、指令等信息逐一“告诉”给访问者。
2.  **`ClassVisitor`**：一个抽象访问者，它接收到 `ClassReader` 的报告后，你可以在对应的方法（如 `visitMethod`）里决定**是否要修改**某个方法。
3.  **`ClassWriter`**：负责把修改后的字节码**重新写回**成一个新的 `.class` 文件。

ASM 非常底层、性能极高，但学习曲线陡峭，你需要了解 JVM 指令集（如 `ALOAD`、`INVOKEVIRTUAL`）才能写出正确的插桩逻辑。这也是为什么直接手写 ASM 代码在普通开发场景中**并不多见**，它通常用于开发**基础框架、性能监控、无痕埋点**等底层需求。

## 🍣 Lancet 如何用这套“基础设施”实现便捷的 AOP

Lancet 的价值，就在于**把“搬运工 + 雕刻刀”这套复杂流程，封装成了对开发者友好的注解接口**。你不需要写一行 ASM 代码，只需要加上 `@Proxy`、`@Insert` 等注解，Lancet 的 Gradle 插件和运行时库就会在背后替你完成所有脏活累活。

简单拆解一下 Lancet 的工作流：

**1. 你写下注解（声明意图）**
```java
@Proxy("onCreate") // 我想“代理” Activity 的 onCreate 方法
@TargetClass("android.app.Activity") // 目标是系统 Activity 类
protected void hookOnCreate(Bundle savedInstanceState) {
    long start = System.currentTimeMillis();
    Origin.callVoid(savedInstanceState); // 调用原始逻辑
    Log.d("Perf", "onCreate took " + (System.currentTimeMillis() - start) + "ms");
}
```
你只是声明了“**要 Hook 谁**”以及“**Hook 的逻辑是什么**”，完全不涉及字节码。

**2. Lancet 的 Gradle 插件接管（自动执行）**
Lancet 的插件注册了一个 `Transform`，因此在编译期，它**自动**获得了所有 `.class` 文件的遍历权。它的内部逻辑大致是：
- **扫描**：利用 ASM 的 `ClassReader` 遍历所有类，找出被 `@TargetClass` 标记的类，以及其中被 `@Proxy` 标记的方法，建立起“目标方法 → Hook 方法”的映射关系。
- **匹配与修改**：当 ASM 遍历到目标类（如 `Activity`）的目标方法（`onCreate`）时，Lancet 会**自动触发修改**。它使用 ASM 的 API，在 `onCreate` 方法的字节码中，插入一个跳转到你 `hookOnCreate` 方法的指令。同时，它为 `Origin.callVoid()` 这个调用提供了原方法的引用，使得**原有逻辑可以被完美保留**。
- **写回**：最后，ASM 的 `ClassWriter` 将修改后的字节码写回，替换掉原始的 `Activity.class`。

整个过程对开发者完全透明，你只负责“声明”，Lancet 负责“施工”。

## 💎 总结

- **Transform API** 是**时机与入口**：它决定了你在编译的哪个阶段（Class→Dex）能拿到字节码，但不负责修改。
- **ASM** 是**修改工具**：它提供底层能力，让你能读懂并改写字节码，但需要自己写复杂的代码。
- **Lancet** 是**上层封装**：它利用 Transform API 拿到字节码，再用 ASM 去修改，但给你暴露的是**极简的注解接口**，让普通开发者也能安全、便捷地实现编译期 AOP。

# 注解的定义和使用

**1.注解的定义（怎么写）**

注解本质上就是一种特殊的**接口**（Java）或**类**（Kotlin），它定义了一个“类型”，用来给其他代码打标签。

- **Java 写法**：使用 `@interface`
```java
// Java：定义一个名为 MyBind 的注解
public @interface MyBind {
    int value(); // 定义一个属性
}
```

- **Kotlin 写法**：使用 `annotation class`
```kotlin
// Kotlin：定义一个名为 MyBind 的注解
annotation class MyBind(
    val value: Int // 在构造函数中声明属性
)
```

**2.注解的应用（贴在哪里）**

注解可以贴在类、方法、字段、参数等几乎所有代码元素上。

```java
// Java 示例

@MyBind(100) // 应用在类上
public class MainActivity {
    
    @MyBind(200) // 应用在字段上
    private TextView tvTitle;

    @MyBind(300) // 应用在方法上
    public void init() {}
}
```

```kotlin
// Kotlin 示例

@MyBind(100) // 应用在类上
class MainActivity {
    
    @MyBind(200) // 应用在属性上（注意：Kotlin 属性默认对应字段+getter）
    private lateinit var tvTitle: TextView

    @MyBind(300) // 应用在方法上
    fun init() {}
}
```

**3.元注解（注解的“注解”，定义规则的规则）**

注解的精髓所在。**元注解**是专门用来“修饰”其他注解的注解，它告诉编译器这个自定义注解能干嘛、存活多久。

|元注解|作用（定义边界）|取值示例|
|---|---|---|
|**`@Target`**|限定该注解**可以贴在什么地方**。|`ElementType.TYPE`（类/接口）  <br>`FIELD`（字段）  <br>`METHOD`（方法）  <br>`PARAMETER`（参数）|
|**`@Retention`**|限定该注解**存活到什么时候**。|`RetentionPolicy.SOURCE`（源码级）  <br>`CLASS`（字节码级，默认）  <br>`RUNTIME`（运行时，反射可读）|
|**`@Documented`**|是否被包含在生成的 JavaDoc 文档中。|标记即可，无取值。|
|**`@Inherited`**|子类是否可以**继承**父类上的该注解。|标记即可，无取值。|
**Java 写法**：

```java
import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;

@Target({ElementType.TYPE, ElementType.METHOD}) // 只能贴类或方法
@Retention(RetentionPolicy.SOURCE)             // 只在源码时期有效，编译后就没了
public @interface MyBind {
    int value();
}
```

**Kotlin 写法**：

```kotlin
// Kotlin 的元注解在 androidx/ kotlin 包下
@Target(AnnotationTarget.CLASS, AnnotationTarget.FUNCTION) // 对应类和方法
@Retention(AnnotationRetention.SOURCE)                    // 对应源码级
annotation class MyBind(
    val value: Int
)
```

>`@Retention` 决定了你的注解如何被“提取”。你想用 APT/编译时生成代码，就用 `SOURCE` 或 `CLASS`；你想用**反射**在运行时读取，就必须用 `RUNTIME`。

**4.注解的属性（传参的载体）**

**支持的数据类型**（有限制，不能放复杂对象）：

1. 基本类型（int, long, boolean 等）
    
2. String
    
3. Class（类类型）
    
4. 枚举（Enum）
    
5. 其他注解
    
6. 以上类型的数组

**默认值设置**（Java用 `default`，Kotlin用 `=`）：

```java
// Java
public @interface MyBind {
    int value() default -1; // 如果不传参，默认为 -1
    String name() default "";
}
```

```kotlin
// Kotlin
annotation class MyBind(
    val value: Int = -1, // 如果不传参，默认为 -1
    val name: String = ""
)
```

**5.注解的提取（如何“拿到”并利用）**

这是注解从“元数据”变成“生产力”的最后一步。提取方式分两种：

**方式一：编译时提取（APT / KSP / 编译器插件）——高效零开销**

- **时机**：代码编译成 `.class` 文件之前。
    
- **原理**：编译器扫描 `@Retention(SOURCE)` 或 `@Retention(CLASS)` 的注解，调用你注册的 `Processor`，读取注解信息，**生成新的 `.java` / `.kt` 文件**。
    
- **场景**：Room、Dagger/Hilt、ButterKnife（旧版）。
    
- **示例（伪代码）**：  
    编译器读到你写的 `@MyBind(100)`，APT 自动生成 `MainActivity_ViewBinding.java`，里面有一句 `tvTitle = findViewById(100)`。

**方式二：运行时提取（反射）——灵活但有损耗**

- **时机**：App 运行起来之后。
    
- **原理**：通过 Java 反射 API（`getAnnotation()`）去内存中读取 `@Retention(RUNTIME)` 的注解。
    
- **场景**：Retrofit（动态代理解析接口注解）、Gson（序列化时的字段命名）。
    
- **示例（Java 反射读取）**：
```java
// 拿到类上的所有注解
MyBind bind = MainActivity.class.getAnnotation(MyBind.class);
if (bind != null) {
    int id = bind.value(); // 拿到了 100
    System.out.println("注解里的值是: " + id);
}
//class.isAnnotationPresent()  判断它是否应用了某个注解
//class.getAnnotation() 获取指定类型的注解对象
//class.getAnnotations()  获取所有注解
```

# 注解和 APT/KSP 的关系是什么

要理清 APT 和注解的关系，我们可以用一个非常形象的比喻：

- **注解（Annotation）** = **“标签”或“批注”**（贴在代码上的说明书）。
    
- **APT / KSP** = **“扫描仪和自动化工厂”**（在编译时读取标签，并自动生成实现代码的机器）。

**注解本身“什么都不做”**，它只是一段元数据（Metadata）。真正干活的是**APT（或 KSP）**，它读取这些元数据，在编译期帮你把繁琐、重复的“苦力活”给干了。

## 1. APT 与 Java 注解的“血缘”关系

- **Java 注解**是 Java 语言自 1.5 版本就引入的语法特性，它可以在**编译期**、**类加载期**或**运行期**被读取。
    
- **APT（Annotation Processing Tool）** 是 Sun 公司在 JDK 1.6 中正式内置的一个**编译期工具**。它专门用来扫描源代码中的注解，并允许开发者编写“处理器（Processor）”在**编译阶段**介入，生成新的 `.java` 源文件。

**关键转折点**：APT 只认 **`@Retention(RetentionPolicy.SOURCE)`** 或 **`CLASS`** 的注解（即只在编译期有效的注解）。一旦代码编译成 APK，这些注解的“使命”就完成了，它们不会存在于运行时的内存中，因此**不会带来任何运行时性能开销**。

## 2. 为什么官方库（Hilt, Room, Retrofit）都用注解

具体原因有三点，正是因为这三点，注解成了库作者的“杀手锏”：

### ① 编译时验证，避免运行时崩溃（安全）

- **原生写法**：写 SQL 语句是用字符串 `"SELECT * FROM users"`。一旦表名改了就崩溃。
    
- **Room 注解**：`@Query("SELECT * FROM users")`。APT 在编译时就会解析这个 SQL，如果 `users` 表不存在，**编译直接报错**，App 根本装不上。这种“Fail-fast（快速失败）”极大地提升了稳定性。
### ② 零运行时反射开销（性能）

很多初学者以为注解都是靠反射（Reflection）在运行时解析的，那会消耗性能。

- 对于 **Retrofit**：它确实用了运行时动态代理 + 反射，但这主要是为了兼容动态 URL。
    
- 但对于 **Hilt（Dagger）、Room、Glide（KSP版）**：它们**完全摒弃了运行时反射**。APT/KSP 在编译时直接帮你生成了 `UserDao_Impl.java` 或 `DaggerApplicationComponent.java` 这些实体类。App 运行时调用的就是这些实实在在的 Java/Kotlin 类，效率等同于手写代码，几乎没有额外损耗。
### ③ 消除样板代码（Boilerplate）

写一个 Repository 需要实现增删改查？不用。只需要在 DAO 接口上加个 `@Insert`，APT 自动生成几十行的 `Room` 事务控制代码。这让你把精力集中在**业务“意图”上，而不是数据库“语法”上**。

## 3. 深度理解：注解的“两种生命周期”

要想彻底看懂为什么能解耦，必须分清注解的**保留策略（RetentionPolicy）**：

|策略|生效时机|常见库/用法|本质区别|
|---|---|---|---|
|**SOURCE**  <br>（源码级）|仅存在于 `.java`/`.kt` 源码中，编译后就被丢弃。|**@Override**、**@SuppressWarnings**、**Room @Query**（验证 SQL）|仅供编译器或 APT 静态检查，**最安全，零开销**。|
|**CLASS**  <br>（字节码级）|编译时保留在 `.class` 文件中，但 JVM 加载时忽略。|**大部分 APT/KSP 生成的库**（Hilt, Dagger, AutoService）|APT 读取它们生成新代码，**运行期无成本**。|
|**RUNTIME**  <br>（运行时级）|保留到 JVM 运行时，可通过**反射**读取。|**Retrofit**（动态代理）、**Gson/Jackson**（序列化）、**ButterKnife**（旧版）|最灵活，但**反射有性能开销**，且混淆时需特殊处理。|
现在优秀的库（如 Hilt、Room）主要利用 **SOURCE 或 CLASS** 级别的注解 + **APT/KSP**，在**编译期**就把所有活儿干完了。这是它们“高效”且“解耦”的根本保障。

## 如何写一个 APT 库

**定义注解**（定义合同）：

```kotlin
@Target(AnnotationTarget.CLASS, AnnotationTarget.FUNCTION)
@Retention(AnnotationRetention.SOURCE) // 仅在编译期有效
annotation class MyBind(val value: Int)
```

**实现 Processor**（处理合同）：

- Java 时代继承 `AbstractProcessor`。
- 现代 Kotlin 时代实现 `SymbolProcessor`（KSP）。
- 在这里用 KotlinPoet 或 JavaPoet 写出新的 `.kt` 文件（比如生成 `XxxBinding.java`）。

**注册 Service**

在 `META-INF/services/` 下注册你的 Processor，这样编译时系统才会调用它。

# APT、KAPT、KSP 三者有什么区别，主要的作用和场景是什么

APT、KAPT、KSP 都是**注解处理器**工具，它们能在**编译期**扫描代码中的注解，并自动生成新代码或执行特定逻辑。它们的核心区别在于：**APT 是 Java 时代的产物，KAPT 是 Kotlin 对 APT 的“兼容层”，而 KSP 则是为 Kotlin 设计的下一代高性能替代品。**

以下是它们的详细对比：

## 📊 APT、KAPT、KSP 对比

| 特性            | APT (Annotation Processing Tool) | KAPT (Kotlin Annotation Processing Tool)            | KSP (Kotlin Symbol Processing)                  |
| :------------ | :------------------------------- | :-------------------------------------------------- | :---------------------------------------------- |
| **核心定位**      | Java 语言的**原生**注解处理工具。            | 让 Java 注解处理器能在 Kotlin 项目中工作的**桥接工具**。               | 专为 Kotlin 设计的**新一代**注解处理工具。                     |
| **处理方式**      | 直接处理 **Java** 源代码。               | 先将 Kotlin 代码编译成 **Java 存根 (Stub)**，再交给 Java APT 处理。 | 作为 **Kotlin 编译器插件**，直接分析 Kotlin 代码的抽象语法树 (AST)。 |
| **性能与速度**     | 较快（原生支持）。                        | **慢**。存根生成过程耗时，且串行、难以增量，常成为构建瓶颈。                    | **快**。跳过了存根生成，支持增量编译和并行处理，速度最高可提升 **2 倍**。      |
| **Kotlin 支持** | **不支持** Kotlin 特有语法（如空安全）。       | **有限支持**。通过存根间接支持，但信息可能丢失或不准确。                      | **原生支持**。完全理解 Kotlin 语言特性。                      |
| **跨平台支持**     | **不支持**。                         | **不支持**，仅限 JVM 平台。                                  | **原生支持** Kotlin/Native、Kotlin/JS 等多平台目标。        |
| **适用场景**      | **纯 Java 项目**。                   | **历史遗留项目**，或依赖的库**尚未支持 KSP** 的 Kotlin 项目。           | **新 Kotlin 项目**，以及大多数已适配的主流库（推荐使用）。             |

---

## 🧩 各自的主要作用与场景

### 1. APT：Java 时代的“原住民”
*   **作用**：Java 编译器的内置功能，用于在编译时处理注解。
*   **场景**：如今，仅适用于**纯 Java** 的老项目。

### 2. KAPT：Kotlin 的“过渡桥梁”
*   **为何出现**：在 Kotlin 成为主流时，为了让已有的 Java 注解处理器（如 Dagger、ButterKnife）能在 Kotlin 项目中工作，KAPT 应运而生。
*   **工作原理**：它先将 Kotlin 代码“翻译”成 Java 存根（Stub），再交给 Java 的 APT 去处理。
*   **主要缺点**：多了一道“翻译”工序，导致**构建速度慢**，且无法完美理解 Kotlin 独有语法。
*   **适用场景**：主要作为**过渡方案**，用于那些**尚未支持 KSP** 的库，或维护中的老旧项目。

### 3. KSP：Kotlin 的“性能利器”
*   **为何出现**：为解决 KAPT 的性能瓶颈而生，是 Google 和 JetBrains 联合推出的官方解决方案。
*   **工作原理**：作为 Kotlin 编译器插件，直接分析 Kotlin 代码，省去了“翻译”步骤。
*   **核心优势**：
    *   **性能飞跃**：跳过存根生成，支持增量编译和并行处理。
    *   **原生 Kotlin 支持**：完全理解 Kotlin 的空安全等特性。
    *   **面向未来**：天然支持 Kotlin 跨平台项目。
*   **适用场景**：这是 **Kotlin 项目的现在与未来**。对于新项目，应优先选择 KSP。目前，**Room、Hilt、Moshi、Glide** 等主流库都已支持 KSP。

## 🚀 如何迁移到 KSP？

对于大多数库，迁移非常简单，通常只需将构建脚本中的 `kapt` 替换为 `ksp`。

1.  **添加 KSP 插件**：在项目根目录的 `build.gradle.kts` 文件中添加 KSP 插件。
    ```kotlin
    plugins {
        id("com.google.devtools.ksp") version "2.3.4" apply false
    }
    ```
2.  **在模块中应用插件**：在需要使用 KSP 的模块的 `build.gradle.kts` 文件中应用该插件。
    ```kotlin
    plugins {
        id("com.google.devtools.ksp")
    }
    ```
3.  **替换依赖**：将 `kapt` 依赖替换为 `ksp`。
    ```kotlin
    dependencies {
        // kapt("androidx.room:room-compiler:2.5.0")
        ksp("androidx.room:room-compiler:2.5.0")
    }
    ```

## 💎 总结

*   **APT** 是 Java 时代的原生方案。
*   **KAPT** 是 Kotlin 初期为了兼容 Java 生态而创建的**桥接方案**，虽然有用，但**性能存在瓶颈**。
*   **KSP** 则是专为 Kotlin 打造的**原生、高性能的下一代方案**。

目前，主流库都已或正在从 KAPT 迁移到 KSP，**新项目应直接使用 KSP**。对于已有项目，也建议逐步将支持 KSP 的依赖从 `kapt` 迁移到 `ksp`，以显著提升构建速度。

