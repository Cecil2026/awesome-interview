# 编程语言面试题（Java / Python / Angular）

150 道高频语言题：Java 50 道（1–50，语言基础、集合、并发、JVM、新特性、Spring）、Python 50 道（51–100，语言基础、数据结构、函数与面向对象进阶、运行时、并发、工程实践）、Angular 50 道（101–150，核心概念、依赖注入、变更检测、Signals、RxJS、路由、表单、性能、测试与构建）。

---

<!-- #region Java · 一、语言基础 (1–9) -->

### 1. `==` vs `equals` 与 `hashCode` 契约

**频率：** 高

**题目：** `==` 和 `equals` 有什么区别？为什么重写 `equals` 必须同时重写 `hashCode`？

**方案：**

1. **`==` 比较的是值**：对基本类型比较数值；对引用类型比较**引用地址**（是否同一个对象）。`new String("a") == new String("a")` 为 `false`。
2. **`equals` 是逻辑相等**：`Object.equals` 默认实现就是 `==`；`String`、`Integer`、`List` 等重写为按内容比较。
3. **契约要求**：`equals` 必须满足自反、对称、传递、一致、`x.equals(null) == false`；且**两个对象 equals 为 true，则 hashCode 必须相等**（反之不要求）。
4. **不重写 hashCode 的后果**：`HashMap`/`HashSet` 先按 `hashCode` 定位桶，再用 `equals` 比较。两个逻辑相等的对象落在不同桶，`set.contains(new Point(1,2))` 返回 `false`，集合里出现"重复"元素。
```java
record Point(int x, int y) {} // record 自动生成一致的 equals/hashCode/toString
// 手写时：
@Override public int hashCode() { return Objects.hash(x, y); }
```
5. **可变字段陷阱**：参与 hashCode 的字段在对象放入 HashMap 后被修改，对象就"丢"在旧桶里，`get`/`remove` 都找不到，造成内存泄漏。

**演进：**

1. **手写到工具生成**：从手写 `31 * result + ...` 到 `Objects.equals/hash`（Java 7）、Lombok `@EqualsAndHashCode`。
2. **record（Java 16）**：值对象直接用 record，语言层面保证 equals/hashCode 一致且基于全部组件。
3. **Valhalla 值类型**：未来的 value class 没有对象身份，`==` 将按状态比较。

**面试追问：**

1. **继承下的对称性**：子类加字段后重写 equals，为何会破坏对称性？`getClass()` vs `instanceof` 怎么选？
   - **答**：子类加字段后用 `instanceof` 比较会破坏对称性：`parent.equals(child)` 只比父类字段返回 true，而 `child.equals(parent)` 因类型不匹配返回 false。需要严格对称时用 `getClass()`（代价是违背里氏替换），更推荐组合优于继承或把类设为 final/record。
2. **Integer 比较**：`Integer a = 127, b = 127; a == b` 为什么是 true，换成 128 为 false？
   - **答**：因为自动装箱调用 `Integer.valueOf`，它对 -128~127 返回 `IntegerCache` 中的同一个缓存对象，所以 `==` 比较引用相等；128 超出缓存范围会 new 新对象，引用不同。比较包装类值必须用 `equals`（上限可通过 `-XX:AutoBoxCacheMax` 调整）。
3. **hashCode 冲突**：hashCode 相等但 equals 不等会怎样？性能影响有多大？
   - **答**：hashCode 相同但 equals 不同时会落入同一个桶，以链表或红黑树共存，查找时需逐个调用 equals 比较。少量碰撞影响很小，但大量碰撞会把 O(1) 退化为 O(n)（Java 8+ 树化后为 O(log n)），甚至可被用于 HashDoS 攻击。
4. **数组的 equals**：`int[]` 为什么要用 `Arrays.equals`？
   - **答**：数组没有重写 `equals`，继承自 Object 只比较引用，所以两个内容相同的 `int[]` 用 equals 返回 false。必须用 `Arrays.equals` 逐元素比较，多维数组用 `Arrays.deepEquals`，hashCode 同理用 `Arrays.hashCode`。

**要点：**

1. **语义**：`==` 比身份，`equals` 比内容。
2. **契约**：equals 相等 ⇒ hashCode 必须相等。
3. **集合依赖**：Hash 容器先 hash 后 equals，缺一不可。
4. **不可变 key**：Map 的 key 用不可变对象或 record。

---

### 2. String 不可变与字符串常量池

**频率：** 高

**题目：** String 为什么设计成不可变的？`new String("abc")` 会创建几个对象？`intern()` 有什么用？

**方案：**

1. **不可变实现**：`String` 是 `final` 类，内部 `private final byte[] value`（Java 9+ Compact Strings，Latin-1 每字符 1 字节，否则 UTF-16），没有任何修改数组的方法。
2. **不可变的好处**：可安全共享（常量池复用）、天然线程安全、hashCode 可缓存（`hash` 字段）、作为 HashMap key 安全、类加载/网络地址等安全敏感参数不会被篡改。
3. **常量池**：字面量 `"abc"` 在类加载解析时进入字符串常量池（Java 7 起从永久代移到**堆**中）。`new String("abc")` 最多创建 2 个对象：池中字面量（若不存在）+ 堆上新对象。
```java
String a = "ab", b = "a" + "b";        // 编译期折叠，a == b 为 true
String c = "a"; String d = c + "b";    // 运行期拼接，a == d 为 false
d.intern() == a;                       // true，返回池中引用
```
4. **拼接性能**：循环中 `+=` 每次产生新对象，应使用 `StringBuilder`（非线程安全，快）或 `StringBuffer`（synchronized）。

**演进：**

1. **Java 7**：常量池从 PermGen 移到堆，`intern` 不再容易导致 PermGen OOM。
2. **Java 9**：Compact Strings 把 `char[]` 改为 `byte[]` + coder，纯 ASCII 内存减半；`+` 拼接改用 `invokedynamic`（`StringConcatFactory`），不再固定编译成 StringBuilder。
3. **Java 15+**：Text Blocks `"""` 多行字符串；G1 支持 `-XX:+UseStringDeduplication` 去重 value 数组。

**面试追问：**

1. **反射改 String**：能否通过反射修改 value？Java 17 强封装后会怎样？
   - **答**：Java 8 及以前可以通过反射修改 `value` 数组，但会破坏常量池共享和缓存的 hash，非常危险。Java 17 强封装下 `java.base` 不再对外 open，`setAccessible(true)` 会抛 `InaccessibleObjectException`，除非显式加 `--add-opens java.base/java.lang=ALL-UNNAMED`。
2. **intern 的代价**：大量 intern 动态字符串会有什么问题？`StringTableSize` 怎么调？
   - **答**：大量 intern 动态字符串会让 StringTable（固定桶数的哈希表）链表变长，intern 变慢，同时这些字符串长期驻留，增加 GC 扫描 StringTable 的开销。可用 `-XX:StringTableSize` 调大桶数（建议质数，默认 65536），并用 `-XX:+PrintStringTableStatistics` 观察，更好的做法是只对有限取值集合 intern 或用应用层缓存/G1 字符串去重。
3. **substring 泄漏**：Java 6 的 substring 为何会内存泄漏，7u6 后怎么修的？
   - **答**：Java 6 的 substring 与原字符串共享同一个 char[]，只记录 offset 和 count，于是一个很小的子串会让巨大的原数组无法回收。7u6 改为 substring 复制所需字符到新数组，以一次复制的代价换取不再泄漏。
4. **密码为何用 char[]**：为什么敏感信息不建议用 String 存储？
   - **答**：String 不可变且可能进入常量池，无法主动清除，会在内存中驻留到 GC 为止，容易出现在 heap dump 或日志中。char[] 用完可以立即 `Arrays.fill(pwd, '\0')` 清零，缩短敏感数据暴露窗口，这也是 `JPasswordField.getPassword()` 返回 char[] 的原因。

**要点：**

1. **不可变**：final 类 + final 数组 + 无修改方法。
2. **常量池在堆**：Java 7 起字符串池位于堆中。
3. **编译期折叠**：常量拼接在编译期完成，变量拼接在运行期。
4. **循环拼接**：用 StringBuilder。

---

### 3. `final`、`static` 与初始化顺序

**频率：** 中

**题目：** `final` 和 `static` 分别能修饰什么？类的初始化顺序是怎样的？

**方案：**

1. **final**：修饰类 → 不能被继承（如 `String`）；修饰方法 → 不能被重写；修饰变量 → 只能赋值一次。final 引用只保证引用不变，**对象内容仍可变**（`final List` 仍可 `add`）。
2. **final 的内存语义**：JMM 保证构造器内对 final 字段的写入，在构造完成且 `this` 未逸出时，对其他线程可见——这是不可变对象无需同步即可安全发布的基础。
3. **static**：属于类而非实例。静态变量在方法区（类元数据关联的 `Class` 对象上，Java 8 起位于堆），静态方法不能访问实例成员，静态内部类不持有外部类引用。
4. **初始化顺序**：父类静态（变量/静态块，按书写顺序）→ 子类静态 → 父类实例变量/实例块 → 父类构造器 → 子类实例变量/实例块 → 子类构造器。静态部分只在类首次主动使用时执行一次。
```java
static final int A = 10;            // 编译期常量，引用它不会触发类初始化
static final Integer B = 10;        // 非常量表达式，访问会触发 <clinit>
```

**演进：**

1. **effectively final（Java 8）**：Lambda/匿名类捕获局部变量不再强制写 `final`，只要事实上未修改即可。
2. **sealed（Java 17）**：在 final（禁止继承）与开放之间提供"仅允许指定子类"的中间态。
3. **static 嵌套成员放宽（Java 16）**：内部类允许声明 static 成员，以支持局部 record。

**面试追问：**

1. **构造器中调用可重写方法**：父类构造器调用被子类重写的方法时，子类字段为何是默认值？
   - **答**：因为对象初始化顺序是先执行父类构造器，再执行子类的字段初始化和构造器体，此时多态调用到子类方法读到的字段仍是默认值（0/null）。所以构造器中不应调用可被重写的方法，应改为 private/final 方法或使用工厂方法分步初始化。
2. **final 能否被反射修改**：static final 常量为何改了也"不生效"（编译期内联）？
   - **答**：对于编译期常量（基本类型或 String 字面量的 static final），javac 会把值直接内联到使用处的字节码中，反射改字段后已编译的调用点仍使用旧值。并且 Java 12+ 已不允许通过反射修改 static final 字段（会抛 `IllegalAccessException`），非常量的 static final 也可能被 JIT 当作常量折叠。
3. **静态内部类单例**：为何利用类初始化可以实现线程安全的懒加载？
   - **答**：JVM 保证类的 `<clinit>` 只执行一次且由类初始化锁保护，多线程并发触发初始化时只有一个线程执行，其他线程阻塞等待并看到完整结果。而静态内部类 Holder 只有在首次调用 `getInstance()` 访问它时才被初始化，因此天然实现了无锁、线程安全的懒加载。
4. **static 与内存泄漏**：静态集合持有对象引用的风险。
   - **答**：static 集合的生命周期与类（通常即整个应用）相同，作为 GC Root 可达，放进去的对象若不主动移除就永远不会被回收，是最常见的内存泄漏来源之一。应设置容量上限/过期策略（如 Caffeine）、及时 remove，或在合适场景用 WeakHashMap。

**要点：**

1. **final 引用**：引用不可变 ≠ 对象不可变。
2. **final 字段语义**：保证安全发布。
3. **初始化顺序**：先静态后实例，先父类后子类。
4. **常量内联**：编译期常量会被内联到调用方。

---

### 4. Java 只有值传递

**频率：** 高

**题目：** Java 是值传递还是引用传递？请举例说明。

**方案：**

1. **结论**：Java **只有值传递**。基本类型传的是值的副本；引用类型传的是**引用（地址）的副本**。
2. **能改对象内容**：方法内通过引用副本修改对象字段，调用方可见，因为两个引用指向同一对象。
3. **不能改引用指向**：方法内把形参重新赋值为新对象，只改变了副本，调用方的变量不受影响。
```java
static void change(StringBuilder sb) {
    sb.append("!");          // 调用方可见
    sb = new StringBuilder("new"); // 调用方不可见
}
static void swap(Integer a, Integer b) { Integer t = a; a = b; b = t; } // 无效
```
4. **典型误区**：`swap(Integer, Integer)` 无法交换；`String` 参数在方法内 `s += "x"` 也不影响外部，因为产生了新对象且只改了局部引用。

**演进：**

1. **C++ 对比**：Java 设计之初就去掉了指针与引用传递（`&`），简化内存模型。
2. **多返回值的替代方案**：从可变"持有者"对象/数组 hack，演进到返回 record（Java 16）组合多个结果。
3. **值类型（Valhalla）**：值对象按值语义传递，但"参数按值传递"这一规则不变。

**面试追问：**

1. **如何实现 swap**：如果确实需要交换，有哪些方式（数组、AtomicReference、返回 record）？
   - **答**：Java 只有值传递，方法内交换形参引用不影响调用方，所以必须借助可变容器或返回值。可以传数组并交换元素、用 `AtomicReference`/持有者对象交换其内容，或者最干净地返回一个 `record Pair(a, b)` 让调用方重新赋值。
2. **数组参数**：传数组进去修改元素，调用方能看见吗？
   - **答**：能看到，因为传递的是数组引用的副本，两个引用指向同一个堆上数组，修改元素就是修改共享对象。但如果在方法内把形参重新指向新数组，调用方不受影响。
3. **不可变对象**：为什么传 String/Integer 看起来像"值传递"，传 List 像"引用传递"？
   - **答**：两者其实都是传引用的值，区别在于 String/Integer 不可变，任何「修改」都会产生新对象并只让形参指向它，调用方看不到变化。List 是可变的，通过同一引用调用 `add` 等方法会修改共享对象，所以看起来像引用传递。
4. **防御性拷贝**：接收可变参数时为何要拷贝？
   - **答**：因为调用方仍持有可变参数的引用，之后修改会悄悄破坏你的对象不变式，或绕过你构造时做的校验（TOCTOU 问题）。在构造器/setter 中先拷贝再校验（如 `new Date(d.getTime())`、`List.copyOf(list)`），返回时也返回副本或不可变视图。

**要点：**

1. **只有值传递**：引用类型传的是引用的副本。
2. **改内容 vs 改指向**：改内容可见，改指向不可见。
3. **swap 无效**：Java 中无法写出通用的交换两个变量的方法。
4. **多返回值**：用 record 返回。

---

### 5. 接口 vs 抽象类

**频率：** 高

**题目：** 接口和抽象类有什么区别？在 Java 8 之后这个区别还重要吗？

**方案：**

1. **语法区别**：类只能单继承抽象类，但可实现多个接口；抽象类可以有构造器、实例字段、任意访问修饰符；接口字段只能是 `public static final` 常量。
2. **语义区别**：抽象类表达 **is-a** 与共享状态/模板（模板方法模式）；接口表达 **can-do 能力/契约**（`Comparable`、`Runnable`）。
3. **Java 8+ 接口能力**：`default` 方法、`static` 方法；Java 9 起支持 `private` 方法。但接口仍**不能有实例状态**。
```java
interface Greeter {
    String name();
    default String greet() { return "Hi, " + name(); }
}
```
4. **默认方法冲突**：类实现两个接口有同签名 default 方法时必须重写，并可用 `A.super.greet()` 指定；规则是"类优先、更具体接口优先"。
5. **选择建议**：优先面向接口编程；需要共享状态、构造逻辑或受保护的钩子方法时，用抽象类做骨架实现（如 `AbstractList`）。

**演进：**

1. **Java 8**：default 方法让接口可以演进（如 `Collection.stream()`）而不破坏已有实现。
2. **Java 9**：接口私有方法，提取 default 方法的公共逻辑。
3. **Java 17 sealed interface**：限定实现类集合，配合模式匹配做代数数据类型。

**面试追问：**

1. **为什么需要 default**：如果没有 default，给 `List` 加方法会发生什么？
   - **答**：没有 default 方法时，给 `List` 这类接口加新方法会让所有已有实现类（包括第三方库）编译失败或在运行时抛 `AbstractMethodError`。Java 8 引入 default 方法正是为了在不破坏二进制兼容的前提下演进接口，例如加入 `forEach`、`stream`、`sort`。
2. **菱形继承**：两个接口 default 方法冲突怎么解决？
   - **答**：规则是类中的方法优先、更具体的子接口优先；若两个无关接口提供同签名 default 方法，实现类必须重写该方法，否则编译报错。重写时可用 `InterfaceA.super.method()` 显式选择其中一个实现。
3. **函数式接口**：`@FunctionalInterface` 的约束是什么？default 方法算不算抽象方法？
   - **答**：`@FunctionalInterface` 要求接口恰好只有一个抽象方法，否则编译报错，它本身只是编译期检查，不加注解也能用作 lambda 目标。default 方法和 static 方法不算抽象方法，与 Object 公有方法同签名的抽象方法（如 `equals`）也不计入。
4. **抽象类能否实例化**：匿名子类算不算实例化抽象类？
   - **答**：抽象类不能直接实例化，`new AbstractFoo() {}` 实际上是编译器生成了一个匿名子类（如 `Outer$1`）并实例化这个子类。它仍会执行抽象类的构造器，但对象的运行时类型是匿名子类而不是抽象类本身。

**要点：**

1. **状态**：抽象类可有状态，接口没有实例状态。
2. **继承**：单继承类，多实现接口。
3. **default**：接口用 default 方法实现向后兼容演进。
4. **骨架实现**：接口 + 抽象骨架类是经典组合。

---

### 6. 异常体系：checked vs unchecked

**频率：** 高

**题目：** Java 的异常体系是怎样的？checked 和 unchecked 异常有什么区别，你在项目里怎么设计异常？

**方案：**

1. **体系**：`Throwable` 分为 `Error`（JVM 严重问题，如 `OutOfMemoryError`、`StackOverflowError`，一般不捕获）和 `Exception`。`Exception` 中 `RuntimeException` 及子类是 **unchecked**，其余是 **checked**。
2. **checked**：编译器强制 `throws` 声明或 `catch`（如 `IOException`、`SQLException`），代表可预期、可恢复的外部失败。
3. **unchecked**：编程错误或不可恢复的情况（`NullPointerException`、`IllegalArgumentException`），不强制处理。
4. **工程实践**：业务层倾向定义 unchecked 的业务异常并由全局处理器（如 Spring `@ControllerAdvice`）统一转换；不要吞异常；包装时保留 cause；资源用 try-with-resources。
```java
try (var in = Files.newInputStream(path)) {
    return in.readAllBytes();
} catch (IOException e) {
    throw new UncheckedIOException("read failed: " + path, e); // 保留 cause
}
```
5. **finally 陷阱**：`finally` 中 `return` 会覆盖 try 中的返回值并吞掉异常；try-with-resources 关闭异常会作为 `suppressed` 附加到主异常上。

**演进：**

1. **Java 7**：try-with-resources、multi-catch（`catch (A | B e)`）、更精确的 rethrow。
2. **Lambda 时代**：函数式接口不声明 checked 异常，促使社区更倾向 unchecked 异常。
3. **Java 14 Helpful NPE**：NPE 消息精确指出哪个变量为 null（`Cannot invoke "String.length()" because "s" is null`）。

**面试追问：**

1. **finally 一定执行吗**：`System.exit()`、线程被杀、JVM 崩溃时呢？
   - **答**：不一定：`System.exit()` 或 `Runtime.halt()` 会直接终止 JVM，进程被 `kill -9`、JVM 崩溃或断电时 finally 都不会执行。被中断的线程只是收到中断信号，finally 仍会执行；而守护线程在 JVM 退出时会被直接放弃，其 finally 也不执行。
2. **异常性能**：创建异常的主要开销在哪（填充栈）？如何优化（重写 `fillInStackTrace`）？
   - **答**：主要开销在构造时 `fillInStackTrace()` 遍历调用栈并采集栈帧，栈越深越贵，而 throw/catch 本身相对便宜。对用于控制流的业务异常可重写 `fillInStackTrace()` 直接返回 this，或使用构造器 `Throwable(msg, cause, false, false)` 关闭栈追踪，也可复用预创建的异常实例。
3. **Lambda 里的 checked 异常**：Stream 中调用抛 IOException 的方法怎么处理？
   - **答**：因为 `Function` 等标准函数式接口不声明受检异常，lambda 内必须自行 try/catch，常见做法是包装为 `UncheckedIOException` 抛出，再在外层统一处理。也可以写一个通用的 `ThrowingFunction` 包装器把受检异常转成非受检，或将结果映射为 `Either`/Result 对象。
4. **事务回滚**：Spring 默认对哪类异常回滚？
   - **答**：Spring 默认只对 `RuntimeException` 和 `Error` 回滚，受检异常（如 `IOException`、自定义 `Exception` 子类）会照常提交。需要时用 `@Transactional(rollbackFor = Exception.class)` 指定，且异常必须抛出代理方法，被 catch 吞掉就不会回滚。

**要点：**

1. **分类**：Error / checked Exception / RuntimeException。
2. **checked 用于可恢复**：unchecked 用于编程错误。
3. **保留 cause**：包装异常一定要传入原异常。
4. **资源释放**：一律 try-with-resources。

---

### 7. 泛型与类型擦除

**频率：** 高

**题目：** Java 泛型是如何实现的？类型擦除带来了哪些限制？`? extends` 与 `? super` 怎么用？

**方案：**

1. **类型擦除**：泛型只在编译期做类型检查，编译后类型参数被擦除为上界（无界则为 `Object`），并在需要处插入强制类型转换。`List<String>` 与 `List<Integer>` 运行时是同一个 `Class`。
2. **擦除带来的限制**：不能 `new T()`、不能 `new T[]`、不能 `instanceof List<String>`、基本类型不能作类型参数、同一类不能有仅泛型参数不同的重载（擦除后签名冲突）。
3. **桥方法**：子类实现泛型接口时，编译器生成桥方法以保持多态，例如 `compareTo(Object)` 桥接到 `compareTo(String)`。
4. **PECS 原则**：Producer Extends, Consumer Super。
```java
static <T> void copy(List<? super T> dst, List<? extends T> src) {
    for (T t : src) dst.add(t); // 从 extends 读，向 super 写
}
```
5. **运行时获取泛型**：字段、方法签名、父类声明上的泛型信息保存在 `Signature` 属性中，可通过 `getGenericSuperclass()` 读取——这就是 Jackson `TypeReference`、Gson `TypeToken` 的原理。

**演进：**

1. **Java 5**：引入泛型并选择擦除，以兼容已有字节码和集合类库。
2. **Java 7/10**：菱形语法 `new ArrayList<>()`；`var` 局部类型推断。
3. **Valhalla**：计划支持基本类型/值类型特化泛型（`List<int>`），减少装箱开销。

**面试追问：**

1. **堆污染**：泛型可变参数为何有 `@SafeVarargs` 警告？
   - **答**：泛型可变参数在底层会创建一个擦除后的数组（如 `Object[]`），方法内若把它暴露出去或向其中写入其他类型，就会让 `List<String>` 等变量实际持有错误类型，在别处抛 `ClassCastException`，这就是堆污染。只有方法不写入、不泄露该数组时，才应在 final/static/private 方法上加 `@SafeVarargs` 消除警告。
2. **数组协变 vs 泛型不变**：`Object[] arr = new String[1]; arr[0] = 1;` 会怎样？`List<Object> = List<String>` 为何编译不过？
   - **答**：数组是协变的且在运行时保留元素类型，所以 `Object[] arr = new String[1]` 能编译，但 `arr[0] = 1` 在运行时抛 `ArrayStoreException`。泛型是不变的且类型被擦除，运行时无法检查，所以编译器直接禁止 `List<Object> = List<String>`，需要协变时用 `List<? extends Object>`。
3. **擦除到上界**：`<T extends Comparable<T>>` 擦除后是什么？
   - **答**：类型参数擦除为它的第一个上界，所以 `<T extends Comparable<T>>` 擦除为 `Comparable`，方法签名中的 T 都变成 `Comparable`。若写成 `<T extends Object & Comparable<T>>` 则擦除为 `Object`，这正是 `Collections.max` 为保持二进制兼容采用的写法。
4. **TypeReference 原理**：为什么必须写成匿名子类 `new TypeReference<List<User>>(){}`？
   - **答**：因为泛型实参在普通对象中被擦除，但类声明中的父类泛型信息会保存在 class 文件的 Signature 属性里。创建匿名子类后，`TypeReference` 可以通过 `getClass().getGenericSuperclass()` 拿到 `ParameterizedType` 读出 `List<User>`，直接 new 就没有这个子类声明可读。

**要点：**

1. **擦除**：泛型仅编译期有效，运行时擦除为上界。
2. **PECS**：读用 extends，写用 super。
3. **桥方法**：编译器生成桥方法保持多态。
4. **保留的签名**：类声明上的泛型可通过反射获取。

---

### 8. 反射与动态代理

**频率：** 中

**题目：** 反射的原理和性能如何？JDK 动态代理是怎么实现的？

**方案：**

1. **反射**：通过 `Class` 对象在运行时获取字段、方法、构造器并调用，框架（Spring、Jackson、JUnit）大量依赖它实现"按名字/注解"驱动。
2. **性能**：`Method.invoke` 早期前 15 次走 native 实现，之后生成字节码访问器（inflation）；需做参数装箱、访问检查。热路径应缓存 `Method` 对象、`setAccessible(true)`，或使用 `MethodHandle`/`LambdaMetafactory`。
3. **JDK 动态代理**：`Proxy.newProxyInstance` 在运行时生成实现指定**接口**的类 `$Proxy0`，所有方法调用转发到 `InvocationHandler.invoke`。
```java
UserService proxy = (UserService) Proxy.newProxyInstance(
    loader, new Class<?>[]{UserService.class},
    (p, m, args) -> { log(m.getName()); return m.invoke(target, args); });
```
4. **局限**：JDK 代理只能代理接口；代理类没有接口时需用 CGLIB/ByteBuddy 生成子类（无法代理 final 类/方法）。

**演进：**

1. **Java 7 MethodHandle**：更接近 JVM 的调用机制，可被 JIT 内联。
2. **Java 9 模块化 / Java 16-17 强封装**：默认禁止反射访问 JDK 内部非公开成员，需要 `--add-opens`。
3. **Java 18 JEP 416**：核心反射基于 MethodHandle 重新实现，去掉了 native/inflation 两套机制。

**面试追问：**

1. **为什么框架都用反射**：注解处理器（编译期）能替代吗？Micronaut/Quarkus 的思路是什么？
   - **答**：框架用反射是因为要在运行时处理编译时未知的用户类型（依赖注入、ORM 映射、序列化），实现通用性。注解处理器可以在编译期生成这些代码来替代大部分反射，Micronaut 和 Quarkus 正是在构建期完成 DI 元数据和代理生成，从而启动更快、内存更少且对 Native Image 友好。
2. **GraalVM Native Image**：反射为什么需要额外配置？
   - **答**：Native Image 基于封闭世界假设，构建期通过静态分析只保留可达的类和方法，通过字符串动态反射访问的成员无法被分析到，会被裁掉。所以需要 `reflect-config.json` 或 `RuntimeHints`（Spring Boot 3 AOT）显式声明，或用 tracing agent 自动收集。
3. **setAccessible 的风险**：破坏封装和模块边界。
   - **答**：`setAccessible(true)` 绕过 private 访问控制，可以修改内部状态、破坏不变式和安全检查，也让代码依赖于易变的实现细节。Java 9+ 模块系统下跨模块访问未 open 的包会抛 `InaccessibleObjectException`，Java 17 起 JDK 内部包被强封装，需要 `--add-opens` 才能访问。
4. **代理类内部调用**：为何 `this.method()` 不会走代理？
   - **答**：Spring AOP 的代理是包在目标对象外面的另一个对象，外部调用先到代理再执行增强，而 `this.method()` 是目标对象内部直接调用，根本不经过代理，所以 @Transactional/@Async 等失效。解决方法是把方法拆到另一个 Bean、注入自身代理（`@Lazy` 自注入或 `ObjectProvider`），或用 `AopContext.currentProxy()`（需 `exposeProxy=true`）。

**要点：**

1. **运行时元编程**：反射让框架按元数据驱动行为。
2. **性能**：缓存反射对象，热路径用 MethodHandle。
3. **JDK 代理**：基于接口，调用转给 InvocationHandler。
4. **强封装**：Java 17 起反射 JDK 内部需 `--add-opens`。

---

### 9. 自动装箱与 Integer 缓存

**频率：** 中

**题目：** 自动装箱/拆箱是怎么实现的？`Integer` 缓存会带来哪些坑？

**方案：**

1. **实现**：装箱编译为 `Integer.valueOf(int)`，拆箱编译为 `intValue()`，纯语法糖。
2. **缓存**：`Integer.valueOf` 对 **-128 到 127** 返回缓存对象（上限可用 `-XX:AutoBoxCacheMax` 调大）；`Short`、`Long`、`Byte`、`Character`(0–127) 也有缓存，`Float`/`Double` 没有。
```java
Integer a = 127, b = 127; // a == b → true
Integer c = 128, d = 128; // c == d → false，必须用 equals
```
3. **拆箱 NPE**：`Integer x = null; int y = x;` 抛 NPE；三元运算符 `flag ? map.get(k) : 0` 会因类型提升为 int 而拆箱导致 NPE。
4. **性能坑**：`Long sum = 0L; for (...) sum += i;` 每次循环都创建新 Long，比 `long` 慢数倍并产生大量垃圾；集合中存基本类型都需装箱，大数据量考虑 `int[]` 或 Eclipse Collections/fastutil 原始集合。

**演进：**

1. **Java 5**：引入自动装箱与 `valueOf` 缓存。
2. **Java 9**：包装类构造器 `new Integer(1)` 被标记为废弃，Java 16 起 `@Deprecated(forRemoval=true)`。
3. **Java 16 值基类**：包装类被标记为 value-based，对其 `synchronized` 会产生警告，为 Valhalla 铺路。

**面试追问：**

1. **equals 类型**：`Long.valueOf(1).equals(1)` 返回什么？为什么？
   - **答**：返回 false，因为 1 被自动装箱成 `Integer`，而 `Long.equals` 首先检查参数是否为 `Long` 实例，类型不同直接返回 false。应写 `Long.valueOf(1).equals(1L)` 或比较基本类型值。
2. **Map 中的拆箱**：`map.get(key)` 返回 null 时直接赋给 int 会怎样？
   - **答**：会抛 `NullPointerException`，因为赋值给 int 时编译器插入了 `intValue()` 自动拆箱调用，对 null 调用即 NPE。应使用 `getOrDefault(key, 0)` 或先判空，三元表达式混用包装类和基本类型时也有同样的陷阱。
3. **synchronized(Integer)**：为什么锁 Integer 是错误的做法？
   - **答**：因为 Integer 是不可变的，`count++` 会产生新对象，锁对象随之改变，不同线程锁的不是同一个对象；且 -128~127 是全局缓存对象，可能与完全无关的代码共享同一把锁导致意外竞争甚至死锁。Java 16+ 对值类型同步还会给出警告，应使用专门的 `final Object lock` 或 `AtomicInteger`。
4. **Stream 原始特化**：`IntStream` 存在的意义。
   - **答**：`IntStream`/`LongStream`/`DoubleStream` 直接操作基本类型，避免了 `Stream<Integer>` 每个元素装箱拆箱带来的对象分配和 GC 压力。它们还提供 `sum`、`average`、`range`、`summaryStatistics` 等数值专用操作，通过 `mapToInt`/`boxed` 在两者间转换。

**要点：**

1. **语法糖**：装箱即 `valueOf`，拆箱即 `xxxValue()`。
2. **缓存区间**：-128~127，包装类比较一律用 equals。
3. **NPE**：null 拆箱抛 NPE，注意三元运算符。
4. **性能**：循环累加用基本类型。

---

<!-- #endregion -->

<!-- #region Java · 二、集合框架 (10–16) -->

### 10. HashMap 底层原理

**频率：** 高

**题目：** 讲讲 HashMap 的底层结构、`put` 流程，以及为什么它线程不安全？

**方案：**

1. **结构**：Java 8 起为 **数组 + 链表 + 红黑树**。`Node<K,V>[] table`，默认容量 16、负载因子 0.75。
2. **hash 扰动**：`(h = key.hashCode()) ^ (h >>> 16)`，把高 16 位混入低位；下标为 `(n - 1) & hash`，要求容量是 2 的幂，用位与代替取模。
3. **put 流程**：table 为空先 `resize()` 初始化 → 定位桶，空则直接放 → 否则比较首节点 key（hash 相等且 `==`/`equals`）→ 树节点走 `putTreeVal` → 链表**尾插**，长度达到 8 尝试树化 → `++size > threshold` 时扩容。
```java
static final int hash(Object key) {
    int h;
    return (key == null) ? 0 : (h = key.hashCode()) ^ (h >>> 16);
}
```
4. **null 支持**：允许一个 null key（hash 为 0，放在 0 号桶）和多个 null value；`ConcurrentHashMap`/`Hashtable` 都不允许 null。
5. **线程不安全**：并发 put 会丢数据（两个线程同时判断桶为空），size 计数不准；Java 7 头插法在并发扩容时还会形成**环形链表**导致 `get` 死循环、CPU 100%。

**演进：**

1. **Java 7 → 8**：头插改尾插消除扩容成环；引入红黑树把最坏查询从 O(n) 降到 O(log n)，同时防御哈希碰撞 DoS。
2. **hash 函数简化**：Java 7 有多次扰动，Java 8 简化为一次异或。
3. **不可变工厂（Java 9）**：`Map.of(...)` 返回紧凑不可变实现，不允许 null。

**面试追问：**

1. **为什么负载因子是 0.75**：空间与冲突的折中；泊松分布下链长达到 8 的概率约千万分之六。
   - **答**：0.75 是空间利用率和冲突概率的折中：太高链表变长查找变慢，太低则频繁扩容浪费内存。在该负载因子下桶中元素个数近似服从参数 0.5 的泊松分布，链长达到 8 的概率约千万分之六，这也是树化阈值选 8 的依据。
2. **初始容量**：`new HashMap<>(1000)` 实际容量是多少（1024）？预计 1000 个元素该传多少？（Java 19+ 可用 `HashMap.newHashMap(1000)`）
   - **答**：`new HashMap<>(1000)` 会被 `tableSizeFor` 向上取整为 1024，但阈值是 1024×0.75=768，放到第 769 个元素就会扩容。要容纳 1000 个元素应传 `(int)(1000/0.75f)+1`≈1334（实际为 2048），或者用 Java 19+ 的 `HashMap.newHashMap(1000)` 自动计算。
3. **key 为什么建议不可变**：put 后修改 key 字段会怎样？
   - **答**：put 后修改 key 中参与 hashCode 的字段，hashCode 变了但条目仍在旧桶中，之后用同一个 key 查找会定位到错误的桶，`get` 返回 null、`remove` 失败，条目成了永远取不出的泄漏。所以 key 应使用不可变对象，如 String、Integer 或 record。
4. **Java 8 并发还会出问题吗**：不成环了，但仍会丢数据。
   - **答**：仍然不安全。Java 8 用尾插法并保持顺序解决了 Java 7 头插法扩容导致的环形链表死循环，但 put 时的非原子操作依然会导致数据覆盖丢失、size 计数不准以及扩容期间读到不一致状态，并发场景应使用 `ConcurrentHashMap`。

**要点：**

1. **结构**：数组 + 链表 + 红黑树。
2. **2 的幂**：容量为 2 的幂，`(n-1) & hash` 定位。
3. **尾插**：Java 8 尾插解决并发成环。
4. **非线程安全**：并发场景用 ConcurrentHashMap。

---

### 11. HashMap 扩容与树化

**频率：** 高

**题目：** HashMap 什么时候扩容？扩容时元素如何迁移？链表什么时候转红黑树？

**方案：**

1. **扩容时机**：`size > threshold`（容量 × 负载因子）时扩容为原来的 **2 倍**，16 → 32 时阈值从 12 → 24。
2. **高低位拆分**：因为容量翻倍，元素新下标只取决于 `hash & oldCap`：为 0 留在**原索引**（低位链），否则去 **原索引 + oldCap**（高位链），无需重新计算 hash，且保持链表相对顺序。
```java
if ((e.hash & oldCap) == 0) { /* lo 链，留在 j */ }
else                        { /* hi 链，移到 j + oldCap */ }
```
3. **树化条件**：链表长度 ≥ **8**（`TREEIFY_THRESHOLD`）**且**数组长度 ≥ **64**（`MIN_TREEIFY_CAPACITY`）才树化；数组小于 64 时优先扩容。
4. **退化**：扩容拆分后树节点数 ≤ **6**（`UNTREEIFY_THRESHOLD`）时退化回链表；8 与 6 之间留缓冲防止频繁转换。
5. **树中比较**：红黑树按 hash 排序；hash 相同时若 key 实现 `Comparable` 则用 compareTo，否则用 `tieBreakOrder`（类名 + `identityHashCode`）。

**演进：**

1. **Java 7**：扩容时逐个 rehash 并头插，会反转链表顺序。
2. **Java 8**：高低位拆分 + 尾插 + 树化。
3. **ConcurrentHashMap**：采用相同阈值，但扩容是多线程协作迁移。

**面试追问：**

1. **为什么阈值是 8**：hashCode 分布良好时链长到 8 的概率极低，树化主要是应对恶劣 hashCode。
   - **答**：在 hashCode 分布良好时，按泊松分布单个桶达到 8 个元素的概率约千万分之六，几乎不会发生，所以树化本质上是防御劣质 hashCode 或哈希碰撞攻击的兜底手段。退化阈值设为 6 而不是 8，是为了留出缓冲避免在边界反复树化/链化。
2. **TreeNode 内存**：树节点大小约为普通节点 2 倍，为何不一开始就用树？
   - **答**：TreeNode 额外持有 parent/left/right/prev 指针和颜色位，大小约为普通 Node 的两倍，并且红黑树插入还需要旋转维护平衡。在冲突很少的正常情况下链表只有一两个节点，遍历比树更快更省内存，所以只在链长 ≥8 且容量 ≥64 时才树化。
3. **扩容成本**：一次扩容是 O(n)，如何通过预设容量避免？
   - **答**：扩容需要分配新数组并迁移所有元素，是 O(n) 操作，在大 Map 上会造成明显的延迟毛刺和内存峰值。已知元素数量时应预先指定容量（`expected/0.75 + 1`，或 `HashMap.newHashMap(n)`/Guava `Maps.newHashMapWithExpectedSize`），一次分配到位。
4. **hashCode 都返回常量**：HashMap 会退化成什么？
   - **答**：所有 key 都落到同一个桶，HashMap 退化为单个链表，操作变为 O(n)；Java 8+ 超过阈值后会树化，但若 key 未实现 `Comparable`，红黑树只能靠 `tieBreakOrder` 排序却无法用它查找，查找仍可能需要遍历整棵树。所以常量 hashCode 虽然合法，但会让 HashMap 失去意义。

**要点：**

1. **2 倍扩容**：超过 容量×0.75 时扩容一倍。
2. **高低位**：`hash & oldCap` 决定留原位还是 +oldCap。
3. **树化双条件**：链长 ≥ 8 且容量 ≥ 64。
4. **退化**：≤ 6 退回链表。

---

### 12. ConcurrentHashMap 原理

**频率：** 高

**题目：** ConcurrentHashMap 如何保证线程安全？Java 7 和 Java 8 的实现有什么不同？

**方案：**

1. **Java 7 分段锁**：`Segment[]`（继承 ReentrantLock），默认 16 段，每段是一个小 HashTable，并发度上限即段数。
2. **Java 8 CAS + synchronized**：取消 Segment，结构与 HashMap 相同。桶为空时用 **CAS** 放入首节点；桶非空时 **synchronized 锁住桶首节点**，锁粒度降到单个桶。
3. **读无锁**：`Node.val` 与 `next` 为 `volatile`，`get` 全程不加锁；table 元素通过 volatile 语义的 `tabAt` 读取保证可见性。
4. **协作扩容**：扩容时把桶迁移任务按步长（至少 16 个桶）分配给多个线程；已迁移桶放 `ForwardingNode`（hash = -1），其他线程 put 时遇到会 `helpTransfer`。
5. **计数**：`size` 采用类似 `LongAdder` 的 `baseCount + CounterCell[]`，避免单点 CAS 竞争；`size()` 是弱一致的估计值。
```java
map.merge(word, 1, Integer::sum);          // 原子复合操作
map.computeIfAbsent(k, x -> new ArrayList<>()).add(v); // 注意：add 本身不在原子范围内
```

**演进：**

1. **Hashtable → Collections.synchronizedMap → CHM**：从全表锁到分段锁再到桶锁。
2. **Java 8**：CAS + synchronized + 红黑树（`TreeBin`），并加入 `compute/merge` 等原子 API。
3. **虚拟线程**：Java 21 中 synchronized 内阻塞会 pin 载体线程，Java 24（JEP 491）后解决；映射函数里仍应避免阻塞 IO。

**面试追问：**

1. **为什么不允许 null**：`get` 返回 null 无法区分"不存在"和"值为 null"，并发下也无法用 containsKey 二次确认。
   - **答**：因为在并发下 `get` 返回 null 时无法区分「key 不存在」还是「映射值为 null」，而又不能像 HashMap 那样再用 `containsKey` 二次确认，两次调用之间状态可能已被其他线程改变。禁止 null 消除了这种二义性，让 `get`、`putIfAbsent`、`compute` 等原子操作语义清晰。
2. **复合操作**：`if (!map.containsKey(k)) map.put(k,v)` 为何不安全？该用什么？
   - **答**：这是「先检查后执行」的复合操作，两个方法各自线程安全，但组合起来不是原子的，两个线程可能同时判断不存在并先后 put，后者覆盖前者。应使用原子方法 `putIfAbsent`、`computeIfAbsent`、`merge` 或 `compute`。
3. **computeIfAbsent 递归**：在映射函数里修改同一 map 会怎样（Java 8 可能死循环，9+ 抛 `IllegalStateException`）？
   - **答**：映射函数在持有桶锁期间执行，若在其中修改同一个 Map（尤其是落到同一个桶的 key），Java 8 中可能因 ReservationNode 自旋导致死循环，Java 9+ 检测到后抛 `IllegalStateException("Recursive update")`。映射函数应短小且无副作用，递归计算（如斐波那契缓存）应改用先 get 再 putIfAbsent 或外部计算。
4. **为什么用 synchronized 而非 ReentrantLock**：锁优化后开销小、节省每个桶的锁对象内存。
   - **答**：JDK 6 后 synchronized 有偏向/轻量级锁和锁消除等优化，桶级锁竞争粒度很细，性能与 ReentrantLock 相当，且由 JVM 持续优化。更关键的是它直接锁桶头节点，不需要为每个桶额外创建 Lock 对象，节省大量内存；Java 7 的 Segment 继承 ReentrantLock 正是因此被抛弃。

**要点：**

1. **Java 8**：空桶 CAS，非空桶 synchronized 锁首节点。
2. **读无锁**：volatile 保证可见。
3. **多线程扩容**：ForwardingNode + helpTransfer。
4. **原子 API**：复合操作用 compute/merge/putIfAbsent。

---

### 13. ArrayList vs LinkedList

**频率：** 高

**题目：** ArrayList 和 LinkedList 有什么区别？ArrayList 是如何扩容的？

**方案：**

1. **结构**：ArrayList 基于 `Object[]` 连续数组；LinkedList 是双向链表，同时实现 `Deque`。
2. **复杂度**：随机访问 ArrayList O(1)、LinkedList O(n)；尾部添加两者均摊 O(1)；中间插入/删除 ArrayList 需 `System.arraycopy` 移动元素 O(n)，LinkedList 定位也要 O(n)。
3. **ArrayList 扩容**：无参构造时是空数组，首次 add 扩到 **10**；之后每次扩容为 **1.5 倍**（`old + (old >> 1)`），通过 `Arrays.copyOf` 复制。
4. **实际性能**：由于 CPU 缓存局部性，ArrayList 在几乎所有场景都快于 LinkedList，且每个 LinkedList 节点额外占 24 字节左右（对象头 + prev/next/item）。需要队列/栈用 `ArrayDeque`。
```java
List<Integer> list = new ArrayList<>(expectedSize); // 预估容量避免反复扩容
Deque<Integer> stack = new ArrayDeque<>();         // 替代 Stack 和 LinkedList
```
5. **线程安全**：两者都不安全，可用 `CopyOnWriteArrayList`（读多写少）或 `Collections.synchronizedList`。

**演进：**

1. **Vector/Stack → ArrayList/ArrayDeque**：去掉方法级 synchronized，安全交由调用方决定。
2. **Java 9 `List.of`**：不可变列表，不允许 null。
3. **Java 21 SequencedCollection**：统一 `getFirst/getLast/reversed`，ArrayList 也可直接 `getLast()`。

**面试追问：**

1. **遍历删除**：for-each 中 `remove` 为何抛 `ConcurrentModificationException`？
   - **答**：for-each 底层用 Iterator 遍历，直接调用 `list.remove` 会让 `modCount` 加一，而迭代器的 `expectedModCount` 未同步，下次 `next()` 检查不一致就抛 `ConcurrentModificationException`。应使用 `iterator.remove()` 或 Java 8+ 的 `removeIf`。
2. **`remove(int)` vs `remove(Object)`**：`List<Integer>` 调用 `remove(1)` 删的是什么？
   - **答**：`remove(1)` 删除的是索引 1 处的元素，因为重载解析优先选择无需装箱的 `remove(int index)`。要删除值为 1 的元素需写 `remove(Integer.valueOf(1))` 或 `remove((Object) 1)`。
3. **subList 陷阱**：subList 是视图，修改原列表后再访问会怎样？
   - **答**：subList 返回的是原列表的视图，共享底层数组并记录创建时的 modCount，若之后对原列表做结构性修改（增删），再访问 subList 会抛 `ConcurrentModificationException`；而修改 subList 会直接反映到原列表。需要独立副本时用 `new ArrayList<>(list.subList(a, b))`。
4. **`Arrays.asList`**：为何不能 add？
   - **答**：`Arrays.asList` 返回的是 `Arrays` 内部的私有 `ArrayList`，直接包装原数组且长度固定，未重写 `add`/`remove`，调用会走 `AbstractList` 默认实现抛 `UnsupportedOperationException`。它支持 `set` 且会写回原数组，需要可变列表时用 `new ArrayList<>(Arrays.asList(...))`。

**要点：**

1. **默认选择**：绝大多数场景用 ArrayList。
2. **扩容**：1.5 倍，预估容量。
3. **队列栈**：用 ArrayDeque 不用 LinkedList/Stack。
4. **局部性**：连续内存的缓存友好性远比理论复杂度重要。

---

### 14. fail-fast 与 fail-safe 迭代器

**频率：** 中

**题目：** 什么是 fail-fast？`ConcurrentModificationException` 是怎么产生的？如何正确地边遍历边删除？

**方案：**

1. **modCount 机制**：ArrayList/HashMap 维护 `modCount`，结构性修改时自增；迭代器创建时记录 `expectedModCount`，每次 `next()` 检查二者不等就抛 `ConcurrentModificationException`。
2. **并非并发专属**：单线程在 for-each 中调用 `list.remove()` 同样会触发。fail-fast 是"尽力而为"的检测，不能作为并发正确性保证。
3. **正确删除方式**：
```java
list.removeIf(x -> x % 2 == 0);              // 推荐，Java 8
Iterator<Integer> it = list.iterator();
while (it.hasNext()) if (it.next() < 0) it.remove(); // 迭代器 remove 会同步 expectedModCount
```
4. **fail-safe（弱一致）**：`CopyOnWriteArrayList` 迭代的是快照，不抛异常但看不到新修改；`ConcurrentHashMap` 迭代器弱一致，可反映部分并发修改。
5. **经典诡异现象**：删除倒数第二个元素时不抛异常——因为 `size` 减 1 后 `hasNext()` 直接返回 false，循环提前结束。

**演进：**

1. **Java 1.2**：集合框架引入 modCount 与 fail-fast 迭代器。
2. **Java 5**：`java.util.concurrent` 提供弱一致迭代器容器。
3. **Java 8**：`removeIf`、`Map.entrySet().removeIf`、`replaceAll` 等批量操作减少手写迭代删除。

**面试追问：**

1. **CopyOnWrite 代价**：写操作复制整个数组，适合多大比例的读写？
   - **答**：CopyOnWriteArrayList 每次写都在锁内复制整个数组，写是 O(n) 且产生大量垃圾，读则完全无锁且迭代永不抛 CME。它只适合读远多于写（如监听器列表、配置、黑白名单）且集合较小的场景，写频繁或数据量大时应换 `ConcurrentHashMap` 或其他并发结构。
2. **HashMap 遍历时 put 已存在 key**：会触发 CME 吗？（覆盖 value 不改 modCount）
   - **答**：不会，对已存在的 key 进行 put 只是覆盖 value，不属于结构性修改，`modCount` 不变，所以迭代不会抛 CME。但 put 新 key 或 remove 会改变 modCount，下一次迭代即抛异常；遍历中修改值的推荐方式是 `entry.setValue` 或 `replaceAll`。
3. **Stream 中修改源集合**：会发生什么？
   - **答**：Stream 的数据源在流水线执行期间不应被修改（non-interference 要求），对 ArrayList 等 fail-fast 源结构性修改通常在终止操作时抛 `ConcurrentModificationException`，否则结果未定义。应先收集结果再修改源，或用 `removeIf` 等专门方法。
4. **多线程下 fail-fast 可靠吗**：为何不能依赖它？
   - **答**：不可靠，因为 `modCount` 不是 volatile，也没有同步，其他线程的修改可能对迭代线程不可见，检查本身也存在竞态，所以 fail-fast 只是尽力而为的 bug 检测手段。并发场景应使用 `ConcurrentHashMap`、`CopyOnWriteArrayList` 等弱一致性/快照迭代器的并发容器。

**要点：**

1. **modCount**：结构性修改计数，迭代时校验。
2. **单线程也会触发**：for-each 中直接 remove。
3. **正确姿势**：`removeIf` 或 `Iterator.remove`。
4. **并发容器**：弱一致迭代器不抛 CME。

---

### 15. LinkedHashMap 与 LRU 缓存

**频率：** 中

**题目：** 如何用 LinkedHashMap 实现一个 LRU 缓存？它的原理是什么？

**方案：**

1. **结构**：LinkedHashMap 继承 HashMap，节点 `Entry` 额外有 `before/after` 指针，串成一条双向链表维护顺序。
2. **两种顺序**：默认**插入顺序**；构造参数 `accessOrder = true` 时为**访问顺序**，`get`/`put` 命中会通过 `afterNodeAccess` 把节点移到链表尾部。
3. **淘汰钩子**：插入后调用 `afterNodeInsertion`，若 `removeEldestEntry` 返回 true 则删除链表头（最久未使用）。
```java
class LruCache<K, V> extends LinkedHashMap<K, V> {
    private final int capacity;
    LruCache(int capacity) { super(16, 0.75f, true); this.capacity = capacity; }
    @Override protected boolean removeEldestEntry(Map.Entry<K, V> eldest) {
        return size() > capacity;
    }
}
```
4. **线程安全**：访问顺序模式下 `get` 也是结构性修改，并发读都不安全；可用 `Collections.synchronizedMap` 包装，生产环境推荐 **Caffeine**（W-TinyLFU，命中率高于 LRU）。

**演进：**

1. **手写双向链表 + HashMap**：面试经典 O(1) 实现。
2. **Guava Cache → Caffeine**：Spring Boot 2 起默认推荐 Caffeine，支持过期、容量、异步加载。
3. **Java 21**：LinkedHashMap 实现 `SequencedMap`，提供 `firstEntry/pollFirstEntry/putLast`。

**面试追问：**

1. **手写 LRU**：不用 LinkedHashMap，如何用 HashMap + 双向链表实现 O(1) get/put？
   - **答**：用 HashMap<K, Node> 做 O(1) 定位，再用带哨兵 head/tail 的双向链表维护访问顺序：get 命中时把节点移到头部，put 时插入头部，超容量时删除尾部节点并从 Map 中移除。双向链表保证任意节点的摘除和插入都是 O(1)。
2. **LRU vs LFU**：扫描型流量为何会污染 LRU？W-TinyLFU 如何解决？
   - **答**：LRU 只看最近一次访问，一次大批量扫描（如全表遍历、爬虫）会把真正的热点数据全部挤出缓存。W-TinyLFU 用 Count-Min Sketch 以极小内存统计访问频率，新数据先进小窗口 LRU，再与主区淘汰候选比较频率决定是否准入，既抗扫描又能适应突发流量，Caffeine 即采用此策略。
3. **并发 LRU**：如何降低锁竞争（分段、读缓冲区异步重放）？
   - **答**：可按 key 哈希做分段锁，每段独立维护 LRU，牺牲全局精确性换并发度；Caffeine 的做法是读操作只写入无锁的条带化环形缓冲，由后台批量异步重放到访问顺序链表，写操作同样经写缓冲排队。这样读路径几乎无竞争，只在合并维护时短暂加锁。
4. **TTL**：如何为 LRU 增加过期时间？
   - **答**：给每个条目记录过期时间戳，get 时惰性检查已过期则删除并视为未命中，同时用后台定时任务或按过期时间排序的结构（优先队列、时间轮）主动清理。生产中直接用 Caffeine 的 `expireAfterWrite`/`expireAfterAccess`，它用分层时间轮实现 O(1) 的过期处理。

**要点：**

1. **双向链表**：LinkedHashMap = HashMap + 双向链表。
2. **accessOrder**：设为 true 即访问顺序。
3. **removeEldestEntry**：重写即可实现容量淘汰。
4. **生产用 Caffeine**：别自己造并发缓存。

---

### 16. TreeMap、Comparable 与 Comparator

**频率：** 中

**题目：** TreeMap 的底层是什么？Comparable 和 Comparator 有什么区别，比较器与 equals 不一致会有什么问题？

**方案：**

1. **底层结构**：TreeMap 是**红黑树**，`get/put/remove` 均为 O(log n)，按 key 有序；实现 `NavigableMap`，支持 `floorKey`、`ceilingEntry`、`headMap/tailMap/subMap` 范围查询。
2. **Comparable vs Comparator**：`Comparable` 是类自身的"自然顺序"（`compareTo`）；`Comparator` 是外部比较策略，可多套并存。
```java
Comparator<User> cmp = Comparator.comparing(User::dept)
        .thenComparing(User::age, Comparator.reverseOrder())
        .thenComparing(User::name, Comparator.nullsLast(Comparator.naturalOrder()));
var map = new TreeMap<User, Integer>(cmp);
```
3. **一致性陷阱**：TreeMap/TreeSet **只用 compare 判断相等**，不调用 equals。若比较器只比较 age，两个不同用户 age 相同会被视为同一个 key 而覆盖。
4. **比较溢出**：`return a - b;` 在大数相减时会整数溢出，应使用 `Integer.compare(a, b)`。
5. **典型应用**：时间窗口/区间查找（`floorEntry`）、一致性哈希环（`ceilingEntry` 找顺时针节点）、排行榜。

**演进：**

1. **Java 8**：Comparator 组合 API（`comparing/thenComparing/reversed/nullsFirst`）。
2. **并发有序 Map**：`ConcurrentSkipListMap` 用跳表提供无锁有序并发访问。
3. **Java 21**：TreeMap 也是 `SequencedMap`，有 `firstEntry/lastEntry`。

**面试追问：**

1. **为什么用红黑树不用 AVL**：插入删除旋转次数更少。
   - **答**：红黑树只保证近似平衡（最长路径不超过最短路径两倍），插入最多 2 次旋转、删除最多 3 次旋转；AVL 严格平衡，删除时可能需要 O(log n) 次旋转。TreeMap 这类插入删除频繁的通用结构更看重修改代价稳定，查找略慢一点可以接受。
2. **一致性哈希**：如何用 TreeMap 实现虚拟节点环？
   - **答**：把每个物理节点按 `node#i` 生成多个虚拟节点，哈希后作为 key 放入 `TreeMap<Long, Node>` 构成环；查找时对请求 key 哈希，用 `ceilingEntry(hash)` 找顺时针第一个节点，为 null 则回绕到 `firstEntry()`。虚拟节点（如每台 100~200 个）让负载更均匀，节点增减只影响相邻区间。
3. **null key**：TreeMap 能否放 null key？
   - **答**：使用自然排序时不能，put null key 会在 `compareTo` 时抛 `NullPointerException`（Java 7+ 连第一个元素都会检查）。只有提供能处理 null 的 Comparator（如 `Comparator.nullsFirst(...)`）才可以存放 null key，value 则可以为 null。
4. **跳表 vs 红黑树**：并发场景为何选跳表？
   - **答**：红黑树插入删除可能触发跨多个节点的旋转和重新着色，很难用 CAS 实现无锁并发，往往需要锁住大范围。跳表的修改是局部的，只需 CAS 调整少量前驱指针，天然适合无锁实现，所以 `ConcurrentSkipListMap` 选择跳表，以略高的内存换取高并发下的有序 Map。

**要点：**

1. **红黑树**：有序、O(log n)、支持范围查询。
2. **compare 决定相等**：比较器需与 equals 一致。
3. **避免相减**：用 `Integer.compare`。
4. **并发有序**：用 ConcurrentSkipListMap。

---

<!-- #endregion -->

<!-- #region Java · 三、并发编程 (17–28) -->

### 17. 线程状态与生命周期

**频率：** 高

**题目：** Java 线程有哪几种状态？它们之间如何转换？`sleep` 和 `wait` 有什么区别？

**方案：**

1. **六种状态**（`Thread.State`）：`NEW`、`RUNNABLE`（含操作系统层面的就绪与运行，也包括阻塞在 socket IO 上）、`BLOCKED`（等待进入 synchronized 监视器）、`WAITING`（无限期等待）、`TIMED_WAITING`（限时等待）、`TERMINATED`。
2. **转换**：`start()` → RUNNABLE；竞争 synchronized 失败 → BLOCKED；`wait()`/`join()`/`LockSupport.park()` → WAITING；`sleep(n)`/`wait(n)`/`parkNanos` → TIMED_WAITING。注意 `ReentrantLock.lock()` 阻塞时是 **WAITING**（基于 park）而非 BLOCKED。
3. **sleep vs wait**：`sleep` 是 Thread 静态方法，**不释放锁**；`wait` 是 Object 方法，必须在 synchronized 内调用（否则 `IllegalMonitorStateException`），**释放监视器**，被 notify 后需重新竞争锁。
```java
synchronized (lock) {
    while (!condition) lock.wait(); // 用 while 防止虚假唤醒
    doWork();
}
```
4. **中断**：`interrupt()` 只是设置标志位；处于 sleep/wait/join 的线程会抛 `InterruptedException` 并**清除**中断标志，捕获后应恢复中断（`Thread.currentThread().interrupt()`）或向上抛。

**演进：**

1. **废弃 stop/suspend**：`Thread.stop()` 会在任意点释放锁导致数据不一致，Java 1.2 起废弃，Java 20 起直接抛异常。
2. **Java 5 LockSupport/Condition**：`park/unpark` 成为 j.u.c 的阻塞原语，Condition 支持多等待队列。
3. **Java 21 虚拟线程**：同样遵循这六种状态，但阻塞时卸载载体线程。

**面试追问：**

1. **jstack 中的状态**：线程卡在 `socketRead0` 为什么显示 RUNNABLE？
   - **答**：Java 线程状态只反映 JVM 视角，阻塞式 socket 读在 native 方法中等待内核 I/O，JVM 并不知道它在等待，因此仍显示为 RUNNABLE。所以 jstack 看到大量 RUNNABLE 在 `socketRead0` 往往意味着下游慢或没设置读超时，应配置 `SO_TIMEOUT`/客户端 readTimeout。
2. **notify vs notifyAll**：什么场景用 notify 会丢失唤醒？
   - **答**：notify 只随机唤醒一个等待线程，当多个线程在同一个监视器上等待不同条件时（如生产者和消费者共用一个锁），可能唤醒了不满足条件的线程，它判断后继续 wait，真正需要的线程永远没被唤醒，导致信号丢失甚至全体挂起。除非所有等待者等价且只需唤醒一个，否则用 notifyAll，或用 Condition 区分队列。
3. **start 两次**：同一 Thread 调用两次 start 会怎样？
   - **答**：第二次调用会抛 `IllegalThreadStateException`，因为 start 会检查 `threadStatus` 必须为 0（NEW），线程一旦启动状态就不可回退。线程对象是一次性的，要重复执行任务应创建新 Thread 或提交给线程池。
4. **run vs start**：直接调用 run 有什么区别？
   - **答**：直接调用 `run()` 只是普通方法调用，在当前线程同步执行，不会创建新线程，也就没有并发。`start()` 才会通过 native 方法让 JVM 创建 OS 线程，并在新线程中回调 `run()`。

**要点：**

1. **六状态**：NEW/RUNNABLE/BLOCKED/WAITING/TIMED_WAITING/TERMINATED。
2. **BLOCKED 只针对 synchronized**：Lock 阻塞是 WAITING。
3. **sleep 不放锁，wait 放锁**。
4. **中断协作**：中断是协作式的，不要吞掉 InterruptedException。

---

### 18. synchronized 原理与锁升级

**频率：** 高

**题目：** synchronized 的底层原理是什么？锁升级过程是怎样的？

**方案：**

1. **字节码层面**：同步代码块编译为 `monitorenter`/`monitorexit`（异常路径还有一个 monitorexit）；同步方法通过方法标志 `ACC_SYNCHRONIZED` 实现。
2. **监视器**：每个对象可关联一个 `ObjectMonitor`（C++），包含 `_owner`、`_recursions`（可重入计数）、`_EntryList`（竞争队列）、`_WaitSet`（wait 的线程）。
3. **对象头 Mark Word**：64 位 JVM 中低 2~3 位为锁标志：`01` 无锁/偏向、`00` 轻量级锁、`10` 重量级锁、`11` GC 标记。
4. **锁升级**：
   - **偏向锁**：Mark Word 记录线程 ID，同一线程再次进入无需 CAS。
   - **轻量级锁**：出现交替竞争，线程在栈帧中建 Lock Record，CAS 把 Mark Word 指向它；失败则自适应自旋。
   - **重量级锁**：自旋失败后膨胀为 ObjectMonitor，线程挂起（涉及内核态切换）。锁一般只升级不降级。
5. **锁优化**：JIT 做**锁消除**（逃逸分析确认对象不逃逸）与**锁粗化**（合并相邻同步块）。

**演进：**

1. **Java 6**：引入偏向锁、轻量级锁、自适应自旋，synchronized 性能接近 ReentrantLock。
2. **Java 15（JEP 374）**：默认禁用并废弃偏向锁（撤销需要安全点，收益在现代应用中不明显），Java 18 起移除。
3. **Java 21+**：引入轻量级锁新实现（`LM_LIGHTWEIGHT`，Java 23 起默认）；Java 24（JEP 491）让虚拟线程在 synchronized 中阻塞时不再 pin 载体线程。

**面试追问：**

1. **锁的是什么**：实例方法锁 this，静态方法锁 Class 对象，二者互不影响。
   - **答**：实例同步方法锁的是 this 对象，静态同步方法锁的是该类的 Class 对象，二者是不同的监视器，所以一个线程执行实例同步方法时，另一个线程仍可执行静态同步方法。这也意味着用实例锁保护静态字段是错误的，无法互斥。
2. **可重入**：子类同步方法调用父类同步方法为何不会死锁？
   - **答**：synchronized 是可重入锁，监视器记录了持有线程和重入计数，同一线程再次获取同一把锁只是计数加一，退出时减一。子类方法和通过 `super` 调用的父类方法锁的都是同一个 this 对象，所以不会死锁。
3. **synchronized vs ReentrantLock**：可中断、超时、公平、多条件队列的差异。
   - **答**：ReentrantLock 支持 `lockInterruptibly` 可响应中断、`tryLock(timeout)` 超时放弃、可选公平锁，以及多个 `Condition` 分别等待，适合需要这些能力的场景。synchronized 语法简单、异常时自动释放、JVM 优化充分且与虚拟线程的配合在 Java 24 起已改善，没有特殊需求时优先使用 synchronized。
4. **hashCode 与偏向锁**：调用 `identityHashCode` 后为何无法偏向？
   - **答**：偏向锁把线程 ID 存在对象头 Mark Word 中，而 identity hashCode 计算后也必须存在 Mark Word 的同一位置，两者空间冲突。所以计算过 identityHashCode 的对象无法再偏向，若在偏向状态下计算会撤销偏向并升级为轻量级/重量级锁；另外偏向锁已在 JDK 15 默认禁用、JDK 18 移除。

**要点：**

1. **monitor**：基于对象监视器，monitorenter/monitorexit。
2. **Mark Word**：锁状态记录在对象头。
3. **升级路径**：无锁 → (偏向) → 轻量级 → 重量级。
4. **偏向锁已移除**：Java 15 默认禁用，18 起移除。

---

### 19. volatile、JMM 与 happens-before

**频率：** 高

**题目：** 什么是 Java 内存模型？volatile 能保证什么，不能保证什么？

**方案：**

1. **JMM 抽象**：每个线程有工作内存（对应寄存器/CPU 缓存），共享变量在主内存。JMM 规定了线程间的**可见性、有序性、原子性**规则，并通过 happens-before 关系向程序员承诺。
2. **volatile 保证**：**可见性**（写立即刷回主存，读从主存读）与**有序性**（禁止指令重排，写前插 StoreStore、写后插 StoreLoad 屏障，x86 上表现为 `lock addl` 前缀）。
3. **volatile 不保证原子性**：`count++` 是读-改-写三步，多线程下仍会丢失更新，需要 `AtomicInteger` 或锁。
4. **happens-before 规则**：程序顺序规则、监视器锁规则（unlock hb 后续 lock）、volatile 规则（写 hb 后续读）、线程启动（start hb 线程内动作）、线程终止（线程动作 hb join 返回）、传递性。
```java
volatile boolean ready; int data;
// 线程 A
data = 42; ready = true;      // volatile 写
// 线程 B
if (ready) assert data == 42; // volatile 读后，data 一定可见（传递性）
```
5. **典型用途**：状态标志位、DCL 单例的实例字段、一写多读的配置引用。

**演进：**

1. **JSR-133（Java 5）**：修复旧内存模型，增强 volatile 语义（禁止与普通变量重排），使 DCL 可用。
2. **Java 9 VarHandle**：提供 plain/opaque/acquire-release/volatile 多级内存序，替代 Unsafe。
3. **伪共享**：Java 8 `@Contended` 填充缓存行（LongAdder、ConcurrentHashMap 的 CounterCell 使用）。

**面试追问：**

1. **DCL 为何要 volatile**：`new` 的三步（分配、初始化、赋值）重排会导致什么？
   - **答**：`new` 可能被重排为先分配内存、再把引用赋给 instance、最后才初始化对象，另一个线程在外层检查看到 instance 非 null 就直接返回，拿到一个字段尚未初始化的半成品对象。volatile 写禁止这种重排，并保证 happens-before，使看到引用的线程也能看到完整初始化的对象。
2. **volatile 与 synchronized**：何时 volatile 就够了？
   - **答**：volatile 只保证可见性和有序性，不保证复合操作的原子性，所以当只有一个线程写、其他线程读，或写入不依赖当前值（如状态标志、开关、发布不可变对象）时就够用。`count++` 这类读改写或多个变量需要保持一致性时，必须用 synchronized、锁或原子类。
3. **long/double 原子性**：64 位非 volatile 的 long 写入在 32 位 JVM 上是否原子？
   - **答**：不保证，JLS 允许对非 volatile 的 long/double 分两次 32 位写入，在 32 位 JVM 上其他线程可能读到高低位来自不同写入的「撕裂值」。声明为 volatile 后读写保证原子；在 64 位 JVM 上实际一般是原子的，但规范不承诺。
4. **MESI 与 volatile**：有缓存一致性协议为何还需要内存屏障（store buffer、invalidate queue）？
   - **答**：MESI 只保证缓存行之间最终一致，但 CPU 为了不阻塞引入了 store buffer（写先暂存不立即广播）和 invalidate queue（失效消息延迟处理），导致写对其他核不可见或读到过期数据，造成可见性和重排序问题。内存屏障强制刷出 store buffer、处理 invalidate queue，volatile 正是通过插入这些屏障（如 x86 上的 `lock` 前缀）来保证语义的。

**要点：**

1. **可见 + 有序**：volatile 保证可见性和有序性。
2. **不保证原子**：复合操作用 Atomic 或锁。
3. **happens-before**：判断并发正确性的唯一依据。
4. **屏障**：volatile 通过内存屏障实现。

---

### 20. CAS、ABA 与原子类

**频率：** 高

**题目：** CAS 是什么？有什么问题？AtomicLong 和 LongAdder 怎么选？

**方案：**

1. **CAS 原理**：Compare-And-Swap，比较内存值与期望值，相等则更新，整体由 CPU 指令（x86 `lock cmpxchg`）保证原子。Java 通过 `Unsafe`/`VarHandle` 暴露，`AtomicInteger.incrementAndGet` 即自旋 CAS。
2. **三大问题**：**ABA**（值从 A 变 B 再变回 A，CAS 无法察觉）；**自旋开销**（高竞争下大量失败重试，CPU 空转）；**只能保证单个变量**原子。
3. **ABA 解决**：加版本号，`AtomicStampedReference`（int 版本戳）或 `AtomicMarkableReference`（boolean 标记）。
```java
var ref = new AtomicStampedReference<>(node, 0);
int[] stamp = new int[1];
Node cur = ref.get(stamp);
ref.compareAndSet(cur, next, stamp[0], stamp[0] + 1);
```
4. **LongAdder**：分散热点——无竞争时更新 `base`，竞争时各线程按 probe 哈希到不同 `Cell`（带 `@Contended` 防伪共享），`sum()` 时累加。高并发计数吞吐可比 AtomicLong 高一个数量级，但 `sum()` 非精确快照。
5. **选择**：需要精确的 CAS 语义（如序号生成、`compareAndSet`）用 AtomicLong；统计计数（QPS、指标）用 LongAdder。

**演进：**

1. **Java 5**：`java.util.concurrent.atomic` 引入原子类。
2. **Java 8**：`LongAdder`、`LongAccumulator`；`AtomicInteger.getAndUpdate/accumulateAndGet` 支持函数式更新。
3. **Java 9 VarHandle**：原子类底层从 Unsafe 迁移到 VarHandle，并支持弱 CAS（`weakCompareAndSet`）。

**面试追问：**

1. **ABA 真实危害**：无锁栈 pop 时 ABA 会导致什么错误？
   - **答**：线程 1 准备把 top 从 A CAS 为 A.next=B，期间被挂起；线程 2 弹出 A、B 并重新压入 A，此时 top 又是 A 但 B 已不在栈中。线程 1 恢复后 CAS 成功把 top 设为已被移除甚至被复用的 B，导致栈结构损坏、节点丢失；可用 `AtomicStampedReference` 加版本号避免。
2. **自旋上限**：CAS 失败过多怎么退避或升级为锁？
   - **答**：可以在失败后做指数退避（`Thread.onSpinWait()` 配合逐次加倍的 park 时间）以减少缓存行争抢，或者设定最大自旋次数，超过后退化为加锁或排队。高竞争计数场景直接改用 `LongAdder` 分散热点，比让 CAS 反复失败更有效。
3. **多变量原子**：如何把多个字段封装成不可变对象用 `AtomicReference` 一次 CAS？
   - **答**：把相关字段封装成不可变对象（如 `record Range(int lo, int hi)`），用 `AtomicReference<Range>` 持有，更新时读出旧对象、计算出新对象，再 `compareAndSet(old, newObj)`，失败则重试。因为对象不可变，一次引用替换就原子地更新了所有字段，并保证不变式。
4. **AtomicIntegerFieldUpdater**：节省内存的场景。
   - **答**：当有大量对象各自需要一个原子字段时，用 `volatile int` 字段配合一个静态共享的 `AtomicIntegerFieldUpdater`，可以避免每个对象额外持有一个 AtomicInteger 实例（约 16 字节对象头加引用）。典型如 Netty 的引用计数、AQS 节点状态等，Java 9+ 也可用 `VarHandle` 达到同样效果。

**要点：**

1. **乐观锁**：CAS 是硬件级原子比较交换。
2. **ABA**：用版本号解决。
3. **高并发计数**：用 LongAdder。
4. **单变量限制**：多变量需封装为不可变对象。

---

### 21. AQS 与 ReentrantLock

**频率：** 高

**题目：** 什么是 AQS？ReentrantLock 是如何基于 AQS 实现的？公平锁和非公平锁的区别？

**方案：**

1. **AQS 核心**：`AbstractQueuedSynchronizer` = 一个 `volatile int state` + 一个 **CLH 变体的双向 FIFO 等待队列**。子类通过重写 `tryAcquire/tryRelease`（独占）或 `tryAcquireShared/tryReleaseShared`（共享）定义 state 语义，排队、阻塞（`LockSupport.park`）、唤醒由 AQS 完成。
2. **ReentrantLock**：state 表示重入次数。`lock()` 时 CAS 把 state 从 0 改为 1 并记录 owner；owner 再次进入 state+1；`unlock()` 减到 0 才释放并唤醒队首后继。
3. **公平 vs 非公平**：非公平锁（默认）`lock` 时先直接 CAS 抢锁，失败再排队；公平锁先检查 `hasQueuedPredecessors()`。非公平吞吐更高（减少唤醒切换），但可能饥饿。
4. **相比 synchronized 的能力**：`lockInterruptibly()`、`tryLock(timeout)`、公平策略、多个 `Condition`。
```java
lock.lock();
try { while (queue.isEmpty()) notEmpty.await(); return queue.poll(); }
finally { lock.unlock(); } // 必须在 finally 中释放
```
5. **AQS 家族**：`CountDownLatch`、`Semaphore`、`ReentrantReadWriteLock`（state 高 16 位读、低 16 位写）、`ThreadPoolExecutor.Worker`。

**演进：**

1. **Java 5**：Doug Lea 设计 AQS，统一同步器框架。
2. **Java 8 StampedLock**：乐观读不加锁，读多写少场景优于读写锁（但不可重入、不支持 Condition）。
3. **Java 14+**：AQS 节点结构重写，简化取消逻辑；对虚拟线程友好（基于 park，不 pin）。

**面试追问：**

1. **为何是双向队列**：取消节点时需要找前驱。
   - **答**：AQS 的 CLH 变体队列用双向链表，是因为节点被取消（超时或中断）时需要把自己从队列中摘除，必须找到前驱并让前驱跳过自己，同时唤醒时需要检查前驱状态。next 指针用于快速唤醒后继，但它可能不可靠，必要时还会从 tail 沿 prev 反向遍历寻找有效后继。
2. **读写锁升级**：持有读锁时能否获取写锁（不能，会死锁）？锁降级怎么做？
   - **答**：不能，`ReentrantReadWriteLock` 不支持锁升级，持有读锁再请求写锁会因为写锁需要等待所有读锁（包括自己）释放而永久阻塞。支持降级：持有写锁时获取读锁，然后释放写锁，这样能保证在释放写锁后自己仍能看到刚写入的数据，且其他写者无法插入。
3. **Condition vs wait/notify**：多条件队列的好处。
   - **答**：一个 Lock 可以创建多个 Condition，每个条件有独立的等待队列，例如有界队列中 `notFull` 和 `notEmpty` 分开，`signal` 只精确唤醒对应类型的线程，避免 notifyAll 的惊群和误唤醒。Condition 还支持 `awaitNanos`、`awaitUninterruptibly` 等更丰富的等待方式。
4. **忘记 unlock**：异常时为何会导致其他线程永久阻塞？
   - **答**：显式锁不像 synchronized 那样在异常时由 JVM 自动释放，如果 `lock()` 后代码抛异常而没执行 `unlock()`，state 永远不为 0，其他线程会一直阻塞在获取锁上。所以必须遵循 `lock(); try { ... } finally { unlock(); }` 模式，且 `lock()` 放在 try 之外。

**要点：**

1. **state + 队列**：AQS 是 j.u.c 同步器的骨架。
2. **重入计数**：state 记录重入次数。
3. **默认非公平**：吞吐优先。
4. **finally 释放**：显式锁必须在 finally 中 unlock。

---

### 22. 线程池参数与拒绝策略

**频率：** 高

**题目：** ThreadPoolExecutor 有哪些核心参数？任务提交后的执行流程是什么？为什么不建议用 Executors 创建线程池？

**方案：**

1. **七个参数**：`corePoolSize`、`maximumPoolSize`、`keepAliveTime`、`unit`、`workQueue`、`threadFactory`、`handler`（拒绝策略）。
2. **提交流程**：线程数 < core → 新建核心线程；否则入队；队列满且线程数 < max → 新建非核心线程；否则执行拒绝策略。注意是**先入队再扩到 max**，与很多人直觉相反。
3. **四种拒绝策略**：`AbortPolicy`（默认，抛 `RejectedExecutionException`）、`CallerRunsPolicy`（调用者线程执行，天然背压）、`DiscardPolicy`（静默丢弃）、`DiscardOldestPolicy`（丢最老的再提交）。
4. **Executors 的坑**：`newFixedThreadPool`/`newSingleThreadExecutor` 使用**无界** `LinkedBlockingQueue`，任务堆积导致 OOM；`newCachedThreadPool` 最大线程数为 `Integer.MAX_VALUE`，可能创建海量线程。
```java
var pool = new ThreadPoolExecutor(8, 16, 60, TimeUnit.SECONDS,
        new ArrayBlockingQueue<>(1000),
        Thread.ofPlatform().name("order-", 0).factory(),
        new ThreadPoolExecutor.CallerRunsPolicy());
```
5. **大小经验值**：CPU 密集 ≈ 核数 + 1；IO 密集 ≈ 核数 × (1 + 等待时间/计算时间)，最终以压测与监控（活跃线程、队列长度、拒绝数）为准，并支持动态调参。

**演进：**

1. **Java 7 ForkJoinPool**：工作窃取，Java 8 `parallelStream`/`CompletableFuture` 默认使用 `commonPool`。
2. **动态线程池**：`setCorePoolSize/setMaximumPoolSize` 运行时调整，配合配置中心（如美团 DynamicTp 思路）。
3. **Java 21 虚拟线程**：IO 密集任务用 `Executors.newVirtualThreadPerTaskExecutor()`，不再需要池化线程，转而用 Semaphore 限制并发。

**面试追问：**

1. **异常被吞**：`submit` 提交的任务抛异常为何看不到？`execute` 呢？
   - **答**：`submit` 把任务包装成 `FutureTask`，异常被捕获并存放在 Future 中，只有调用 `future.get()` 时才以 `ExecutionException` 抛出，不 get 就被静默吞掉。`execute` 中的异常会直接抛出导致工作线程终止，由 `UncaughtExceptionHandler` 处理（默认打印堆栈），线程池再新建线程补充。
2. **核心线程回收**：`allowCoreThreadTimeOut(true)` 的作用。
   - **答**：默认核心线程即使空闲也永远存活，开启 `allowCoreThreadTimeOut(true)` 后核心线程空闲超过 `keepAliveTime` 也会被回收，线程数可降到 0。适合流量低谷明显或很多小线程池并存的场景，以节省线程和内存资源，代价是流量回升时要重新创建线程。
3. **优雅关闭**：`shutdown` vs `shutdownNow`，配合 `awaitTermination`。
   - **答**：`shutdown` 停止接收新任务但会执行完已提交和队列中的任务；`shutdownNow` 尝试中断正在执行的任务并返回队列中未执行的任务列表。优雅关闭的标准写法是先 `shutdown()`，再 `awaitTermination(timeout)` 等待，超时后调用 `shutdownNow()` 并再等待一次，处理好中断。
4. **Tomcat 线程池**：为何改造为"先扩线程再入队"？
   - **答**：JDK 线程池的策略是核心线程满后先入队，队列满了才扩到最大线程数，这适合 CPU 密集任务，但对于 I/O 密集的 Web 请求，会让请求在队列里排队而还有大量可用线程空着。Tomcat 自定义了 `TaskQueue`，在线程数未达 max 时让 `offer` 返回 false，迫使线程池先创建新线程，从而降低请求延迟。

**要点：**

1. **流程**：core → 队列 → max → 拒绝。
2. **有界队列**：禁止无界队列，手动创建线程池。
3. **命名线程**：自定义 ThreadFactory 便于排查。
4. **背压**：CallerRunsPolicy 提供简单背压。

---

### 23. ThreadLocal 原理与内存泄漏

**频率：** 高

**题目：** ThreadLocal 的原理是什么？为什么会内存泄漏？在线程池中使用要注意什么？

**方案：**

1. **数据结构**：每个 `Thread` 持有一个 `ThreadLocalMap threadLocals`，key 是 ThreadLocal 对象（**弱引用**），value 是**强引用**的值；ThreadLocalMap 使用开放寻址（线性探测）、斐波那契散列（`0x61c88647`）。
2. **泄漏原因**：ThreadLocal 外部强引用消失后，key 被 GC 回收为 null，但 value 仍被 `Thread → ThreadLocalMap → Entry → value` 强引用。线程池中线程长期存活，value 无法释放。`get/set/remove` 时会顺带清理部分 stale entry，但不保证。
3. **线程池串数据**：线程复用导致上一个请求设置的值（如用户上下文）被下一个请求读到，比泄漏更危险。
```java
private static final ThreadLocal<UserCtx> CTX = new ThreadLocal<>();
try {
    CTX.set(ctx);
    handle();
} finally {
    CTX.remove(); // 必须清理
}
```
4. **父子线程传递**：`InheritableThreadLocal` 只在创建子线程时复制，线程池场景无效，需要阿里 `TransmittableThreadLocal` 或在提交任务时手动捕获/还原。

**演进：**

1. **弱引用 key**：设计上用弱引用降低泄漏程度，但不能根除。
2. **Java 21 虚拟线程**：支持 ThreadLocal，但百万虚拟线程各自持有副本会占用大量内存，不建议用于缓存大对象。
3. **ScopedValue（Java 21 预览，Java 25 正式）**：不可变、有作用域边界、自动释放，并能高效继承给 StructuredTaskScope 的子任务，是 ThreadLocal 的替代方案。

**面试追问：**

1. **为何 key 用弱引用而 value 不用**：value 若是弱引用会被提前回收导致 get 为 null。
   - **答**：key 是 ThreadLocal 对象本身，外部通常还有强引用（如 static 字段），弱引用只是为了在 ThreadLocal 不再被使用时让 Entry 的 key 能被回收。value 只被 Entry 引用，若设为弱引用，在下次 GC 时就可能被回收，导致仍在使用的 ThreadLocal `get` 返回 null，这显然不可接受，代价是需要手动 `remove` 防止 value 泄漏。
2. **static ThreadLocal**：为何推荐声明为 static final？
   - **答**：声明为 `static final` 让整个类只有一个 ThreadLocal 实例作为 key，避免每个对象创建一个 ThreadLocal 导致每个线程的 ThreadLocalMap 中堆积大量条目。static 强引用也保证 key 不会被提前回收，但也意味着 key 永不为 null，所以线程池中必须在 finally 中 `remove()`。
3. **哈希冲突**：ThreadLocalMap 为何用线性探测而非链表？
   - **答**：ThreadLocalMap 条目通常很少，开放地址法的数组结构更紧凑、缓存友好，没有链表节点开销；配合黄金分割数 `0x61c88647` 递增的 hash，元素分布非常均匀，冲突很少。线性探测也便于在探测过程中顺带清理 key 为 null 的过期条目。
4. **MDC 日志**：SLF4J MDC 在异步线程中丢失 traceId 怎么解决？
   - **答**：MDC 基于 ThreadLocal，切换到线程池线程后上下文自然丢失。解决方法是在提交任务时用 `MDC.getCopyOfContextMap()` 捕获，在任务执行前 `setContextMap`、finally 中 `clear`；Spring 中可给 `ThreadPoolTaskExecutor` 配置 `TaskDecorator`，或使用 Micrometer Tracing 的 context propagation 自动传递。

**要点：**

1. **数据在线程上**：ThreadLocal 只是 key，值存在 Thread 的 map 中。
2. **弱 key 强 value**：线程长存时 value 泄漏。
3. **finally remove**：用完必须 remove，防泄漏和串数据。
4. **新替代**：虚拟线程时代优先 ScopedValue。

---

### 24. CompletableFuture 异步编排

**频率：** 高

**题目：** CompletableFuture 解决了 Future 的什么问题？如何编排多个异步任务、处理异常？

**方案：**

1. **Future 的不足**：`get()` 只能阻塞等待，无法回调、无法组合、无法手动完成。CompletableFuture 实现了 `CompletionStage`，支持链式非阻塞编排。
2. **常用 API**：`supplyAsync/runAsync` 发起；`thenApply`（转换）、`thenCompose`（扁平化串联另一个异步）、`thenCombine`（合并两个）；`allOf/anyOf` 汇聚。
3. **异常处理**：`exceptionally`（只处理异常）、`handle`（同时拿结果和异常）、`whenComplete`（旁路观察，不改变结果）。异常在链中被包装为 `CompletionException`。
```java
var user  = CompletableFuture.supplyAsync(() -> userSvc.get(id), ioPool);
var order = CompletableFuture.supplyAsync(() -> orderSvc.list(id), ioPool);
UserView view = user.thenCombine(order, UserView::new)
        .orTimeout(2, TimeUnit.SECONDS)
        .exceptionally(ex -> UserView.fallback(id))
        .join();
```
4. **线程池陷阱**：不传 executor 时用 `ForkJoinPool.commonPool()`（并行度 = 核数 - 1），IO 阻塞任务会把它占满、影响 parallelStream 等其他用户。**IO 任务务必传自定义线程池**。
5. **非 Async 回调在哪执行**：`thenApply` 在完成前一阶段的线程执行；若注册时已完成，则在调用线程执行。

**演进：**

1. **Java 8**：引入 CompletableFuture。
2. **Java 9**：`orTimeout`、`completeOnTimeout`、`delayedExecutor`、`failedFuture`。
3. **Java 21 虚拟线程 + 结构化并发**：可以写同步风格的阻塞代码，用 `StructuredTaskScope` 实现并发子任务的统一取消与异常传播，减少回调链。

**面试追问：**

1. **thenApply vs thenCompose**：类比 map 与 flatMap。
   - **答**：`thenApply` 接收返回普通值的函数，把 `CF<T>` 映射为 `CF<U>`；`thenCompose` 接收返回 `CompletableFuture` 的函数并将其展平，避免得到 `CF<CF<U>>`。所以当下一步本身是异步调用（如再发一次远程请求）时用 thenCompose，就像 Stream 中嵌套结构要用 flatMap。
2. **allOf 拿结果**：allOf 返回 `CompletableFuture<Void>`，如何收集所有结果？
   - **答**：allOf 只表示全部完成，结果需要从原始 futures 中取：`CompletableFuture.allOf(fs).thenApply(v -> fs.stream().map(CompletableFuture::join).toList())`。由于此时所有 future 都已完成，`join` 不会阻塞；注意任一失败时 allOf 也会异常完成，需要配合 `exceptionally`/`handle` 处理。
3. **取消传播**：`cancel(true)` 能中断正在执行的任务吗？
   - **答**：不能，CompletableFuture 的 `cancel(true)` 中 `mayInterruptIfRunning` 参数被忽略，它只是用 `CancellationException` 让 future 异常完成，正在运行的任务不会被中断。并且取消不会向上游源 future 传播，只影响依赖它的下游阶段；需要真正中断时应自己持有 Future/线程并检查取消标志。
4. **上下文丢失**：traceId/ThreadLocal 在异步链中如何传递？
   - **答**：异步阶段可能在任意线程池线程上执行，ThreadLocal 不会自动跟随。可以传入自定义 Executor 并用装饰器在提交时捕获上下文、执行时恢复、结束后清理（如 `ContextExecutorService` 或 Spring 的 `TaskDecorator`），或使用 Micrometer Context Propagation 库，在 Java 21+ 也可以考虑 `ScopedValue`。

**要点：**

1. **可组合**：thenApply/thenCompose/thenCombine/allOf。
2. **异常**：exceptionally/handle，注意 CompletionException 包装。
3. **指定线程池**：IO 任务不要用 commonPool。
4. **超时**：Java 9 `orTimeout` 兜底。

---

### 25. 虚拟线程（Java 21）

**频率：** 高

**题目：** 什么是虚拟线程？它和平台线程有什么区别？适用于什么场景，有哪些坑？

**方案：**

1. **本质**：虚拟线程是 JVM 管理的用户态线程（JEP 444，Java 21 正式），**M:N 调度**到少量载体线程（carrier，默认是一个 ForkJoinPool，并行度 = CPU 核数）上。栈以堆上的分段对象保存，初始仅几百字节，可轻松创建**百万级**。
2. **阻塞即卸载**：虚拟线程执行阻塞 IO、`sleep`、`LockSupport.park` 时，JDK 把它的栈帧拷贝到堆并**卸载（unmount）**，载体线程去执行别的虚拟线程；IO 就绪后再挂载继续。
```java
try (var exec = Executors.newVirtualThreadPerTaskExecutor()) {
    IntStream.range(0, 100_000).forEach(i ->
        exec.submit(() -> { Thread.sleep(Duration.ofSeconds(1)); return i; }));
} // 10 万个任务约 1 秒完成
```
3. **适用场景**：IO 密集、thread-per-request 风格的服务（HTTP、JDBC、RPC 调用），可以用同步代码获得接近响应式的吞吐。Spring Boot 3.2+ 配置 `spring.threads.virtual.enabled=true` 即可。
4. **坑**：**pinning**——在 `synchronized` 块内或 native 帧中阻塞时无法卸载，会占住载体线程（Java 21 可用 `-Djdk.tracePinnedThreads=full` 诊断）；**不要池化**虚拟线程；用 Semaphore 而非线程池大小限制对下游的并发；大量 ThreadLocal 会耗内存；CPU 密集任务没有收益。

**演进：**

1. **Project Loom**：Java 19/20 预览，Java 21 正式发布。
2. **Java 24（JEP 491）**：synchronized 不再导致 pinning，可放心在同步块中阻塞。
3. **结构化并发与 ScopedValue**：配套 API，Java 21 起预览并持续迭代，ScopedValue 在 Java 25 转正。

**面试追问：**

1. **与 Go goroutine 的异同**：都是 M:N，但 Java 虚拟线程不可抢占（只在阻塞点切换）。
   - **答**：二者都是 M:N 调度把大量用户态线程映射到少量载体/OS 线程上，但 Go 自 1.14 起支持基于信号的异步抢占，而 Java 虚拟线程只在阻塞操作（I/O、锁、`park`、sleep）时让出载体线程。所以虚拟线程中长时间纯 CPU 计算会一直占用载体线程，它适合 I/O 密集而不是 CPU 密集任务。
2. **连接池瓶颈**：10 万虚拟线程访问只有 20 个连接的数据库会怎样？
   - **答**：瓶颈转移到连接池：只有 20 个线程能拿到连接，其余大量虚拟线程阻塞在获取连接上（虚拟线程阻塞很便宜），但会造成获取连接超时、请求堆积和延迟飙升，数据库也不会因此更快。虚拟线程只解决线程数限制，下游资源仍需用 Semaphore 限流、合理设置池大小和超时来保护。
3. **响应式还有必要吗**：WebFlux 与虚拟线程的取舍（背压、流式处理）。
   - **答**：对大多数请求-响应式的 I/O 密集服务，虚拟线程以同步阻塞代码获得接近响应式的吞吐，代码更易写、易调试，因此不再需要为扩展性引入 WebFlux。但响应式在背压控制、流式处理（SSE、WebSocket、无限流）和复杂异步编排上仍有优势，已经构建在 Reactor 生态上的系统也没必要迁移。
4. **监控**：如何用 JFR 事件 `jdk.VirtualThreadPinned` 排查？
   - **答**：当虚拟线程在 pinned 状态（Java 21 中如在 synchronized 块内或 native 帧中）阻塞时，JFR 会记录 `jdk.VirtualThreadPinned` 事件（默认阈值 20ms）并带堆栈。用 `jcmd <pid> JFR.start` 或 `-XX:StartFlightRecording` 录制后在 JMC 中查看堆栈定位代码，把 synchronized 改为 ReentrantLock 或升级到 Java 24+（JEP 491 已消除 synchronized 导致的 pinning）。

**要点：**

1. **轻量**：百万级并发，阻塞时卸载载体线程。
2. **IO 密集受益**：CPU 密集无收益。
3. **不要池化**：一任务一虚拟线程，用 Semaphore 限流。
4. **注意 pinning**：Java 21–23 避免在 synchronized 中阻塞。

---

### 26. 死锁的产生与排查

**频率：** 高

**题目：** Java 死锁产生的条件是什么？线上出现死锁如何定位和避免？

**方案：**

1. **四个必要条件**：互斥、占有且等待、不可抢占、循环等待。破坏任意一个即可避免。
2. **典型代码**：两个线程以相反顺序获取两把锁。
```java
// 线程1: synchronized(a){ synchronized(b){...} }
// 线程2: synchronized(b){ synchronized(a){...} }
// 修复：按全局顺序加锁，如按 id 排序
Object first = a.id < b.id ? a : b, second = first == a ? b : a;
synchronized (first) { synchronized (second) { transfer(); } }
```
3. **定位**：`jstack <pid>` 末尾会输出 `Found one Java-level deadlock`，列出各线程持有和等待的锁；也可用 `jcmd <pid> Thread.print`、JConsole/VisualVM 的"检测死锁"、或代码中 `ThreadMXBean.findDeadlockedThreads()` 定时巡检。
4. **避免手段**：固定加锁顺序；用 `tryLock(timeout)` 超时放弃并回退；缩小锁范围、避免在持锁时调用外部方法（开放调用）；用并发容器/无锁结构替代显式锁。
5. **相关问题**：线程池饥饿死锁（池中任务提交子任务并等待其结果，而池已满）也很常见，jstack 不会报告为 deadlock，表现为所有线程 WAITING 在 `Future.get`。

**演进：**

1. **synchronized 时代**：死锁一旦发生只能重启。
2. **Java 5 Lock**：`tryLock`/`lockInterruptibly` 提供可恢复手段；jstack 也能检测 `ReentrantLock` 死锁（ownable synchronizers）。
3. **虚拟线程**：`jcmd <pid> Thread.dump_to_file -format=json` 导出包含虚拟线程的线程转储。

**面试追问：**

1. **数据库死锁 vs JVM 死锁**：数据库会自动检测并回滚一方，JVM 不会。
   - **答**：数据库维护锁等待图，会自动检测死锁环并选择代价小的事务回滚（如 InnoDB 报 1213 错误），业务只需重试。JVM 不会自动解除死锁，涉及的线程会永久阻塞直到重启，只能通过 jstack 或 `ThreadMXBean.findDeadlockedThreads()` 发现，所以要靠固定加锁顺序、`tryLock` 超时等手段预防。
2. **活锁**：双方都在不断 tryLock 重试却无进展，如何加随机退避？
   - **答**：活锁是线程都没阻塞却因为同步地「获取失败-释放-重试」而反复冲突，永远无法推进。解决方法是 `tryLock` 失败后释放已持有的锁，然后 sleep 一个随机时间（如 `ThreadLocalRandom.current().nextLong(10, 50)` 毫秒，可指数递增）再重试，打破双方的同步节奏。
3. **CPU 100% 排查**：`top -Hp` 找线程 → 转 16 进制 → jstack 中搜 nid。
   - **答**：先用 `top` 找到 CPU 高的 Java 进程，`top -Hp <pid>` 找到最耗 CPU 的线程 ID，`printf '%x'` 转成十六进制，再在 `jstack <pid>` 输出中搜索 `nid=0x...` 定位该线程的堆栈。通常多抓几次对比确认，常见原因是死循环、频繁 GC（GC 线程）、正则回溯或自旋；也可直接用 Arthas `thread -n 3`。
4. **饥饿死锁**：为何父子任务不能共用同一个有界线程池？
   - **答**：如果父任务在有界线程池中提交子任务并阻塞等待其结果，当所有线程都被父任务占满时，子任务只能在队列中排队无线程执行，父任务又在等子任务，形成线程饥饿死锁。应让父子任务使用不同的线程池，或改为非阻塞组合（`thenCompose`），或使用支持工作窃取的 ForkJoinPool。

**要点：**

1. **四条件**：破坏循环等待最常用（固定顺序）。
2. **jstack**：直接报告 Java-level deadlock。
3. **tryLock 超时**：可恢复的加锁方式。
4. **线程池饥饿**：父子任务用不同线程池。

---

### 27. CountDownLatch、CyclicBarrier 与 Semaphore

**频率：** 中

**题目：** CountDownLatch、CyclicBarrier、Semaphore 分别用于什么场景？它们有什么区别？

**方案：**

1. **CountDownLatch**：一个或多个线程等待其他 N 个任务完成。基于 AQS 共享模式，state 初始为 N，`countDown()` 减一，`await()` 等待 state 为 0。**一次性**，不能重置。
2. **CyclicBarrier**：N 个线程互相等待到达屏障点后一起继续，可选 barrierAction 在最后一个到达的线程中执行。**可循环复用**，基于 ReentrantLock + Condition 实现；有线程中断或超时会使屏障 broken。
3. **Semaphore**：控制同时访问资源的许可数量，用于限流、连接数控制。`acquire()` 获取许可，`release()` 归还；支持公平模式。
```java
var latch = new CountDownLatch(3);
for (var task : tasks) pool.execute(() -> { try { task.run(); } finally { latch.countDown(); } });
latch.await(5, TimeUnit.SECONDS);

var permits = new Semaphore(20);       // 最多 20 个并发调用下游
permits.acquire(); try { callDownstream(); } finally { permits.release(); }
```
4. **区别总结**：Latch 是"等别人"（计数到 0），Barrier 是"等彼此"（凑齐一起走），Semaphore 是"限数量"。countDown 一定要放 finally，否则异常时永远等不到 0。

**演进：**

1. **Java 5**：三者随 j.u.c 引入。
2. **Java 7 Phaser**：支持动态注册/注销参与者、多阶段的更灵活屏障。
3. **虚拟线程时代**：Semaphore 成为限制并发的首选（取代固定线程池大小）。

**面试追问：**

1. **Semaphore 的 release 不校验持有者**：多 release 会导致许可变多，如何防范？
   - **答**：Semaphore 的 `release` 不检查调用者是否获取过许可，多调用一次就会让许可数永久增加，限流失效。应保证 release 只在 acquire 成功后的 finally 中调用一次，例如用 `if (sem.tryAcquire()) { try {...} finally { sem.release(); } }`，或封装成 try-with-resources 的许可对象防止重复释放。
2. **CompletableFuture.allOf 替代 Latch**：哪种更好？
   - **答**：在等待一组异步任务都完成的场景下，`CompletableFuture.allOf` 通常更好：它非阻塞、能组合后续处理、自带结果收集和异常传播，而 CountDownLatch 需要手动 countDown（异常时容易忘）且阻塞等待。Latch 更适合非任务型的场景，比如等待多个服务初始化或作为启动闸门让多线程同时开始。
3. **CyclicBarrier broken**：一个线程超时后其他线程会怎样？
   - **答**：一个线程等待超时或被中断后，屏障会进入 broken 状态，该线程抛 `TimeoutException`，其他正在等待或之后到达 `await` 的线程都会立即抛 `BrokenBarrierException`。必须调用 `reset()` 才能重新使用屏障，这种「全有或全无」设计避免了其他线程无限期等待。
4. **分布式场景**：单机 Semaphore 无法限制集群并发，怎么办？
   - **答**：单机 Semaphore 只能限制本 JVM 内的并发，集群级限制需要借助共享存储，例如用 Redis 实现分布式信号量（Redisson `RSemaphore`/`RPermitExpirableSemaphore`，带过期防止持有者宕机导致许可泄漏）或 Redis + Lua 令牌桶限流。也可以在网关层（Sentinel、Envoy、API Gateway）统一限流，或按实例数把总配额拆分给每个节点做近似控制。

**要点：**

1. **Latch 一次性**：等 N 个任务完成。
2. **Barrier 可复用**：N 个线程互相等待。
3. **Semaphore 限流**：控制并发许可数。
4. **finally**：countDown/release 必须放 finally。

---

### 28. 线程创建方式与 Callable/Future

**频率：** 中

**题目：** Java 创建线程有哪些方式？Runnable 和 Callable 有什么区别？

**方案：**

1. **本质只有一种**：真正创建线程的只有 `new Thread(...).start()`（或通过 Thread.Builder），其余方式都是提供任务：继承 Thread 重写 run、实现 Runnable、实现 Callable 配合 `FutureTask`、交给线程池。
2. **Runnable vs Callable**：`Runnable.run()` 无返回值、不能抛 checked 异常；`Callable.call()` 有返回值、可抛异常，通过 `Future.get()` 获取结果，异常被包装为 `ExecutionException`。
3. **FutureTask**：同时实现 Runnable 和 Future，可直接交给 Thread 执行；内部用 state 状态机 + 等待链表实现 get 阻塞。
```java
Callable<Integer> task = () -> compute();
Future<Integer> f = pool.submit(task);
try { Integer r = f.get(1, TimeUnit.SECONDS); }
catch (TimeoutException e) { f.cancel(true); }
catch (ExecutionException e) { log.error("task failed", e.getCause()); }
```
4. **Java 21 Thread.Builder**：
```java
Thread t = Thread.ofPlatform().name("worker-", 0).daemon(true).start(runnable);
Thread v = Thread.ofVirtual().start(runnable);
```
5. **实践建议**：业务代码不直接 new Thread，使用受管理的线程池或虚拟线程执行器；继承 Thread 的方式耦合任务与执行机制，不推荐。

**演进：**

1. **Java 1.0**：Thread + Runnable。
2. **Java 5**：Callable、Future、ExecutorService。
3. **Java 21**：Thread.Builder、虚拟线程；`ExecutorService` 实现 `AutoCloseable`，可用 try-with-resources 等待任务结束。

**面试追问：**

1. **守护线程**：daemon 线程在 JVM 退出时会怎样？finally 会执行吗？
   - **答**：当所有非守护线程结束时，JVM 直接退出，守护线程被立即终止，其 finally 块不会执行，也不会有机会完成清理。所以守护线程不能用于需要可靠收尾的工作（如写文件、提交事务），这类清理应放到 shutdown hook 或使用非守护线程并显式关闭。
2. **Future.cancel(true)**：只是发送中断，任务不响应中断怎么办？
   - **答**：中断只是设置标志位，如果任务既不检查 `Thread.interrupted()` 也不调用响应中断的阻塞方法（如 `sleep`、`wait`、`BlockingQueue.take`），它会一直运行到结束，cancel 只是让 Future 标记为已取消。任务应在循环中检查中断标志、正确处理 `InterruptedException`（恢复中断状态），对不可中断的 I/O 则通过关闭底层 socket/channel 来终止。
3. **线程优先级**：`setPriority` 在 Linux 上是否生效？
   - **答**：在 Linux 上默认基本无效，因为 HotSpot 默认的 `ThreadPriorityPolicy=0` 不会把 Java 优先级映射到 OS 的 nice 值，所有线程使用相同的调度优先级。即使开启映射也通常需要 root 权限，所以不能依赖线程优先级保证正确性或调度顺序。
4. **线程数上限**：一台机器能创建多少平台线程，受什么限制（栈大小 `-Xss`、`ulimit`、内存）？
   - **答**：通常是几千到几万个，没有固定数字，受多种因素限制：每个线程栈预留 `-Xss`（默认 1MB）虚拟内存、可用物理内存和容器内存限制、`ulimit -u` 最大进程数、内核 `threads-max` 与 `pid_max`、cgroup 的 `pids.max`。超出时报 `OutOfMemoryError: unable to create native thread`，这也是需要线程池或虚拟线程的原因。

**要点：**

1. **只有一种启动方式**：Thread.start。
2. **Callable**：有返回值、可抛异常。
3. **ExecutionException**：取 `getCause()` 拿真实异常。
4. **不要裸 new Thread**：用线程池或虚拟线程执行器。

---

<!-- #endregion -->

<!-- #region Java · 四、JVM (29–36) -->

### 29. JVM 运行时内存区域

**频率：** 高

**题目：** JVM 运行时内存分为哪些区域？哪些是线程私有的？各自可能抛出什么异常？

**方案：**

1. **线程私有**：**程序计数器**（当前字节码行号，唯一不会 OOM 的区域）；**虚拟机栈**（每个方法一个栈帧：局部变量表、操作数栈、动态链接、返回地址，`-Xss` 默认 1MB，过深递归抛 `StackOverflowError`）；**本地方法栈**（HotSpot 与虚拟机栈合一）。
2. **线程共享——堆**：存放对象实例与数组，GC 主战场；分代收集器下分为新生代（Eden + 2 个 Survivor，默认 8:1:1）和老年代。`-Xms/-Xmx` 控制大小，耗尽抛 `OutOfMemoryError: Java heap space`。
3. **线程共享——方法区**：存类元数据、常量、静态变量、JIT 代码等。Java 8 起由**元空间（Metaspace）**实现，使用本地内存，默认无上限，通过 `-XX:MaxMetaspaceSize` 限制，耗尽抛 `OOM: Metaspace`。
4. **直接内存**：不属于运行时数据区，NIO `ByteBuffer.allocateDirect` 与 Netty 使用，受 `-XX:MaxDirectMemorySize` 限制，抛 `OOM: Direct buffer memory`。
```text
-Xms4g -Xmx4g -Xss512k -XX:MaxMetaspaceSize=256m -XX:MaxDirectMemorySize=1g
```
5. **注意**：Java 7 起字符串常量池与静态变量已移到堆中；容器中 JVM 总内存 = 堆 + 元空间 + 线程栈 × 线程数 + 直接内存 + Code Cache + GC 结构，配置时要预留余量。

**演进：**

1. **Java 7**：字符串常量池、静态变量从永久代移到堆。
2. **Java 8**：移除永久代（PermGen），引入 Metaspace，消除 `PermGen space` OOM 频发问题。
3. **容器感知（Java 10 / 8u191）**：`-XX:+UseContainerSupport` 默认开启，用 `-XX:MaxRAMPercentage=75` 按容器内存比例设置堆。

**面试追问：**

1. **栈上分配**：对象一定分配在堆上吗？（逃逸分析 + 标量替换）
   - **答**：不一定，C2 JIT 会做逃逸分析，若对象不逃逸出方法，就可以进行标量替换，把对象拆成若干局部变量放在栈/寄存器上，根本不在堆上分配；HotSpot 并没有真正的「栈上分配整个对象」，主要靠标量替换。前提是方法足够热被 JIT 编译且能充分内联，解释执行时对象仍在堆上分配。
2. **容器 OOMKilled**：堆没满为何容器被 Kill（非堆内存超限）？
   - **答**：容器内存限制针对整个进程 RSS，而 JVM 除了堆还有 Metaspace、线程栈、Code Cache、GC 自身数据结构、Direct Buffer、JNI/glibc malloc 等非堆内存，总和超出 cgroup 限制就会被内核 OOM Killer 杀掉，而 JVM 本身不会报 OOM。应使用 `-XX:MaxRAMPercentage`（如 75%）给非堆留出余量，并限制 `MaxDirectMemorySize`、`MaxMetaspaceSize` 等。
3. **NMT**：如何用 `-XX:NativeMemoryTracking=summary` + `jcmd VM.native_memory` 分析本地内存？
   - **答**：启动时加 `-XX:NativeMemoryTracking=summary`（或 detail，约 5%~10% 开销），运行中用 `jcmd <pid> VM.native_memory summary` 查看各区域（Java Heap、Class、Thread、Code、GC、Internal 等）的 reserved/committed。先 `jcmd <pid> VM.native_memory baseline` 再隔一段时间 `summary.diff` 可看出哪个区域在增长；注意 NMT 不跟踪第三方 native 库的 malloc，那需要 jemalloc/pmap 等工具。
4. **TLAB**：对象分配时如何避免多线程竞争？
   - **答**：TLAB 是 JVM 在 Eden 中为每个线程预先划出的私有分配缓冲区，线程在自己的 TLAB 中通过指针碰撞分配对象，无需同步。只有 TLAB 用尽需要申请新块或分配大对象时，才在共享 Eden 上用 CAS 分配，从而大大减少线程间竞争。

**要点：**

1. **私有三块**：PC、虚拟机栈、本地方法栈。
2. **共享两块**：堆、方法区（元空间）。
3. **Java 8 元空间**：使用本地内存，应设置上限。
4. **容器**：用 MaxRAMPercentage，预留非堆内存。

---

### 30. 类加载机制与双亲委派

**频率：** 高

**题目：** 类加载过程分为哪几个阶段？什么是双亲委派模型？哪些场景会打破它？

**方案：**

1. **生命周期**：加载 → **链接**（验证、准备、解析）→ 初始化 → 使用 → 卸载。**准备**阶段为静态变量分配内存并赋零值（`static int a = 5` 此时为 0，常量除外）；**初始化**阶段执行 `<clinit>`（静态赋值与静态块），JVM 保证其线程安全且只执行一次。
2. **触发初始化**：`new`、访问非常量静态字段、调用静态方法、反射 `Class.forName`、初始化子类时先初始化父类、main 类。`ClassLoader.loadClass` 只加载不初始化。
3. **加载器层级**：Bootstrap（`java.base` 等核心模块）→ Platform（Java 9 前为 Extension）→ Application（classpath）→ 自定义。
4. **双亲委派**：加载请求先委托父加载器，父加载器无法加载才自己加载。好处是**避免重复加载**并**保护核心类**（自己写 `java.lang.String` 不会生效）。
```java
protected Class<?> loadClass(String name, boolean resolve) {
    Class<?> c = findLoadedClass(name);
    if (c == null) { try { c = parent.loadClass(name); } catch (ClassNotFoundException ignored) {} }
    if (c == null) c = findClass(name); // 父加载器找不到才自己找
    return c;
}
```
5. **打破双亲委派**：**SPI/JDBC**（核心库需加载应用实现，用线程上下文类加载器 TCCL）；**Tomcat**（每个 Web 应用独立 WebappClassLoader，优先自己加载以隔离不同版本依赖）；**OSGi/热部署**（网状委派）。

**演进：**

1. **Java 1.2**：确立双亲委派模型。
2. **Java 9 模块化**：Extension 改为 Platform ClassLoader，按模块归属委派。
3. **Spring Boot fat jar**：自定义 `LaunchedURLClassLoader` 加载 `BOOT-INF/lib` 中嵌套 jar。

**面试追问：**

1. **同一个类被两个加载器加载**：类型相等吗？为何会出现 `ClassCastException: A cannot be cast to A`？
   - **答**：不相等，JVM 中类的唯一性由「类全名 + 定义它的类加载器」共同确定，两个加载器加载的同名类是两个不同的类型。所以把一个加载器创建的 A 实例强转为另一个加载器的 A 会抛 `ClassCastException: A cannot be cast to A`，常见于热部署、OSGi、Spring Boot DevTools 的 restart 类加载器场景。
2. **类卸载条件**：实例全部回收、ClassLoader 被回收、Class 对象无引用。
   - **答**：类只能随其类加载器一起被卸载，需要同时满足该类所有实例已被回收、加载它的 ClassLoader 已被回收、该类的 Class 对象没有被任何地方引用。所以由 Bootstrap/Platform/App 加载器加载的类基本不会卸载，只有自定义加载器（如热部署、动态生成类）加载的类才可能卸载，泄漏常因某个残留引用钉住了整个 ClassLoader。
3. **NoClassDefFoundError vs ClassNotFoundException**：分别在什么时候出现？
   - **答**：`ClassNotFoundException` 是受检异常，在通过字符串动态加载类（`Class.forName`、`loadClass`）时找不到类抛出；`NoClassDefFoundError` 是 Error，编译时存在的类在运行时 JVM 链接或初始化时找不到（如依赖缺失或版本冲突）。另一个常见原因是该类之前静态初始化失败，再次使用时就会抛 `NoClassDefFoundError`。
4. **静态块异常**：`<clinit>` 抛异常后再次访问该类会怎样？
   - **答**：首次 `<clinit>` 抛出异常时会被包装为 `ExceptionInInitializerError` 抛出，类被标记为初始化失败的错误状态。之后任何访问该类的操作都会直接抛 `NoClassDefFoundError: Could not initialize class X`，类不会重新初始化，只能修复后重启，所以排查时要找第一次出现的 `ExceptionInInitializerError` 根因。

**要点：**

1. **五阶段**：加载、验证、准备、解析、初始化。
2. **委派优先父**：保证核心类安全与唯一。
3. **TCCL**：SPI 打破双亲委派的典型方式。
4. **类唯一性**：类由"类名 + 加载器"共同确定。

---

### 31. 垃圾判定与 GC 算法

**频率：** 高

**题目：** JVM 如何判断对象可以回收？常见的垃圾回收算法有哪些？为什么要分代？

**方案：**

1. **可达性分析**：从 **GC Roots** 出发遍历引用链，不可达即可回收。GC Roots 包括：栈帧中的局部变量、静态变量、常量、JNI 引用、被 synchronized 持有的对象、活跃线程等。Java 不用引用计数（无法处理循环引用）。
2. **三种基础算法**：**标记-清除**（简单但产生碎片）；**复制**（无碎片、分配快，但浪费一半空间，适合存活率低的新生代）；**标记-整理**（无碎片，移动对象成本高，适合老年代）。
3. **分代假说**：绝大多数对象朝生夕死；熬过多次 GC 的对象难以消亡。因此新生代用复制算法（Eden:S0:S1 = 8:1:1，仅浪费 10%），老年代用标记-清除/整理。
4. **晋升规则**：对象在 Survivor 每熬过一次 Minor GC 年龄 +1，达到 `-XX:MaxTenuringThreshold`（默认 15）进入老年代；大对象直接进老年代；Survivor 中同龄对象超过一半时动态晋升；Survivor 放不下时分配担保。
5. **四种引用**：强引用（不回收）、软引用（内存不足时回收，适合缓存）、弱引用（下次 GC 即回收，`WeakHashMap`、ThreadLocal key）、虚引用（跟踪回收，`Cleaner` 释放堆外内存）。

**演进：**

1. **Serial → Parallel → CMS**：从单线程 STW 到多线程吞吐优先，再到并发标记低停顿（CMS 在 Java 14 移除）。
2. **G1（Java 9 默认）**：分区化，兼顾吞吐与可预测停顿。
3. **ZGC/Shenandoah**：并发整理，停顿与堆大小无关；Java 21 起分代 ZGC，进一步提高吞吐。

**面试追问：**

1. **三色标记**：并发标记时漏标是怎么产生的？CMS 增量更新与 G1 SATB 如何解决？
   - **答**：并发标记时若同时满足两个条件：黑色对象新增了指向白色对象的引用，且灰色对象删除了到该白色对象的所有引用，这个存活对象就会被漏标并错误回收。CMS 用增量更新破坏第一个条件，通过写屏障记录黑对象新增的引用并在重新标记时重新扫描；G1 用 SATB 破坏第二个条件，在删除引用前把旧值记录下来，按标记开始时的快照保证其存活。
2. **跨代引用**：Minor GC 时如何避免扫描整个老年代（卡表、记忆集）？
   - **答**：老年代对象可能引用新生代对象，为避免 Minor GC 扫描整个老年代，JVM 用卡表把老年代划分为 512 字节的卡，写屏障在老年代引用字段被写入时把对应卡标脏，Minor GC 只需把脏卡中的对象当作 GC Roots。G1 在此基础上为每个 Region 维护 Remembered Set，记录哪些外部区域引用了本 Region，回收时只扫描 RSet。
3. **finalize**：为何被废弃（Java 9 deprecated，Java 18 标记待移除）？
   - **答**：finalize 执行时机不确定甚至可能永不执行，至少需要两次 GC 才能回收对象，拖慢回收并可能造成内存堆积；它还能让对象「复活」，在单个 Finalizer 线程中执行、异常被吞，并带来安全漏洞（finalizer attack）。Java 9 起废弃、Java 18（JEP 421）标记为待移除，替代方案是 try-with-resources/`AutoCloseable` 和 `java.lang.ref.Cleaner`。
4. **STW 原因**：为何根节点枚举必须停顿（安全点、OopMap）？
   - **答**：根节点枚举需要一个一致的快照，如果用户线程同时在修改栈和寄存器中的引用，根集合会不断变化，导致漏标或错误。JVM 通过 OopMap 在特定位置记录栈帧中哪些槽位是引用，避免全栈扫描，但 OopMap 只在安全点生成，所以要让所有线程运行到安全点（或处于安全区域）停下，才能准确枚举根；ZGC/Shenandoah 已把大部分根处理并发化，STW 很短。

**要点：**

1. **可达性分析**：从 GC Roots 出发。
2. **三算法**：标记清除、复制、标记整理。
3. **分代**：新生代复制，老年代标记整理。
4. **引用强度**：强 > 软 > 弱 > 虚。

---

### 32. G1 与 ZGC

**频率：** 高

**题目：** G1 和 ZGC 的核心原理是什么？各适合什么场景，如何选择垃圾收集器？

**方案：**

1. **G1 分区**：把堆划分为约 2048 个等大 **Region**（1–32MB），每个 Region 动态扮演 Eden/Survivor/Old/Humongous（超过半个 Region 的大对象）。
2. **G1 回收过程**：Young GC（STW 复制存活对象）；老年代占比达到 IHOP（默认 45%）后并发标记（SATB）；之后 **Mixed GC** 选择回收收益最高的若干老年代 Region（Garbage First）。通过 `-XX:MaxGCPauseMillis=200`（默认）控制每次回收的 Region 数量，实现可预测停顿。
3. **ZGC 原理**：**着色指针**（在 64 位指针中存储标记位）+ **读屏障**（加载引用时检查并修正指针），使标记、转移、重定位**全部并发**，STW 停顿通常 **< 1ms** 且与堆大小（支持到 16TB）无关。
```text
-XX:+UseG1GC -XX:MaxGCPauseMillis=100           # 通用服务
-XX:+UseZGC -XX:+ZGenerational                  # Java 21 分代 ZGC（Java 23 起默认分代）
```
4. **选择**：堆 < 4GB、一般业务用 **G1**（默认）；大堆（几十 GB 以上）、对延迟极敏感（交易、网关）用 **ZGC**；批处理追求吞吐用 **Parallel**；小内存容器、单核可用 Serial。
5. **代价**：ZGC 的读屏障会带来几个百分点的吞吐损失与更高的内存开销；G1 维护记忆集约占堆 10–20% 额外内存。

**演进：**

1. **Java 7u4 G1 可用，Java 9 成为默认**；Java 10 Full GC 并行化，Java 12 可退还空闲内存。
2. **ZGC**：Java 11 实验，Java 15 生产可用，Java 21 引入分代 ZGC，Java 23 默认分代，Java 24 移除非分代模式。
3. **Shenandoah**：Red Hat 贡献的另一款并发整理收集器，使用转发指针 + 读写屏障。

**面试追问：**

1. **Humongous 对象**：大对象过多对 G1 有什么影响？如何调整 `G1HeapRegionSize`？
   - **答**：超过 Region 大小一半的对象被视为 Humongous，直接分配在连续的 Humongous Region 中，会浪费 Region 尾部空间、导致碎片，并可能因找不到连续空间提前触发并发周期或 Full GC。可以调大 `-XX:G1HeapRegionSize`（1MB~32MB，2 的幂，JDK 18+ 可到 512MB）让这些对象不再是 Humongous，同时在代码层面避免创建超大数组/缓冲区或拆分处理。
2. **Evacuation Failure / to-space exhausted**：原因与调优。
   - **答**：Evacuation Failure 指 G1 复制存活对象时找不到空闲 Region（to-space exhausted），只能把对象原地保留、处理自引用，暂停时间大增，严重时引发 Full GC。常见原因是堆太小、晋升速率过高或 Humongous 对象过多；可通过增大堆、提高 `G1ReservePercent`、降低 `InitiatingHeapOccupancyPercent` 提早开始并发标记，或增加 `ConcGCThreads` 解决。
3. **ZGC 为何以前不分代**：分代带来什么收益（降低分配停顿风险、提升吞吐）？
   - **答**：早期 ZGC 为了先实现简单的并发整理和染色指针设计，每次都对整个堆做并发标记，实现复杂度低；代价是无法利用「大多数对象朝生夕死」的弱分代假说。Java 21 的分代 ZGC（JEP 439，Java 23 起默认）能频繁、廉价地回收年轻代，降低分配速率高时的分配停顿（allocation stall）风险，同时减少 CPU 开销、提升吞吐并降低所需堆大小。
4. **GC 日志**：Java 9+ 统一日志 `-Xlog:gc*:file=gc.log` 怎么看？
   - **答**：Java 9+ 统一日志格式为 `-Xlog:<tags>:<output>:<decorators>`，如 `-Xlog:gc*:file=gc.log:time,uptime,level,tags:filecount=10,filesize=100m`，每行带时间戳和标签。重点看 `Pause Young/Mixed/Full` 的停顿时长、GC 前后堆占用（如 `200M->50M(1024M)`）、触发原因（如 `G1 Evacuation Pause`、`Allocation Failure`），可以用 GCeasy 或 GCViewer 等工具可视化分析。

**要点：**

1. **G1**：Region 化 + 停顿目标 + 优先回收垃圾最多的区域。
2. **ZGC**：着色指针 + 读屏障，亚毫秒停顿。
3. **默认 G1**：大堆低延迟用分代 ZGC。
4. **先测量**：根据 GC 日志与延迟指标选择。

---

### 33. OOM 与内存泄漏排查

**频率：** 高

**题目：** 线上服务出现 OutOfMemoryError 或内存持续上涨，你会如何排查？

**方案：**

1. **先区分类型**：看错误信息——`Java heap space`（堆）、`GC overhead limit exceeded`（98% 时间在 GC 却回收不到 2%）、`Metaspace`（类过多，动态代理/Groovy 脚本）、`Direct buffer memory`（Netty/NIO）、`unable to create native thread`（线程数或系统限制）、容器 OOMKilled（非堆总量超限）。
2. **保留现场**：启动参数预置 `-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/dumps`；运行中可用 `jcmd <pid> GC.heap_dump /tmp/h.hprof`（会触发 STW，注意流量摘除）。
3. **初步观察**：`jstat -gcutil <pid> 1000` 看老年代使用率在每次 Full GC 后是否持续升高（泄漏特征）；`jcmd <pid> GC.class_histogram` 看哪类对象实例最多。
4. **分析 dump**：用 Eclipse MAT 的 **Leak Suspects** 和 **Dominator Tree** 找保留堆（Retained Heap）最大的对象，再看 **Path to GC Roots** 定位是谁持有它。
```bash
jcmd 1234 GC.class_histogram | head -20
jcmd 1234 GC.heap_dump /tmp/app.hprof
```
5. **常见根因**：无界缓存/静态集合、ThreadLocal 未 remove、监听器/回调未注销、未关闭的连接与流、一次性查询全表到内存、无界队列任务堆积、key 的 hashCode 变化导致 Map 中对象无法删除。

**演进：**

1. **工具演进**：jmap/jhat → jcmd（统一入口）→ JFR（Java 11 开源，低开销持续记录，`OldObjectSample` 事件可追踪泄漏对象）。
2. **容器化**：关注 RSS 与 NMT，而不只是堆。
3. **可观测**：Micrometer 暴露 `jvm.memory.used`、`jvm.gc.pause` 指标，结合告警在 OOM 前发现趋势。

**面试追问：**

1. **dump 太大**：30GB 堆如何分析（MAT 命令行解析、只看直方图、JFR）？
   - **答**：30GB 的 dump 无法在本地 GUI 打开，可在大内存服务器上用 MAT 的 `ParseHeapDump.sh` 无界面解析，生成索引和 Leak Suspects 报告后再拷回分析；也可只用 `jmap -histo:live` 或 `jcmd GC.class_histogram` 看类直方图快速定位大头。更轻量的做法是用 JFR 的 `OldObjectSample` 事件或 async-profiler 的分配采样追踪泄漏源，避免完整 dump。
2. **内存溢出 vs 内存泄漏**：区别是什么？
   - **答**：内存溢出（OOM）是结果，指申请内存时空间不足；内存泄漏是原因之一，指不再使用的对象仍被引用而无法回收，日积月累最终导致 OOM。OOM 也可能只是堆设置太小或瞬时负载过高（如一次加载过多数据），并不一定存在泄漏。
3. **Full GC 频繁但未 OOM**：如何判断是泄漏还是堆配置过小？
   - **答**：看 Full GC 后的老年代占用：如果每次 Full GC 后的存活量持续上升、回收效果越来越差，基本是泄漏；如果 Full GC 后占用稳定回落到一个较高但平稳的基线，说明是堆太小或活跃数据集本身大。可以对比多次 `jmap -histo:live` 看哪些类实例数持续增长来确认泄漏，或调大堆观察问题是否消失。
4. **堆外泄漏**：Netty `ResourceLeakDetector` 的级别如何设置？
   - **答**：Netty 用 `-Dio.netty.leakDetection.level=` 设置级别：DISABLED、SIMPLE（默认，约 1% 采样只报告是否泄漏）、ADVANCED（采样并记录最近访问位置）、PARANOID（跟踪所有 buffer）。测试和预发环境用 PARANOID/ADVANCED 定位未 `release()` 的 ByteBuf，生产用 SIMPLE，日志中出现 `LEAK: ByteBuf.release() was not called` 时根据记录的访问栈找到泄漏点。

**要点：**

1. **看错误类型**：不同 OOM 对应不同区域。
2. **自动 dump**：预置 HeapDumpOnOutOfMemoryError。
3. **MAT**：Dominator Tree + GC Roots 路径定位持有者。
4. **常见根因**：缓存、ThreadLocal、未关闭资源、大查询。

---

### 34. JIT 编译与分层编译

**频率：** 中

**题目：** Java 是解释执行还是编译执行？JIT 做了哪些优化？为什么服务刚启动时比较慢？

**方案：**

1. **混合模式**：`javac` 生成字节码；JVM 启动时由**解释器**执行，同时统计方法调用和循环回边次数，热点代码交给 **JIT** 编译成本地机器码。
2. **分层编译**（Java 8 默认开启）：0 层解释 → 1~3 层 **C1** 编译（快速编译，带不同程度的 profiling）→ 4 层 **C2** 编译（基于 profiling 激进优化）。典型路径 0 → 3 → 4。
3. **关键优化**：**方法内联**（最重要，消除调用开销并打开其他优化，热方法字节码 ≤ 325 字节 `FreqInlineSize`）、逃逸分析、锁消除、循环展开、去虚拟化（基于类型 profile 的单态/双态内联）、范围检查消除。
4. **去优化**：C2 基于假设（如某接口只有一个实现）优化；类加载打破假设时会**去优化**回解释执行再重新编译。
5. **预热问题**：刚启动时代码在解释执行，延迟高；可通过流量预热、减少启动期类加载、CDS 加速。
```text
-XX:+PrintCompilation               # 观察编译事件
-XX:ReservedCodeCacheSize=256m      # Code Cache 满会停止 JIT，性能骤降
```

**演进：**

1. **Java 9 AOT（jaotc）**：实验性提前编译，Java 17 移除。
2. **GraalVM**：Graal JIT 与 Native Image（AOT 编译为原生可执行文件，启动毫秒级，但需要配置反射元数据）。
3. **Project Leyden / CDS**：AppCDS（Java 10）、Java 24 AOT 类加载与链接缓存（JEP 483），以及 CRaC 检查点恢复，缓解启动与预热问题。

**面试追问：**

1. **为什么大方法性能差**：超过 8000 字节码（`HugeMethodLimit`）的方法不会被 JIT 编译。
   - **答**：HotSpot 默认开启 `-XX:-DontCompileHugeMethods`，字节码超过 8000 字节的方法不会被 JIT 编译，只能一直解释执行，性能可能差一个数量级；同时大方法也难以内联和做逃逸分析。应把大方法拆成小方法，生成代码（模板引擎、规则引擎）时尤其要注意，不建议在生产中关闭此限制。
2. **微基准陷阱**：为何要用 JMH 而不是 `System.currentTimeMillis` 循环测试（死码消除、预热）？
   - **答**：手写循环计时会受到 JIT 预热、OSR 编译、死代码消除（结果未使用被优化掉）、常量折叠、循环展开和 GC 干扰等影响，测出的数据往往严重失真。JMH 提供预热迭代、多次 fork 独立 JVM、`Blackhole` 消费结果防止 DCE、统计误差报告等机制，能得到可信的结果。
3. **Code Cache 满**：日志中 `CodeCache is full. Compiler has been disabled` 的影响。
   - **答**：Code Cache 存放 JIT 编译后的本地代码，满了后 JIT 编译器会被停用，新的热点方法只能解释执行，性能会突然大幅下降且不会自动恢复。应调大 `-XX:ReservedCodeCacheSize`（如 256m 或更多），确保 `UseCodeCacheFlushing` 开启，并通过 `jcmd Compiler.codecache` 监控使用率。
4. **Native Image 取舍**：启动快、内存小 vs 峰值性能和动态特性受限。
   - **答**：GraalVM Native Image 通过 AOT 编译带来毫秒级启动、更低内存占用和无需预热，很适合 Serverless、CLI 和弹性伸缩的微服务。代价是缺少运行时 profile 导致峰值性能通常低于 JIT（可用 PGO 弥补）、构建时间长，以及反射、动态代理、动态类加载等需额外配置或不支持。

**要点：**

1. **解释 + JIT**：热点代码编译为机器码。
2. **分层**：C1 快速编译，C2 深度优化。
3. **内联是核心**：保持热方法短小。
4. **启动慢**：预热、CDS、AOT/Native Image 缓解。

---

### 35. 对象创建、内存布局与逃逸分析

**频率：** 中

**题目：** `new` 一个对象时 JVM 做了什么？对象在内存中的布局是怎样的？什么是逃逸分析？

**方案：**

1. **创建流程**：类加载检查 → **分配内存**（规整堆用指针碰撞，否则空闲列表；多线程用 **TLAB** 线程本地分配缓冲避免 CAS 竞争）→ 内存清零 → 设置对象头 → 执行 `<init>` 构造器。
2. **内存布局**：**对象头**（Mark Word 8 字节 + 类型指针 4 字节，开启压缩类指针）+ **实例数据** + **对齐填充**（8 字节对齐）。数组还有 4 字节长度。`new Object()` 在 64 位 JVM 默认占 **16 字节**。
3. **压缩指针**：堆小于约 32GB 时 `-XX:+UseCompressedOops` 让引用占 4 字节；超过 32GB 自动失效，引用变 8 字节，所以 32GB 堆可能比 31GB 能存的对象更少。
4. **逃逸分析**：JIT 分析对象是否逃出方法（被返回、赋给字段、传给其他线程）。未逃逸时可做：**标量替换**（把对象拆成局部变量，不在堆上分配）、**锁消除**、栈上分配（HotSpot 实际通过标量替换实现）。
```java
int sum(int a, int b) {
    var p = new Point(a, b);   // 未逃逸，C2 标量替换后不产生堆分配
    return p.x() + p.y();
}
```
5. **观察工具**：JOL（`ClassLayout.parseInstance(obj).toPrintable()`）查看对象布局与字段重排。

**演进：**

1. **Java 6u23**：逃逸分析默认开启（`-XX:+DoEscapeAnalysis`）。
2. **Java 15**：Compressed Class Pointers 与 Oops 解耦。
3. **Java 24 紧凑对象头（JEP 450，实验性）**：对象头从 12 字节压缩到 8 字节，可减少 10–20% 堆占用；Valhalla 值对象将进一步免去对象头。

**面试追问：**

1. **new 是否线程安全**：两个线程同时分配内存如何避免冲突（TLAB + CAS）？
   - **答**：是线程安全的，JVM 优先在每个线程私有的 TLAB 中用指针碰撞分配，不需要同步。TLAB 用尽或对象过大时才在共享 Eden 中分配，此时用 CAS 加失败重试更新分配指针，保证并发分配不冲突。
2. **Integer 占多少字节**：16 字节，相比 int 的 4 字节膨胀 4 倍。
   - **答**：在 64 位 JVM 开启压缩指针时，Integer 对象头占 12 字节（8 字节 Mark Word + 4 字节压缩类指针），加上 4 字节 int 值正好 16 字节，是 int 4 字节的 4 倍，若再加上引用变量还要额外 4 字节。所以大量数值集合用 `int[]` 或基本类型集合（如 Eclipse Collections、fastutil）可以显著节省内存；Java 25 的紧凑对象头会把头部缩小到 8 字节。
3. **字段重排**：JVM 如何排列字段以减少填充？
   - **答**：HotSpot 不按源码顺序排列字段，而是按大小分组，默认顺序大致为 long/double、int/float、short/char、byte/boolean、引用，并可把小字段填进对象头后的空隙，以 8 字节对齐减少 padding。父类字段排在子类之前，可用 JOL（Java Object Layout）工具 `ClassLayout.parseClass(X.class).toPrintable()` 查看实际布局。
4. **逃逸分析失效**：方法太大未内联时逃逸分析为何失效？
   - **答**：逃逸分析是基于内联后的代码进行的，如果对象被传给一个因太大（超过 `FreqInlineSize`/`MaxInlineSize`）或太深而没有内联的方法，JIT 看不到对方的实现，只能保守地认为对象逃逸了。所以标量替换失效，对象照常在堆上分配；保持方法短小、热点路径简单才能让逃逸分析生效。

**要点：**

1. **TLAB**：线程本地快速分配。
2. **对象头 12 字节**：Mark Word + 压缩类指针。
3. **32GB 边界**：压缩指针失效阈值。
4. **标量替换**：未逃逸对象可不在堆上分配。

---

### 36. JVM 调优与常用诊断命令

**频率：** 中

**题目：** 你做过哪些 JVM 调优？常用的 JVM 诊断命令和参数有哪些？

**方案：**

1. **调优原则**：先明确目标（延迟 P99、吞吐、内存占用），再用监控与 GC 日志定位瓶颈；大多数性能问题在代码和架构层（N+1 查询、大对象、锁竞争），而非 JVM 参数。
2. **基础参数**：`-Xms` 与 `-Xmx` 设为相同避免堆伸缩；选择收集器与停顿目标；开启 GC 日志与 OOM dump。
```text
-Xms8g -Xmx8g -XX:+UseG1GC -XX:MaxGCPauseMillis=100
-Xlog:gc*,safepoint:file=/logs/gc.log:time,uptime:filecount=10,filesize=50m
-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/dumps
```
3. **诊断命令**：`jps` 找进程；`jstat -gcutil` 看各区使用率与 GC 次数；`jstack`/`jcmd Thread.print` 看线程；`jcmd GC.heap_info`、`VM.flags`、`VM.native_memory`；`jmap -histo:live` 看对象分布（会触发 Full GC）。
4. **在线诊断**：**Arthas**（`dashboard`、`thread -n 3` 找最忙线程、`trace`/`watch` 方法耗时与入参、`profiler` 火焰图）；**JFR** + JMC 低开销持续剖析（`jcmd <pid> JFR.start duration=60s filename=rec.jfr`）。
5. **典型案例**：Young GC 频繁 → 增大新生代或减少临时对象；Full GC 频繁 → 查泄漏或大对象；CPU 高 → `top -Hp` + jstack 定位热点线程；停顿长 → 查 safepoint 日志与大对象复制。

**演进：**

1. **CMS 时代**：需要大量手动参数（NewRatio、SurvivorRatio、CMSInitiatingOccupancyFraction）。
2. **G1/ZGC 时代**：自适应为主，一般只需设堆大小和停顿目标，过度调参反而有害。
3. **Java 11+ 统一日志与 JFR 开源**：诊断工具标准化，生产可常驻 JFR。

**面试追问：**

1. **Xms 等于 Xmx 的原因**：避免扩缩容带来的 Full GC 与抖动。
   - **答**：设为相同后堆在启动时一次性分配到位，避免运行中因扩缩容触发额外的 Full GC 和停顿抖动，也省去调整代大小的开销。配合 `-XX:+AlwaysPreTouch` 还能提前提交物理页避免运行时缺页，在容器中则通常用 `MaxRAMPercentage`/`InitialRAMPercentage` 设置为相同比例。
2. **jmap 风险**：在生产执行 `jmap -dump:live` 会怎样？
   - **答**：`jmap -dump:live` 会先触发一次 Full GC，再在 STW 状态下把整个堆写到磁盘，大堆可能停顿数十秒甚至分钟级，导致请求超时、健康检查失败被摘除或重启，并占用大量磁盘 I/O 和空间。生产中应先把实例从流量中摘除再 dump，或依赖 `-XX:+HeapDumpOnOutOfMemoryError` 自动 dump，优先使用 JFR 等低开销手段。
3. **火焰图**：如何读 async-profiler 火焰图（宽度代表采样占比）？
   - **答**：火焰图纵轴是调用栈深度，下层是调用者、上层是被调用者，每个方框的宽度表示该函数（含其子调用）在采样中出现的占比，即消耗的 CPU 时间比例；横向顺序按字母排列，与时间无关。分析时找宽而平的「平顶」，即自身耗时多的函数，同时 async-profiler 还能生成分配、锁和 wall-clock 火焰图分析不同类型的瓶颈。
4. **一次调优经历**：说一个你通过数据定位并验证效果的例子。
   - **答**：示例：某接口 P99 从 200ms 涨到 2s，通过 GC 日志发现每分钟多次 Young GC 且晋升频繁、Mixed GC 停顿达 500ms，再用 async-profiler 分配火焰图定位到一个 JSON 序列化每次请求都创建大缓冲区。修复为复用缓冲并调整 `MaxGCPauseMillis` 后，通过压测与线上监控对比确认 GC 频率下降 80%、P99 回到 180ms，整个过程坚持先度量、单变量修改、再验证。

**要点：**

1. **目标驱动**：先定指标，再调参数。
2. **少即是多**：现代收集器少调参。
3. **工具链**：jcmd + jstat + Arthas + JFR。
4. **验证**：调优前后用压测和监控对比。

---

<!-- #endregion -->

<!-- #region Java · 五、语言新特性 (37–41) -->

### 37. Lambda 与函数式接口

**频率：** 高

**题目：** Lambda 表达式的底层是如何实现的？函数式接口和方法引用有哪些？

**方案：**

1. **函数式接口**：只有一个抽象方法的接口（可有 default/static 方法），`@FunctionalInterface` 编译期校验。核心四类：`Supplier<T>`（无参返回）、`Consumer<T>`（消费）、`Function<T,R>`（转换）、`Predicate<T>`（判断），以及 `BiFunction`、`UnaryOperator`、`IntFunction` 等原始特化。
2. **底层实现**：Lambda **不是匿名内部类**。编译器把 Lambda 体生成为私有静态（或实例）方法 `lambda$main$0`，调用点使用 `invokedynamic`，首次执行时通过 `LambdaMetafactory` 动态生成实现类，后续调用直接复用。不会生成 `Outer$1.class` 文件。
3. **变量捕获**：只能捕获 **effectively final** 的局部变量（捕获的是值的副本）；不捕获外部变量的 Lambda 是单例，捕获的每次创建新对象。`this` 指向外部类实例（匿名类中指向自身）。
4. **方法引用四种形式**：
```java
Function<String, Integer> f1 = Integer::parseInt;    // 静态方法
Supplier<Integer>         f2 = list::size;           // 特定对象的实例方法
Function<String, String>  f3 = String::toUpperCase;  // 任意对象的实例方法
Supplier<List<String>>    f4 = ArrayList::new;       // 构造器
```
5. **注意事项**：Lambda 中抛 checked 异常需自行包装；调试时栈帧可读性较差；避免过长的 Lambda，提取为命名方法。

**演进：**

1. **Java 8**：引入 Lambda、方法引用、`java.util.function`。
2. **Java 11**：`var` 可用于 Lambda 参数（便于加注解，如 `(@NonNull var x) -> ...`）。
3. **Java 22**：未命名变量 `_`，`(_, v) -> v` 忽略不用的参数。

**面试追问：**

1. **为何要求 effectively final**：局部变量在栈上，Lambda 可能在其他线程、方法返回后执行。
   - **答**：lambda 捕获的是局部变量的值拷贝，而局部变量存放在栈帧中，方法返回后就销毁，lambda 却可能在之后或在其他线程中执行。如果允许修改，原变量和拷贝就会不一致，还会带来并发可见性问题，所以 Java 要求被捕获变量 effectively final，从语义上保证两份值始终相同。
2. **invokedynamic 的好处**：相比匿名内部类节省类文件，可由 JVM 优化生成策略。
   - **答**：匿名内部类在编译期为每个都生成一个 `Outer$1.class` 文件，增大包体积和类加载开销；lambda 通过 `invokedynamic` 加 `LambdaMetafactory` 在首次调用时于运行时生成实现类，不产生额外 class 文件。由于生成策略延迟到运行时，JVM 可以在未来版本中改进实现（如无捕获 lambda 缓存为单例）而无需重新编译代码。
3. **序列化 Lambda**：`(Runnable & Serializable) () -> ...` 的用途与风险。
   - **答**：通过交叉类型强转 `(Runnable & Serializable) () -> ...` 可以让 lambda 可序列化，用于需要把行为传给远程节点的场景，如 Spark、Flink 算子或分布式缓存的条件。风险是序列化形式依赖编译器生成的合成方法名，重新编译或改动代码后反序列化可能失败，捕获的变量也必须可序列化，并存在与普通 Java 序列化一样的安全隐患。
4. **自定义函数式接口**：何时需要自定义而不是用 Function？
   - **答**：当需要更有业务含义的名字（如 `PriceCalculator` 比 `Function<Order, BigDecimal>` 可读）、需要声明受检异常、需要基本类型或三个以上参数（JDK 没有 `TriFunction`），或需要附加 default 方法时，应自定义函数式接口。否则优先复用 `java.util.function` 中的标准接口，便于与 Stream 和第三方库组合。

**要点：**

1. **单抽象方法**：函数式接口是 Lambda 的目标类型。
2. **invokedynamic**：Lambda 不生成匿名内部类文件。
3. **effectively final**：只能捕获不变的局部变量。
4. **方法引用**：静态、绑定实例、未绑定实例、构造器四种。

---

### 38. Stream API 原理与陷阱

**频率：** 高

**题目：** Stream 的中间操作和终止操作有什么区别？它是怎么执行的？parallelStream 有什么坑？

**方案：**

1. **惰性求值**：中间操作（`filter`、`map`、`sorted`）只构建流水线，**终止操作**（`collect`、`forEach`、`reduce`、`count`）触发执行。流只能消费一次。
2. **执行模型**：流水线由 `Sink` 链组成，元素**逐个**穿过所有无状态操作（不是每个操作遍历一遍）；`sorted`、`distinct` 是有状态操作，需要缓冲全部元素；`findFirst`、`limit`、`anyMatch` 是短路操作。
3. **常用收集**：
```java
Map<String, Long> cnt = orders.stream()
    .filter(o -> o.amount() > 100)
    .collect(Collectors.groupingBy(Order::city, Collectors.counting()));
Map<Long, User> byId = users.stream()
    .collect(Collectors.toMap(User::id, Function.identity(), (a, b) -> a)); // 处理重复 key
```
4. **常见坑**：`toMap` 遇重复 key 抛 `IllegalStateException`，value 为 null 抛 NPE；`peek` 仅用于调试；在 Lambda 中修改外部集合有副作用；`Collectors.toList()` 返回可变列表而 `stream.toList()`（Java 16）返回不可变列表。
5. **parallelStream**：基于 `ForkJoinPool.commonPool`，适合数据量大、无共享状态、CPU 密集、易拆分（ArrayList/数组）的场景；IO 操作会阻塞公共池；LinkedList、`iterate` 拆分差；并行 `forEach` 不保证顺序；对小数据量反而更慢。

**演进：**

1. **Java 8**：引入 Stream。
2. **Java 9**：`takeWhile`、`dropWhile`、`iterate(seed, hasNext, next)`、`Stream.ofNullable`。
3. **Java 16/22/24**：`Stream.toList()`、`mapMulti`（16）；Stream Gatherers（Java 22 预览，Java 24 正式）支持自定义中间操作如 `windowFixed`。

**面试追问：**

1. **for 循环 vs Stream 性能**：简单循环中 Stream 的额外开销有多大？
   - **答**：对于简单操作和小数据量，Stream 因为创建流水线对象、lambda 调用和可能的装箱，可能比 for 循环慢几倍到十几倍（纳秒级差别）；但在 JIT 充分优化后，大数据量下差距通常很小。绝大多数业务代码瓶颈在 I/O 上，可读性优先，只有经 JMH 测量确认的热点循环才值得改回 for 循环。
2. **groupingBy 的 Map 类型**：如何指定 TreeMap 或 LinkedHashMap？
   - **答**：使用三参数重载 `groupingBy(classifier, mapFactory, downstream)`，例如 `groupingBy(User::getDept, TreeMap::new, toList())` 得到按 key 排序的 Map，或用 `LinkedHashMap::new` 保持首次出现顺序。默认的单参数版本返回 HashMap，不保证任何顺序。
3. **flatMap**：如何把 `List<List<T>>` 展平？
   - **答**：用 `list.stream().flatMap(List::stream).toList()`，flatMap 把每个内层 List 映射为一个 Stream，再把这些流连接成一个扁平流。Java 16+ 也可以用 `mapMulti` 获得更好的性能，对于数组则用 `flatMap(Arrays::stream)`。
4. **parallelStream 自定义线程池**：在自定义 ForkJoinPool 中 submit 的技巧及其局限。
   - **答**：parallelStream 默认使用全局共享的 `ForkJoinPool.commonPool()`，阻塞任务会拖累整个应用；技巧是 `new ForkJoinPool(8).submit(() -> list.parallelStream()...).get()`，因为在 FJP 工作线程中执行的并行流会使用该线程所属的池。但这依赖未文档化的实现细节，不保证所有版本行为一致，需记得关闭池；更稳妥的做法是用自定义 Executor 加 CompletableFuture 显式并行。

**要点：**

1. **惰性**：没有终止操作什么都不执行。
2. **逐元素流水线**：Sink 链按元素纵向执行。
3. **toMap 坑**：重复 key 与 null value。
4. **慎用并行**：公共池共享，IO 不要用 parallelStream。

---

### 39. Optional 的正确使用

**频率：** 中

**题目：** Optional 设计的目的是什么？有哪些正确和错误的用法？

**方案：**

1. **设计目的**：作为**方法返回值**，明确表达"可能没有结果"，迫使调用方处理空值，减少 NPE。它不是为了替代所有 null。
2. **推荐用法**：链式处理而非 `isPresent()` + `get()`。
```java
String city = userRepo.findById(id)          // Optional<User>
        .map(User::address)
        .map(Address::city)
        .orElse("UNKNOWN");
User u = userRepo.findById(id).orElseThrow(() -> new NotFoundException(id));
```
3. **orElse vs orElseGet**：`orElse(createDefault())` 无论是否有值都会**先执行** createDefault；昂贵的默认值用 `orElseGet(this::createDefault)`。
4. **反模式**：作为字段（不可序列化，增加内存）、作为方法参数、放入集合（返回空集合即可）、`Optional.of(null)`（抛 NPE，应用 `ofNullable`）、直接调 `get()`、返回 null 的 Optional 本身。
5. **原始类型**：`OptionalInt`、`OptionalLong`、`OptionalDouble` 避免装箱。

**演进：**

1. **Java 8**：引入 Optional，借鉴 Guava `Optional`。
2. **Java 9/10/11**：`ifPresentOrElse`、`or`、`stream()`（9）；`orElseThrow()` 无参版本（10，作为 `get` 的更清晰替代）；`isEmpty()`（11）。
3. **模式匹配与 Valhalla**：Optional 是 value-based 类，未来可能成为值类型，不应对其使用 `==` 或同步。

**面试追问：**

1. **为何不建议做字段**：未实现 Serializable，JPA/Jackson 支持也不完善。
   - **答**：Optional 设计初衷只是作为方法返回值表示「可能没有结果」，它没有实现 Serializable，用作字段会让类无法序列化，JPA 实体也不支持 Optional 属性，Jackson 需额外的 jdk8 模块。此外每个字段多一个包装对象浪费内存，字段可能本身又为 null，字段直接用可空类型并在 getter 返回 `Optional.ofNullable(field)` 即可。
2. **Optional 与 Stream**：如何把 `List<Optional<T>>` 过滤出有值的元素（`flatMap(Optional::stream)`）？
   - **答**：使用 Java 9+ 的 `list.stream().flatMap(Optional::stream).toList()`，`Optional.stream()` 对有值返回单元素流、空则返回空流，flatMap 后自然只留下存在的值。Java 8 中只能写 `filter(Optional::isPresent).map(Optional::get)`。
3. **性能开销**：热路径中创建 Optional 对象的代价，逃逸分析能否消除？
   - **答**：每次 `Optional.of/ofNullable` 都会创建一个小对象（`Optional.empty()` 是单例），在热路径上会增加分配和 GC 压力，不过很多情况下方法被内联后 C2 的逃逸分析能做标量替换消除这个分配。但这不能保证（方法太大或 Optional 逃逸时失效），所以在极端热点代码或集合中大量存储时，应直接用 null 判断或 `OptionalInt` 等基本类型特化。
4. **与 Kotlin 可空类型对比**：类型系统层面的空安全。
   - **答**：Kotlin 在类型系统层面区分 `String` 和 `String?`，编译器强制处理可空性，且没有包装对象开销，覆盖所有变量、字段和参数。Java 的 Optional 只是一个库类，仅约定用于返回值，无法阻止变量本身为 null；Java 侧可借助 JSpecify `@Nullable` 注解配合 NullAway 等工具获得接近的静态检查。

**要点：**

1. **用于返回值**：不做字段、参数、集合元素。
2. **链式**：map/flatMap/filter/orElse 链式处理。
3. **orElseGet**：默认值昂贵时延迟计算。
4. **不要 get()**：用 orElseThrow 明确语义。

---

### 40. record 与 sealed 类

**频率：** 中

**题目：** record 和 sealed 类分别解决什么问题？它们组合起来有什么用？

**方案：**

1. **record（Java 16 正式）**：透明的不可变数据载体。`record Point(int x, int y) {}` 自动生成 `private final` 字段、规范构造器、访问器 `x()`（不是 getX）、`equals/hashCode/toString`。
2. **record 限制与扩展**：隐式 final，不能继承其他类（隐式继承 `java.lang.Record`），不能声明实例字段；可以实现接口、定义静态成员、自定义方法，以及用**紧凑构造器**做校验。
```java
record Money(BigDecimal amount, String currency) {
    Money {   // 紧凑构造器
        Objects.requireNonNull(currency);
        if (amount.signum() < 0) throw new IllegalArgumentException("negative");
    }
}
```
3. **sealed（Java 17 正式）**：限制哪些类可以继承/实现，`permits` 子类必须是 `final`、`sealed` 或 `non-sealed` 之一。
4. **组合 = 代数数据类型**：sealed 接口 + record 子类型表达"有限的几种情况"，配合 switch 模式匹配，编译器可检查**穷尽性**，无需 default 分支，新增子类时编译报错提醒。
```java
sealed interface Shape permits Circle, Rect {}
record Circle(double r) implements Shape {}
record Rect(double w, double h) implements Shape {}
```
5. **适用场景**：DTO、值对象、多返回值、领域事件、命令/结果类型（`Success | Failure`）。注意 record 是浅不可变，组件是可变集合时需在构造器中 `List.copyOf`。

**演进：**

1. **Java 14/15 预览 → 16 正式**：record；Java 15/16 预览 → 17 正式：sealed。
2. **Java 21 记录模式**：`if (obj instanceof Point(int x, int y))` 直接解构。
3. **框架支持**：Jackson 2.12+、Spring Boot 3 的 `@ConfigurationProperties` 支持 record；JPA 实体不能是 record（需要无参构造与可变性），但可用于投影。

**面试追问：**

1. **record vs Lombok @Value**：差异与迁移注意事项。
   - **答**：record 是语言级的不可变透明数据载体，字段 final、自动生成规范构造器、访问器（`name()` 而非 `getName()`）、equals/hashCode/toString，但不能继承其他类、不能有实例字段。从 Lombok `@Value` 迁移时要注意访问器命名变化影响 JSP/EL/旧版序列化框架、JPA 实体不能用 record、无法使用 `@Builder` 风格的继承，以及需要确保 Jackson 2.12+ 版本。
2. **record 能否有 setter**：如何实现"修改"（返回新实例的 withX 方法）？
   - **答**：不能有 setter，record 字段都是 private final 的，这是其不可变语义的核心。需要「修改」时写返回新实例的 withX 方法，如 `public Point withX(int x) { return new Point(x, y); }`，这种不可变方式天然线程安全，适合作为值对象和 Map key（Java 未来可能通过 JEP 468 提供 `with` 表达式）。
3. **sealed 跨包**：permits 的子类必须在同一模块/包吗？
   - **答**：取决于是否使用命名模块：在命名模块中，permits 的子类必须与 sealed 父类在同一个模块内，可以位于不同包；在未命名模块（classpath）中，子类必须与父类在同一个包中。同时每个子类必须声明为 `final`、`sealed` 或 `non-sealed`，若全部在同一源文件中可以省略 permits 子句。
4. **序列化**：record 反序列化为何更安全（必须经过规范构造器）？
   - **答**：普通类反序列化会绕过构造器，通过反射直接写字段，攻击者可构造违反不变式的对象。record 反序列化必须调用规范构造器，构造器中的参数校验在反序列化时同样执行，且不支持 `readObject`/`writeObject` 等自定义钩子，从而避免了一大类反序列化漏洞。

**要点：**

1. **record**：不可变数据载体，自动生成样板代码。
2. **紧凑构造器**：放校验逻辑。
3. **sealed**：受控继承，配合模式匹配穷尽检查。
4. **ADT**：sealed + record 表达有限状态。

---

### 41. 模式匹配与 switch 表达式

**频率：** 中

**题目：** Java 的模式匹配发展到了什么程度？switch 表达式与传统 switch 有什么区别？

**方案：**

1. **switch 表达式（Java 14）**：箭头语法 `case A ->` 无穿透，可作为表达式返回值，多值 `case A, B ->`，代码块中用 `yield` 返回。
2. **instanceof 模式匹配（Java 16）**：`if (obj instanceof String s && !s.isEmpty())` 判断与转换一步完成，绑定变量作用域受流敏感规则控制。
3. **switch 模式匹配（Java 21）**：case 可以是类型模式、记录模式，并支持 `when` 守卫与 `case null`。
```java
static double area(Shape s) {
    return switch (s) {
        case Circle c                   -> Math.PI * c.r() * c.r();
        case Rect(double w, double h) when w == h -> w * w;
        case Rect(double w, double h)   -> w * h;
    }; // Shape 为 sealed，无需 default，编译器检查穷尽
}
```
4. **优先级与穷尽**：case 按顺序匹配，被前面完全覆盖的 case 会编译报错（dominance 检查）；对 sealed 类型和枚举的 switch 表达式必须穷尽，否则编译失败。
5. **价值**：替代访问者模式和 `if-else instanceof` 链，让"数据与行为分离"的面向数据编程更自然。

**演进：**

1. **Java 14**：switch 表达式正式；Java 16 instanceof 模式正式。
2. **Java 21**：switch 模式匹配与记录模式正式（JEP 440/441）。
3. **Java 22+**：未命名模式 `_`（Java 22 正式）；基本类型模式（`case int i`，Java 23 起预览）。

**面试追问：**

1. **传统 switch 支持哪些类型**：为何 Java 7 起支持 String（hashCode + equals）？
   - **答**：传统 switch 支持 byte、short、char、int 及其包装类，Java 5 起支持 enum，Java 7 起支持 String。String 的支持是编译器语法糖：先 switch `hashCode()` 跳到对应 case，再用 `equals` 确认以处理哈希碰撞，因此底层仍然是基于 int 的 tableswitch/lookupswitch。
2. **case null**：Java 21 之前 switch 遇 null 会怎样？
   - **答**：Java 21 之前 switch 的选择表达式为 null 时会直接抛 `NullPointerException`（对 String/enum/包装类调用 hashCode/ordinal/拆箱），只能在 switch 前手动判空。Java 21 模式匹配 switch 支持 `case null` 显式处理，也可写 `case null, default ->` 合并，若没有 `case null` 则仍抛 NPE 保持向后兼容。
3. **访问者模式 vs 模式匹配**：新增类型和新增操作哪个更容易？
   - **答**：访问者模式让新增操作很容易（加一个 Visitor 实现即可），但新增类型需要修改所有 Visitor 接口和实现；面向对象多态则相反，加类型容易、加操作难。sealed 接口加模式匹配 switch 和访问者一样易于新增操作（只需写一个新的 switch 函数），且新增类型时编译器会因穷尽性检查报错，提示需修改的位置，代码比访问者简洁得多。
4. **嵌套记录模式**：`case Line(Point(var x1, var y1), Point p2)` 的写法。
   - **答**：Java 21 支持嵌套 record 模式解构：`case Line(Point(var x1, var y1), Point p2) -> ...`，外层匹配 Line 后自动调用访问器，再对其第一个分量继续匹配 Point 并绑定 x1、y1，第二个分量绑定为 p2。可以和 `when` 守卫组合，如 `case Line(Point(var x1, var y1), Point p2) when x1 == p2.x() ->`，嵌套模式对 null 分量不匹配。

**要点：**

1. **箭头无穿透**：switch 表达式可返回值。
2. **类型 + 记录模式**：匹配与解构一步完成。
3. **when 守卫**：附加条件。
4. **穷尽检查**：sealed + switch 由编译器保证覆盖所有情况。

---

<!-- #endregion -->

<!-- #region Java · 六、Spring 框架 (42–48) -->

### 42. IoC 与依赖注入

**频率：** 高

**题目：** 什么是 IoC 和 DI？Spring 容器是如何工作的？为什么推荐构造器注入？

**方案：**

1. **IoC**：控制反转——对象不再自己 `new` 依赖，而由容器负责创建、组装和管理生命周期。**DI** 是 IoC 的实现方式：容器把依赖"注入"给对象。好处是解耦、可测试（注入 mock）、可替换实现。
2. **容器核心**：`BeanFactory` 是基础容器；`ApplicationContext` 在其上增加事件、国际化、资源加载、自动注册后置处理器。容器启动时把配置解析为 `BeanDefinition`，经 `BeanFactoryPostProcessor` 加工后，在 `refresh()` 中实例化所有非懒加载单例。
3. **三种注入方式**：构造器注入、setter 注入、字段注入（`@Autowired` 字段）。
```java
@Service
class OrderService {
    private final PaymentClient payment;          // final，不可变
    OrderService(PaymentClient payment) {          // 单构造器可省略 @Autowired（Spring 4.3+）
        this.payment = payment;
    }
}
```
4. **推荐构造器注入**：依赖不可变（final）、保证对象创建即完整、依赖过多时构造器参数会"提醒"类职责过重、不依赖容器即可单测；字段注入隐藏依赖且无法 final。
5. **按类型冲突**：同类型多个 Bean 时用 `@Primary`、`@Qualifier`，或注入 `List<T>`/`Map<String, T>` 获取全部实现（策略模式常用）。

**演进：**

1. **XML 配置 → 注解 → Java Config**：Spring 2.5 注解驱动，Spring 3 `@Configuration`，Spring Boot 完全无 XML。
2. **Spring 4.3**：单构造器隐式注入。
3. **Spring 6 / Boot 3 AOT**：构建期生成 BeanDefinition 代码，支持 GraalVM Native Image，减少运行时反射。

**面试追问：**

1. **BeanFactory vs FactoryBean**：`&name` 获取的是什么？
   - **答**：BeanFactory 是 Spring IoC 容器的顶层接口，负责管理所有 Bean；FactoryBean 是一个特殊的 Bean，用于自定义复杂对象的创建逻辑（如 MyBatis 的 `SqlSessionFactoryBean`）。`getBean("name")` 返回的是 FactoryBean 的 `getObject()` 产物，而 `getBean("&name")` 返回 FactoryBean 本身。
2. **@Autowired vs @Resource**：按类型 vs 按名称。
   - **答**：`@Autowired` 是 Spring 注解，默认按类型注入，多个候选时再按参数/字段名匹配，可配合 `@Qualifier`/`@Primary` 消歧，支持 `required=false`。`@Resource` 是 Jakarta 标准注解（Boot 3 中为 `jakarta.annotation.Resource`），默认先按名称查找，找不到再按类型，构造器注入则只能用 @Autowired（或省略）。
3. **Bean 作用域**：singleton、prototype、request、session；单例中注入 prototype 为何"失效"，如何解决（`ObjectProvider`、`@Lookup`）？
   - **答**：singleton 每个容器一个实例，prototype 每次获取新建，request/session 绑定 Web 请求/会话。prototype 注入 singleton 只在单例创建时注入一次，之后单例一直持有同一个实例，看起来就像「失效」；解决方法是注入 `ObjectProvider<T>` 每次调用 `getObject()`，或使用 `@Lookup` 方法注入，或给 prototype 配置 `proxyMode = ScopedProxyMode.TARGET_CLASS`。
4. **单例 Bean 线程安全吗**：无状态则安全，有可变字段则不安全。
   - **答**：Spring 不对单例 Bean 做任何线程安全保证，它们被所有请求线程共享。无状态的 Bean（只依赖注入的其他 Bean、方法内只用局部变量）天然线程安全；如果持有可变成员变量（如计数器、缓存的 SimpleDateFormat），就需要改为局部变量、ThreadLocal、并发类或不可变对象。

**要点：**

1. **IoC/DI**：依赖由容器创建并注入。
2. **BeanDefinition**：配置先变成定义，再实例化。
3. **构造器注入**：不可变、完整、易测试。
4. **多实现**：@Qualifier 或注入集合。

---

### 43. Spring Bean 生命周期

**频率：** 高

**题目：** 请描述 Spring Bean 从创建到销毁的完整生命周期，以及常见扩展点。

**方案：**

1. **实例化**：`createBeanInstance` 通过构造器或工厂方法创建对象（此前 `InstantiationAwareBeanPostProcessor.postProcessBeforeInstantiation` 有机会直接返回代理）。
2. **属性填充**：`populateBean` 注入依赖，`@Autowired`/`@Value` 由 `AutowiredAnnotationBeanPostProcessor` 处理。
3. **初始化**（`initializeBean`）：
   - Aware 回调：`BeanNameAware`、`BeanFactoryAware`、`ApplicationContextAware`。
   - `BeanPostProcessor.postProcessBeforeInitialization`（`@PostConstruct` 在此执行）。
   - `InitializingBean.afterPropertiesSet()` → 自定义 `init-method`。
   - `BeanPostProcessor.postProcessAfterInitialization`（**AOP 代理在此生成**）。
4. **使用**：所有单例初始化完成后回调 `SmartInitializingSingleton`，容器发布 `ContextRefreshedEvent`。
5. **销毁**：容器关闭时 `@PreDestroy` → `DisposableBean.destroy()` → `destroy-method`。prototype Bean 容器不管理销毁。
```java
@Component
class CacheWarmer {
    @PostConstruct void init()    { /* 依赖已注入，可预热缓存 */ }
    @PreDestroy   void cleanup() { /* 释放资源 */ }
}
```

**演进：**

1. **接口回调 → 注解**：从 `InitializingBean` 演进到 JSR-250 `@PostConstruct`，降低与 Spring API 的耦合。
2. **Spring 6 / Jakarta EE 9+**：包名从 `javax.annotation` 变为 `jakarta.annotation`。
3. **启动事件**：Spring Boot 的 `ApplicationRunner`/`ApplicationReadyEvent` 更适合放"应用就绪后"的逻辑。

**面试追问：**

1. **@PostConstruct 中调用 @Transactional 方法**：为何事务不生效？
   - **答**：`@PostConstruct` 在 Bean 初始化阶段执行，此时 AOP 代理是在之后的 `postProcessAfterInitialization` 才创建的，并且它是在目标对象内部通过 this 调用，不经过代理，所以事务不生效。应改为监听 `ApplicationReadyEvent`/`ContextRefreshedEvent`、实现 `SmartInitializingSingleton`，或通过另一个 Bean 调用或 `TransactionTemplate` 编程式事务。
2. **BeanPostProcessor 本身的初始化**：为何 BPP 依赖的 Bean 无法被其他 BPP 处理（"not eligible for getting processed"）？
   - **答**：BeanPostProcessor 需要在普通 Bean 之前被提前实例化并注册，如果某个 BPP 依赖其他 Bean，那些 Bean 会在所有 BPP 注册完之前被创建，此时还有一部分 BPP（如负责 AOP 代理、`@Async` 的处理器）没有就绪，于是它们不会被完整处理，日志提示 `is not eligible for getting processed by all BeanPostProcessors`。表现为这些 Bean 的事务、AOP 失效，解决方法是让 BPP 声明为 static `@Bean`、通过 `ObjectProvider`/`@Lazy` 延迟获取依赖。
3. **BeanFactoryPostProcessor vs BeanPostProcessor**：前者处理定义，后者处理实例。
   - **答**：BeanFactoryPostProcessor 在 Bean 实例化之前执行，操作的是 BeanDefinition 元数据，可以修改或注册 Bean 定义（如 `PropertySourcesPlaceholderConfigurer` 解析占位符、`ConfigurationClassPostProcessor` 解析 @Configuration）。BeanPostProcessor 在每个 Bean 实例化后、初始化前后执行，操作的是 Bean 实例本身，可以包装或替换实例（如生成 AOP 代理）。
4. **优雅停机**：`server.shutdown=graceful` 与 @PreDestroy 的配合。
   - **答**：设置 `server.shutdown=graceful` 后，收到 SIGTERM 时 Web 服务器先停止接收新请求，并在 `spring.lifecycle.timeout-per-shutdown-phase`（默认 30s）内等待进行中的请求完成。之后 Spring 上下文按 SmartLifecycle 阶段关闭，再依次销毁 Bean 执行 `@PreDestroy`，所以 @PreDestroy 中释放连接池、刷写缓冲等清理是在请求处理完之后进行的；在 Kubernetes 中还要配合 preStop 和就绪探针摘流量。

**要点：**

1. **四阶段**：实例化 → 属性填充 → 初始化 → 销毁。
2. **初始化顺序**：Aware → BPP before(@PostConstruct) → afterPropertiesSet → init-method → BPP after。
3. **AOP 时机**：代理在 postProcessAfterInitialization 生成。
4. **prototype**：容器不负责销毁。

---

### 44. 循环依赖与三级缓存

**频率：** 高

**题目：** Spring 是如何解决循环依赖的？为什么需要三级缓存？哪些循环依赖解决不了？

**方案：**

1. **三级缓存**（`DefaultSingletonBeanRegistry`）：
   - 一级 `singletonObjects`：完全初始化好的 Bean。
   - 二级 `earlySingletonObjects`：提前暴露的早期引用（可能是代理）。
   - 三级 `singletonFactories`：`ObjectFactory`，调用 `getEarlyBeanReference` 生成早期引用。
2. **解决流程**（A ↔ B）：创建 A，实例化后把 A 的工厂放入三级缓存 → 填充属性需要 B → 创建 B，B 需要 A → 从三级缓存拿工厂生成 A 的早期引用，放入二级缓存 → B 完成 → A 注入 B 后完成，移入一级缓存。
3. **为什么要三级**：如果 A 需要 AOP 代理，正常是在初始化最后才创建代理；为了让 B 拿到的是**代理对象**而不是原始对象，第三级工厂**延迟**决定是否提前创建代理（`SmartInstantiationAwareBeanPostProcessor`）。只有发生循环依赖时才提前代理，否则保持正常时机。
4. **解决不了的情况**：**构造器注入**的循环依赖（实例化前就需要对方，无法提前暴露）；**prototype** 作用域；`@Async` 等在 postProcessAfterInitialization 中替换为新代理、与早期引用不一致（抛 `BeanCurrentlyInCreationException`）。
```java
// 构造器循环依赖的临时解法：@Lazy 注入代理
OrderService(@Lazy UserService userService) { this.userService = userService; }
```
5. **最佳实践**：循环依赖往往意味着设计问题，应通过提取公共服务、事件解耦来消除。

**演进：**

1. **Spring 早期**：默认允许字段/setter 循环依赖。
2. **Spring Boot 2.6**：默认**禁止**循环依赖（`spring.main.allow-circular-references=false`），启动时报错。
3. **Spring 6.x**：三级缓存机制保留，但官方持续引导使用构造器注入。

**面试追问：**

1. **二级缓存够不够**：如果没有 AOP，二级缓存能否解决？
   - **答**：没有 AOP 时二级缓存就够了：把实例化后的早期对象放入二级缓存，其他 Bean 直接引用它即可解决循环依赖。第三级缓存存放的是 `ObjectFactory`，作用是需要代理时才通过 `getEarlyBeanReference` 提前生成代理，保证注入给他人的和最终放入容器的是同一个代理对象，同时不破坏「正常情况下初始化完成后才创建代理」的设计。
2. **@Async 为何会报错**：与 @Transactional 代理生成方式有什么不同？
   - **答**：@Transactional 的代理由 `AbstractAutoProxyCreator` 创建，它实现了 `SmartInstantiationAwareBeanPostProcessor`，能在循环依赖时通过 `getEarlyBeanReference` 提前暴露代理。@Async 的代理由 `AsyncAnnotationBeanPostProcessor` 在初始化后才创建，没有参与早期引用，于是别人拿到的是原始对象而最终 Bean 是代理，Spring 检测到不一致抛 `BeanCurrentlyInCreationException`；解决方法是用 `@Lazy` 注入或消除循环依赖。
3. **多例循环依赖**：为何直接抛异常？
   - **答**：prototype Bean 不会被缓存，每次都创建新实例，A 需要新的 B，B 又需要新的 A，会无限递归创建下去，无法通过三级缓存提前暴露引用打破循环。Spring 用 `prototypesCurrentlyInCreation` 检测到同一个 prototype 正在创建时直接抛 `BeanCurrentlyInCreationException`；构造器注入的循环依赖同理也无法解决。
4. **如何检测**：Boot 2.6+ 启动错误信息如何定位依赖环？
   - **答**：Spring Boot 2.6+ 默认禁止循环依赖（`spring.main.allow-circular-references=false`），启动失败时会打印 `The dependencies of some of the beans in the application context form a cycle` 和一个 ASCII 环图，按箭头列出环上的每个 Bean 及注入点。根据该图重构：提取公共逻辑到第三个 Bean、改用事件或 `@Lazy`，不得已时才临时设置 allow-circular-references=true。

**要点：**

1. **三级缓存**：成品、早期引用、早期引用工厂。
2. **第三级的意义**：延迟决定是否提前生成 AOP 代理。
3. **构造器注入无法解决**：可用 @Lazy 绕过。
4. **Boot 2.6 默认禁止**：从设计上消除循环依赖。

---

### 45. Spring AOP 与代理机制

**频率：** 高

**题目：** Spring AOP 是如何实现的？JDK 动态代理和 CGLIB 有什么区别？为什么同类内部调用 AOP 不生效？

**方案：**

1. **核心概念**：切面（Aspect）、连接点（JoinPoint，Spring 中只支持方法执行）、切点（Pointcut）、通知（Before/After/AfterReturning/AfterThrowing/Around）、织入（Spring 在运行时通过代理织入）。
2. **代理创建**：`AbstractAutoProxyCreator`（一个 BeanPostProcessor）在 `postProcessAfterInitialization` 中判断 Bean 是否匹配切点，匹配则创建代理，调用时经过 `MethodInterceptor` 拦截器链。
3. **JDK vs CGLIB**：JDK 代理要求实现接口，生成接口实现类；CGLIB 生成目标类的**子类**，无法代理 `final` 类/方法与 `private` 方法。**Spring Boot 2.0 起默认 `proxyTargetClass=true`，统一使用 CGLIB**。
4. **自调用失效**：代理对象调用 `a()`，`a()` 内部 `this.b()` 调用的是**原始对象**，不经过代理，b 上的 `@Transactional`/`@Async`/`@Cacheable` 都不生效。
```java
@Service
class OrderService {
    @Lazy @Autowired private OrderService self; // 方案一：注入自身代理
    public void place() { self.audit(); }       // 走代理
    @Transactional(propagation = Propagation.REQUIRES_NEW) public void audit() {}
}
// 方案二：拆到另一个 Bean；方案三：AopContext.currentProxy()（需 exposeProxy=true）
```
5. **AspectJ 对比**：AspectJ 在编译期/类加载期织入字节码，支持字段、构造器等连接点，且无自调用问题；Spring AOP 仅借用其注解语法。

**演进：**

1. **Spring 1.x**：基于 ProxyFactoryBean 的 XML 配置。
2. **Spring 2.0**：支持 `@AspectJ` 注解风格。
3. **Spring 4 / Boot 2**：CGLIB 内置（repackaged）到 spring-core，并成为 Boot 默认代理方式；Objenesis 使代理类无需调用目标构造器。

**面试追问：**

1. **多个切面的顺序**：`@Order` 如何控制，Around 的嵌套关系？
   - **答**：多个切面按 `@Order` 值（或实现 `Ordered`）排序，值越小优先级越高、越在外层，Around 通知像洋葱一样嵌套：高优先级的 before 先执行，after 最后执行。同一切面内的通知按类型顺序执行，不同切面未指定顺序时顺序不确定，例如需要让重试切面包在事务切面外层，就要给它更小的 order。
2. **CGLIB 代理中字段为 null**：为何直接访问代理对象的字段拿不到值？
   - **答**：CGLIB 代理是目标类的子类实例，Spring 通过 Objenesis 创建它而不调用构造器，所以代理对象自身的字段都是默认值 null，真正的数据在被代理的目标对象中。方法调用会被拦截转发到目标对象所以正常，但直接访问字段（如 public 字段或 final 方法内读取字段）读的是代理自身，因此应总是通过方法访问状态。
3. **private 方法上的注解**：为何无效？
   - **答**：JDK 动态代理只能代理接口方法，CGLIB 通过生成子类并重写方法来拦截，而 private 方法无法被子类重写，final 和 static 方法同样无法拦截，所以注解不生效。此外 private 方法只能被类内部调用，本来就是 this 调用，不经过代理；Spring 6 中 @Transactional 也支持 protected/包级方法，但 private 依然不行。
4. **性能**：代理调用的开销是否值得关注？
   - **答**：通常不值得担心，代理调用开销在纳秒到亚微秒级，相比业务方法中的数据库、网络 I/O 毫秒级耗时可以忽略不计。真正需要关注的是切面内部逻辑本身（如大量日志、反射、序列化参数）以及切点表达式过宽导致过多 Bean 被代理，在极端热点的小方法上才需考虑避免 AOP。

**要点：**

1. **运行时代理**：Spring AOP 基于代理 + 拦截器链。
2. **Boot 默认 CGLIB**：final/private 方法无法增强。
3. **自调用失效**：this 调用绕过代理。
4. **AspectJ**：需要更强能力时使用字节码织入。

---

### 46. @Transactional 失效场景

**频率：** 高

**题目：** @Transactional 的实现原理是什么？哪些情况下事务会失效？

**方案：**

1. **原理**：`TransactionInterceptor` 作为 AOP 拦截器，在方法前通过 `PlatformTransactionManager` 开启事务（获取连接、`setAutoCommit(false)`），并把连接绑定到 `ThreadLocal`（`TransactionSynchronizationManager`），方法正常返回则提交，按规则异常则回滚。
2. **代理相关失效**：**同类自调用**；方法非 `public`（Spring 6 起 CGLIB 代理下 protected/包可见也支持，但 private 不行）；`final`/`static` 方法；类未被 Spring 管理。
3. **异常相关失效**：默认只对 `RuntimeException` 和 `Error` 回滚，**checked 异常不回滚**；异常被 `catch` 吞掉未抛出；应写 `rollbackFor = Exception.class`。
```java
@Transactional(rollbackFor = Exception.class)
public void transfer(long from, long to, BigDecimal amt) throws IOException {
    accountDao.debit(from, amt);
    accountDao.credit(to, amt);
    notifier.send();   // 若抛 IOException 且未配置 rollbackFor，前两步不会回滚
}
```
4. **线程与资源相关**：方法内新开线程/异步执行数据库操作（连接绑定在 ThreadLocal，不同线程不同事务）；数据库引擎不支持事务（MyISAM）；多数据源时事务管理器选错。
5. **传播行为配置错误**：内层 `NOT_SUPPORTED`/`NEVER` 等以非事务方式执行；内层 `REQUIRED` 抛异常被外层 catch 后，提交时抛 `UnexpectedRollbackException`（rollback-only 已标记）。

**演进：**

1. **编程式 → 声明式**：从 `TransactionTemplate` 到 `@Transactional`；对需要精确控制范围的场景，TransactionTemplate 仍然更合适。
2. **Spring 5.2 响应式事务**：`ReactiveTransactionManager`，事务上下文存于 Reactor Context 而非 ThreadLocal。
3. **Spring 6.0**：类代理模式下支持非 private 的 protected/包可见方法。

**面试追问：**

1. **大事务问题**：事务中调用 RPC/发 MQ 有什么风险？如何拆分（`TransactionSynchronization.afterCommit`、`@TransactionalEventListener`）？
   - **答**：事务内调用 RPC 或发 MQ 会让数据库连接和行锁被长时间占用，拖垮连接池，远程调用超时还会让事务回滚而对方已执行，或者 MQ 已发出但事务回滚，造成数据不一致。应把这些外部调用移到事务提交之后：用 `TransactionSynchronizationManager.registerSynchronization` 的 `afterCommit`，或发布事件配合 `@TransactionalEventListener(phase = AFTER_COMMIT)`，需要可靠投递时用事务性发件箱（Outbox）模式。
2. **readOnly = true**：有什么实际作用（Hibernate 不做脏检查、可路由到从库）？
   - **答**：`readOnly = true` 是给底层的优化提示：Hibernate 会把 Session 设为 `FlushMode.MANUAL` 并跳过脏检查和快照，节省内存和 CPU，JDBC 驱动会调用 `setReadOnly(true)`，MySQL 等可以据此优化。配合 `AbstractRoutingDataSource` 和 `LazyConnectionDataSourceProxy` 还能把只读事务路由到从库，但它并不能阻止所有写操作。
3. **事务超时**：`timeout` 何时生效？
   - **答**：`timeout` 从事务开始计时，但只在执行 SQL 语句时检查：Spring 会根据剩余时间设置 JDBC `Statement.setQueryTimeout`，或在下次执行语句前发现已超时抛 `TransactionTimedOutException`。所以如果超时发生在最后一条 SQL 之后的 Java 代码或远程调用中，事务仍会正常提交，它不能中断非数据库操作。
4. **事务与锁**：`SELECT ... FOR UPDATE` 必须在事务中才有意义。
   - **答**：`SELECT ... FOR UPDATE` 加的行锁在事务结束时才释放，如果没有事务（autocommit 模式），语句执行完立即提交并释放锁，后续的读改写就失去保护。所以必须在 `@Transactional` 方法中执行，且要确保 WHERE 条件走索引，否则可能锁住大量行甚至整表，并保持事务尽量短以减少锁等待。

**要点：**

1. **AOP + ThreadLocal 连接**：事务基于代理与线程绑定。
2. **自调用与非 public**：最常见的失效原因。
3. **rollbackFor**：checked 异常默认不回滚。
4. **跨线程**：新线程中的操作不在同一事务内。

---

### 47. 事务传播行为与隔离级别

**频率：** 高

**题目：** Spring 有哪些事务传播行为？REQUIRED、REQUIRES_NEW、NESTED 有什么区别？

**方案：**

1. **七种传播行为**：`REQUIRED`（默认，有则加入，无则新建）、`REQUIRES_NEW`（总是新建，挂起外层）、`NESTED`（外层存在时创建保存点）、`SUPPORTS`（有则加入，无则非事务）、`NOT_SUPPORTED`（非事务执行，挂起外层）、`MANDATORY`（必须已有事务，否则抛异常）、`NEVER`（存在事务则抛异常）。
2. **REQUIRED**：内外是同一个物理事务。内层抛异常即使被外层 catch，事务也已被标记 rollback-only，外层提交时抛 `UnexpectedRollbackException`。
3. **REQUIRES_NEW**：内层是独立事务，使用**新的数据库连接**；内层提交后外层回滚不影响内层。常用于审计日志、操作记录。注意外层持有连接时内层再取一个，高并发下可能耗尽连接池导致死锁。
4. **NESTED**：基于 JDBC **Savepoint**，内层回滚只回到保存点，外层可继续；外层回滚则内层一并回滚。仅 `DataSourceTransactionManager` 支持，JPA 一般不支持。
```java
@Transactional
public void placeOrder(Order o) {
    orderDao.insert(o);
    try { couponService.use(o); }          // NESTED：失败只回滚优惠券部分
    catch (Exception e) { log.warn("coupon failed", e); }
    auditService.record(o);                // REQUIRES_NEW：独立提交
}
```
5. **隔离级别**：`@Transactional(isolation = ...)` 默认 `DEFAULT` 即使用数据库默认（MySQL InnoDB 为 REPEATABLE_READ，PostgreSQL/Oracle 为 READ_COMMITTED）。

**演进：**

1. **源自 EJB**：传播行为概念来自 EJB CMT，Spring 增加了 NESTED。
2. **JTA 分布式事务 → 柔性事务**：跨库/跨服务不再依赖 XA，转向 Saga、TCC、本地消息表。
3. **事务事件**：Spring 4.2 `@TransactionalEventListener(phase = AFTER_COMMIT)` 实现提交后动作。

**面试追问：**

1. **REQUIRES_NEW 与连接池死锁**：连接池大小 10，10 个并发请求各持有一个连接再请求新连接会怎样？
   - **答**：会发生连接池死锁：10 个请求各自持有一个外层事务连接，REQUIRES_NEW 挂起外层事务（连接不释放）并需要再申请一个新连接，池已耗尽，所有请求都在等待永远不会释放的连接，直到获取超时。应把连接池大小设为至少「并发数 ×（嵌套层数 + 1）」，或避免在高并发路径上使用 REQUIRES_NEW，或把内层操作移到外层事务之外。
2. **NESTED vs REQUIRES_NEW**：外层回滚时内层结果分别如何？
   - **答**：REQUIRES_NEW 开启一个独立的新事务（新连接），内层提交后就已持久化，外层之后回滚不会影响它。NESTED 在同一个连接中使用 savepoint，内层可以单独回滚到保存点而不影响外层，但外层回滚时内层的改动也会一起回滚，因为它只是外层事务的一部分（需要 DataSourceTransactionManager 支持 savepoint）。
3. **UnexpectedRollbackException**：如何避免（内层用 REQUIRES_NEW/NESTED，或不 catch）？
   - **答**：内层 REQUIRED 方法抛异常时会把共享事务标记为 rollback-only，外层捕获异常后继续执行并尝试提交，Spring 发现标记后回滚并抛 `UnexpectedRollbackException`。如果希望内层失败不影响外层，应让内层使用 REQUIRES_NEW 或 NESTED 拥有独立的回滚边界；否则就不要在外层吞掉异常，让它继续传播使整个事务回滚。
4. **同类调用传播行为**：自调用时 REQUIRES_NEW 生效吗？
   - **答**：不会生效，同类中 this 调用不经过代理，事务拦截器根本不会执行，内层方法只是在外层事务中普通执行，REQUIRES_NEW 被完全忽略。需要把该方法移到另一个 Bean 中，或注入自身代理、使用 `TransactionTemplate` 并设置 `PROPAGATION_REQUIRES_NEW` 来编程式控制。

**要点：**

1. **默认 REQUIRED**：内外同一事务，内层失败整体回滚。
2. **REQUIRES_NEW**：独立事务、独立连接。
3. **NESTED**：保存点，部分回滚。
4. **隔离级别**：DEFAULT 跟随数据库。

---

### 48. Spring Boot 自动配置原理

**频率：** 高

**题目：** Spring Boot 的自动配置是如何实现的？starter 是什么？如何自定义一个 starter？

**方案：**

1. **入口**：`@SpringBootApplication` = `@SpringBootConfiguration` + `@ComponentScan` + `@EnableAutoConfiguration`。后者通过 `@Import(AutoConfigurationImportSelector.class)` 加载候选自动配置类。
2. **候选清单**：Boot 2.7 之前读取 `META-INF/spring.factories`；**Boot 3** 读取 `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`，每行一个 `@AutoConfiguration` 类。
3. **条件装配**：自动配置类大量使用 `@ConditionalOnClass`（类路径存在才生效）、`@ConditionalOnMissingBean`（用户未自定义才生效，体现"约定优于配置，用户优先"）、`@ConditionalOnProperty`、`@ConditionalOnWebApplication`。
4. **配置绑定**：`@ConfigurationProperties(prefix = "xxx")` 把 `application.yml` 绑定到类型安全的配置对象。
```java
@AutoConfiguration
@ConditionalOnClass(SmsClient.class)
@EnableConfigurationProperties(SmsProperties.class)
public class SmsAutoConfiguration {
    @Bean @ConditionalOnMissingBean
    SmsClient smsClient(SmsProperties p) { return new SmsClient(p.endpoint(), p.apiKey()); }
}
```
5. **starter**：只是一个聚合依赖的空 jar（如 `spring-boot-starter-web` 引入 spring-webmvc、Jackson、内嵌 Tomcat），真正逻辑在 autoconfigure 模块。自定义 starter：`xxx-spring-boot-autoconfigure` + `xxx-spring-boot-starter`，并在 imports 文件中注册。排查用 `--debug` 查看 **Condition Evaluation Report**，或 Actuator `/actuator/conditions`。

**演进：**

1. **Spring Boot 1.x/2.x**：基于 spring.factories。
2. **Boot 2.7**：引入 `@AutoConfiguration` 与 imports 文件；**Boot 3.0** 移除 spring.factories 中自动配置的支持，基线升级到 Java 17 + Jakarta EE。
3. **Boot 3 AOT/Native**：构建期评估条件，生成优化后的 Bean 定义以支持 GraalVM。

**面试追问：**

1. **覆盖自动配置**：如何排除某个自动配置（`exclude`）？自定义 Bean 为何能覆盖默认 Bean？
   - **答**：可以用 `@SpringBootApplication(exclude = XxxAutoConfiguration.class)` 或配置 `spring.autoconfigure.exclude` 排除某个自动配置。自定义 Bean 能覆盖默认值是因为自动配置类在用户配置之后处理，其 Bean 方法大多带 `@ConditionalOnMissingBean`，检测到容器中已有用户定义的同类型 Bean 就不再创建默认 Bean。
2. **加载顺序**：`@AutoConfigureBefore/After` 的作用。
   - **答**：`@AutoConfigureBefore/After`（或 Boot 3 中 `@AutoConfiguration(before=..., after=...)`）控制自动配置类之间的处理顺序，例如保证 `DataSourceAutoConfiguration` 先于 JPA 配置处理，使后者的 `@ConditionalOnBean(DataSource.class)` 能正确判断。它们只对通过 `AutoConfiguration.imports` 加载的自动配置类有效，对普通 @Configuration 类无效。
3. **配置优先级**：命令行参数、环境变量、application-{profile}.yml 的覆盖顺序。
   - **答**：优先级从高到低大致为：命令行参数 > `SPRING_APPLICATION_JSON` > Java 系统属性 > OS 环境变量 > jar 外的 `application-{profile}.yml` > jar 外的 `application.yml` > jar 内的 `application-{profile}.yml` > jar 内的 `application.yml` > `@PropertySource` > 默认属性。即外部覆盖内部、profile 专属覆盖通用，所以运维可以用环境变量或启动参数覆盖打包好的配置。
4. **启动慢**：如何分析启动耗时（`ApplicationStartup`、懒加载 `spring.main.lazy-initialization`）？
   - **答**：可以设置 `BufferingApplicationStartup` 并通过 Actuator 的 `/actuator/startup` 端点查看每个步骤（如 Bean 实例化）的耗时，或用 `FlightRecorderApplicationStartup` 结合 JFR 分析，找出最慢的 Bean。优化手段包括开启 `spring.main.lazy-initialization=true`（代价是首个请求变慢且配置错误延后暴露）、缩小组件扫描范围、排除不需要的自动配置，以及使用 CDS/AOT 或 Native Image。

**要点：**

1. **@EnableAutoConfiguration**：导入候选配置类。
2. **Boot 3 imports 文件**：替代 spring.factories。
3. **@Conditional**：按类路径、Bean、属性条件装配。
4. **用户优先**：@ConditionalOnMissingBean 让自定义 Bean 覆盖默认。

---

<!-- #endregion -->

<!-- #region Java · 七、工程实践 (49–50) -->

### 49. Java 序列化与替代方案

**频率：** 中

**题目：** Java 原生序列化是如何工作的？`serialVersionUID` 有什么用？为什么不建议使用原生序列化？

**方案：**

1. **使用方式**：类实现 `Serializable` 标记接口，`ObjectOutputStream.writeObject` 写出对象图（包含类描述、字段值，递归处理引用），`transient` 和 static 字段不序列化。
2. **serialVersionUID**：反序列化时校验流中的 UID 与本地类是否一致，不一致抛 `InvalidClassException`。未显式声明时根据类结构自动计算，**加一个字段都会变化**，因此应显式声明 `private static final long serialVersionUID = 1L;`。
3. **反序列化不调用构造器**：通过第一个非 Serializable 父类的无参构造器创建对象，因此构造器中的校验会被绕过；可用 `readObject` 校验、`readResolve` 保护单例。
4. **安全问题**：反序列化不可信数据可触发 **gadget chain** 远程代码执行（Apache Commons Collections、WebLogic 等大量 CVE）。应使用 `ObjectInputFilter` 白名单或彻底弃用。
```java
ObjectInputFilter filter = ObjectInputFilter.Config.createFilter(
        "com.example.dto.*;java.base/*;!*");   // 只允许指定包
ois.setObjectInputFilter(filter);
```
5. **替代方案**：跨服务/持久化使用 JSON（Jackson）、Protobuf、Avro、Kryo/Hessian（RPC 框架常用）。Protobuf 体积小、速度快、有明确 schema 与向前兼容规则。

**演进：**

1. **Java 9（JEP 290）**：反序列化过滤器 `ObjectInputFilter`（亦回移到 8u121）。
2. **Java 16 record 序列化**：record 反序列化必须经过规范构造器，校验不会被绕过。
3. **Java 17（JEP 415）**：上下文相关的过滤器工厂；Oracle 长期计划逐步弱化原生序列化。

**面试追问：**

1. **父类未实现 Serializable**：父类字段如何处理？
   - **答**：父类未实现 Serializable 时，其字段不会被序列化，反序列化时会调用父类的无参构造器来初始化这些字段，得到默认值或构造器中设置的值。如果父类没有可访问的无参构造器，反序列化会抛 `InvalidClassException`；需要保留父类状态时可在子类的 `writeObject`/`readObject` 中手动处理。
2. **Externalizable**：与 Serializable 的区别？
   - **答**：Serializable 是标记接口，由 JVM 自动通过反射序列化所有非 transient 字段，反序列化不调用本类构造器。Externalizable 要求自己实现 `writeExternal`/`readExternal` 完全控制写入内容和格式，通常更紧凑高效，但反序列化时会先调用 public 无参构造器再调用 readExternal。
3. **单例被破坏**：反序列化如何破坏单例，`readResolve` 如何修复？枚举为何天然安全？
   - **答**：反序列化不经过构造器而是新建一个对象，所以每次反序列化都会得到一个新的单例实例。实现 `private Object readResolve() { return INSTANCE; }` 可以让反序列化结果替换为已有的单例；枚举的序列化只写入名称，反序列化时通过 `Enum.valueOf` 返回已有常量，且 JVM 禁止反射创建枚举实例，因此天然安全。
4. **Jackson 多态反序列化**：`enableDefaultTyping` 为什么也有安全风险？
   - **答**：`enableDefaultTyping`（新版为 `activateDefaultTyping`）会让 JSON 中携带类名，并按该类名实例化任意类型，攻击者可以指定 classpath 上的危险 gadget 类（如 JNDI、`TemplatesImpl` 相关类），在反序列化时触发远程代码执行，这正是众多 Jackson CVE 的根源。应使用 `@JsonTypeInfo(use = Id.NAME)` 加 `@JsonSubTypes` 白名单，或在必须用类名时配置严格的 `PolymorphicTypeValidator`。

**要点：**

1. **显式 UID**：避免类变化导致不兼容。
2. **绕过构造器**：反序列化不执行构造器校验。
3. **安全风险**：不要反序列化不可信数据，或使用白名单过滤器。
4. **替代**：JSON/Protobuf 等跨语言格式。

---

### 50. 单例模式与双重检查锁

**频率：** 高

**题目：** 请写一个线程安全的单例模式。双重检查锁为什么需要 volatile？还有哪些实现方式？

**方案：**

1. **饿汉式**：类加载时创建，由类初始化的线程安全保证，简单但不能懒加载。
2. **双重检查锁（DCL）**：
```java
public final class Config {
    private static volatile Config instance;   // 必须 volatile
    private Config() {}
    public static Config getInstance() {
        Config local = instance;               // 减少 volatile 读次数
        if (local == null) {
            synchronized (Config.class) {
                local = instance;
                if (local == null) instance = local = new Config();
            }
        }
        return local;
    }
}
```
3. **为何需要 volatile**：`new Config()` 分三步——分配内存、执行构造器、把引用赋给 instance。后两步可能被**重排序**，另一个线程在第一次检查时看到非 null 但**未初始化完成**的对象。volatile 禁止该重排并保证可见性（Java 5 JSR-133 之后才有效）。
4. **静态内部类（Holder）**：利用类的懒初始化与 `<clinit>` 线程安全，无锁且懒加载，推荐。
```java
private static class Holder { static final Config INSTANCE = new Config(); }
public static Config getInstance() { return Holder.INSTANCE; }
```
5. **枚举单例**：`enum Config { INSTANCE; }`——《Effective Java》推荐，天然防**反射**（`Constructor.newInstance` 对枚举抛异常）和**反序列化**破坏。其他实现需在构造器中检查已存在实例、并实现 `readResolve`。

**演进：**

1. **Java 5 之前**：DCL 即使加 volatile 也不安全（旧内存模型）。
2. **Java 5+**：volatile 语义增强，DCL 可用；Holder 与 enum 成为主流写法。
3. **依赖注入时代**：业务代码中单例通常交给 Spring 容器（默认 singleton 作用域）管理，手写单例主要用于基础工具类；Java 25 起还有预览的 `StableValue`（JEP 502）用于延迟初始化常量。

**面试追问：**

1. **去掉第二次判空会怎样**：多个线程排队进入同步块后重复创建。
   - **答**：多个线程同时通过第一次空检查后在锁上排队，第一个线程创建实例释放锁后，后面的线程进入同步块若不再检查，就会各自再创建一个新实例，破坏单例并覆盖之前的引用。第二次检查保证只有第一个进入的线程真正执行创建，第一次检查则是为了实例创建后避免每次都加锁。
2. **反射破坏单例**：如何防御？
   - **答**：反射可以通过 `setAccessible(true)` 调用私有构造器创建新实例，防御方法是在构造器中检查实例已存在时抛异常（但对抢先在初始化前反射调用的情况仍有漏洞）。最可靠的是使用枚举单例，因为 JVM 在 `Constructor.newInstance` 中禁止反射创建枚举，并且天然防御序列化破坏。
3. **Spring 单例 vs GoF 单例**：作用范围不同（每个容器一个 vs 每个 ClassLoader 一个）。
   - **答**：GoF 单例保证在一个 ClassLoader 中只有一个实例，由类自身通过私有构造器和静态方法强制控制。Spring 单例是每个 IoC 容器中一个 Bean 名称对应一个实例，由容器管理生命周期，同一个类可以注册多个不同名称的 Bean，多个容器也会各有一份，并且它对测试和依赖注入更友好。
4. **单例的缺点**：全局状态、难以测试、隐藏依赖。
   - **答**：单例本质是全局可变状态，任何地方都能访问和修改，导致隐式耦合和难以推理的副作用，并发下还需要额外保证线程安全。通过静态方法获取依赖会隐藏类的真实依赖，难以 mock 和替换，测试之间还会互相污染状态；更好的做法是把对象交给 DI 容器管理为单例作用域并通过构造器注入。

**要点：**

1. **DCL + volatile**：防止指令重排导致半初始化对象。
2. **Holder**：懒加载 + 无锁，推荐。
3. **枚举**：防反射与反序列化。
4. **优先容器管理**：业务中让 DI 容器管理单例。

---

<!-- #endregion -->

<!-- #region Python · 一、语言基础 (51–58) -->

### 51. 可变/不可变对象与参数传递

**频率：** 高

**题目：** Python 的参数传递是值传递还是引用传递？可变与不可变对象在函数内被修改时表现有何不同？

**方案：**

1. **一切皆对象、变量是名字**：Python 变量只是绑定到对象的**名字（引用）**，赋值 `a = b` 不复制对象，只让两个名字指向同一对象。参数传递是 **「传对象引用」（call by sharing）**：形参获得实参所指对象的引用副本。

2. **不可变对象**：`int`、`float`、`str`、`tuple`、`frozenset`、`bytes` 不可原地修改。函数内 `x += 1` 实际是创建新对象并**重绑定局部名字**，调用方的名字不受影响。

3. **可变对象**：`list`、`dict`、`set`、自定义类实例可原地修改。函数内 `lst.append(1)` 会被调用方看到；但 `lst = [1]` 只是重绑定局部名字，调用方不变。

```python
def f(nums: list[int], n: int) -> None:
    nums.append(4)   # 原地修改，调用方可见
    nums = [0]       # 重绑定局部名，调用方不可见
    n += 1           # 新 int 对象，调用方不可见

a, k = [1, 2, 3], 10
f(a, k)
print(a, k)  # [1, 2, 3, 4] 10
```

4. **`+=` 的陷阱**：对 list，`+=` 调用 `__iadd__` 原地扩展；对 tuple 则创建新对象。经典怪题 `t = ([],); t[0] += [1]` 会**先原地修改成功再抛 TypeError**，因为第二步对元组项赋值失败。

**演进：**

1. **语义始终未变**：从 Python 2 到 3.13，「传对象引用」语义从未改变，变化的是工具链：类型注解（`Sequence[int]` 而非 `list[int]`）可表达「我不改你的参数」。

2. **不可变工具增强**：`tuple`、`frozenset` 之外，`dataclass(frozen=True)`（3.7）、`types.MappingProxyType` 提供只读视图，3.13 新增 `copy.replace()` 便于对不可变对象做「改一份副本」。

**面试追问：**

1. **为什么 tuple 里的 list 能改**：不可变指的是容器持有的引用不变，不是被引用对象不可变。
   - **答**：因为 tuple 的不可变只保证它持有的引用不能被重新绑定，被引用的 list 本身仍是可变对象，所以可以原地修改其内容。

2. **如何防止函数修改入参**：传副本（`list(a)`）、传 tuple，或在类型签名中用 `Sequence`/`Mapping` 只读协议。
   - **答**：在调用边界做防御：传副本（`list(a)`、`copy.deepcopy`）或不可变类型（tuple、`frozenset`、`types.MappingProxyType`），并用 `Sequence`/`Mapping` 注解让类型检查器拦截修改调用。原因是 Python 按对象引用传参，函数拿到的是同一个对象。

3. **`t[0] += [1]` 为什么既报错又生效**：拆解为 `__getitem__` → `__iadd__` → `__setitem__` 三步说明。
   - **答**：`t[0] += [1]` 先 `__getitem__` 取出 list，再调 `list.__iadd__` 原地扩展（此时已生效），最后执行 `t.__setitem__(0, ...)` 把结果写回 tuple 时抛 `TypeError`，所以报错时修改已经发生。

**要点：**

1. **传递方式**：Python 是 call by sharing，既非纯值传递也非 C++ 式引用传递。

2. **区分修改与重绑定**：原地修改对调用方可见，重绑定不可见。

3. **不可变的含义**：不可变是指对象自身状态，容器内引用的对象可能可变。

4. **`+=` 依类型而异**：可变类型原地修改，不可变类型产生新对象。

---

### 52. `is` vs `==` 与小整数/字符串驻留

**频率：** 高

**题目：** `is` 和 `==` 有什么区别？为什么 `a = 256; b = 256; a is b` 为 True，而 257 有时为 False？

**方案：**

1. **身份 vs 相等**：`is` 比较**对象身份**（CPython 中即内存地址，`id()`），不可重载；`==` 调用 `__eq__` 比较**值**，可自定义。

2. **小整数缓存**：CPython 启动时预分配 **[-5, 256]** 的 int 对象，所有该范围的整数都复用同一对象，所以 `256 is 256` 恒为 True。257 超出范围，运行时各自创建，`is` 结果取决于实现。

3. **编译期常量合并**：同一代码块（同一模块或函数）里的相同常量会被编译器合并进 `co_consts`，因此脚本里 `a = 257; b = 257; a is b` 常为 True，而 REPL 中逐行输入则为 False——**不要依赖这种行为**。

4. **字符串驻留**：形如标识符的字符串字面量（仅字母数字下划线）会被自动驻留；运行时拼接的字符串不会。可用 `sys.intern(s)` 手动驻留，用于大量重复 key 的场景以节省内存、加速字典比较。

```python
import sys
s1 = "".join(["hello", "_world"])
s2 = "hello_world"
print(s1 == s2, s1 is s2)              # True False
print(sys.intern(s1) is sys.intern(s2))  # True
```

5. **唯一正确用 `is` 的场景**：与单例比较——`None`、`True/False`、`Ellipsis`、自定义哨兵对象。PEP 8 要求 `if x is None`。

**演进：**

1. **3.8 起 SyntaxWarning**：对字面量使用 `is`（如 `x is 1`）会触发 `SyntaxWarning`，提醒开发者误用。

2. **3.12 永生对象（PEP 683）**：`None`、小整数、驻留字符串等成为 immortal 对象，引用计数不再变化，为多解释器和 free-threading 铺路，但 `is` 语义不变。

**面试追问：**

1. **为什么 `x == None` 不推荐**：`__eq__` 可被重载返回任意值（如 NumPy 返回数组），`is None` 不可欺骗且更快。
   - **答**：`__eq__` 可被任意重载（NumPy 返回逐元素数组、ORM 返回表达式对象），结果未必是 bool；`None` 是单例，`is None` 只比较身份，无法被欺骗，且省去方法调用更快（PEP 8 也要求这样写）。

2. **`id()` 相同一定是同一对象吗**：仅在两对象生命周期重叠时成立；对象回收后地址可复用。
   - **答**：不一定：`id()` 只在对象存活期间唯一（CPython 中是内存地址），对象释放后地址可被新对象复用，所以只有两者生命周期重叠时相同 `id` 才代表同一对象，例如 `id([]) == id([])` 可能为 True。

3. **驻留的适用场景**：解析大量重复字段名的 JSON/CSV 时 `sys.intern` 的收益。
   - **答**：当大量重复字符串长期驻留内存时（如解析百万行 JSON/CSV 的相同字段名或枚举值），`sys.intern` 让它们共享同一个对象，既省内存又让 dict key 比较退化为指针比较；代价是驻留表查找开销，短生命周期或重复少的字符串不划算。

**要点：**

1. **语义区别**：`is` 比身份，`==` 比值。

2. **缓存是实现细节**：小整数缓存与字符串驻留是 CPython 实现细节，业务代码不可依赖。

3. **单例比较用 `is`**：`None`/哨兵对象用 `is`，其余一律用 `==`。

---

### 53. 深拷贝与浅拷贝

**频率：** 高

**题目：** 浅拷贝和深拷贝有什么区别？`copy.deepcopy` 如何处理循环引用，自定义类如何控制拷贝行为？

**方案：**

1. **赋值不是拷贝**：`b = a` 只是多了一个名字。

2. **浅拷贝**：创建新容器，但元素仍是**原对象的引用**。方式：`list(a)`、`a[:]`、`a.copy()`、`dict(d)`、`copy.copy(x)`。修改嵌套的可变元素会影响原对象。

3. **深拷贝**：`copy.deepcopy(x)` 递归复制所有可变子对象。它维护一个 **`memo` 字典（id → 新对象）**，既避免重复拷贝共享子对象，也能正确处理循环引用。

```python
import copy
a = [[1, 2], [3]]
s = copy.copy(a)
d = copy.deepcopy(a)
a[0].append(99)
print(s[0], d[0])   # [1, 2, 99] [1, 2]

x = []; x.append(x)            # 自引用
y = copy.deepcopy(x)
print(y[0] is y)               # True，循环结构被保留
```

4. **自定义拷贝**：实现 `__copy__(self)` 与 `__deepcopy__(self, memo)`；未实现时 `copy` 模块走 `__reduce_ex__` 协议（与 pickle 相同）。不可变对象（int、str、元素均不可变的 tuple）深拷贝直接返回自身。

5. **性能**：`deepcopy` 是纯 Python 递归，开销大；高频场景考虑不可变数据结构，或 `json`/`pickle` 往返、手写复制函数。

**演进：**

1. **`copy.replace()`（3.13）**：为 dataclass、namedtuple、datetime 等提供统一的「复制并修改字段」接口，对象可通过 `__replace__` 支持。

2. **不可变优先的风格**：随 `frozen` dataclass 与类型检查普及，越来越多代码通过不可变数据避免深拷贝需求。

**面试追问：**

1. **`[[0]*3]*3` 的坑**：外层乘法复制的是同一个内层列表的引用，应用 `[[0]*3 for _ in range(3)]`。
   - **答**：外层乘法复制的是同一个内层 list 的引用，三行其实是同一对象，改 `a[0][0]` 三行都变；列表推导式每次迭代都新建内层列表，因此彼此独立。

2. **哪些对象无法深拷贝**：持有锁、文件句柄、socket、生成器的对象会报错或行为异常。
   - **答**：持有操作系统资源或执行状态的对象无法被有意义地复制：锁、生成器、socket 等会直接抛 `TypeError: cannot pickle ...`，文件句柄在逻辑上也不可复制；解决办法是实现 `__deepcopy__`（或 `__getstate__`/`__setstate__`）跳过或重建这些资源。

3. **memo 的作用**：除循环引用外，还保证共享子对象在副本中仍共享。
   - **答**：`memo` 是从原对象 `id` 到副本的字典，`deepcopy` 遇到已拷贝过的对象直接返回其副本，因此既能终止循环引用的无限递归，又能保持对象图的共享结构（原来两个字段指向同一子对象，副本中仍指向同一个副本）。

**要点：**

1. **浅拷贝只复制一层**：嵌套可变对象仍共享。

2. **deepcopy 用 memo**：递归复制并处理循环引用。

3. **可定制**：通过 `__copy__`/`__deepcopy__` 控制行为。

4. **成本意识**：深拷贝昂贵，优先考虑不可变设计。

---

### 54. 可变默认参数陷阱

**频率：** 高

**题目：** 下面的函数调用多次后会出现什么问题？为什么？如何修复？`def add(x, items=[]): items.append(x); return items`

**方案：**

1. **现象**：连续调用 `add(1)`、`add(2)` 得到 `[1]`、`[1, 2]`——默认列表在多次调用间被共享。

2. **根因**：**默认值在 `def` 语句执行时（函数定义时）只求值一次**，存放在 `func.__defaults__` 元组里。之后每次调用不传参时复用同一个对象。

3. **标准修复**：用 `None` 作哨兵，在函数体内创建新对象。

```python
def add(x: int, items: list[int] | None = None) -> list[int]:
    if items is None:
        items = []
    items.append(x)
    return items

print(add.__defaults__)  # (None,)
```

4. **当 `None` 是合法值时**：使用模块级哨兵 `_MISSING = object()` 区分「未传」与「传了 None」。

5. **有意利用**：该特性偶尔被用作简易缓存（`def fib(n, _cache={})`），但可读性差，应改用 `functools.cache`。同理，`def f(ts=time.time())` 的默认时间戳只在定义时计算一次。

**演进：**

1. **语言层面未改**：Python 一直保持「定义时求值」，PEP 671（延迟绑定默认参数 `=>`）曾被提出但未被接受。

2. **工具补位**：Pylint `W0102`、flake8-bugbear `B006`、Ruff 默认规则都能静态检出；dataclass 对可变默认值直接报错并要求 `field(default_factory=list)`。

**面试追问：**

1. **dataclass 如何处理**：为何 `items: list = []` 会抛 `ValueError`，`default_factory` 如何解决。
   - **答**：dataclass 在类创建时发现 `list`/`dict`/`set` 等不可哈希的默认值就抛 `ValueError`（3.11 起以「不可哈希」为判定标准），因为默认值会被所有实例共享；`field(default_factory=list)` 在每次 `__init__` 时调用工厂创建新对象。

2. **如何查看默认值**：`__defaults__` 与 `__kwdefaults__` 的区别。
   - **答**：`__defaults__` 是按顺序存放位置参数默认值的 tuple，`__kwdefaults__` 是存放 keyword-only 参数（`*` 之后）默认值的 dict；二者都在 `def` 执行时求值一次，所以能通过它们看到被累积修改的可变默认值。

3. **类属性的同类陷阱**：类体中 `items = []` 被所有实例共享，与默认参数原理类似。
   - **答**：类体中的 `items = []` 只在类定义时执行一次，是类属性，所有实例通过属性查找共享它，`self.items.append()` 改的是同一个 list；应在 `__init__` 中写 `self.items = []`。

**要点：**

1. **定义时求值**：默认参数只在 `def` 执行时求值一次。

2. **None 哨兵**：可变默认值统一用 `None` 并在函数体内初始化。

3. **静态检查**：交给 linter（B006）自动拦截。

---

### 55. LEGB 作用域、闭包与 `nonlocal`

**频率：** 高

**题目：** 讲讲 Python 的 LEGB 作用域规则。闭包是怎么捕获变量的？`global` 和 `nonlocal` 分别解决什么问题？

**方案：**

1. **LEGB 查找顺序**：名字查找依次为 **Local → Enclosing（外层函数）→ Global（模块）→ Built-in**。注意 `if`/`for` 不创建作用域，只有函数、类、模块（以及推导式的迭代变量）才创建。

2. **编译期确定作用域**：函数体中**只要对某名字赋值，它就被编译器视为局部变量**。因此先读后写会抛 `UnboundLocalError`。

3. **`global` / `nonlocal`**：`global x` 让赋值作用于模块级变量；`nonlocal x` 让赋值作用于最近外层函数的变量，是写闭包计数器的必需品。

```python
def counter():
    count = 0
    def inc() -> int:
        nonlocal count      # 没有这行会 UnboundLocalError
        count += 1
        return count
    return inc

c = counter()
c(); print(c(), c.__closure__[0].cell_contents)  # 2 2
```

4. **闭包实现**：被内层函数引用的外层变量存放在 **cell 对象**中，通过 `__closure__` 访问。闭包捕获的是**变量（cell）而非值**，这导致晚绑定问题：`[lambda: i for i in range(3)]` 全部返回 2，修复用默认参数 `lambda i=i: i`。

5. **类作用域特殊**：类体不是外层作用域，方法里不能直接访问类变量名，必须用 `self.x` 或 `Cls.x`。

**演进：**

1. **Python 3 引入 `nonlocal`（PEP 3104）**：此前只能用可变容器（`count = [0]`）绕过。

2. **推导式作用域**：Python 3 让列表推导拥有独立作用域，循环变量不再泄漏；3.12（PEP 709）将推导式**内联**执行提升性能，但保留作用域隔离语义。

**面试追问：**

1. **`UnboundLocalError` 成因**：为什么 `x = 1; def f(): print(x); x = 2` 报错。
   - **答**：作用域在编译期决定：函数内任何位置对 `x` 赋值，`x` 就是整个函数的局部变量，所以 `print(x)` 读到的是尚未绑定的局部 `x`，抛 `UnboundLocalError`；要修改外层变量需声明 `global`/`nonlocal`。

2. **晚绑定修复**：默认参数、`functools.partial` 两种方式。
   - **答**：闭包在调用时才按名字查找变量，循环结束后都看到最后的值；`lambda i=i: i` 利用默认参数在定义时求值捕获当前值，`functools.partial(f, i)` 在创建时把当前值绑定为参数，后者更清晰且不会被调用者误传参覆盖。

3. **闭包与对象的取舍**：何时闭包替代小类，何时应当用类。
   - **答**：单一行为、少量状态（计数器、回调、装饰器）时闭包更简洁；当多个操作共享状态、需要可检查/可序列化/可测试、或需要继承和 `__repr__` 时应使用类（或 dataclass）。

**要点：**

1. **LEGB**：作用域查找顺序 L→E→G→B。

2. **赋值即局部**：作用域在编译期由赋值语句决定。

3. **改外层用 nonlocal**：修改外层函数变量用 `nonlocal`，模块变量用 `global`。

4. **闭包捕获变量**：闭包捕获的是 cell，存在晚绑定。

---

### 56. `*args`/`**kwargs` 与参数种类

**频率：** 高

**题目：** `*args` 和 `**kwargs` 是什么？Python 函数一共有哪几种参数，`/` 与 `*` 在签名中代表什么？

**方案：**

1. **五类参数**：完整签名顺序为 **仅位置参数 `/` → 位置或关键字参数 → `*args` → 仅关键字参数 → `**kwargs`**。

```python
def f(a, b, /, c, *args, d, e=5, **kwargs): ...
#     ^仅位置   ^均可  ^多余位置  ^仅关键字    ^多余关键字

f(1, 2, 3, 4, d=6, z=7)   # args=(4,), kwargs={'z': 7}
```

2. **收集与解包**：定义处 `*args` 把多余位置参数收集成 **tuple**，`**kwargs` 收集成 **dict**；调用处 `f(*seq, **mapping)` 则是解包。也可用于字面量合并：`[*a, *b]`、`{**d1, **d2}`。

3. **仅关键字参数**：裸 `*` 之后的参数必须用关键字传入，适合布尔开关等防误传场景：`def connect(host, *, timeout=5, ssl=True)`。

4. **仅位置参数（`/`）**：调用者不能按名字传，使库作者将来可以自由重命名形参，也允许 `**kwargs` 中出现同名 key。内置函数（如 `len(obj, /)`）早就是这种语义。

5. **装饰器与转发**：`def wrapper(*args, **kwargs): return func(*args, **kwargs)` 是透明转发参数的惯用法；用 `ParamSpec` 可保留其类型签名。

**演进：**

1. **3.0 仅关键字参数（PEP 3102）**，**3.5 多重解包（PEP 448）**，**3.8 仅位置参数 `/`（PEP 570）**。

2. **类型化 kwargs**：3.10 `ParamSpec`（PEP 612）用于装饰器签名转发；3.12 `Unpack[TypedDict]`（PEP 692）可精确标注 `**kwargs` 的键和类型。

**面试追问：**

1. **`def f(*, a)` 与 `def f(a, /)` 的使用场景**：分别保护什么 API 演进需求。
   - **答**：`def f(*, a)` 强制关键字传参，调用点可读，以后可自由调整参数顺序或插入新参数而不破坏调用者；`def f(a, /)` 强制仅位置传参，参数名不属于公共 API，以后改名不会破坏调用者，也允许 `**kwargs` 接收同名关键字。

2. **kwargs 顺序**：3.6+ 起 `**kwargs` 保留调用时的关键字顺序（PEP 468）。
   - **答**：是的，自 3.6 起（PEP 468）`**kwargs` 按调用时书写的关键字顺序保存，这依赖于 dict 的插入有序实现，使按参数顺序构建查询串、`OrderedDict(a=1, b=2)` 等写法变得可靠。

3. **如何给 `**kwargs` 加类型**：`**kwargs: int` 与 `**kwargs: Unpack[Opts]` 的区别。
   - **答**：`**kwargs: int` 表示每个关键字参数的值都是 `int`（kwargs 类型为 `dict[str, int]`）；`**kwargs: Unpack[Opts]`（PEP 692，3.12）配合 `TypedDict` 为每个关键字指定名字和各自类型，并可用 `NotRequired` 标记可选项，精确得多。

**要点：**

1. **收集类型**：`*args` 是 tuple，`**kwargs` 是 dict。

2. **`/` 与 `*`**：`/` 之前仅位置，`*` 之后仅关键字。

3. **API 设计**：用仅关键字参数提升可读性，用仅位置参数保留重命名自由。

---

### 57. 切片机制

**频率：** 中

**题目：** Python 切片 `s[a:b:c]` 的语义是什么？切片是否会复制数据？自定义类如何支持切片？

**方案：**

1. **基本语义**：`s[start:stop:step]` 左闭右开，缺省值依 step 正负决定；负索引从末尾计数；**越界不报错**而是自动截断（`[1,2][5:]` 返回 `[]`）。`s[::-1]` 是反转的惯用法。

2. **切片对象**：`s[1:5:2]` 实际调用 `s.__getitem__(slice(1, 5, 2))`。`slice.indices(len)` 可把它归一化为具体的 `(start, stop, step)`。

```python
class Ring:
    def __init__(self, data: list[int]) -> None:
        self._d = data
    def __getitem__(self, key: int | slice):
        if isinstance(key, slice):
            return [self._d[i] for i in range(*key.indices(len(self._d)))]
        return self._d[key % len(self._d)]

print(Ring([1, 2, 3, 4])[::2], Ring([1, 2, 3])[5])  # [1, 3] 3
```

3. **复制与否**：对 `list`/`str`/`tuple`，切片产生**浅拷贝的新对象**，O(k)；对 `memoryview`、NumPy 数组，切片是**视图**，不复制底层缓冲。处理大二进制数据时用 `memoryview(buf)[a:b]` 避免拷贝。

4. **切片赋值与删除**：`lst[1:3] = [7, 8, 9]` 可改变长度；扩展切片（step≠1）赋值要求长度相等；`del lst[::2]` 删除偶数位。

**演进：**

1. **Python 3 统一协议**：移除了 Python 2 的 `__getslice__`，统一走 `__getitem__(slice)`。

2. **3.12 起 slice 可哈希**：slice 对象支持哈希，可作为字典 key 或用于缓存。

**面试追问：**

1. **`a[:] = b` 与 `a = b[:]` 的区别**：前者原地替换内容（其他引用可见），后者重绑定。
   - **答**：`a[:] = b` 通过 slice 赋值原地替换 a 的内容，对象 `id` 不变，所有引用该列表的变量都能看到变化；`a = b[:]` 先创建 b 的浅拷贝，再把名字 a 重新绑定到新列表，原列表不受影响。

2. **大文件/字节流切片优化**：为何 `bytes` 切片在循环中会造成 O(n²) 拷贝，`memoryview` 如何解决。
   - **答**：`bytes` 切片每次都会复制数据，循环中 `buf = buf[n:]` 反复复制剩余部分，总代价 O(n²)；`memoryview(buf)[n:]` 只创建共享底层缓冲区的视图，零拷贝，切片为 O(1)。

3. **`itertools.islice`**：对迭代器/生成器做惰性切片。
   - **答**：`itertools.islice(it, start, stop, step)` 惰性地从迭代器取元素，不需要 `__getitem__`，也不会物化整个序列，适合生成器或无限流；但它不支持负索引，并且会消费底层迭代器。

**要点：**

1. **左闭右开且越界安全**：切片越界自动截断。

2. **内置序列切片会复制**：`memoryview`/NumPy 返回视图。

3. **自定义切片**：在 `__getitem__` 里处理 `slice` 对象并用 `indices()` 归一化。

---

### 58. 推导式 vs 生成器表达式

**频率：** 高

**题目：** 列表推导式与生成器表达式有什么区别？在什么场景该用哪一个？

**方案：**

1. **语法差异**：`[x*x for x in it]` 立即构建完整列表；`(x*x for x in it)` 返回**惰性生成器**，按需逐个产出。还有集合推导 `{...}` 与字典推导 `{k: v ...}`。

2. **内存**：列表推导占用 O(n) 内存；生成器表达式占用 O(1)，适合大数据流或无限序列。

```python
import sys
lst = [i for i in range(1_000_000)]
gen = (i for i in range(1_000_000))
print(sys.getsizeof(lst), sys.getsizeof(gen))  # ~8 MB vs ~200 B
total = sum(i * i for i in range(10**7))        # 作为唯一参数时可省括号
```

3. **一次性消费**：生成器只能迭代一次，第二次迭代为空；需要多次访问、`len()`、索引时必须用列表。

4. **速度**：数据量小且要完整结果时，列表推导通常更快（无逐项挂起/恢复开销）。`any()`/`all()` 配合生成器表达式可**短路**，避免计算全部元素。

5. **可读性**：推导式超过两层嵌套或带复杂条件时，改写为普通循环或辅助函数。推导式不应用于副作用（`[print(x) for x in xs]` 是反模式）。

**演进：**

1. **Python 3 作用域隔离**：推导式循环变量不再泄漏到外层作用域。

2. **3.12 推导式内联（PEP 709）**：列表/字典/集合推导不再创建隐藏函数对象，速度最高提升约 2 倍；生成器表达式仍是独立的帧。

3. **海象运算符（3.8）**：`[y for x in xs if (y := f(x)) > 0]` 避免重复计算。

**面试追问：**

1. **惰性求值的陷阱**：生成器表达式中 `for` 子句的第一个可迭代对象立即求值，其余部分延迟，结合晚绑定可能导致意外结果。
   - **答**：生成器表达式创建时只立即求值最外层 `for` 的可迭代对象，其他 `for` 子句、`if` 条件和元素表达式里的变量都在迭代时才查找，因此在创建和消费之间修改了这些变量，结果会使用新值。

2. **`sum([..])` vs `sum(..)`**：二者内存与速度的差异。
   - **答**：`sum(..)` 用生成器只需 O(1) 额外内存，`sum([..])` 先构建完整列表需 O(n) 内存，但在 CPython 中对中小数据往往略快（列表推导式循环开销更小、无生成器帧切换）；大数据或内存敏感时选生成器。

3. **生成器表达式何时抛异常**：在消费时而非创建时（除第一个迭代源外）。
   - **答**：异常在消费时才抛出，因为元素表达式和条件都是惰性执行的；唯一例外是最外层可迭代对象在创建时就求值，所以 `(x for x in 1)` 立即抛 `TypeError`，而 `(1/0 for x in range(3))` 要到 `next()` 时才抛。

**要点：**

1. **惰性 vs 立即**：生成器表达式惰性、一次性；列表推导立即、可复用。

2. **按需选择**：大数据/流式/短路用生成器，需要多次访问用列表。

3. **保持简洁**：推导式不做副作用、不过度嵌套。

---

<!-- #endregion -->

<!-- #region Python · 二、内置数据结构 (59–64) -->

### 59. list 与 tuple 的底层实现与复杂度

**频率：** 高

**题目：** list 和 tuple 在 CPython 中是怎么实现的？常见操作的时间复杂度是多少？什么时候该用 tuple？

**方案：**

1. **list 是动态数组**：内部是 `PyObject*` 指针数组，带**过度分配**（增长因子约 1.125 加常数），使 `append` 摊还 O(1)。元素存的是指针，因此 list 可混存任意类型。

2. **复杂度**：索引/赋值 O(1)；`append`/`pop()` 摊还 O(1)；`insert(0, x)`/`pop(0)` O(n)（需整体移动）；`x in lst` O(n)；`sort` 为 Timsort O(n log n)（3.11 起改进为 Powersort 归并策略），对部分有序数据接近 O(n)。

```python
from collections import deque
q = deque()          # 需要两端 O(1) 进出时，不要用 list.pop(0)
q.append(1); q.appendleft(0); q.popleft()
```

3. **tuple 是定长数组**：创建后大小固定，不需要过度分配，内存更紧凑；小 tuple（长度 < 20）有空闲列表复用；常量 tuple 在编译期折叠进 `co_consts`。

4. **何时用 tuple**：表示**异构的固定记录**（如坐标 `(x, y)`）、作为 dict key 或 set 元素（要求元素也可哈希）、函数多返回值、表达「此数据不会被修改」的意图。

**演进：**

1. **命名元组与 dataclass**：从裸 tuple 演进到 `namedtuple`/`typing.NamedTuple`，再到 `dataclass(slots=True, frozen=True)`，可读性逐步提升。

2. **类型注解**：3.9（PEP 585）起可直接写 `list[int]`、`tuple[int, ...]`，无需 `typing.List`。

**面试追问：**

1. **为什么 tuple 比 list 更快创建**：常量折叠、空闲列表、无需过度分配。
   - **答**：常量 tuple 字面量在编译期被折叠成单个常量直接加载；CPython 为小 tuple 维护按长度划分的 free list 复用内存；tuple 大小固定、一次分配且元素内联在对象中，而 list 还需额外分配一个带过度分配的指针数组。

2. **`lst * n` 与 `lst += other` 的复杂度**：分别为 O(n·len) 与摊还 O(len(other))。
   - **答**：`lst * n` 要创建并复制 n·len(lst) 个引用，是 O(n·len)；`lst += other` 调用 `list.extend` 原地追加，因过度分配策略摊还 O(len(other))，而 `lst = lst + other` 会复制出整个新列表。

3. **tuple 一定可哈希吗**：仅当所有元素可哈希，`([1],)` 不可哈希。
   - **答**：不一定：tuple 的哈希由所有元素的哈希组合计算，任一元素不可哈希（如 list）时 `hash(([1],))` 就会抛 `TypeError`，因此也不能作 dict key 或 set 元素。

**要点：**

1. **list 是过度分配的动态数组**：尾部操作 O(1)，头部操作 O(n)。

2. **tuple 不可变且紧凑**：适合固定记录与哈希 key。

3. **队列用 deque**：两端操作选 `collections.deque`。

---

### 60. dict 的哈希实现与有序性

**频率：** 高

**题目：** Python dict 底层是怎么实现的？为什么从 3.7 开始 dict 保证插入有序？哈希冲突怎么处理？

**方案：**

1. **开放寻址哈希表**：CPython dict 使用**开放寻址**而非链表法。冲突时用 `perturb` 扰动的伪随机探测序列（`i = (5*i + 1 + perturb) & mask`，perturb 逐步右移）找下一个槽位，充分利用哈希高位。

2. **紧凑布局（3.6）**：拆成两部分：**稀疏的索引数组**（小整数，1/2/4/8 字节）+ **稠密的条目数组**（`hash, key, value` 按插入顺序追加）。这节省 20%–25% 内存，同时**天然保持插入顺序**。3.7 起有序被写入语言规范。

```text
indices: [None, 1, None, 0, None, 2, None, None]
entries: [(h_a, 'a', 1), (h_b, 'b', 2), (h_c, 'c', 3)]   # 插入顺序
```

3. **扩容与删除**：负载因子达到约 2/3 时扩容并重建索引；删除时在索引中留下 **DUMMY 墓碑**以保持探测链完整。

4. **键的要求**：key 必须可哈希，且满足 **`a == b` ⇒ `hash(a) == hash(b)`**。查找先比 hash 再比身份（`is`）最后比 `==`，所以 `float('nan')` 作 key 仍可通过身份命中。

5. **复杂度**：平均 O(1) 查找/插入/删除，最坏 O(n)。字符串哈希默认随机化（`PYTHONHASHSEED`）以抵御哈希碰撞 DoS。

**演进：**

1. **3.3 键共享字典（PEP 412）**：同类实例共享 key 表，显著降低对象内存。

2. **3.6 紧凑字典 → 3.7 有序成为规范**；3.9 加入 `|`/`|=` 合并运算符（PEP 584）。

3. **3.11+ 内联值**：实例属性值可直接存在对象中，进一步减少 `__dict__` 开销。

**面试追问：**

1. **还需要 `OrderedDict` 吗**：需要 `move_to_end`、顺序敏感的 `==` 比较时仍有用。
   - **答**：仍有价值：`OrderedDict` 提供 O(1) 的 `move_to_end` 和 `popitem(last=False)`，适合实现 LRU 等结构，并且它的 `==` 对顺序敏感，而普通 dict 比较忽略顺序、重排只能删除后重新插入。

2. **为什么 list 不能作 key**：可变对象哈希值会随内容变化，破坏表的不变量。
   - **答**：dict 依靠哈希值定位槽位，要求 key 的哈希在存活期间不变；list 可变，若哈希随内容变化，修改后会在错误的槽位查找而找不到，所以 list 设置 `__hash__ = None` 不可哈希，需要时改用 tuple。

3. **迭代时修改 dict**：为何抛 `RuntimeError: dictionary changed size during iteration`。
   - **答**：dict 迭代器记录创建时的大小并在每步检查，大小改变就抛 `RuntimeError`，因为插入/删除可能触发哈希表重建或条目移动，继续迭代会漏项或重复；应迭代 `list(d)` 快照，或先收集要改的 key 再修改。

**要点：**

1. **开放寻址 + 扰动探测**：CPython dict 不用链表法。

2. **紧凑结构带来有序**：索引数组 + 条目数组，3.7 起有序是语言保证。

3. **哈希契约**：相等的对象必须有相同哈希值。

4. **平均 O(1)**：最坏 O(n)，字符串哈希随机化防 DoS。

---

### 61. set 与可哈希对象：`__hash__` 与 `__eq__`

**频率：** 中

**题目：** set 的底层原理是什么？自定义类要放进 set 或作为 dict key 需要满足什么条件？

**方案：**

1. **set 实现**：同样是开放寻址哈希表，但只存 key，探测策略结合**线性探测 + 扰动**以提升缓存局部性；成员测试、添加、删除平均 O(1)。**set 不保证顺序**（与 dict 不同）。

2. **集合运算**：`|`、`&`、`-`、`^` 对应并、交、差、对称差，`issubset`/`<=` 判断包含。用 set 做去重和成员判断，比 list 的 O(n) 快几个数量级；去重且保序用 `list(dict.fromkeys(xs))`。

3. **可哈希契约**：对象需要 `__hash__` 且在生命周期内不变，并与 `__eq__` 一致。**只定义 `__eq__` 会让 `__hash__` 被隐式设为 `None`**，实例变得不可哈希。

```python
from dataclasses import dataclass

@dataclass(frozen=True)        # frozen + eq 会自动生成 __hash__
class Point:
    x: int
    y: int

pts = {Point(1, 2), Point(1, 2)}
print(len(pts))  # 1
```

4. **手写实现**：`def __hash__(self): return hash((self.x, self.y))`，参与哈希的字段必须是参与 `__eq__` 的字段的子集，且不可变。

5. **frozenset**：不可变集合，可哈希，可作为 dict key 或嵌套在 set 中。

**演进：**

1. **dataclass（3.7）简化契约**：`eq=True, frozen=True` 自动生成一致的 `__hash__`；`unsafe_hash=True` 用于特殊场景。

2. **类型系统支持**：`collections.abc.Hashable`、`typing` 中的 `AbstractSet` 让只读集合接口可表达。

**面试追问：**

1. **可变对象放进 set 后修改会怎样**：哈希值变了，对象「丢失」——查不到也删不掉。
   - **答**：set 按插入时的哈希把对象放入槽位，修改后哈希变了，查找会探测到错误位置，`in` 返回 False、`remove` 抛 `KeyError`，但对象仍占着原槽位；所以参与 `__hash__` 的字段必须不可变（如 `frozen=True` 的 dataclass）。

2. **`1`、`1.0`、`True` 放进同一个 set**：结果只有一个元素，因为它们相等且哈希相同。
   - **答**：结果是只有一个元素的 `{1}`：`1 == 1.0 == True` 且 `hash(1) == hash(1.0) == hash(True) == 1`，set 判定它们是同一元素并保留第一个插入的对象。

3. **为何 set 无序而 dict 有序**：set 未采用紧凑条目数组设计，优先查询性能。
   - **答**：dict 在 3.6 改为「稀疏索引表 + 紧凑条目数组」才按插入顺序保存，而 set 的主要操作是成员检测与集合运算，未采用该设计以保持缓存友好的探测和更快的并/交/差运算，所以迭代顺序取决于哈希与槽位，不应依赖。

**要点：**

1. **成员测试用 set**：平均 O(1)。

2. **`__eq__` 与 `__hash__` 成对**：只重写 `__eq__` 会让对象不可哈希。

3. **哈希字段不可变**：参与哈希的状态在对象存活期内不得改变。

---

### 62. collections 模块常用类型

**频率：** 高

**题目：** 介绍一下 `collections` 模块中常用的数据结构，以及它们各自适合的场景。

**方案：**

1. **`defaultdict`**：访问缺失 key 时调用工厂函数自动创建，适合分组/建图：`graph = defaultdict(list)`。注意仅 `d[k]` 触发，`d.get(k)` 不触发。

2. **`Counter`**：计数器，支持 `most_common(n)`、加减运算、`total()`（3.10）。

```python
from collections import Counter, defaultdict, deque

words = "a b a c b a".split()
print(Counter(words).most_common(2))   # [('a', 3), ('b', 2)]

groups: defaultdict[int, list[str]] = defaultdict(list)
for w in ["hi", "yo", "hey"]:
    groups[len(w)].append(w)

window = deque(maxlen=3)               # 固定窗口，自动丢弃最旧元素
for i in range(5): window.append(i)
print(window)                          # deque([2, 3, 4], maxlen=3)
```

3. **`deque`**：双端队列，基于块链表，两端 O(1)，支持 `maxlen` 与 `rotate`；但随机索引中间元素是 O(n)。是 BFS 与滑动窗口的标配。

4. **`namedtuple`**：轻量不可变记录，字段可按名访问，内存等同 tuple；`_replace`、`_asdict` 实用。

5. **`OrderedDict` 与 `ChainMap`**：`OrderedDict.move_to_end` + `popitem(last=False)` 可实现 LRU；`ChainMap` 把多个映射串成逻辑单一视图，适合配置层叠（命令行 > 环境变量 > 默认值）。

**演进：**

1. **抽象基类迁移**：`collections.Mapping` 等 ABC 在 3.3 移至 `collections.abc`，3.10 正式删除旧别名。

2. **类型化替代**：`typing.NamedTuple`（类语法 + 注解）和 dataclass 逐步取代 `namedtuple`；3.9 起 `defaultdict[int, list[str]]` 可直接做泛型注解。

**面试追问：**

1. **用 OrderedDict 手写 LRU**：`get` 时 `move_to_end`，超容量 `popitem(last=False)`。
   - **答**：继承或包装 `OrderedDict`：`get` 命中时 `move_to_end(key)` 标记为最近使用，`put` 时写入并 `move_to_end`，超过容量就 `popitem(last=False)` 弹出最久未使用项；这些操作都是 O(1)，因为 OrderedDict 内部用双向链表维护顺序。

2. **deque 线程安全吗**：`append`/`popleft` 在 CPython 中是原子的，但多步组合仍需锁，生产者-消费者推荐 `queue.Queue`。
   - **答**：单个 `append`/`popleft` 在 CPython 中是原子的，可跨线程使用，但「先检查长度再弹出」等复合操作有竞态；生产者-消费者应使用 `queue.Queue`，它内置锁、阻塞的 `get`/`put`、`maxsize` 背压和 `task_done`/`join`。

3. **Counter 的负数**：减法运算 `c1 - c2` 会丢弃非正计数，`subtract()` 则保留。
   - **答**：`c1 - c2` 与 `+`、`&`、`|` 等多重集运算会丢弃结果中计数 ≤ 0 的键；`c1.subtract(c2)` 原地相减并保留零和负数，适合记录余额或差额的场景。

**要点：**

1. **分组用 defaultdict**，**计数用 Counter**。

2. **队列/窗口用 deque**：两端 O(1)，可设 `maxlen`。

3. **配置层叠用 ChainMap**，**LRU 用 OrderedDict**（或直接 `functools.lru_cache`）。

---

### 63. heapq 堆与 Top-K

**频率：** 中

**题目：** Python 的 `heapq` 怎么用？如何实现最大堆、Top-K 和带优先级的任务队列？

**方案：**

1. **最小堆**：`heapq` 在普通 list 上维护**二叉最小堆**不变量（`a[k] <= a[2k+1]`、`a[2k+2]`）。`heappush`/`heappop` O(log n)，`heapify` O(n)，`a[0]` 是最小值。

2. **最大堆**：传统做法是存负值 `heappush(h, -x)`；对象则包装为 `(-priority, ...)`。

3. **Top-K**：`heapq.nlargest(k, it, key=...)` 内部维护大小为 k 的堆，O(n log k)；k 接近 n 时直接 `sorted` 更快，k=1 用 `max`。

```python
import heapq, itertools
from dataclasses import dataclass, field

@dataclass(order=True)
class Task:
    priority: int
    seq: int                                   # 打破平局，保证 FIFO 且不比较 payload
    payload: object = field(compare=False)

counter = itertools.count()
pq: list[Task] = []
heapq.heappush(pq, Task(2, next(counter), "write"))
heapq.heappush(pq, Task(1, next(counter), "read"))
print(heapq.heappop(pq).payload)               # read
```

4. **平局问题**：元组比较在优先级相同时会继续比较下一个元素，若 payload 不可比较会抛 `TypeError`，所以要插入单调递增序号。

5. **合并有序流**：`heapq.merge(*iterables)` 惰性合并多个已排序序列，适合外部排序、多路日志归并。

**演进：**

1. **3.14 公开最大堆 API**：新增 `heapify_max`、`heappush_max`、`heappop_max` 等函数，不再需要取负技巧。

2. **并发场景**：线程间优先级队列用 `queue.PriorityQueue`，asyncio 中用 `asyncio.PriorityQueue`，它们内部都基于 heapq。

**面试追问：**

1. **heapify 为何是 O(n)**：自底向上下沉，大部分节点高度很小。
   - **答**：heapify 从最后一个非叶节点往前做下沉，每个节点的代价与其高度成正比；约一半节点是叶子（高度 0），高度为 h 的节点约 n/2^(h+1) 个，Σ h·n/2^(h+1) 收敛为 O(n)，而逐个 push 是 O(n log n)。

2. **如何支持删除/更新优先级**：惰性删除（标记失效，弹出时跳过）。
   - **答**：heapq 不支持按值删除或调整优先级（需 O(n) 查找），常用惰性删除：用 dict 记录每个任务的有效条目，更新时把旧条目标记为 REMOVED 并 push 新条目，pop 时跳过失效条目；摊还仍为 O(log n)，代价是堆里有些垃圾。

3. **数据流中位数**：用一个最大堆 + 一个最小堆维护。
   - **答**：用最大堆（heapq 中存相反数）保存较小的一半、最小堆保存较大的一半，每次插入后重新平衡使两堆大小差不超过 1；中位数取最大堆堆顶或两个堆顶的平均，插入 O(log n)，查询 O(1)。

**要点：**

1. **heapq 是最小堆**：基于 list，push/pop O(log n)。

2. **Top-K 用 nlargest/nsmallest**：O(n log k)。

3. **平局加序号**：避免比较不可比较的 payload，并保证稳定顺序。

---

### 64. bisect 二分查找与有序序列

**频率：** 低

**题目：** `bisect` 模块提供了哪些能力？如何用它维护有序列表或做区间映射？

**方案：**

1. **核心函数**：`bisect_left(a, x)` 返回 x 可插入的最左位置（第一个 `>= x` 的下标）；`bisect_right`（即 `bisect`）返回第一个 `> x` 的下标。查找 O(log n)。

2. **有序插入**：`insort(a, x)` 先二分找位置 O(log n)，但 list 插入需移动元素，**整体是 O(n)**。频繁插入的大规模场景应使用 `sortedcontainers.SortedList`（第三方，近似 O(log n)）。

3. **区间映射**：经典用法是分数→等级、时间戳→分片。

```python
from bisect import bisect_right, bisect_left

def grade(score: int, cuts=(60, 70, 80, 90), letters="FDCBA") -> str:
    return letters[bisect_right(cuts, score)]

print([grade(s) for s in (33, 70, 89, 95)])  # ['F', 'C', 'B', 'A']

def contains(a: list[int], x: int) -> bool:
    i = bisect_left(a, x)
    return i < len(a) and a[i] == x
```

4. **key 参数**：3.10 起 `bisect` 系列支持 `key=`，可直接在对象列表上按字段二分，无需维护平行的键列表。注意 `key` 只作用于列表元素，查找值 x 需自己先转成 key。

**演进：**

1. **3.10 加入 `key` 参数**：此前需要单独维护一个 key 列表或包装类。

2. **生态补充**：对于需要频繁增删的有序集合，社区标准方案是纯 Python 实现的 `sortedcontainers`，性能常优于 C 扩展的平衡树。

**面试追问：**

1. **`bisect_left` 与 `bisect_right` 的区别**：在存在重复元素时分别落在哪里。
   - **答**：存在等于 x 的元素时，`bisect_left` 返回第一个等于 x 的位置（插在它们左侧），`bisect_right` 返回最后一个等于 x 之后的位置；二者之差就是 x 的出现次数，`bisect_left` 常用于判断存在性或求下界。

2. **用 bisect 求「最长递增子序列」**：耐心排序 O(n log n) 解法。
   - **答**：维护数组 `tails`，`tails[k]` 是长度为 k+1 的递增子序列的最小结尾；对每个数用 `bisect_left` 在 `tails` 中定位，替换该位置或追加到末尾，`len(tails)` 即 LIS 长度，因 `tails` 始终有序，总复杂度 O(n log n)（非严格递增用 `bisect_right`）。

3. **为什么 insort 是 O(n)**：查找快但插入需搬移。
   - **答**：`insort` 用二分 O(log n) 找到位置，但向 Python list 插入需要把后续元素整体后移，是 O(n)；频繁插入的有序集合可改用 `sortedcontainers.SortedList` 或堆。

**要点：**

1. **二分查找 O(log n)**：前提是序列已排序。

2. **insort 整体 O(n)**：大量动态插入换用 SortedList。

3. **区间查表**：bisect 是阈值映射的简洁实现。

---

<!-- #endregion -->

<!-- #region Python · 三、函数式与高级特性 (65–72) -->

### 65. 装饰器原理

**频率：** 高

**题目：** 装饰器的本质是什么？`@decorator` 语法糖展开后是什么？请手写一个计时装饰器。

**方案：**

1. **本质是高阶函数**：装饰器是接收一个可调用对象并返回（通常是新的）可调用对象的函数。`@deco` 放在 `def f` 上等价于 `f = deco(f)`，在**函数定义时（模块导入时）执行一次**。

2. **基于闭包**：内层 `wrapper` 通过闭包持有原函数，在调用前后插入逻辑——日志、计时、鉴权、重试、缓存。

```python
import functools, time
from collections.abc import Callable

def timed[**P, R](func: Callable[P, R]) -> Callable[P, R]:
    @functools.wraps(func)
    def wrapper(*args: P.args, **kwargs: P.kwargs) -> R:
        t0 = time.perf_counter()
        try:
            return func(*args, **kwargs)
        finally:
            print(f"{func.__qualname__} took {time.perf_counter() - t0:.4f}s")
    return wrapper

@timed
def work(n: int) -> int:
    return sum(range(n))
```

3. **叠加顺序**：`@a @b def f` 等价于 `f = a(b(f))`——**自下而上装饰，自外向内执行**。

4. **类装饰器与装饰类**：实现了 `__call__` 的类可作装饰器（适合需要状态的场景）；装饰器也可作用于类（如 `@dataclass`），接收类返回类。

5. **常见内置装饰器**：`@property`、`@staticmethod`、`@classmethod`、`@functools.cache`、`@contextlib.contextmanager`。

**演进：**

1. **2.4 函数装饰器（PEP 318）**，**3.0 类装饰器（PEP 3129）**，**3.9 放宽语法（PEP 614）**，允许任意表达式如 `@buttons[0].clicked`。

2. **类型保真**：3.10 `ParamSpec` + 3.12 泛型语法 `def timed[**P, R]`，让装饰后的函数在 IDE 和 mypy 中保留原签名。

**面试追问：**

1. **装饰器何时执行**：导入时执行带来的副作用（如注册路由），以及为何 Flask 的 `@app.route` 依赖这一点。
   - **答**：装饰器在 `def` 语句执行时（通常即模块导入时）立即运行，而不是在函数被调用时；Flask 的 `@app.route` 正是借此在导入时把视图注册进 URL map，所以视图模块必须被导入路由才生效，装饰器里的副作用也会在导入时触发。

2. **装饰异步函数**：`wrapper` 也必须是 `async def` 并 `await func(...)`，否则返回的是协程对象。
   - **答**：包装 `async def` 函数时 wrapper 也必须是 `async def` 并 `await func(*args, **kwargs)`，否则同步 wrapper 只拿到未执行的协程对象，计时、重试、try/except 都包不住真正的执行；可用 `inspect.iscoroutinefunction` 分别处理同步与异步。

3. **装饰器装饰方法**：`self` 如何经由 `*args` 正确传递。
   - **答**：函数是描述符，装饰器返回的 wrapper 也是普通函数，通过实例访问时同样会被绑定，所以 `obj.method(x)` 调用 `wrapper(obj, x)`，`self` 作为 `args[0]` 经 `*args` 原样传给原函数；若装饰器是没有 `__get__` 的类实例则不会绑定 `self`，需自行实现 `__get__`。

**要点：**

1. **语法糖**：`@deco` 等价于 `f = deco(f)`，导入时执行。

2. **闭包实现**：wrapper 闭包持有原函数。

3. **顺序**：自下而上装饰、自外向内调用。

4. **保留元信息**：始终使用 `functools.wraps`。

---

### 66. 带参数的装饰器与 `functools.wraps`

**频率：** 高

**题目：** 如何写一个带参数的装饰器（例如 `@retry(times=3)`）？`functools.wraps` 解决了什么问题？

**方案：**

1. **三层结构**：带参装饰器是一个**返回装饰器的工厂函数**：`@retry(times=3)` 先调用 `retry(times=3)` 得到真正的装饰器，再作用于函数。即 `f = retry(times=3)(f)`。

```python
import functools, time

def retry(times: int = 3, delay: float = 0.1, exc: type[Exception] = Exception):
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            for attempt in range(1, times + 1):
                try:
                    return func(*args, **kwargs)
                except exc:
                    if attempt == times:
                        raise
                    time.sleep(delay * 2 ** (attempt - 1))   # 指数退避
        return wrapper
    return decorator

@retry(times=5, exc=ConnectionError)
def fetch() -> str: ...
```

2. **`wraps` 的作用**：不加 `wraps` 时，被装饰函数的 `__name__`、`__doc__`、`__qualname__`、`__module__` 都变成 `wrapper` 的，破坏调试、日志、文档生成和 pytest 发现。`wraps` 复制这些属性、合并 `__dict__`，并设置 **`__wrapped__`** 指向原函数。

3. **`__wrapped__` 的价值**：`inspect.signature` 会沿 `__wrapped__` 获取真实签名（FastAPI 等框架解析参数依赖于此）；测试中可通过 `f.__wrapped__` 绕过装饰器。

4. **同时支持 `@deco` 与 `@deco(...)`**：用 `def deco(func=None, *, opt=1)`，`func is None` 时返回 `functools.partial(deco, opt=opt)`。

**演进：**

1. **`wraps` 增强**：3.2 起自动设置 `__wrapped__`；3.12 起还会复制 `__type_params__`。

2. **第三方方案**：`wrapt` 库提供保留签名、正确处理描述符的「通用装饰器」，在需要同时装饰函数、方法、类方法时更可靠。

**面试追问：**

1. **重试装饰器的坑**：哪些异常不应重试（4xx、非幂等操作），如何加入抖动（jitter）。
   - **答**：只重试瞬时故障（超时、连接错误、5xx、429），不要重试 4xx 客户端错误、业务异常或非幂等操作（除非带幂等 key），否则可能重复扣款；退避用指数退避加随机抖动（如 full jitter `random.uniform(0, base * 2**n)`）避免客户端同步重试形成惊群，并设最大次数与总超时。

2. **装饰器带状态**：用类装饰器保存调用次数等状态的写法。
   - **答**：写一个类，在 `__init__(self, func)` 中保存函数和状态（如 `self.calls = 0`），在 `__call__` 中更新状态后调用原函数，并用 `functools.update_wrapper(self, func)` 复制元数据；若要装饰方法，还需实现 `__get__` 返回绑定版本（如 `functools.partial(self, obj)`）。

3. **lru_cache 为何两种写法都行**：`@lru_cache(maxsize=128)` 与 `@lru_cache` 都合法的实现方式。
   - **答**：`lru_cache` 检查第一个参数：若是可调用对象（裸 `@lru_cache` 直接收到函数）就用默认 `maxsize=128` 立即包装返回；若是 int 或 None（`@lru_cache(maxsize=...)`）就返回真正的装饰器，这种按参数类型分派是让装饰器同时支持带括号与不带括号的常见写法。

**要点：**

1. **三层嵌套**：工厂 → 装饰器 → wrapper。

2. **wraps 必加**：保留名称、文档并设置 `__wrapped__`。

3. **签名可追溯**：`inspect.signature` 依赖 `__wrapped__` 获取原签名。

---

### 67. 迭代器协议与可迭代对象

**频率：** 高

**题目：** 可迭代对象（Iterable）和迭代器（Iterator）有什么区别？`for` 循环底层是怎么工作的？

**方案：**

1. **协议定义**：**可迭代对象**实现 `__iter__()`，返回一个迭代器；**迭代器**实现 `__next__()`（耗尽时抛 `StopIteration`）且其 `__iter__()` 返回自身。

2. **`for` 的展开**：`for x in obj` 等价于 `it = iter(obj)`，然后循环 `x = next(it)`，捕获 `StopIteration` 时退出。

```python
class Countdown:                       # 可迭代对象：每次 iter() 返回新迭代器
    def __init__(self, n: int) -> None:
        self.n = n
    def __iter__(self):
        return CountdownIter(self.n)

class CountdownIter:                   # 迭代器：有状态、一次性
    def __init__(self, n: int) -> None:
        self.cur = n
    def __iter__(self):
        return self
    def __next__(self) -> int:
        if self.cur <= 0:
            raise StopIteration
        self.cur -= 1
        return self.cur + 1

c = Countdown(3)
print(list(c), list(c))   # [3, 2, 1] [3, 2, 1]，可重复迭代
```

3. **为什么要分离**：容器（list）可被多次、并发地迭代，每次得到独立的迭代器；而迭代器（文件对象、生成器）是一次性的，第二次迭代为空。

4. **回退协议**：只实现 `__getitem__`（从 0 开始，以 `IndexError` 结束）的类也能被 `iter()` 迭代；`iter(callable, sentinel)` 可把函数调用变成迭代器，如按块读文件 `iter(lambda: f.read(4096), b"")`。

5. **itertools**：`chain`、`islice`、`groupby`、`tee`、`pairwise`（3.10）、`batched`（3.12）组合出惰性的数据管道。

**演进：**

1. **Python 3 全面惰性化**：`range`、`map`、`filter`、`zip` 返回惰性对象，`dict.items()` 返回视图。

2. **PEP 479（3.7 强制）**：生成器内部泄漏的 `StopIteration` 会被转为 `RuntimeError`，避免静默截断迭代。

**面试追问：**

1. **`isinstance(x, Iterable)` 的局限**：对只实现 `__getitem__` 的类返回 False，最可靠判断是 `iter(x)` 是否抛 `TypeError`。
   - **答**：`isinstance(x, Iterable)` 只通过 `__subclasshook__` 检查是否有 `__iter__`，而 `iter()` 还支持旧式序列协议，即只实现 `__getitem__`（从 0 取到 `IndexError`）也能迭代；因此最可靠的判断是 `try: iter(x)` 并捕获 `TypeError`。

2. **迭代器为何也要实现 `__iter__`**：使迭代器本身也能用于 `for`。
   - **答**：迭代器协议要求 `__iter__` 返回 self，这样迭代器本身也是可迭代对象，可直接用于 `for`、`list()`、`zip` 等会先调用 `iter()` 的地方；这也是 `iter(it) is it` 成立、迭代器只能遍历一次的原因。

3. **函数内迭代参数两次的坑**：传入生成器时第二遍为空，如何防御。
   - **答**：第一次遍历会耗尽生成器，第二次直接为空且不报错，结果静默出错；防御方式包括入口处 `list(arg)` 物化、检测到 `iter(arg) is arg` 时抛 `TypeError`、注解要求 `Collection`，或改为接收每次返回新迭代器的容器。

**要点：**

1. **Iterable 产迭代器，Iterator 产元素**：迭代器有状态且一次性。

2. **for 循环**：等于 `iter()` + 反复 `next()` + 捕获 `StopIteration`。

3. **惰性管道**：用 itertools 构建内存友好的处理链。

---

### 68. 生成器与 `yield from`

**频率：** 高

**题目：** 生成器的工作原理是什么？`yield` 和 `yield from` 有何区别？生成器的 `send`/`throw`/`close` 有什么用？

**方案：**

1. **生成器函数**：含 `yield` 的函数调用后不执行函数体，而返回**生成器对象**。每次 `next()` 运行到下一个 `yield` 后**挂起并保存帧状态**（局部变量、指令指针），下次从挂起处恢复。函数 `return v` 时抛出 `StopIteration(v)`。

2. **双向通信**：`gen.send(v)` 恢复生成器并让当前 `yield` 表达式求值为 v（首次必须 `send(None)` 或 `next()` 预激）；`throw(exc)` 在挂起点抛入异常；`close()` 抛入 `GeneratorExit` 以便执行 `finally` 清理。

3. **`yield from`**：把迭代**委派**给子生成器：不仅逐个转发产出值，还透明传递 `send`/`throw`/`close`，并把子生成器的 `return` 值作为 `yield from` 表达式的值。

```python
def averager():
    total, n = 0.0, 0
    while (x := (yield)) is not None:
        total += x; n += 1
    return total / n

def delegator(results: list[float]):
    results.append((yield from averager()))   # 拿到子生成器的 return 值

res: list[float] = []
g = delegator(res); next(g)
for v in (10, 20, 30): g.send(v)
try: g.send(None)
except StopIteration: pass
print(res)   # [20.0]
```

4. **典型用途**：惰性读取大文件（逐行 `yield`）、流式处理管道、树的递归遍历（`yield from self.left`）、无限序列。

**演进：**

1. **2.2 生成器 → 2.5 `send`/协程（PEP 342）→ 3.3 `yield from`（PEP 380）**。

2. **asyncio 的前身**：3.4 的 asyncio 基于 `@asyncio.coroutine` + `yield from` 实现协程；3.5 引入原生 `async/await`（PEP 492），基于生成器的协程装饰器在 3.11 被移除。

3. **异步生成器（3.6）**：`async def` 中使用 `yield`，配合 `async for`。

**面试追问：**

1. **生成器的 finally 何时执行**：被耗尽、`close()` 或被垃圾回收时。
   - **答**：`finally` 在生成器正常耗尽、被 `close()`（在挂起点抛入 `GeneratorExit`）或被垃圾回收（析构时调用 `close()`）时执行；若生成器未耗尽且被长期持有或处于循环引用中，清理时机不确定，需要确定性清理时应配合 `contextlib.closing` 或 `with`。

2. **生成器与列表的内存对比**：读取 10GB 日志的实现方式。
   - **答**：用生成器逐行读取：`with open(p) as f: for line in f: yield parse(line)`，再串联生成器管道过滤、聚合，内存恒定为单行大小；而 `f.readlines()` 或列表推导会把 10GB 全部载入内存。

3. **`yield from` 与 `for x in sub: yield x` 的区别**：后者无法转发 send/throw 且拿不到返回值。
   - **答**：`yield from` 建立双向通道：把调用者的 `send()`、`throw()`、`close()` 透明转发给子生成器，并把子生成器的 `return` 值作为表达式结果；手写 `for` 循环只能向外产出值，`send` 的值丢失、异常无法传入，也拿不到返回值。

**要点：**

1. **挂起与恢复**：生成器保存帧状态，实现惰性求值。

2. **双向协程**：`send`/`throw`/`close` 让生成器成为协程原型。

3. **yield from 是委派**：透明转发并获取子生成器返回值。

4. **async/await 的祖先**：原生协程已取代基于生成器的协程。

---

### 69. 上下文管理器与 `with`

**频率：** 高

**题目：** `with` 语句背后的协议是什么？如何实现一个上下文管理器？`contextlib` 提供了哪些工具？

**方案：**

1. **协议**：对象实现 `__enter__()`（返回值绑定给 `as` 变量）和 `__exit__(exc_type, exc, tb)`。无论代码块是否异常，`__exit__` 都会执行；**`__exit__` 返回真值会吞掉异常**。

2. **类实现**：适合有状态或需复用的资源。

```python
import time
from contextlib import contextmanager

class Timer:
    def __enter__(self):
        self.t0 = time.perf_counter(); return self
    def __exit__(self, exc_type, exc, tb) -> bool:
        self.elapsed = time.perf_counter() - self.t0
        return False                  # 不吞异常

@contextmanager
def transaction(conn):
    try:
        yield conn
        conn.commit()
    except Exception:
        conn.rollback()
        raise                          # 必须重新抛出，否则异常被吞
```

3. **`@contextmanager`**：生成器写法，`yield` 前是 enter，之后是 exit；**`yield` 必须包在 `try/finally` 或 `try/except` 中**才能在异常时执行清理。

4. **其他 contextlib 工具**：`suppress(FileNotFoundError)` 忽略指定异常；`ExitStack` 动态管理数量不定的资源；`closing()` 为只有 `close()` 的对象适配；`nullcontext()` 作占位；`chdir()`（3.11）。

5. **异步版本**：`__aenter__`/`__aexit__` + `async with`，或 `@asynccontextmanager`、`AsyncExitStack`。

**演进：**

1. **2.5 引入 `with`（PEP 343）**，2.7/3.1 支持多个管理器写在一行。

2. **3.10 括号多行语法**：`with (open(a) as f, open(b) as g):` 正式支持。

3. **3.11 `contextlib.chdir`**；`@contextmanager` 生成的对象同时是 `ContextDecorator`，可兼作装饰器。

**面试追问：**

1. **`__exit__` 返回 True 的风险**：意外吞掉异常导致静默失败。
   - **答**：`__exit__` 返回真值表示异常已被处理，异常会被吞掉，调用方以为执行成功，导致静默失败和数据不一致；应默认返回 None/False，只在明确判断是预期异常类型时才返回 True（像 `contextlib.suppress` 那样显式）。

2. **`@contextmanager` 中不写 try/finally 会怎样**：异常时清理代码不执行。
   - **答**：`@contextmanager` 会把 `with` 块里的异常在 `yield` 处抛入生成器，没有 try/finally 时异常直接从 `yield` 传出，`yield` 之后的清理代码不会执行，造成资源泄漏；应写成 `try: yield res` 加 `finally: cleanup()`。

3. **ExitStack 场景**：同时打开 N 个文件，部分失败时如何保证已打开的都被关闭。
   - **答**：用 `with ExitStack() as stack: files = [stack.enter_context(open(p)) for p in paths]`：每成功打开一个就注册其退出回调，若中途某个 `open` 失败，ExitStack 退出时会按 LIFO 顺序关闭已打开的文件；还可以用 `pop_all()` 把所有权转移出去。

**要点：**

1. **协议**：`__enter__`/`__exit__`，异常时也执行清理。

2. **返回真值吞异常**：默认应返回 False/None。

3. **生成器写法**：`@contextmanager` 的 yield 要包 try/finally。

4. **动态资源**：用 `ExitStack` 管理不定数量资源。

---

### 70. functools：缓存、partial 与 singledispatch

**频率：** 中

**题目：** `functools` 中你常用哪些工具？`lru_cache` 的原理和使用注意事项是什么？

**方案：**

1. **`lru_cache` / `cache`**：基于参数的记忆化。内部是**字典 + 双向链表**，命中 O(1)，超过 `maxsize` 淘汰最久未用条目；`cache`（3.9）等价于 `lru_cache(maxsize=None)`，无淘汰更快。提供 `cache_info()`、`cache_clear()`。

2. **注意事项**：参数必须**可哈希**；返回可变对象会被调用方修改而污染缓存；**装饰实例方法会持有 `self` 引用导致内存泄漏**，应改用 `cached_property` 或在 `__init__` 中按实例包装；`f(1)` 与 `f(x=1)` 被视为不同 key。

```python
from functools import cache, partial, singledispatch

@cache
def fib(n: int) -> int:
    return n if n < 2 else fib(n - 1) + fib(n - 2)

int2 = partial(int, base=2)
print(fib(100), int2("1010"))      # 354224848179261915075 10

@singledispatch
def render(obj) -> str: return str(obj)

@render.register
def _(obj: list) -> str: return ", ".join(map(render, obj))
```

3. **`partial`**：冻结部分参数，生成新的可调用对象，常用于回调和 `map`。

4. **`singledispatch`**：基于**第一个参数类型**的函数重载；方法版本为 `singledispatchmethod`。

5. **其他**：`reduce`、`total_ordering`（定义 `__eq__` 和一个比较方法即可生成其余比较）、`cached_property`（首次访问计算后写入实例 `__dict__`）、`cmp_to_key`。

**演进：**

1. **3.2 `lru_cache` → 3.8 `cached_property`、`singledispatchmethod` → 3.9 `cache`**。

2. **3.12 `cached_property` 移除内部锁**：原锁粒度为类级别，导致多线程严重竞争，移除后在多线程下可能重复计算。

**面试追问：**

1. **lru_cache 线程安全吗**：缓存结构本身线程安全，但同一个 key 可能被并发重复计算。
   - **答**：`lru_cache` 的内部结构受锁（或 GIL）保护，并发调用不会损坏缓存，但计算期间不持锁，多个线程同时 miss 同一 key 时会各自执行一次函数（cache stampede）；若计算昂贵或有副作用，需要按 key 加锁或用 future 去重。

2. **异步函数能用 lru_cache 吗**：缓存的是协程对象，第二次 await 会报错，需用专用库（如 `async-lru`）。
   - **答**：对 `async def` 函数，`lru_cache` 缓存的是调用返回的协程对象，而协程只能 await 一次，第二次命中后 await 会抛 `RuntimeError: cannot reuse already awaited coroutine`；应使用缓存结果的 `async-lru` 等库，或手动缓存 `asyncio.Task`。

3. **如何给缓存加 TTL**：`cachetools.TTLCache` 等第三方方案。
   - **答**：标准库 `lru_cache` 没有过期机制，可用 `cachetools.TTLCache` 搭配 `cachetools.cached` 装饰器实现按时间过期（同时有容量上限）；也可以把时间分桶作为额外参数传给 `lru_cache`（如 `ttl_hash=time.time()//600`），或使用 Redis 等外部缓存的 TTL。

**要点：**

1. **记忆化**：`cache`/`lru_cache` 要求参数可哈希。

2. **方法缓存防泄漏**：实例方法用 `cached_property` 或按实例缓存。

3. **各司其职**：partial 冻结参数，singledispatch 按类型分派。

---

### 71. lambda、高阶函数与闭包晚绑定

**频率：** 中

**题目：** lambda 有哪些限制？`map`/`filter` 与推导式如何取舍？为什么在循环中创建的 lambda 都返回同一个值？

**方案：**

1. **lambda 限制**：只能包含**单个表达式**，不能有语句（赋值、`try`、`return`）；`__name__` 统一为 `<lambda>`，不利于调试与堆栈阅读。PEP 8 不建议 `f = lambda x: ...` 这种赋值写法，应直接用 `def`。

2. **合理用途**：作为短小的 `key=` 参数：`sorted(users, key=lambda u: (u.age, u.name))`；不过 `operator.attrgetter("age", "name")` / `itemgetter` 更快且可 pickle。

3. **map/filter vs 推导式**：已有现成函数时 `map(str, xs)` 简洁高效；需要 lambda 时推导式更可读：`[x * 2 for x in xs if x > 0]` 优于 `map(lambda...)` 套 `filter(lambda...)`。

4. **晚绑定陷阱**：闭包捕获变量而非值，循环结束后变量取最终值。

```python
fs = [lambda: i for i in range(3)]
print([f() for f in fs])          # [2, 2, 2]

fs = [lambda i=i: i for i in range(3)]          # 默认参数在定义时求值
print([f() for f in fs])          # [0, 1, 2]

from functools import partial
fs = [partial(lambda i: i, i) for i in range(3)]  # 或用 partial
```

5. **pickle 限制**：lambda 无法被 pickle，因此不能直接传给 `multiprocessing.Pool.map`，需要模块级函数。

**演进：**

1. **reduce 降级**：Python 3 将 `reduce` 移入 `functools`，反映出社区倾向显式循环与推导式。

2. **`map`/`filter` 惰性化**：Python 3 返回迭代器而非列表，需要 `list()` 才会立即求值。

**面试追问：**

1. **回调绑定场景**：GUI 中循环绑定回调时的晚绑定 bug 与修复。
   - **答**：循环中写 `Button(command=lambda: handle(i))` 时，所有 lambda 在点击时才查找 i，都拿到循环最后的值；修复方法是用默认参数在定义时捕获 `lambda i=i: handle(i)`，或使用 `functools.partial(handle, i)`。

2. **`operator` 模块**：`itemgetter`、`attrgetter`、`methodcaller` 相比 lambda 的优势。
   - **答**：`itemgetter`/`attrgetter`/`methodcaller` 由 C 实现，作为 `sort`/`max` 的 key 比等价 lambda 更快，支持多字段（`itemgetter(1, 0)` 返回 tuple）和点路径（`attrgetter('a.b')`），还可以 pickle、有可读的 `repr`，且没有晚绑定问题。

3. **为何 lambda 不能 pickle**：pickle 按「模块 + 限定名」引用函数，lambda 没有可寻址的名字。
   - **答**：pickle 序列化函数时只保存 `__module__` 和 `__qualname__`，反序列化时通过导入查找；lambda 的名字都是 `<lambda>`，无法按名字找回，所以抛 `PicklingError`，这也是 `multiprocessing` 不能传 lambda 的原因（可改用模块级函数或 `cloudpickle`）。

**要点：**

1. **lambda 仅单表达式**：复杂逻辑用 `def`。

2. **推导式优于 map+lambda**：可读性优先。

3. **晚绑定**：用默认参数或 `partial` 固定当前值。

---

### 72. 结构化模式匹配 `match`

**频率：** 中

**题目：** Python 3.10 的 `match` 语句和其他语言的 switch 有什么不同？有哪些常见模式和陷阱？

**方案：**

1. **不只是 switch**：`match` 是**结构化模式匹配**，可以按值、类型、序列形状、映射键、类属性解构数据，并在匹配同时**绑定变量**。

```python
from dataclasses import dataclass

@dataclass
class Point:
    x: int
    y: int

def describe(cmd) -> str:
    match cmd:
        case {"action": "move", "to": [x, y]}:      # 映射 + 序列模式
            return f"move to {x},{y}"
        case Point(x=0, y=0):                       # 类模式
            return "origin"
        case Point(x=x, y=y) if x == y:             # 守卫
            return "diagonal"
        case [first, *rest]:                        # 序列解构
            return f"head={first}, tail={len(rest)}"
        case str() | bytes():                       # 或模式
            return "text"
        case _:
            return "unknown"
```

2. **最大陷阱：裸名是捕获**：`case RED:` 会把任何值绑定到名为 `RED` 的变量（并且总是匹配），而不是与常量比较。常量必须用**带点的名字**：`case Color.RED:`。

3. **序列模式不匹配 str**：`case [a, b]` 不会匹配字符串 `"ab"`，避免意外拆字符串；映射模式只要求列出的 key 存在，多余 key 被忽略。

4. **类模式位置参数**：`Point(0, 0)` 依赖 `__match_args__`，dataclass 和 namedtuple 会自动生成。

5. **适用场景**：解析 AST/命令/JSON 消息、处理事件协议、替代冗长的 `isinstance` 链。简单值分派用 dict 映射通常更简洁。

**演进：**

1. **3.10 引入（PEP 634/635/636）**：`match`/`case` 是**软关键字**，不影响作为变量名使用的旧代码。

2. **类型检查器支持**：mypy/pyright 可对 `match` 做穷尽性检查，配合 `assert_never`（3.11）在枚举或联合类型新增成员时报错。

**面试追问：**

1. **`case x:` 为何会吞掉所有值**：捕获模式与通配符的区别。
   - **答**：`case x:` 中的裸名字是捕获模式，总是匹配并把值绑定到 x，因此后面的 case 都不可达（编译器会报 `SyntaxError: name capture 'x' makes remaining patterns unreachable`）；`case _:` 是不绑定的通配符，要和常量比较必须用带点的名字（`case Color.RED:`）或字面量。

2. **match 性能**：本质上是按顺序尝试的条件链，并非跳转表。
   - **答**：`match` 被编译为按顺序逐个尝试的类型检查、长度检查和比较字节码，等价于一串 if/elif，耗时随 case 数线性增长，不会生成跳转表；它的价值在于解构的可读性，热路径上大量常量分派仍应使用 dict 查表。

3. **如何让自定义类支持位置模式**：定义 `__match_args__`。
   - **答**：类模式 `case Point(x, y)` 的位置参数会按 `Point.__match_args__ = ('x', 'y')` 映射到属性名再用 `getattr` 匹配；dataclass 和 namedtuple 会自动生成 `__match_args__`，未定义时类模式只能使用关键字形式 `Point(x=0)`。

**要点：**

1. **结构化解构**：按形状匹配并绑定变量，不只是比较值。

2. **常量用点名**：裸名是捕获模式。

3. **配合类型检查**：用 `assert_never` 做穷尽性检查。

---

<!-- #endregion -->

<!-- #region Python · 四、面向对象与类型系统 (73–82) -->

### 73. 魔术方法（Dunder Methods）

**频率：** 高

**题目：** 你常用哪些魔术方法？`__str__` 与 `__repr__` 有什么区别？如何让自定义对象支持 `len()`、`in`、比较和算术运算？

**方案：**

1. **数据模型**：Python 通过**数据模型协议**把语法映射到特殊方法：`len(x)` → `x.__len__()`，`x[k]` → `__getitem__`，`a + b` → `__add__`，`with` → `__enter__/__exit__`。实现协议即可让自定义类型像内置类型一样工作。

2. **`__repr__` vs `__str__`**：`__repr__` 面向开发者，应明确无歧义，理想情况下 `eval(repr(x)) == x`；`__str__` 面向用户，可读即可。`print`/`str()` 优先用 `__str__`，缺失时回退 `__repr__`；容器内元素总是显示 `__repr__`。**至少实现 `__repr__`**。

```python
class Money:
    def __init__(self, cents: int) -> None:
        self.cents = cents
    def __repr__(self) -> str:
        return f"Money({self.cents})"
    def __add__(self, other: object) -> "Money":
        if not isinstance(other, Money):
            return NotImplemented          # 让 Python 尝试 other.__radd__
        return Money(self.cents + other.cents)
    def __radd__(self, other: object) -> "Money":
        return self if other == 0 else self.__add__(other)  # 支持 sum()
    def __eq__(self, other: object) -> bool:
        return isinstance(other, Money) and self.cents == other.cents
    __hash__ = None                       # 显式声明可变、不可哈希

print(sum([Money(1), Money(2)]))  # Money(3)
```

3. **`NotImplemented`**：二元运算无法处理时返回 `NotImplemented`（不是抛异常），解释器会尝试右操作数的反射方法 `__radd__`；都失败才抛 `TypeError`。

4. **常见分类**：构造（`__new__`/`__init__`/`__del__`）、容器（`__len__`/`__getitem__`/`__contains__`/`__iter__`）、比较（`__eq__`/`__lt__`）、可调用（`__call__`）、属性访问（`__getattr__`/`__getattribute__`/`__setattr__`）、真值（`__bool__`，缺失时回退 `__len__`）。

**演进：**

1. **dataclass 自动生成**：3.7 起 `__init__`/`__repr__`/`__eq__`/排序方法可由 `@dataclass` 生成，减少样板代码。

2. **3.12 `__buffer__`（PEP 688）**：纯 Python 类可实现缓冲区协议，支持 `memoryview`。

**面试追问：**

1. **`__getattr__` 与 `__getattribute__`**：前者仅在常规查找失败时调用，后者拦截所有属性访问，写错容易无限递归。
   - **答**：`__getattr__` 只在常规查找（`__getattribute__`）抛 `AttributeError` 时作为兜底调用，适合代理和懒加载；`__getattribute__` 拦截所有属性访问，在其中写 `self.x` 会再次触发自身而无限递归，必须通过 `object.__getattribute__(self, name)` 或 `super()` 访问。

2. **特殊方法为何在类型上查找**：`len(x)` 直接查 `type(x).__len__`，给实例赋值 `x.__len__` 无效。
   - **答**：隐式调用的特殊方法（`len()`、`+`、`with` 等）由解释器直接从类型的 C 级槽位查找，绕过实例字典和 `__getattribute__`，这既是为了性能，也保证了一致性（例如 `hash(cls)` 不会误用类为实例定义的 `__hash__`）；因此必须定义在类上，给实例赋值无效。

3. **`__del__` 的风险**：调用时机不确定，异常被忽略，应使用上下文管理器或 `weakref.finalize`。
   - **答**：`__del__` 只在引用计数归零或 GC 回收时调用，时机不确定（循环引用或解释器关闭时可能根本不调用），其中的异常只打印警告并被忽略，还可能导致对象复活；资源释放应使用 `with` 显式清理，或用 `weakref.finalize` 注册可靠的回调。

**要点：**

1. **协议驱动**：魔术方法把语法映射到对象行为。

2. **至少实现 `__repr__`**：`__str__` 缺失时回退到它。

3. **返回 NotImplemented**：二元运算无法处理时让反射方法接手。

---

### 74. `property` 与属性访问控制

**频率：** 中

**题目：** `@property` 的作用是什么？它和直接暴露属性、Java 式 getter/setter 相比有什么优势？

**方案：**

1. **统一访问原则**：先用普通公开属性，当需要校验、计算或惰性加载时再改为 `property`，**调用方代码 `obj.x` 无需修改**。因此 Python 不需要预先写 `get_x()`/`set_x()`。

2. **用法**：`@property` 定义 getter，`@x.setter` 定义 setter，`@x.deleter` 定义删除逻辑；只定义 getter 即为**只读属性**。

```python
class Temperature:
    def __init__(self, celsius: float) -> None:
        self.celsius = celsius            # 走 setter，构造时也校验

    @property
    def celsius(self) -> float:
        return self._celsius

    @celsius.setter
    def celsius(self, v: float) -> None:
        if v < -273.15:
            raise ValueError("below absolute zero")
        self._celsius = v

    @property
    def fahrenheit(self) -> float:        # 计算属性、只读
        return self._celsius * 9 / 5 + 32
```

3. **底层是描述符**：`property` 是实现了 `__get__`/`__set__`/`__delete__` 的**数据描述符**，定义在类上，因此优先级高于实例 `__dict__`。

4. **命名约定**：`_x` 表示内部使用（约定，不强制）；`__x` 触发**名称改写**为 `_Cls__x`，目的是避免子类意外覆盖，而非访问控制。

5. **注意性能与语义**：property 访问应廉价且无副作用；昂贵计算用 `functools.cached_property` 缓存。

**演进：**

1. **2.2 引入 property（新式类与描述符一起）**，2.6 增加 `.setter` 装饰器语法。

2. **3.8 `cached_property`**：首次计算后写入实例 `__dict__`，它是非数据描述符，后续访问直接命中实例属性。

**面试追问：**

1. **为什么 `cached_property` 不能用于 `__slots__` 类**：它需要实例 `__dict__` 存缓存值。
   - **答**：`cached_property` 是非数据描述符，首次访问时计算并把结果写入 `instance.__dict__[name]`，之后实例字典里的值会遮蔽描述符；`__slots__` 类没有实例 `__dict__`，写入会抛 `TypeError`，可把 `'__dict__'` 加入 slots 或手动缓存在一个 slot 中。

2. **子类如何只覆盖 setter**：`@Base.x.setter` 的写法与陷阱。
   - **答**：在子类中写 `@Base.x.setter` 再定义同名函数 `def x(self, v)`，它复制父类 property 的 getter 并换上新 setter，生成新的 property 放在子类上；陷阱是函数名必须与属性名一致，直接写 `@x.setter` 会因子类体中没有 x 而报 `NameError`，且复制的是定义时的 getter，父类后续修改不会同步。

3. **名称改写**：`__x` 的真实用途与绕过方式。
   - **答**：类体中的 `__x` 会被编译器改写为 `_ClassName__x`，目的是避免子类意外覆盖父类的内部属性造成命名冲突，而不是访问控制；外部仍可通过 `obj._ClassName__x` 访问，表达「私有」的约定是单下划线 `_x`。

**要点：**

1. **先属性后 property**：接口不变即可加入逻辑。

2. **只读与计算属性**：只定义 getter。

3. **property 是数据描述符**：优先于实例字典。

---

### 75. 描述符协议

**频率：** 中

**题目：** 什么是描述符？数据描述符和非数据描述符的区别是什么？属性查找顺序是怎样的？

**方案：**

1. **定义**：定义了 `__get__`、`__set__` 或 `__delete__` 任一方法的对象，**作为类属性**时即为描述符，用于拦截属性访问。`property`、`classmethod`、`staticmethod`、**普通函数（绑定方法的来源）**都是描述符。

2. **两类描述符**：定义了 `__set__` 或 `__delete__` 的是**数据描述符**；只定义 `__get__` 的是**非数据描述符**（如函数、`cached_property`）。

3. **查找顺序**（`object.__getattribute__`）：**数据描述符 > 实例 `__dict__` > 非数据描述符/类属性 > `__getattr__`**。这解释了为何实例可以用同名属性覆盖方法，却无法覆盖 property。

```python
class Positive:
    def __set_name__(self, owner, name: str) -> None:
        self.private = f"_{name}"
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self                    # 通过类访问时返回描述符本身
        return getattr(obj, self.private)
    def __set__(self, obj, value: float) -> None:
        if value <= 0:
            raise ValueError(f"{self.private[1:]} must be > 0")
        setattr(obj, self.private, value)

class Order:
    qty = Positive()
    price = Positive()
    def __init__(self, qty: int, price: float) -> None:
        self.qty, self.price = qty, price
```

4. **方法绑定原理**：函数的 `__get__(obj, cls)` 返回绑定方法（把 `obj` 作为第一个参数），这就是 `self` 的来源。

5. **应用**：ORM 字段（Django `Model` 字段、SQLAlchemy `Column`）、字段校验、惰性属性、类型转换。

**演进：**

1. **3.6 `__set_name__`（PEP 487）**：描述符能自动得知自己被绑定的属性名，不再需要元类或重复传名字。

2. **dataclass 集成**：dataclass 字段默认值可以是描述符，3.10+ 行为被文档明确规范。

**面试追问：**

1. **描述符状态存放在哪里**：存在描述符自身会被所有实例共享，应存到实例 `__dict__` 或 `WeakKeyDictionary`。
   - **答**：描述符对象是类属性，只有一份被所有宿主实例共享，状态存在 `self` 上会让所有对象互相覆盖；应借助 `__set_name__` 拿到字段名并存到 `obj.__dict__[self.name]`，对没有 `__dict__` 的对象则用以 obj 为 key 的 `WeakKeyDictionary`（避免阻止对象回收）。

2. **`obj is None` 分支的意义**：通过类访问描述符时的行为。
   - **答**：通过类访问（`Cls.attr`）时调用的是 `__get__(self, None, Cls)`，obj 为 None，惯例是返回描述符自身，使内省、文档工具以及 `Cls.attr` 上的方法访问正常工作，否则会把 None 当实例使用而抛 `AttributeError`。

3. **staticmethod/classmethod 如何实现**：用纯 Python 描述符重写一遍。
   - **答**：`staticmethod` 的 `__get__(self, obj, cls=None)` 直接返回原函数 `self.f`，不绑定任何东西；`classmethod` 的 `__get__` 返回 `types.MethodType(self.f, cls if cls is not None else type(obj))`，把类绑定为第一个参数；普通函数自身的 `__get__` 则把 obj 绑定为 self。

**要点：**

1. **描述符拦截类属性访问**：property、方法、ORM 字段都基于它。

2. **优先级**：数据描述符 > 实例字典 > 非数据描述符。

3. **`__set_name__`**：让描述符知道自己的名字。

---

### 76. 元类

**频率：** 中

**题目：** 什么是元类？类是如何被创建的？实际工作中什么时候需要元类，有什么更简单的替代方案？

**方案：**

1. **类也是对象**：类是 `type` 的实例，**元类就是「创建类的类」**。`class Foo: ...` 执行时，解释器收集类体命名空间，然后调用 `type(name, bases, namespace)`（或指定的元类）生成类对象。

2. **创建流程**：确定元类 → `metaclass.__prepare__` 准备命名空间 → 执行类体 → `metaclass.__new__` 创建类 → `metaclass.__init__` 初始化 → 调用 `__init_subclass__` 与描述符的 `__set_name__`。

```python
class RegistryMeta(type):
    registry: dict[str, type] = {}
    def __new__(mcls, name, bases, ns, **kw):
        cls = super().__new__(mcls, name, bases, ns, **kw)
        if bases:                              # 不注册基类自身
            mcls.registry[name.lower()] = cls
        return cls

class Plugin(metaclass=RegistryMeta): ...
class Csv(Plugin): ...

# 更简单的等价写法：__init_subclass__
class Base:
    registry: dict[str, type] = {}
    def __init_subclass__(cls, /, key: str = "", **kw):
        super().__init_subclass__(**kw)
        Base.registry[key or cls.__name__.lower()] = cls

class Json(Base, key="json"): ...
```

3. **真实用途**：ORM 声明式模型（Django `ModelBase`）、ABC（`ABCMeta`）、Enum（`EnumMeta`）、自动注册插件、在类创建时强制校验接口。

4. **替代方案优先**：「如果你不确定是否需要元类，那就不需要」。大多数需求用**类装饰器**、**`__init_subclass__`**、**描述符 + `__set_name__`** 即可解决，且不会引发元类冲突（多继承时两个基类元类不兼容会报 `TypeError`）。

**演进：**

1. **Python 3 语法**：`class A(metaclass=M)` 取代 Python 2 的 `__metaclass__` 属性；3.0 引入 `__prepare__`（PEP 3115）。

2. **3.6 PEP 487 大幅减少元类需求**：`__init_subclass__` 与 `__set_name__` 覆盖了最常见的两类场景。

**面试追问：**

1. **`type` 的三参数形式**：动态创建类 `type("A", (Base,), {"x": 1})`。
   - **答**：`type(name, bases, namespace)` 就是 `class` 语句的底层动作：解释器执行类体得到命名空间 dict，再调用元类（默认 `type`）创建类对象，所以 `type('A', (Base,), {'x': 1})` 等价于 `class A(Base): x = 1`，常用于运行时按配置生成类（ORM 模型、测试参数化）。

2. **元类冲突**：如何解决两个基类元类不同的问题。
   - **答**：派生类的元类必须是所有基类元类的（非严格）子类，否则抛 `TypeError: metaclass conflict`；解决办法是定义同时继承两者的新元类 `class M(MetaA, MetaB)` 并显式指定，或改用 `__init_subclass__`/类装饰器避免使用元类。

3. **元类的 `__call__`**：拦截实例创建，可实现单例。
   - **答**：`Cls()` 实际调用的是 `type(Cls).__call__`，它依次调用 `__new__` 和 `__init__`；在元类中重写 `__call__` 可以拦截整个实例化过程，例如用 `_instances[cls]` 缓存实现单例，相比在 `__new__` 中实现还避免了每次重复执行 `__init__`。

**要点：**

1. **元类是类的类**：默认元类是 `type`。

2. **优先用 `__init_subclass__`**：可读性好且无冲突。

3. **框架级工具**：元类适合 ORM、ABC、Enum 等框架基础设施。

---

### 77. `__slots__`

**频率：** 中

**题目：** `__slots__` 的作用是什么？它能节省多少内存，有哪些限制？

**方案：**

1. **原理**：默认每个实例有一个 `__dict__` 存属性。声明 `__slots__ = ("x", "y")` 后，类为每个名字创建**成员描述符**，属性值存放在实例内部的**固定偏移槽位**中，实例不再拥有 `__dict__`（和 `__weakref__`，除非显式列出）。

2. **收益**：每实例内存显著下降（常见能省 40%–60%），属性访问略快；同时**禁止动态添加未声明的属性**，可防止拼写错误。适合创建百万级小对象的场景（如几何点、行记录）。

```python
import sys
from dataclasses import dataclass

class P:  # 普通类
    def __init__(self, x, y): self.x, self.y = x, y

@dataclass(slots=True)
class SP:
    x: int
    y: int

p, sp = P(1, 2), SP(1, 2)
print(sys.getsizeof(p) + sys.getsizeof(p.__dict__), sys.getsizeof(sp))
# sp.z = 3  -> AttributeError
```

3. **限制**：继承时**每一层都要声明** `__slots__` 才能完全去掉 `__dict__`；多个都定义非空 slots 的基类不能多继承；不能与同名类属性默认值共存；`cached_property` 等依赖 `__dict__` 的特性不可用；需要弱引用时要加 `"__weakref__"`。

4. **pickle**：使用 `__slots__` 的对象在协议 2+ 下可正常 pickle。

**演进：**

1. **3.10 `@dataclass(slots=True)`**：自动生成 slots，解决了手写 slots 与默认值冲突的问题。

2. **CPython 内部优化缩小差距**：3.11/3.12 起普通实例的属性值可内联存储（不急于创建 `__dict__`），普通类的内存劣势变小，但 slots 仍更紧凑、更可预测。

**面试追问：**

1. **子类不声明 slots 会怎样**：子类实例重新获得 `__dict__`，节省失效。
   - **答**：子类不声明 `__slots__` 时其实例会自动获得 `__dict__`（和 `__weakref__`），可添加任意属性，父类 slots 节省的内存基本被抵消；继承链上每一层都要声明 `__slots__`（没有新字段就写 `__slots__ = ()`）。

2. **slots 与 property 冲突**：同名会报错，怎么组织私有槽位名。
   - **答**：`__slots__` 会为每个名字在类上创建成员描述符，若与同名 property 或类属性共存，类创建时抛 `ValueError: 'x' in __slots__ conflicts with class variable`；惯例是 slot 用下划线名 `__slots__ = ('_x',)`，由 property `x` 读写 `self._x`。

3. **何时不该用**：需要动态属性、大量多继承的框架类。
   - **答**：需要动态添加属性、依赖 `__dict__` 的工具（`cached_property`、部分序列化和 mock 库），或多重继承较多时（多个带非空 slots 的基类会导致 layout conflict）不适合使用；slots 适合数量以百万计的小型值对象，实例少时收益很小。

**要点：**

1. **用固定槽位替代 `__dict__`**：省内存、禁止动态属性。

2. **继承链每层都要声明**。

3. **现代写法**：`@dataclass(slots=True)`。

---

### 78. MRO、C3 线性化与 `super()`

**频率：** 高

**题目：** Python 多继承时方法解析顺序（MRO）如何确定？`super()` 真的是调用父类吗？菱形继承如何处理？

**方案：**

1. **C3 线性化**：Python 3 所有类使用 **C3 算法**计算 MRO，保证：子类先于父类、多个父类保持声明顺序（局部优先）、满足单调性。用 `Cls.__mro__` 或 `Cls.mro()` 查看。无法满足约束时类定义直接抛 `TypeError`。

2. **`super()` 是「MRO 中的下一个」**：`super().m()` 并非调用直接父类，而是**沿着实例所属类（`type(self)`）的 MRO**，找当前类之后的下一个类。这使菱形继承中公共基类的方法**只被调用一次**。

```python
class Base:
    def save(self): print("Base")
class A(Base):
    def save(self): print("A"); super().save()
class B(Base):
    def save(self): print("B"); super().save()
class C(A, B):
    def save(self): print("C"); super().save()

C().save()                          # C A B Base
print([k.__name__ for k in C.__mro__])  # ['C', 'A', 'B', 'Base', 'object']
```

3. **协作式多继承**：要让链条完整，每个类都必须调用 `super()`，且方法签名兼容——通常用 `**kwargs` 透传：`def __init__(self, *, a, **kw): super().__init__(**kw)`。

4. **Mixin 模式**：小而专一、不独立实例化的类（如 `JSONMixin`、`LoggingMixin`），放在继承列表左侧，Django CBV 大量使用。

5. **零参数 super 原理**：编译器在方法中注入 `__class__` cell，`super()` 等价于 `super(__class__, self)`。

**演进：**

1. **2.3 起新式类采用 C3**：经典类使用深度优先，菱形继承会重复调用；Python 3 只有新式类。

2. **3.0 零参数 `super()`（PEP 3135）**：取代 `super(Cls, self)` 冗长写法。

**面试追问：**

1. **手算 MRO**：给出 `class D(B, C)`、`B(A)`、`C(A)` 的 C3 合并过程。
   - **答**：L[A]=[A, object]，L[B]=[B, A, object]，L[C]=[C, A, object]；L[D] = D + merge([B, A, object], [C, A, object], [B, C])：先取 B（不在其他列表尾部），A 在 [C, A, object] 的尾部故跳过而取 C，再取 A、object，结果为 D → B → C → A → object。

2. **为何某些继承顺序会报错**：`class X(A, B)` 与 `class Y(B, A)` 再被同时继承。
   - **答**：X 要求 A 在 B 之前，Y 要求 B 在 A 之前，`class Z(X, Y)` 做 C3 merge 时每个候选头都出现在其他列表的尾部，无法得到同时满足局部优先顺序与单调性的线性化，因此抛 `TypeError: Cannot create a consistent method resolution order (MRO)`。

3. **直接调用 `Base.__init__(self)` 的问题**：菱形中公共基类被初始化两次。
   - **答**：菱形继承中 B 和 C 各自硬编码调用 `A.__init__(self)`，A 会被初始化两次（可能重置状态或重复注册资源），而跳过 MRO 后某些类可能根本不被调用；协作式 `super().__init__(**kwargs)` 沿 MRO 确保每个类只调用一次。

**要点：**

1. **C3 线性化**：保证局部顺序与单调性。

2. **super 跟随 MRO**：调用的是下一个类而非父类。

3. **协作调用**：每层都调 `super()` 并透传 `**kwargs`。

---

### 79. dataclass

**频率：** 高

**题目：** `@dataclass` 自动生成了什么？`field(default_factory=...)`、`frozen`、`slots`、`kw_only` 分别解决什么问题？它与 namedtuple、Pydantic 怎么选？

**方案：**

1. **自动生成**：根据类型注解字段生成 `__init__`、`__repr__`、`__eq__`；`order=True` 生成比较方法；`frozen=True` 让实例不可变并生成 `__hash__`；`__match_args__` 支持模式匹配。

2. **可变默认值**：`items: list = []` 会直接报 `ValueError`，必须用 `field(default_factory=list)`。

```python
from dataclasses import dataclass, field, asdict, replace

@dataclass(frozen=True, slots=True, kw_only=True)
class Config:
    host: str
    port: int = 8080
    tags: tuple[str, ...] = ()
    meta: dict[str, str] = field(default_factory=dict, compare=False, repr=False)

    def __post_init__(self) -> None:
        if not 0 < self.port < 65536:
            raise ValueError("bad port")

c = Config(host="db")
c2 = replace(c, port=5432)        # frozen 对象的「修改」方式
print(asdict(c2))
```

3. **关键选项**：`__post_init__` 做校验或派生字段；`kw_only=True` 解决「有默认值字段后不能跟无默认值字段」的继承难题；`slots=True` 省内存；`field(compare=False, repr=False)` 精细控制。

4. **选型**：
   - **namedtuple**：不可变、可解包、兼容 tuple 的轻量记录。
   - **dataclass**：通用领域模型，标准库，零依赖，**不做运行时类型校验**。
   - **Pydantic / attrs / msgspec**：需要**运行时校验与序列化**（API 输入、配置文件）时选 Pydantic；需要极致性能的序列化选 msgspec。

**演进：**

1. **3.7 引入（PEP 557）→ 3.10 `slots`、`kw_only`、`match_args` → 3.12 `weakref_slot` 等细化**。

2. **3.13 `copy.replace()`**：统一了 dataclass、namedtuple 等的复制修改接口；3.11 `dataclass_transform`（PEP 681）让第三方库（Pydantic、SQLAlchemy）获得同等的类型检查支持。

**面试追问：**

1. **frozen 的实现**：通过重写 `__setattr__` 抛 `FrozenInstanceError`，`__post_init__` 中如何赋值（`object.__setattr__`）。
   - **答**：`frozen=True` 生成的 `__setattr__`/`__delattr__` 会抛 `FrozenInstanceError`，生成的 `__init__` 内部用 `object.__setattr__` 绕过；在 `__post_init__` 中设置派生字段同样要用 `object.__setattr__(self, 'name', value)`，且 frozen 只是浅层不可变，字段里的 list 仍可修改。

2. **继承中的默认值顺序问题**：父类有默认值字段时子类新增必填字段报错及 `kw_only` 解法。
   - **答**：dataclass 按 MRO 合并字段生成 `__init__`，父类带默认值的字段在前、子类新增的无默认值字段在后，违反「无默认参数不能跟在默认参数之后」而抛 `TypeError`；3.10+ 可用 `@dataclass(kw_only=True)` 或 `KW_ONLY` 标记把字段设为仅关键字，从而不受顺序限制。

3. **为什么 dataclass 不校验类型**：注解只是元数据，运行时不强制。
   - **答**：dataclass 只读取 `__annotations__` 确定字段（并识别 `ClassVar`/`InitVar`），从不检查值的类型，这符合 Python「类型提示交给静态检查器、运行时零开销」的设计；需要运行时校验可在 `__post_init__` 中手动检查，或使用 pydantic、attrs validators。

**要点：**

1. **减少样板**：自动生成 init/repr/eq 等方法。

2. **可变默认值用 default_factory**。

3. **frozen + slots + kw_only** 是现代推荐组合。

4. **需要校验用 Pydantic**：dataclass 不做运行时类型检查。

---

### 80. 抽象基类（ABC）与 Protocol

**频率：** 中

**题目：** Python 如何定义接口？`abc.ABC` 和 `typing.Protocol` 有什么区别，分别适合什么场景？

**方案：**

1. **鸭子类型**：Python 传统上不需要显式接口——「像鸭子一样叫就是鸭子」。但大型项目需要可检查的契约。

2. **ABC（名义子类型）**：继承 `abc.ABC`，用 `@abstractmethod` 标记方法；**未实现全部抽象方法的子类无法实例化**（运行时 `TypeError`）。需要显式继承或 `Base.register(Cls)` 虚拟注册。可提供公共的模板方法实现。

3. **Protocol（结构子类型）**：只要类**具有匹配的方法/属性签名**，静态类型检查器就认为它符合协议，**无需继承**，适合对接第三方类、解耦模块。默认只在静态检查时生效；加 `@runtime_checkable` 后可用 `isinstance`，但只检查成员是否存在，不检查签名。

```python
from abc import ABC, abstractmethod
from typing import Protocol, runtime_checkable

class Repository(ABC):
    @abstractmethod
    def get(self, id: int) -> dict: ...
    def get_many(self, ids: list[int]) -> list[dict]:   # 模板方法
        return [self.get(i) for i in ids]

@runtime_checkable
class SupportsClose(Protocol):
    def close(self) -> None: ...

def shutdown(res: SupportsClose) -> None:
    res.close()

import io
shutdown(io.StringIO())      # 无需继承即满足协议
```

4. **选型**：需要**共享实现**、在运行时强制约束、或构建框架类层次 → ABC；需要**解耦**、为已有类（包括第三方）描述能力、编写库函数参数类型 → Protocol。`collections.abc`（`Iterable`、`Mapping`）是标准库中的 ABC，许多通过 `__subclasshook__` 支持结构检查。

**演进：**

1. **2.6/3.0 引入 ABC（PEP 3119）**；**3.8 引入 Protocol（PEP 544）**，把鸭子类型带入静态类型系统。

2. **3.12 泛型语法**：`class Box[T](Protocol): ...`；`runtime_checkable` 在 3.12 中改为用 `inspect.getattr_static` 检查成员，避免触发属性求值副作用。

**面试追问：**

1. **`__subclasshook__` 的作用**：为何 `isinstance([], Iterable)` 为 True 而 list 并未继承它。
   - **答**：`ABCMeta.__subclasscheck__` 会调用 ABC 的 `__subclasshook__`，`Iterable.__subclasshook__` 检查 MRO 中是否定义了 `__iter__`，有则返回 True，因此 list 无需继承就被视为虚拟子类（另一种方式是 `Iterable.register(cls)`），实现了结构化的鸭子类型检查。

2. **runtime_checkable 的局限**：只检查名字存在，性能也较差。
   - **答**：`@runtime_checkable` 协议的 `isinstance` 只检查成员名是否存在（类似 `hasattr`），不检查方法签名、参数或返回类型，所以同名不同签名的对象也会通过；而且每次都要遍历所有成员，比普通 `isinstance` 慢得多（3.12 有优化），不适合热路径。

3. **抽象属性**：`@property` + `@abstractmethod` 的组合顺序。
   - **答**：`@property` 必须在最外层、`@abstractmethod` 紧贴函数，即先写 `@property` 再写 `@abstractmethod` 最后 `def x(self)`；因为 abstractmethod 在函数上设置 `__isabstractmethod__`，property 再透传该标志，顺序反过来时 abstractmethod 无法在 property 对象上设置属性而报错（`abstractproperty` 已弃用）。

**要点：**

1. **ABC 是名义类型**：需要继承，运行时强制。

2. **Protocol 是结构类型**：无需继承，静态检查。

3. **选型**：共享实现用 ABC，解耦与描述能力用 Protocol。

---

### 81. 类型注解与 mypy

**频率：** 高

**题目：** Python 的类型注解在运行时有作用吗？你在项目中如何使用 mypy/pyright？泛型、`TypeVar`、`Optional` 等怎么写？

**方案：**

1. **运行时基本不强制**：注解存储在 `__annotations__` 中，解释器**不做类型检查**；它服务于静态检查器（mypy、pyright）、IDE 补全，以及在运行时读取注解的框架（FastAPI、Pydantic、dataclass）。

2. **现代写法**：内置泛型 `list[int]`、`dict[str, int]`（3.9）；联合类型 `int | None`（3.10）取代 `Optional[int]`；3.12 泛型语法与 `type` 别名。

```python
from collections.abc import Callable, Iterable
from typing import TypedDict, Literal, Self, override

type JSON = dict[str, "JSON"] | list["JSON"] | str | int | float | bool | None

def first[T](xs: Iterable[T], default: T | None = None) -> T | None:
    return next(iter(xs), default)

class User(TypedDict):
    id: int
    role: Literal["admin", "user"]

class Builder:
    def name(self, n: str) -> Self: ...

class Child(Builder):
    @override
    def name(self, n: str) -> Self: ...
```

3. **常用工具**：`TypedDict` 描述 dict 结构；`Literal` 限定取值；`Protocol` 结构类型；`Callable[[int], str]`；`TypeGuard`/`TypeIs` 做类型收窄；`Final`、`ClassVar`；`cast` 与 `# type: ignore[code]` 作为逃生口。

4. **工程实践**：在 `pyproject.toml` 中配置 mypy（`strict = true` 渐进启用），新代码严格、旧代码按模块放宽；CI 中强制执行；第三方库缺类型时安装 `types-xxx` stub 包；包要发布类型信息需包含 `py.typed` 标记文件。

**演进：**

1. **3.5 PEP 484 → 3.6 变量注解（PEP 526）→ 3.9 内置泛型 → 3.10 `X | Y` → 3.11 `Self` → 3.12 泛型/`type` 语法（PEP 695）、`@override`（PEP 698）→ 3.13 `TypeIs`、TypeVar 默认值（PEP 696）**。

2. **注解求值时机**：3.14 实施 PEP 649/749，注解改为**惰性求值**，前向引用不再需要字符串或 `from __future__ import annotations`。

**面试追问：**

1. **`from __future__ import annotations` 的副作用**：注解变成字符串，依赖运行时读取注解的库需 `get_type_hints` 解析。
   - **答**：PEP 563 让注解在运行时以字符串形式保存而不求值，因此 pydantic、FastAPI 等运行时读取注解的库必须调用 `typing.get_type_hints()` 在正确的命名空间中解析，若名字只在 `TYPE_CHECKING` 下导入或定义在局部作用域就会解析失败；3.14 的 PEP 649/749 改为惰性求值来取代它。

2. **协变与逆变**：为什么 `list[Dog]` 不是 `list[Animal]` 的子类型，而 `Sequence[Dog]` 是。
   - **答**：list 可变，若 `list[Dog]` 是 `list[Animal]` 的子类型，就能经由后者 `append(Cat())` 破坏前者，所以可变容器是不变（invariant）的；`Sequence` 只读、只产出元素，因此是协变的；逆变出现在参数位置，例如 `Callable[[Animal], None]` 是 `Callable[[Dog], None]` 的子类型。

3. **mypy 与 pyright 的差异**：速度、推断严格程度、IDE 集成。
   - **答**：pyright 用 TypeScript 编写，增量检查快得多，是 VS Code Pylance 的引擎，默认也检查未注解函数并做更积极的推断与收窄；mypy 是参考实现，插件生态更丰富（Django、pydantic 插件），默认跳过未注解函数体，两者在部分推断规则上结论不同，项目应固定使用一种。

**要点：**

1. **注解是元数据**：运行时不强制，由静态检查器与框架使用。

2. **使用现代语法**：`list[int]`、`X | None`、`def f[T]`。

3. **渐进式严格**：在 CI 中运行 mypy/pyright，逐步收紧。

---

### 82. `__new__` vs `__init__` 与单例模式

**频率：** 中

**题目：** `__new__` 和 `__init__` 有什么区别？在 Python 里实现单例有哪些方式，哪种最推荐？

**方案：**

1. **职责区分**：`__new__(cls, ...)` 是**静态方法（隐式）**，负责**创建并返回实例**；`__init__(self, ...)` 负责**初始化**已创建的实例，返回 `None`。调用 `Cls(...)` 时由 `type.__call__` 先调 `__new__`，若返回的是 `cls` 的实例，再调 `__init__`。

2. **`__new__` 的必要场景**：子类化不可变类型（`int`、`str`、`tuple`），因为值必须在创建时确定；实现对象缓存/驻留；控制返回其他类型的实例。

```python
class Celsius(float):
    def __new__(cls, value: float):
        if value < -273.15:
            raise ValueError("too cold")
        return super().__new__(cls, value)   # 不可变类型只能在 __new__ 中定值

# 单例方式一：模块级实例（最 Pythonic）
# config.py:  settings = Settings()

# 方式二：__new__ 缓存
class Singleton:
    _instance = None
    def __new__(cls, *args, **kwargs):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
        return cls._instance
```

3. **单例实现对比**：
   - **模块级实例**：模块只导入一次（缓存在 `sys.modules`），天然单例，最简单推荐。
   - **`__new__` 缓存**：注意 `__init__` **每次 `Cls()` 都会再次执行**，可能重置状态。
   - **元类 `__call__`**：可完全拦截构造，避免重复 `__init__`。
   - **`functools.cache` 修饰工厂函数**。

4. **线程安全**：多线程同时首次创建可能产生两个实例，需要加锁双重检查；在 free-threaded 构建下尤其要注意。

**演进：**

1. **社区观点变化**：单例被视为全局状态的变体，现代项目更倾向**依赖注入**（如 FastAPI `Depends`）以便测试替换。

2. **free-threading（3.13+）**：过去依赖 GIL 的「看起来原子」的懒初始化代码在无 GIL 构建中需要显式加锁。

**面试追问：**

1. **`__new__` 返回非本类实例时**：`__init__` 不会被调用。
   - **答**：`type.__call__` 只有在 `__new__` 返回的对象是 cls（或其子类）的实例时才调用 `__init__`，返回其他类型时直接把该对象作为结果、不调用任何 `__init__`；这使 `__new__` 可以实现工厂、缓存或返回已有实例。

2. **单例与测试**：如何在测试中重置单例或注入替身。
   - **答**：单例本质是全局状态，会在测试之间泄漏，所以应提供重置钩子（如在 pytest fixture 中清空 `_instance` 或调用 `cache_clear()`），或用 `monkeypatch` 替换获取函数；更好的设计是依赖注入，通过参数或工厂传入依赖，测试时直接传 fake，而不是在业务代码里直接调用 `Singleton()`。

3. **Borg 模式**：所有实例共享 `__dict__` 的替代方案。
   - **答**：Borg（Monostate）模式让每个实例在 `__init__` 中执行 `self.__dict__ = self._shared_state`，实例各不相同（`is` 为 False）但共享全部状态；它关注共享状态而非唯一身份，子类化更自然，但同样有全局状态的问题，Python 中更惯用的做法是直接使用模块级对象。

**要点：**

1. **new 创建，init 初始化**：`__new__` 返回实例，`__init__` 返回 None。

2. **不可变类型子类化用 `__new__`**。

3. **单例首选模块级实例**：或依赖注入。

---

<!-- #endregion -->

<!-- #region Python · 五、内存管理与运行时 (83–87) -->

### 83. 引用计数与分代垃圾回收

**频率：** 高

**题目：** CPython 是如何管理内存的？引用计数和分代 GC 各自负责什么？

**方案：**

1. **引用计数为主**：每个对象头有 `ob_refcnt`，被引用时 +1、引用解除时 -1，**归零立即释放**。优点是确定性、及时（文件在离开作用域时就会关闭）；缺点是每次赋值都有计数开销，且**无法处理循环引用**。`sys.getrefcount(x)` 可查看（结果比实际多 1，因为参数本身也是引用）。

2. **分代循环 GC 为辅**：`gc` 模块只追踪**容器对象**（list、dict、实例等，int/str 不追踪）。新对象进入第 0 代，存活下来的晋升到更老的代；分配数超过阈值时触发对应代的回收。依据是「大部分对象朝生夕死」的弱分代假说。

3. **检测循环的算法**：对候选集合中每个对象复制引用计数，再减去集合**内部**相互引用的次数；剩余计数 > 0 的对象被外部引用、可达，以它们为根做传播；其余不可达的就是垃圾环。

```python
import gc
print(gc.get_threshold())   # 各代阈值，如 (2000, 10, 0)，因版本而异
gc.disable()                # 批处理任务可临时关闭循环 GC 以减少停顿
...
gc.collect(); gc.enable()
gc.freeze()                 # 3.7+：fork 前冻结对象，避免写时复制失效
```

4. **内存分配器**：小对象（≤512 字节）由 **pymalloc** 以 arena/pool/block 三级管理，释放的内存常留在池中复用而**不立即归还操作系统**，所以进程 RSS 不一定下降。

**演进：**

1. **3.12 永生对象（PEP 683）**：`None`、小整数等引用计数固定，不再修改，减少缓存行争用，为多核并行铺路。

2. **3.13 free-threaded 构建**：采用**偏向引用计数**（biased reference counting）与 mimalloc 分配器；**3.14 引入增量式 GC**，把老年代的回收拆成小步，降低长尾停顿。

**面试追问：**

1. **为什么 `del x` 不一定释放内存**：`del` 只删除名字、减少计数，其他引用仍在；释放的内存也可能留在 pymalloc 中。
   - **答**：`del x` 只删除名字绑定并把引用计数减一，只要还有其他引用（容器、闭包、循环引用、交互式 `_`）对象就不会释放；即使释放了，小对象内存也会回到 pymalloc 的 arena/pool 中复用，只有整个 arena 空闲才归还给 OS，所以 RSS 可能不下降。

2. **Instagram 关闭 GC 的案例**：prefork 模型中 GC 触碰对象头导致写时复制失效，`gc.freeze()` 的由来。
   - **答**：Instagram 使用 uWSGI 预 fork 模型，希望子进程靠写时复制共享父进程内存，但 GC 遍历对象时会修改对象头（GC 链表指针、引用计数），导致共享页被复制、内存暴涨；因此先禁用 GC，后来推动 3.7 加入 `gc.freeze()`，在 fork 前把现有对象移入永久代使 GC 不再扫描它们。

3. **如何排查内存泄漏**：`tracemalloc` 快照对比、`gc.get_referrers`、objgraph、memray。
   - **答**：先用 `tracemalloc.take_snapshot()` 在两个时间点做 `compare_to(..., 'traceback')` 找出增长最快的分配位置，再用 `gc.get_referrers` 或 objgraph 的 `show_growth`/`show_backrefs` 找到是谁持有对象；生产环境可用 memray 低开销分析，常见根因是全局缓存、未注销的回调和无界队列。

**要点：**

1. **引用计数为主**：归零立即回收，确定性强。

2. **分代 GC 处理循环引用**：只追踪容器对象。

3. **内存不一定归还 OS**：pymalloc 复用池内存。

4. **调优**：批处理可调阈值或冻结，预派生服务用 `gc.freeze()`。

---

### 84. 循环引用与 `weakref`

**频率：** 中

**题目：** 什么情况下会产生循环引用？它会造成什么问题？如何用 `weakref` 打破循环、实现不阻止回收的缓存？

**方案：**

1. **常见来源**：父子双向引用（树节点 `parent`/`children`）、对象持有绑定了自身的回调（`self.cb = self.handle`）、异常对象持有 traceback→帧→局部变量（其中又引用异常本身）、闭包引用自身。

2. **问题**：循环中的对象引用计数永不为零，只能等循环 GC，**释放时机不确定**、内存峰值升高；大对象图会让 GC 扫描耗时变长造成停顿。

3. **`weakref` 打破循环**：弱引用不增加引用计数，对象被回收后弱引用返回 `None`。

```python
import weakref

class Node:
    def __init__(self, parent: "Node | None" = None) -> None:
        self.children: list[Node] = []
        self._parent = weakref.ref(parent) if parent else None
    @property
    def parent(self) -> "Node | None":
        return self._parent() if self._parent else None

cache: weakref.WeakValueDictionary[str, object] = weakref.WeakValueDictionary()
class Big: ...
obj = Big(); cache["k"] = obj
del obj
print("k" in cache)        # False，对象已被回收，缓存条目自动消失
```

4. **相关工具**：`WeakValueDictionary`/`WeakKeyDictionary`/`WeakSet` 做不延长生命周期的缓存与注册表；`weakref.WeakMethod` 用于绑定方法回调（普通 `ref` 指向绑定方法会立即失效）；`weakref.finalize` 注册可靠的清理回调，替代 `__del__`。

5. **限制**：`int`、`str`、`tuple`、`list`、`dict` 等内置类型实例不能被弱引用（子类可以）；`__slots__` 类需要声明 `"__weakref__"`。

**演进：**

1. **3.4 PEP 442 安全终结**：带 `__del__` 的对象处于循环中也能被正确回收，以前会进入 `gc.garbage` 永远泄漏。

2. **3.4 `weakref.finalize`** 成为推荐的资源清理钩子；异常处理中 `except E as e` 结束时自动 `del e`，减少 traceback 引起的循环。

**面试追问：**

1. **为何 `except ... as e` 之后 e 不可用**：Python 3 自动删除以避免帧循环引用。
   - **答**：Python 3 在 except 块结束时自动执行 `del e`，因为异常的 `__traceback__` 引用了当前帧，而帧又通过局部变量引用了异常，形成循环引用，会让帧内所有局部变量拖到 GC 时才释放；需要在块外使用时应先赋值给另一个变量。

2. **观察者模式中的内存泄漏**：订阅者未取消订阅导致被事件源长期持有，弱引用如何解决。
   - **答**：事件源持有订阅者 bound method 的强引用，订阅者即使不再使用也无法回收；改用 `weakref.WeakMethod`（bound method 必须用它，普通弱引用会立刻失效）或 `WeakSet` 保存订阅者，对象回收后条目自动消失，或在弱引用回调中移除订阅。

3. **WeakValueDictionary 与 lru_cache 的区别**：前者不控制容量、只在对象无人使用时失效。
   - **答**：`WeakValueDictionary` 是身份映射：只要外部仍有强引用就能取到，没有容量上限也不做 LRU 淘汰，对象一旦没有强引用条目就消失，适合对象去重；`lru_cache` 持有强引用、按容量淘汰最久未用项，即使没人使用也保留结果，适合缓存计算结果。

**要点：**

1. **循环引用延迟回收**：依赖 GC 且时机不确定。

2. **弱引用不计数**：用于反向指针、缓存与回调。

3. **清理用 finalize**：不要依赖 `__del__`。

---

### 85. GIL 深入：3.12 每解释器 GIL 与 3.13 free-threading

**频率：** 高

**题目：** GIL 具体是怎么调度线程的？Python 3.12 的 per-interpreter GIL 和 3.13 的 free-threaded 构建分别是什么，对生产环境意味着什么？

**方案：**

1. **GIL 的调度机制**：自 3.2 的「新 GIL」起，持有 GIL 的线程最多运行一个**切换间隔**（`sys.getswitchinterval()`，默认 5ms），期间有其他线程等待时会设置「请求释放」标志，解释器在字节码边界检查后让出。阻塞 I/O 和许多 C 扩展（NumPy、zlib、hashlib）会主动释放 GIL。**`x += 1` 这类多字节码操作并非原子**，仍需锁。

2. **3.12 每解释器 GIL（PEP 684）**：一个进程内可以有多个**子解释器**，每个子解释器拥有**独立的 GIL** 和独立的模块状态，因此能在同一进程内实现多核并行，且比多进程启动更快、无需跨进程通信。3.12 仅通过 C API 提供；**3.14 新增 `concurrent.interpreters` 模块（PEP 734）与 `InterpreterPoolExecutor`**，可在 Python 层使用。对象不能跨解释器直接共享，需通过队列传递。

3. **3.13 free-threaded 构建（PEP 703）**：单独编译的 `python3.13t`，**彻底移除 GIL**，线程可真正并行执行 Python 字节码。实现上依赖偏向引用计数、永生对象、mimalloc、内置容器的**每对象细粒度锁**、延迟引用计数等。

```python
import sys, sysconfig
print(sysconfig.get_config_var("Py_GIL_DISABLED"))  # 1 表示 free-threaded 构建
print(sys._is_gil_enabled())                        # 3.13+：运行时 GIL 是否实际启用
# 运行：PYTHON_GIL=0 python3.13t app.py  或  python3.13t -X gil=0 app.py
```

4. **生产意义与代价**：3.13 中 free-threading 为**实验性**，单线程性能下降明显（约 40%，因专门化解释器被禁用）；**3.14（PEP 779）进入「官方支持但非默认」阶段**，单线程开销降到约 5%–10%。导入未声明支持 free-threading 的 C 扩展时，解释器会**自动重新启用 GIL** 并发出警告。生态（NumPy、Cython、PyO3 等）正在逐步提供 `cp313t` 轮子。

5. **当前选型**：CPU 密集仍首选 `multiprocessing` 或释放 GIL 的原生扩展；在依赖已就绪、可控的服务中可以试点 free-threaded 构建；I/O 密集用 asyncio 或线程不受影响。

**演进：**

1. **3.2 新 GIL**：从「每 100 条字节码检查」改为基于时间间隔，修复了多核上的护航效应。

2. **3.12 → 3.13 → 3.14**：每解释器 GIL（C API）→ 实验性无 GIL 构建 → 无 GIL 官方支持 + Python 层子解释器 API；PEP 703 规划最终在生态成熟后让无 GIL 成为默认。

**面试追问：**

1. **free-threading 下哪些代码会出问题**：依赖 GIL 隐式保护的懒初始化、非原子的「检查后修改」、C 扩展中的全局状态。
   - **答**：原先依赖 GIL 隐式串行化的代码在真正并行时会暴露竞态：「检查后修改」（`if k not in d: d[k] = ...`）、懒初始化单例、`x += 1` 计数器都需要显式加锁；内置容器的单个操作仍由每对象锁保护，但 C 扩展若使用全局状态或假设持有 GIL，必须声明 `Py_mod_gil` 支持，否则导入时会重新启用 GIL。

2. **子解释器 vs 多进程**：内存隔离程度、启动开销、数据传递方式、C 扩展兼容性（扩展需支持多阶段初始化）。
   - **答**：子解释器（3.12 每解释器 GIL，3.14 的 `concurrent.interpreters`）在同一进程内运行，启动和内存开销小于进程，通过可共享对象或队列传递数据，但隔离性不如进程（一个崩溃会拖垮整个进程），且 C 扩展必须支持多阶段初始化与每模块状态；多进程完全隔离、兼容所有扩展，但启动和序列化开销更大。

3. **如何验证 GIL 是瓶颈**：多线程 CPU 利用率封顶在单核 100%，py-spy 中可观察 GIL 等待。
   - **答**：若 CPU 密集的多线程程序 CPU 使用率封顶在约 100%（单核），增加线程也不提升吞吐，就说明受 GIL 限制；`py-spy top --gil` 或 `py-spy record --gil` 可显示线程等待 GIL 的情况，换成多进程后吞吐随核数线性提升可进一步验证。

**要点：**

1. **GIL 按时间片切换**：I/O 与 C 扩展会释放 GIL，但不保证应用层原子性。

2. **3.12 每解释器 GIL**：子解释器各自持锁，3.14 有 Python 层 API。

3. **3.13 free-threaded**：可选构建，3.14 官方支持但非默认，依赖 C 扩展生态。

4. **务实选型**：CPU 密集仍以多进程/原生扩展为主，free-threading 逐步试点。

---

### 86. 字节码与 CPython 解释器

**频率：** 中

**题目：** Python 代码是如何执行的？`.pyc` 文件是什么？Python 3.11 为什么会快 25% 左右？

**方案：**

1. **执行流程**：源码 → 分词 → **PEG 解析器**生成 AST → 编译器生成**字节码**（`code` 对象）→ CPython 虚拟机（基于栈的求值循环 `ceval`）逐条执行。可用 `dis` 模块查看字节码。

```python
import dis

def add(a, b):
    return a + b

dis.dis(add)
#   RESUME        0
#   LOAD_FAST_LOAD_FAST (a, b)   # 3.13 合并指令
#   BINARY_OP     0 (+)
#   RETURN_VALUE
print(add.__code__.co_varnames, add.__code__.co_consts)
```

2. **`.pyc` 缓存**：被导入的模块编译后缓存到 `__pycache__/mod.cpython-312.pyc`（PEP 3147），文件头包含魔数和源文件时间戳/哈希，源文件未改变时跳过编译。**直接运行的主脚本不会缓存**。`.pyc` 只省编译时间，不提升执行速度。

3. **3.11 Faster CPython**：**专门化自适应解释器（PEP 659）**——热点字节码在运行中被替换成针对观察到的类型的特化版本（如 `BINARY_OP_ADD_INT`、`LOAD_ATTR_INSTANCE_VALUE`），类型变化时去优化回通用版本；**零成本异常**（try 块无运行开销）；更轻量的帧对象（按需创建）；Python 函数调用不再递归 C 栈。

4. **代码层面的性能启示**：局部变量访问（`LOAD_FAST`）比全局变量快；保持类型稳定（同一调用点不混用 int/float）让特化更有效；内置函数和 C 实现的库通常快于手写循环。

**演进：**

1. **3.9 PEG 解析器（PEP 617）** 取代 LL(1)，使 `match`、括号化 with 等语法成为可能。

2. **3.11 专门化解释器 → 3.12 推导式内联、`sys.monitoring`（PEP 669）低开销监控 → 3.13 实验性 copy-and-patch JIT（PEP 744，需编译时开启）**。

**面试追问：**

1. **CPython vs PyPy**：PyPy 的追踪 JIT 对纯 Python 循环快数倍，但 C 扩展兼容性较弱。
   - **答**：PyPy 的追踪 JIT 把热循环编译为机器码，纯 Python 计算通常快 4–10 倍，但它通过 cpyext 模拟 CPython C API，NumPy 等 C 扩展较慢或不兼容，预热较慢，版本也常落后于 CPython；CPython 3.13 起有实验性 JIT，但提升仍有限。

2. **为什么局部变量更快**：局部变量用数组下标访问，全局变量需字典查找。
   - **答**：编译器在编译期给局部变量分配固定下标，`LOAD_FAST` 直接按下标从帧的数组取值；全局和内置名需要 `LOAD_GLOBAL` 依次查模块和 builtins 字典（3.11+ 的特化和内联缓存缩小了差距但仍更慢），所以热循环中常把全局函数赋给局部变量。

3. **`.pyc` 能用来保护源码吗**：不能，可轻松反编译，且字节码格式随版本变化。
   - **答**：不能：`.pyc` 只是编译后的字节码缓存，用 `dis`、pycdc、decompyle3 等工具就能还原出接近原始的代码，而且格式和 magic number 每个小版本都会变，跨版本不能运行；真正的保护手段是把核心逻辑放在服务端、用 Cython/Nuitka 编译为本地代码，或依靠许可证约束。

**要点：**

1. **源码 → AST → 字节码 → 栈式虚拟机**。

2. **`.pyc` 只缓存编译结果**：不加速执行。

3. **3.11 提速核心**：专门化自适应解释器与零成本异常。

4. **JIT 在路上**：3.13 起实验性 JIT。

---

### 87. 性能分析：cProfile 与内存剖析

**频率：** 中

**题目：** 线上一个 Python 服务变慢了，你会如何定位瓶颈？常用的 CPU 与内存分析工具有哪些？

**方案：**

1. **先测量后优化**：确定是 CPU、I/O 等待、锁竞争还是内存/GC 问题。用 `time.perf_counter` 做粗粒度打点，用 `timeit` 做微基准测试（自动多次运行、关闭 GC 干扰）。

2. **cProfile 确定性分析**：记录每个函数的调用次数、`tottime`（自身耗时）、`cumtime`（含子调用耗时）。开销较大（可能使程序慢 1 倍以上），适合离线复现。

```python
import cProfile, pstats

with cProfile.Profile() as pr:          # 3.8+ 支持上下文管理器
    run_job()
pstats.Stats(pr).sort_stats("cumulative").print_stats(15)
# 命令行：python -m cProfile -o out.prof app.py ；用 snakeviz out.prof 可视化
```

3. **采样分析器（生产首选）**：**py-spy** 可 `py-spy top --pid` / `py-spy record -o flame.svg --pid` 直接附加到运行中进程生成火焰图，几乎无开销、无需改代码；`--gil` 可显示持有 GIL 的线程；**Scalene** 同时区分 Python/原生时间与内存。

4. **行级与内存**：`line_profiler`（`@profile` + `kernprof`）定位具体行；`tracemalloc` 对比两次快照找内存增长点；**memray** 追踪原生分配并生成火焰图。

5. **常见优化方向**：算法与数据结构（list 查找改 set）、减少属性/全局查找、用内置函数和推导式、批量 I/O、缓存、把热点下沉到 NumPy/Cython/Rust、并发化 I/O。

**演进：**

1. **3.12 支持 Linux `perf` 原生分析（`-X perf`）**，可看到 Python 函数名；`sys.monitoring`（PEP 669）为分析器和调试器提供低开销钩子。

2. **工具从确定性走向采样**：生产环境普遍采用 py-spy、Pyroscope 等持续剖析方案；3.15 计划在标准库加入采样分析器（PEP 799 `profiling` 包）。

**面试追问：**

1. **tottime 与 cumtime 怎么读**：哪个用于找「自身慢」的函数，哪个用于找「入口慢」的调用链。
   - **答**：tottime 是函数自身代码的耗时（不含子调用），按它排序可找出真正「自身慢」的热点函数；cumtime 包含所有子调用的累计耗时，按它排序可从入口沿调用链自上而下定位最慢的分支。

2. **cProfile 对异步代码的局限**：协程挂起时间被归到事件循环，需用 asyncio 调试模式或采样分析器。
   - **答**：cProfile 是确定性的函数调用钩子，协程在 `await` 处挂起后，等待 I/O 的时间会被算到 `select`/`_run_once` 等事件循环函数上而非业务协程，调用关系也被打乱；应使用支持 async 的 pyinstrument 或 py-spy 等采样分析器，并配合 asyncio 调试模式（`PYTHONASYNCIODEBUG=1` 会报告阻塞超过 100ms 的回调）。

3. **内存持续增长如何定位**：tracemalloc 快照比较 + 按 traceback 分组。
   - **答**：启动时 `tracemalloc.start(25)` 记录足够深的调用栈，稳定运行后定期 `take_snapshot()`，用 `snap2.compare_to(snap1, 'traceback')` 按分配调用栈分组，找到持续增长的那一项；再结合 `gc.get_referrers` 或 objgraph 确认是谁持有这些对象。

**要点：**

1. **先测量**：cProfile 离线分析，py-spy 线上采样。

2. **读懂指标**：tottime 看自身，cumtime 看调用链。

3. **内存分析**：tracemalloc/memray 定位增长点。

4. **优化顺序**：算法优先，其次下沉原生扩展。

---

<!-- #endregion -->

<!-- #region Python · 六、并发与异步 (88–92) -->

### 88. threading vs multiprocessing vs asyncio 选型

**频率：** 高

**题目：** Python 中 threading、multiprocessing、asyncio 分别适用于什么场景？给你一个爬虫、一个图像批处理、一个高并发 API 网关，你分别怎么选？

**方案：**

1. **threading**：受 GIL 限制，CPU 密集无法并行；但 I/O 等待会释放 GIL，适合**中等并发的阻塞 I/O**，尤其是调用只有同步接口的库（requests、boto3、数据库驱动）。线程由 OS 抢占调度，需要锁保护共享状态，每线程占用 MB 级栈，通常几十到几百个。

2. **multiprocessing**：每个进程独立解释器与 GIL，适合 **CPU 密集**任务（图像处理、数值计算、解析）。代价是进程启动开销、参数与结果需 **pickle 序列化**，内存不共享（可用 `shared_memory`）。

3. **asyncio**：单线程事件循环 + 协作式调度，在 `await` 点切换，适合**海量并发 I/O**（万级连接）。前提是整条调用链都是异步库（httpx/aiohttp、asyncpg）；任何阻塞调用都会卡住整个循环。

```python
from concurrent.futures import ProcessPoolExecutor
import asyncio, httpx

async def crawl(urls: list[str]) -> list[int]:                # I/O 密集、大量并发
    async with httpx.AsyncClient(timeout=10) as client:
        sem = asyncio.Semaphore(100)                          # 限制并发
        async def one(u: str) -> int:
            async with sem:
                return (await client.get(u)).status_code
        return await asyncio.gather(*(one(u) for u in urls))

def resize_all(paths: list[str]) -> None:                     # CPU 密集
    with ProcessPoolExecutor() as pool:
        list(pool.map(resize, paths, chunksize=16))
```

4. **场景结论**：爬虫 → asyncio（+ 信号量限流）；图像批处理 → 多进程池（或 NumPy/OpenCV 释放 GIL 后用线程）；API 网关 → asyncio 框架（FastAPI/uvicorn）+ 多 worker 进程利用多核。**混合模式**很常见：asyncio 主循环 + `to_thread` 处理阻塞调用 + 进程池处理 CPU 计算。

**演进：**

1. **2.6 multiprocessing → 3.2 concurrent.futures → 3.4 asyncio → 3.5 async/await → 3.11 TaskGroup**。

2. **3.13/3.14 free-threading 与子解释器**：未来 CPU 密集任务可能回归线程或 `InterpreterPoolExecutor`，降低多进程的序列化成本。

**面试追问：**

1. **多进程启动方式**：`fork`、`spawn`、`forkserver` 的区别；3.14 起 Linux 默认改为 `forkserver`，fork 与线程混用为何危险。
   - **答**：`fork` 复制父进程（快，但继承所有内存、锁和文件描述符），`spawn` 启动全新解释器并重新导入主模块（慢但干净，macOS/Windows 默认），`forkserver` 从一个干净的单线程服务进程 fork；fork 只复制调用线程，其他线程持有的锁在子进程中永远处于锁定状态，可能死锁，因此 3.12 起多线程进程中 fork 会发出 `DeprecationWarning`，3.14 起 Linux 默认改为 forkserver。

2. **asyncio 能利用多核吗**：单个事件循环不能，需多进程部署（gunicorn + uvicorn workers）。
   - **答**：不能：一个事件循环运行在单个线程上，同一时刻只执行一个协程，CPU 部分只用一个核；要利用多核需要运行多个进程、每个进程一个事件循环（如 `gunicorn -k uvicorn.workers.UvicornWorker -w N`），或用 `run_in_executor` 把 CPU 任务交给 `ProcessPoolExecutor`。

3. **线程数如何确定**：I/O 密集按「等待时间/计算时间」比例估算，并受下游连接池限制。
   - **答**：经验公式为线程数 ≈ 核数 × (1 + 等待时间/计算时间)，例如 90% 时间在等网络则约为 10 倍核数；但上限受下游约束（数据库连接池大小、API 限流、文件描述符），最终应通过压测观察吞吐和延迟的拐点确定，并给所有 I/O 设置超时。

**要点：**

1. **CPU 密集 → 多进程**：或释放 GIL 的原生扩展。

2. **阻塞 I/O 中等并发 → 线程**。

3. **海量并发 I/O → asyncio**：要求全链路异步。

4. **组合使用**：asyncio + 线程池 + 进程池按负载分工。

---

### 89. asyncio 事件循环、协程与 Task

**频率：** 高

**题目：** asyncio 的事件循环是怎么工作的？协程、Task、Future 有什么区别？`await` 时到底发生了什么？

**方案：**

1. **事件循环**：单线程循环，反复执行：运行就绪队列中的回调 → 用 selector（epoll/kqueue/IOCP）等待 I/O 事件或最近的定时器 → 把就绪的回调加入队列。`asyncio.run(main())` 创建循环、运行到完成并清理。

2. **三个概念**：
   - **协程**：`async def` 函数调用返回的对象，**不会自动运行**，必须被 await 或包装成 Task。
   - **Future**：表示未来结果的低层对象，可设置结果/异常，供回调使用。
   - **Task**：Future 的子类，驱动一个协程运行；`asyncio.create_task(coro)` 立即将其调度到循环中，实现**并发**。

3. **`await` 的本质**：`await x` 让出控制权，直到 x 完成。底层是协程沿 `await` 链把一个未完成的 Future 交给 Task，Task 在 Future 上注册回调后返回事件循环；Future 完成时回调把 Task 重新放入就绪队列，协程从挂起点恢复。**没有 `await` 就没有切换**——这就是协作式调度。

```python
import asyncio

async def fetch(i: int) -> int:
    await asyncio.sleep(1)               # 让出控制权
    return i

async def main() -> None:
    # 顺序执行：约 3 秒
    r1 = [await fetch(i) for i in range(3)]
    # 并发执行：约 1 秒；任一失败会取消其余任务
    async with asyncio.TaskGroup() as tg:
        tasks = [tg.create_task(fetch(i)) for i in range(3)]
    print(r1, [t.result() for t in tasks])

asyncio.run(main())
```

4. **常见坑**：忘记 `await`（得到 "coroutine was never awaited" 警告）；`create_task` 后不保存引用，Task 可能被垃圾回收；`gather` 默认一个失败不会取消其他任务；用 `asyncio.timeout()` 设置超时，取消通过向协程抛入 `CancelledError` 实现，不要吞掉它。

**演进：**

1. **3.4 asyncio（基于 `yield from`）→ 3.5 `async/await` → 3.7 `asyncio.run`、上下文变量 `contextvars`**。

2. **3.11 结构化并发**：`TaskGroup`、`asyncio.timeout`、`ExceptionGroup`；3.12 eager task factory 让可同步完成的协程免于调度开销；3.14 提供 `python -m asyncio ps/pstree` 查看运行中的任务。

**面试追问：**

1. **`gather` vs `TaskGroup` vs `wait`**：错误传播与取消语义的区别。
   - **答**：`gather` 默认把第一个异常立即传给调用者但不取消其他任务（`return_exceptions=True` 则把异常收集为结果）；`TaskGroup`（3.11）在任一任务失败时取消其余任务，等待全部结束后抛出 `ExceptionGroup`，实现结构化并发；`wait` 不抛异常，按 `return_when` 返回 (done, pending)，由调用者自行检查结果和取消。

2. **为什么 Task 要保存强引用**：事件循环只持有弱引用。
   - **答**：asyncio 内部只用 WeakSet 记录任务，`asyncio.create_task(...)` 的返回值若没有被保存，任务可能在执行中途被垃圾回收而静默消失；应把任务放入集合并通过 `add_done_callback(tasks.discard)` 移除，或者使用 TaskGroup。

3. **uvloop**：基于 libuv 的事件循环替代实现，为何能提升 2–4 倍性能。
   - **答**：uvloop 用 Cython 实现了 asyncio 事件循环接口，底层基于 libuv（Node.js 的 I/O 库），把调度、socket 读写和 transport/protocol 等热路径放到 C 层执行，减少了 Python 层开销，因此在网络 I/O 密集场景通常快 2–4 倍；只需调用 `uvloop.run()` 即可替换，但不支持 Windows。

**要点：**

1. **协程不会自动运行**：需 await 或 create_task。

2. **await 是让出点**：协作式调度，无 await 不切换。

3. **用 TaskGroup**：结构化并发，失败自动取消兄弟任务。

4. **取消即异常**：不要吞掉 `CancelledError`。

---

### 90. concurrent.futures

**频率：** 中

**题目：** `concurrent.futures` 提供了什么抽象？`ThreadPoolExecutor` 与 `ProcessPoolExecutor` 使用时有哪些注意事项？

**方案：**

1. **统一抽象**：`Executor` 接口（`submit`、`map`、`shutdown`）+ `Future` 对象（`result(timeout)`、`exception()`、`cancel()`、`add_done_callback`），让线程池与进程池可以互换。

2. **两种迭代结果方式**：`executor.map(fn, items)` 按**输入顺序**返回结果，遇到第一个异常时在迭代处抛出；`as_completed(futures)` 按**完成顺序**产出，适合尽早处理结果并逐个处理异常。

```python
from concurrent.futures import ThreadPoolExecutor, as_completed
import urllib.request

def fetch(url: str) -> int:
    with urllib.request.urlopen(url, timeout=5) as r:
        return len(r.read())

urls = ["https://example.com", "https://python.org"]
with ThreadPoolExecutor(max_workers=8) as pool:
    futs = {pool.submit(fetch, u): u for u in urls}
    for fut in as_completed(futs):
        try:
            print(futs[fut], fut.result())
        except Exception as e:                  # 子任务异常在 result() 时重新抛出
            print(futs[fut], "failed:", e)
```

3. **线程池注意**：默认 `max_workers = min(32, os.cpu_count() + 4)`；任务内异常不会自动打印，**不调用 `result()` 就会被静默吞掉**；不要在线程池任务里等待同一个池的其他任务（易死锁）。

4. **进程池注意**：函数和参数必须**可 pickle**（不能是 lambda、局部函数）；Windows/macOS 使用 `spawn` 启动，**入口代码必须放在 `if __name__ == "__main__":` 下**；小任务用 `chunksize` 减少 IPC 次数；`max_tasks_per_child`（3.11）可定期重启 worker 防内存泄漏。

5. **与 asyncio 协作**：`loop.run_in_executor(pool, fn, *args)` 或 `asyncio.to_thread(fn)` 把阻塞函数交给池执行并返回可 await 的对象。

**演进：**

1. **3.2 引入（PEP 3148）**；3.9 `shutdown(cancel_futures=True)`；3.11 `max_tasks_per_child`。

2. **3.14 `InterpreterPoolExecutor`**：基于子解释器的执行器，兼具进程级隔离与更低的启动开销。

**面试追问：**

1. **map 遇到异常后其余任务怎样**：其余任务仍会继续执行，只是迭代被中断。
   - **答**：`executor.map` 一开始就把所有任务提交到池中，迭代结果时遇到第一个异常就从迭代器抛出，后续结果无法再取，但其他已提交的任务仍会在后台执行完（3.9+ 可用 `shutdown(cancel_futures=True)` 取消未开始的任务）；需要逐个处理异常时应使用 `submit` + `as_completed`。

2. **进程池中 worker 崩溃**：`BrokenProcessPool` 的含义与恢复。
   - **答**：某个 worker 进程异常终止（段错误、被 OOM killer 杀掉、`os._exit`）时，池无法确定哪些任务丢失，于是把整个池标记为 broken，所有未完成的 future 都抛 `BrokenProcessPool`，之后的 `submit` 也会失败；恢复方法是捕获后重建 executor 并重新提交未完成的幂等任务，同时排查根因或用 `max_tasks_per_child` 定期回收 worker。

3. **如何设置整体超时**：`as_completed(futs, timeout=...)` 与 `wait(..., return_when=FIRST_EXCEPTION)`。
   - **答**：`as_completed(futs, timeout=T)` 的 T 是从调用开始计算的总截止时间，超时抛 `TimeoutError`；`wait(futs, timeout=T, return_when=FIRST_EXCEPTION)` 返回 (done, not_done) 而不抛异常，便于在任一任务失败或超时时对剩余任务调用 `f.cancel()`；注意已经开始运行的线程任务无法被强制终止。

**要点：**

1. **统一接口**：线程池与进程池可互换。

2. **一定要取 result**：否则异常被静默吞掉。

3. **进程池要可 pickle**：入口放在 `__main__` 守卫下。

4. **桥接 asyncio**：用 `run_in_executor`/`to_thread`。

---

### 91. async 代码中误用阻塞调用

**频率：** 高

**题目：** 在 async 函数里调用 `time.sleep` 或 `requests.get` 会发生什么？如何发现和修复这类问题？

**方案：**

1. **现象**：事件循环是单线程的，阻塞调用期间**所有其他协程都无法运行**——延迟飙升、心跳超时、吞吐骤降，而 CPU 利用率可能很低。这类问题在压测前往往不可见。

2. **常见阻塞来源**：`time.sleep`、`requests`、同步数据库驱动（`psycopg2`、`pymysql`）、文件 I/O、`subprocess.run`、DNS 解析、大 JSON 序列化、CPU 密集计算（加密、图像处理），以及在 async 路由里调用的同步 SDK。

```python
import asyncio, time, httpx

async def bad() -> None:
    time.sleep(1)                         # 阻塞整个事件循环

async def good(client: httpx.AsyncClient) -> None:
    await asyncio.sleep(1)                # 非阻塞等待
    await client.get("https://example.com")              # 异步 HTTP 客户端
    data = await asyncio.to_thread(legacy_sync_call)     # 阻塞库卸载到线程
    loop = asyncio.get_running_loop()
    result = await loop.run_in_executor(proc_pool, cpu_heavy, data)  # CPU 任务放进程池
```

3. **修复策略**：
   - **换成异步库**：httpx/aiohttp、asyncpg、aiofiles、`asyncio.create_subprocess_exec`。
   - **无法替换时卸载**：`asyncio.to_thread()` 放到默认线程池（I/O 阻塞）；CPU 密集用进程池。
   - **长循环让出**：在大批量处理中定期 `await asyncio.sleep(0)`。

4. **检测手段**：开启 asyncio 调试模式（`PYTHONASYNCIODEBUG=1` 或 `asyncio.run(main(), debug=True)`），超过 `loop.slow_callback_duration`（默认 100ms）的回调会被记录日志；监控事件循环延迟（定时任务实际触发时间与预期的差值）；py-spy 采样查看循环线程卡在哪里；`flake8-async`/Ruff `ASYNC` 规则做静态检查。

5. **框架层面**：FastAPI 中 `def`（同步）路由会被自动放入线程池执行，而 `async def` 路由在事件循环上运行——**在 `async def` 路由里调用同步阻塞库是最常见的错误**，不确定时宁可写成普通 `def`。

**演进：**

1. **3.9 `asyncio.to_thread`** 简化了卸载阻塞调用；此前需手写 `run_in_executor(None, ...)`。

2. **生态异步化**：主流数据库驱动、HTTP 客户端、Django ORM（4.1+ 提供异步接口）、SQLAlchemy 2.0 asyncio 扩展逐步完善。

**面试追问：**

1. **默认线程池大小**：`to_thread` 并发上限受默认执行器限制，大量阻塞调用会排队，如何自定义执行器。
   - **答**：`to_thread` 使用事件循环的默认 `ThreadPoolExecutor`，其 `max_workers` 默认为 `min(32, cpu_count + 4)`，超出的阻塞调用会排队增加延迟；可用 `loop.set_default_executor(ThreadPoolExecutor(max_workers=N))` 调整，或为不同类型的阻塞操作创建专用 executor 并通过 `loop.run_in_executor(executor, fn, ...)` 隔离。

2. **为什么 CPU 密集不适合 to_thread**：受 GIL 限制，依旧会与事件循环线程争夺 GIL。
   - **答**：CPU 密集代码在工作线程中几乎一直持有 GIL，事件循环线程只能在 GIL 切换间隔（默认 5ms）里抢到执行机会，不仅没有并行加速，还会拉高事件循环延迟；应使用 `run_in_executor` + `ProcessPoolExecutor`，或调用会释放 GIL 的 C 扩展（如 NumPy）。

3. **同步代码中调用异步函数**：`asyncio.run` 不能在已运行的循环中嵌套，跨线程用 `run_coroutine_threadsafe`。
   - **答**：在没有运行中事件循环的同步代码里直接用 `asyncio.run(coro())`；若当前线程已有循环在运行（如 Jupyter 或异步框架内），`asyncio.run` 会抛 `RuntimeError`，此时应把调用方改成 async，或在另一个线程运行的循环上用 `asyncio.run_coroutine_threadsafe(coro, loop).result()` 提交并阻塞等待（不能在循环所在线程调用，否则死锁）。

**要点：**

1. **阻塞调用冻结整个循环**：所有协程一起停。

2. **优先使用异步库**：无法替换时 `to_thread` 卸载。

3. **CPU 密集用进程池**。

4. **用调试模式与循环延迟监控**发现问题。

---

### 92. 线程同步原语与线程安全

**频率：** 中

**题目：** Python 有 GIL，为什么多线程代码仍然需要加锁？`Lock`、`RLock`、`Condition`、`Event`、`Queue` 分别适合什么场景？

**方案：**

1. **GIL 不保证应用层原子性**：GIL 只保证单条字节码的原子执行，`counter += 1` 由 `LOAD`→`BINARY_OP`→`STORE` 多条字节码组成，线程可能在中间被切换，导致更新丢失；「检查后操作」（`if k not in d: d[k] = ...`）同样存在竞态。在 free-threaded 构建下，这类问题会更频繁地暴露。

2. **同步原语**：
   - **`Lock`**：互斥锁，配合 `with` 使用；**`RLock`**：可重入，同一线程可多次获取（适合递归或嵌套调用）。
   - **`Semaphore`/`BoundedSemaphore`**：限制并发数（如连接池）。
   - **`Event`**：一次性信号，线程等待某个条件发生（如关闭通知）。
   - **`Condition`**：在锁的基础上等待/通知，必须在循环中检查条件以防虚假唤醒。
   - **`Barrier`**：N 个线程在同一点汇合。

3. **优先使用 `queue.Queue`**：线程安全的 FIFO，内置锁和条件变量，生产者-消费者模式的首选，避免手写锁。

```python
import threading, queue

q: queue.Queue[int | None] = queue.Queue(maxsize=100)   # 有界队列提供背压
lock = threading.Lock()
total = 0

def worker() -> None:
    global total
    while (item := q.get()) is not None:
        with lock:                      # 保护共享状态
            total += item
        q.task_done()
    q.task_done()

threads = [threading.Thread(target=worker, daemon=True) for _ in range(4)]
for t in threads: t.start()
for i in range(1000): q.put(i)
for _ in threads: q.put(None)           # 毒丸通知退出
q.join(); print(total)                  # 499500
```

4. **避免死锁**：固定加锁顺序、缩小临界区、`acquire(timeout=...)`、尽量用消息传递代替共享状态；线程局部数据用 `threading.local()`；跨协程/线程的上下文用 `contextvars`。

**演进：**

1. **3.13 `queue.Queue.shutdown()`**：提供标准的关闭队列方式，替代毒丸模式；asyncio.Queue 在 3.13 也新增 `shutdown`。

2. **free-threading 推动规范化**：内置容器在无 GIL 构建中通过每对象锁保证单个操作的安全，但复合操作仍需显式加锁。

**面试追问：**

1. **`list.append` 线程安全吗**：单个操作在 CPython 中是安全的，但不应依赖它构建复合逻辑。
   - **答**：在 CPython 中单次 `append` 是原子的（GIL 构建靠 GIL，free-threading 构建靠每对象锁），列表不会损坏，但这是实现细节而非语言保证；`if x not in lst: lst.append(x)`、`lst[i] += 1` 等复合操作存在竞态，需要加锁或改用 `queue.Queue`。

2. **Condition 为何要用 while 而非 if 检查条件**：虚假唤醒与多个消费者竞争。
   - **答**：`wait()` 返回后条件不一定成立：可能发生虚假唤醒，`notify_all` 唤醒多个消费者时资源可能已被第一个拿走，或在被唤醒到重新获得锁之间状态被其他线程修改；因此必须在 while 循环中重新检查，或直接用 `cond.wait_for(predicate)`。

3. **daemon 线程的风险**：解释器退出时被强行终止，资源可能未清理。
   - **答**：主线程退出时 daemon 线程会被直接终止，不执行 `finally`、不刷新缓冲区、不提交事务，可能留下写了一半的文件或未释放的连接；需要干净退出的工作应使用非 daemon 线程，配合 `Event` 停止信号与 `join()` 实现优雅关闭。

**要点：**

1. **GIL ≠ 线程安全**：复合操作必须加锁。

2. **优先使用 Queue**：消息传递优于共享内存。

3. **防死锁**：固定加锁顺序、缩小临界区、设置超时。

---

<!-- #endregion -->

<!-- #region Python · 七、工程实践 (93–100) -->

### 93. 模块导入机制与循环导入

**频率：** 高

**题目：** `import` 语句背后发生了什么？什么是循环导入，它为什么会报错，怎么解决？

**方案：**

1. **导入流程**：先查 **`sys.modules` 缓存**，命中直接返回（因此模块代码**只执行一次**）；未命中则遍历 `sys.meta_path` 上的 finder，按 `sys.path`（脚本目录、`PYTHONPATH`、site-packages）查找，得到 **ModuleSpec**，由 loader 创建模块对象、**先放入 `sys.modules`**，再执行模块代码。

2. **包与相对导入**：含 `__init__.py` 的目录是常规包（无 `__init__.py` 为命名空间包）；包内用 `from . import x`、`from ..core import y` 做相对导入。用 `python -m pkg.module` 运行，才能正确设置包上下文（直接运行文件会导致相对导入失败）。

3. **循环导入的成因**：`a` 导入 `b`，`b` 又导入 `a`。此时 `a` 已在 `sys.modules` 中但**只执行了一半**，`b` 中 `from a import func` 会因 `func` 尚未定义而报 `ImportError: cannot import name ... (most likely due to a circular import)`。

```python
# models.py
from typing import TYPE_CHECKING
if TYPE_CHECKING:                       # 仅类型检查时导入，运行时不执行
    from services import UserService

class User:
    def svc(self) -> "UserService":
        from services import UserService   # 延迟到函数内导入
        return UserService(self)
```

4. **解决方案（按推荐顺序）**：**重构依赖**——把共享部分抽取到第三个模块，让依赖成为有向无环图；**仅为类型注解的导入**放在 `if TYPE_CHECKING:` 下；**延迟导入**到函数内部；改用 `import a` 并在使用时访问 `a.func`（属性在调用时才解析）。

5. **其他要点**：`if __name__ == "__main__":` 区分直接运行与被导入；`importlib.reload` 不会更新已被 `from x import y` 拿走的引用；避免模块名与标准库重名（如自建 `json.py`、`random.py` 会遮蔽标准库）。

**演进：**

1. **3.3 命名空间包（PEP 420）与 importlib 重写导入系统**；3.4 引入 ModuleSpec（PEP 451）。

2. **启动性能**：`python -X importtime` 分析导入耗时；3.13 起错误提示会指出脚本与标准库模块重名的问题；PEP 810 显式惰性导入（`lazy import`）计划在 3.15 引入。

**面试追问：**

1. **`import a.b` 与 `from a import b` 的区别**：绑定的名字和解析时机不同。
   - **答**：`import a.b` 加载 a 和 a.b 但只在当前命名空间绑定 a，使用时 `a.b.x` 在运行时才访问属性；`from a import b` 直接绑定名字 b，要求导入时 a 中已存在属性 b（否则尝试导入子模块 a.b），因此在循环导入中更容易因模块未初始化完成而抛 `ImportError`，且之后 a.b 被重新绑定时 b 不会更新。

2. **`__all__` 的作用**：只影响 `from m import *`。
   - **答**：`__all__` 只决定 `from m import *` 导出哪些名字（未定义时导出所有不以下划线开头的名字），不影响 `import m` 或 `from m import name` 显式导入任何名字；它同时是公开 API 的声明，被文档工具和类型检查器用来判断再导出。

3. **为何模块级代码要避免副作用**：导入即执行，影响启动速度与测试隔离。
   - **答**：模块级代码在首次导入时就会执行，副作用（连数据库、读配置、起线程、发网络请求）会拖慢启动和 CLI 响应，测试中一导入就触发外部依赖、难以 mock 和隔离，导入顺序也变得敏感；应把这些操作放进函数或 `if __name__ == '__main__':` 中按需惰性初始化。

**要点：**

1. **sys.modules 缓存**：模块只执行一次，并在执行前登记。

2. **循环导入暴露半初始化模块**。

3. **首选重构依赖**：其次 TYPE_CHECKING 与延迟导入。

4. **用 `-m` 运行包内模块**。

---

### 94. 虚拟环境与依赖管理：pip、Poetry、uv

**频率：** 高

**题目：** 为什么要使用虚拟环境？pip、pip-tools、Poetry、uv 有什么区别？如何保证团队和生产环境的依赖可复现？

**方案：**

1. **虚拟环境的作用**：隔离每个项目的依赖，避免全局 site-packages 冲突。`python -m venv .venv` 创建一个包含独立 `site-packages` 和解释器链接的目录；激活只是修改 `PATH`。

2. **声明与锁定分离**：`pyproject.toml` 声明**直接依赖与版本范围**（`requests>=2.31`）；**锁文件**记录完整依赖树的精确版本与哈希，保证可复现。只有 `requirements.txt` 且不固定传递依赖，是「我机器上能跑」问题的根源。

3. **工具对比**：
   - **pip**：安装器，无锁文件管理；常配合 **pip-tools**（`pip-compile` 生成带哈希的 requirements）。
   - **Poetry**：依赖解析 + `poetry.lock` + 虚拟环境 + 打包发布一体化。
   - **uv**（Rust 编写）：比 pip 快 10–100 倍，兼容 pip 接口，同时管理 Python 版本、项目（`uv.lock`）、工具（`uvx`）与脚本依赖，正迅速成为新项目默认选择。

```toml
# pyproject.toml
[project]
name = "orders"
requires-python = ">=3.12"
dependencies = ["fastapi>=0.110", "sqlalchemy>=2.0"]

[dependency-groups]
dev = ["pytest>=8", "mypy", "ruff"]
```

```bash
uv sync --locked          # 严格按 uv.lock 安装，锁文件过期则失败
uv run pytest
```

4. **生产最佳实践**：锁文件提交到仓库；CI 和 Docker 中按锁文件安装（`--locked`/`--require-hashes`）；容器中也使用虚拟环境或 `--target`，并用多阶段构建；定期用 Dependabot/Renovate 升级，用 `pip-audit` 扫描漏洞；应用锁定精确版本，**库只声明宽松范围**。

**演进：**

1. **setup.py → pyproject.toml**：PEP 518/621 统一项目元数据；3.12 移除 `distutils`。

2. **PEP 668（外部管理环境）**：现代 Linux 发行版禁止 pip 直接装进系统 Python，强制使用虚拟环境；**PEP 735 依赖组**（`[dependency-groups]`）与 **PEP 751 统一锁文件格式（`pylock.toml`）** 推动工具间互通。

**面试追问：**

1. **库与应用的依赖策略为何不同**：库过度锁定会导致下游冲突。
   - **答**：库与其他库安装在同一用户环境中，应声明宽松的兼容范围（如 `>=2.0,<3`）让解析器能找到共同解，若精确锁定 `==2.1.3` 会与其他包冲突导致无法安装；应用是部署终端，应通过 lock 文件（`uv.lock`、`poetry.lock`）锁定完整依赖树的精确版本和哈希，保证可复现构建。

2. **依赖冲突如何排查**：`pip check`、`uv tree`、`pipdeptree`。
   - **答**：`pip check` 检查已安装包之间是否有未满足的版本约束；`pipdeptree -r -p pkg` 或 `uv tree --invert --package pkg` 反向查看谁依赖了冲突包及其约束；定位后通过升级上游包、放宽约束或使用 uv 的 override/constraints 解决，而 uv/poetry 的解析器在解析阶段就会报告冲突原因。

3. **conda 的定位**：管理非 Python 原生依赖（CUDA、MKL）的场景。
   - **答**：conda 是跨语言的二进制包与环境管理器，可安装 CUDA toolkit、MKL、GDAL、编译器等非 Python 的原生库并保证 ABI 兼容，适合科学计算和 GPU 场景；pip 只管理 Python 包（依赖 wheel 自带二进制），纯 Python Web 项目用 uv/pip 更轻更快，混用时应先用 conda 再用 pip 安装。

**要点：**

1. **每个项目一个虚拟环境**。

2. **声明与锁定分离**：pyproject 声明范围，锁文件固定版本与哈希。

3. **uv 是现代默认**：快且一体化。

4. **生产按锁文件安装**，并持续扫描漏洞。

---

### 95. 异常处理最佳实践

**频率：** 高

**题目：** 在 Python 中编写异常处理有哪些最佳实践？`raise ... from ...` 有什么作用？什么是 ExceptionGroup？

**方案：**

1. **只捕获你能处理的异常**：捕获具体类型，避免裸 `except:`（会捕获 `KeyboardInterrupt`、`SystemExit`）和宽泛的 `except Exception: pass`。在边界层（请求处理器、任务入口）统一捕获、记录并转换为响应。

2. **保留异常链**：在转换异常时使用 `raise NewError(...) from e`，traceback 会显示「The above exception was the direct cause...」；`from None` 用于有意隐藏内部细节。仅需重新抛出时使用裸 `raise`，保留原始 traceback。

```python
class OrderError(Exception):            # 领域异常层次
    """Base for order domain errors."""
class PaymentDeclined(OrderError): ...

def charge(order_id: int) -> None:
    try:
        gateway.charge(order_id)
    except TimeoutError as e:
        raise PaymentDeclined(f"order {order_id}: gateway timeout") from e
    else:
        log.info("charged %s", order_id)  # 只在没有异常时执行
    finally:
        metrics.incr("charge.attempt")    # 总会执行
```

3. **EAFP 风格**：Python 倾向「先做再请求原谅」（`try: d[k] except KeyError`），而非「先检查再执行」（LBYL），后者在并发下存在检查与使用之间的竞态。但 `try` 块应尽量小，只包含可能抛出该异常的语句。

4. **自定义异常层次**：定义模块/领域基类，调用方可选择粗粒度或细粒度捕获；异常信息包含必要上下文；用 `logger.exception()` 记录完整堆栈。

5. **ExceptionGroup 与 `except*`**：3.11 引入，用于同时抛出**多个不相关的异常**（如 `TaskGroup` 中多个任务失败）。`except* ValueError` 会匹配组中所有 ValueError，其余继续传播。`e.add_note()` 可为异常附加上下文信息。

**演进：**

1. **Python 3 异常链（PEP 3134）**：引入 `__cause__`/`__context__` 与 `raise from`。

2. **3.11 `ExceptionGroup`/`except*`（PEP 654）与 `add_note`（PEP 678）**；3.11 起 traceback 精确标注出错的表达式位置（PEP 657）；3.14 允许 `except A, B:` 不加括号（PEP 758）。

**面试追问：**

1. **`finally` 中 return 的危害**：会吞掉正在传播的异常，3.14 起对此发出 `SyntaxWarning`（PEP 765）。
   - **答**：`finally` 中的 `return`（以及 `break`/`continue`）会覆盖 try 中的返回值，并静默丢弃正在传播的异常（包括 `KeyboardInterrupt`），把错误掩盖掉；因此 PEP 765 让 3.14 对其发出 `SyntaxWarning`，finally 中只应做清理。

2. **异常 vs 返回错误码**：在什么情况下用 `Result` 风格的返回值更合适。
   - **答**：当失败是预期的、频繁的、调用方必须处理的业务结果时（校验失败、查找不到、解析用户输入），返回 `Result`/`Optional` 或带错误信息的值对象更明确，可由类型检查器强制处理且没有异常开销；真正的异常情况（I/O 失败、不变量被破坏）仍应用异常，Python 惯用 EAFP，不必全面替代。

3. **异常的性能**：3.11 零成本异常后 try 块本身无开销，但抛出与捕获依然昂贵，不应用于常规控制流的热路径。
   - **答**：3.11 起进入 try 块不再执行 `SETUP_FINALLY` 之类的指令，而是在抛出时查异常表，因此不抛异常时几乎零开销；但抛出时要创建异常对象、构建 traceback 并展开栈帧，比普通分支慢一个数量级以上，所以热路径上失败率高的逻辑应改用 `dict.get` 或预先检查（LBYL）。

**要点：**

1. **捕获具体异常**：不要静默吞掉。

2. **用 `raise from` 保留因果链**。

3. **try 块要小**：配合 else/finally 区分职责。

4. **多异常用 ExceptionGroup**：并发场景下的标准方案。

---

### 96. pytest：fixture、参数化与 mock

**频率：** 高

**题目：** 你如何用 pytest 编写单元测试？fixture 的作用域和依赖注入是怎么工作的？mock 时最常见的错误是什么？

**方案：**

1. **pytest 基础**：普通 `assert` 即可，失败时通过断言重写展示详细差异；按 `test_*.py`/`test_*` 自动发现；`pytest.raises` 断言异常，`pytest.approx` 比较浮点数。

2. **fixture**：通过**函数参数名进行依赖注入**；`yield` 之前为准备，之后为清理；`scope` 可为 `function`（默认）/`class`/`module`/`session`，昂贵资源（数据库容器）用更大作用域；共享 fixture 放在 `conftest.py` 中自动生效；内置 fixture 有 `tmp_path`、`monkeypatch`、`caplog`、`capsys`。

```python
import pytest
from unittest.mock import patch

@pytest.fixture
def repo(tmp_path):
    r = Repo(tmp_path / "db.sqlite")
    yield r
    r.close()

@pytest.mark.parametrize("qty,expected", [(1, 10), (3, 27), (0, 0)])
def test_total(repo, qty, expected):
    assert repo.total(qty, unit=10) == pytest.approx(expected)

def test_notify_on_order(repo):
    # 在「被使用的地方」打补丁，而不是在定义的地方
    with patch("orders.service.send_email", autospec=True) as send:
        place_order(repo, user_id=1)
    send.assert_called_once_with(1, subject="Order placed")
```

3. **mock 最常见错误：打补丁位置错误**。若 `orders/service.py` 中写的是 `from mailer import send_email`，名字已被复制到 `orders.service` 命名空间，必须 patch `"orders.service.send_email"` 而非 `"mailer.send_email"`。

4. **mock 的其他要点**：使用 `autospec=True`（或 `create_autospec`）让 mock 校验签名，防止拼错方法名后测试仍然「通过」；异步函数用 `AsyncMock`；只 mock 外部边界（网络、时间、第三方服务），不要 mock 被测逻辑本身；过多 mock 往往意味着设计耦合过紧。

5. **工程化**：`pytest-cov` 统计覆盖率，`pytest-xdist` 并行执行，`pytest-asyncio` 测试协程，`hypothesis` 做基于属性的测试，`freezegun`/`time-machine` 冻结时间。

**演进：**

1. **从 unittest 到 pytest**：社区从 xUnit 风格的类与 `setUp`/`tearDown` 迁移到函数式测试 + fixture，pytest 成为事实标准。

2. **3.8 `AsyncMock`**、`unittest.IsolatedAsyncioTestCase`；pytest 8 改进了断言差异展示与收集机制。

**面试追问：**

1. **fixture 作用域不匹配**：function 作用域的 fixture 不能被 session 作用域的 fixture 依赖。
   - **答**：pytest 规定 fixture 只能依赖作用域相同或更宽的 fixture，否则抛 `ScopeMismatch`：session fixture 只创建一次、存活整个会话，而 function fixture 每个测试后都会销毁，依赖它会引用到已失效的对象；可以把被依赖的 fixture 提升到更宽作用域，或改成工厂 fixture。

2. **monkeypatch 与 patch 的区别**：前者是 pytest 原生 fixture，自动撤销修改。
   - **答**：`monkeypatch` 是 pytest 内置 fixture，提供 `setattr`、`setenv`、`setitem`、`chdir` 等方法，测试结束自动撤销，但不提供调用断言；`unittest.mock.patch` 以装饰器或上下文管理器形式使用，默认替换为 `MagicMock`，支持 `assert_called_with`、`autospec` 等调用验证；两者都要在名字被查找的位置打补丁。

3. **如何测试依赖当前时间的代码**：注入时钟或冻结时间。
   - **答**：最好把时钟作为依赖注入（参数传入 `now: Callable[[], datetime]` 或 clock 对象），测试中传入固定值，无需任何补丁技巧；对遗留代码可用 `freezegun` 或 `time-machine` 冻结或推进 `datetime.now()`/`time.time()`，后者在 C 层打补丁更快更全面，同时要注意时区。

**要点：**

1. **fixture 是依赖注入**：yield 实现准备与清理。

2. **参数化**减少重复测试代码。

3. **在使用处打补丁**，并开启 autospec。

4. **只 mock 边界**：外部依赖才需要替身。

---

### 97. Flask vs FastAPI vs Django

**频率：** 高

**题目：** Flask、FastAPI、Django 有什么区别？WSGI 和 ASGI 是什么？新项目你会如何选择？

**方案：**

1. **WSGI vs ASGI**：**WSGI**（PEP 3333）是同步接口——每个请求占用一个 worker 线程/进程，部署于 gunicorn/uWSGI。**ASGI** 是异步接口，支持 `async` 处理、WebSocket、长连接、HTTP/2，部署于 uvicorn/hypercorn/granian。

2. **Flask**：微框架（WSGI），核心只有路由、请求上下文与 Jinja2 模板，其他依赖扩展（Flask-SQLAlchemy、Flask-Login）。灵活、学习成本低，适合小型服务或需要自由组合组件的项目；2.0 起支持 `async` 视图，但仍运行在 WSGI 上，每个请求仍占用一个 worker。

3. **FastAPI**：基于 Starlette（ASGI）+ Pydantic，**利用类型注解**自动完成请求校验、序列化与 **OpenAPI 文档生成**；内置依赖注入（`Depends`）；高并发 I/O 性能优秀。适合 API 服务、微服务、ML 模型服务。

```python
from fastapi import FastAPI, Depends, HTTPException
from pydantic import BaseModel, Field

app = FastAPI()

class OrderIn(BaseModel):
    sku: str
    qty: int = Field(gt=0)

async def get_db(): ...

@app.post("/orders", status_code=201)
async def create(order: OrderIn, db=Depends(get_db)) -> dict:
    if order.sku == "x":
        raise HTTPException(404, "sku not found")
    return {"sku": order.sku, "qty": order.qty}   # 请求体自动校验，/docs 自动生成
```

4. **Django**：「自带电池」的全栈框架——ORM 与迁移、Admin 后台、认证、表单、模板、安全中间件（CSRF、XSS 防护）。适合业务复杂、需要后台管理、快速交付的产品；API 场景常搭配 Django REST Framework 或 Django Ninja。3.0 起支持 ASGI，4.1 起 ORM 提供异步接口。

5. **选型**：纯 API / 高并发 I/O / 需要自动文档 → **FastAPI**；内容管理、内部系统、需要 Admin 与成熟 ORM → **Django**；小型服务、原型、高度自定义 → **Flask**。团队熟悉度与生态往往比基准测试更重要。

**演进：**

1. **从同步到异步**：WSGI 时代（Flask/Django）→ ASGI（2019 年前后）→ FastAPI 兴起；Django 和 Flask 逐步增加异步支持。

2. **类型驱动开发**：Pydantic v2（Rust 核心）大幅提升校验性能；类型注解成为 API 契约与文档的单一事实来源。

**面试追问：**

1. **FastAPI 中 `def` 与 `async def` 路由的区别**：前者在线程池中运行，后者在事件循环上运行。
   - **答**：FastAPI（经由 Starlette）把普通 `def` 路由放到 AnyIO 线程池中执行（默认 40 个线程），因此可以安全使用阻塞库；`async def` 路由直接在事件循环上运行，并发更高、开销更低，但其中任何阻塞调用（`requests`、同步 DB 驱动、`time.sleep`）都会卡住该 worker 上的所有请求。

2. **Django ORM 的 N+1 查询**：`select_related` 与 `prefetch_related` 的区别。
   - **答**：`select_related` 针对外键/一对一关系，用 SQL JOIN 在同一个查询中取回关联对象；`prefetch_related` 针对多对多和反向外键，执行单独的查询（`WHERE id IN (...)`）后在 Python 中拼接；两者都把 N+1 次查询降为 1 或 2 次，可用 `django-debug-toolbar` 或 `assertNumQueries` 检测。

3. **生产部署方式**：gunicorn + uvicorn worker，worker 数量如何确定。
   - **答**：用 gunicorn 作为进程管理器并配合 `uvicorn.workers.UvicornWorker`（或在 K8s 中每个 Pod 跑少量 uvicorn 进程），前面放 Nginx 或负载均衡器；同步 worker 的经验值是 `2×CPU+1`，异步 worker 单进程即可处理大量并发，通常每核一个即可，最终以压测和内存预算为准。

**要点：**

1. **WSGI 同步，ASGI 异步**。

2. **FastAPI**：类型驱动、自动校验与文档，适合 API。

3. **Django**：全栈自带电池，适合复杂业务。

4. **Flask**：轻量灵活，按需组合扩展。

---

### 98. 序列化：pickle 的安全风险与替代方案

**频率：** 中

**题目：** pickle 有哪些安全风险？在什么场景可以使用 pickle，什么时候应该使用 JSON、msgpack 或 Protobuf？

**方案：**

1. **pickle 的原理**：pickle 是基于栈的**指令流**，反序列化时由一个小型虚拟机执行；对象可以通过 `__reduce__` 指定「调用某个可调用对象并传入参数」来重建自己。

2. **核心风险：反序列化即任意代码执行**。攻击者构造的 payload 可以让 `pickle.loads` 调用 `os.system` 等任意函数。**永远不要反序列化不可信来源的 pickle 数据**——包括用户上传的文件、网络请求、共享缓存、下载的 ML 模型文件。

```python
import pickle, os

class Exploit:
    def __reduce__(self):
        return (os.system, ("echo pwned",))   # loads 时执行命令

payload = pickle.dumps(Exploit())
# pickle.loads(payload)   # 会执行 echo pwned —— 切勿对不可信数据这样做
```

3. **缓解措施**：只在**可信的、内部的**数据上使用（同一进程或可信服务之间、本地缓存、`multiprocessing` IPC）；若需跨信任边界传输，使用 **HMAC 签名**校验完整性；自定义 `Unpickler.find_class` 白名单只能作为补充手段，不是可靠的沙箱。ML 模型优先使用 **safetensors** 格式，PyTorch 的 `torch.load` 使用 `weights_only=True`（2.6 起默认）。

4. **其他局限**：格式与 Python 绑定，无法跨语言；与类定义耦合，类重命名或移动后旧数据无法加载；lambda、生成器、锁、socket 等对象无法 pickle。

5. **替代方案选型**：**JSON**——跨语言、可读、安全，适合 API 与配置；**msgpack**——二进制，更紧凑、更快；**Protobuf/Avro**——带 schema，适合服务间通信与长期存储的演进；**msgspec/Pydantic**——在 JSON 之上提供类型校验。

**演进：**

1. **协议版本演进**：协议 4（3.4）支持大对象，协议 5（3.8，PEP 574）支持带外缓冲区以实现零拷贝传输大数组。

2. **安全意识提升**：Hugging Face 推动 safetensors；`yaml.load` 也存在类似风险，需改用 `yaml.safe_load`。

**面试追问：**

1. **`shelve` 和 `joblib` 安全吗**：它们底层都使用 pickle，风险相同。
   - **答**：不安全：`shelve` 用 pickle 存储值，`joblib.load` 也基于 pickle（`torch.load` 同理，2.6 起默认 `weights_only=True`），加载不可信文件时同样会通过 `__reduce__` 执行任意代码；只能加载自己生成或经签名校验的文件，模型交换应改用 safetensors、ONNX 等格式。

2. **`copy.deepcopy` 与 pickle 的关系**：共享 `__reduce_ex__` 协议。
   - **答**：`copy.copy`/`deepcopy` 在对象没有 `__copy__`/`__deepcopy__` 时会调用 `__reduce_ex__(4)` 获取重建信息（可调用对象、参数、state）并在内存中重建，所以自定义 `__reduce__`、`__getstate__`/`__setstate__` 会同时影响 pickle 和复制，不可 pickle 的对象往往也无法深拷贝。

3. **如何在 Redis 中缓存 Python 对象**：选择 JSON/msgpack，或确保缓存只被可信服务读写。
   - **答**：优先序列化为 JSON、msgpack 或 protobuf 这类纯数据格式（配合 pydantic/dataclass 显式序列化与反序列化），即使 Redis 被攻破也不会导致代码执行，还支持跨语言和版本演进；若必须用 pickle，需确保 Redis 只对可信服务开放（网络隔离、ACL/认证），并对载荷做 HMAC 签名、加载前校验。

**要点：**

1. **pickle.loads 等于执行代码**：不可信数据绝不反序列化。

2. **仅限可信内部场景**：跨边界时加签名或换格式。

3. **跨语言与长期存储**：使用 JSON/Protobuf 等基于 schema 的格式。

4. **ML 模型用 safetensors**。

---

### 99. str 与 bytes：编码与 Unicode

**频率：** 中

**题目：** Python 3 中 `str` 和 `bytes` 有什么区别？什么是 `UnicodeDecodeError`，如何正确处理文件和网络数据的编码？

**方案：**

1. **严格区分**：`str` 是 **Unicode 码点序列**（文本）；`bytes` 是**字节序列**（二进制）。二者不能隐式混用（`"a" + b"a"` 会抛 `TypeError`）。在两者之间转换需要指定编码：`s.encode("utf-8")` / `b.decode("utf-8")`。

2. **「Unicode 三明治」原则**：在输入边界尽早**解码**为 str，内部只处理 str，在输出边界最后**编码**为 bytes。文件读写、socket、子进程输出、HTTP 体都属于边界。

```python
text = "价格: €5"
data = text.encode("utf-8")
print(len(text), len(data))                 # 6 12：码点数 vs 字节数

with open("data.csv", encoding="utf-8", newline="") as f:   # 始终显式指定编码
    rows = f.read()

b"\xff\xfe".decode("utf-8", errors="replace")   # '��'，替代非法字节
```

3. **默认编码陷阱**：`open()` 未指定 `encoding` 时使用**平台区域设置编码**——Windows 上可能是 cp1252/GBK，导致同一份代码在 Linux 上正常、在 Windows 上抛 `UnicodeDecodeError`。**始终显式传入 `encoding="utf-8"`**。

4. **错误处理策略**：`errors="strict"`（默认，抛异常）、`"replace"`、`"ignore"`、`"surrogateescape"`（无损往返未知字节，常用于文件名）；BOM 文件用 `utf-8-sig`。比较用户输入的文本时注意 **Unicode 规范化**（`unicodedata.normalize("NFC", s)`），以及大小写无关比较使用 `casefold()`。

5. **内部表示（PEP 393）**：CPython 根据字符串中最大的码点，以 1/2/4 字节每字符的方式紧凑存储 str，因此纯 ASCII 字符串很省内存，混入一个 emoji 会让整串按 4 字节存储。

**演进：**

1. **Python 2 → 3 的最大变化**：Python 2 的 `str` 是字节、`unicode` 是文本，隐式转换导致大量乱码 bug；Python 3 强制分离。

2. **UTF-8 模式**：3.7 引入 `-X utf8` 模式（PEP 540）；3.10 起 `EncodingWarning`（PEP 597）可提示未指定编码的 `open()`；**PEP 686 计划在 3.15 默认启用 UTF-8 模式**。

**面试追问：**

1. **`len("é")` 为什么可能是 1 或 2**：预组合字符与组合字符序列的区别。
   - **答**：`len` 计算的是 code point 数：预组合形式 `'\u00e9'`（NFC）是 1 个 code point，而 `'e\u0301'`（e 加组合重音符，NFD）是 2 个，外观相同却不相等；比较或计数前应用 `unicodedata.normalize('NFC', s)` 规范化，按用户感知字符（grapheme cluster）计数可用 `regex` 库的 `\X`。

2. **如何检测未知文件的编码**：`charset-normalizer` 只能猜测，可靠做法是约定编码。
   - **答**：字节流本身不携带编码信息，`charset-normalizer`/`chardet` 只能根据字节分布做统计猜测，短文本或相近编码（GBK 与 Big5、各种 Latin 编码）很容易猜错；可靠做法是在协议层约定编码（统一 UTF-8、HTTP `Content-Type` 的 charset 或 BOM），读取时显式指定 `encoding=` 并设置 `errors` 策略。

3. **`bytearray` 与 `memoryview`**：可变字节缓冲与零拷贝视图的用途。
   - **答**：`bytearray` 是可变的字节序列，可原地修改和追加，适合构建或修改二进制数据和网络缓冲区；`memoryview` 是对支持缓冲区协议的对象（bytes、bytearray、array、NumPy）的零拷贝视图，切片不复制数据，可配合 `sock.recv_into(mv[n:])` 直接写入预分配的缓冲区。

**要点：**

1. **str 是文本，bytes 是二进制**：不能隐式混用。

2. **Unicode 三明治**：边界处编解码，内部只处理 str。

3. **始终显式指定 encoding**。

4. **文本比较前做规范化**：NFC + casefold。

---

### 100. logging 最佳实践

**频率：** 中

**题目：** 为什么生产代码中应该用 `logging` 而不是 `print`？logging 的 Logger、Handler、Formatter 是如何协作的，有哪些常见的配置错误？

**方案：**

1. **为什么不用 print**：logging 提供**级别**（DEBUG/INFO/WARNING/ERROR/CRITICAL）、**可配置的输出目的地**（stderr、文件、syslog、远端）、统一的格式（时间、模块、行号、线程）、按模块控制的开关，并且**库代码可以输出日志而由应用决定是否展示**。

2. **层次结构**：`Logger` 按点号命名形成树（`app.db` 是 `app` 的子级），记录向上**传播**到父 logger 的 handler；`Handler` 决定输出位置和级别；`Formatter` 决定格式；`Filter` 用于精细过滤或注入上下文。

```python
import logging, logging.config

log = logging.getLogger(__name__)       # 每个模块一个 logger，按包路径命名

logging.config.dictConfig({             # 只在应用入口配置一次
    "version": 1,
    "disable_existing_loggers": False,
    "formatters": {"std": {"format": "%(asctime)s %(levelname)s %(name)s: %(message)s"}},
    "handlers": {"console": {"class": "logging.StreamHandler", "formatter": "std"}},
    "root": {"level": "INFO", "handlers": ["console"]},
    "loggers": {"sqlalchemy.engine": {"level": "WARNING"}},
})

user_id = 42
log.info("user %s logged in", user_id)  # 惰性格式化：级别被过滤时不拼接字符串
try:
    1 / 0
except ZeroDivisionError:
    log.exception("division failed")    # 自动附带堆栈
```

3. **常见错误**：在库代码中调用 `logging.basicConfig()` 或添加 handler（应只给库 logger 加 `NullHandler`，配置权留给应用）；直接使用根 logger（`logging.info`）；在日志调用中使用 f-string 导致不必要的格式化开销；重复添加 handler 导致日志重复输出；`dictConfig` 中忘记 `disable_existing_loggers: False`，导致提前创建的 logger 被静默禁用。

4. **生产实践**：输出**结构化 JSON 日志**到 stdout，由采集系统（Fluent Bit、Loki、ELK）处理；通过 `contextvars` + Filter 注入请求 ID/trace ID；高吞吐场景使用 `QueueHandler` + `QueueListener` 让 I/O 不阻塞业务线程；不要记录密码、令牌等敏感信息。

**演进：**

1. **3.2 `dictConfig` 与 `QueueHandler`**；3.8 `basicConfig(force=True)`；3.12 `QueueHandler` 可在 dictConfig 中直接配置，并新增 `getHandlerByName`。

2. **生态趋势**：结构化日志库（structlog、loguru）与 OpenTelemetry 日志关联 trace 成为主流可观测性方案。

**面试追问：**

1. **为何推荐 `log.info("x=%s", x)` 而不是 f-string**：惰性格式化，以及日志聚合系统按模板对消息分组。
   - **答**：`%s` 风格的参数只有在该级别启用、记录真正被处理时才格式化，被过滤掉的 debug 日志几乎零开销，而 f-string 总是立即求值；另外 `record.msg` 保留不变的模板，Sentry 等日志聚合系统可按模板对消息分组，并把参数作为结构化字段。

2. **多进程写同一文件的问题**：日志交错或轮转冲突，可改为每进程写 stdout 或使用 QueueHandler 汇聚。
   - **答**：多个进程各自持有文件句柄，写入可能交错，而 `RotatingFileHandler` 在某个进程轮转（重命名）文件时，其他进程仍写入旧文件或重复轮转，导致日志丢失；推荐每个进程写 stdout/stderr 交给 systemd、Docker 或 K8s 收集，或通过 `QueueHandler` 把日志发往一个专门进程，由其 `QueueListener` 统一写入。

3. **日志级别的线上动态调整**：如何在不重启服务的情况下调整某个模块的日志级别。
   - **答**：日志级别可在运行时修改：`logging.getLogger('app.db').setLevel(logging.DEBUG)` 会立即对该 logger 及其子 logger 生效；可通过管理 HTTP 端点、信号处理器（如 SIGUSR1）或监听配置中心/配置文件变化并调用 `logging.config.dictConfig`（注意 `disable_existing_loggers=False`）来触发，无需重启服务。

**要点：**

1. **每模块 `getLogger(__name__)`**：应用入口统一配置。

2. **库只加 NullHandler**：配置权交给应用。

3. **惰性格式化 + `log.exception`**：兼顾性能与堆栈信息。

4. **生产用结构化日志**：并注入请求上下文。

---

<!-- #endregion -->

<!-- #region Angular · 一、核心概念 (101–108) -->

### 101. 组件、指令、管道的区别与职责

**频率：** 高

**题目：** Angular 里组件、属性指令、结构型指令和管道分别是什么，各自适合解决什么问题？

**方案：**

1. **组件 = 带模板的指令**：`@Component` 本质上是一个拥有自己视图（template + styles）的指令，是 UI 的基本构建单元，每个组件在宿主元素上创建一个独立的视图和变更检测节点。

2. **属性指令**：`@Directive` 不带模板，附着在已有元素上改变其外观或行为（如 `ngClass`、自定义 `appHighlight`），通过 `host` 元数据或 `ElementRef`/`Renderer2` 操作宿主。

3. **结构型指令**：通过 `TemplateRef` + `ViewContainerRef` 增删 DOM 视图（`*ngIf`、`*ngFor`），`*` 语法糖会被展开成 `<ng-template>`。v17 起大部分场景被内建控制流 `@if/@for` 取代。

4. **管道**：`@Pipe` 是模板中的纯函数式转换（`date`、`currency`、自定义 `truncate`），默认 `pure: true`，只有输入引用变化时才重算，天然具备缓存效果。

```ts
@Directive({ selector: '[appHighlight]', host: { '(mouseenter)': 'on.set(true)', '[class.hl]': 'on()' } })
export class HighlightDirective { on = signal(false); }
```

**演进：**

1. **standalone 化**：v14 起三者都可 `standalone: true`，v19 起成为默认值，直接在组件 `imports` 中使用，无需 NgModule 声明。

2. **Host Directives（v15）**：可通过 `hostDirectives` 把多个指令组合到组件上，实现「组合优于继承」的行为复用。

**面试追问：**

1. **组件能否不用模板**：不能，没有模板就应该写成指令；反之需要视图就用组件。
   - **答**：不能，`@Component` 必须有 `template` 或 `templateUrl`；组件本质是「带视图的指令」，若只需给宿主元素加行为（属性、事件、样式），应写成 `@Directive`，这样更轻量且可复用到任意元素上。

2. **`*` 语法糖展开**：`*ngIf="x; else tpl"` 展开为 `<ng-template [ngIf]="x" [ngIfElse]="tpl">`，解释微语法。
   - **答**：`*` 是语法糖：编译器把宿主元素包进 `<ng-template>`，再按微语法规则把表达式拆成指令输入——首个表达式绑到 `[ngIf]`，`else tpl` 加上指令前缀变成 `[ngIfElse]`，`let x` 则映射到模板上下文变量，指令再通过 `TemplateRef` + `ViewContainerRef` 决定是否创建视图。

3. **一个元素多个结构指令**：为什么同一元素不能同时写 `*ngIf` 和 `*ngFor`，如何用 `ng-container` 解决。
   - **答**：因为每个 `*` 都要把元素包进一个 `<ng-template>`，两个结构指令会产生嵌套顺序歧义（先 if 还是先 for），Angular 直接禁止；用不产生 DOM 的 `<ng-container *ngIf>` 包在外层显式表达嵌套即可，新控制流 `@if`/`@for` 天然支持嵌套也不再有此问题。

**要点：**

1. **组件**：有视图的指令，是 UI 与变更检测的基本单元。

2. **指令**：属性指令改行为，结构指令改 DOM 结构。

3. **管道**：模板内纯转换，默认纯管道带缓存。

---

### 102. 生命周期钩子的执行顺序

**频率：** 高

**题目：** 请按顺序说出 Angular 组件的生命周期钩子，以及每个钩子适合做什么？

**方案：**

1. **构造阶段**：`constructor` 只做依赖注入和字段初始化，此时输入属性尚未赋值，不应访问 DOM 或输入。

2. **初始化顺序**：`ngOnChanges`（有输入时，首次在 `ngOnInit` 前）→ `ngOnInit`（一次，适合发请求、基于输入初始化）→ `ngDoCheck` → `ngAfterContentInit` → `ngAfterContentChecked` → `ngAfterViewInit` → `ngAfterViewChecked`。

3. **每轮变更检测**：后续每次 CD 依次触发 `ngOnChanges`（输入引用变化时）、`ngDoCheck`、`ngAfterContentChecked`、`ngAfterViewChecked`；`*Checked` 钩子频繁执行，里面不能放重逻辑。

4. **销毁**：`ngOnDestroy` 用于清理订阅、定时器、事件监听；现代写法更推荐 `inject(DestroyRef).onDestroy()` 或 `takeUntilDestroyed()`。

```ts
export class Demo implements OnChanges, OnInit, AfterViewInit, OnDestroy {
  ngOnChanges(c: SimpleChanges) {} ngOnInit() {} ngAfterViewInit() {} ngOnDestroy() {}
}
```

**演进：**

1. **DestroyRef（v16）**：销毁逻辑可在任意注入上下文注册，不再依赖类钩子，便于写可复用函数。

2. **afterNextRender / afterEveryRender**：v16–v17 引入渲染后回调，用于安全访问 DOM（SSR 下不执行），v20 将 `afterRender` 更名为 `afterEveryRender`。

3. **信号输入减少 ngOnChanges**：v17.1+ `input()` 配合 `computed`/`effect` 即可响应输入变化，`ngOnChanges` 使用场景大幅减少。

**面试追问：**

1. **父子钩子顺序**：父 `ngAfterViewInit` 在所有子组件 `ngAfterViewInit` 之后执行，为什么？
   - **答**：因为 `ngAfterViewInit` 的语义是「本组件视图及所有子视图都已初始化完毕」，Angular 深度优先处理视图树，子视图必须先完成创建和检查，父组件才能确认自己的视图已完整，因此父的钩子最后执行。

2. **ngOnChanges 何时不触发**：输入对象内部属性被修改（引用不变）时不触发。
   - **答**：对，`ngOnChanges` 只在输入绑定的值按 `===` 比较发生变化时触发，修改对象内部属性引用不变，所以不会触发；应采用不可变更新（创建新对象）或改用 signal 输入 + `computed`。

3. **在 ngAfterViewInit 改状态**：为何会触发 `ExpressionChangedAfterItHasBeenCheckedError`？
   - **答**：因为此时父视图的绑定已在本轮检查完毕，再改状态会让开发模式的二次校验（checkNoChanges）发现前后值不一致，违反单向数据流；应改为在更早的钩子中计算、使用 signal/`computed` 派生，或必要时延迟到下一轮（`afterNextRender`、`queueMicrotask`）。

4. **SSR 下的钩子**：哪些钩子在服务端执行，DOM 操作应放在哪里？
   - **答**：构造函数、`ngOnChanges`、`ngOnInit`、`ngDoCheck`、`ngAfterContent*`/`ngAfterView*` 都会在服务端执行（`ngOnDestroy` 在请求结束时也会），但服务端没有真实 DOM；DOM 操作应放到只在浏览器运行的 `afterNextRender`/`afterRender`（v19 起 `afterRenderEffect`）中，或用 `isPlatformBrowser` 守卫。

**要点：**

1. **顺序**：Changes → Init → DoCheck → Content → View → Destroy。

2. **ngOnInit 做初始化**：构造函数只注入，不碰输入和 DOM。

3. **Checked 钩子要轻**：每轮 CD 都执行。

4. **清理用 DestroyRef**：现代首选 `takeUntilDestroyed`。

---

### 103. 数据绑定的四种形式与双向绑定原理

**频率：** 高

**题目：** Angular 有哪几种数据绑定形式？`[(ngModel)]` 的双向绑定本质是什么？

**方案：**

1. **插值** `{{ expr }}`：组件 → 视图，把表达式结果转成字符串写入文本节点。

2. **属性绑定** `[prop]="expr"`：组件 → 视图，绑定的是 DOM **property** 而不是 HTML attribute；绑定 attribute 需写 `[attr.aria-label]`，另有 `[class.x]`、`[style.width.px]`。

3. **事件绑定** `(event)="handler($event)"`：视图 → 组件，监听 DOM 事件或组件 `output`。

4. **双向绑定** `[(x)]`：「香蕉盒子」只是语法糖，等价于 `[x]="v" (xChange)="v = $event"`。自定义组件只要有 `x` 输入和 `xChange` 输出即可支持。

```ts
@Component({ selector: 'app-counter', template: `<button (click)="count.set(count() + 1)">{{ count() }}</button>` })
export class Counter { count = model(0); } // 父：<app-counter [(count)]="n" />
```

**演进：**

1. **model()（v17.2）**：一个 `model()` 信号同时生成输入和 `xChange` 输出，取代手写 `@Input` + `@Output` 配对。

2. **双向绑定到 signal**：v17.2 起 `[(count)]="mySignal"` 可直接绑定可写 signal，Angular 自动读写。

**面试追问：**

1. **property vs attribute**：`[value]` 与 `[attr.value]` 有何区别，`colspan` 为什么要用 `attr.`？
   - **答**：`[value]` 绑定的是 DOM 对象的 property（运行时当前值），`[attr.value]` 调用 `setAttribute` 设置 HTML attribute（初始值）；`colspan` 在 `td` 上对应的 DOM property 叫 `colSpan` 且很多 attribute（如 ARIA、`colspan`、SVG 属性）没有同名 property，所以必须用 `attr.`。

2. **模板表达式限制**：为什么模板里不能用赋值链、`new`、全局变量？
   - **答**：模板表达式被设计为无副作用、只能访问组件上下文：变更检测会频繁重复求值，赋值和 `new` 会产生副作用或每次新引用导致不稳定，而表达式作用域被限制在组件实例和模板变量中，不能访问 `window` 等全局对象，以保证可预测、可编译期类型检查和 SSR 安全。

3. **自定义双向绑定**：只给出 `@Input() size` 和 `@Output() sizeChange` 能否用 `[(size)]`？
   - **答**：可以，`[(size)]` 只是 `[size]="x" (sizeChange)="x=$event"` 的语法糖，只要遵循 `xxx` 输入加 `xxxChange` 输出的命名约定就能用；在新写法中直接用 `size = model<number>()` 一行即可同时生成两者。

**要点：**

1. **四种形式**：插值、属性、事件、双向。

2. **双向即糖**：`[()]` = `[]` + `()Change`。

3. **绑定的是 property**：attribute 需 `attr.` 前缀。

---

### 104. 信号输入输出：input() / output() / model()

**频率：** 高

**题目：** `input()`、`output()`、`model()` 与传统 `@Input`/`@Output` 相比有什么优势？

**方案：**

1. **input() 是只读 signal**：`name = input<string>()` 返回 `InputSignal`，模板中 `name()` 读取，可直接参与 `computed`，变化自动驱动依赖更新，不再需要 `ngOnChanges` 或 setter。

2. **必填与转换**：`input.required<User>()` 编译期强制父组件传值；`input(false, { transform: booleanAttribute })` 处理 `<x disabled>` 这类属性写法；`alias` 可重命名。

3. **output()**：`saved = output<Item>()` 返回 `OutputEmitterRef`，`this.saved.emit(item)`，不再依赖 RxJS `EventEmitter`；`outputFromObservable()` 可把 Observable 转为输出。

4. **model()**：可写的输入信号，组件内 `.set()` 会同时通知父组件，适合可控/非可控组件双用。

```ts
export class UserCard {
  user = input.required<User>();
  compact = input(false, { transform: booleanAttribute });
  select = output<string>();
  initials = computed(() => this.user().name.slice(0, 2).toUpperCase());
}
```

**演进：**

1. **v16**：`@Input({ required: true, transform })` 先行引入必填与转换。

2. **v17.1–v17.3**：依次引入 `input()`、`model()`、`output()`；v19 全部稳定，官方提供迁移 schematic `ng g @angular/core:signal-input-migration`。

**面试追问：**

1. **input 可以 set 吗**：不能，`InputSignal` 只读；需要内部可写应使用 `model()` 或 `linkedSignal`。
   - **答**：不能，`InputSignal` 只读，数据流归父组件所有，子组件写入会破坏单向数据流；需要双向同步用 `model()`，需要本地可编辑副本且在输入变化时重置用 `linkedSignal(() => this.value())`。

2. **OnPush 下的表现**：signal 输入变化如何精确标记组件为脏？
   - **答**：模板作为响应式消费者会追踪读取的 signal，当 signal 输入值变化时，Angular 直接把读取它的那个组件视图标记为脏并调度变更检测，而不是像 `markForCheck` 那样把祖先全标脏，所以 OnPush 组件能被精确刷新。

3. **与 ngOnChanges 对比**：多个输入联动计算时 `computed` 为什么更干净？
   - **答**：`computed(() => f(a(), b()))` 自动追踪依赖、按需惰性求值且带缓存，任一输入变化都会正确重算；而 `ngOnChanges` 需要手动判断 `SimpleChanges` 里哪个键变了、处理首次调用和部分输入缺失，逻辑分散且容易漏。

**要点：**

1. **input() 只读 signal**：天然可组合到 computed。

2. **required/transform**：编译期校验 + 类型转换。

3. **output 脱离 RxJS**：更轻量。

4. **model 双向**：替代 Input+Output 配对。

---

### 105. ViewChild / ContentChild 与信号查询

**频率：** 高

**题目：** `ViewChild` 和 `ContentChild` 有什么区别？`static` 选项和新的 `viewChild()` 信号查询如何使用？

**方案：**

1. **视图 vs 内容**：`ViewChild` 查询组件**自己模板**里的元素/子组件；`ContentChild` 查询父组件通过 `<ng-content>` **投影进来**的内容。

2. **可用时机**：`ViewChild` 结果在 `ngAfterViewInit` 后可用，`ContentChild` 在 `ngAfterContentInit` 后可用。`{ static: true }` 让不在 `@if/@for` 内的元素在 `ngOnInit` 就可用。

3. **read 选项**：`@ViewChild('ref', { read: ElementRef })` 指定读取的 token，可拿 `ElementRef`、`ViewContainerRef`、`TemplateRef` 或某个指令实例。

4. **信号查询**：`viewChild()`、`viewChildren()`、`contentChild()`、`contentChildren()` 返回 signal，结果随视图变化自动更新，无需关心钩子时机。

```ts
export class Panel {
  input = viewChild.required<ElementRef<HTMLInputElement>>('box');
  tabs = contentChildren(TabComponent);
  count = computed(() => this.tabs().length);
  focus() { this.input().nativeElement.focus(); }
}
```

**演进：**

1. **Ivy（v9）**：`static` 选项语义被明确，默认 `false`。

2. **信号查询（v17.2，v19 稳定）**：消除 `undefined` 时序问题，`required` 版本提供非空类型。

**面试追问：**

1. **ViewChildren 动态变化**：传统 `QueryList.changes` 与信号查询的 `computed` 有何差别？
   - **答**：`QueryList.changes` 是需要手动订阅/取消订阅的 Observable，且只在查询结果变化后通知；信号查询 `viewChildren()` 返回 `Signal<readonly T[]>`，可直接用 `computed` 派生值、在模板中读取，依赖自动追踪且无需管理订阅。

2. **descendants 选项**：`ContentChildren` 默认只查直接子级，如何查深层？
   - **答**：传 `{ descendants: true }`，如 `contentChildren(Item, { descendants: true })`；默认只查直接内容子级是为了避免误匹配嵌套组件内部同类元素，但它仍不会穿透到其他组件自己的视图内部。

3. **在 ngOnInit 中访问为 undefined**：原因与解决方法。
   - **答**：动态查询（目标在 `@if`/`@for` 内或 `static: false`）要等视图创建并检查后才解析，所以 `ngOnInit` 时还是 `undefined`；应在 `ngAfterViewInit`（内容查询用 `ngAfterContentInit`）中访问，确定静态存在的可设 `static: true`，或改用信号查询配合 `computed`/`effect` 在可用时自动响应。

**要点：**

1. **View 查自己模板，Content 查投影内容**。

2. **时机**：AfterViewInit / AfterContentInit 后可用。

3. **信号查询**：响应式、无时序坑，是新代码首选。

---

### 106. 内容投影 ng-content 与 ngTemplateOutlet

**频率：** 中

**题目：** 如何用 `ng-content` 实现多插槽投影？什么时候必须改用 `ngTemplateOutlet`？

**方案：**

1. **单插槽与多插槽**：`<ng-content />` 投影全部内容；`<ng-content select="[card-title]" />` 按 CSS 选择器分插槽，未匹配内容进入默认插槽。

2. **ng-content 的限制**：投影内容**总是由父组件创建并初始化**，即使放在子组件的 `@if` 里不显示，它依然被实例化；也不能多次投影或条件延迟创建。

3. **ngTemplateOutlet**：父组件传入 `TemplateRef`，子组件决定何时、多少次、用什么上下文渲染，实现真正的「延迟/重复/带参数」投影，常用于列表项模板、表格单元格。

4. **ngProjectAs**：当包装了一层 `ng-container` 时，用 `ngProjectAs="[card-title]"` 让其匹配指定插槽。

```ts
// 子组件
itemTpl = contentChild.required<TemplateRef<{ $implicit: Item }>>('item');
// template: @for (i of items(); track i.id) { <ng-container *ngTemplateOutlet="itemTpl(); context: { $implicit: i }" /> }
// 父组件：<app-list [items]="data"><ng-template #item let-i>{{ i.name }}</ng-template></app-list>
```

**演进：**

1. **v18 默认内容**：`<ng-content>` 标签内可以写兜底内容，没投影时显示。

2. **控制流配合**：v17 `@if/@for` 与 `ngTemplateOutlet` 组合成为构建可复用 UI 库的标准模式。

**面试追问：**

1. **条件投影为什么无效**：子组件 `@if (show) { <ng-content/> }` 时投影组件的生命周期如何？
   - **答**：投影内容由父组件创建并拥有，无论子组件是否渲染 `<ng-content>`，投影组件都会被实例化、执行 `ngOnInit` 等钩子，`@if` 只控制它是否挂到 DOM 上；要真正延迟创建，应让父传 `<ng-template>`，子组件用 `ngTemplateOutlet` 按需实例化。

2. **context 类型安全**：如何用 `ngTemplateContextGuard` 为模板上下文提供类型？
   - **答**：在承载模板的指令上声明静态方法 `static ngTemplateContextGuard(dir: MyDir, ctx: unknown): ctx is MyCtx { return true; }`，编译器的模板类型检查会据此把 `let-item` 等上下文变量收窄为 `MyCtx` 中的类型。

3. **与 React children/render props 对比**：分别对应哪种机制？
   - **答**：`<ng-content>`（含 `select` 多插槽）对应 React 的 `children`/具名 props 插槽，是父组件预先渲染好的静态内容；`ng-template` + `ngTemplateOutlet` 带 context 对应 render props，子组件可多次、按需、传参实例化。

**要点：**

1. **ng-content 是静态投影**：内容由父创建。

2. **select 多插槽**：基于 CSS 选择器。

3. **需延迟/重复/传参用模板**：`ngTemplateOutlet`。

---

### 107. ViewEncapsulation 与组件样式隔离

**频率：** 中

**题目：** Angular 的三种 ViewEncapsulation 模式如何实现样式隔离？`:host` 和 `::ng-deep` 怎么用？

**方案：**

1. **Emulated（默认）**：编译时给组件元素加 `_ngcontent-xxx` / `_nghost-xxx` 属性，并改写 CSS 选择器带上这些属性，模拟作用域隔离，样式仍然注入到全局 `<head>`。

2. **ShadowDom**：使用浏览器原生 Shadow DOM，真正隔离，但外部全局样式（如设计系统 CSS）也进不来，适合 Web Components / Angular Elements。

3. **None**：样式不做处理，全局生效，等同于写全局 CSS，需靠命名规范避免冲突。

4. **选择器**：`:host` 选中宿主元素，`:host(.active)` 按宿主状态；`:host-context(.dark)` 按祖先；`::ng-deep` 穿透到子组件（已废弃但无替代，应配合 `:host` 限定范围）。

```ts
@Component({ selector: 'app-card', styles: `:host { display:block } :host(.compact) .body { padding: 4px }`, template: `<div class="body"><ng-content/></div>` })
export class Card {}
```

**演进：**

1. **styles 字符串/styleUrl（v17）**：`styles` 可直接写字符串，`styleUrl` 单数形式简化写法。

2. **CSS 变量替代 ng-deep**：现代设计系统倾向于暴露 CSS 自定义属性作为主题接口，减少穿透。

**面试追问：**

1. **为什么子组件样式不受父影响**：属性选择器的原理。
   - **答**：默认 `Emulated` 模式下编译器给每个组件模板元素加唯一属性（如 `_ngcontent-abc`），并把组件 CSS 选择器改写为 `.btn[_ngcontent-abc]`，子组件内部元素携带的是自己的属性，因此父样式匹配不到（只能命中子组件宿主元素）。

2. **全局样式放哪**：`styles.scss` 与组件样式的优先级与加载顺序。
   - **答**：全局样式放在 `styles.scss`（或 `angular.json` 的 `styles` 数组），构建为独立 CSS 在 `<head>` 中先加载；组件样式在组件首次渲染时注入，靠后出现且带属性选择器特异性更高，所以通常覆盖全局样式，跨组件覆盖应优先用 CSS 变量而非 `::ng-deep`。

3. **ShadowDom 下的字体图标**：为何会失效，如何处理？
   - **答**：`@font-face` 声明在 Shadow DOM 内不生效，而文档级的图标类样式（如 `.fa-xxx`）也穿不进 shadow root，所以图标失效；应在全局样式中声明 `@font-face`，并把图标 CSS 引入组件 `styles`，或改用 SVG 图标/`Emulated` 封装。

**要点：**

1. **Emulated 默认**：属性改写模拟隔离。

2. **ShadowDom 真隔离**：外部样式也进不来。

3. **穿透慎用**：`:host ::ng-deep` 限定范围，优先 CSS 变量。

---

### 108. 内建控制流 @if / @for / @switch

**频率：** 高

**题目：** v17 的内建控制流相比 `*ngIf`/`*ngFor` 有哪些改进？`@for` 为什么强制要求 `track`？

**方案：**

1. **语法内建**：`@if`、`@for`、`@switch` 是编译器内建语法，不再需要导入 `CommonModule`/`NgIf`，类型收窄更好（`@if (user; as u)`）。

2. **@for 强制 track**：`track item.id` 让 Angular 用键做 DOM diff，避免整个列表重建；强制要求防止开发者忘记 `trackBy` 导致性能问题。基于新的 diff 算法，性能显著优于 `NgFor`。

3. **@empty 与上下文变量**：`@empty` 处理空列表；内置 `$index`、`$first`、`$last`、`$even`、`$count` 等。

4. **@let（v18.1）**：模板内声明局部变量，减少重复 `async` 管道或复杂表达式。

```html
@let total = cart().length;
@if (loading()) { <app-spinner /> } @else if (error(); as e) { <p>{{ e }}</p> }
@for (item of items(); track item.id; let i = $index) { <li>{{ i }}. {{ item.name }}</li> } @empty { <li>暂无数据</li> }
@switch (role()) { @case ('admin') { <admin-panel/> } @default { <user-panel/> } }
```

**演进：**

1. **v17 引入、v18 稳定**：提供 `ng g @angular/core:control-flow` 自动迁移。

2. **结构指令弱化**：v20 起 `*ngIf/*ngFor/*ngSwitch` 被标记为废弃，官方推荐全面迁移到内建控制流。

**面试追问：**

1. **track $index 的风险**：列表插入/重排时为什么会导致状态错乱？
   - **答**：`track $index` 让 DOM 节点绑定的是位置而非数据身份，插入或重排时 Angular 会复用原位置的节点只更新绑定，未绑定的 DOM 状态（输入框内容、焦点、子组件内部状态、动画）就会留在错位的行上；应 `track item.id`。

2. **与 @defer 的关系**：同属块语法，`@defer` 解决什么不同问题？
   - **答**：`@if`/`@for` 解决运行时「渲染什么」，`@defer` 解决「何时加载代码」：编译器把块内的独立组件/指令/管道拆成单独 chunk，按 `on viewport`/`on idle`/`when` 等触发条件懒加载，并提供 `@placeholder`/`@loading`/`@error` 子块。

3. **自定义结构指令还有用吗**：哪些场景仍需要 `TemplateRef` + `ViewContainerRef`？
   - **答**：有用，内建控制流覆盖了条件和循环，但可复用的视图逻辑仍需要自定义结构指令，例如权限指令 `*hasRole`、`*cdkVirtualFor` 虚拟滚动、按特性开关/断点渲染、`cdkPortal` 或需要把模板渲染到别处、自定义 context 的场景。

**要点：**

1. **内建、免导入、类型更好**。

2. **track 必填**：用稳定唯一 id。

3. **@empty / @let**：减少模板样板代码。

---

<!-- #endregion -->

<!-- #region Angular · 二、依赖注入 (109–114) -->

### 109. providedIn 与可摇树的服务

**频率：** 高

**题目：** `@Injectable({ providedIn: 'root' })` 与在 `providers` 数组中注册服务有什么区别？

**方案：**

1. **providedIn: 'root'**：服务注册到根环境注入器，全应用单例；关键是**可摇树（tree-shakable）**——没有任何地方注入它时，打包会把它移除。

2. **providers 数组注册**：在 `bootstrapApplication`、路由 `providers` 或组件 `providers` 中注册，作用域由注册位置决定；但服务类被显式引用，无法被摇树。

3. **路由级作用域**：在懒加载路由 `providers: [FeatureStore]` 中注册，会创建该路由的子环境注入器，路由内单例、与 root 隔离。

4. **组件级**：在组件 `providers` 注册，每个组件实例一份，组件销毁时服务 `ngOnDestroy` 被调用，适合局部状态。

```ts
@Injectable({ providedIn: 'root' }) export class AuthService {}
export const routes: Routes = [{ path: 'admin', providers: [AdminStore], loadChildren: () => import('./admin.routes') }];
```

**演进：**

1. **v6 引入 providedIn**：取代在 `AppModule.providers` 集中注册，开启 tree-shaking。

2. **'any' 与 'platform'**：`providedIn: 'any'` 曾让每个懒加载模块一个实例，v15 后已废弃；`'platform'` 用于多应用共享。

**面试追问：**

1. **懒加载模块中的单例陷阱**：在懒加载 NgModule 的 providers 里注册 root 服务会怎样？
   - **答**：懒加载模块有自己的子注入器，在其 `providers` 里再注册会在子注入器创建一个新实例，遮蔽 root 单例，导致该模块内外拿到不同实例、状态不同步；只用 `providedIn: 'root'` 即可。

2. **服务能否注入组件**：服务里能注入组件吗，为什么？
   - **答**：通常不能，组件不是注入器里的 provider，而是在元素注入器层级上存在，root 服务位于环境注入器中无法向下看到组件；只有在组件/元素级 `providers` 中提供的服务能注入宿主组件，一般也应反过来让组件注入服务或用回调/事件通信。

3. **服务的 ngOnDestroy**：root 服务何时销毁？
   - **答**：root 服务的生命周期跟随应用的根环境注入器，只在 `appRef.destroy()`（或 SSR 每次请求结束销毁应用）时调用其 `ngOnDestroy`；组件级 provider 则随组件销毁，也可用 `inject(DestroyRef).onDestroy()` 注册清理。

**要点：**

1. **root + 可摇树**：默认首选。

2. **注册位置决定作用域与生命周期**。

3. **路由 providers**：特性级单例。

---

### 110. inject() 函数与注入上下文

**频率：** 高

**题目：** `inject()` 函数相比构造函数注入有何优势？什么是「注入上下文」，在哪里调用会报错？

**方案：**

1. **用法**：`private http = inject(HttpClient)` 在字段初始化处注入，无需构造函数参数，继承时子类不必透传 `super(...)` 参数。

2. **注入上下文**：只能在构造阶段（构造函数、字段初始化器）、provider 的 `useFactory`、函数式守卫/拦截器/解析器以及 `runInInjectionContext` 中调用；在 `ngOnInit`、事件回调、`setTimeout` 里调用会抛 `NG0203`。

3. **可组合函数**：可以封装 `injectXxx()` 工具函数，复用注入 + 逻辑，类似 React hooks，例如 `injectQueryParam('id')`。

4. **选项**：`inject(Token, { optional: true, self: true, skipSelf: true, host: true })` 对应装饰器 `@Optional` 等。

```ts
export function injectRouteParam(name: string) {
  return toSignal(inject(ActivatedRoute).paramMap.pipe(map(p => p.get(name))));
}
export class Detail { id = injectRouteParam('id'); private api = inject(ApiService); }
```

**演进：**

1. **v14 引入**：同时开启了函数式守卫、拦截器等一系列函数式 API。

2. **成为主流**：官方文档和 schematic（`ng g @angular/core:inject`，v19+）推荐迁移到 `inject()`；配合 TS 的 `useDefineForClassFields` 更安全。

**面试追问：**

1. **NG0203 排查**：在异步回调中需要服务该怎么办（提前注入或保存 `Injector` 用 `runInInjectionContext`）？
   - **答**：NG0203 表示在注入上下文之外调用了 `inject()`；优先在构造/字段初始化阶段把服务注入到字段，回调里直接用，确需延迟时保存 `inject(Injector)`，在回调中用 `runInInjectionContext(injector, () => inject(X))`。

2. **测试影响**：使用 `inject()` 的类如何在测试中 new 出来？
   - **答**：不能直接 `new`，否则会报 NG0203；应通过 `TestBed.inject(MyService)` 获取（用 `providers` 替换依赖），或用 `TestBed.runInInjectionContext(() => new MyClass())` 在注入上下文中实例化。

3. **assertInInjectionContext**：自定义工具函数如何给出友好报错？
   - **答**：在自定义的 `injectXxx()` 工具函数开头调用 `assertInInjectionContext(injectXxx)`，不在注入上下文时会抛出带函数名的明确错误，而不是让内部某个 `inject()` 抛出含糊的 NG0203；也可同时支持可选的 `injector` 参数作为逃生口。

**要点：**

1. **字段注入**：更简洁，继承友好。

2. **只在注入上下文调用**。

3. **可组合**：封装 `injectXxx` 复用逻辑。

---

### 111. InjectionToken 与非类依赖

**频率：** 中

**题目：** 什么时候需要 `InjectionToken`？如何用它注入配置对象或接口类型？

**方案：**

1. **为什么需要**：TS 接口和类型在运行时不存在，不能作为 DI token；字符串 token 容易冲突。`InjectionToken<T>` 提供唯一且带类型的 token。

2. **注入配置**：定义 `APP_CONFIG = new InjectionToken<AppConfig>('APP_CONFIG')`，在 `bootstrapApplication` 中 `{ provide: APP_CONFIG, useValue: {...} }`，使用处 `inject(APP_CONFIG)`。

3. **自带工厂**：`new InjectionToken('x', { providedIn: 'root', factory: () => ... })` 让 token 自带默认值且可摇树，工厂内可 `inject()` 其他依赖。

4. **抽象类作 token**：也可用抽象类作为 token 实现「面向接口编程」，如 `{ provide: Logger, useClass: ConsoleLogger }`。

```ts
export const WINDOW = new InjectionToken<Window>('WINDOW', { providedIn: 'root', factory: () => inject(DOCUMENT).defaultView! });
export const API_URL = new InjectionToken<string>('API_URL');
// main.ts: bootstrapApplication(App, { providers: [{ provide: API_URL, useValue: '/api' }] });
```

**演进：**

1. **环境 provider 函数**：v15 后库倾向于暴露 `provideXxx(config)` 函数（返回 `EnvironmentProviders`），内部用 token 承载配置，替代 `forRoot()`。

2. **makeEnvironmentProviders**：保证这类 provider 只能放在环境注入器中，不能误用于组件。

**面试追问：**

1. **抽象类 vs InjectionToken**：各自适用场景？
   - **答**：抽象类既是 token 又是类型契约，适合有多种实现的服务（如 `Logger` 的不同实现）且运行时存在可被注入；`InjectionToken<T>` 适合非类依赖，如配置对象、字符串、函数、接口（接口运行时不存在不能作 token）。

2. **SSR 中的 WINDOW**：为什么要用 token 包装 window？
   - **答**：服务端没有 `window`，直接访问会抛 ReferenceError；用 `InjectionToken` 包装后可在浏览器提供真实 `window`、在服务端提供 mock 或 `null`，同时让代码可测试、可替换。

3. **forRoot 模式迁移**：如何改造成 `provideXxx()`？
   - **答**：写一个返回 `EnvironmentProviders` 的函数，如 `provideXxx(config) { return makeEnvironmentProviders([{ provide: XXX_CONFIG, useValue: config }, XxxService]); }`，在 `bootstrapApplication` 的 `providers` 中调用；`makeEnvironmentProviders` 还能防止被误放进组件 providers。

**要点：**

1. **接口不能作 token**：用 InjectionToken。

2. **factory + providedIn**：自带默认值且可摇树。

3. **库配置用 provideXxx**。

---

### 112. useClass / useValue / useFactory / useExisting

**频率：** 中

**题目：** Provider 的四种配置方式分别适用什么场景？`useExisting` 和 `useClass` 有什么区别？

**方案：**

1. **useClass**：用另一个类替换实现，如 `{ provide: Logger, useClass: environment.prod ? RemoteLogger : ConsoleLogger }`，会**新建实例**。

2. **useValue**：直接提供常量、配置对象或测试 mock。

3. **useFactory**：需要运行时逻辑或依赖其他服务时，工厂内可 `inject()`，旧写法需 `deps: [...]`。

4. **useExisting**：给已有 token 起**别名**，两个 token 指向**同一实例**；`useClass` 则会创建第二个实例，常见单例 bug 的来源。

```ts
providers: [
  { provide: Logger, useClass: ConsoleLogger },
  { provide: FEATURE_FLAGS, useFactory: () => inject(ConfigService).flags() },
  { provide: NG_VALUE_ACCESSOR, useExisting: forwardRef(() => RatingInput), multi: true },
]
```

**演进：**

1. **factory 中 inject()**：v14 后不再需要 `deps` 数组，工厂更易读。

2. **provideAppInitializer（v19）**：替代 `APP_INITIALIZER` + `useFactory` 写法，直接传函数。

**面试追问：**

1. **forwardRef 用途**：为什么在 `useExisting` 引用当前类时需要它？
   - **答**：在装饰器元数据里引用当前类时，类定义本身还未完成初始化（处于 TDZ 中，值为 undefined），`forwardRef(() => MyComp)` 把引用延迟到运行时解析，常用于 `NG_VALUE_ACCESSOR` 的 `useExisting`。

2. **useClass 导致双实例**：举例说明问题与修复。
   - **答**：例如 `providers: [NewLogger, { provide: OldLogger, useClass: NewLogger }]` 会创建两个 `NewLogger` 实例，注入 `OldLogger` 和 `NewLogger` 拿到不同对象、状态不共享；改为 `useExisting: NewLogger` 让别名指向同一实例。

3. **测试中替换依赖**：用哪种方式最合适？
   - **答**：通常用 `useValue` 提供一个简单 stub 或 `jasmine.createSpyObj`/`jest.fn()` 构造的 mock，便于断言调用；需要完整替代实现时用 `useClass` 提供 Fake 类，组件级 provider 则用 `TestBed.overrideComponent`。

**要点：**

1. **useClass 新实例，useExisting 别名**。

2. **useFactory**：运行时决策 + 依赖注入。

3. **useValue**：常量与 mock。

---

### 113. 多提供者 multi: true

**频率：** 中

**题目：** `multi: true` 多提供者是什么机制？Angular 内部哪些地方用到了它？

**方案：**

1. **机制**：同一 token 多次注册且都带 `multi: true` 时，注入得到的是**所有值组成的数组**，而不是后者覆盖前者。

2. **框架内的应用**：`NG_VALUE_ACCESSOR`、`NG_VALIDATORS`（表单）、`HTTP_INTERCEPTORS`（类拦截器）、`APP_INITIALIZER`、`ENVIRONMENT_INITIALIZER` 都是多提供者，实现插件式扩展点。

3. **自定义扩展点**：业务中可定义 `PLUGINS = new InjectionToken<Plugin[]>('PLUGINS')`，各特性模块注册自己的插件，核心逻辑遍历执行，实现开闭原则。

4. **注意**：混用 multi 和非 multi 注册同一 token 会报错；数组顺序取决于注册顺序。

```ts
export const PLUGINS = new InjectionToken<Plugin[]>('PLUGINS');
providers: [{ provide: PLUGINS, useClass: AnalyticsPlugin, multi: true }, { provide: PLUGINS, useClass: AuditPlugin, multi: true }]
// inject(PLUGINS).forEach(p => p.init());
```

**演进：**

1. **函数式替代**：v15 起 `withInterceptors([...])`、v19 `provideAppInitializer(fn)` 用函数 API 包装了 multi provider，降低认知成本。

2. **底层仍是 multi**：理解 multi 依然是读懂框架扩展点的关键。

**面试追问：**

1. **顺序问题**：类拦截器的执行顺序由什么决定？
   - **答**：按在 `HTTP_INTERCEPTORS` 中注册的顺序执行（请求顺序进入，响应逆序返回）；函数式拦截器按 `withInterceptors([...])` 数组顺序，两者共存时函数式先于 `withInterceptorsFromDi()` 中的类拦截器或按 `provideHttpClient` 中的特性顺序。

2. **在子注入器追加**：子注入器的 multi 注册会与父合并吗？
   - **答**：不会合并，子注入器中的 multi 注册会创建一个新的数组并遮蔽父级，子作用域只能看到自己注册的值；这就是在懒加载模块里注册 `HTTP_INTERCEPTORS` 会导致只有局部拦截器生效（且需重新提供 HttpClient）的原因。

3. **自定义校验器**：为什么注册 `NG_VALIDATORS` 时必须 `multi: true`？
   - **答**：因为同一元素可能有多个校验器（`required`、`minlength`、自定义），表单指令注入 `NG_VALIDATORS` 时期望拿到全部校验器的数组并组合执行，不加 `multi: true` 会覆盖掉内置校验器的注册。

**要点：**

1. **同 token 收集成数组**。

2. **框架扩展点的基础**。

3. **函数式 API 是其包装**。

---

### 114. Environment Injector、Element Injector 与解析修饰符

**频率：** 中

**题目：** 在 DI 解析过程中，`@Self`、`@SkipSelf`、`@Optional`、`@Host` 分别如何改变查找路径？`providers` 与 `viewProviders` 有何差别？

**方案：**

1. **两棵树回顾**：先在元素注入器树（组件/指令 providers）向上查找，再到环境注入器树（路由/root/platform），找不到抛 `NullInjectorError`。

2. **修饰符**：`self` 只查当前元素注入器；`skipSelf` 跳过当前从父级开始（常用于「同类服务嵌套」，如嵌套菜单获取父菜单）；`optional` 找不到返回 `null`；`host` 查到宿主组件为止，不越过组件边界。

3. **viewProviders**：只对组件**自身视图**可见，投影进来的内容（`ng-content`）看不到；`providers` 对视图和投影内容都可见。用于避免内部实现泄露给使用者。

4. **典型应用**：表单 `ControlContainer` 用 `{ skipSelf: true }` + `viewProviders` 实现子组件挂到父表单。

```ts
export class TreeNode {
  parent = inject(TreeNode, { optional: true, skipSelf: true });
  depth = (this.parent?.depth ?? -1) + 1;
}
```

**演进：**

1. **inject 选项对象（v14）**：以 `inject(T, { self, skipSelf, optional, host })` 取代参数装饰器。

2. **路由环境注入器**：v14+ 路由 `providers` 让懒加载 standalone 路由拥有独立环境注入器。

**面试追问：**

1. **NullInjectorError 排查**：如何判断服务是没注册还是注册位置不对？
   - **答**：看错误信息中的注入路径（如 `R3InjectorError(Standalone[App])[A -> B -> C]`），确认缺失的 token 和请求者；检查是否有 `providedIn` 或在 `providers` 中注册，若已注册则检查注册层级是否在请求者的注入器祖先链上（如只在兄弟组件或懒加载路由中提供），Angular DevTools 的 Injector Tree 可直接查看。

2. **@Host 与内容投影**：投影进组件的指令用 `host` 能找到哪些 provider？
   - **答**：`host: true` 让查找止于宿主组件，投影进来的指令能找到宿主组件元素注入器上的 `providers`（及途经的元素 providers），但看不到宿主的 `viewProviders`，因为投影内容逻辑上属于父组件视图而非宿主的视图。

3. **为何 viewProviders 能防止泄露**：举一个 UI 库场景。
   - **答**：`viewProviders` 只对组件自身模板中的元素可见，对投影进来的内容不可见；例如 UI 库的 `Tabs` 组件内部用 `viewProviders` 提供私有的 `TabsInternalState`，使用者投影进来的自定义组件就不会意外注入到它，避免内部实现泄露成公共 API。

**要点：**

1. **先元素树后环境树**。

2. **self/skipSelf/optional/host**：控制查找边界。

3. **viewProviders**：投影内容不可见。

---

<!-- #endregion -->

<!-- #region Angular · 三、变更检测与 Signals (115–122) -->

### 115. Zone.js 原理与 runOutsideAngular

**频率：** 高

**题目：** Zone.js 是怎样让 Angular「自动」知道何时更新视图的？什么时候需要 `runOutsideAngular`？

**方案：**

1. **猴子补丁**：Zone.js 在启动时 patch 浏览器异步 API（`setTimeout`、`Promise`、`addEventListener`、XHR 等），让每个异步任务都在 Angular Zone 中执行并可被追踪。

2. **触发 CD**：`NgZone` 在微任务队列清空时发出 `onMicrotaskEmpty`，`ApplicationRef.tick()` 随即自顶向下执行变更检测。所以任何异步事件结束后都会触发全树检查。

3. **性能问题**：高频事件（`mousemove`、`scroll`、`requestAnimationFrame`、第三方图表库的轮询）会导致大量无意义 CD。

4. **runOutsideAngular**：把这类逻辑放到 Zone 外执行，需要更新 UI 时再 `zone.run()` 或直接设置 signal。

```ts
private zone = inject(NgZone);
pos = signal({ x: 0, y: 0 });
ngAfterViewInit() {
  this.zone.runOutsideAngular(() => document.addEventListener('mousemove', e => this.pos.set({ x: e.x, y: e.y })));
}
```

**演进：**

1. **事件合并**：`provideZoneChangeDetection({ eventCoalescing: true })` 合并同一轮冒泡的多次 CD。

2. **走向 zoneless**：v18 实验、v20 稳定、v21 新项目默认不再包含 Zone.js，signal 成为更新通知的主路径。

**面试追问：**

1. **async/await 问题**：原生 `async/await` 无法被 patch，CLI 如何处理（降级为 Promise）？
   - **答**：Zone.js 只能 patch 全局 `Promise`，原生 `async/await` 由引擎内部使用原生 Promise 而绕过 patch；因此 CLI 在启用 Zone 时用 Babel 把 `async/await` 降级为 generator + Promise，zoneless 应用则无需降级可直接输出原生语法。

2. **第三方库导致 CD 风暴**：如何定位（Angular DevTools Profiler）？
   - **答**：用 Angular DevTools Profiler 录制，查看每次变更检测的触发源和耗时，若看到大量由 `mousemove`、`scroll`、`requestAnimationFrame`、`setInterval` 触发的周期，再结合 Chrome Performance 调用栈定位到第三方库；修复方式是在 `ngZone.runOutsideAngular` 中初始化该库，需要更新时再显式回到 zone 或使用 signal。

3. **zone.run 与 signal**：Zone 外设置 signal 为什么在 zoneless 下仍能更新视图？
   - **答**：因为 signal 变更本身会通知调度器：写入 signal 时会把读取它的模板视图标记为脏并调度一次变更检测，不依赖 Zone 拦截异步事件，所以无论在 zone 内外都能更新视图。

**要点：**

1. **patch 异步 API → 自动 tick**。

2. **全树检查有成本**。

3. **高频事件放 Zone 外**。

---

### 116. OnPush 下 markForCheck 与 detectChanges

**频率：** 高

**题目：** OnPush 组件在什么情况下才会被检查？`markForCheck()` 和 `detectChanges()` 有什么区别？

**方案：**

1. **OnPush 触发条件**：输入引用变化；组件或其子组件模板中的事件绑定触发；`async` 管道收到新值；模板读取的 signal 变化；手动 `markForCheck()`。

2. **markForCheck()**：把当前组件**及其所有祖先**标记为脏，等待**下一次** `tick` 时检查，不立即执行，是 OnPush 下处理外部数据（手动订阅）的标准方式。

3. **detectChanges()**：**立即同步**对当前组件及子树执行一次 CD，无论是否脏；适合在 Zone 外或需要立刻反映 DOM 的场景，但滥用会导致重复检查。

4. **detach/reattach**：`ChangeDetectorRef.detach()` 让组件完全脱离 CD，自己按需 `detectChanges()`，用于极端高频场景。

```ts
private cdr = inject(ChangeDetectorRef);
constructor() {
  this.socket.messages$.pipe(takeUntilDestroyed()).subscribe(m => { this.msgs = [...this.msgs, m]; this.cdr.markForCheck(); });
}
```

**演进：**

1. **signal 精确标记**：v17 起模板读取的 signal 变化只标记当前组件（祖先只标记为「有脏子节点」），实现 OnPush 下的局部检查。

2. **zoneless 推荐 OnPush**：在 zoneless 中 `markForCheck` 同时负责调度 CD，OnPush + signal 成为默认最佳实践。

**面试追问：**

1. **直接修改输入对象内部属性**：OnPush 组件为何不更新？
   - **答**：OnPush 组件只在输入引用变化、模板内事件、`async` 管道/signal 通知或手动标记时才被检查，修改对象内部属性引用不变，Angular 判定输入未变而跳过该组件；应不可变更新或使用 signal。

2. **setTimeout 中改字段**：OnPush 组件会不会更新？
   - **答**：不会，`setTimeout` 虽会触发 Zone 的全局变更检测，但 OnPush 组件未被标记为脏会被跳过；需要调用 `markForCheck()`，或把字段改为 signal 自动标脏。

3. **detectChanges 在 ngOnInit 中调用**：有什么风险？
   - **答**：此时视图可能尚未完成首次创建、子组件输入还没设置，同步检查会提前执行子树并可能导致重复检查、性能浪费，在开发模式下还可能引发 `ExpressionChangedAfterItHasBeenCheckedError`；通常不需要手动调用，应依赖正常变更检测或用 `markForCheck`/signal。

**要点：**

1. **OnPush 只在少数信号下检查**。

2. **markForCheck 标记等下一轮；detectChanges 立即执行**。

3. **signal 让 OnPush 几乎零心智负担**。

---

### 117. ExpressionChangedAfterItHasBeenCheckedError

**频率：** 高

**题目：** 你遇到过 `ExpressionChangedAfterItHasBeenCheckedError` 吗？它为什么出现、如何正确修复？

**方案：**

1. **产生原因**：开发模式下 Angular 在每轮 CD 后会再跑一次「检查轮」验证绑定值未变；若在检查过程中（如子组件 `ngAfterViewInit`、getter 有副作用）修改了已检查过的父绑定，就会报错。它揭示的是**单向数据流被破坏**。

2. **典型场景**：子组件在 `ngAfterViewInit` 中修改父组件状态；getter 每次返回新对象/随机数；`@ViewChild` 结果在初始化后才用于模板绑定。

3. **正确修复**：把状态计算前移到 `ngOnInit` 或构造阶段；用 `computed` 派生而不是在钩子中赋值；改为通过 service/signal 在合理时机更新。

4. **不推荐的绕过**：`setTimeout`/`Promise.resolve().then()` 推迟到下一轮或手动 `detectChanges()` 只是掩盖问题，可能引入闪烁和额外 CD。

```ts
// 错误：ngAfterViewInit() { this.title = this.child.name; }
// 正确：title = computed(() => this.child()?.name ?? ''); child = viewChild(ChildCmp);
```

**演进：**

1. **只在 dev 模式**：生产构建跳过检查轮，因此问题被隐藏但仍会导致视图不一致。

2. **signal 降低发生率**：`computed` 与信号查询让派生状态不再依赖钩子时机；v19+ 对 signal 在模板中被写入有专门的错误提示。

**面试追问：**

1. **为何生产环境不报**：生产模式省略了什么？
   - **答**：开发模式在每次变更检测后会额外执行一次 `checkNoChanges` 校验绑定值是否稳定，生产模式为性能省略了这一轮，所以不报错但 UI 可能显示过期值，问题依然存在。

2. **getter 返回新数组**：为什么会触发此错误？
   - **答**：每次求值都返回新数组引用，变更检测与校验轮比较时 `!==` 认为值变了，从而报错（或在 `@for`/输入绑定中触发无限更新）；应缓存结果，或改用 `computed` 只在依赖变化时生成新数组。

3. **定位方法**：如何从错误信息中找到出问题的绑定？
   - **答**：错误信息会给出绑定表达式的前后值（如 `Previous value: 'false'. Current value: 'true'`）及绑定名，开发模式下堆栈可定位到组件模板；结合值的内容在模板中搜索对应绑定，再查找是谁在检查后修改了它（常见于子组件钩子或服务回调中修改父状态）。

**要点：**

1. **单向数据流被破坏的信号**。

2. **修复根因而非 setTimeout**。

3. **用 computed 派生状态**。

---

### 118. Zoneless 变更检测迁移

**频率：** 中

**题目：** 什么是 zoneless Angular？把一个现有应用迁移到 zoneless 需要注意什么？

**方案：**

1. **原理**：不再依赖 Zone.js 猜测「何时可能有变化」，而是由明确的通知调度 CD：signal 更新、`markForCheck()`（`async` 管道内部会调用）、模板事件、`ComponentRef.setInput()`、宿主 attach 等。

2. **启用方式**：`bootstrapApplication(App, { providers: [provideZonelessChangeDetection()] })`，并从 `angular.json` 的 `polyfills` 中移除 `zone.js`。

3. **迁移要点**：所有组件尽量 OnPush + signal；手动订阅 Observable 后改为 `toSignal` 或 `async` 管道；`setTimeout` 中直接改普通字段不会再更新视图；移除对 `NgZone.onStable`/`onMicrotaskEmpty` 的依赖。

4. **收益**：减少包体积（约几十 KB）、启动更快、堆栈更干净、与第三方库互操作更好、不再有无意义的 CD。

```ts
bootstrapApplication(App, { providers: [provideZonelessChangeDetection(), provideRouter(routes)] });
// SSR 中用 PendingTasks 告诉框架异步工作尚未完成
const done = inject(PendingTasks).add(); fetchData().finally(done);
```

**演进：**

1. **v18 实验**：`provideExperimentalZonelessChangeDetection()`。

2. **v20 稳定**：更名为 `provideZonelessChangeDetection()`；v21 新建项目默认 zoneless。

**面试追问：**

1. **测试怎么改**：`fixture.detectChanges()` 与 `await fixture.whenStable()` 在 zoneless 下的区别。
   - **答**：zoneless 下没有 Zone 自动触发，修改状态后 `fixture.detectChanges()` 只同步执行一次检查，不等待异步；推荐用 `await fixture.whenStable()` 让测试走真实的调度器，更接近生产行为并能暴露漏了通知（未用 signal/`markForCheck`）的 bug。

2. **SSR 何时序列化**：没有 Zone 后框架如何知道应用「稳定」？
   - **答**：通过 `PendingTasks` 跟踪：HttpClient、路由导航、`resource` 等会自动登记待处理任务，全部完成且无待执行的变更检测时应用视为稳定再序列化；自定义异步工作需手动 `inject(PendingTasks).add()`（或 `run()`）登记。

3. **库兼容性**：第三方组件依赖 Zone 如何过渡？
   - **答**：先在保留 Zone 的情况下全面使用 OnPush + signal 确保组件不依赖 Zone，再切换 `provideZonelessChangeDetection()`；对仍依赖 Zone 的第三方组件，在其回调中手动 `markForCheck()` 或写入 signal 包一层适配，必要时等待库升级或替换。

**要点：**

1. **显式通知替代猴子补丁**。

2. **OnPush + signal 是前提**。

3. **v20 稳定、v21 默认**。

---

### 119. signal / computed / effect 基础

**频率：** 高

**题目：** Angular Signals 的 `signal`、`computed`、`effect` 各自的语义是什么？依赖是如何被追踪的？

**方案：**

1. **signal**：可写的响应式值，`count()` 读取，`set()` 覆盖、`update(fn)` 基于旧值更新；默认用 `Object.is` 判断相等，可传 `equal` 自定义。

2. **computed**：只读派生值，**惰性求值 + 缓存**，只有依赖变化且被读取时才重算；依赖是**动态追踪**的——本次执行读了哪些 signal 就依赖哪些。

3. **effect**：依赖变化时执行的副作用，至少执行一次，异步调度；必须在注入上下文创建，随组件/注入器销毁自动清理，可用 `onCleanup` 注册清理。

4. **追踪原理**：读取 signal 时，当前活跃的「消费者」（computed/effect/模板）被记录为依赖；写入时通知消费者为脏，基于 push-pull 模型避免 glitch。

```ts
count = signal(0);
double = computed(() => this.count() * 2);
constructor() { effect(onCleanup => { const id = setInterval(() => console.log(this.double()), 1000); onCleanup(() => clearInterval(id)); }); }
```

**演进：**

1. **v16 预览、v17 稳定**：signal/computed 稳定，effect 在 v20 稳定。

2. **生态扩展**：v17+ 信号输入/查询/model，v19 linkedSignal/resource，Signal Forms（v21 实验）把信号推广到全框架。

**面试追问：**

1. **数组 push 不更新**：`items().push(x)` 为什么不触发？应如何更新？
   - **答**：signal 用 `Object.is` 判断变化，`push` 原地修改数组引用不变，也没有调用 `set`/`update`，所以不会通知消费者；应不可变更新：`items.update(arr => [...arr, x])`。

2. **computed 里能写 signal 吗**：为什么不行？
   - **答**：`computed` 必须是纯函数式派生，在其中写 signal 会产生副作用，可能导致循环依赖和不可预测的求值顺序，Angular 会直接抛错；需要副作用用 `effect`，需要可写派生用 `linkedSignal`。

3. **与 Vue ref / Solid 对比**：异同点。
   - **答**：三者都是细粒度响应式（自动依赖追踪、派生、副作用），Angular `signal()` 与 Solid `createSignal` 一样通过函数调用读取且不可变更新，而 Vue `ref` 通过 `.value` 读写并对对象做深度 Proxy 响应；Angular 目前以组件为粒度更新视图，Solid 则直接更新 DOM 节点。

**要点：**

1. **signal 可写、computed 派生缓存、effect 副作用**。

2. **动态依赖追踪**。

3. **不可变更新才能触发**。

---

### 120. effect 的使用场景与陷阱

**频率：** 中

**题目：** 什么时候应该用 `effect`，什么时候不应该？`untracked` 有什么用？

**方案：**

1. **适合场景**：同步到非 signal 世界——写 `localStorage`、打日志/埋点、操作 canvas/第三方图表、与命令式 DOM API 交互。

2. **反模式**：用 effect 在 signal 之间同步状态（A 变了 set B），这会导致额外调度、循环和难以追踪的数据流；应改用 `computed` 或 `linkedSignal`。

3. **untracked**：在 effect 中读取某些 signal 但**不想建立依赖**时用 `untracked(() => this.user())`，例如只在 `query` 变化时记录日志，同时附带当前用户。

4. **时序**：组件中的 effect 在变更检测过程中、渲染前执行；需要在 DOM 更新后执行请用 `afterRenderEffect` 或 `afterNextRender`。

```ts
constructor() {
  effect(() => {
    const q = this.query();
    untracked(() => this.analytics.track('search', { q, user: this.user().id }));
  });
}
```

**演进：**

1. **v19 时序调整**：组件 effect 改为作为 CD 的一部分执行，并移除 `allowSignalWrites` 限制（默认允许写 signal，但官方仍不鼓励）。

2. **afterRenderEffect（v19）**：分阶段（earlyRead/write/mixedReadWrite/read）的渲染后副作用，避免布局抖动。

**面试追问：**

1. **effect 无限循环**：在 effect 中读写同一 signal 会怎样？
   - **答**：effect 读取 signal 会建立依赖，写入后再次触发自身，可能形成无限循环（Angular 会检测并报错或不断重新执行）；应使用 `untracked()` 读取不需要追踪的值，或改用 `computed`/`linkedSignal` 表达派生关系。

2. **在 ngOnInit 中创建 effect**：为什么报错，如何传入 `injector`？
   - **答**：`effect()` 需要注入上下文来获取 `DestroyRef` 和调度器，`ngOnInit` 不在注入上下文中会报 NG0203；应在构造函数/字段初始化中创建，或在构造时保存 `inject(Injector)` 后用 `effect(fn, { injector: this.injector })`。

3. **手动销毁**：`effect()` 返回的 `EffectRef` 怎么用？
   - **答**：effect 默认随所在组件/注入器的 `DestroyRef` 自动销毁，需要提前停止时保存返回值并调用 `effectRef.destroy()`；如需完全手动管理生命周期可传 `manualCleanup: true`，effect 内部清理则用回调参数 `onCleanup`。

**要点：**

1. **effect 只做对外副作用**。

2. **状态派生用 computed/linkedSignal**。

3. **untracked 切断依赖**。

---

### 121. toSignal / toObservable：Signals 与 RxJS 互操作

**频率：** 高

**题目：** Signals 会取代 RxJS 吗？`toSignal` 和 `toObservable` 在使用上有哪些注意点？

**方案：**

1. **分工**：Signal 擅长**同步状态**（当前值、派生、模板绑定）；RxJS 擅长**异步事件流**（防抖、竞态取消、重试、合并多源）。两者互补，边界处转换。

2. **toSignal**：订阅 Observable 并暴露为 signal，自动随注入上下文销毁取消订阅；初始值为 `undefined`，可用 `initialValue` 或 `requireSync: true`（BehaviorSubject 等同步发射源）。错误会在读取时抛出。

3. **toObservable**：把 signal 转为 Observable，内部借助 effect，**异步发射**且只发出稳定后的最终值（同一轮多次 set 只发最后一次）。

4. **典型组合**：搜索框——signal → `toObservable` → `debounceTime` + `switchMap` → `toSignal` 回模板。

```ts
query = signal('');
results = toSignal(toObservable(this.query).pipe(
  debounceTime(300), distinctUntilChanged(), switchMap(q => this.api.search(q))), { initialValue: [] });
```

**演进：**

1. **v16 引入 rxjs-interop**：`@angular/core/rxjs-interop` 包含 `toSignal`、`toObservable`、`takeUntilDestroyed`。

2. **v19 resource/rxResource**：对「参数 signal → 异步加载 → 结果 signal」提供一等公民 API，减少手写桥接。

**面试追问：**

1. **在服务中 toSignal**：root 服务里使用时订阅什么时候结束？
   - **答**：`toSignal` 在当前注入上下文的 `DestroyRef` 销毁时取消订阅，root 服务中意味着订阅会存活到应用销毁；对无限流这是长期订阅，若需提前结束应在源上用 `take`/`takeUntil` 或传入合适的 `injector`。

2. **toSignal 每次调用都订阅**：为什么不能在模板方法里调用？
   - **答**：每次调用 `toSignal` 都会创建新订阅和新 signal，模板方法在每次变更检测时都会执行，导致不断重复订阅（重复请求、内存泄漏），而且它要求注入上下文会直接报错；应在字段初始化时调用一次，模板中读取该 signal。

3. **团队规范**：何时坚持 RxJS、何时全面 signal？
   - **答**：同步状态和视图绑定全面用 signal（组件状态、派生值、输入）；涉及时间维度的异步事件流——防抖搜索、竞态取消、WebSocket、复杂合并与重试——坚持 RxJS，两者在边界通过 `toSignal`/`toObservable` 或 `rxResource` 衔接。

**要点：**

1. **Signal 管状态，RxJS 管事件流**。

2. **toSignal 自动清理、注意初始值**。

3. **toObservable 异步且合并同步多次写入**。

---

### 122. linkedSignal 与 resource / httpResource

**频率：** 中

**题目：** `linkedSignal` 解决了什么问题？`resource` / `httpResource` 如何处理异步数据加载？

**方案：**

1. **linkedSignal**：一个**可写**但会在源变化时**重置**的 signal。例如选中项：列表变化时重置为第一个，用户也能手动选择。避免了「effect 同步状态」的反模式。

2. **resource**：声明式异步加载，`params` 是响应式参数，`loader` 返回 Promise；参数变化时自动取消（`abortSignal`）旧请求并重新加载；暴露 `value()`、`status()`、`error()`、`isLoading()`、`reload()`。

3. **httpResource**：基于 `HttpClient` 的版本，直接传入返回 URL/请求的函数，走拦截器链，适合 GET 类读取；`rxResource` 则接收返回 Observable 的 loader。

4. **边界**：resource 适合读数据，**不适合 mutation**（POST/PUT），写操作仍用 HttpClient + 显式调用。

```ts
products = input.required<Product[]>();
selected = linkedSignal(() => this.products()[0]);
userId = input.required<string>();
user = httpResource<User>(() => `/api/users/${this.userId()}`);
// 模板：@if (user.isLoading()) {...} @else if (user.hasValue()) { {{ user.value().name }} }
```

**演进：**

1. **v19 实验引入**：linkedSignal、resource、rxResource；v19.2 加入 httpResource。

2. **v20 linkedSignal 稳定**：resource API 将 `request` 改名为 `params`，继续向稳定推进。

**面试追问：**

1. **linkedSignal 的 previous**：如何在源变化时保留仍存在的选中项？
   - **答**：使用 `linkedSignal({ source: this.options, computation: (opts, previous) => opts.find(o => o.id === previous?.value?.id) ?? opts[0] })`，`previous` 提供上一次的值，源变化时若旧选中项仍在新列表中就保留，否则回退默认值。

2. **竞态处理**：resource 如何避免旧请求结果覆盖新结果？
   - **答**：`resource` 在 `params`（旧名 `request`）变化时会通过传入 loader 的 `abortSignal` 取消前一次加载，并且只采纳最新一次请求的结果，类似 `switchMap` 语义，所以旧响应不会覆盖新值；自定义 loader 需把 `abortSignal` 传给 `fetch`。

3. **与 NgRx/TanStack Query 对比**：缓存、去重能力的差异。
   - **答**：`resource`/`httpResource` 只是单个组件级的异步状态原语，没有全局缓存、请求去重、过期/后台重新验证、重试策略；TanStack Query 内置按 key 缓存、去重和 stale-while-revalidate，NgRx 则提供全局集中状态与可追溯的副作用管理，适合跨页面共享和复杂流程。

**要点：**

1. **linkedSignal**：可写 + 随源重置。

2. **resource**：声明式异步读取，自动取消。

3. **mutation 不用 resource**。

---

<!-- #endregion -->

<!-- #region Angular · 四、RxJS (123–129) -->

### 123. Observable vs Promise

**频率：** 高

**题目：** Angular 为什么在 HttpClient 等 API 中使用 Observable 而不是 Promise？二者核心区别是什么？

**方案：**

1. **惰性 vs 立即**：Promise 创建即执行；Observable 是**惰性**的，不 `subscribe` 不发请求——这也是「忘了订阅请求没发出」的常见 bug。

2. **单值 vs 多值**：Promise 只解析一次；Observable 可以发出 0..N 个值，适合事件、WebSocket、进度。

3. **可取消**：取消订阅即可中止 HTTP 请求（XHR abort），配合 `switchMap` 自动取消过期请求；Promise 原生不可取消。

4. **操作符生态**：`retry`、`debounceTime`、`combineLatest` 等声明式组合能力，Promise 只有 `then/all/race`。

```ts
const user = await firstValueFrom(this.http.get<User>('/api/me')); // 需要 Promise 时
this.http.get('/api/me'); // 不订阅则不会发送请求
```

**演进：**

1. **toPromise 废弃**：RxJS 7 用 `firstValueFrom`/`lastValueFrom` 取代，语义更明确。

2. **signal 化读取**：v19 `httpResource` 让简单 GET 不必直接面对 Observable。

**面试追问：**

1. **多次订阅同一个 http Observable**：会发几次请求？
   - **答**：订阅几次就发几次请求，因为 `HttpClient` 返回的是冷 Observable，每次订阅都会重新执行请求逻辑；需要共享结果时用 `shareReplay(1)` 或转为 signal 只订阅一次。

2. **Observable 一定是异步吗**：`of(1)` 同步发射说明什么？
   - **答**：不一定，Observable 是否异步取决于数据源，`of(1)` 在 `subscribe` 调用时同步发射并完成；而 Promise 的 `then` 总是在微任务中异步执行，这是两者的关键差异之一。

3. **何时用 Promise 更合适**：路由守卫、一次性初始化等场景。
   - **答**：只产生单个值且不需要取消或组合的一次性操作更适合 Promise，例如 `provideAppInitializer` 中加载配置、守卫/resolver 中的一次性检查、与 `async/await` 风格代码的集成；可用 `firstValueFrom`/`lastValueFrom` 转换。

**要点：**

1. **惰性、多值、可取消**。

2. **冷 Observable 每次订阅都执行**。

3. **转 Promise 用 firstValueFrom**。

---

### 124. Subject 的四种类型

**频率：** 高

**题目：** `Subject`、`BehaviorSubject`、`ReplaySubject`、`AsyncSubject` 有什么区别？在 Angular 服务中如何选择？

**方案：**

1. **Subject**：多播，无初始值，晚订阅者收不到之前的值，适合事件总线（如「刷新」通知）。

2. **BehaviorSubject**：必须有初始值，保存**当前值**，新订阅者立即收到最新值，可 `.getValue()`，是传统服务状态管理的主力。

3. **ReplaySubject(n, windowTime)**：缓存最近 n 个值重放给新订阅者，无需初始值，适合缓存最近消息。

4. **AsyncSubject**：只在 `complete` 时发出最后一个值，类似 Promise，较少用。

```ts
@Injectable({ providedIn: 'root' })
export class CartService {
  private items$$ = new BehaviorSubject<Item[]>([]);
  readonly items$ = this.items$$.asObservable();
  add(i: Item) { this.items$$.next([...this.items$$.value, i]); }
}
```

**演进：**

1. **asObservable 封装**：对外只暴露只读流，避免外部 `next`。

2. **signal 替代 BehaviorSubject**：v17+ 「持有当前值」的场景更推荐 `signal` + `asReadonly()`，Subject 保留给纯事件流。

**面试追问：**

1. **BehaviorSubject vs signal**：为什么说 signal 更适合同步状态？
   - **答**：signal 读取是同步的、总有当前值，无需订阅/取消订阅，支持 `computed` 自动派生且无 glitch，并能直接驱动精确变更检测；`BehaviorSubject` 需要 `async` 管道或手动订阅管理，派生要组合操作符，更适合异步事件流。

2. **ReplaySubject 内存**：不设上限会怎样？
   - **答**：`ReplaySubject` 默认缓存所有历史值，长期运行的流会使缓冲区无限增长导致内存泄漏，且新订阅者会一次性收到大量过期值；应指定 `bufferSize`（和可选的 `windowTime`）。

3. **Subject 完成后再订阅**：会收到什么？
   - **答**：普通 `Subject` 和 `BehaviorSubject` 只会立即收到 `complete` 通知，`ReplaySubject` 会先重放缓冲的值再 complete，`AsyncSubject` 会收到最后一个值再 complete；若以 error 结束则所有类型都直接收到该错误。

**要点：**

1. **Subject 无记忆，Behavior 有当前值，Replay 有历史**。

2. **对外 asObservable**。

3. **状态优先 signal，事件用 Subject**。

---

### 125. switchMap / mergeMap / concatMap / exhaustMap

**频率：** 高

**题目：** 四个高阶映射操作符的区别是什么？分别举一个 Angular 中的典型使用场景。

**方案：**

1. **switchMap**：新值到来时**取消**上一个内部 Observable，只保留最新；适合搜索联想、路由参数变化加载详情。

2. **mergeMap**：**并行**执行所有内部 Observable，结果交错到达；适合互不依赖的批量操作（如并发上传），可用第二个参数限制并发数。

3. **concatMap**：**排队串行**，前一个完成才执行下一个，保证顺序；适合按顺序保存、队列写操作。

4. **exhaustMap**：内部 Observable 进行中时**忽略**新值；适合防重复提交的登录按钮、刷新 token。

```ts
save$ = new Subject<Form>();
constructor() {
  this.save$.pipe(exhaustMap(f => this.api.save(f)), takeUntilDestroyed()).subscribe();
  this.route.paramMap.pipe(switchMap(p => this.api.get(p.get('id')!))).subscribe(d => this.data.set(d));
}
```

**演进：**

1. **RxJS 7**：`flatMap` 别名移除，统一使用 `mergeMap`。

2. **signal 时代**：`resource` 内建「参数变化取消旧请求」，相当于 switchMap 语义，但复杂竞态策略仍需 RxJS。

**面试追问：**

1. **switchMap 用于保存**：为什么可能丢数据？
   - **答**：`switchMap` 在新值到来时取消上一次内部 Observable，取消 HTTP 只是不再等待响应，请求可能已到达服务端或被真正中断，导致前一次保存丢失或结果不可知；保存应使用 `concatMap`（保证顺序）或 `exhaustMap`（忽略重复提交）。

2. **mergeMap 并发上限**：如何控制最多 3 个并发？
   - **答**：`mergeMap` 第二个参数是并发数：`mergeMap(id => this.http.get(url(id)), 3)`，超过 3 个的内部 Observable 会排队等待，适合批量请求限流。

3. **exhaustMap vs 按钮 disabled**：各自优缺点。
   - **答**：`exhaustMap` 在数据流层面忽略进行中的重复触发，可靠且对所有触发源（快捷键、多个按钮）生效，但用户看不到反馈；`disabled` 按钮提供明确的视觉反馈，但依赖正确管理状态且只防按钮本身，最佳实践是两者结合。

**要点：**

1. **switch 取消旧，merge 并行，concat 排队，exhaust 忽略新**。

2. **读用 switch，写用 concat/exhaust**。

3. **选错会导致竞态或数据丢失**。

---

### 126. 取消订阅与内存泄漏：takeUntilDestroyed

**频率：** 高

**题目：** Angular 中哪些订阅需要手动取消？`takeUntilDestroyed` 相比传统 `takeUntil(destroy$)` 有什么优势？

**方案：**

1. **需要取消的**：无限流——`interval`、`fromEvent`、Store/Subject 状态流、`valueChanges`、WebSocket；组件销毁后继续回调会泄漏内存并操作已销毁视图。

2. **一般无需取消的**：`HttpClient` 请求（完成即结束）、`ActivatedRoute` 的 observable（路由器会清理）、`async` 管道与 `toSignal`（自动管理）。但 HTTP 请求进行中离开页面，取消可以避免无效回调。

3. **takeUntilDestroyed()**：在注入上下文中自动拿到 `DestroyRef`，无需声明 `destroy$` Subject 和 `ngOnDestroy`；在其他位置需传入 `destroyRef`。

4. **操作符位置**：应放在 `pipe` 最后，避免后面的 `switchMap` 等内部订阅逃逸。

```ts
private destroyRef = inject(DestroyRef);
constructor() { interval(1000).pipe(takeUntilDestroyed()).subscribe(t => this.tick.set(t)); }
ngOnInit() { this.form.valueChanges.pipe(takeUntilDestroyed(this.destroyRef)).subscribe(v => this.save(v)); }
```

**演进：**

1. **v16 DestroyRef + takeUntilDestroyed**：取代 `destroy$` 样板代码。

2. **声明式优先**：`async` 管道、`toSignal` 让大多数组件根本不需要手动 `subscribe`。

**面试追问：**

1. **takeUntil 放错位置**：放在 switchMap 之前会怎样？
   - **答**：`takeUntil` 只能结束它上游的部分，放在 `switchMap` 之前时，组件销毁后外层源虽被取消，但已经创建的内部 Observable（如长轮询、WebSocket）仍在运行造成泄漏；应把 `takeUntil`/`takeUntilDestroyed` 放在管道最后。

2. **服务中的订阅**：root 服务里的订阅何时需要清理？
   - **答**：root 服务与应用同生命周期，订阅应用级的长期流通常不需清理；但若服务为每个调用者/组件创建订阅（如在方法内 subscribe 无限流）则会累积泄漏，需由调用方管理或返回 Observable 让消费者订阅，SSR 下也需随应用销毁清理。

3. **如何排查泄漏**：Chrome Memory 快照中如何发现 Detached DOM？
   - **答**：进入并离开可疑页面多次后在 Memory 面板拍堆快照，在类过滤器中搜索 `Detached`，查看分离的 DOM 节点及其 Retainers 链，若被订阅回调、事件监听或组件实例引用，即可定位泄漏源；对比前后两次快照的增量更直观。

**要点：**

1. **无限流必须取消**。

2. **takeUntilDestroyed 放最后**。

3. **声明式订阅优先**。

---

### 127. async 管道

**频率：** 中

**题目：** `async` 管道做了哪些事？为什么说它是 OnPush 组件的最佳搭档？

**方案：**

1. **自动订阅/取消**：在视图创建时订阅 Observable/Promise，组件销毁或引用变化时自动取消，杜绝泄漏。

2. **触发更新**：每次发射新值时内部调用 `markForCheck()`，所以 OnPush 组件无需手动处理。

3. **避免多次订阅**：同一个冷 Observable 在模板中多次 `| async` 会多次订阅（发多次请求）；用 `@if (data$ | async; as data)` 或 `@let` 只订阅一次。

4. **初始值为 null**：首次渲染前未发射时返回 `null`，模板需处理空状态。

```html
@let user = user$ | async;
@if (user) { <h2>{{ user.name }}</h2> <p>{{ user.email }}</p> } @else { <app-skeleton /> }
```

**演进：**

1. **@let（v18.1）**：解决多处使用同一 async 结果的老问题，替代 `*ngIf="x$ | async as x"` 技巧。

2. **toSignal 竞争**：新代码中更多使用 `toSignal`，模板直接 `user()`，类型不再带 `null` 联合（配合 `initialValue`）。

**面试追问：**

1. **方法返回 Observable**：`getData() | async` 为什么会无限请求？
   - **答**：每次变更检测都会调用 `getData()` 返回一个新的 Observable，`async` 管道发现引用变化就取消旧订阅并订阅新的，触发新请求，请求返回又触发变更检测，形成循环；应在字段中保存 Observable 或用 signal。

2. **错误处理**：async 管道遇到错误会怎样？
   - **答**：`async` 管道不处理错误，会把错误重新抛出到控制台（ErrorHandler），并且流在出错后终止，界面停留在最后的值；应在源上用 `catchError` 转换为可展示的错误状态。

3. **async vs toSignal**：各自适用场景。
   - **答**：`async` 管道适合模板中直接消费 Observable 且只在模板使用的场景，订阅随视图自动管理；`toSignal` 适合需要在 TS 中读取当前值、参与 `computed` 派生或多处共享的场景，并天然契合 zoneless，新代码更推荐 `toSignal`。

**要点：**

1. **自动订阅与清理**。

2. **内部 markForCheck**：OnPush 友好。

3. **避免同一流多次 async**。

---

### 128. RxJS 错误处理与重试

**频率：** 中

**题目：** 在 RxJS 中如何优雅地处理 HTTP 错误并实现带退避的重试？为什么错误会让流「死掉」？

**方案：**

1. **错误即终止**：Observable 发出 `error` 后即终止，后续值不会再到达；如果错误发生在外层流（如 `fromEvent` 的点击流），整个交互失效。

2. **catchError 位置**：在 `switchMap` **内部**对内层 Observable `catchError`，返回兜底值（`of(null)` 或 `EMPTY`），保证外层流存活。

3. **retry 配置**：RxJS 7 `retry({ count: 3, delay: (err, i) => timer(2 ** i * 500) })` 实现指数退避，并可根据状态码决定是否重试（4xx 不重试）。

4. **分层**：拦截器做全局处理（401 跳登录、通知），组件做局部 UI 兜底。

```ts
search$.pipe(switchMap(q => this.api.search(q).pipe(
  retry({ count: 2, delay: (e: HttpErrorResponse, i) => e.status >= 500 ? timer(i * 1000) : throwError(() => e) }),
  catchError(() => { this.error.set('搜索失败'); return of([]); }))))
```

**演进：**

1. **retryWhen 废弃**：RxJS 7 用 `retry` 的配置对象替代。

2. **resource 的 error()**：signal 化的加载 API 把错误作为状态暴露，模板直接 `@if (res.error())`。

**面试追问：**

1. **catchError 放外层**：会有什么后果？
   - **答**：错误会让外层流终止，`catchError` 返回的替代流也只发一次就完成，后续事件（如搜索框输入、按钮点击）不再被处理；应把 `catchError` 放在 `switchMap` 等内层 Observable 中，只让单次请求失败。

2. **非幂等请求重试**：POST 重试的风险？
   - **答**：POST 不是幂等的，请求可能已在服务端处理成功只是响应超时或丢失，重试会造成重复下单/扣款；应只对 GET 或带幂等键（Idempotency-Key）的请求重试，并限定只对网络错误/5xx 重试。

3. **finalize**：如何保证 loading 状态一定被重置？
   - **答**：在管道中使用 `finalize(() => this.loading.set(false))`，它在流完成、出错或被取消订阅时都会执行，相比在 `next`/`error` 回调中分别重置更可靠，尤其能覆盖 `switchMap` 取消的情况。

**要点：**

1. **错误终止流**。

2. **catchError 放内层**。

3. **retry 带退避、区分状态码**。

---

### 129. 冷热 Observable 与 shareReplay

**频率：** 中

**题目：** 冷 Observable 和热 Observable 的区别是什么？如何用 `shareReplay` 缓存 HTTP 结果，有哪些坑？

**方案：**

1. **冷**：每个订阅者独立触发生产者执行，如 `HttpClient` 请求、`of`、`interval`——两个订阅就是两个请求。

2. **热**：生产者独立于订阅存在、多个订阅者共享，如 `Subject`、`fromEvent`、路由事件；晚订阅者错过之前的值。

3. **shareReplay**：把冷流变热并缓存最近 n 个值，常用于缓存配置/字典数据：`shareReplay({ bufferSize: 1, refCount: true })`。

4. **坑**：`refCount: false`（默认）时即使所有订阅者取消，源也不会被取消，可能导致泄漏；错误不会被缓存（会重新订阅）；缓存无失效机制，需结合刷新 Subject。

```ts
@Injectable({ providedIn: 'root' })
export class ConfigService {
  readonly config$ = inject(HttpClient).get<Config>('/api/config').pipe(shareReplay({ bufferSize: 1, refCount: false }));
}
```

**演进：**

1. **share 配置化**：RxJS 7 `share({ connector, resetOnRefCountZero })` 统一多播配置，取代 `publish`/`refCount` 等已废弃操作符。

2. **signal 缓存**：服务中用 `toSignal` 或 `resource` 持有一次加载结果，也能实现共享。

**面试追问：**

1. **refCount true/false 的取舍**：一次性配置 vs 实时流。
   - **答**：`refCount: false`（默认）即使没有订阅者也保持源订阅和缓存，适合一次性配置这类需全局缓存的请求；`refCount: true` 在订阅者归零时取消源订阅，适合 WebSocket、轮询等实时流，避免泄漏和无用的后台连接。

2. **缓存失效**：如何实现「手动刷新」？
   - **答**：用一个刷新触发器驱动：`refresh$ = new BehaviorSubject<void>(undefined); data$ = refresh$.pipe(switchMap(() => http.get(url)), shareReplay(1))`，调用 `refresh$.next()` 即重新请求并更新缓存；signal 场景下可直接用 `resource.reload()`。

3. **share vs shareReplay**：区别？
   - **答**：`share()` 只共享订阅、不缓存，迟到的订阅者收不到已发出的值，订阅者归零时会重置；`shareReplay(n)` 额外缓存最后 n 个值重放给迟到者，并默认在订阅者归零后仍保持源订阅。

**要点：**

1. **冷流按订阅执行，热流共享**。

2. **shareReplay 缓存最近值**。

3. **注意 refCount 与失效策略**。

---

<!-- #endregion -->

<!-- #region Angular · 五、路由与表单 (130–138) -->

### 130. 路由懒加载 loadComponent / loadChildren

**频率：** 高

**题目：** 在 standalone 时代如何配置路由懒加载？懒加载对 bundle 和依赖注入有什么影响？

**方案：**

1. **loadComponent**：懒加载单个 standalone 组件，`{ path: 'about', loadComponent: () => import('./about').then(m => m.About) }`；若组件是 `default export`，可省略 `.then`。

2. **loadChildren**：懒加载一组子路由（`Routes` 数组文件），替代旧的懒加载 NgModule。

3. **分包**：构建器为每个动态 `import()` 生成独立 chunk，首屏只加载主包，访问时再拉取；共享依赖会被提取为公共 chunk。

4. **DI 影响**：带 `providers` 的懒加载路由会创建子环境注入器，内部服务实例与 root 隔离。

```ts
export const routes: Routes = [
  { path: '', loadComponent: () => import('./home/home') },
  { path: 'admin', canMatch: [adminGuard], providers: [AdminApi], loadChildren: () => import('./admin/admin.routes') },
];
bootstrapApplication(App, { providers: [provideRouter(routes, withComponentInputBinding())] });
```

**演进：**

1. **v14 loadComponent**：standalone 组件可直接懒加载，不再需要包装模块。

2. **v15 provideRouter + default export**：函数式路由配置与默认导出简化。

3. **@defer 补充**：路由级之外，v17 `@defer` 提供组件级懒加载。

**面试追问：**

1. **canMatch vs canActivate**：无权限时为什么 `canMatch` 能避免下载 chunk？
   - **答**：`canMatch` 在路由匹配阶段执行，返回 false 时该路由视为不匹配，路由器不会去调用 `loadComponent`/`loadChildren`，chunk 就不会被下载（还可回退匹配其他路由）；`canActivate` 则在匹配并加载之后才执行。

2. **chunk 命名**：如何在构建产物中识别各路由 chunk？
   - **答**：开发构建默认启用命名 chunk（`namedChunks`），产物文件名带上来源文件名（如 `chunk-admin-routes-XXXX.js`），生产中可在 `angular.json` 开启 `namedChunks` 或用 `ng build --stats-json` 结合 esbuild bundle analyzer/source-map-explorer 分析各 chunk 内容。

3. **懒加载失败**：部署新版本后旧 chunk 404 如何处理？
   - **答**：旧页面引用的带哈希 chunk 在新部署后被删除导致 `ChunkLoadError`；应在服务端保留前几个版本的静态资源，并在前端通过 `SwUpdate.versionUpdates` 或全局 `ErrorHandler`/路由 `NavigationError` 捕获加载失败后提示刷新或自动 `location.reload()`。

**要点：**

1. **loadComponent 单组件，loadChildren 子路由**。

2. **每个 import() 一个 chunk**。

3. **路由 providers 创建子注入器**。

---

### 131. 函数式路由守卫

**频率：** 高

**题目：** Angular 有哪些路由守卫？函数式守卫怎么写，返回 `UrlTree` 有什么好处？

**方案：**

1. **守卫类型**：`canActivate`（能否进入）、`canActivateChild`、`canDeactivate`（能否离开，如未保存提示）、`canMatch`（路由是否参与匹配，可用于按角色加载不同组件）、`resolve`（预取数据）。

2. **函数式写法**：`CanActivateFn = (route, state) => ...`，内部用 `inject()` 获取服务，可返回 `boolean | UrlTree | RedirectCommand` 或其 Observable/Promise。

3. **返回 UrlTree**：比 `router.navigate()` 后返回 `false` 更好——由路由器统一处理重定向，避免竞态和多次导航。

4. **可参数化**：守卫工厂函数 `roleGuard('admin')` 返回 `CanActivateFn`，复用性强。

```ts
export const authGuard: CanActivateFn = (_r, state) => {
  const auth = inject(AuthService);
  return auth.isLoggedIn() ? true : inject(Router).createUrlTree(['/login'], { queryParams: { returnUrl: state.url } });
};
export const roleGuard = (role: string): CanMatchFn => () => inject(AuthService).hasRole(role);
```

**演进：**

1. **v14.2/v15 函数式守卫**：v15.2 起官方推荐函数式，类守卫可用 `mapToCanActivate` 适配。

2. **RedirectCommand（v18）**：守卫可返回带导航选项（如 `skipLocationChange`）的重定向。

**面试追问：**

1. **canDeactivate 实现**：如何提示「有未保存修改」？
   - **答**：定义 `CanDeactivateFn<HasUnsaved>`：`(component) => component.hasUnsavedChanges() ? confirm('有未保存修改，确定离开？') : true`，也可返回 Observable/Promise 弹出自定义对话框；浏览器刷新/关闭标签需额外监听 `beforeunload`。

2. **守卫执行顺序**：多个守卫并行还是串行？
   - **答**：同一路由上的多个守卫会并发执行，但路由器按数组声明顺序处理结果，排在前面的守卫返回 `false`/`UrlTree` 优先生效；需要严格串行（如先登录再查权限）时应合并为一个守卫或在守卫内用 `concatMap` 编排。

3. **守卫是安全措施吗**：为什么后端必须再做鉴权？
   - **答**：不是，守卫运行在客户端，用户可以修改 JS、直接调用 API 绕过路由，它只是用户体验层面的导航控制；真正的鉴权必须在后端对每个 API 请求校验身份和权限。

**要点：**

1. **五类守卫各司其职**。

2. **函数式 + inject 是现代写法**。

3. **重定向返回 UrlTree**。

---

### 132. Resolver 与路由数据绑定到输入

**频率：** 中

**题目：** Resolver 解决什么问题、有何缺点？`withComponentInputBinding` 如何简化路由数据获取？

**方案：**

1. **Resolver**：导航激活前预取数据，数据就绪后才渲染组件，避免页面出现空状态；函数式写法 `ResolveFn<T>`。

2. **缺点**：resolver 未完成时页面「卡住」不跳转，用户无反馈；数据请求失败需要在 resolver 内处理，否则导航取消。慢接口应考虑在组件内加载并展示骨架屏。

3. **withComponentInputBinding()**：把路由参数、查询参数、`data` 与 resolver 结果自动绑定到组件同名 `input()`，组件无需注入 `ActivatedRoute`。

4. **全局 loading**：监听 `Router.events` 的 `NavigationStart/End` 显示顶部进度条，弥补 resolver 等待体验。

```ts
export const productResolver: ResolveFn<Product> = route => inject(ProductApi).get(route.paramMap.get('id')!);
// { path: 'product/:id', component: ProductPage, resolve: { product: productResolver } }
export class ProductPage { id = input.required<string>(); product = input.required<Product>(); }
```

**演进：**

1. **v16 输入绑定**：`withComponentInputBinding` 引入，配合信号输入（v17.1）更加简洁。

2. **趋势**：越来越多团队用 `resource`/`httpResource` + 路由参数输入在组件内加载，替代 resolver。

**面试追问：**

1. **resolver 报错**：如何重定向到错误页？
   - **答**：在 resolver 中用 `catchError` 捕获，注入 `Router` 后返回 `RedirectCommand`（v18+）如 `return of(new RedirectCommand(router.parseUrl('/error')))`，或返回 `EMPTY` 取消导航后再手动跳转；也可通过 `withNavigationErrorHandler` 统一处理。

2. **参数变化**：同一路由仅参数变化时 resolver 是否重跑（`runGuardsAndResolvers`）？
   - **答**：会，默认 `runGuardsAndResolvers: 'paramsChange'` 在路径参数变化时重跑 resolver（组件实例被复用），但仅 query 参数变化不会重跑；需要时可设为 `'paramsOrQueryParamsChange'`、`'always'` 或自定义函数。

3. **输入命名冲突**：路由参数与 query 参数同名时谁优先？
   - **答**：`withComponentInputBinding()` 按优先级合并，路由 resolver 的 `data`/静态 data 优先于路径参数，路径参数又优先于 query 参数，因此同名时 path param 覆盖 query param；应避免同名以减少歧义。

**要点：**

1. **resolver 预取但阻塞导航**。

2. **输入绑定免注入 ActivatedRoute**。

3. **慢请求优先骨架屏**。

---

### 133. 读取路由参数的几种方式

**频率：** 中

**题目：** 获取路由参数有 `snapshot`、`paramMap` Observable、输入绑定几种方式，各自适用什么场景？

**方案：**

1. **snapshot**：`route.snapshot.paramMap.get('id')` 读取一次；如果组件**被复用**（如从 `/user/1` 跳到 `/user/2`，路由配置相同），组件不会重建，snapshot 不会更新——常见 bug。

2. **paramMap Observable**：`route.paramMap.pipe(switchMap(...))` 能响应同一组件内的参数变化，并自动取消旧请求。

3. **输入绑定**：开启 `withComponentInputBinding()` 后用 `id = input<string>()`，参数变化时 signal 自动更新，最简洁。

4. **其他来源**：`queryParamMap`（查询参数）、`fragment`、`data`（静态数据）、父路由参数需 `paramsInheritanceStrategy: 'always'` 或访问 `route.parent`。

```ts
id = input.required<string>();             // 方式 3
user = httpResource<User>(() => `/api/users/${this.id()}`);
// 方式 2：inject(ActivatedRoute).paramMap.pipe(map(p => p.get('id')), switchMap(...))
```

**演进：**

1. **params → paramMap（v4）**：`ParamMap` 提供 `get/getAll/has`，处理多值参数更安全。

2. **v16 输入绑定**：路由参数成为组件 API 的一部分，测试更容易。

**面试追问：**

1. **组件复用**：如何验证同组件参数切换时组件是否重建？
   - **答**：在构造函数或 `ngOnInit`/`ngOnDestroy` 中打日志（或用 DevTools 断点），切换参数时若没有再次触发说明组件被复用；默认路由器在同一路由配置仅参数变化时复用组件，因此需订阅 `paramMap` 或用 signal 输入响应变化。

2. **自定义 RouteReuseStrategy**：什么场景下要用？
   - **答**：在需要缓存页面状态的场景，如列表页跳详情后返回需保留滚动位置、筛选条件和已加载数据（类似 keep-alive），或多标签页切换不重建组件；也可用于强制同路由参数变化时重建组件，但要注意分离视图的内存管理。

3. **查询参数更新**：如何只修改一个 query 参数并保留其他（`queryParamsHandling: 'merge'`）？
   - **答**：调用 `router.navigate([], { relativeTo: this.route, queryParams: { page: 2 }, queryParamsHandling: 'merge' })`，`merge` 会把新值合并进现有 query 参数，传 `null` 可删除某个参数，配合 `replaceUrl: true` 避免污染历史记录。

**要点：**

1. **snapshot 不响应复用场景**。

2. **Observable 或输入绑定可响应变化**。

3. **父参数需继承策略**。

---

### 134. 预加载策略

**频率：** 低

**题目：** Angular 路由的预加载策略有哪些？如何实现只预加载标记为重要的路由？

**方案：**

1. **NoPreloading（默认）**：懒加载路由只在访问时下载。

2. **PreloadAllModules**：首屏完成后在空闲时预加载所有懒加载路由，适合中小型应用；但大型应用会浪费带宽，影响移动端。

3. **自定义策略**：实现 `PreloadingStrategy.preload(route, load)`，根据 `route.data?.preload` 或网络状况（`navigator.connection.saveData`）决定是否加载。

4. **注意**：`canMatch` 拒绝的路由不会被预加载；预加载只下载代码，不会实例化组件。

```ts
@Injectable({ providedIn: 'root' })
export class SelectivePreload implements PreloadingStrategy {
  preload(route: Route, load: () => Observable<unknown>) { return route.data?.['preload'] ? load() : of(null); }
}
provideRouter(routes, withPreloading(SelectivePreload));
```

**演进：**

1. **withPreloading（v14+）**：函数式路由配置的一部分。

2. **@defer 预取**：v17 `@defer (on viewport; prefetch on idle)` 提供组件级预取粒度；社区 `ngx-quicklink` 按链接可见性预加载。

**面试追问：**

1. **预加载与 SSR**：服务端渲染时是否预加载？
   - **答**：不会，预加载由路由器在浏览器端导航完成后触发，服务端只渲染当前路由所需的 chunk；`PreloadAllModules` 等策略在 SSR 环境下实际不执行，客户端 hydration 后才开始预加载。

2. **基于用户行为**：如何在鼠标悬停时预加载？
   - **答**：实现自定义 `PreloadingStrategy`，维护一个待预加载路由集合，在链接指令的 `mouseenter` 事件中把对应路由标记并触发 `load()`；也可直接用社区库 `ngx-quicklink`（基于视口）或在 hover 时调用 `import()` 预取 chunk。

3. **度量**：如何评估预加载收益？
   - **答**：用 RUM 或 Lighthouse/WebPageTest 对比开启前后的路由切换耗时（INP、导航到渲染完成时间）和首屏指标（LCP、TBT 是否因抢带宽变差），并在 Network 面板观察预加载 chunk 的命中率与额外流量，权衡移动端流量成本。

**要点：**

1. **默认不预加载**。

2. **PreloadAllModules 简单但粗放**。

3. **自定义策略按需预加载**。

---

### 135. 模板驱动表单 vs 响应式表单

**频率：** 高

**题目：** 模板驱动表单和响应式表单的区别是什么？团队项目中你会如何选择？

**方案：**

1. **模板驱动**：`FormsModule` + `ngModel`，表单模型由指令在模板中**隐式创建**、异步建立；写法简单，适合登录、简单设置页。

2. **响应式**：`ReactiveFormsModule`，在组件类中**显式**构建 `FormGroup/FormControl/FormArray`，同步可访问，便于动态增删字段、复杂校验和单元测试。

3. **数据流**：响应式表单通过 `valueChanges`/`statusChanges` Observable 推送变化，适合联动（选国家 → 加载城市）；模板驱动依赖双向绑定。

4. **选择建议**：中大型业务统一使用响应式表单（可测试、强类型）；简单场景可用模板驱动；不要在同一表单混用。

```ts
private fb = inject(NonNullableFormBuilder);
form = this.fb.group({ email: ['', [Validators.required, Validators.email]], tags: this.fb.array<string>([]) });
addTag() { this.form.controls.tags.push(this.fb.control('')); }
```

**演进：**

1. **Typed Forms（v14）**：响应式表单获得完整类型推断。

2. **Signal Forms（v21 实验）**：基于 signal 的新表单 API（`form()` + schema 校验）正在演进，未来可能改变选型。

3. **事件统一流（v18）**：`control.events` 提供值、状态、touched、pristine 的统一事件流。

**面试追问：**

1. **为何模板驱动是异步的**：`ngModel` 在 `ngOnInit` 中立即读值会怎样？
   - **答**：读到的是初始值或 undefined，因为模板驱动表单的 `NgModel` 在指令初始化后通过异步（微任务）注册控件并写入值，以避免 `ExpressionChanged` 错误，`ngOnInit` 时控件和值尚未就绪；应在 `ngAfterViewInit` 后或订阅 `valueChanges` 读取，或改用响应式表单同步访问。

2. **动态表单**：如何根据 JSON schema 生成表单？
   - **答**：用响应式表单：遍历 schema 为每个字段创建 `FormControl`（按规则映射 `Validators`）组成 `FormGroup`/`FormRecord`，模板中用 `@for` 遍历字段配置，再用 `@switch` 按类型渲染对应控件组件并绑定 `[formControlName]`；复杂场景可用 Formly 等库。

3. **setValue vs patchValue**：区别？
   - **答**：`setValue` 要求传入结构与控件树完全一致，缺少或多出字段会抛错，保证完整性；`patchValue` 只更新传入的字段，忽略缺失和多余字段，适合部分更新。

**要点：**

1. **模板驱动隐式、响应式显式**。

2. **复杂场景用响应式**。

3. **关注 Signal Forms 演进**。

---

### 136. 自定义同步与异步校验器

**频率：** 中

**题目：** 如何编写自定义同步校验器、跨字段校验器和异步校验器？异步校验如何避免请求风暴？

**方案：**

1. **同步校验器**：`ValidatorFn = (c: AbstractControl) => ValidationErrors | null`，返回错误对象或 `null`，可用工厂函数参数化。

2. **跨字段校验**：挂在 `FormGroup` 上，从 group 中取多个控件比较（如密码确认、起止日期）。

3. **异步校验器**：`AsyncValidatorFn` 返回 `Observable<ValidationErrors | null>`，校验期间控件状态为 `PENDING`；Observable 必须完成。

4. **防请求风暴**：设置 `updateOn: 'blur'`，或在校验器中 `timer(300).pipe(switchMap(...))`——每次值变化 Angular 会取消上次异步校验订阅，从而实现防抖。

```ts
export const match = (a: string, b: string): ValidatorFn => g =>
  g.get(a)?.value === g.get(b)?.value ? null : { mismatch: true };
export const uniqueName = (api: UserApi): AsyncValidatorFn => c =>
  timer(300).pipe(switchMap(() => api.exists(c.value)), map(e => (e ? { taken: true } : null)), catchError(() => of(null)));
```

**演进：**

1. **函数式校验器**：随 `inject()` 普及，异步校验器可在工厂中 `inject` 服务，而不是实现 `AsyncValidator` 类。

2. **Signal Forms 校验**：v21 实验 API 以 schema 函数声明校验规则（`required(path)`、`validateAsync`），统一同步/异步。

**面试追问：**

1. **异步校验何时执行**：同步校验失败时异步校验还会执行吗？
   - **答**：不会，异步校验器只在所有同步校验通过后才执行，以避免对明显无效的值发起无谓的服务端请求，期间控件状态为 `PENDING`。

2. **错误展示时机**：如何结合 touched/dirty 避免一进来就报错？
   - **答**：模板中以 `control.invalid && (control.touched || control.dirty)` 作为显示条件，并在提交时调用 `form.markAllAsTouched()` 显示所有错误；也可设置 `updateOn: 'blur'` 减少输入过程中的频繁报错。

3. **模板驱动中用自定义校验器**：需要注册什么（`NG_VALIDATORS`）？
   - **答**：需要写一个实现 `Validator` 接口的指令，并在其 providers 中注册 `{ provide: NG_VALIDATORS, useExisting: MyValidatorDirective, multi: true }`（异步用 `NG_ASYNC_VALIDATORS`），`NgModel` 会注入并组合这些校验器。

**要点：**

1. **返回错误对象或 null**。

2. **跨字段校验挂在 group**。

3. **异步校验要防抖并处理错误**。

---

### 137. ControlValueAccessor 自定义表单控件

**频率：** 中

**题目：** 如何让一个自定义组件（如星级评分）支持 `formControlName` 和 `ngModel`？`ControlValueAccessor` 的四个方法分别做什么？

**方案：**

1. **作用**：CVA 是 Forms API 与 DOM/组件之间的桥梁，实现它即可让组件像原生 input 一样接入任何表单。

2. **四个方法**：`writeValue(v)`——模型 → 视图；`registerOnChange(fn)`——保存回调，值变化时调用 fn 通知表单；`registerOnTouched(fn)`——失焦时调用；`setDisabledState(d)`——可选，响应禁用。

3. **注册**：通过 `NG_VALUE_ACCESSOR` 多提供者 + `useExisting` + `forwardRef` 注册到组件自身。

4. **校验一体化**：还可以实现 `Validator` 并注册 `NG_VALIDATORS`，让控件自带校验。

```ts
@Component({ selector: 'app-rating', template: `@for (s of [1,2,3,4,5]; track s) { <button (click)="set(s)" (blur)="onTouched()" [disabled]="disabled()">{{ s <= value() ? '★' : '☆' }}</button> }`,
  providers: [{ provide: NG_VALUE_ACCESSOR, useExisting: forwardRef(() => Rating), multi: true }] })
export class Rating implements ControlValueAccessor {
  value = signal(0); disabled = signal(false);
  onChange = (_: number) => {}; onTouched = () => {};
  writeValue(v: number) { this.value.set(v ?? 0); }
  registerOnChange(fn: any) { this.onChange = fn; } registerOnTouched(fn: any) { this.onTouched = fn; }
  setDisabledState(d: boolean) { this.disabled.set(d); }
  set(v: number) { this.value.set(v); this.onChange(v); }
}
```

**演进：**

1. **v15 setDisabledState 行为调整**：总是在挂载时调用 `setDisabledState`（可通过 `callSetDisabledState` 配置）。

2. **Signal Forms**：新 API 中自定义控件只需暴露 `value = model()` 等约定的信号属性，CVA 样板大幅减少。

**面试追问：**

1. **writeValue 中调用 onChange**：为什么不应该？
   - **答**：`writeValue` 是模型写入视图的方向，此时调用 `onChange` 会把同一值回写模型，导致表单被误标为 dirty、触发多余的 `valueChanges`，甚至形成循环更新；`onChange` 只应在用户交互时调用。

2. **获取外部 NgControl**：如何在组件内读取错误状态（注入 `NgControl` 并手动设置 valueAccessor）？
   - **答**：不再通过 `NG_VALUE_ACCESSOR` provider 注册（否则循环依赖），改为在构造中 `const ngControl = inject(NgControl, { self: true, optional: true })` 并设置 `ngControl.valueAccessor = this`，之后即可读取 `ngControl.control.errors`、`touched` 等状态。

3. **与 model() 对比**：只要 `[(value)]` 时还需要 CVA 吗？
   - **答**：不需要，`model()` 足以支持 `[(value)]` 双向绑定且更简单；但若要与 `formControl`/`formControlName`/`ngModel` 集成（校验、touched/dirty、disabled 状态），仍需实现 CVA。

**要点：**

1. **CVA 是表单与控件的桥梁**。

2. **四方法：写入、变更、触碰、禁用**。

3. **NG_VALUE_ACCESSOR + useExisting 注册**。

---

### 138. Typed Forms 强类型表单

**频率：** 中

**题目：** Angular 14 的 Typed Forms 带来了什么？`NonNullableFormBuilder` 和 `getRawValue()` 解决了什么问题？

**方案：**

1. **类型推断**：`new FormControl('')` 推断为 `FormControl<string | null>`，`form.value` 和 `form.controls.x` 都有精确类型，拼写错误在编译期发现。

2. **为什么有 null**：`reset()` 默认把值重置为 `null`；使用 `{ nonNullable: true }` 或 `NonNullableFormBuilder` 后 reset 回初始值，类型去掉 `null`。

3. **value vs getRawValue**：`form.value` 不包含 disabled 控件，因此类型为 `Partial<...>`；`getRawValue()` 包含全部字段，类型完整。

4. **动态键**：`FormRecord<FormControl<boolean>>` 用于键不固定的场景；`UntypedFormGroup` 用于渐进迁移。

```ts
interface Profile { name: FormControl<string>; age: FormControl<number | null>; }
form = new FormGroup<Profile>({ name: new FormControl('', { nonNullable: true }), age: new FormControl<number | null>(null) });
save() { const v = this.form.getRawValue(); /* { name: string; age: number | null } */ }
```

**演进：**

1. **v14 引入**：升级时自动迁移为 `UntypedFormControl` 等以保持兼容。

2. **v18 统一事件**：`control.events` 带类型的事件流。

3. **Signal Forms（v21 实验）**：以 signal 模型直接推导表单类型，进一步简化。

**面试追问：**

1. **为什么 value 是 Partial**：disabled 控件的影响。
   - **答**：因为被禁用的控件会从 `form.value` 中排除，类型系统无法在编译期知道哪些字段被禁用，所以每个字段都标为可选；需要包含禁用字段的完整值时使用 `getRawValue()`，它返回非 Partial 类型。

2. **迁移策略**：大项目从 Untyped 渐进迁移的步骤？
   - **答**：升级时 `ng update` 会自动把现有表单改为 `UntypedFormGroup`/`UntypedFormControl` 保证编译通过，然后按模块逐步替换为带类型的 `FormGroup`，优先用 `NonNullableFormBuilder`（`fb.nonNullable`）避免 `null` 类型，借助编译错误修复不一致的访问。

3. **FormArray 类型**：如何声明元素类型？
   - **答**：用泛型声明元素控件类型，如 `FormArray<FormControl<string>>` 或 `FormArray<FormGroup<{ name: FormControl<string> }>>`，通常由初始化值自动推断；`at(i)` 和 `value` 都会得到对应类型。

**要点：**

1. **编译期类型安全**。

2. **nonNullable 去掉 null**。

3. **完整值用 getRawValue**。

---

<!-- #endregion -->

<!-- #region Angular · 六、HTTP 与性能 (139–143) -->

### 139. HttpClient 与函数式拦截器

**频率：** 高

**题目：** 如何用函数式拦截器实现统一加 token、401 刷新、全局错误处理？拦截器链的顺序是怎样的？

**方案：**

1. **配置**：`provideHttpClient(withInterceptors([authInterceptor, errorInterceptor]), withFetch())`；拦截器是 `HttpInterceptorFn = (req, next) => Observable<HttpEvent>`。

2. **不可变请求**：`HttpRequest` 不可变，需 `req.clone({ setHeaders: {...} })` 修改后交给 `next(req)`。

3. **顺序**：请求按数组顺序依次经过，响应按**相反顺序**返回（洋葱模型）；认证类放前，日志/计时放外层。

4. **401 刷新**：`catchError` 捕获 401 → 调用刷新接口（用共享 Observable 防止并发多次刷新）→ 用新 token 重放请求；刷新接口自身要跳过拦截。`HttpContext` 可给单个请求打标记（如跳过 loading）。

```ts
export const authInterceptor: HttpInterceptorFn = (req, next) => {
  const token = inject(AuthService).token();
  return next(token ? req.clone({ setHeaders: { Authorization: `Bearer ${token}` } }) : req);
};
export const errorInterceptor: HttpInterceptorFn = (req, next) => {
  const router = inject(Router); // 必须在同步注入上下文中取
  return next(req).pipe(catchError((e: HttpErrorResponse) => { if (e.status === 401) router.navigate(['/login']); return throwError(() => e); }));
};
```

**演进：**

1. **v15 函数式拦截器**：取代 `HTTP_INTERCEPTORS` 类拦截器（仍可用 `withInterceptorsFromDi()` 兼容）。

2. **withFetch（v17）**：使用 Fetch API，SSR 推荐；v18 起 `HttpClientModule` 废弃，统一 `provideHttpClient()`。

**面试追问：**

1. **catchError 中 inject**：为什么 `inject(Router)` 必须在拦截器函数体同步部分调用，而不能写在 `catchError` 回调里？
   - **答**：函数式拦截器只在其同步执行期间处于注入上下文，`catchError` 回调在响应返回时异步执行，此时已离开注入上下文，调用 `inject()` 会抛 NG0203；所以应在函数体顶部先注入 `const router = inject(Router)`，回调中通过闭包使用。

2. **并发 401**：多个请求同时 401 如何只刷新一次？
   - **答**：用一个共享的刷新状态：第一个 401 触发刷新并把结果存成共享 Observable（`shareReplay(1)`）或 `BehaviorSubject`，后续 401 请求等待同一个刷新完成（`filter`+`take(1)`），拿到新 token 后用 `switchMap` 克隆请求重试，刷新失败则统一登出。

3. **HttpContext**：如何实现某个请求不显示全局 loading？
   - **答**：定义 `const SKIP_LOADING = new HttpContextToken<boolean>(() => false)`，请求时传 `{ context: new HttpContext().set(SKIP_LOADING, true) }`，拦截器中 `req.context.get(SKIP_LOADING)` 为 true 则跳过 loading 计数；这种元数据不会作为请求头发送。

**要点：**

1. **函数式拦截器 + provideHttpClient**。

2. **clone 修改请求，洋葱顺序**。

3. **401 刷新需防并发**。

---

### 140. 列表渲染性能：@for track 与 trackBy

**频率：** 高

**题目：** 大列表渲染卡顿时你会怎么优化？`track` 表达式如何影响 DOM 复用？

**方案：**

1. **track 的作用**：Angular 用 track 返回的键比较新旧列表，键相同复用 DOM 与组件实例，只移动/增删差异项；没有稳定键时（如每次 HTTP 返回新对象）会销毁重建全部 DOM。

2. **选择键**：使用业务唯一 id（`track item.id`）；`track $index` 仅适合静态、不重排的列表；`track item` 在不可变数据下引用每次变化会失效。

3. **配合 OnPush**：列表项组件 OnPush + 不可变数据，只有变化的项重新检查。

4. **超大列表**：使用 CDK `cdk-virtual-scroll-viewport` 虚拟滚动，只渲染可视区域；或分页/增量渲染。

```html
<cdk-virtual-scroll-viewport itemSize="48" class="h-96">
  <div *cdkVirtualFor="let row of rows(); trackBy: trackById">{{ row.name }}</div>
</cdk-virtual-scroll-viewport>
@for (row of rows(); track row.id) { <app-row [row]="row" /> }
```

**演进：**

1. **trackBy 可选 → track 必填**：v17 `@for` 强制 track，并采用更快的 diff 算法。

2. **开发期提示**：v17+ 当 track 导致整表重建时会在控制台给出性能警告（NG0956）。

**面试追问：**

1. **track $index 导致的 bug**：带输入框的列表删除第一项会发生什么？
   - **答**：删除第一项后，各行按位置复用 DOM，只有绑定的数据下移，但输入框中用户输入的未绑定值（或子组件内部状态）仍留在原 DOM 中，于是看起来是最后一行被删除、输入内容错位到其他项上。

2. **如何验证 DOM 复用**：DevTools 中观察节点是否被替换。
   - **答**：在 Elements 面板中给某个列表项打 `Store as global variable` 或标记一个自定义属性，然后执行增删/重排，若该节点仍存在（`$0.isConnected` 为 true）并带标记说明被复用；也可开启 Rendering 的 Paint flashing 看哪些区域被重绘，或用 DOM 断点监听子树修改。

3. **虚拟滚动的限制**：不定高度项如何处理？
   - **答**：CDK 的 `cdk-virtual-scroll-viewport` 默认 `FixedSizeVirtualScrollStrategy` 要求固定 `itemSize`，不定高度时可用实验性的 `autosize` 策略（`@angular/cdk-experimental`）、自定义 `VirtualScrollStrategy` 测量并缓存实际高度，或使用估算高度的第三方库，也可考虑分页/无限加载替代。

**要点：**

1. **用稳定唯一 id 作 track**。

2. **OnPush + 不可变数据**。

3. **超大列表用虚拟滚动**。

---

### 141. @defer 延迟加载视图

**频率：** 高

**题目：** `@defer` 块是什么？它有哪些触发条件，与路由懒加载有什么区别？

**方案：**

1. **作用**：把模板中一块内容及其依赖的 standalone 组件/指令/管道拆成独立 chunk，满足条件时才下载并渲染，组件级的代码分割。

2. **触发器**：`on idle`（默认）、`on viewport`、`on interaction`、`on hover`、`on immediate`、`on timer(2s)`，以及 `when cond()` 自定义条件；`prefetch on ...` 提前下载但延后渲染。

3. **子块**：`@placeholder (minimum 500ms)` 初始占位、`@loading (after 100ms; minimum 1s)` 加载中、`@error` 失败兜底，参数可避免闪烁。

4. **前提**：被延迟的依赖必须是 standalone 且**不能在同文件其他地方被引用**，否则无法拆包（会被急切加载）。

```html
@defer (on viewport; prefetch on idle) {
  <app-comments [postId]="id()" />
} @placeholder { <div class="h-40">评论区</div> } @loading (after 150ms) { <app-spinner /> } @error { <p>加载失败</p> }
```

**演进：**

1. **v17 引入、v18 稳定**。

2. **增量 hydration（v19 预览、v20 稳定）**：SSR 下 `@defer (hydrate on viewport)` 让服务端已渲染内容延迟激活，减少首屏 JS 执行。

**面试追问：**

1. **为何没有拆包**：组件在 `imports` 中但同时在 `@defer` 外使用的后果？
   - **答**：只有当依赖在组件中仅于 `@defer` 块内使用、且是独立组件并未在文件其他地方被引用时，编译器才能把它拆成单独 chunk；只要在 `@defer` 外的模板中或 TS 中（如 `viewChild(Comp)`）被直接引用，就会被急切打进主包，`@defer` 只延迟渲染不延迟加载。

2. **SEO 影响**：SSR 时 `@defer` 默认渲染 placeholder 还是主内容？
   - **答**：默认 SSR 时 `@defer` 只渲染 `@placeholder`（主内容的触发器不会在服务端触发），所以爬虫可能看不到延迟块内的内容；SEO 关键内容不应放在 `@defer` 中，或使用增量 hydration（`hydrate on ...`）让服务端渲染主内容并延迟 hydration。

3. **与 loadComponent 的选择**：页面级 vs 区块级。
   - **答**：`loadComponent` 用于页面级懒加载，按路由切分代码，导航时才加载整页；`@defer` 用于页面内区块级，按视口、交互、空闲等条件延迟加载非首屏重组件（图表、评论区、编辑器），两者常组合使用。

**要点：**

1. **模板级代码分割**。

2. **丰富触发器 + prefetch**。

3. **依赖须 standalone 且无急切引用**。

---

### 142. 纯管道与非纯管道

**频率：** 中

**题目：** 纯管道和非纯管道的区别是什么？为什么说在模板里调用方法不如用纯管道？

**方案：**

1. **纯管道（默认）**：只有当输入值是**原始值变化或对象引用变化**时才重新执行，结果被缓存；相当于带记忆化的纯函数。

2. **非纯管道**：`pure: false`，每轮变更检测都执行，如内置 `async`、`json`；必须保证非常廉价，否则拖慢每次 CD。

3. **模板方法调用的问题**：`{{ format(price) }}` 每轮 CD 都会执行；改为纯管道 `{{ price | money }}` 只在输入变化时重算，大列表中差异显著。

4. **陷阱**：纯管道对对象内部突变不敏感（`arr.push` 后过滤管道不更新），需不可变更新。

```ts
@Pipe({ name: 'fileSize' })
export class FileSizePipe implements PipeTransform {
  transform(bytes: number, unit: 'KB' | 'MB' = 'KB') { return (bytes / (unit === 'KB' ? 1024 : 1024 ** 2)).toFixed(1) + unit; }
}
```

**演进：**

1. **standalone 管道**：v14 起可直接在组件 imports 中使用。

2. **computed 替代**：v17+ 组件内派生数据可用 `computed`，同样有缓存且不受模板位置限制，纯管道更适合跨组件复用的格式化。

**面试追问：**

1. **过滤/排序管道**：Angular 为何不提供内置 filter/orderBy 管道？
   - **答**：过滤/排序需要感知数组内部变化，只能做成非纯管道，每次变更检测都重新计算，在大列表上性能很差，压缩工具也可能破坏按属性名排序；官方建议在组件中用 `computed` 预先计算好过滤排序结果。

2. **非纯管道的缓存**：如何手动做缓存（`async` 管道内部实现）？
   - **答**：在管道实例中保存上一次的输入引用和结果，`transform` 时若输入未变就直接返回缓存值；`async` 管道正是如此，它记住当前订阅的对象和最新值，引用不变时只返回 `_latestValue`，仅在引用变化时重新订阅，新值到来时 `markForCheck`。

3. **管道中注入服务**：可以吗，注意什么（如 i18n 切换语言）？
   - **答**：可以，管道支持依赖注入；但纯管道只在输入变化时重算，切换语言等服务内部状态变化时不会更新，需要设为 `pure: false`（并自行缓存）、把语言作为额外参数传入，或让服务暴露 signal 并在管道中读取。

**要点：**

1. **纯管道按引用缓存**。

2. **非纯管道每轮执行**。

3. **模板中用管道/computed 代替方法调用**。

---

### 143. SSR、Hydration 与增量 hydration

**频率：** 中

**题目：** Angular SSR 的工作流程是什么？非破坏性 hydration 与增量 hydration 分别解决了什么问题？

**方案：**

1. **SSR**：服务端运行应用生成 HTML，提升首屏 LCP 与 SEO；`ng new --ssr` 或 `ng add @angular/ssr` 集成，支持 SSG 预渲染与按路由配置渲染模式（`RenderMode.Server/Client/Prerender`）。

2. **非破坏性 hydration**：`provideClientHydration()` 让客户端**复用**服务端 DOM 并挂载事件，而不是销毁重建，消除闪烁与 CLS；要求服务端与客户端 DOM 结构一致（直接操作 DOM 会导致 mismatch）。

3. **事件回放**：`withEventReplay()` 记录 hydration 完成前的用户点击，激活后回放，避免交互丢失。

4. **HTTP 传输缓存**：服务端请求结果序列化到页面，客户端 hydration 时复用，避免重复请求；浏览器 API（`window`、`localStorage`）需用 `isPlatformBrowser` 或 `afterNextRender` 隔离。

```ts
bootstrapApplication(App, { providers: [provideClientHydration(withEventReplay(), withIncrementalHydration()), provideHttpClient(withFetch())] });
// 模板：@defer (hydrate on viewport) { <app-heavy-chart /> }
```

**演进：**

1. **Universal → @angular/ssr（v17）**：SSR 集成进 CLI，v16 引入非破坏性 hydration。

2. **v18 事件回放、v19 增量 hydration 与路由级渲染模式**；v20 增量 hydration 稳定。

**面试追问：**

1. **hydration mismatch 排查**：常见原因有哪些（无效 HTML 嵌套、直接 DOM 操作）？
   - **答**：常见原因有：无效 HTML 嵌套（如 `<p>` 内放 `<div>`、`<table>` 缺 `<tbody>`）被浏览器解析器自动修正导致 DOM 结构不一致；在组件中直接操作 DOM（`innerHTML`、`appendChild`、第三方库）；服务端与客户端渲染内容不同（时间、随机数、`isPlatformBrowser` 分支）；CDN 压缩器删除注释节点。

2. **ngSkipHydration**：何时使用？
   - **答**：当某个组件因直接操作 DOM 或依赖第三方库而无法兼容 hydration 时，作为临时方案在宿主元素上加 `ngSkipHydration`，该组件及子树会在客户端销毁重建；它会损失性能并可能闪烁，应尽快修复根因。

3. **SSR 下的认证**：cookie 如何传到服务端渲染的 HTTP 请求？
   - **答**：服务端发出的 HttpClient 请求不会自动带上浏览器 cookie，需在拦截器中注入 `REQUEST` token（v19+，旧版用 Express 的 `req`）读取原始请求的 `cookie` 头并克隆到出站请求上，且只对自己的 API 域名转发以避免泄露。

**要点：**

1. **SSR 提升首屏与 SEO**。

2. **hydration 复用 DOM，事件回放防丢交互**。

3. **增量 hydration 按需激活**。

---

<!-- #endregion -->

<!-- #region Angular · 七、状态管理、测试与工程化 (144–150) -->

### 144. 用服务 + Signal 做状态管理

**频率：** 高

**题目：** 不引入 NgRx 的情况下，如何用服务 + signal 设计一个可维护的状态层？

**方案：**

1. **私有可写、公开只读**：服务内部 `private state = signal<State>(initial)`，对外暴露 `computed` 选择器或 `asReadonly()`，组件不能直接 set，保证单向数据流。

2. **方法即 action**：所有修改通过语义化方法（`addItem`、`load`）完成，内部用 `update` 做不可变更新，便于追踪与测试。

3. **异步加载**：方法内调用 HttpClient，更新 `loading/error` 状态；或使用 `resource` 让加载状态自动化。

4. **作用域**：全局状态 `providedIn: 'root'`；页面级状态在路由或组件 `providers` 中提供，随页面销毁自动重置。

```ts
@Injectable({ providedIn: 'root' })
export class CartStore {
  private readonly state = signal<{ items: Item[]; loading: boolean }>({ items: [], loading: false });
  readonly items = computed(() => this.state().items);
  readonly total = computed(() => this.items().reduce((s, i) => s + i.price * i.qty, 0));
  add(item: Item) { this.state.update(s => ({ ...s, items: [...s.items, item] })); }
}
```

**演进：**

1. **BehaviorSubject 时代**：v16 前常用 `BehaviorSubject` + `select` 操作符实现「Subject in a Service」。

2. **signal 化**：v17+ signal 替代 BehaviorSubject，同步读取无需订阅；NgRx 也推出 SignalStore 以更结构化的方式封装同一思路。

**面试追问：**

1. **何时升级到 NgRx**：团队规模、调试工具、副作用复杂度的判断标准。
   - **答**：当多人协作需要统一的状态变更约定、需要 Redux DevTools 的时间旅行与 action 日志调试、副作用编排复杂（多步、取消、轮询、乐观更新）、状态跨很多功能共享时升级到 NgRx（或先用 SignalStore 过渡）；小中型应用服务 + signal 通常足够。

2. **状态持久化**：如何用 effect 同步到 localStorage？
   - **答**：在 store 构造中创建 `effect(() => localStorage.setItem(KEY, JSON.stringify(this.state())))`，并在初始化 signal 时从 `localStorage` 读取恢复；SSR 下需用 `isPlatformBrowser` 或 `afterNextRender` 守卫，必要时防抖和做版本号迁移。

3. **测试**：如何测试 store 的 computed？
   - **答**：用 `TestBed.inject(Store)` 获取实例，调用修改状态的方法（或 `set` 底层 signal），然后直接读取 `store.total()` 断言结果；`computed` 读取时同步求值，无需 `fakeAsync` 或变更检测，只有 effect 需要 `TestBed.flushEffects()`（或 `tick()`）。

**要点：**

1. **私有写、公开读**。

2. **方法即 action，不可变更新**。

3. **按作用域提供 store**。

---

### 145. NgRx 核心概念与 SignalStore

**频率：** 中

**题目：** 请讲讲 NgRx Store 的核心概念和数据流。什么场景值得引入 NgRx，SignalStore 又带来了什么？

**方案：**

1. **数据流**：组件 `dispatch(action)` → **reducer**（纯函数）生成新 state → **selector**（记忆化）派生数据 → 组件订阅/读取；异步副作用由 **effects** 监听 action、调用 API 并派发成功/失败 action。

2. **价值**：单一数据源、可预测、Redux DevTools 时间旅行调试、团队一致的模式；代价是样板代码和学习成本。

3. **适用场景**：多页面共享的复杂状态、大量异步交互、需要审计/回放、多人大团队；小应用用服务 + signal 即可。

4. **SignalStore**：`@ngrx/signals` 提供 `signalStore(withState, withComputed, withMethods, withHooks)` 的函数式组合，基于 signal、样板少，可配合 `rxMethod` 处理 RxJS 流，还有 `withEntities` 管理集合。

```ts
export const TodoStore = signalStore({ providedIn: 'root' },
  withState({ todos: [] as Todo[], filter: 'all' as Filter }),
  withComputed(({ todos, filter }) => ({ visible: computed(() => todos().filter(t => filter() === 'all' || t.done === (filter() === 'done'))) })),
  withMethods(store => ({ toggle(id: string) { patchState(store, s => ({ todos: s.todos.map(t => t.id === id ? { ...t, done: !t.done } : t) })); } })));
```

**演进：**

1. **createAction/createReducer/createFeature**：NgRx 8–12 大幅减少样板；`provideStore()` 支持 standalone。

2. **store.selectSignal 与 SignalStore（NgRx 17+）**：全局 Store 可直接读 signal，SignalStore 成为新项目轻量首选。

**面试追问：**

1. **reducer 为什么必须纯**：时间旅行和测试的前提。
   - **答**：纯 reducer 保证相同的状态和 action 总得到相同的新状态，DevTools 才能通过重放 action 序列实现时间旅行，单元测试也只需「输入→输出」断言无需 mock；副作用应放在 effects 中。

2. **effects 中的错误处理**：为什么 catchError 要放在内层 switchMap 中？
   - **答**：若 `catchError` 放在外层，一次请求出错就会让整个 effect 的 actions 流结束，之后同类 action 不再被处理；放在内层 `switchMap` 的 HTTP 流中，只是把这次失败映射为 failure action，外层 effect 继续存活。

3. **ComponentStore vs SignalStore**：差异与迁移。
   - **答**：ComponentStore 基于 RxJS（`select`/`updater`/`effect` Observable），SignalStore 基于 signal，用 `signalStore(withState, withComputed, withMethods, rxMethod)` 函数式组合、可扩展 feature 且类型推断更好；迁移时把 `select` 换成 `withComputed`，`updater` 换成 `patchState` 方法，`effect` 换成 `rxMethod`。

**要点：**

1. **Action → Reducer → Selector，Effects 处理副作用**。

2. **复杂共享状态才值得引入**。

3. **SignalStore 轻量、基于 signal**。

---

### 146. TestBed 与组件测试

**频率：** 中

**题目：** 如何用 TestBed 测试一个 standalone 组件？如何替换依赖并验证 DOM 交互？

**方案：**

1. **配置**：`TestBed.configureTestingModule({ imports: [MyComp], providers: [{ provide: Api, useValue: apiMock }] })`；standalone 组件直接放 `imports`。组件自带的 `providers` 需用 `TestBed.overrideComponent` 替换。

2. **创建与检测**：`fixture = TestBed.createComponent(MyComp)`；设置输入用 `fixture.componentRef.setInput('name', 'x')`（支持信号输入）；`fixture.detectChanges()` 或 `await fixture.whenStable()` 触发渲染。

3. **交互断言**：通过 `fixture.nativeElement.querySelector` 或 `DebugElement.query(By.css())` 获取元素，`click()` 后再检测并断言文本；更推荐 Testing Library 风格按角色/文本查询。

4. **异步**：`fakeAsync` + `tick()` 控制时间（依赖 zone）；zoneless 下使用 `await fixture.whenStable()` 或 Jasmine/Vitest 的假时钟。

```ts
it('点击后计数加一', async () => {
  await TestBed.configureTestingModule({ imports: [Counter] }).compileComponents();
  const f = TestBed.createComponent(Counter);
  f.componentRef.setInput('start', 1); await f.whenStable();
  f.nativeElement.querySelector('button').click(); await f.whenStable();
  expect(f.nativeElement.textContent).toContain('2');
});
```

**演进：**

1. **测试运行器**：Karma 于 v16 起废弃；v16–v20 实验 Jest / Web Test Runner；v21 新项目默认 Vitest。

2. **组件 harness**：Angular CDK `TestbedHarnessEnvironment` 提供稳定的组件交互 API，尤其适合 Material 组件。

**面试追问：**

1. **为什么直接设置 component.input 不行**：信号输入为何必须用 `setInput`？
   - **答**：signal 输入是只读的 `InputSignal`，不能被赋值，直接设置会覆盖成普通值破坏响应式；`fixture.componentRef.setInput('name', value)` 走与模板绑定相同的路径，正确更新 signal、触发 OnPush 标记和 `ngOnChanges`。

2. **浅渲染**：如何替换子组件（`overrideComponent` 的 `remove/add imports`）？
   - **答**：使用 `TestBed.overrideComponent(Parent, { remove: { imports: [RealChild] }, add: { imports: [FakeChild] } })`，FakeChild 用相同的选择器和输入声明的桩组件，从而隔离父组件测试并避免引入子组件依赖。

3. **测试路由组件**：`RouterTestingHarness` 怎么用？
   - **答**：在 `providers` 中用 `provideRouter(routes)` 配置路由，然后 `const harness = await RouterTestingHarness.create(); const comp = await harness.navigateByUrl('/items/1', ItemComponent);`，它会走真实路由流程（守卫、resolver、输入绑定）并返回激活的组件实例，用 `harness.detectChanges()` 更新视图。

**要点：**

1. **standalone 放 imports，依赖用 providers 替换**。

2. **setInput + whenStable**。

3. **v21 默认 Vitest**。

---

### 147. HttpTestingController 测试 HTTP

**频率：** 中

**题目：** 如何测试一个调用 HttpClient 的服务？`HttpTestingController` 的 `expectOne`、`flush`、`verify` 分别做什么？

**方案：**

1. **配置**：`providers: [provideHttpClient(), provideHttpClientTesting()]`，注意顺序（testing 在后）；然后 `inject(HttpTestingController)`。

2. **expectOne**：断言恰好发出一个匹配 URL/条件的请求，并返回 `TestRequest` 以检查方法、头、body。

3. **flush / error**：`req.flush(data)` 模拟成功响应；`req.flush(msg, { status: 500, statusText: 'Error' })` 或 `req.error(new ProgressEvent('error'))` 模拟失败。

4. **verify**：`afterEach` 中调用 `httpMock.verify()` 确保没有未处理的意外请求。

```ts
beforeEach(() => TestBed.configureTestingModule({ providers: [provideHttpClient(withInterceptors([authInterceptor])), provideHttpClientTesting()] }));
it('加载用户', () => {
  const svc = TestBed.inject(UserService), http = TestBed.inject(HttpTestingController);
  let result: User | undefined; svc.get('1').subscribe(u => (result = u));
  const req = http.expectOne('/api/users/1'); expect(req.request.method).toBe('GET');
  req.flush({ id: '1', name: 'Ann' }); expect(result?.name).toBe('Ann'); http.verify();
});
```

**演进：**

1. **HttpClientTestingModule 废弃（v18）**：改为 `provideHttpClientTesting()` 函数。

2. **httpResource 测试**：同样走 HttpClient，可用相同方式 flush，但需等待 signal 调度（`TestBed.tick()`/`whenStable`）。

**面试追问：**

1. **测试拦截器**：如何断言请求头被添加？
   - **答**：用 `provideHttpClient(withInterceptors([authInterceptor]))` + `provideHttpClientTesting()` 配置，发起请求后 `const req = httpTesting.expectOne('/api/x')`，断言 `req.request.headers.get('Authorization')` 等于期望值，再 `req.flush()`，最后 `verify()`。

2. **重试逻辑测试**：如何对多次请求分别 flush？
   - **答**：每次重试都会产生新请求，需要依次 `expectOne(url)`：对前几次调用 `flush(null, { status: 500, statusText: 'Error' })` 或 `error(new ProgressEvent('error'))`，再对最后一次 `flush(data)` 成功；带延迟的 `retry({ delay })` 需配合 `fakeAsync` + `tick()`。

3. **为什么不 mock HttpClient**：与 HttpTestingController 相比的缺点。
   - **答**：直接 mock `HttpClient` 会绕过拦截器链、URL/参数/请求头构造和响应解析，只能断言方法被调用，测试与实现细节耦合；`HttpTestingController` 保留真实 HttpClient 管道只替换后端，能精确断言请求内容并模拟错误、延迟和多次请求。

**要点：**

1. **provideHttpClientTesting 拦截真实请求**。

2. **expectOne 断言、flush 响应**。

3. **verify 防止遗漏请求**。

---

### 148. AOT vs JIT 与 Ivy 编译器

**频率：** 中

**题目：** AOT 和 JIT 编译有什么区别？Ivy 引擎带来了哪些关键改进？

**方案：**

1. **JIT**：在浏览器运行时编译模板，需要把编译器打包进去，启动慢、模板错误运行时才暴露。

2. **AOT**：构建时把模板编译成 JS 指令，浏览器直接执行；包更小（不含编译器）、渲染更快、模板类型错误在构建期发现，且更安全（不动态求值模板，减少注入风险）。

3. **Ivy 局部性（locality）**：每个组件独立编译成静态定义（`ɵcmp`、`ɵfac`），只依赖自身元数据，增量构建更快、对库的编译可预先完成（部分编译格式发布到 npm）。

4. **Ivy 可摇树**：模板指令（`ɵɵelementStart`、`ɵɵtext`）是普通函数，未使用的框架功能可被打包工具摇掉；同时开启了 standalone、signals 等后续特性。

```ts
// 编译产物示意
static ɵcmp = ɵɵdefineComponent({ type: Hello, selectors: [['app-hello']], template: (rf, ctx) => {
  if (rf & 1) { ɵɵelementStart(0, 'h1'); ɵɵtext(1); ɵɵelementEnd(); }
  if (rf & 2) { ɵɵadvance(); ɵɵtextInterpolate1('Hi ', ctx.name(), ''); } } });
```

**演进：**

1. **v9 Ivy 默认、v12 View Engine 废弃、v13 移除**；AOT 自 v9 起成为默认。

2. **严格模板检查**：`strictTemplates` 让 AOT 对模板做完整类型检查；v19 后编译器还会报告未使用的 standalone imports。

**面试追问：**

1. **JIT 还有用吗**：哪些测试/动态场景仍使用？
   - **答**：生产构建已全面 AOT（测试也默认 AOT 编译），JIT 主要用于运行时动态编译的场景，例如运行时根据服务端下发的模板字符串创建组件（需打包编译器、存在安全风险）、某些旧测试配置或 `TestBed.overrideTemplate` 等覆盖模板的测试；新项目几乎无需 JIT。

2. **部分编译**：库为何以 partial 格式发布，`ngcc` 为何消失？
   - **答**：Partial 格式是稳定的中间编译产物（`ɵɵngDeclare*` 调用），不依赖具体 Angular 版本的内部指令，应用构建时再由链接器（linker）完成最终编译，因此库可跨小版本兼容；`ngcc` 只是把 View Engine 库转为 Ivy 的过渡工具，v13 起 View Engine 被移除，它也随之消失。

3. **模板类型检查**：`$any()` 的用途和风险。
   - **答**：`$any(expr)` 在模板中把表达式转为 `any` 以关闭该处的严格类型检查，可用于第三方类型不准确或临时绕过误报；风险是隐藏真实的类型错误、重构时不报错，应尽量少用并优先修正类型或使用类型守卫。

**要点：**

1. **AOT：更小、更快、更早发现错误**。

2. **Ivy 局部编译 + 可摇树**。

3. **View Engine 已于 v13 移除**。

---

### 149. Angular CLI 构建与 bundle 优化

**频率：** 中

**题目：** 现代 Angular CLI 的构建工具链是什么？如果线上主包过大，你会如何分析和优化？

**方案：**

1. **构建工具链**：v17 起新项目默认 `@angular-devkit/build-angular:application`（基于 **esbuild**），开发服务器基于 **Vite**；构建速度相比 webpack 提升明显，并原生支持 SSR/预渲染。

2. **分析**：`ng build --stats-json` 后用 `esbuild` 分析器或 `source-map-explorer` 查看各依赖体积；`angular.json` 中设置 `budgets` 在超限时报警/失败。

3. **优化手段**：路由懒加载与 `@defer`；替换重型依赖（moment → date-fns / Intl）、按需导入（lodash-es）；移除 CommonJS 依赖（会阻碍摇树，CLI 会警告）；图片用 `NgOptimizedImage`（`ngSrc`、`priority`、懒加载、srcset）。

4. **运行时性能配套**：OnPush/signal、zoneless 去掉 Zone.js、SSR + hydration 改善 LCP。

```json
"budgets": [
  { "type": "initial", "maximumWarning": "500kB", "maximumError": "1MB" },
  { "type": "anyComponentStyle", "maximumWarning": "4kB" }
]
```

**演进：**

1. **webpack → esbuild/Vite（v16 预览、v17 默认）**，`ng update` 提供迁移到 application builder 的 schematic；v19 构建器移到 `@angular/build` 包。

2. **HMR**：v19 默认支持样式和模板的热替换，无需整页刷新。

**面试追问：**

1. **CommonJS 警告**：为什么 CJS 模块不能被摇树？
   - **答**：CommonJS 的 `require`/`module.exports` 是运行时动态的，导出可以条件赋值或计算，打包器无法静态分析哪些导出被使用，只能整体打包；ESM 的 `import`/`export` 是静态声明的，才可被摇树，因此应选择 ESM 版本的库（如 `lodash-es`）。

2. **initial 预算超限**：如何定位是哪个 import 引入了大包？
   - **答**：用 `ng build --stats-json` 生成统计文件，再用 esbuild bundle analyzer（`esbuild.github.io/analyze`）或 `source-map-explorer` 查看初始 chunk 中各模块体积和引入链，找到大包后改为懒加载、`@defer`、按需导入或替换为更轻的库。

3. **NgOptimizedImage**：如何帮助 LCP？
   - **答**：`NgOptimizedImage`（`ngSrc`）通过 `priority` 为 LCP 图片添加 `fetchpriority=high` 并生成 preload/preconnect 提示，要求宽高以避免 CLS，自动生成 `srcset` 按尺寸加载、非关键图片默认懒加载，并在开发模式下警告 LCP 图片未标记 priority 等问题。

**要点：**

1. **esbuild + Vite 是默认工具链**。

2. **budgets + 分析工具守住体积**。

3. **懒加载、替换重依赖、去 CJS**。

---

### 150. Angular 安全：XSS 防护与 DomSanitizer

**频率：** 中

**题目：** Angular 内置了哪些 XSS 防护？什么时候需要 `DomSanitizer.bypassSecurityTrust*`，如何安全使用？

**方案：**

1. **默认不信任**：插值与属性绑定的值都会按上下文自动处理——插值被转义为文本；绑定到 `[innerHTML]` 时会被 **sanitize**（移除 `<script>`、`onerror` 等）；URL 上下文会拦截 `javascript:` 等危险协议。

2. **四种安全上下文**：HTML、Style、URL、Resource URL（如 `iframe src`、`script src`），Resource URL 最严格，默认不允许任意绑定。

3. **bypassSecurityTrust***：`bypassSecurityTrustHtml/Url/ResourceUrl` 显式告诉 Angular 「我信任此值」，应只用于**可信来源**或**先自行清洗**（如 DOMPurify）的内容，并集中封装在一个经审查的管道/服务中。

4. **其他防护**：避免使用 `ElementRef.nativeElement.innerHTML` 绕过框架；AOT 不动态编译模板；`HttpClient` 内置 XSRF token 支持（`withXsrfConfiguration`）；配合 CSP 与 Trusted Types。

```ts
@Pipe({ name: 'safeEmbed' })
export class SafeEmbedPipe implements PipeTransform {
  private s = inject(DomSanitizer);
  transform(id: string) { return this.s.bypassSecurityTrustResourceUrl(`https://www.youtube.com/embed/${encodeURIComponent(id)}`); }
}
```

**演进：**

1. **Trusted Types（v11+）**：Angular 支持浏览器 Trusted Types，配合 CSP 从根本上限制 DOM XSS sink。

2. **CSP nonce（v16）**：`ngCspNonce` 属性 / `CSP_NONCE` token 让内联样式兼容严格 CSP；SSR 下可自动注入 `autoCsp`（v19）。

**面试追问：**

1. **sanitize 警告**：控制台出现 "sanitizing HTML stripped some content" 时应怎么做？
   - **答**：说明 `[innerHTML]` 中有不安全内容（如 `<script>`、`onclick`、`javascript:` 链接）被清除；应检查内容来源，若只是需要的安全标签被去掉就调整内容格式或用组件渲染，只有对可信内容才使用 `bypassSecurityTrustHtml`，绝不能对用户输入绕过。

2. **用户富文本展示**：如何安全展示用户提交的 HTML？
   - **答**：直接用 `[innerHTML]` 绑定，Angular 内置 sanitizer 会去除脚本和危险属性；需要更严格的白名单时在服务端和客户端用 DOMPurify 清洗后再展示，并配合 CSP（含 Trusted Types）作为纵深防御，绝不对其使用 `bypassSecurityTrust*`。

3. **XSRF 防护**：HttpClient 的 XSRF 机制如何工作，跨域请求是否附带？
   - **答**：服务端设置 cookie（默认名 `XSRF-TOKEN`），`HttpClient` 在非 GET/HEAD 的变更请求中读取该 cookie 并放入 `X-XSRF-TOKEN` 请求头，服务端比对二者，因攻击站点无法读取同源 cookie 而防御 CSRF；默认仅对相对 URL（同源）请求附带，绝对 URL 跨域请求不会发送以免泄露 token，可通过 `withXsrfConfiguration` 定制名称。

**要点：**

1. **默认上下文感知转义与清洗**。

2. **bypass 仅用于可信内容并集中管理**。

3. **配合 CSP、Trusted Types 纵深防御**。

---

<!-- #endregion -->
