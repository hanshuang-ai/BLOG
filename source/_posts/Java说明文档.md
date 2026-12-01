---
title: Java 说明文档
categories: 后端开发
date: 2026-12-01 12:00:00
top: true
sticky: 101
tags: [java, jvm, 后端, 基础, 笔记]
---

# Java 说明文档

本文是一份 **Java 语言与生态的说明/技术笔记**，面向刚开始接触 Java 或需要快速回顾的读者，梳理语言基础、运行时、核心类库、并发、现代特性与常见工程实践。

> 说明：本文是通用 Java 说明，不是某个具体项目的模块文档。

## 1. Java 是什么

Java 是一门**面向对象**、**静态类型**、**编译成字节码后由虚拟机执行**的语言。它的三个关键定位：

- **跨平台**：源码编译成与平台无关的字节码（`.class`），由各平台的 JVM 执行，即通常说的「一次编写，到处运行」。
- **自动内存管理**：对象在堆上分配，由垃圾回收器（GC）回收，不需要手动 `free`。
- **生态成熟**：语言本身偏保守，但标准库与第三方生态（Spring、Maven 生态等）覆盖极广，是企业后端的主流选择之一。

## 2. JDK、JRE、JVM 的关系

三者是包含关系，容易混：

| 名称 | 包含 | 用途 |
|------|------|------|
| **JVM** | 虚拟机本体 | 加载并执行字节码，提供内存管理、JIT 编译 |
| **JRE** | JVM ＋ 核心类库 | 只**运行** Java 程序所需的一切 |
| **JDK** | JRE ＋ 编译器（`javac`）等开发工具 | **开发** Java 程序所需的一切 |

日常开发装 JDK；如今多数发行版（Oracle JDK、OpenJDK、Temurin、Zulu…）都是整套提供。

## 3. 从源码到运行

```
Hello.java  --javac-->  Hello.class  --JVM 加载-->  执行
（源码）                （字节码）
```

- `javac` 做**编译期**检查（类型、语法）并生成字节码；
- JVM 在**运行期**加载字节码，热点代码由 **JIT**（即时编译器）编译成本地机器码以获得接近原生的性能；
- 因此 Java 的「编译」和「解释」是并存的：先编译成字节码，再在运行时按需即时编译。

## 4. 语言基础

### 4.1 类型系统

- **八种基本类型**：`byte / short / int / long / float / double / char / boolean`。它们不是对象，有确定的字节宽度。
- **引用类型**：类、接口、数组、枚举、记录等，变量存的是引用（可理解为受管指针），默认值 `null`。
- **自动装箱**：基本类型与包装类（`int` ↔ `Integer`）之间自动转换。注意 `Integer` 的相等要用 `equals`，`==` 比较的是引用（且小整数有缓存，容易误导）。

### 4.2 面向对象

- **封装**：字段私有 ＋ 方法暴露行为；
- **继承**：`extends`，单继承；**组合优于继承**是更常被推荐的实践；
- **多态**：父类引用指向子类对象，运行时按实际类型分派方法；
- **接口与抽象类**：接口描述「能做什么」（可多实现，Java 8 起可有 `default`/`static` 方法），抽象类描述「是什么」（可有状态与构造器）。

### 4.3 常用关键字

- `final`：变量不可重新赋值 / 方法不可覆写 / 类不可继承；
- `static`：属于类而不是实例（静态字段、静态方法、静态内部类）；
- `equals` 与 `hashCode`：**必须成对覆写**，否则 `HashMap`/`HashSet` 行为不符合预期。

## 5. 核心类库

### 5.1 集合框架

| 接口 | 常用实现 | 特点 |
|------|----------|------|
| `List` | `ArrayList` / `LinkedList` | 有序、可重复；`ArrayList` 随机访问快 |
| `Set` | `HashSet` / `TreeSet` | 不重复；`TreeSet` 有序 |
| `Map` | `HashMap` / `TreeMap` / `LinkedHashMap` | 键值对；`HashMap` 最常用（非线程安全） |
| 队列 | `ArrayDeque` / `PriorityQueue` | 双端队列 / 优先队列 |

并发场景不要直接用 `HashMap`，用 `ConcurrentHashMap` 或在外层加锁。

### 5.2 泛型

泛型把类型检查从运行期提前到编译期，并省去强制转换：

```java
List<String> names = new ArrayList<>();
names.add("a");
String first = names.get(0); // 不需要强转
```

注意**类型擦除**：泛型信息在运行期不存在（`List<String>` 与 `List<Integer>` 运行期是同一个类），因此不能 `new T[]`，也不能对泛型做 `instanceof`。

### 5.3 异常

- **受检异常（checked）**：编译器强制处理（`throws` 或 `try/catch`），如 `IOException`；
- **非受检异常（unchecked）**：`RuntimeException` 及其子类，如 `NullPointerException`、`IllegalArgumentException`；
- 原则：**能处理的才捕获**，不要 `catch (Exception e) {}` 吞掉异常；抛异常时保留原因（`new XxxException("...", cause)`）。

### 5.4 字符串与时间

- `String` 不可变；大量拼接用 `StringBuilder`；
- 时间 API 用 `java.time`（`LocalDate`/`LocalDateTime`/`Instant`/`Duration`），不要再用老的 `Date` + `SimpleDateFormat`（后者非线程安全）。

## 6. 并发

### 6.1 基本概念

- **线程**：`Thread` 或 `ExecutorService`；实践中**几乎总是用线程池**，避免无限制创建线程；
- **Java 内存模型（JMM）**：定义多线程下的可见性与有序性；
- `volatile`：保证可见性与禁止指令重排，但**不保证原子性**；
- `synchronized`：互斥 ＋ 可见性，可修饰方法或代码块。

### 6.2 JUC 工具

- `AtomicInteger` 等原子类：无锁的原子操作；
- `ConcurrentHashMap`、`CopyOnWriteArrayList`：并发容器；
- `ReentrantLock`、`CountDownLatch`、`Semaphore`、`CompletableFuture`：锁与编排工具。

### 6.3 实践要点

- 线程池**不要用无界队列**，否则任务堆积会耗尽内存；
- 共享可变状态越少越好，优先不可变对象；
- 死锁的常见来源是**多把锁顺序不一致**，统一加锁顺序可避免大部分死锁。

## 7. 内存与垃圾回收

- **堆**：对象主要分配区，分**新生代**（Eden + Survivor）与**老年代**；
- **栈**：每个线程私有，存局部变量与调用帧；
- **常见 GC**：`G1`（服务端默认）、`ZGC`/`Shenandoah`（低延迟场景）；
- 调优的基本观察顺序：**先看内存泄漏，再看 GC 日志，最后才谈参数**。绝大多数「GC 问题」其实是「对象不该活着」。

## 8. 现代 Java 特性

- **Java 8**：Lambda、Stream、`Optional`、接口默认方法、新时间 API。至今仍是很多项目的下限版本。
- **Java 9–11**：模块系统（JPMS）、`var` 局部变量类型推断（10）、`HttpClient`（11），11 是常见的 LTS。
- **Java 12–17**：`switch` 表达式、文本块（`"""`）、`record`（不可变数据载体）、`sealed` 类、模式匹配 `instanceof`；17 是当前最主流的 LTS。
- **Java 21**：**虚拟线程**（`Thread.ofVirtual()`），用同步写法获得接近异步的吞吐，是近年最受关注的变化。

## 9. 构建与生态

- **构建工具**：Maven（约定优于配置，`pom.xml`）与 Gradle（更灵活，脚本化）。
- **常用方向**：Spring / Spring Boot（Web 与微服务）、MyBatis / JPA（持久层）、JUnit 5 + Mockito（测试）。
- **依赖管理**：锁定版本、避免依赖冲突（用 `mvn dependency:tree` 排查）。

## 10. 常见坑与最佳实践

1. **`equals`/`hashCode` 不成对覆写** → 集合行为异常；
2. **`Integer`/`Long` 用 `==` 比较** → 小整数缓存范围内"碰巧对"，范围外错；
3. **`catch` 后吞异常** → 线上问题无法定位；
4. **在循环里拼字符串** → 用 `StringBuilder`；
5. **线程池无界队列 + 无背压** → 内存耗尽；
6. **`Optional` 当字段用** → 它设计给返回值，不要做字段或参数；
7. **过早优化** → 先测再改（JMH 做微基准）。

## 11. 小结

Java 的核心心智模型可以概括为三句话：

- **对象与引用**：一切皆对象（除基本类型），变量持有引用，内存由 GC 管理；
- **类型在编译期、行为在运行期**：编译期做类型检查，运行期做动态分派与即时编译；
- **并发靠约定**：不可变优先、共享最小化、工具用 JUC 而不是自己造。

把这三句话记住，再按上面的章节逐块深入，基本就覆盖了 Java 的入门到进阶主线。
