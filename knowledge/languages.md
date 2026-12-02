# Programming Language Interview Questions (Java / Python / Angular)

150 high-frequency language questions: 50 Java (1–50: language basics, collections, concurrency, JVM, modern features, Spring), 50 Python (51–100: language basics, data structures, functions & advanced OOP, runtime, concurrency, engineering practice), and 50 Angular (101–150: core concepts, dependency injection, change detection, signals, RxJS, routing, forms, performance, testing & build).

---

<!-- #region Java · 1. Language basics (1–9) -->

### 1. `==` vs `equals` and the `hashCode` contract

**Frequency:** High

**Question:** What's the difference between `==` and `equals`? Why must you override `hashCode` whenever you override `equals`?

**Solution:**

1. **`==` compares values**: For primitives it compares the numeric value; for references it compares **identity** (same object or not). `new String("a") == new String("a")` is `false`.
2. **`equals` is logical equality**: The default `Object.equals` is just `==`; `String`, `Integer`, `List`, etc. override it to compare content.
3. **The contract**: `equals` must be reflexive, symmetric, transitive, consistent, and `x.equals(null) == false`; and **if two objects are equal, their hashCodes must be equal** (the reverse is not required).
4. **What breaks without hashCode**: `HashMap`/`HashSet` locate the bucket by `hashCode` first, then compare with `equals`. Two logically equal objects land in different buckets, `set.contains(new Point(1,2))` returns `false`, and the set ends up with "duplicates".
```java
record Point(int x, int y) {} // record generates consistent equals/hashCode/toString
// Hand-written:
@Override public int hashCode() { return Objects.hash(x, y); }
```
5. **Mutable-field trap**: If a field used in hashCode changes after the object is put in a HashMap, the object is "lost" in its old bucket — neither `get` nor `remove` can find it, causing a memory leak.

**Evolution:**

1. **Hand-written to generated**: From hand-rolled `31 * result + ...` to `Objects.equals/hash` (Java 7) and Lombok `@EqualsAndHashCode`.
2. **record (Java 16)**: Use records for value objects; the language guarantees consistent equals/hashCode over all components.
3. **Valhalla value types**: Future value classes have no identity, so `==` will compare state.

**Follow-ups:**

1. **Symmetry under inheritance**: Why does overriding equals in a subclass that adds fields break symmetry? `getClass()` vs `instanceof` — which to choose?
   - **A:** If a subclass adds fields and uses `instanceof`, `parent.equals(child)` compares only parent fields and returns true while `child.equals(parent)` fails the type check, breaking symmetry. Use `getClass()` when strict symmetry matters (at the cost of Liskov substitution), or better, prefer composition and make the class final or a record.
2. **Integer comparison**: Why is `Integer a = 127, b = 127; a == b` true, but false with 128?
   - **A:** Autoboxing calls `Integer.valueOf`, which returns the same cached object from `IntegerCache` for -128..127, so `==` sees identical references; 128 falls outside the cache and creates new objects. Always compare wrapper values with `equals` (the upper bound is tunable via `-XX:AutoBoxCacheMax`).
3. **hashCode collisions**: What happens when hashCodes match but equals doesn't? How big is the performance impact?
   - **A:** Keys with equal hashCodes but unequal equals land in the same bucket and coexist in a list or red-black tree, so lookup must call equals on each candidate. A few collisions cost little, but heavy collisions degrade O(1) to O(n) (O(log n) after Java 8 treeification) and can even enable HashDoS attacks.
4. **Array equality**: Why do you need `Arrays.equals` for `int[]`?
   - **A:** Arrays don't override `equals`; they inherit Object's reference comparison, so two `int[]` with the same contents are not equal. Use `Arrays.equals` for element-wise comparison, `Arrays.deepEquals` for nested arrays, and `Arrays.hashCode` correspondingly.

**Key points:**

1. **Semantics**: `==` compares identity, `equals` compares content.
2. **Contract**: equal ⇒ same hashCode.
3. **Collections depend on both**: Hash containers hash first, then call equals — both are required.
4. **Immutable keys**: Use immutable objects or records as Map keys.

---

### 2. String immutability and the string constant pool

**Frequency:** High

**Question:** Why is String immutable? How many objects does `new String("abc")` create? What is `intern()` for?

**Solution:**

1. **How immutability is implemented**: `String` is a `final` class with an internal `private final byte[] value` (Java 9+ Compact Strings: 1 byte per char for Latin-1, otherwise UTF-16), and no method mutates the array.
2. **Benefits**: Safe sharing (pool reuse), inherent thread safety, cacheable hashCode (the `hash` field), safe as a HashMap key, and security-sensitive parameters like class names or network addresses can't be tampered with.
3. **Constant pool**: The literal `"abc"` enters the string pool during class-loading resolution (moved from PermGen to the **heap** in Java 7). `new String("abc")` creates at most 2 objects: the pooled literal (if absent) plus a new heap object.
```java
String a = "ab", b = "a" + "b";        // folded at compile time, a == b is true
String c = "a"; String d = c + "b";    // concatenated at runtime, a == d is false
d.intern() == a;                       // true, returns the pooled reference
```
4. **Concatenation performance**: `+=` in a loop creates a new object each time; use `StringBuilder` (not thread-safe, fast) or `StringBuffer` (synchronized).

**Evolution:**

1. **Java 7**: The pool moved from PermGen to the heap, so `intern` no longer easily causes PermGen OOM.
2. **Java 9**: Compact Strings replaced `char[]` with `byte[]` + coder, halving memory for pure ASCII; `+` concatenation now uses `invokedynamic` (`StringConcatFactory`) instead of always compiling to StringBuilder.
3. **Java 15+**: Text Blocks `"""` for multi-line strings; G1 supports `-XX:+UseStringDeduplication` to dedupe value arrays.

**Follow-ups:**

1. **Mutating String via reflection**: Can you modify `value` via reflection? What happens under Java 17's strong encapsulation?
   - **A:** Up to Java 8 you could mutate the `value` array via reflection, which is dangerous because it corrupts shared pooled strings and the cached hash. Under Java 17 strong encapsulation `java.base` isn't opened, so `setAccessible(true)` throws `InaccessibleObjectException` unless you explicitly add `--add-opens java.base/java.lang=ALL-UNNAMED`.
2. **Cost of intern**: What goes wrong when you intern lots of dynamic strings? How do you tune `StringTableSize`?
   - **A:** Interning many dynamic strings makes the fixed-bucket StringTable chains long, slowing intern, and keeps those strings alive, increasing GC work scanning the table. Raise buckets with `-XX:StringTableSize` (default 65536, a prime is recommended) and inspect with `-XX:+PrintStringTableStatistics`; better yet, only intern bounded value sets or use an app-level cache or G1 string deduplication.
3. **substring leak**: Why did substring leak memory in Java 6, and how was it fixed in 7u6?
   - **A:** In Java 6, substring shared the original char[] and just stored offset and count, so a tiny substring kept a huge backing array alive. Since 7u6 substring copies the needed characters into a new array, trading a copy for no leak.
4. **Why char[] for passwords**: Why shouldn't sensitive data be stored in a String?
   - **A:** Strings are immutable and may be pooled, so you can't wipe them and they linger in memory until GC, showing up in heap dumps or logs. A char[] can be zeroed immediately with `Arrays.fill(pwd, '\0')`, shrinking the exposure window, which is why `JPasswordField.getPassword()` returns char[].

**Key points:**

1. **Immutable**: final class + final array + no mutators.
2. **Pool on the heap**: Since Java 7 the string pool lives on the heap.
3. **Compile-time folding**: Constant concatenation happens at compile time; variable concatenation at runtime.
4. **Loop concatenation**: Use StringBuilder.

---

### 3. `final`, `static`, and initialization order

**Frequency:** Medium

**Question:** What can `final` and `static` be applied to? What is the class initialization order?

**Solution:**

1. **final**: On a class → cannot be subclassed (e.g. `String`); on a method → cannot be overridden; on a variable → assigned only once. A final reference only fixes the reference — **the object's contents are still mutable** (you can still `add` to a `final List`).
2. **final memory semantics**: The JMM guarantees that writes to final fields in the constructor are visible to other threads once construction completes, provided `this` didn't escape — this is what lets immutable objects be safely published without synchronization.
3. **static**: Belongs to the class, not instances. Static variables live in the method area (on the `Class` object tied to class metadata, which is on the heap since Java 8); static methods can't access instance members; static nested classes hold no reference to the outer class.
4. **Initialization order**: Parent statics (variables/static blocks, in source order) → child statics → parent instance variables/instance blocks → parent constructor → child instance variables/instance blocks → child constructor. The static part runs only once, on the class's first active use.
```java
static final int A = 10;            // compile-time constant; referencing it does not trigger class init
static final Integer B = 10;        // not a constant expression; access triggers <clinit>
```

**Evolution:**

1. **effectively final (Java 8)**: Lambdas/anonymous classes capturing locals no longer require `final`, as long as the variable is never reassigned.
2. **sealed (Java 17)**: A middle ground between final (no subclassing) and open: "only these permitted subclasses".
3. **Relaxed static nested members (Java 16)**: Inner classes may declare static members, to support local records.

**Follow-ups:**

1. **Calling overridable methods from a constructor**: When a parent constructor calls a method the subclass overrides, why are the subclass fields still at default values?
   - **A:** Object initialization runs the parent constructor first, then the subclass field initializers and constructor body, so a polymorphic call into the subclass sees fields still at defaults (0/null). Never call overridable methods from a constructor; use private/final methods or a factory with separate initialization.
2. **Can final be changed via reflection**: Why does changing a static final constant appear to have "no effect" (compile-time inlining)?
   - **A:** For compile-time constants (static final primitives or String literals), javac inlines the value into every use site's bytecode, so reflective changes don't affect already-compiled callers. Moreover, since Java 12 reflection can't modify static final fields at all (`IllegalAccessException`), and the JIT may constant-fold even non-constant static finals.
3. **Static holder singleton**: Why does class initialization give you thread-safe lazy loading?
   - **A:** The JVM guarantees `<clinit>` runs exactly once under a class-initialization lock, so concurrent triggers block until one thread finishes and all see the fully built result. The nested Holder class is only initialized when `getInstance()` first touches it, giving lock-free, thread-safe lazy loading for free.
4. **static and memory leaks**: The risk of static collections holding object references.
   - **A:** A static collection lives as long as its class (usually the whole app) and is reachable from GC roots, so anything added and never removed is never collected, one of the most common leak sources. Bound it with size/expiry policies (e.g. Caffeine), remove entries explicitly, or use WeakHashMap where appropriate.

**Key points:**

1. **final references**: Immutable reference ≠ immutable object.
2. **final field semantics**: Guarantee safe publication.
3. **Initialization order**: Static before instance, parent before child.
4. **Constant inlining**: Compile-time constants are inlined into callers.

---

### 4. Java is strictly pass-by-value

**Frequency:** High

**Question:** Is Java pass-by-value or pass-by-reference? Give an example.

**Solution:**

1. **Conclusion**: Java is **only pass-by-value**. Primitives pass a copy of the value; reference types pass **a copy of the reference (address)**.
2. **You can modify the object**: Changing fields through the copied reference is visible to the caller, because both references point to the same object.
3. **You can't change what the caller points to**: Reassigning the parameter to a new object only changes the copy; the caller's variable is unaffected.
```java
static void change(StringBuilder sb) {
    sb.append("!");          // visible to caller
    sb = new StringBuilder("new"); // not visible to caller
}
static void swap(Integer a, Integer b) { Integer t = a; a = b; b = t; } // has no effect
```
4. **Common misconception**: `swap(Integer, Integer)` can't swap; `s += "x"` on a `String` parameter doesn't affect the caller either, since it creates a new object and only changes the local reference.

**Evolution:**

1. **Compared to C++**: Java dropped pointers and pass-by-reference (`&`) from the start to simplify the memory model.
2. **Alternatives for multiple return values**: From mutable "holder" objects/array hacks to returning a record (Java 16) that bundles results.
3. **Value types (Valhalla)**: Value objects have value semantics, but the rule "arguments are passed by value" doesn't change.

**Follow-ups:**

1. **Implementing swap**: If you really need to swap, what are the options (array, AtomicReference, returning a record)?
   - **A:** Java is strictly pass-by-value, so swapping parameter references inside a method doesn't affect the caller; you need a mutable container or a return value. Pass an array and swap its elements, swap the contents of `AtomicReference`/holder objects, or most cleanly return a `record Pair(a, b)` and reassign at the call site.
2. **Array parameters**: If you pass an array and modify its elements, does the caller see it?
   - **A:** Yes, because a copy of the array reference is passed and both point to the same heap array, so element writes modify the shared object. Reassigning the parameter to a new array inside the method, however, doesn't affect the caller.
3. **Immutable objects**: Why does passing String/Integer look like "pass-by-value" while passing a List looks like "pass-by-reference"?
   - **A:** Both pass a copy of the reference; the difference is that String/Integer are immutable, so any "change" creates a new object and only rebinds the parameter, invisible to the caller. List is mutable, so calling `add` through the shared reference mutates the same object, making it look like pass-by-reference.
4. **Defensive copying**: Why copy mutable arguments you receive?
   - **A:** The caller still holds a reference to the mutable argument and can later change it, silently breaking your invariants or bypassing validation done at construction (a TOCTOU issue). Copy first and then validate in constructors/setters (e.g. `new Date(d.getTime())`, `List.copyOf(list)`), and return copies or unmodifiable views.

**Key points:**

1. **Only pass-by-value**: Reference types pass a copy of the reference.
2. **Mutate content vs reassign**: Content changes are visible; reassignment isn't.
3. **swap doesn't work**: You can't write a general method that swaps two variables in Java.
4. **Multiple return values**: Return a record.

---

### 5. Interface vs abstract class

**Frequency:** High

**Question:** What's the difference between an interface and an abstract class? Does the difference still matter after Java 8?

**Solution:**

1. **Syntactic differences**: A class can extend only one abstract class but implement many interfaces; abstract classes can have constructors, instance fields, and any access modifier; interface fields can only be `public static final` constants.
2. **Semantic differences**: An abstract class expresses **is-a** plus shared state/templates (Template Method pattern); an interface expresses a **can-do capability/contract** (`Comparable`, `Runnable`).
3. **Interface capabilities in Java 8+**: `default` and `static` methods; `private` methods since Java 9. But interfaces still **cannot have instance state**.
```java
interface Greeter {
    String name();
    default String greet() { return "Hi, " + name(); }
}
```
4. **Default method conflicts**: When a class implements two interfaces with the same default method signature, it must override it and can pick one with `A.super.greet()`; the rule is "class wins, then the more specific interface wins".
5. **Guidance**: Program to interfaces by default; when you need shared state, construction logic, or protected hook methods, use an abstract class as a skeletal implementation (e.g. `AbstractList`).

**Evolution:**

1. **Java 8**: Default methods let interfaces evolve (e.g. `Collection.stream()`) without breaking existing implementations.
2. **Java 9**: Private interface methods for factoring out shared default-method logic.
3. **Java 17 sealed interfaces**: Restrict the set of implementations; combined with pattern matching, they give you algebraic data types.

**Follow-ups:**

1. **Why default methods**: Without default, what would happen if you added a method to `List`?
   - **A:** Without default methods, adding a method to an interface like `List` would break every existing implementation (including third-party libraries) at compile time or with `AbstractMethodError` at runtime. Java 8 added default methods precisely to evolve interfaces such as adding `forEach`, `stream` and `sort` without breaking binary compatibility.
2. **Diamond inheritance**: How do you resolve conflicting default methods from two interfaces?
   - **A:** The rules are: class methods win, then the more specific sub-interface wins; if two unrelated interfaces supply the same default method, the implementing class must override it or it won't compile. In the override you can pick one explicitly with `InterfaceA.super.method()`.
3. **Functional interfaces**: What constraints does `@FunctionalInterface` impose? Do default methods count as abstract methods?
   - **A:** `@FunctionalInterface` enforces exactly one abstract method at compile time; it's only a check, and an interface works as a lambda target without it. Default and static methods don't count as abstract, nor do abstract methods matching public Object methods such as `equals`.
4. **Can an abstract class be instantiated**: Does an anonymous subclass count as instantiating the abstract class?
   - **A:** An abstract class can't be instantiated directly; `new AbstractFoo() {}` makes the compiler generate an anonymous subclass (e.g. `Outer$1`) and instantiate that. The abstract class constructor still runs, but the object's runtime type is the anonymous subclass, not the abstract class.

**Key points:**

1. **State**: Abstract classes can hold state; interfaces have no instance state.
2. **Inheritance**: Single class inheritance, multiple interface implementation.
3. **default**: Interfaces evolve backward-compatibly via default methods.
4. **Skeletal implementation**: Interface + abstract skeleton class is the classic combo.

---

### 6. Exception hierarchy: checked vs unchecked

**Frequency:** High

**Question:** What does Java's exception hierarchy look like? What's the difference between checked and unchecked exceptions, and how do you design exceptions in your projects?

**Solution:**

1. **Hierarchy**: `Throwable` splits into `Error` (serious JVM problems like `OutOfMemoryError`, `StackOverflowError`; generally not caught) and `Exception`. Within `Exception`, `RuntimeException` and its subclasses are **unchecked**; everything else is **checked**.
2. **checked**: The compiler forces you to declare `throws` or `catch` (e.g. `IOException`, `SQLException`); they represent expected, recoverable external failures.
3. **unchecked**: Programming errors or unrecoverable situations (`NullPointerException`, `IllegalArgumentException`); handling isn't enforced.
4. **In practice**: The business layer tends to define unchecked business exceptions, translated centrally by a global handler (e.g. Spring `@ControllerAdvice`); never swallow exceptions; preserve the cause when wrapping; use try-with-resources for resources.
```java
try (var in = Files.newInputStream(path)) {
    return in.readAllBytes();
} catch (IOException e) {
    throw new UncheckedIOException("read failed: " + path, e); // preserve cause
}
```
5. **finally pitfalls**: A `return` in `finally` overrides the try's return value and swallows the exception; exceptions thrown while closing in try-with-resources are attached to the primary exception as `suppressed`.

**Evolution:**

1. **Java 7**: try-with-resources, multi-catch (`catch (A | B e)`), more precise rethrow.
2. **The lambda era**: Functional interfaces don't declare checked exceptions, pushing the community further toward unchecked exceptions.
3. **Java 14 Helpful NPEs**: NPE messages pinpoint which variable was null (`Cannot invoke "String.length()" because "s" is null`).

**Follow-ups:**

1. **Does finally always run**: What about `System.exit()`, a killed thread, or a JVM crash?
   - **A:** Not always: `System.exit()` or `Runtime.halt()` terminate the JVM immediately, and `kill -9`, a JVM crash or power loss also skip finally. An interrupted thread merely gets a signal so finally still runs, but daemon threads are abandoned at JVM exit and their finally blocks don't run.
2. **Exception performance**: Where is the main cost of creating an exception (filling in the stack trace)? How do you optimize it (override `fillInStackTrace`)?
   - **A:** Most of the cost is `fillInStackTrace()` walking and capturing stack frames at construction, which grows with stack depth, while throw/catch itself is relatively cheap. For control-flow business exceptions, override `fillInStackTrace()` to return this, use the `Throwable(msg, cause, false, false)` constructor to disable the stack trace, or reuse a preallocated instance.
3. **Checked exceptions in lambdas**: How do you call a method that throws IOException inside a Stream?
   - **A:** Standard functional interfaces like `Function` don't declare checked exceptions, so the lambda must catch it itself, typically rethrowing as `UncheckedIOException` and handling it outside the stream. Alternatively write a generic `ThrowingFunction` wrapper that converts checked to unchecked, or map failures into an Either/Result object.
4. **Transaction rollback**: Which exceptions does Spring roll back on by default?
   - **A:** By default Spring rolls back only on `RuntimeException` and `Error`; checked exceptions (e.g. `IOException` or custom `Exception` subclasses) still commit. Use `@Transactional(rollbackFor = Exception.class)` when needed, and the exception must propagate out of the proxied method, since swallowing it prevents rollback.

**Key points:**

1. **Categories**: Error / checked Exception / RuntimeException.
2. **checked for recoverable**: unchecked for programming errors.
3. **Preserve the cause**: Always pass the original exception when wrapping.
4. **Releasing resources**: Always use try-with-resources.

---

### 7. Generics and type erasure

**Frequency:** High

**Question:** How are Java generics implemented? What limitations does type erasure impose? How do you use `? extends` and `? super`?

**Solution:**

1. **Type erasure**: Generics are only type-checked at compile time; afterwards type parameters are erased to their upper bound (`Object` if unbounded), and casts are inserted where needed. `List<String>` and `List<Integer>` are the same `Class` at runtime.
2. **Limitations of erasure**: No `new T()`, no `new T[]`, no `instanceof List<String>`, primitives can't be type arguments, and a class can't have overloads that differ only in generic parameters (signatures clash after erasure).
3. **Bridge methods**: When a subclass implements a generic interface, the compiler generates bridge methods to preserve polymorphism, e.g. `compareTo(Object)` bridges to `compareTo(String)`.
4. **PECS**: Producer Extends, Consumer Super.
```java
static <T> void copy(List<? super T> dst, List<? extends T> src) {
    for (T t : src) dst.add(t); // read from extends, write to super
}
```
5. **Recovering generics at runtime**: Generic info on fields, method signatures, and superclass declarations is kept in the `Signature` attribute and can be read via `getGenericSuperclass()` — this is how Jackson's `TypeReference` and Gson's `TypeToken` work.

**Evolution:**

1. **Java 5**: Generics were introduced with erasure to stay compatible with existing bytecode and collection libraries.
2. **Java 7/10**: Diamond syntax `new ArrayList<>()`; `var` for local type inference.
3. **Valhalla**: Plans to support specialized generics over primitives/value types (`List<int>`) to cut boxing overhead.

**Follow-ups:**

1. **Heap pollution**: Why do generic varargs trigger the `@SafeVarargs` warning?
   - **A:** Generic varargs create an erased array (e.g. `Object[]`) under the hood; if the method stores other types into it or leaks it, variables like `List<String>` end up holding the wrong type and throw `ClassCastException` elsewhere, which is heap pollution. Only add `@SafeVarargs` (on final/static/private methods) when the method neither writes to nor exposes the array.
2. **Covariant arrays vs invariant generics**: What happens with `Object[] arr = new String[1]; arr[0] = 1;`? Why doesn't `List<Object> = List<String>` compile?
   - **A:** Arrays are covariant and keep their element type at runtime, so `Object[] arr = new String[1]` compiles but `arr[0] = 1` throws `ArrayStoreException`. Generics are invariant and erased, so there's no runtime check and the compiler rejects `List<Object> = List<String>` outright; use `List<? extends Object>` for covariance.
3. **Erasure to the bound**: What does `<T extends Comparable<T>>` erase to?
   - **A:** A type parameter erases to its first bound, so `<T extends Comparable<T>>` becomes `Comparable` everywhere in the signature. Writing `<T extends Object & Comparable<T>>` erases to `Object` instead, which is exactly what `Collections.max` does to keep binary compatibility.
4. **How TypeReference works**: Why must it be written as an anonymous subclass, `new TypeReference<List<User>>(){}`?
   - **A:** Generic arguments are erased from ordinary instances, but a class's generic superclass is recorded in the class file's Signature attribute. Creating an anonymous subclass lets `TypeReference` call `getClass().getGenericSuperclass()` and read `List<User>` from the `ParameterizedType`; a plain instantiation has no such subclass declaration to read.

**Key points:**

1. **Erasure**: Generics exist only at compile time and are erased to the upper bound at runtime.
2. **PECS**: Read with extends, write with super.
3. **Bridge methods**: The compiler generates bridge methods to preserve polymorphism.
4. **Retained signatures**: Generics on class declarations can be read via reflection.

---

### 8. Reflection and dynamic proxies

**Frequency:** Medium

**Question:** How does reflection work and how does it perform? How are JDK dynamic proxies implemented?

**Solution:**

1. **Reflection**: Uses the `Class` object to obtain and invoke fields, methods, and constructors at runtime; frameworks (Spring, Jackson, JUnit) rely on it heavily to drive behavior "by name/annotation".
2. **Performance**: Historically `Method.invoke` used a native implementation for the first 15 calls, then generated a bytecode accessor (inflation); it also pays for argument boxing and access checks. On hot paths, cache `Method` objects, call `setAccessible(true)`, or use `MethodHandle`/`LambdaMetafactory`.
3. **JDK dynamic proxies**: `Proxy.newProxyInstance` generates a class `$Proxy0` at runtime that implements the given **interfaces**, forwarding every call to `InvocationHandler.invoke`.
```java
UserService proxy = (UserService) Proxy.newProxyInstance(
    loader, new Class<?>[]{UserService.class},
    (p, m, args) -> { log(m.getName()); return m.invoke(target, args); });
```
4. **Limitations**: JDK proxies only work on interfaces; for classes without interfaces you need CGLIB/ByteBuddy to generate a subclass (which can't proxy final classes/methods).

**Evolution:**

1. **Java 7 MethodHandle**: Closer to the JVM's invocation mechanism and inlinable by the JIT.
2. **Java 9 modules / Java 16–17 strong encapsulation**: Reflective access to non-public JDK internals is denied by default; you need `--add-opens`.
3. **Java 18 JEP 416**: Core reflection was reimplemented on top of MethodHandles, removing the dual native/inflation mechanism.

**Follow-ups:**

1. **Why frameworks use reflection**: Can annotation processors (compile time) replace it? What's the Micronaut/Quarkus approach?
   - **A:** Frameworks use reflection to handle user types unknown at compile time (DI, ORM mapping, serialization) generically. Annotation processors can generate that code at compile time and replace most reflection, which is what Micronaut and Quarkus do by building DI metadata and proxies at build time for faster startup, lower memory and Native Image friendliness.
2. **GraalVM Native Image**: Why does reflection need extra configuration?
   - **A:** Native Image uses a closed-world assumption: static analysis at build time keeps only reachable classes and members, and reflective access via strings can't be seen, so those members get removed. You must declare them in `reflect-config.json` or via `RuntimeHints` (Spring Boot 3 AOT), or collect them with the tracing agent.
3. **Risks of setAccessible**: It breaks encapsulation and module boundaries.
   - **A:** `setAccessible(true)` bypasses private access control, letting code mutate internal state, break invariants and security checks, and couple to fragile implementation details. Under the Java 9+ module system, accessing non-opened packages across modules throws `InaccessibleObjectException`, and since Java 17 JDK internals are strongly encapsulated and need `--add-opens`.
4. **Self-invocation inside a proxied class**: Why doesn't `this.method()` go through the proxy?
   - **A:** A Spring AOP proxy is a separate object wrapping the target; external calls hit the proxy and its advice, but `this.method()` is a direct call inside the target that never touches the proxy, so @Transactional/@Async don't apply. Fix it by moving the method to another bean, self-injecting the proxy (`@Lazy` or `ObjectProvider`), or using `AopContext.currentProxy()` with `exposeProxy=true`.

**Key points:**

1. **Runtime metaprogramming**: Reflection lets frameworks drive behavior from metadata.
2. **Performance**: Cache reflective objects; use MethodHandle on hot paths.
3. **JDK proxies**: Interface-based; calls are forwarded to the InvocationHandler.
4. **Strong encapsulation**: Since Java 17, reflecting into JDK internals requires `--add-opens`.

---

### 9. Autoboxing and the Integer cache

**Frequency:** Medium

**Question:** How are autoboxing/unboxing implemented? What pitfalls does the `Integer` cache introduce?

**Solution:**

1. **Implementation**: Boxing compiles to `Integer.valueOf(int)` and unboxing to `intValue()` — pure syntactic sugar.
2. **Cache**: `Integer.valueOf` returns cached objects for **-128 to 127** (the upper bound can be raised with `-XX:AutoBoxCacheMax`); `Short`, `Long`, `Byte`, and `Character` (0–127) also cache, `Float`/`Double` don't.
```java
Integer a = 127, b = 127; // a == b → true
Integer c = 128, d = 128; // c == d → false, must use equals
```
3. **Unboxing NPE**: `Integer x = null; int y = x;` throws an NPE; the ternary `flag ? map.get(k) : 0` is promoted to int and unboxes, causing an NPE.
4. **Performance pitfalls**: `Long sum = 0L; for (...) sum += i;` creates a new Long every iteration — several times slower than `long` and generating lots of garbage; collections must box primitives, so for large data consider `int[]` or primitive collections from Eclipse Collections/fastutil.

**Evolution:**

1. **Java 5**: Introduced autoboxing and the `valueOf` cache.
2. **Java 9**: Wrapper constructors like `new Integer(1)` were deprecated, and since Java 16 are `@Deprecated(forRemoval=true)`.
3. **Java 16 value-based classes**: Wrappers are marked value-based; `synchronized` on them produces a warning, paving the way for Valhalla.

**Follow-ups:**

1. **equals and types**: What does `Long.valueOf(1).equals(1)` return, and why?
   - **A:** It returns false, because 1 is autoboxed to `Integer` and `Long.equals` first checks that the argument is a `Long` instance, so the type mismatch fails immediately. Write `Long.valueOf(1).equals(1L)` or compare primitive values.
2. **Unboxing from a Map**: What happens if `map.get(key)` returns null and you assign it straight to an int?
   - **A:** It throws `NullPointerException`, because assigning to an int inserts an implicit `intValue()` unboxing call on null. Use `getOrDefault(key, 0)` or check for null first; the same trap exists in ternaries mixing wrappers and primitives.
3. **synchronized(Integer)**: Why is locking on an Integer wrong?
   - **A:** Integer is immutable, so `count++` creates a new object and the lock changes, meaning threads may lock different objects; and values in -128..127 are globally cached, so unrelated code may share the same lock, causing surprise contention or deadlock. Java 16+ also warns on synchronizing value-based classes; use a dedicated `final Object lock` or `AtomicInteger`.
4. **Primitive stream specializations**: Why does `IntStream` exist?
   - **A:** `IntStream`/`LongStream`/`DoubleStream` work on primitives directly, avoiding the per-element boxing/unboxing and allocation/GC pressure of `Stream<Integer>`. They also provide numeric operations like `sum`, `average`, `range` and `summaryStatistics`, with `mapToInt`/`boxed` to convert between them.

**Key points:**

1. **Syntactic sugar**: Boxing is `valueOf`, unboxing is `xxxValue()`.
2. **Cache range**: -128 to 127; always compare wrappers with equals.
3. **NPE**: Unboxing null throws NPE — watch out for ternaries.
4. **Performance**: Use primitives for accumulation in loops.

---

<!-- #endregion -->

<!-- #region Java · 2. Collections framework (10–16) -->

### 10. HashMap internals

**Frequency:** High

**Question:** Walk through HashMap's internal structure, the `put` flow, and why it isn't thread-safe.

**Solution:**

1. **Structure**: Since Java 8, **array + linked list + red-black tree**. A `Node<K,V>[] table` with default capacity 16 and load factor 0.75.
2. **Hash spreading**: `(h = key.hashCode()) ^ (h >>> 16)` mixes the high 16 bits into the low bits; the index is `(n - 1) & hash`, which requires a power-of-two capacity so bitwise AND can replace modulo.
3. **put flow**: If the table is empty, `resize()` initializes it → locate the bucket; if empty, insert directly → otherwise compare the head node's key (equal hash and `==`/`equals`) → tree nodes go through `putTreeVal` → lists use **tail insertion**, attempting to treeify when length reaches 8 → resize when `++size > threshold`.
```java
static final int hash(Object key) {
    int h;
    return (key == null) ? 0 : (h = key.hashCode()) ^ (h >>> 16);
}
```
4. **null support**: Allows one null key (hash 0, stored in bucket 0) and many null values; `ConcurrentHashMap`/`Hashtable` allow no nulls.
5. **Not thread-safe**: Concurrent puts lose data (two threads both see an empty bucket) and size counts drift; in Java 7, head insertion during concurrent resizing could also form a **circular list**, sending `get` into an infinite loop at 100% CPU.

**Evolution:**

1. **Java 7 → 8**: Switched from head to tail insertion to eliminate resize cycles; added red-black trees to cut worst-case lookup from O(n) to O(log n), which also defends against hash-collision DoS.
2. **Simplified hash function**: Java 7 applied multiple perturbations; Java 8 reduced it to a single XOR.
3. **Immutable factories (Java 9)**: `Map.of(...)` returns a compact immutable implementation that rejects null.

**Follow-ups:**

1. **Why 0.75 load factor**: A space/collision trade-off; under a Poisson distribution the probability of a chain reaching 8 is about 6 in 10 million.
   - **A:** 0.75 trades space against collisions: higher means longer chains and slower lookups, lower means frequent resizing and wasted memory. At this load factor bucket sizes roughly follow a Poisson distribution with λ≈0.5, so a chain of 8 has probability about 6 in 10 million, which also justifies the treeify threshold of 8.
2. **Initial capacity**: What's the actual capacity of `new HashMap<>(1000)` (1024)? What should you pass to hold 1000 elements? (Java 19+ offers `HashMap.newHashMap(1000)`.)
   - **A:** `new HashMap<>(1000)` is rounded up by `tableSizeFor` to 1024, but the threshold is 1024×0.75=768, so it resizes on the 769th entry. To hold 1000 entries pass `(int)(1000/0.75f)+1` ≈ 1334 (giving 2048), or use Java 19+ `HashMap.newHashMap(1000)` which computes it for you.
3. **Why keys should be immutable**: What happens if you mutate a key field after put?
   - **A:** If you mutate a field used in hashCode after put, the hash changes but the entry stays in the old bucket, so lookups with the same key probe the wrong bucket: `get` returns null, `remove` fails and the entry leaks forever. Keys should be immutable, like String, Integer or records.
4. **Is Java 8 still unsafe under concurrency**: No more cycles, but data can still be lost.
   - **A:** Still unsafe. Java 8's tail insertion with order preservation fixed Java 7's head-insertion resize cycle (infinite loop), but non-atomic puts still lose updates by overwriting, miscount size, and expose inconsistent state during resize; use `ConcurrentHashMap` for concurrency.

**Key points:**

1. **Structure**: Array + linked list + red-black tree.
2. **Power of two**: Capacity is a power of two; index via `(n-1) & hash`.
3. **Tail insertion**: Java 8 tail insertion fixes concurrent cycles.
4. **Not thread-safe**: Use ConcurrentHashMap for concurrent access.

---

### 11. HashMap resizing and treeification

**Frequency:** High

**Question:** When does HashMap resize? How are entries migrated during a resize? When does a list turn into a red-black tree?

**Solution:**

1. **When to resize**: When `size > threshold` (capacity × load factor), the table **doubles**; going from 16 → 32 raises the threshold from 12 → 24.
2. **Low/high split**: Because capacity doubles, an entry's new index depends only on `hash & oldCap`: if 0 it stays at the **original index** (low list), otherwise it moves to **original index + oldCap** (high list) — no rehashing needed, and relative order is preserved.
```java
if ((e.hash & oldCap) == 0) { /* lo list, stays at j */ }
else                        { /* hi list, moves to j + oldCap */ }
```
3. **Treeify conditions**: Only when chain length ≥ **8** (`TREEIFY_THRESHOLD`) **and** table length ≥ **64** (`MIN_TREEIFY_CAPACITY`); below 64 it resizes instead.
4. **Untreeify**: After a resize split, a tree with ≤ **6** nodes (`UNTREEIFY_THRESHOLD`) reverts to a list; the gap between 8 and 6 prevents thrashing.
5. **Ordering inside the tree**: The red-black tree orders by hash; on hash ties it uses compareTo if the key implements `Comparable`, otherwise `tieBreakOrder` (class name + `identityHashCode`).

**Evolution:**

1. **Java 7**: Resizing rehashed entries one by one with head insertion, reversing list order.
2. **Java 8**: Low/high split + tail insertion + treeification.
3. **ConcurrentHashMap**: Uses the same thresholds, but resizing is a cooperative multi-threaded migration.

**Follow-ups:**

1. **Why a threshold of 8**: With a well-distributed hashCode, chains of 8 are extremely rare; treeification mainly guards against bad hashCodes.
   - **A:** With a well-distributed hashCode, the Poisson probability of a bucket reaching 8 entries is about 6 in 10 million, so treeification is essentially a safety net against bad hashCodes or collision attacks. The untreeify threshold is 6 rather than 8 to add hysteresis and avoid flipping back and forth at the boundary.
2. **TreeNode memory**: Tree nodes are about twice the size of regular nodes — why not use trees from the start?
   - **A:** A TreeNode carries extra parent/left/right/prev pointers and a color bit, roughly twice the size of a plain Node, and red-black inserts need rotations. In the normal low-collision case chains hold one or two nodes, where a list is faster and leaner, so treeification only happens at chain length ≥8 and capacity ≥64.
3. **Resize cost**: A resize is O(n); how do you avoid it by presizing?
   - **A:** Resizing allocates a new array and rehashes every entry, an O(n) operation that causes latency spikes and memory peaks on large maps. When the size is known, presize it (`expected/0.75 + 1`, or `HashMap.newHashMap(n)` / Guava `Maps.newHashMapWithExpectedSize`) so it's allocated once.
4. **hashCode always returns a constant**: What does HashMap degrade into?
   - **A:** Every key lands in one bucket, so HashMap degrades into a single linked list with O(n) operations; Java 8+ treeifies past the threshold, but if keys aren't `Comparable` the tree is ordered only by `tieBreakOrder` and lookups may still scan the whole tree. A constant hashCode is legal but defeats the purpose of hashing.

**Key points:**

1. **Doubling**: Doubles once size exceeds capacity × 0.75.
2. **Low/high**: `hash & oldCap` decides "stay" vs "+oldCap".
3. **Two treeify conditions**: Chain ≥ 8 and capacity ≥ 64.
4. **Untreeify**: ≤ 6 reverts to a list.

---

### 12. ConcurrentHashMap internals

**Frequency:** High

**Question:** How does ConcurrentHashMap achieve thread safety? How do the Java 7 and Java 8 implementations differ?

**Solution:**

1. **Java 7 segment locking**: A `Segment[]` (each extends ReentrantLock), 16 segments by default, each a small hash table; maximum concurrency equals the segment count.
2. **Java 8 CAS + synchronized**: Segments are gone and the structure mirrors HashMap. Empty buckets get their first node via **CAS**; non-empty buckets are updated under **synchronized on the bucket's head node**, so lock granularity drops to a single bucket.
3. **Lock-free reads**: `Node.val` and `next` are `volatile`, so `get` never locks; table elements are read via `tabAt` with volatile semantics to guarantee visibility.
4. **Cooperative resizing**: Bucket migration work is split into strides (at least 16 buckets) across threads; migrated buckets hold a `ForwardingNode` (hash = -1), and other threads that hit one during put call `helpTransfer`.
5. **Counting**: `size` uses a `LongAdder`-style `baseCount + CounterCell[]` to avoid single-point CAS contention; `size()` is a weakly consistent estimate.
```java
map.merge(word, 1, Integer::sum);          // atomic compound operation
map.computeIfAbsent(k, x -> new ArrayList<>()).add(v); // note: the add itself is not atomic
```

**Evolution:**

1. **Hashtable → Collections.synchronizedMap → CHM**: From a table-wide lock, to segment locks, to per-bucket locks.
2. **Java 8**: CAS + synchronized + red-black trees (`TreeBin`), plus atomic APIs like `compute/merge`.
3. **Virtual threads**: In Java 21, blocking inside synchronized pins the carrier thread; fixed in Java 24 (JEP 491). Still avoid blocking IO inside mapping functions.

**Follow-ups:**

1. **Why no nulls**: A null from `get` can't distinguish "absent" from "mapped to null", and under concurrency you can't double-check with containsKey.
   - **A:** Under concurrency, a null from `get` can't tell "absent" from "mapped to null", and unlike HashMap you can't confirm with `containsKey` because another thread may change the map between the two calls. Banning null removes that ambiguity and keeps atomic operations like `get`, `putIfAbsent` and `compute` well-defined.
2. **Compound operations**: Why is `if (!map.containsKey(k)) map.put(k,v)` unsafe? What should you use?
   - **A:** It's a check-then-act compound: each call is thread-safe alone but the combination isn't atomic, so two threads can both see the key absent and both put, the second overwriting the first. Use the atomic `putIfAbsent`, `computeIfAbsent`, `merge` or `compute` instead.
3. **Recursive computeIfAbsent**: What happens if the mapping function modifies the same map (possible infinite loop in Java 8, `IllegalStateException` in 9+)?
   - **A:** The mapping function runs while holding the bin lock, so modifying the same map inside it (especially a key in the same bin) can spin forever on a ReservationNode in Java 8, while Java 9+ detects it and throws `IllegalStateException("Recursive update")`. Keep mapping functions short and side-effect-free, and compute recursive values (e.g. memoized Fibonacci) outside or via get-then-putIfAbsent.
4. **Why synchronized rather than ReentrantLock**: After lock optimizations it's cheap, and it saves a lock object per bucket.
   - **A:** Since JDK 6, synchronized benefits from lightweight locking, lock elision and other JVM optimizations, and with per-bin granularity contention is low, so performance matches ReentrantLock and keeps improving. Crucially it locks the bin's head node directly, avoiding a Lock object per bin and saving lots of memory, which is why Java 7's ReentrantLock-based Segments were dropped.

**Key points:**

1. **Java 8**: CAS for empty buckets, synchronized on the head node otherwise.
2. **Lock-free reads**: volatile guarantees visibility.
3. **Multi-threaded resizing**: ForwardingNode + helpTransfer.
4. **Atomic APIs**: Use compute/merge/putIfAbsent for compound operations.

---

### 13. ArrayList vs LinkedList

**Frequency:** High

**Question:** What's the difference between ArrayList and LinkedList? How does ArrayList grow?

**Solution:**

1. **Structure**: ArrayList is backed by a contiguous `Object[]`; LinkedList is a doubly linked list that also implements `Deque`.
2. **Complexity**: Random access is O(1) for ArrayList, O(n) for LinkedList; appending is amortized O(1) for both; inserting/removing in the middle costs ArrayList O(n) for `System.arraycopy`, while LinkedList also needs O(n) to find the position.
3. **ArrayList growth**: The no-arg constructor starts with an empty array that grows to **10** on the first add; after that each growth is **1.5×** (`old + (old >> 1)`), copied with `Arrays.copyOf`.
4. **Real-world performance**: Thanks to CPU cache locality, ArrayList beats LinkedList in nearly every scenario, and each LinkedList node costs roughly 24 extra bytes (object header + prev/next/item). For queues/stacks use `ArrayDeque`.
```java
List<Integer> list = new ArrayList<>(expectedSize); // presize to avoid repeated growth
Deque<Integer> stack = new ArrayDeque<>();         // replaces Stack and LinkedList
```
5. **Thread safety**: Neither is thread-safe; use `CopyOnWriteArrayList` (read-heavy) or `Collections.synchronizedList`.

**Evolution:**

1. **Vector/Stack → ArrayList/ArrayDeque**: Dropped method-level synchronized, leaving thread safety to the caller.
2. **Java 9 `List.of`**: Immutable lists that reject null.
3. **Java 21 SequencedCollection**: Unified `getFirst/getLast/reversed`; ArrayList now supports `getLast()` directly.

**Follow-ups:**

1. **Removing while iterating**: Why does `remove` inside for-each throw `ConcurrentModificationException`?
   - **A:** For-each uses an Iterator, and calling `list.remove` directly bumps `modCount` without updating the iterator's `expectedModCount`, so the next `next()` detects the mismatch and throws `ConcurrentModificationException`. Use `iterator.remove()` or Java 8+ `removeIf` instead.
2. **`remove(int)` vs `remove(Object)`**: What does `remove(1)` remove on a `List<Integer>`?
   - **A:** `remove(1)` removes the element at index 1, because overload resolution prefers `remove(int index)`, which needs no boxing. To remove the value 1, write `remove(Integer.valueOf(1))` or `remove((Object) 1)`.
3. **subList trap**: subList is a view — what happens if you access it after modifying the original list?
   - **A:** subList returns a view sharing the backing list and remembering its modCount; after a structural change (add/remove) to the original, accessing the subList throws `ConcurrentModificationException`, while changes through the subList write through to the original. Use `new ArrayList<>(list.subList(a, b))` for an independent copy.
4. **`Arrays.asList`**: Why can't you add to it?
   - **A:** `Arrays.asList` returns `Arrays`'s private fixed-size `ArrayList` that wraps the original array and doesn't override `add`/`remove`, so they fall to `AbstractList` and throw `UnsupportedOperationException`. It does support `set`, writing through to the array; wrap it in `new ArrayList<>(...)` when you need a growable list.

**Key points:**

1. **Default choice**: ArrayList for almost everything.
2. **Growth**: 1.5×; presize when you can.
3. **Queues and stacks**: Use ArrayDeque, not LinkedList/Stack.
4. **Locality**: Cache-friendly contiguous memory matters far more than theoretical complexity.

---

### 14. Fail-fast vs fail-safe iterators

**Frequency:** Medium

**Question:** What is fail-fast? How does `ConcurrentModificationException` arise? How do you correctly remove while iterating?

**Solution:**

1. **modCount mechanism**: ArrayList/HashMap maintain a `modCount` incremented on structural modification; an iterator records `expectedModCount` on creation and throws `ConcurrentModificationException` from `next()` if the two differ.
2. **Not concurrency-specific**: Calling `list.remove()` inside a for-each in a single thread triggers it too. Fail-fast is best-effort detection and cannot be relied on for concurrent correctness.
3. **Correct ways to remove**:
```java
list.removeIf(x -> x % 2 == 0);              // recommended, Java 8
Iterator<Integer> it = list.iterator();
while (it.hasNext()) if (it.next() < 0) it.remove(); // iterator remove syncs expectedModCount
```
4. **Fail-safe (weakly consistent)**: `CopyOnWriteArrayList` iterates over a snapshot — no exception, but new changes aren't visible; `ConcurrentHashMap` iterators are weakly consistent and may reflect some concurrent changes.
5. **Classic oddity**: Removing the second-to-last element doesn't throw — after `size` drops by 1, `hasNext()` returns false and the loop exits early.

**Evolution:**

1. **Java 1.2**: The collections framework introduced modCount and fail-fast iterators.
2. **Java 5**: `java.util.concurrent` added containers with weakly consistent iterators.
3. **Java 8**: Bulk operations like `removeIf`, `Map.entrySet().removeIf`, and `replaceAll` reduce hand-written iterate-and-remove code.

**Follow-ups:**

1. **Cost of CopyOnWrite**: Writes copy the whole array — what read/write ratio does it suit?
   - **A:** CopyOnWriteArrayList copies the whole array under a lock on every write, making writes O(n) and garbage-heavy, while reads are lock-free and iteration never throws CME. It suits small collections with reads vastly outnumbering writes (listener lists, config, allow/deny lists); for frequent writes or large data use `ConcurrentHashMap` or another concurrent structure.
2. **put of an existing key while iterating a HashMap**: Does it trigger CME? (Overwriting a value doesn't change modCount.)
   - **A:** No: putting an existing key only overwrites the value, which isn't a structural modification, so `modCount` doesn't change and iteration continues. Adding a new key or removing one does bump modCount and the next iteration step throws; to update values while iterating, prefer `entry.setValue` or `replaceAll`.
3. **Modifying the source collection inside a Stream**: What happens?
   - **A:** A stream's source must not be modified during pipeline execution (the non-interference requirement); structurally modifying a fail-fast source like ArrayList usually throws `ConcurrentModificationException` at the terminal operation, otherwise behavior is undefined. Collect results first and then modify the source, or use dedicated methods like `removeIf`.
4. **Is fail-fast reliable across threads**: Why can't you depend on it?
   - **A:** No, because `modCount` isn't volatile or synchronized, so another thread's changes may be invisible to the iterating thread and the check itself is racy; fail-fast is only best-effort bug detection. For concurrency use containers with weakly consistent or snapshot iterators like `ConcurrentHashMap` or `CopyOnWriteArrayList`.

**Key points:**

1. **modCount**: Counts structural modifications; checked during iteration.
2. **Single-threaded code triggers it too**: Calling remove directly inside for-each.
3. **Right approach**: `removeIf` or `Iterator.remove`.
4. **Concurrent containers**: Weakly consistent iterators don't throw CME.

---

### 15. LinkedHashMap and an LRU cache

**Frequency:** Medium

**Question:** How do you implement an LRU cache with LinkedHashMap? How does it work?

**Solution:**

1. **Structure**: LinkedHashMap extends HashMap; its `Entry` nodes add `before/after` pointers, forming a doubly linked list that maintains order.
2. **Two orderings**: **Insertion order** by default; with the constructor argument `accessOrder = true` it uses **access order**, and `get`/`put` hits move the node to the tail via `afterNodeAccess`.
3. **Eviction hook**: After insertion, `afterNodeInsertion` is called; if `removeEldestEntry` returns true, the list head (least recently used) is removed.
```java
class LruCache<K, V> extends LinkedHashMap<K, V> {
    private final int capacity;
    LruCache(int capacity) { super(16, 0.75f, true); this.capacity = capacity; }
    @Override protected boolean removeEldestEntry(Map.Entry<K, V> eldest) {
        return size() > capacity;
    }
}
```
4. **Thread safety**: In access-order mode `get` is itself a structural modification, so even concurrent reads are unsafe; wrap with `Collections.synchronizedMap`, or in production use **Caffeine** (W-TinyLFU, with a better hit rate than LRU).

**Evolution:**

1. **Hand-rolled doubly linked list + HashMap**: The classic O(1) interview implementation.
2. **Guava Cache → Caffeine**: Since Spring Boot 2 Caffeine is the recommended default, supporting expiry, size limits, and async loading.
3. **Java 21**: LinkedHashMap implements `SequencedMap`, adding `firstEntry/pollFirstEntry/putLast`.

**Follow-ups:**

1. **Hand-written LRU**: Without LinkedHashMap, how do you get O(1) get/put with a HashMap + doubly linked list?
   - **A:** Use a HashMap<K, Node> for O(1) lookup plus a doubly linked list with sentinel head/tail for recency: on get move the node to the head, on put insert at the head, and when over capacity evict the tail node and remove it from the map. The doubly linked list makes unlinking and inserting any node O(1).
2. **LRU vs LFU**: Why does scan-heavy traffic pollute LRU? How does W-TinyLFU fix it?
   - **A:** LRU only considers the most recent access, so one large scan (a full table walk, a crawler) flushes out the genuinely hot entries. W-TinyLFU tracks frequencies cheaply with a Count-Min Sketch, admits new items through a small LRU window and only promotes them if their frequency beats the main region's eviction victim, making it scan-resistant yet adaptive to bursts; Caffeine uses it.
3. **Concurrent LRU**: How do you reduce lock contention (striping, read buffers replayed asynchronously)?
   - **A:** Stripe the cache by key hash with an independent LRU per segment, trading global precision for concurrency; Caffeine instead records reads into lock-free striped ring buffers that are replayed in batches asynchronously onto the access-order list, with writes queued in a write buffer. The read path is nearly contention-free and the lock is taken only briefly during maintenance.
4. **TTL**: How do you add expiry to an LRU?
   - **A:** Store an expiry timestamp per entry, check it lazily on get (treating expired entries as misses and removing them), and proactively clean up via a scheduled task or an expiry-ordered structure like a priority queue or timing wheel. In production use Caffeine's `expireAfterWrite`/`expireAfterAccess`, which uses a hierarchical timing wheel for O(1) expiration.

**Key points:**

1. **Doubly linked list**: LinkedHashMap = HashMap + doubly linked list.
2. **accessOrder**: Set to true for access order.
3. **removeEldestEntry**: Override it for capacity-based eviction.
4. **Use Caffeine in production**: Don't build your own concurrent cache.

---

### 16. TreeMap, Comparable, and Comparator

**Frequency:** Medium

**Question:** What is TreeMap built on? How do Comparable and Comparator differ, and what goes wrong when a comparator is inconsistent with equals?

**Solution:**

1. **Underlying structure**: TreeMap is a **red-black tree** — `get/put/remove` are all O(log n) and keys are ordered; it implements `NavigableMap`, supporting range queries such as `floorKey`, `ceilingEntry`, and `headMap/tailMap/subMap`.
2. **Comparable vs Comparator**: `Comparable` is the class's own "natural order" (`compareTo`); `Comparator` is an external comparison strategy, and you can have several.
```java
Comparator<User> cmp = Comparator.comparing(User::dept)
        .thenComparing(User::age, Comparator.reverseOrder())
        .thenComparing(User::name, Comparator.nullsLast(Comparator.naturalOrder()));
var map = new TreeMap<User, Integer>(cmp);
```
3. **Consistency trap**: TreeMap/TreeSet **decide equality using compare only** and never call equals. If the comparator only compares age, two different users with the same age are treated as the same key and one overwrites the other.
4. **Comparison overflow**: `return a - b;` overflows when subtracting large numbers; use `Integer.compare(a, b)`.
5. **Typical uses**: Time-window/interval lookup (`floorEntry`), consistent-hashing rings (`ceilingEntry` to find the next node clockwise), leaderboards.

**Evolution:**

1. **Java 8**: Composable Comparator API (`comparing/thenComparing/reversed/nullsFirst`).
2. **Concurrent sorted maps**: `ConcurrentSkipListMap` uses a skip list for lock-free, ordered concurrent access.
3. **Java 21**: TreeMap is also a `SequencedMap`, with `firstEntry/lastEntry`.

**Follow-ups:**

1. **Why a red-black tree rather than AVL**: Fewer rotations on insert and delete.
   - **A:** A red-black tree is only approximately balanced (longest path at most twice the shortest), needing at most 2 rotations per insert and 3 per delete, while strictly balanced AVL may need O(log n) rotations on delete. For a general-purpose structure like TreeMap with frequent updates, cheap and predictable modifications outweigh slightly slower lookups.
2. **Consistent hashing**: How do you build a virtual-node ring with TreeMap?
   - **A:** Generate many virtual nodes per physical node (hashing `node#i`) and put them into a `TreeMap<Long, Node>` as the ring; for a request, hash the key and use `ceilingEntry(hash)` to find the next node clockwise, wrapping to `firstEntry()` if null. Virtual nodes (e.g. 100-200 per server) even out the load, and adding or removing a node only affects adjacent ranges.
3. **null keys**: Can TreeMap hold a null key?
   - **A:** Not with natural ordering: putting a null key throws `NullPointerException` from `compareTo` (Java 7+ checks even the first insertion). Only a null-tolerant Comparator such as `Comparator.nullsFirst(...)` allows null keys; null values are always allowed.
4. **Skip list vs red-black tree**: Why choose a skip list for concurrency?
   - **A:** Red-black tree updates can trigger rotations and recoloring across many nodes, which is hard to do lock-free with CAS and usually needs coarse locking. Skip list modifications are local, requiring only CAS on a few predecessor pointers, so they suit lock-free designs; that's why `ConcurrentSkipListMap` uses a skip list, trading some memory for a highly concurrent sorted map.

**Key points:**

1. **Red-black tree**: Ordered, O(log n), supports range queries.
2. **compare defines equality**: Comparators should be consistent with equals.
3. **Avoid subtraction**: Use `Integer.compare`.
4. **Concurrent and ordered**: Use ConcurrentSkipListMap.

---

<!-- #endregion -->

<!-- #region Java · 3. Concurrency (17–28) -->

### 17. Thread states and lifecycle

**Frequency:** High

**Question:** What states can a Java thread be in, and how does it move between them? What's the difference between `sleep` and `wait`?

**Solution:**

1. **Six states** (`Thread.State`): `NEW`, `RUNNABLE` (covers both OS-level ready and running, and also threads blocked in socket IO), `BLOCKED` (waiting to enter a synchronized monitor), `WAITING` (indefinite wait), `TIMED_WAITING` (bounded wait), `TERMINATED`.
2. **Transitions**: `start()` → RUNNABLE; losing a synchronized race → BLOCKED; `wait()`/`join()`/`LockSupport.park()` → WAITING; `sleep(n)`/`wait(n)`/`parkNanos` → TIMED_WAITING. Note that a thread blocked in `ReentrantLock.lock()` is **WAITING** (park-based), not BLOCKED.
3. **sleep vs wait**: `sleep` is a static Thread method that **does not release locks**; `wait` is an Object method that must be called inside synchronized (otherwise `IllegalMonitorStateException`), **releases the monitor**, and must re-acquire the lock after being notified.
```java
synchronized (lock) {
    while (!condition) lock.wait(); // use while to guard against spurious wakeups
    doWork();
}
```
4. **Interruption**: `interrupt()` just sets a flag; a thread in sleep/wait/join throws `InterruptedException` and **clears** the flag, so after catching it you should restore the interrupt (`Thread.currentThread().interrupt()`) or propagate it.

**Evolution:**

1. **stop/suspend deprecated**: `Thread.stop()` releases locks at arbitrary points and corrupts data; deprecated since Java 1.2, and since Java 20 it simply throws.
2. **Java 5 LockSupport/Condition**: `park/unpark` became the blocking primitive of j.u.c; Condition supports multiple wait queues.
3. **Java 21 virtual threads**: Follow the same six states, but unmount from the carrier thread when blocked.

**Follow-ups:**

1. **States in jstack**: Why does a thread stuck in `socketRead0` show as RUNNABLE?
   - **A:** Java thread states reflect only the JVM's view; a blocking socket read waits for kernel I/O inside a native method the JVM doesn't track as waiting, so it stays RUNNABLE. Many RUNNABLE threads in `socketRead0` usually mean a slow downstream or missing read timeout, so configure `SO_TIMEOUT` or the client's readTimeout.
2. **notify vs notifyAll**: When does using notify lose a wakeup?
   - **A:** notify wakes one arbitrary waiter, so when threads wait on different conditions on the same monitor (e.g. producers and consumers sharing a lock) it may wake one whose condition isn't met; it goes back to waiting and the thread that should run is never woken, losing the signal or stalling everyone. Use notifyAll unless all waiters are interchangeable, or separate queues with Condition.
3. **Calling start twice**: What happens if you call start twice on the same Thread?
   - **A:** The second call throws `IllegalThreadStateException`, because start checks that `threadStatus` is 0 (NEW) and a started thread can never return to that state. Thread objects are single-use; to rerun a task create a new Thread or submit it to an executor.
4. **run vs start**: What's different about calling run directly?
   - **A:** Calling `run()` directly is just an ordinary method call executed synchronously on the current thread, with no new thread and no concurrency. `start()` asks the JVM via a native call to create an OS thread, which then invokes `run()` on that new thread.

**Key points:**

1. **Six states**: NEW/RUNNABLE/BLOCKED/WAITING/TIMED_WAITING/TERMINATED.
2. **BLOCKED is synchronized-only**: Blocking on a Lock shows as WAITING.
3. **sleep keeps the lock; wait releases it**.
4. **Cooperative interruption**: Interruption is cooperative — don't swallow InterruptedException.

---

### 18. How synchronized works and lock escalation

**Frequency:** High

**Question:** How is synchronized implemented under the hood? What does the lock escalation process look like?

**Solution:**

1. **Bytecode level**: Synchronized blocks compile to `monitorenter`/`monitorexit` (with an extra monitorexit on the exception path); synchronized methods use the `ACC_SYNCHRONIZED` method flag.
2. **Monitor**: Each object can be associated with an `ObjectMonitor` (C++), holding `_owner`, `_recursions` (reentrancy count), `_EntryList` (contention queue), and `_WaitSet` (threads in wait).
3. **Mark Word in the object header**: On a 64-bit JVM the low 2–3 bits are lock flags: `01` unlocked/biased, `00` lightweight lock, `10` heavyweight lock, `11` GC mark.
4. **Lock escalation**:
   - **Biased lock**: The Mark Word records a thread ID; the same thread re-entering needs no CAS.
   - **Lightweight lock**: Under alternating contention, the thread creates a Lock Record in its stack frame and CASes the Mark Word to point at it; on failure it spins adaptively.
   - **Heavyweight lock**: When spinning fails it inflates to an ObjectMonitor and threads park (involving kernel-mode switches). Locks generally only escalate, never downgrade.
5. **Lock optimizations**: The JIT performs **lock elision** (escape analysis proves the object doesn't escape) and **lock coarsening** (merging adjacent synchronized blocks).

**Evolution:**

1. **Java 6**: Introduced biased locking, lightweight locking, and adaptive spinning, bringing synchronized close to ReentrantLock performance.
2. **Java 15 (JEP 374)**: Biased locking disabled by default and deprecated (revocation needs a safepoint, and the benefit is marginal for modern apps); removed in Java 18.
3. **Java 21+**: A new lightweight-locking implementation (`LM_LIGHTWEIGHT`, default since Java 23); Java 24 (JEP 491) stops virtual threads from pinning their carrier when blocking inside synchronized.

**Follow-ups:**

1. **What gets locked**: Instance methods lock `this`, static methods lock the Class object; the two don't interfere.
   - **A:** Synchronized instance methods lock `this` and static ones lock the Class object; these are different monitors, so one thread can run a synchronized instance method while another runs a synchronized static method. It also means guarding a static field with an instance lock is wrong because it provides no mutual exclusion.
2. **Reentrancy**: Why doesn't a subclass synchronized method calling a parent synchronized method deadlock?
   - **A:** synchronized is reentrant: the monitor records the owning thread and a recursion count, so the same thread re-acquiring the lock just increments the count and decrements it on exit. Both the subclass method and the parent method called via `super` lock the same `this`, so there's no deadlock.
3. **synchronized vs ReentrantLock**: Differences in interruptibility, timeouts, fairness, and multiple condition queues.
   - **A:** ReentrantLock supports interruptible acquisition (`lockInterruptibly`), timed `tryLock`, optional fairness and multiple `Condition` queues, so use it when you need those. synchronized is simpler, releases automatically on exceptions, is well optimized by the JVM, and its virtual-thread pinning issue was fixed in Java 24, so prefer it when you don't need the extras.
4. **hashCode and biased locking**: Why can't an object be biased after `identityHashCode` is called?
   - **A:** Biased locking stores the owner thread ID in the Mark Word, and the identity hashCode must also be stored in the same Mark Word bits once computed, so they conflict. An object with an identity hash can't be biased, and computing it on a biased object revokes the bias and inflates the lock; biased locking was disabled by default in JDK 15 and removed in JDK 18 anyway.

**Key points:**

1. **monitor**: Based on object monitors, monitorenter/monitorexit.
2. **Mark Word**: Lock state lives in the object header.
3. **Escalation path**: Unlocked → (biased) → lightweight → heavyweight.
4. **Biased locking is gone**: Disabled by default in Java 15, removed in 18.

---

### 19. volatile, the JMM, and happens-before

**Frequency:** High

**Question:** What is the Java Memory Model? What does volatile guarantee, and what doesn't it?

**Solution:**

1. **JMM abstraction**: Each thread has working memory (registers/CPU caches) while shared variables live in main memory. The JMM defines rules for **visibility, ordering, and atomicity** across threads and expresses its guarantees to programmers through happens-before relationships.
2. **What volatile guarantees**: **Visibility** (writes are flushed to main memory immediately, reads come from main memory) and **ordering** (no reordering — StoreStore barrier before a write, StoreLoad after; on x86 this shows up as a `lock addl` prefix).
3. **volatile doesn't guarantee atomicity**: `count++` is a three-step read-modify-write and still loses updates across threads; use `AtomicInteger` or a lock.
4. **happens-before rules**: Program order, monitor lock (unlock hb subsequent lock), volatile (write hb subsequent read), thread start (start hb actions in the thread), thread termination (thread actions hb join returning), and transitivity.
```java
volatile boolean ready; int data;
// Thread A
data = 42; ready = true;      // volatile write
// Thread B
if (ready) assert data == 42; // after the volatile read, data is guaranteed visible (transitivity)
```
5. **Typical uses**: Status flags, the instance field of a DCL singleton, single-writer/multi-reader config references.

**Evolution:**

1. **JSR-133 (Java 5)**: Fixed the old memory model and strengthened volatile semantics (no reordering with plain variables), making DCL work.
2. **Java 9 VarHandle**: Offers plain/opaque/acquire-release/volatile memory-ordering modes, replacing Unsafe.
3. **False sharing**: Java 8 `@Contended` pads cache lines (used by LongAdder and ConcurrentHashMap's CounterCell).

**Follow-ups:**

1. **Why DCL needs volatile**: What goes wrong if the three steps of `new` (allocate, initialize, assign) are reordered?
   - **A:** `new` can be reordered to allocate memory, publish the reference to instance, and only then run the constructor, so another thread passing the outer null check returns a half-constructed object with uninitialized fields. A volatile write forbids that reordering and establishes happens-before, so any thread seeing the reference also sees a fully initialized object.
2. **volatile vs synchronized**: When is volatile enough?
   - **A:** volatile guarantees visibility and ordering but not atomicity of compound actions, so it's enough when there's a single writer, or when writes don't depend on the current value (status flags, switches, publishing immutable objects). Read-modify-write like `count++` or invariants spanning multiple variables need synchronized, locks or atomic classes.
3. **long/double atomicity**: Is a write to a non-volatile 64-bit long atomic on a 32-bit JVM?
   - **A:** No: the JLS permits non-volatile long/double writes to be split into two 32-bit halves, so on a 32-bit JVM another thread may read a torn value mixing halves from different writes. Declaring it volatile makes reads and writes atomic; 64-bit JVMs are atomic in practice, but the spec doesn't promise it.
4. **MESI and volatile**: With a cache-coherence protocol, why are memory barriers still needed (store buffers, invalidate queues)?
   - **A:** MESI keeps cache lines coherent, but CPUs add store buffers (writes parked before broadcasting) and invalidate queues (invalidations processed lazily) to avoid stalls, which make writes invisible to other cores or reads stale, causing visibility and reordering issues. Memory barriers drain the store buffer and process the invalidate queue, and volatile is implemented by emitting these barriers (e.g. a `lock`-prefixed instruction on x86).

**Key points:**

1. **Visibility + ordering**: volatile guarantees both.
2. **Not atomicity**: Use Atomic classes or locks for compound operations.
3. **happens-before**: The only basis for reasoning about concurrent correctness.
4. **Barriers**: volatile is implemented with memory barriers.

---

### 20. CAS, ABA, and atomic classes

**Frequency:** High

**Question:** What is CAS? What are its problems? How do you choose between AtomicLong and LongAdder?

**Solution:**

1. **How CAS works**: Compare-And-Swap compares a memory value to an expected value and updates it if they match, with atomicity guaranteed by a CPU instruction (x86 `lock cmpxchg`). Java exposes it via `Unsafe`/`VarHandle`; `AtomicInteger.incrementAndGet` is a CAS spin loop.
2. **Three problems**: **ABA** (a value goes A → B → A and CAS can't tell); **spin overhead** (under heavy contention, many failed retries burn CPU); **single-variable only** atomicity.
3. **Fixing ABA**: Add a version — `AtomicStampedReference` (int stamp) or `AtomicMarkableReference` (boolean mark).
```java
var ref = new AtomicStampedReference<>(node, 0);
int[] stamp = new int[1];
Node cur = ref.get(stamp);
ref.compareAndSet(cur, next, stamp[0], stamp[0] + 1);
```
4. **LongAdder**: Spreads out the hotspot — without contention it updates `base`; under contention each thread hashes by probe to a different `Cell` (padded with `@Contended` against false sharing), and `sum()` adds them up. High-concurrency counting throughput can be an order of magnitude higher than AtomicLong, but `sum()` isn't an exact snapshot.
5. **Choosing**: Use AtomicLong when you need exact CAS semantics (sequence generation, `compareAndSet`); use LongAdder for statistics (QPS, metrics).

**Evolution:**

1. **Java 5**: `java.util.concurrent.atomic` introduced the atomic classes.
2. **Java 8**: `LongAdder`, `LongAccumulator`; `AtomicInteger.getAndUpdate/accumulateAndGet` for functional updates.
3. **Java 9 VarHandle**: Atomic classes moved from Unsafe to VarHandle underneath, adding weak CAS (`weakCompareAndSet`).

**Follow-ups:**

1. **Real ABA damage**: What bug does ABA cause when popping from a lock-free stack?
   - **A:** Thread 1 reads top=A and plans to CAS it to A.next=B, then stalls; thread 2 pops A and B and pushes A back, so top is A again but B is gone. Thread 1's CAS succeeds and sets top to the removed (possibly reused) B, corrupting the stack and losing nodes; `AtomicStampedReference` with a version stamp prevents it.
2. **Spin limits**: How do you back off or fall back to a lock after too many CAS failures?
   - **A:** After failures apply exponential backoff (`Thread.onSpinWait()` plus increasingly long parks) to reduce cache-line contention, or cap the spin count and fall back to a lock or queue beyond it. For highly contended counters, switch to `LongAdder` to spread the hotspot instead of letting CAS fail repeatedly.
3. **Multi-variable atomicity**: How do you wrap several fields in an immutable object and CAS them together with `AtomicReference`?
   - **A:** Wrap the related fields in an immutable object (e.g. `record Range(int lo, int hi)`) held by an `AtomicReference<Range>`; to update, read the old object, build a new one and `compareAndSet(old, newObj)`, retrying on failure. Because the object is immutable, a single reference swap updates all fields atomically and preserves invariants.
4. **AtomicIntegerFieldUpdater**: When does it save memory?
   - **A:** When many objects each need an atomic field, a `volatile int` field plus one static shared `AtomicIntegerFieldUpdater` avoids a separate AtomicInteger instance per object (about 16 bytes of header plus a reference). Typical users are Netty's reference counts and queue-node states; Java 9+ `VarHandle` achieves the same.

**Key points:**

1. **Optimistic locking**: CAS is a hardware-level atomic compare-and-swap.
2. **ABA**: Solve with version stamps.
3. **High-concurrency counting**: Use LongAdder.
4. **Single-variable limit**: Wrap multiple variables in an immutable object.

---

### 21. AQS and ReentrantLock

**Frequency:** High

**Question:** What is AQS? How is ReentrantLock built on it? What's the difference between fair and non-fair locks?

**Solution:**

1. **AQS core**: `AbstractQueuedSynchronizer` = a `volatile int state` + a **doubly linked FIFO wait queue (a CLH variant)**. Subclasses define the meaning of state by overriding `tryAcquire/tryRelease` (exclusive) or `tryAcquireShared/tryReleaseShared` (shared); AQS handles queuing, blocking (`LockSupport.park`), and wakeups.
2. **ReentrantLock**: state is the reentrancy count. `lock()` CASes state from 0 to 1 and records the owner; the owner re-entering increments state; `unlock()` only releases once it's back to 0, then wakes the successor at the head of the queue.
3. **Fair vs non-fair**: A non-fair lock (the default) tries a direct CAS on `lock` and only queues if that fails; a fair lock checks `hasQueuedPredecessors()` first. Non-fair has higher throughput (fewer wakeup switches) but can starve threads.
4. **Capabilities beyond synchronized**: `lockInterruptibly()`, `tryLock(timeout)`, fairness policy, multiple `Condition`s.
```java
lock.lock();
try { while (queue.isEmpty()) notEmpty.await(); return queue.poll(); }
finally { lock.unlock(); } // must release in finally
```
5. **The AQS family**: `CountDownLatch`, `Semaphore`, `ReentrantReadWriteLock` (high 16 bits of state for reads, low 16 for writes), `ThreadPoolExecutor.Worker`.

**Evolution:**

1. **Java 5**: Doug Lea designed AQS as a unified synchronizer framework.
2. **Java 8 StampedLock**: Optimistic reads take no lock, beating read-write locks for read-heavy workloads (but it's non-reentrant and has no Condition support).
3. **Java 14+**: AQS node structure rewritten to simplify cancellation; virtual-thread friendly (park-based, no pinning).

**Follow-ups:**

1. **Why a doubly linked queue**: Cancelling a node requires finding its predecessor.
   - **A:** AQS's CLH-variant queue is doubly linked because a cancelled node (timeout or interrupt) must unlink itself by finding its predecessor and making it skip over, and waiters check the predecessor's status. next pointers speed up waking the successor but can be unreliable, so AQS falls back to traversing prev from the tail to find a valid successor.
2. **Read-write lock upgrade**: Can you acquire the write lock while holding the read lock (no — it deadlocks)? How do you downgrade?
   - **A:** No, `ReentrantReadWriteLock` doesn't support upgrading: requesting the write lock while holding a read lock blocks forever because the write lock waits for all readers, including yourself. Downgrading works: while holding the write lock acquire the read lock, then release the write lock, so you keep seeing your own write with no other writer sneaking in.
3. **Condition vs wait/notify**: Benefits of multiple condition queues.
   - **A:** One Lock can create multiple Conditions, each with its own wait queue, e.g. `notFull` and `notEmpty` in a bounded buffer, so `signal` wakes exactly the right kind of thread and avoids notifyAll's thundering herd and spurious wakeups. Condition also offers richer waits like `awaitNanos` and `awaitUninterruptibly`.
4. **Forgetting unlock**: Why does an exception then block other threads forever?
   - **A:** Explicit locks aren't released automatically on exceptions as synchronized monitors are; if code after `lock()` throws without reaching `unlock()`, the state never returns to 0 and other threads block forever. Always use `lock(); try { ... } finally { unlock(); }`, with `lock()` outside the try.

**Key points:**

1. **state + queue**: AQS is the skeleton of j.u.c synchronizers.
2. **Reentrancy count**: state records the reentry count.
3. **Non-fair by default**: Throughput first.
4. **Release in finally**: Explicit locks must be unlocked in finally.

---

### 22. Thread pool parameters and rejection policies

**Frequency:** High

**Question:** What are the core parameters of ThreadPoolExecutor? What happens after a task is submitted? Why shouldn't you create pools via Executors?

**Solution:**

1. **Seven parameters**: `corePoolSize`, `maximumPoolSize`, `keepAliveTime`, `unit`, `workQueue`, `threadFactory`, `handler` (rejection policy).
2. **Submission flow**: Threads < core → create a core thread; otherwise enqueue; if the queue is full and threads < max → create a non-core thread; otherwise apply the rejection policy. Note it **queues first, then grows to max** — the opposite of what many people expect.
3. **Four rejection policies**: `AbortPolicy` (default, throws `RejectedExecutionException`), `CallerRunsPolicy` (runs on the caller's thread — natural backpressure), `DiscardPolicy` (silently drops), `DiscardOldestPolicy` (drops the oldest and resubmits).
4. **Executors pitfalls**: `newFixedThreadPool`/`newSingleThreadExecutor` use an **unbounded** `LinkedBlockingQueue`, so tasks pile up until OOM; `newCachedThreadPool` has a max of `Integer.MAX_VALUE` threads and can spawn huge numbers of them.
```java
var pool = new ThreadPoolExecutor(8, 16, 60, TimeUnit.SECONDS,
        new ArrayBlockingQueue<>(1000),
        Thread.ofPlatform().name("order-", 0).factory(),
        new ThreadPoolExecutor.CallerRunsPolicy());
```
5. **Sizing rules of thumb**: CPU-bound ≈ cores + 1; IO-bound ≈ cores × (1 + wait time / compute time). Ultimately rely on load tests and monitoring (active threads, queue length, rejections), and support dynamic tuning.

**Evolution:**

1. **Java 7 ForkJoinPool**: Work stealing; Java 8 `parallelStream`/`CompletableFuture` use the `commonPool` by default.
2. **Dynamic thread pools**: Adjust at runtime via `setCorePoolSize/setMaximumPoolSize`, driven by a config center (the approach of Meituan's DynamicTp).
3. **Java 21 virtual threads**: For IO-bound tasks use `Executors.newVirtualThreadPerTaskExecutor()` — no more pooling threads; limit concurrency with a Semaphore instead.

**Follow-ups:**

1. **Swallowed exceptions**: Why can't you see exceptions from tasks passed to `submit`? What about `execute`?
   - **A:** `submit` wraps the task in a `FutureTask`, which catches the exception and stores it in the Future; it's only rethrown as `ExecutionException` when you call `future.get()`, otherwise it's silently swallowed. With `execute`, the exception propagates, kills the worker thread and goes to the `UncaughtExceptionHandler` (printing the stack trace by default), and the pool replaces the thread.
2. **Reclaiming core threads**: What does `allowCoreThreadTimeOut(true)` do?
   - **A:** By default core threads live forever even when idle; with `allowCoreThreadTimeOut(true)` they are also reclaimed after `keepAliveTime`, so the pool can shrink to zero. It suits bursty traffic or apps with many small pools, saving threads and memory at the cost of recreating threads when load returns.
3. **Graceful shutdown**: `shutdown` vs `shutdownNow`, combined with `awaitTermination`.
   - **A:** `shutdown` stops accepting new tasks but finishes running and queued ones; `shutdownNow` interrupts running tasks and returns the queued, never-started tasks. The standard graceful pattern is `shutdown()`, then `awaitTermination(timeout)`, and on timeout call `shutdownNow()` and wait again, handling interruption properly.
4. **Tomcat's thread pool**: Why was it changed to "grow threads first, then queue"?
   - **A:** The JDK pool queues tasks once core threads are busy and only grows toward max when the queue is full, which suits CPU-bound work but makes I/O-bound web requests wait in the queue while capacity sits unused. Tomcat's custom `TaskQueue` returns false from `offer` while the thread count is below max, forcing the pool to spawn threads first and lowering request latency.

**Key points:**

1. **Flow**: core → queue → max → reject.
2. **Bounded queues**: No unbounded queues; construct pools manually.
3. **Named threads**: A custom ThreadFactory makes troubleshooting easier.
4. **Backpressure**: CallerRunsPolicy provides simple backpressure.

---

### 23. How ThreadLocal works and memory leaks

**Frequency:** High

**Question:** How does ThreadLocal work? Why can it leak memory? What should you watch out for when using it with thread pools?

**Solution:**

1. **Data structure**: Each `Thread` holds a `ThreadLocalMap threadLocals` whose keys are ThreadLocal objects (**weak references**) and whose values are **strong references**; ThreadLocalMap uses open addressing (linear probing) with Fibonacci hashing (`0x61c88647`).
2. **Why it leaks**: Once external strong references to the ThreadLocal disappear, the key is GC'd to null, but the value is still strongly reachable via `Thread → ThreadLocalMap → Entry → value`. Pool threads live a long time, so the value is never freed. `get/set/remove` opportunistically clean some stale entries, but there's no guarantee.
3. **Data bleeding across requests in pools**: Thread reuse means a value set by one request (e.g. user context) can be read by the next — more dangerous than the leak itself.
```java
private static final ThreadLocal<UserCtx> CTX = new ThreadLocal<>();
try {
    CTX.set(ctx);
    handle();
} finally {
    CTX.remove(); // must clean up
}
```
4. **Parent-to-child propagation**: `InheritableThreadLocal` only copies when a child thread is created, which doesn't help with pools; use Alibaba's `TransmittableThreadLocal`, or capture/restore manually when submitting tasks.

**Evolution:**

1. **Weak-reference keys**: Designed to reduce leaks, but they can't eliminate them.
2. **Java 21 virtual threads**: Support ThreadLocal, but a million virtual threads each holding a copy eats lots of memory — don't use it to cache large objects.
3. **ScopedValue (preview in Java 21, final in Java 25)**: Immutable, scope-bounded, automatically released, and efficiently inherited by StructuredTaskScope subtasks — the replacement for ThreadLocal.

**Follow-ups:**

1. **Why weak keys but not weak values**: A weakly referenced value could be collected early, making get return null.
   - **A:** The key is the ThreadLocal itself, which usually has an external strong reference (e.g. a static field); the weak key just lets the entry's key be collected once the ThreadLocal is no longer used. The value is referenced only by the Entry, so making it weak would let GC reclaim it while still in use and `get` would return null, which is unacceptable; the trade-off is you must call `remove` to avoid value leaks.
2. **static ThreadLocal**: Why is it recommended to declare it static final?
   - **A:** `static final` means one ThreadLocal instance per class serves as the key, instead of each object creating its own and piling up entries in every thread's ThreadLocalMap. The static strong reference also keeps the key from being collected, which means stale entries are never auto-cleaned, so in thread pools you must `remove()` in a finally block.
3. **Hash collisions**: Why does ThreadLocalMap use linear probing rather than chaining?
   - **A:** A ThreadLocalMap usually holds few entries, and open addressing with a plain array is more compact and cache-friendly with no node overhead; hashes incremented by the golden-ratio constant `0x61c88647` spread entries very evenly, so collisions are rare. Linear probing also makes it easy to expunge stale null-key entries while probing.
4. **MDC logging**: How do you fix SLF4J MDC losing the traceId on async threads?
   - **A:** MDC is ThreadLocal-based, so context is lost when work moves to a pool thread. Capture it with `MDC.getCopyOfContextMap()` at submission, call `setContextMap` before the task runs and `clear` in finally; in Spring configure a `TaskDecorator` on `ThreadPoolTaskExecutor`, or rely on Micrometer Tracing's context propagation.

**Key points:**

1. **Data lives on the thread**: ThreadLocal is just the key; values live in the Thread's map.
2. **Weak key, strong value**: Values leak when threads are long-lived.
3. **remove in finally**: Always remove after use to prevent leaks and data bleeding.
4. **Modern replacement**: Prefer ScopedValue in the virtual-thread era.

---

### 24. Async orchestration with CompletableFuture

**Frequency:** High

**Question:** What problems with Future does CompletableFuture solve? How do you orchestrate multiple async tasks and handle exceptions?

**Solution:**

1. **Shortcomings of Future**: `get()` can only block; there are no callbacks, no composition, and no manual completion. CompletableFuture implements `CompletionStage`, supporting chained non-blocking orchestration.
2. **Common APIs**: Start with `supplyAsync/runAsync`; `thenApply` (transform), `thenCompose` (flatten-chain another async step), `thenCombine` (merge two); aggregate with `allOf/anyOf`.
3. **Exception handling**: `exceptionally` (handles only the exception), `handle` (gets both result and exception), `whenComplete` (side-channel observation, doesn't change the result). Exceptions are wrapped as `CompletionException` along the chain.
```java
var user  = CompletableFuture.supplyAsync(() -> userSvc.get(id), ioPool);
var order = CompletableFuture.supplyAsync(() -> orderSvc.list(id), ioPool);
UserView view = user.thenCombine(order, UserView::new)
        .orTimeout(2, TimeUnit.SECONDS)
        .exceptionally(ex -> UserView.fallback(id))
        .join();
```
4. **Thread-pool trap**: Without an executor it uses `ForkJoinPool.commonPool()` (parallelism = cores - 1); blocking IO tasks saturate it and starve other users such as parallelStream. **Always pass a dedicated pool for IO tasks**.
5. **Where non-Async callbacks run**: `thenApply` runs on the thread that completed the previous stage; if that stage had already completed at registration time, it runs on the calling thread.

**Evolution:**

1. **Java 8**: Introduced CompletableFuture.
2. **Java 9**: `orTimeout`, `completeOnTimeout`, `delayedExecutor`, `failedFuture`.
3. **Java 21 virtual threads + structured concurrency**: Write synchronous-style blocking code, and use `StructuredTaskScope` for unified cancellation and error propagation across concurrent subtasks, reducing callback chains.

**Follow-ups:**

1. **thenApply vs thenCompose**: Analogous to map vs flatMap.
   - **A:** `thenApply` takes a function returning a plain value, mapping `CF<T>` to `CF<U>`; `thenCompose` takes a function returning a `CompletableFuture` and flattens it so you don't get `CF<CF<U>>`. Use thenCompose when the next step is itself async (e.g. another remote call), just as flatMap flattens nested streams.
2. **Getting results from allOf**: allOf returns `CompletableFuture<Void>` — how do you collect all results?
   - **A:** allOf only signals completion, so collect results from the original futures: `CompletableFuture.allOf(fs).thenApply(v -> fs.stream().map(CompletableFuture::join).toList())`. Since all futures are done by then, `join` doesn't block; note allOf completes exceptionally if any fails, so add `exceptionally`/`handle`.
3. **Cancellation propagation**: Can `cancel(true)` interrupt a running task?
   - **A:** No: CompletableFuture's `cancel(true)` ignores `mayInterruptIfRunning` and just completes the future exceptionally with `CancellationException`, so the running task isn't interrupted. Cancellation also doesn't propagate upstream to source futures, only to dependent stages; for real interruption keep your own Future/thread handle or check a cancellation flag.
4. **Lost context**: How do you propagate traceId/ThreadLocal through an async chain?
   - **A:** Async stages may run on any pool thread, so ThreadLocals don't follow automatically. Pass a custom Executor wrapped with a decorator that captures context at submission, restores it during execution and clears it afterwards (e.g. Micrometer's `ContextExecutorService` or Spring's `TaskDecorator`), or consider `ScopedValue` on Java 21+.

**Key points:**

1. **Composable**: thenApply/thenCompose/thenCombine/allOf.
2. **Exceptions**: exceptionally/handle; watch for CompletionException wrapping.
3. **Specify a pool**: Don't use commonPool for IO tasks.
4. **Timeouts**: Use Java 9 `orTimeout` as a safety net.

---

### 25. Virtual threads (Java 21)

**Frequency:** High

**Question:** What are virtual threads? How do they differ from platform threads? Where do they fit, and what are the pitfalls?

**Solution:**

1. **What they are**: Virtual threads are JVM-managed user-mode threads (JEP 444, final in Java 21), **M:N scheduled** onto a small number of carrier threads (by default a ForkJoinPool with parallelism = CPU cores). Their stacks are stored as segmented heap objects starting at just a few hundred bytes, so you can easily create **millions**.
2. **Blocking means unmounting**: When a virtual thread hits blocking IO, `sleep`, or `LockSupport.park`, the JDK copies its stack frames to the heap and **unmounts** it, freeing the carrier to run other virtual threads; when IO is ready it's mounted again and resumes.
```java
try (var exec = Executors.newVirtualThreadPerTaskExecutor()) {
    IntStream.range(0, 100_000).forEach(i ->
        exec.submit(() -> { Thread.sleep(Duration.ofSeconds(1)); return i; }));
} // 100k tasks finish in about 1 second
```
3. **Where they fit**: IO-bound, thread-per-request services (HTTP, JDBC, RPC calls), giving near-reactive throughput with synchronous code. In Spring Boot 3.2+ just set `spring.threads.virtual.enabled=true`.
4. **Pitfalls**: **Pinning** — blocking inside a `synchronized` block or a native frame can't unmount and holds the carrier (diagnose on Java 21 with `-Djdk.tracePinnedThreads=full`); **don't pool** virtual threads; limit downstream concurrency with a Semaphore rather than pool size; lots of ThreadLocals eat memory; CPU-bound work gains nothing.

**Evolution:**

1. **Project Loom**: Preview in Java 19/20, final in Java 21.
2. **Java 24 (JEP 491)**: synchronized no longer causes pinning, so blocking inside synchronized blocks is fine.
3. **Structured concurrency and ScopedValue**: Companion APIs, in preview since Java 21 and still evolving; ScopedValue became final in Java 25.

**Follow-ups:**

1. **Compared to Go goroutines**: Both are M:N, but Java virtual threads aren't preemptive (they only switch at blocking points).
   - **A:** Both use M:N scheduling of many user-mode threads over few carrier/OS threads, but Go has had signal-based async preemption since 1.14, while Java virtual threads only yield the carrier at blocking points (I/O, locks, `park`, sleep). A long CPU-bound loop in a virtual thread monopolizes its carrier, so virtual threads suit I/O-bound rather than CPU-bound work.
2. **Connection-pool bottleneck**: What happens when 100k virtual threads hit a database with only 20 connections?
   - **A:** The bottleneck shifts to the pool: only 20 threads get connections and the rest block waiting (cheap for virtual threads), but you get connection-acquire timeouts, piling requests and latency spikes, and the database gets no faster. Virtual threads remove the thread limit, not downstream limits, so you still need Semaphore-based throttling, sensible pool sizes and timeouts.
3. **Is reactive still needed**: Trade-offs between WebFlux and virtual threads (backpressure, streaming).
   - **A:** For most request/response I/O-bound services, virtual threads give near-reactive throughput with plain blocking code that's easier to write and debug, so WebFlux is no longer needed just for scalability. Reactive still wins for backpressure, streaming (SSE, WebSocket, unbounded streams) and complex async composition, and systems already built on Reactor needn't migrate.
4. **Monitoring**: How do you troubleshoot with the JFR event `jdk.VirtualThreadPinned`?
   - **A:** When a virtual thread blocks while pinned (in Java 21, inside synchronized or a native frame), JFR records a `jdk.VirtualThreadPinned` event (20ms threshold by default) with a stack trace. Record with `jcmd <pid> JFR.start` or `-XX:StartFlightRecording`, inspect the stacks in JMC to locate the code, then replace synchronized with ReentrantLock or upgrade to Java 24+ where JEP 491 removed synchronized pinning.

**Key points:**

1. **Lightweight**: Million-scale concurrency; carriers are released when blocked.
2. **IO-bound benefits**: No gain for CPU-bound work.
3. **Don't pool**: One virtual thread per task; throttle with a Semaphore.
4. **Watch for pinning**: On Java 21–23 avoid blocking inside synchronized.

---

### 26. Deadlocks: causes and diagnosis

**Frequency:** High

**Question:** What conditions cause a Java deadlock? How do you locate and prevent deadlocks in production?

**Solution:**

1. **Four necessary conditions**: Mutual exclusion, hold and wait, no preemption, circular wait. Break any one and deadlock is impossible.
2. **Typical code**: Two threads acquire two locks in opposite order.
```java
// Thread 1: synchronized(a){ synchronized(b){...} }
// Thread 2: synchronized(b){ synchronized(a){...} }
// Fix: lock in a global order, e.g. sorted by id
Object first = a.id < b.id ? a : b, second = first == a ? b : a;
synchronized (first) { synchronized (second) { transfer(); } }
```
3. **Locating it**: `jstack <pid>` prints `Found one Java-level deadlock` at the end, listing which locks each thread holds and waits for; you can also use `jcmd <pid> Thread.print`, the "Detect Deadlock" feature in JConsole/VisualVM, or periodically check `ThreadMXBean.findDeadlockedThreads()` in code.
4. **Prevention**: Fixed lock ordering; `tryLock(timeout)` to give up and back off; shrink lock scope and avoid calling alien methods while holding a lock (open calls); replace explicit locks with concurrent containers/lock-free structures.
5. **Related issue**: Thread-pool starvation deadlock (a pooled task submits subtasks and waits for them while the pool is full) is also common; jstack doesn't report it as a deadlock — every thread just sits WAITING in `Future.get`.

**Evolution:**

1. **The synchronized era**: Once a deadlock happened, the only fix was a restart.
2. **Java 5 Lock**: `tryLock`/`lockInterruptibly` provide recovery options; jstack can also detect `ReentrantLock` deadlocks (ownable synchronizers).
3. **Virtual threads**: `jcmd <pid> Thread.dump_to_file -format=json` exports a thread dump that includes virtual threads.

**Follow-ups:**

1. **Database deadlock vs JVM deadlock**: Databases detect them automatically and roll one side back; the JVM doesn't.
   - **A:** Databases maintain a wait-for graph, detect deadlock cycles automatically and roll back the cheaper transaction (e.g. InnoDB error 1213), so the app just retries. The JVM never breaks deadlocks; the threads block forever until restart and can only be found via jstack or `ThreadMXBean.findDeadlockedThreads()`, so you must prevent them with consistent lock ordering or `tryLock` timeouts.
2. **Livelock**: Both sides keep retrying tryLock without progress — how do you add randomized backoff?
   - **A:** Livelock is when threads aren't blocked but keep failing, releasing and retrying in lockstep, so nobody progresses. After a failed `tryLock`, release held locks and sleep for a random interval (e.g. `ThreadLocalRandom.current().nextLong(10, 50)` ms, possibly growing exponentially) before retrying, breaking the symmetry.
3. **Diagnosing 100% CPU**: `top -Hp` to find the thread → convert to hex → search for the nid in jstack.
   - **A:** Use `top` to find the hot Java process, `top -Hp <pid>` to find the busiest thread ID, convert it with `printf '%x'`, and search `jstack <pid>` output for `nid=0x...` to get that thread's stack. Take several samples to confirm; typical causes are infinite loops, GC threads under frequent GC, regex backtracking or spinning, and Arthas `thread -n 3` does it in one step.
4. **Starvation deadlock**: Why shouldn't parent and child tasks share the same bounded pool?
   - **A:** If parent tasks in a bounded pool submit child tasks and block on their results, once parents occupy every thread the children sit in the queue with no thread to run them while parents wait forever, a thread-starvation deadlock. Use separate pools for parents and children, compose non-blockingly (`thenCompose`), or use a work-stealing ForkJoinPool.

**Key points:**

1. **Four conditions**: Breaking circular wait (fixed ordering) is the most common fix.
2. **jstack**: Directly reports Java-level deadlocks.
3. **tryLock with timeout**: A recoverable way to lock.
4. **Pool starvation**: Use separate pools for parent and child tasks.

---

### 27. CountDownLatch, CyclicBarrier, and Semaphore

**Frequency:** Medium

**Question:** What are CountDownLatch, CyclicBarrier, and Semaphore each used for? How do they differ?

**Solution:**

1. **CountDownLatch**: One or more threads wait for N other tasks to finish. Built on AQS shared mode: state starts at N, `countDown()` decrements it, and `await()` waits for 0. **One-shot** — it can't be reset.
2. **CyclicBarrier**: N threads wait for each other at a barrier point and then proceed together; an optional barrierAction runs on the last thread to arrive. **Reusable**, implemented with ReentrantLock + Condition; an interrupted or timed-out thread breaks the barrier.
3. **Semaphore**: Controls how many permits can access a resource concurrently — for rate limiting and connection caps. `acquire()` takes a permit, `release()` returns it; fair mode is supported.
```java
var latch = new CountDownLatch(3);
for (var task : tasks) pool.execute(() -> { try { task.run(); } finally { latch.countDown(); } });
latch.await(5, TimeUnit.SECONDS);

var permits = new Semaphore(20);       // at most 20 concurrent downstream calls
permits.acquire(); try { callDownstream(); } finally { permits.release(); }
```
4. **Summary**: A Latch "waits for others" (count to 0), a Barrier "waits for each other" (everyone goes together), a Semaphore "caps the number". Always put countDown in finally, or an exception means you never reach 0.

**Evolution:**

1. **Java 5**: All three arrived with j.u.c.
2. **Java 7 Phaser**: A more flexible barrier supporting dynamic registration/deregistration of parties and multiple phases.
3. **The virtual-thread era**: Semaphore becomes the go-to for limiting concurrency (instead of fixed pool sizes).

**Follow-ups:**

1. **Semaphore release doesn't check ownership**: Extra releases inflate the permit count — how do you guard against it?
   - **A:** Semaphore's `release` doesn't check that the caller acquired a permit, so an extra call permanently inflates the permit count and breaks the limit. Release exactly once in finally only after a successful acquire, e.g. `if (sem.tryAcquire()) { try {...} finally { sem.release(); } }`, or wrap the permit in an AutoCloseable that guards against double release.
2. **CompletableFuture.allOf instead of a Latch**: Which is better?
   - **A:** For waiting on a set of async tasks, `CompletableFuture.allOf` is usually better: it's non-blocking, composable, carries results and propagates exceptions, whereas CountDownLatch needs manual countDown (easy to miss on exceptions) and blocks. Latch fits non-task coordination, like waiting for several components to initialize or a start gate releasing threads together.
3. **Broken CyclicBarrier**: What happens to other threads when one times out?
   - **A:** When one thread times out or is interrupted, the barrier becomes broken: that thread gets `TimeoutException` and all other waiting or later-arriving threads immediately get `BrokenBarrierException`. You must call `reset()` to reuse it; this all-or-nothing design prevents the others from waiting forever.
4. **Distributed scenarios**: A single-node Semaphore can't limit cluster-wide concurrency — what then?
   - **A:** A local Semaphore only limits concurrency within one JVM; cluster-wide limits need shared state, such as a Redis-based distributed semaphore (Redisson `RSemaphore`/`RPermitExpirableSemaphore`, with expiry so crashed holders don't leak permits) or a Redis + Lua token bucket. Alternatively throttle at the gateway (Sentinel, Envoy, API Gateway) or divide the global quota across instances for approximate control.

**Key points:**

1. **Latch is one-shot**: Wait for N tasks to complete.
2. **Barrier is reusable**: N threads wait for each other.
3. **Semaphore throttles**: Controls the number of concurrent permits.
4. **finally**: countDown/release must go in finally.

---

### 28. Ways to create threads, and Callable/Future

**Frequency:** Medium

**Question:** What are the ways to create a thread in Java? What's the difference between Runnable and Callable?

**Solution:**

1. **There's really only one way**: Only `new Thread(...).start()` (or a Thread.Builder) actually creates a thread; everything else just supplies a task: subclassing Thread and overriding run, implementing Runnable, implementing Callable with `FutureTask`, or handing it to a thread pool.
2. **Runnable vs Callable**: `Runnable.run()` returns nothing and can't throw checked exceptions; `Callable.call()` returns a value and can throw, with the result retrieved via `Future.get()` and exceptions wrapped in `ExecutionException`.
3. **FutureTask**: Implements both Runnable and Future, so it can be handed straight to a Thread; internally a state machine plus a waiter list implements blocking get.
```java
Callable<Integer> task = () -> compute();
Future<Integer> f = pool.submit(task);
try { Integer r = f.get(1, TimeUnit.SECONDS); }
catch (TimeoutException e) { f.cancel(true); }
catch (ExecutionException e) { log.error("task failed", e.getCause()); }
```
4. **Java 21 Thread.Builder**:
```java
Thread t = Thread.ofPlatform().name("worker-", 0).daemon(true).start(runnable);
Thread v = Thread.ofVirtual().start(runnable);
```
5. **In practice**: Business code shouldn't call new Thread directly — use a managed pool or a virtual-thread executor; subclassing Thread couples the task to its execution mechanism and isn't recommended.

**Evolution:**

1. **Java 1.0**: Thread + Runnable.
2. **Java 5**: Callable, Future, ExecutorService.
3. **Java 21**: Thread.Builder and virtual threads; `ExecutorService` implements `AutoCloseable`, so try-with-resources waits for tasks to finish.

**Follow-ups:**

1. **Daemon threads**: What happens to daemon threads when the JVM exits? Do their finally blocks run?
   - **A:** When all non-daemon threads finish, the JVM exits and daemon threads are abandoned immediately, so their finally blocks don't run and cleanup never happens. Don't use daemon threads for work that needs reliable completion (writing files, committing transactions); put cleanup in a shutdown hook or use non-daemon threads with explicit shutdown.
2. **Future.cancel(true)**: It only sends an interrupt — what if the task ignores interrupts?
   - **A:** Interruption only sets a flag; if the task neither checks `Thread.interrupted()` nor calls interruptible blocking methods (`sleep`, `wait`, `BlockingQueue.take`), it runs to completion and cancel merely marks the Future as cancelled. Tasks should check the flag in loops and handle `InterruptedException` properly (restoring the interrupt status), and for non-interruptible I/O you close the underlying socket/channel.
3. **Thread priority**: Does `setPriority` have any effect on Linux?
   - **A:** On Linux it's essentially ignored by default, because HotSpot's default `ThreadPriorityPolicy=0` doesn't map Java priorities to OS nice values, so all threads get the same scheduling priority. Even enabling the mapping usually needs root, so never rely on thread priority for correctness or ordering.
4. **Thread limits**: How many platform threads can a machine create, and what limits it (stack size `-Xss`, `ulimit`, memory)?
   - **A:** Typically thousands to tens of thousands with no fixed number; limits include the `-Xss` stack reservation per thread (1MB by default), available physical/container memory, `ulimit -u` max processes, kernel `threads-max` and `pid_max`, and cgroup `pids.max`. Exceeding them gives `OutOfMemoryError: unable to create native thread`, which is why we use pools or virtual threads.

**Key points:**

1. **Only one way to start**: Thread.start.
2. **Callable**: Returns a value, can throw.
3. **ExecutionException**: Call `getCause()` for the real exception.
4. **No bare new Thread**: Use a pool or a virtual-thread executor.

---

<!-- #endregion -->

<!-- #region Java · 4. JVM (29–36) -->

### 29. JVM runtime memory areas

**Frequency:** High

**Question:** What areas make up JVM runtime memory? Which are thread-private? What exception can each throw?

**Solution:**

1. **Thread-private**: The **program counter** (current bytecode position — the only area that can't OOM); the **JVM stack** (one frame per method: local variable table, operand stack, dynamic linking, return address; `-Xss` defaults to 1MB, and deep recursion throws `StackOverflowError`); the **native method stack** (merged with the JVM stack in HotSpot).
2. **Shared — the heap**: Holds object instances and arrays, and is where GC does most of its work; generational collectors split it into the young generation (Eden + 2 Survivors, 8:1:1 by default) and old generation. Sized by `-Xms/-Xmx`; exhaustion throws `OutOfMemoryError: Java heap space`.
3. **Shared — the method area**: Holds class metadata, constants, static variables, JIT code, etc. Since Java 8 it's implemented as **Metaspace** in native memory, unbounded by default and capped via `-XX:MaxMetaspaceSize`; exhaustion throws `OOM: Metaspace`.
4. **Direct memory**: Not part of the runtime data areas; used by NIO `ByteBuffer.allocateDirect` and Netty, capped by `-XX:MaxDirectMemorySize`, throwing `OOM: Direct buffer memory`.
```text
-Xms4g -Xmx4g -Xss512k -XX:MaxMetaspaceSize=256m -XX:MaxDirectMemorySize=1g
```
5. **Note**: Since Java 7 the string pool and static variables live on the heap; in containers, total JVM memory = heap + metaspace + thread stacks × thread count + direct memory + code cache + GC structures, so leave headroom when configuring.

**Evolution:**

1. **Java 7**: The string pool and static variables moved from PermGen to the heap.
2. **Java 8**: PermGen was removed and replaced by Metaspace, ending the frequent `PermGen space` OOMs.
3. **Container awareness (Java 10 / 8u191)**: `-XX:+UseContainerSupport` is on by default; use `-XX:MaxRAMPercentage=75` to size the heap relative to container memory.

**Follow-ups:**

1. **Stack allocation**: Are objects always allocated on the heap? (Escape analysis + scalar replacement.)
   - **A:** Not necessarily: C2 performs escape analysis, and if an object doesn't escape the method it can be scalar-replaced into locals in stack slots/registers, never allocated on the heap; HotSpot doesn't truly stack-allocate whole objects, it relies on scalar replacement. This requires the method to be hot, JIT-compiled and well inlined; interpreted code still allocates on the heap.
2. **Container OOMKilled**: Why does the container get killed when the heap isn't full (non-heap memory over the limit)?
   - **A:** The container limit applies to the whole process RSS, and besides heap the JVM uses Metaspace, thread stacks, Code Cache, GC structures, direct buffers and JNI/glibc malloc; when the total exceeds the cgroup limit the kernel OOM killer kills it without any Java OOM. Use `-XX:MaxRAMPercentage` (e.g. 75%) to leave headroom and cap `MaxDirectMemorySize`, `MaxMetaspaceSize` and friends.
3. **NMT**: How do you analyze native memory with `-XX:NativeMemoryTracking=summary` + `jcmd VM.native_memory`?
   - **A:** Start with `-XX:NativeMemoryTracking=summary` (or detail, about 5-10% overhead) and run `jcmd <pid> VM.native_memory summary` to see reserved/committed memory per area (Java Heap, Class, Thread, Code, GC, Internal, etc.). Take a `baseline` then later `summary.diff` to spot the growing area; note NMT doesn't track third-party native malloc, which needs jemalloc profiling or pmap.
4. **TLAB**: How does allocation avoid contention between threads?
   - **A:** A TLAB is a per-thread private buffer carved out of Eden, where each thread allocates by bump-the-pointer with no synchronization. Only when a TLAB is exhausted and a new one is needed, or for large objects, does the thread allocate in shared Eden with CAS, greatly reducing contention.

**Key points:**

1. **Three private areas**: PC, JVM stack, native method stack.
2. **Two shared areas**: Heap and method area (Metaspace).
3. **Java 8 Metaspace**: Uses native memory — set a cap.
4. **Containers**: Use MaxRAMPercentage and leave room for non-heap memory.

---

### 30. Class loading and parent delegation

**Frequency:** High

**Question:** What are the phases of class loading? What is the parent delegation model? When is it broken?

**Solution:**

1. **Lifecycle**: Loading → **linking** (verification, preparation, resolution) → initialization → use → unloading. **Preparation** allocates memory for static variables and sets them to zero values (`static int a = 5` is 0 at this point, constants excepted); **initialization** runs `<clinit>` (static assignments and static blocks), which the JVM guarantees runs once and thread-safely.
2. **What triggers initialization**: `new`, accessing a non-constant static field, calling a static method, reflective `Class.forName`, initializing a subclass (the parent goes first), and the main class. `ClassLoader.loadClass` loads without initializing.
3. **Loader hierarchy**: Bootstrap (core modules such as `java.base`) → Platform (Extension before Java 9) → Application (classpath) → custom.
4. **Parent delegation**: A load request is delegated to the parent first; a loader only loads the class itself if the parent can't. This **avoids duplicate loading** and **protects core classes** (your own `java.lang.String` won't take effect).
```java
protected Class<?> loadClass(String name, boolean resolve) {
    Class<?> c = findLoadedClass(name);
    if (c == null) { try { c = parent.loadClass(name); } catch (ClassNotFoundException ignored) {} }
    if (c == null) c = findClass(name); // only search itself if the parent can't find it
    return c;
}
```
5. **Breaking parent delegation**: **SPI/JDBC** (core libraries must load application implementations, via the thread context class loader, TCCL); **Tomcat** (each web app gets its own WebappClassLoader that loads locally first to isolate conflicting dependency versions); **OSGi/hot deployment** (mesh-style delegation).

**Evolution:**

1. **Java 1.2**: The parent delegation model was established.
2. **Java 9 modules**: Extension became the Platform ClassLoader, delegating by module ownership.
3. **Spring Boot fat jars**: A custom `LaunchedURLClassLoader` loads nested jars from `BOOT-INF/lib`.

**Follow-ups:**

1. **Same class loaded by two loaders**: Are the types equal? Why do you get `ClassCastException: A cannot be cast to A`?
   - **A:** No, a class's identity in the JVM is its fully qualified name plus its defining class loader, so the same class loaded by two loaders is two distinct types. Casting an instance from one loader's A to the other's A throws `ClassCastException: A cannot be cast to A`, common with hot redeploy, OSGi or Spring Boot DevTools' restart class loader.
2. **Class unloading conditions**: All instances collected, the ClassLoader collected, and no references to the Class object.
   - **A:** Classes are only unloaded along with their class loader, which requires that all instances are collected, the ClassLoader itself is collected, and the Class object is unreferenced. Classes from the bootstrap/platform/app loaders are effectively never unloaded; only custom-loader classes (hot deploy, generated classes) can be, and leaks usually come from one stray reference pinning the whole ClassLoader.
3. **NoClassDefFoundError vs ClassNotFoundException**: When does each occur?
   - **A:** `ClassNotFoundException` is a checked exception thrown when loading a class dynamically by name (`Class.forName`, `loadClass`) and it isn't found; `NoClassDefFoundError` is an Error when a class present at compile time is missing at runtime during linking (missing jar, version conflict). Another common cause is a previous failed static initialization of that class.
4. **Exception in a static block**: What happens when you access the class again after `<clinit>` throws?
   - **A:** The first `<clinit>` failure is thrown as `ExceptionInInitializerError` and the class is marked as erroneous. Every later access throws `NoClassDefFoundError: Could not initialize class X` with no retry, so you must fix and restart, and when debugging look for the first `ExceptionInInitializerError` to find the root cause.

**Key points:**

1. **Five phases**: Loading, verification, preparation, resolution, initialization.
2. **Parent first**: Keeps core classes safe and unique.
3. **TCCL**: The typical way SPI breaks parent delegation.
4. **Class identity**: A class is identified by "class name + loader".

---

### 31. Garbage identification and GC algorithms

**Frequency:** High

**Question:** How does the JVM decide an object can be collected? What are the common GC algorithms? Why use generations?

**Solution:**

1. **Reachability analysis**: Traverse reference chains from the **GC Roots**; anything unreachable can be collected. GC Roots include local variables in stack frames, static variables, constants, JNI references, objects held by synchronized, live threads, etc. Java doesn't use reference counting (it can't handle cycles).
2. **Three basic algorithms**: **Mark-sweep** (simple but fragments memory); **copying** (no fragmentation, fast allocation, but wastes half the space — suits the young generation where survival is low); **mark-compact** (no fragmentation, but moving objects is expensive — suits the old generation).
3. **Generational hypothesis**: Most objects die young; objects that survive many GCs tend to live on. So the young generation uses copying (Eden:S0:S1 = 8:1:1, wasting only 10%) and the old generation uses mark-sweep/compact.
4. **Promotion rules**: Each Minor GC an object survives in a Survivor space increments its age; at `-XX:MaxTenuringThreshold` (default 15) it moves to the old generation; large objects go straight to old; dynamic promotion kicks in when same-age objects exceed half a Survivor space; if Survivor can't fit them, allocation guarantee applies.
5. **Four reference types**: Strong (never collected), soft (collected under memory pressure — good for caches), weak (collected at the next GC — `WeakHashMap`, ThreadLocal keys), phantom (tracks collection — `Cleaner` freeing off-heap memory).

**Evolution:**

1. **Serial → Parallel → CMS**: From single-threaded STW, to multi-threaded throughput-first, to concurrent marking with low pauses (CMS was removed in Java 14).
2. **G1 (default since Java 9)**: Region-based, balancing throughput with predictable pauses.
3. **ZGC/Shenandoah**: Concurrent compaction with pauses independent of heap size; generational ZGC since Java 21 further boosts throughput.

**Follow-ups:**

1. **Tri-color marking**: How do missed marks arise during concurrent marking? How do CMS incremental update and G1 SATB fix it?
   - **A:** During concurrent marking an object is missed if both hold: a black object gains a reference to a white object, and all paths from grey objects to it are deleted, so a live object gets freed. CMS uses incremental update to break the first condition, with a write barrier recording new references from black objects and rescanning them at remark; G1 uses SATB to break the second, logging the old value before a reference is overwritten so everything live at the marking-start snapshot survives.
2. **Cross-generational references**: How does Minor GC avoid scanning the whole old generation (card tables, remembered sets)?
   - **A:** Old objects may reference young ones, so to avoid scanning the whole old gen on Minor GC the JVM uses a card table dividing the old gen into 512-byte cards; a write barrier dirties the card when an old-gen reference field is written, and Minor GC treats only dirty cards' objects as roots. G1 adds a per-region Remembered Set recording which other regions point into it, so collection scans only the RSet.
3. **finalize**: Why was it deprecated (deprecated in Java 9, marked for removal in Java 18)?
   - **A:** finalize runs at an unpredictable time or never, needs at least two GC cycles to reclaim the object, slows collection and can cause memory buildup; it can also resurrect objects, runs on a single Finalizer thread that swallows exceptions, and enables finalizer attacks. It was deprecated in Java 9 and marked for removal in Java 18 (JEP 421); use try-with-resources/`AutoCloseable` and `java.lang.ref.Cleaner` instead.
4. **Why STW**: Why must root enumeration pause (safepoints, OopMaps)?
   - **A:** Root enumeration needs a consistent snapshot; if mutators keep changing references in stacks and registers, the root set shifts and objects get missed. OopMaps record which stack slots hold references so the JVM needn't scan stacks blindly, but they're only valid at safepoints, so all threads must stop at a safepoint (or be in a safe region) for accurate enumeration; ZGC/Shenandoah make most root processing concurrent, keeping pauses tiny.

**Key points:**

1. **Reachability analysis**: Start from GC Roots.
2. **Three algorithms**: Mark-sweep, copying, mark-compact.
3. **Generations**: Copying for young, mark-compact for old.
4. **Reference strength**: Strong > soft > weak > phantom.

---

### 32. G1 and ZGC

**Frequency:** High

**Question:** What are the core ideas behind G1 and ZGC? What does each suit, and how do you choose a collector?

**Solution:**

1. **G1 regions**: The heap is divided into about 2048 equal-sized **Regions** (1–32MB), each dynamically acting as Eden/Survivor/Old/Humongous (objects larger than half a Region).
2. **G1 collection cycle**: Young GC (STW copying of live objects); once old-gen occupancy hits IHOP (default 45%), concurrent marking (SATB); then **Mixed GC** picks the old Regions with the best reclaim payoff (Garbage First). `-XX:MaxGCPauseMillis=200` (default) controls how many Regions each cycle collects, giving predictable pauses.
3. **How ZGC works**: **Colored pointers** (mark bits stored in the 64-bit pointer) + **load barriers** (check and fix pointers when a reference is loaded) make marking, relocation, and remapping **fully concurrent**; STW pauses are typically **< 1ms** and independent of heap size (up to 16TB).
```text
-XX:+UseG1GC -XX:MaxGCPauseMillis=100           # general-purpose services
-XX:+UseZGC -XX:+ZGenerational                  # Java 21 generational ZGC (generational by default since Java 23)
```
4. **Choosing**: Heap < 4GB and typical business apps → **G1** (default); large heaps (tens of GB+) with strict latency needs (trading, gateways) → **ZGC**; throughput-oriented batch jobs → **Parallel**; small-memory, single-core containers → Serial.
5. **Costs**: ZGC's load barriers cost a few percent of throughput and more memory; G1's remembered sets take roughly 10–20% extra heap memory.

**Evolution:**

1. **G1 usable in Java 7u4, default in Java 9**; parallel Full GC in Java 10, returning idle memory in Java 12.
2. **ZGC**: Experimental in Java 11, production-ready in Java 15, generational ZGC in Java 21, generational by default in Java 23, non-generational mode removed in Java 24.
3. **Shenandoah**: Another concurrent-compacting collector contributed by Red Hat, using forwarding pointers + read/write barriers.

**Follow-ups:**

1. **Humongous objects**: How do too many large objects affect G1? How do you tune `G1HeapRegionSize`?
   - **A:** Objects larger than half a region are Humongous and go into contiguous humongous regions, wasting the tail space, fragmenting the heap and potentially triggering early concurrent cycles or Full GC when contiguous space runs out. Increase `-XX:G1HeapRegionSize` (1MB-32MB, power of two, up to 512MB on JDK 18+) so they're no longer humongous, and avoid huge arrays/buffers in code or process data in chunks.
2. **Evacuation Failure / to-space exhausted**: Causes and tuning.
   - **A:** Evacuation failure means G1 can't find free regions to copy live objects into (to-space exhausted), so it leaves them in place and fixes up self-forwarded objects, causing long pauses and possibly Full GC. Causes are an undersized heap, high promotion rate or many humongous objects; fix by enlarging the heap, raising `G1ReservePercent`, lowering `InitiatingHeapOccupancyPercent` to start marking earlier, or adding `ConcGCThreads`.
3. **Why ZGC wasn't generational before**: What does generational collection buy (lower allocation-stall risk, higher throughput)?
   - **A:** Early ZGC skipped generations to keep the concurrent-compaction and colored-pointer design simple, marking the whole heap every cycle; the cost was ignoring the weak generational hypothesis that most objects die young. Generational ZGC in Java 21 (JEP 439, default since Java 23) collects the young gen frequently and cheaply, reducing allocation-stall risk under high allocation rates while lowering CPU overhead, raising throughput and needing less heap headroom.
4. **GC logs**: How do you read Java 9+ unified logging `-Xlog:gc*:file=gc.log`?
   - **A:** Java 9+ unified logging uses `-Xlog:<tags>:<output>:<decorators>`, e.g. `-Xlog:gc*:file=gc.log:time,uptime,level,tags:filecount=10,filesize=100m`, with timestamps and tags on each line. Focus on pause durations of `Pause Young/Mixed/Full`, heap before/after (e.g. `200M->50M(1024M)`) and the cause (e.g. `G1 Evacuation Pause`, `Allocation Failure`), and visualize with tools like GCeasy or GCViewer.

**Key points:**

1. **G1**: Regions + pause target + collect the most garbage-dense regions first.
2. **ZGC**: Colored pointers + load barriers, sub-millisecond pauses.
3. **G1 by default**: Generational ZGC for large heaps and low latency.
4. **Measure first**: Choose based on GC logs and latency metrics.

---

### 33. Troubleshooting OOM and memory leaks

**Frequency:** High

**Question:** A production service throws OutOfMemoryError or its memory keeps climbing. How do you investigate?

**Solution:**

1. **Identify the type first**: Read the error message — `Java heap space` (heap), `GC overhead limit exceeded` (98% of time in GC reclaiming under 2%), `Metaspace` (too many classes — dynamic proxies/Groovy scripts), `Direct buffer memory` (Netty/NIO), `unable to create native thread` (thread count or OS limits), container OOMKilled (total non-heap over the limit).
2. **Preserve the evidence**: Preset `-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/dumps` at startup; at runtime use `jcmd <pid> GC.heap_dump /tmp/h.hprof` (it triggers STW, so drain traffic first).
3. **Initial observation**: `jstat -gcutil <pid> 1000` to see whether old-gen usage keeps rising after each Full GC (the leak signature); `jcmd <pid> GC.class_histogram` to see which classes have the most instances.
4. **Analyze the dump**: Use Eclipse MAT's **Leak Suspects** and **Dominator Tree** to find objects with the largest retained heap, then **Path to GC Roots** to see who holds them.
```bash
jcmd 1234 GC.class_histogram | head -20
jcmd 1234 GC.heap_dump /tmp/app.hprof
```
5. **Common root causes**: Unbounded caches/static collections, ThreadLocals never removed, listeners/callbacks never deregistered, unclosed connections and streams, loading an entire table into memory, tasks piling up in unbounded queues, and keys whose hashCode changes so Map entries can't be removed.

**Evolution:**

1. **Tooling**: jmap/jhat → jcmd (one entry point) → JFR (open-sourced in Java 11; low-overhead continuous recording, and the `OldObjectSample` event tracks leaking objects).
2. **Containers**: Watch RSS and NMT, not just the heap.
3. **Observability**: Micrometer exposes `jvm.memory.used` and `jvm.gc.pause`; with alerting you catch the trend before the OOM.

**Follow-ups:**

1. **Dump too large**: How do you analyze a 30GB heap (MAT headless parsing, histogram only, JFR)?
   - **A:** A 30GB dump won't open in a local GUI; parse it headlessly on a large-memory server with MAT's `ParseHeapDump.sh`, generate indexes and the Leak Suspects report, then review the results. Or just take a class histogram with `jmap -histo:live` / `jcmd GC.class_histogram` to find the biggest consumers; lighter still, use JFR `OldObjectSample` events or async-profiler allocation sampling to trace the leak without a full dump.
2. **Out of memory vs memory leak**: What's the difference?
   - **A:** Out of memory is the outcome, when an allocation can't be satisfied; a memory leak is one cause, where unused objects stay referenced and can't be collected, accumulating until OOM. OOM can also simply come from an undersized heap or a burst like loading too much data at once, with no leak at all.
3. **Frequent Full GCs but no OOM**: How do you tell a leak from an undersized heap?
   - **A:** Look at old-gen occupancy after each Full GC: if the post-GC baseline keeps rising and each collection reclaims less, it's a leak; if it drops back to a high but stable baseline, the heap is too small or the live set is simply large. Confirm by comparing successive `jmap -histo:live` snapshots for classes whose counts keep growing, or enlarge the heap and see whether the problem disappears.
4. **Off-heap leaks**: How do you set Netty's `ResourceLeakDetector` level?
   - **A:** Set it with `-Dio.netty.leakDetection.level=`: DISABLED, SIMPLE (default, ~1% sampling, reports leaks only), ADVANCED (sampled with recent access records) or PARANOID (tracks every buffer). Use PARANOID/ADVANCED in tests and staging to find ByteBufs never `release()`d, SIMPLE in production, and when `LEAK: ByteBuf.release() was not called` appears, follow the recorded access stacks to the leak.

**Key points:**

1. **Check the error type**: Different OOMs map to different areas.
2. **Automatic dumps**: Preset HeapDumpOnOutOfMemoryError.
3. **MAT**: Dominator Tree + GC Roots path to find the holder.
4. **Common root causes**: Caches, ThreadLocal, unclosed resources, huge queries.

---

### 34. JIT compilation and tiered compilation

**Frequency:** Medium

**Question:** Is Java interpreted or compiled? What optimizations does the JIT perform? Why is a service slow right after startup?

**Solution:**

1. **Mixed mode**: `javac` produces bytecode; at startup the JVM runs it in the **interpreter** while counting method invocations and loop back-edges, and hot code is handed to the **JIT** to compile to native machine code.
2. **Tiered compilation** (on by default since Java 8): Tier 0 interpreted → tiers 1–3 **C1** (fast compilation with varying levels of profiling) → tier 4 **C2** (aggressive profile-guided optimization). The typical path is 0 → 3 → 4.
3. **Key optimizations**: **Method inlining** (the most important — removes call overhead and unlocks other optimizations; hot methods ≤ 325 bytes of bytecode via `FreqInlineSize`), escape analysis, lock elision, loop unrolling, devirtualization (monomorphic/bimorphic inlining from type profiles), range-check elimination.
4. **Deoptimization**: C2 optimizes based on assumptions (e.g. an interface has only one implementation); when class loading breaks an assumption it **deoptimizes** back to the interpreter and recompiles.
5. **Warm-up**: Right after startup code runs interpreted and latency is high; mitigate with traffic warm-up, less startup class loading, and CDS.
```text
-XX:+PrintCompilation               # observe compilation events
-XX:ReservedCodeCacheSize=256m      # a full Code Cache stops the JIT and performance falls off a cliff
```

**Evolution:**

1. **Java 9 AOT (jaotc)**: Experimental ahead-of-time compilation, removed in Java 17.
2. **GraalVM**: Graal JIT and Native Image (AOT to a native executable with millisecond startup, but reflection metadata must be configured).
3. **Project Leyden / CDS**: AppCDS (Java 10), Java 24's AOT class loading and linking cache (JEP 483), and CRaC checkpoint/restore all ease startup and warm-up.

**Follow-ups:**

1. **Why huge methods perform poorly**: Methods over 8000 bytes of bytecode (`HugeMethodLimit`) aren't JIT-compiled.
   - **A:** By default HotSpot won't JIT-compile methods with more than 8000 bytes of bytecode (`DontCompileHugeMethods`), so they stay interpreted and can be an order of magnitude slower, and huge methods also defeat inlining and escape analysis. Split large methods, especially in generated code (templates, rule engines), rather than disabling the limit in production.
2. **Microbenchmark traps**: Why use JMH rather than a `System.currentTimeMillis` loop (dead-code elimination, warm-up)?
   - **A:** Hand-rolled timing loops are distorted by JIT warm-up, OSR compilation, dead-code elimination of unused results, constant folding, loop unrolling and GC noise, so the numbers are often meaningless. JMH handles warm-up iterations, forks fresh JVMs, uses `Blackhole` to defeat DCE and reports statistical error, giving trustworthy results.
3. **Code Cache full**: The impact of `CodeCache is full. Compiler has been disabled` in the logs.
   - **A:** The Code Cache holds JIT-compiled native code; when it fills up the JIT is disabled, new hot methods stay interpreted and performance drops sharply without recovering. Increase `-XX:ReservedCodeCacheSize` (e.g. 256m or more), keep `UseCodeCacheFlushing` on, and monitor usage with `jcmd Compiler.codecache`.
4. **Native Image trade-offs**: Fast startup and small footprint vs limited peak performance and dynamic features.
   - **A:** GraalVM Native Image's AOT compilation gives millisecond startup, lower memory and no warm-up, ideal for serverless, CLIs and auto-scaling microservices. The costs are usually lower peak performance than a profile-driven JIT (partly recoverable with PGO), long build times, and reflection, dynamic proxies and dynamic class loading needing extra configuration or being unsupported.

**Key points:**

1. **Interpreter + JIT**: Hot code is compiled to machine code.
2. **Tiers**: C1 compiles fast, C2 optimizes deeply.
3. **Inlining is central**: Keep hot methods small.
4. **Slow startup**: Mitigate with warm-up, CDS, AOT/Native Image.

---

### 35. Object creation, memory layout, and escape analysis

**Frequency:** Medium

**Question:** What does the JVM do when you `new` an object? What does an object look like in memory? What is escape analysis?

**Solution:**

1. **Creation flow**: Class-load check → **allocate memory** (bump-the-pointer for a compacted heap, otherwise a free list; with multiple threads, **TLABs** — thread-local allocation buffers — avoid CAS contention) → zero the memory → set up the object header → run the `<init>` constructor.
2. **Memory layout**: **Object header** (8-byte Mark Word + 4-byte class pointer with compressed class pointers) + **instance data** + **alignment padding** (8-byte alignment). Arrays add a 4-byte length. `new Object()` takes **16 bytes** on a 64-bit JVM by default.
3. **Compressed oops**: With a heap under roughly 32GB, `-XX:+UseCompressedOops` makes references 4 bytes; above 32GB it turns off automatically and references become 8 bytes, so a 32GB heap can hold fewer objects than a 31GB one.
4. **Escape analysis**: The JIT checks whether an object escapes the method (returned, assigned to a field, handed to another thread). If not, it can apply **scalar replacement** (break the object into locals, no heap allocation), **lock elision**, and stack allocation (which HotSpot actually implements via scalar replacement).
```java
int sum(int a, int b) {
    var p = new Point(a, b);   // doesn't escape; after C2 scalar replacement there's no heap allocation
    return p.x() + p.y();
}
```
5. **Tooling**: JOL (`ClassLayout.parseInstance(obj).toPrintable()`) shows object layout and field reordering.

**Evolution:**

1. **Java 6u23**: Escape analysis on by default (`-XX:+DoEscapeAnalysis`).
2. **Java 15**: Compressed class pointers decoupled from compressed oops.
3. **Java 24 compact object headers (JEP 450, experimental)**: Shrinks the header from 12 to 8 bytes, cutting heap usage by 10–20%; Valhalla value objects will drop the header altogether.

**Follow-ups:**

1. **Is new thread-safe**: How do two threads allocating at once avoid conflicts (TLAB + CAS)?
   - **A:** Yes: the JVM first allocates in each thread's private TLAB via bump-the-pointer with no synchronization. Only when the TLAB is exhausted or the object is large does it allocate in shared Eden, updating the top pointer with CAS and retry so concurrent allocations never collide.
2. **How big is an Integer**: 16 bytes — 4× the 4 bytes of an int.
   - **A:** On a 64-bit JVM with compressed oops, an Integer has a 12-byte header (8-byte mark word + 4-byte compressed class pointer) plus the 4-byte int value, totaling 16 bytes, 4x a plain int, plus another 4 bytes for the referencing slot. That's why large numeric collections should use `int[]` or primitive collections (Eclipse Collections, fastutil); compact object headers in Java 25 shrink the header to 8 bytes.
3. **Field reordering**: How does the JVM arrange fields to minimize padding?
   - **A:** HotSpot doesn't keep source order; it groups fields by size, roughly long/double, int/float, short/char, byte/boolean, then references, and packs small fields into gaps after the header to minimize padding under 8-byte alignment. Superclass fields come before subclass fields, and JOL's `ClassLayout.parseClass(X.class).toPrintable()` shows the actual layout.
4. **When escape analysis fails**: Why does it fail when a method is too large to inline?
   - **A:** Escape analysis works on inlined code; if the object is passed to a method that isn't inlined because it's too big (beyond `FreqInlineSize`/`MaxInlineSize`) or too deep, the JIT can't see what that method does and must conservatively assume the object escapes. Scalar replacement then fails and the object is heap-allocated, so keep hot-path methods small and simple.

**Key points:**

1. **TLAB**: Fast thread-local allocation.
2. **12-byte header**: Mark Word + compressed class pointer.
3. **The 32GB boundary**: Where compressed oops stop working.
4. **Scalar replacement**: Non-escaping objects may never touch the heap.

---

### 36. JVM tuning and common diagnostic commands

**Frequency:** Medium

**Question:** What JVM tuning have you done? What JVM diagnostic commands and flags do you use most?

**Solution:**

1. **Tuning principles**: Define the goal first (P99 latency, throughput, memory footprint), then use monitoring and GC logs to find the bottleneck; most performance problems live in code and architecture (N+1 queries, large objects, lock contention), not JVM flags.
2. **Baseline flags**: Set `-Xms` equal to `-Xmx` to avoid heap resizing; choose a collector and pause target; enable GC logging and OOM dumps.
```text
-Xms8g -Xmx8g -XX:+UseG1GC -XX:MaxGCPauseMillis=100
-Xlog:gc*,safepoint:file=/logs/gc.log:time,uptime:filecount=10,filesize=50m
-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/dumps
```
3. **Diagnostic commands**: `jps` to find the process; `jstat -gcutil` for per-area usage and GC counts; `jstack`/`jcmd Thread.print` for threads; `jcmd GC.heap_info`, `VM.flags`, `VM.native_memory`; `jmap -histo:live` for object distribution (triggers a Full GC).
4. **Live diagnostics**: **Arthas** (`dashboard`, `thread -n 3` for the busiest threads, `trace`/`watch` for method latency and arguments, `profiler` for flame graphs); **JFR** + JMC for low-overhead continuous profiling (`jcmd <pid> JFR.start duration=60s filename=rec.jfr`).
5. **Typical cases**: Frequent Young GCs → enlarge the young gen or create fewer temporaries; frequent Full GCs → look for leaks or large objects; high CPU → `top -Hp` + jstack to find the hot thread; long pauses → check safepoint logs and large-object copying.

**Evolution:**

1. **The CMS era**: Required lots of manual flags (NewRatio, SurvivorRatio, CMSInitiatingOccupancyFraction).
2. **The G1/ZGC era**: Mostly self-tuning — usually just set heap size and pause target; over-tuning does more harm than good.
3. **Java 11+ unified logging and open-source JFR**: Standardized diagnostics; JFR can run permanently in production.

**Follow-ups:**

1. **Why Xms equals Xmx**: Avoids Full GCs and jitter from resizing.
   - **A:** Setting them equal commits the full heap at startup, avoiding the extra Full GCs and pause jitter caused by growing or shrinking the heap at runtime, plus the cost of resizing generations. Combined with `-XX:+AlwaysPreTouch` it pre-faults physical pages, and in containers you typically set `InitialRAMPercentage` and `MaxRAMPercentage` to the same value.
2. **jmap risks**: What happens when you run `jmap -dump:live` in production?
   - **A:** `jmap -dump:live` triggers a Full GC and then writes the whole heap to disk while stopped, which can pause a large heap for tens of seconds or minutes, timing out requests, failing health checks (getting the instance killed) and hammering disk I/O and space. In production, drain the instance from traffic first, rely on `-XX:+HeapDumpOnOutOfMemoryError`, and prefer low-overhead tools like JFR.
3. **Flame graphs**: How do you read an async-profiler flame graph (width = share of samples)?
   - **A:** In a flame graph the y-axis is stack depth with callers below and callees above, and each box's width is the share of samples containing that function (including children), i.e. its share of CPU time; horizontal order is alphabetical, not time. Look for wide plateaus, functions with lots of self time, and use async-profiler's alloc, lock and wall-clock modes for other bottleneck types.
4. **A tuning story**: Describe a case where you found the problem through data and verified the fix.
   - **A:** Example: an API's P99 rose from 200ms to 2s; GC logs showed several Young GCs per minute with heavy promotion and 500ms Mixed GC pauses, and an async-profiler allocation flame graph pinned it on JSON serialization allocating a large buffer per request. After reusing the buffer and tuning `MaxGCPauseMillis`, load tests and production dashboards confirmed GC frequency down 80% and P99 back to 180ms, following measure, change one variable, then verify.

**Key points:**

1. **Goal-driven**: Set the metrics first, then tune flags.
2. **Less is more**: Modern collectors need little tuning.
3. **Toolchain**: jcmd + jstat + Arthas + JFR.
4. **Verify**: Compare before/after with load tests and monitoring.

---

<!-- #endregion -->

<!-- #region Java · 5. Modern language features (37–41) -->

### 37. Lambdas and functional interfaces

**Frequency:** High

**Question:** How are lambda expressions implemented under the hood? What functional interfaces and method references are there?

**Solution:**

1. **Functional interfaces**: Interfaces with exactly one abstract method (default/static methods allowed), checked at compile time by `@FunctionalInterface`. The core four: `Supplier<T>` (no args, returns), `Consumer<T>` (consumes), `Function<T,R>` (transforms), `Predicate<T>` (tests), plus `BiFunction`, `UnaryOperator`, and primitive specializations like `IntFunction`.
2. **Implementation**: A lambda is **not an anonymous inner class**. The compiler emits the lambda body as a private static (or instance) method `lambda$main$0`, and the call site uses `invokedynamic`; on first execution `LambdaMetafactory` spins up an implementation class, which later calls reuse. No `Outer$1.class` file is generated.
3. **Variable capture**: Only **effectively final** locals can be captured (a copy of the value is captured); a non-capturing lambda is a singleton, while a capturing one creates a new object each time. `this` refers to the enclosing instance (in an anonymous class it refers to the anonymous object itself).
4. **Four forms of method references**:
```java
Function<String, Integer> f1 = Integer::parseInt;    // static method
Supplier<Integer>         f2 = list::size;           // instance method of a particular object
Function<String, String>  f3 = String::toUpperCase;  // instance method of an arbitrary object
Supplier<List<String>>    f4 = ArrayList::new;       // constructor
```
5. **Caveats**: Checked exceptions inside lambdas must be wrapped yourself; stack frames are harder to read when debugging; avoid long lambdas — extract them into named methods.

**Evolution:**

1. **Java 8**: Introduced lambdas, method references, and `java.util.function`.
2. **Java 11**: `var` allowed for lambda parameters (handy for annotations, e.g. `(@NonNull var x) -> ...`).
3. **Java 22**: Unnamed variables `_` — `(_, v) -> v` ignores unused parameters.

**Follow-ups:**

1. **Why effectively final**: Locals live on the stack, while a lambda may run on another thread or after the method returns.
   - **A:** A lambda captures a copy of a local variable's value, because locals live in a stack frame that disappears when the method returns, while the lambda may run later or on another thread. Allowing mutation would let the copy and the original diverge and introduce concurrency visibility issues, so Java requires captured variables to be effectively final, guaranteeing both copies stay identical.
2. **Benefits of invokedynamic**: Saves class files compared with anonymous inner classes and lets the JVM optimize the generation strategy.
   - **A:** Each anonymous inner class compiles to its own `Outer$1.class`, increasing artifact size and class-loading cost; a lambda uses `invokedynamic` with `LambdaMetafactory` to spin up its implementation at first invocation, with no extra class files. Because the strategy is deferred to runtime, the JVM can improve it in future versions (e.g. caching non-capturing lambdas as singletons) without recompiling code.
3. **Serializable lambdas**: Uses and risks of `(Runnable & Serializable) () -> ...`.
   - **A:** Casting to an intersection type `(Runnable & Serializable) () -> ...` makes a lambda serializable, useful when shipping behavior to remote nodes, as in Spark/Flink operators or distributed cache predicates. The risks are that the serialized form depends on compiler-generated synthetic method names, so recompiling or editing code can break deserialization, captured values must also be serializable, and it carries the usual Java serialization security risks.
4. **Custom functional interfaces**: When should you define your own rather than use Function?
   - **A:** Define your own functional interface when you want a domain-meaningful name (`PriceCalculator` reads better than `Function<Order, BigDecimal>`), need to declare checked exceptions, need primitives or three or more parameters (the JDK has no `TriFunction`), or want extra default methods. Otherwise reuse the standard `java.util.function` types so they compose with streams and libraries.

**Key points:**

1. **Single abstract method**: Functional interfaces are the target types of lambdas.
2. **invokedynamic**: Lambdas don't produce anonymous inner class files.
3. **effectively final**: Only unchanging locals can be captured.
4. **Method references**: Static, bound instance, unbound instance, constructor.

---

### 38. Stream API internals and pitfalls

**Frequency:** High

**Question:** What's the difference between intermediate and terminal Stream operations? How does a stream execute? What are the pitfalls of parallelStream?

**Solution:**

1. **Lazy evaluation**: Intermediate operations (`filter`, `map`, `sorted`) only build the pipeline; a **terminal operation** (`collect`, `forEach`, `reduce`, `count`) triggers execution. A stream can be consumed only once.
2. **Execution model**: The pipeline is a chain of `Sink`s, and elements flow **one at a time** through all stateless operations (not one full pass per operation); `sorted` and `distinct` are stateful and must buffer all elements; `findFirst`, `limit`, and `anyMatch` short-circuit.
3. **Common collectors**:
```java
Map<String, Long> cnt = orders.stream()
    .filter(o -> o.amount() > 100)
    .collect(Collectors.groupingBy(Order::city, Collectors.counting()));
Map<Long, User> byId = users.stream()
    .collect(Collectors.toMap(User::id, Function.identity(), (a, b) -> a)); // handle duplicate keys
```
4. **Common pitfalls**: `toMap` throws `IllegalStateException` on duplicate keys and an NPE on null values; `peek` is for debugging only; mutating external collections inside lambdas causes side effects; `Collectors.toList()` returns a mutable list while `stream.toList()` (Java 16) returns an immutable one.
5. **parallelStream**: Runs on `ForkJoinPool.commonPool`, suited to large, CPU-bound workloads with no shared state and easily split sources (ArrayList/arrays); IO blocks the common pool; LinkedList and `iterate` split poorly; parallel `forEach` doesn't preserve order; for small data it's actually slower.

**Evolution:**

1. **Java 8**: Introduced Streams.
2. **Java 9**: `takeWhile`, `dropWhile`, `iterate(seed, hasNext, next)`, `Stream.ofNullable`.
3. **Java 16/22/24**: `Stream.toList()` and `mapMulti` (16); Stream Gatherers (preview in Java 22, final in Java 24) allow custom intermediate operations like `windowFixed`.

**Follow-ups:**

1. **for loop vs Stream performance**: How much overhead does a Stream add over a simple loop?
   - **A:** For trivial operations on small data, streams can be several times slower than a for loop due to pipeline object setup, lambda invocation and possible boxing (differences in nanoseconds), but once JIT-optimized the gap on large data is usually small. Most business code is I/O-bound, so favor readability and only revert to loops for hot spots proven by JMH.
2. **Map type for groupingBy**: How do you specify a TreeMap or LinkedHashMap?
   - **A:** Use the three-argument overload `groupingBy(classifier, mapFactory, downstream)`, e.g. `groupingBy(User::getDept, TreeMap::new, toList())` for key-sorted results or `LinkedHashMap::new` to keep encounter order. The default single-argument version returns a HashMap with no ordering guarantee.
3. **flatMap**: How do you flatten a `List<List<T>>`?
   - **A:** Use `list.stream().flatMap(List::stream).toList()`: flatMap maps each inner List to a Stream and concatenates them into one flat stream. Java 16+ also offers `mapMulti` for better performance, and for arrays use `flatMap(Arrays::stream)`.
4. **Custom pool for parallelStream**: The trick of submitting inside a custom ForkJoinPool, and its limits.
   - **A:** parallelStream uses the shared `ForkJoinPool.commonPool()` by default, so blocking tasks can starve the whole app; the trick is `new ForkJoinPool(8).submit(() -> list.parallelStream()...).get()`, because a parallel stream run from an FJP worker uses that worker's pool. This relies on an undocumented implementation detail that isn't guaranteed across versions, and you must shut the pool down; a safer approach is explicit parallelism with CompletableFuture on a custom Executor.

**Key points:**

1. **Lazy**: Nothing runs without a terminal operation.
2. **Per-element pipeline**: The Sink chain processes each element vertically.
3. **toMap pitfalls**: Duplicate keys and null values.
4. **Be careful with parallel**: The common pool is shared; don't use parallelStream for IO.

---

### 39. Using Optional correctly

**Frequency:** Medium

**Question:** What was Optional designed for? What are the right and wrong ways to use it?

**Solution:**

1. **Design intent**: As a **method return type**, it explicitly says "there may be no result", forcing callers to handle absence and reducing NPEs. It's not meant to replace every null.
2. **Recommended usage**: Chain operations rather than `isPresent()` + `get()`.
```java
String city = userRepo.findById(id)          // Optional<User>
        .map(User::address)
        .map(Address::city)
        .orElse("UNKNOWN");
User u = userRepo.findById(id).orElseThrow(() -> new NotFoundException(id));
```
3. **orElse vs orElseGet**: `orElse(createDefault())` **always evaluates** createDefault, whether or not a value is present; use `orElseGet(this::createDefault)` for expensive defaults.
4. **Anti-patterns**: As a field (not serializable, more memory), as a method parameter, inside collections (just return an empty collection), `Optional.of(null)` (throws NPE — use `ofNullable`), calling `get()` directly, returning a null Optional.
5. **Primitives**: `OptionalInt`, `OptionalLong`, `OptionalDouble` avoid boxing.

**Evolution:**

1. **Java 8**: Introduced Optional, inspired by Guava's `Optional`.
2. **Java 9/10/11**: `ifPresentOrElse`, `or`, `stream()` (9); no-arg `orElseThrow()` (10, a clearer replacement for `get`); `isEmpty()` (11).
3. **Pattern matching and Valhalla**: Optional is value-based and may become a value type, so don't use `==` or synchronize on it.

**Follow-ups:**

1. **Why not as a field**: It doesn't implement Serializable, and JPA/Jackson support is incomplete.
   - **A:** Optional was designed only as a return type meaning "maybe no result"; it isn't Serializable, so as a field it breaks serialization, JPA entities don't support Optional attributes, and Jackson needs the jdk8 module. It also adds a wrapper object per field and the field itself could still be null; keep the field nullable and have the getter return `Optional.ofNullable(field)`.
2. **Optional and Stream**: How do you filter a `List<Optional<T>>` down to present values (`flatMap(Optional::stream)`)?
   - **A:** Use Java 9+ `list.stream().flatMap(Optional::stream).toList()`: `Optional.stream()` yields a one-element stream when present and an empty stream otherwise, so flatMap keeps only present values. On Java 8 you'd write `filter(Optional::isPresent).map(Optional::get)`.
3. **Performance cost**: What does creating Optionals on a hot path cost, and can escape analysis eliminate it?
   - **A:** Each `Optional.of/ofNullable` allocates a small object (`Optional.empty()` is a singleton), adding allocation and GC pressure on hot paths, though when inlined C2's escape analysis often scalar-replaces it away. That isn't guaranteed (large methods or escaping Optionals defeat it), so in extremely hot code or when storing many in collections, use plain null checks or primitive specializations like `OptionalInt`.
4. **Compared to Kotlin nullable types**: Null safety at the type-system level.
   - **A:** Kotlin distinguishes `String` from `String?` in the type system, with the compiler enforcing null handling everywhere (variables, fields, parameters) and no wrapper overhead. Java's Optional is just a library class conventionally used for return values and can't stop a variable from being null; Java can approximate static checking with JSpecify `@Nullable` annotations plus tools like NullAway.

**Key points:**

1. **For return values**: Not for fields, parameters, or collection elements.
2. **Chaining**: map/flatMap/filter/orElse.
3. **orElseGet**: Compute expensive defaults lazily.
4. **Don't call get()**: Use orElseThrow to make intent explicit.

---

### 40. Records and sealed classes

**Frequency:** Medium

**Question:** What problems do records and sealed classes each solve? What do you get by combining them?

**Solution:**

1. **record (final in Java 16)**: A transparent, immutable data carrier. `record Point(int x, int y) {}` auto-generates `private final` fields, a canonical constructor, accessors `x()` (not getX), and `equals/hashCode/toString`.
2. **Record limits and extensions**: Implicitly final, can't extend another class (implicitly extends `java.lang.Record`), can't declare instance fields; can implement interfaces, define static members and custom methods, and validate in a **compact constructor**.
```java
record Money(BigDecimal amount, String currency) {
    Money {   // compact constructor
        Objects.requireNonNull(currency);
        if (amount.signum() < 0) throw new IllegalArgumentException("negative");
    }
}
```
3. **sealed (final in Java 17)**: Restricts which classes may extend/implement; each `permits` subclass must be `final`, `sealed`, or `non-sealed`.
4. **Combined = algebraic data types**: A sealed interface + record subtypes express "a fixed set of cases"; with switch pattern matching the compiler checks **exhaustiveness**, no default branch is needed, and adding a subtype produces compile errors where it isn't handled.
```java
sealed interface Shape permits Circle, Rect {}
record Circle(double r) implements Shape {}
record Rect(double w, double h) implements Shape {}
```
5. **Use cases**: DTOs, value objects, multiple return values, domain events, command/result types (`Success | Failure`). Note records are shallowly immutable — if a component is a mutable collection, `List.copyOf` it in the constructor.

**Evolution:**

1. **Preview in Java 14/15 → final in 16**: records; preview in 15/16 → final in 17: sealed.
2. **Java 21 record patterns**: `if (obj instanceof Point(int x, int y))` destructures directly.
3. **Framework support**: Jackson 2.12+ and Spring Boot 3 `@ConfigurationProperties` support records; JPA entities can't be records (they need a no-arg constructor and mutability), but records work for projections.

**Follow-ups:**

1. **record vs Lombok @Value**: Differences and migration caveats.
   - **A:** A record is a language-level immutable transparent data carrier with final fields and generated canonical constructor, accessors (`name()`, not `getName()`), equals/hashCode/toString, but it can't extend classes or declare instance fields. When migrating from Lombok `@Value`, watch the accessor naming change breaking EL/older serialization frameworks, the fact that JPA entities can't be records, inheritance limits, and the need for Jackson 2.12+.
2. **Can a record have setters**: How do you "modify" one (withX methods returning a new instance)?
   - **A:** No setters: record components are private final, which is the core of their immutable semantics. To "modify" one, write withX methods returning a new instance, e.g. `public Point withX(int x) { return new Point(x, y); }`; this immutability makes records inherently thread-safe and safe as value objects and map keys (a future `with` expression is proposed in JEP 468).
3. **sealed across packages**: Must permitted subclasses be in the same module/package?
   - **A:** It depends on modules: in a named module, permitted subclasses must be in the same module as the sealed class but may be in different packages; in the unnamed module (classpath) they must be in the same package. Each subclass must also be declared `final`, `sealed` or `non-sealed`, and the permits clause can be omitted if all are in the same source file.
4. **Serialization**: Why is record deserialization safer (it must go through the canonical constructor)?
   - **A:** Ordinary class deserialization bypasses constructors and sets fields reflectively, letting attackers craft objects that violate invariants. Record deserialization must go through the canonical constructor, so its validation runs on deserialization too, and hooks like `readObject`/`writeObject` are not used, eliminating a whole class of deserialization exploits.

**Key points:**

1. **record**: Immutable data carrier with generated boilerplate.
2. **Compact constructor**: The place for validation.
3. **sealed**: Controlled inheritance, enabling exhaustiveness checks with pattern matching.
4. **ADT**: sealed + record express a finite set of states.

---

### 41. Pattern matching and switch expressions

**Frequency:** Medium

**Question:** How far has pattern matching in Java come? How do switch expressions differ from the traditional switch?

**Solution:**

1. **switch expressions (Java 14)**: Arrow syntax `case A ->` with no fall-through, usable as an expression that returns a value, multi-label `case A, B ->`, and `yield` to return from a block.
2. **instanceof pattern matching (Java 16)**: `if (obj instanceof String s && !s.isEmpty())` tests and casts in one step; the binding variable's scope follows flow-sensitive rules.
3. **switch pattern matching (Java 21)**: Cases can be type patterns or record patterns, with `when` guards and `case null`.
```java
static double area(Shape s) {
    return switch (s) {
        case Circle c                   -> Math.PI * c.r() * c.r();
        case Rect(double w, double h) when w == h -> w * w;
        case Rect(double w, double h)   -> w * h;
    }; // Shape is sealed, so no default is needed; the compiler checks exhaustiveness
}
```
4. **Ordering and exhaustiveness**: Cases match in order, and a case fully covered by an earlier one is a compile error (dominance check); switch expressions over sealed types and enums must be exhaustive or compilation fails.
5. **Why it matters**: Replaces the Visitor pattern and `if-else instanceof` chains, making data-oriented programming ("separate data from behavior") feel natural.

**Evolution:**

1. **Java 14**: switch expressions final; instanceof patterns final in Java 16.
2. **Java 21**: switch pattern matching and record patterns final (JEP 440/441).
3. **Java 22+**: Unnamed patterns `_` (final in Java 22); primitive type patterns (`case int i`, in preview since Java 23).

**Follow-ups:**

1. **Types supported by the traditional switch**: Why has String been supported since Java 7 (hashCode + equals)?
   - **A:** Traditional switch supports byte, short, char, int and their wrappers, enum since Java 5 and String since Java 7. String support is compiler sugar: it switches on `hashCode()` and then confirms with `equals` to handle collisions, so underneath it's still an int-based tableswitch/lookupswitch.
2. **case null**: What happened when a switch hit null before Java 21?
   - **A:** Before Java 21, a null selector threw `NullPointerException` (from calling hashCode/ordinal/unboxing on String/enum/wrappers), so you had to check for null beforehand. Java 21 pattern-matching switch supports an explicit `case null` (or `case null, default ->`), and without it still throws NPE for backward compatibility.
3. **Visitor pattern vs pattern matching**: Which makes adding new types easier, and which makes adding new operations easier?
   - **A:** The Visitor pattern makes adding operations easy (write a new Visitor) but adding types hard (every visitor must change), whereas OO polymorphism is the reverse. Sealed interfaces with pattern-matching switch make adding operations as easy as Visitor (just a new switch function), and when you add a type the compiler's exhaustiveness check flags every switch to update, with far less boilerplate.
4. **Nested record patterns**: How to write `case Line(Point(var x1, var y1), Point p2)`.
   - **A:** Java 21 supports nested record pattern deconstruction: `case Line(Point(var x1, var y1), Point p2) -> ...` matches a Line, calls its accessors, matches the first component as a Point binding x1 and y1, and binds the second as p2. It combines with `when` guards, e.g. `case Line(Point(var x1, var y1), Point p2) when x1 == p2.x() ->`, and nested patterns don't match null components.

**Key points:**

1. **Arrows, no fall-through**: switch expressions can return values.
2. **Type + record patterns**: Match and destructure in one step.
3. **when guards**: Extra conditions.
4. **Exhaustiveness checks**: With sealed + switch the compiler guarantees every case is covered.

---

<!-- #endregion -->

<!-- #region Java · 6. Spring framework (42–48) -->

### 42. IoC and dependency injection

**Frequency:** High

**Question:** What are IoC and DI? How does the Spring container work? Why is constructor injection recommended?

**Solution:**

1. **IoC**: Inversion of control — objects no longer `new` their own dependencies; the container creates, wires, and manages their lifecycle. **DI** is how IoC is implemented: the container "injects" dependencies into objects. Benefits: decoupling, testability (inject mocks), and swappable implementations.
2. **Container core**: `BeanFactory` is the basic container; `ApplicationContext` adds events, i18n, resource loading, and automatic registration of post-processors. On startup the container parses configuration into `BeanDefinition`s, which `BeanFactoryPostProcessor`s refine, and then `refresh()` instantiates all non-lazy singletons.
3. **Three injection styles**: Constructor injection, setter injection, field injection (`@Autowired` on fields).
```java
@Service
class OrderService {
    private final PaymentClient payment;          // final, immutable
    OrderService(PaymentClient payment) {          // @Autowired optional with a single constructor (Spring 4.3+)
        this.payment = payment;
    }
}
```
4. **Why constructor injection**: Dependencies are immutable (final), the object is complete the moment it's created, a bloated constructor "warns" you the class has too many responsibilities, and it can be unit-tested without the container; field injection hides dependencies and can't be final.
5. **Type conflicts**: With multiple beans of the same type, use `@Primary`, `@Qualifier`, or inject `List<T>`/`Map<String, T>` to get all implementations (common for the Strategy pattern).

**Evolution:**

1. **XML → annotations → Java Config**: Annotation-driven in Spring 2.5, `@Configuration` in Spring 3, and Spring Boot is XML-free.
2. **Spring 4.3**: Implicit injection for single constructors.
3. **Spring 6 / Boot 3 AOT**: Generates BeanDefinition code at build time, supporting GraalVM Native Image and reducing runtime reflection.

**Follow-ups:**

1. **BeanFactory vs FactoryBean**: What does `&name` return?
   - **A:** BeanFactory is Spring's top-level IoC container interface that manages all beans; a FactoryBean is a special bean that encapsulates complex creation logic (e.g. MyBatis's `SqlSessionFactoryBean`). `getBean("name")` returns the product of its `getObject()`, while `getBean("&name")` returns the FactoryBean itself.
2. **@Autowired vs @Resource**: By type vs by name.
   - **A:** `@Autowired` is Spring's annotation that injects by type, falling back to the field/parameter name among multiple candidates, disambiguated with `@Qualifier`/`@Primary` and supporting `required=false`. `@Resource` is the Jakarta standard (`jakarta.annotation.Resource` in Boot 3) that resolves by name first and then by type; constructor injection uses @Autowired (or nothing at all).
3. **Bean scopes**: singleton, prototype, request, session; why does injecting a prototype into a singleton "not work", and how do you fix it (`ObjectProvider`, `@Lookup`)?
   - **A:** singleton means one instance per container, prototype a new instance per lookup, and request/session bind to a web request/session. A prototype injected into a singleton is injected only once at singleton creation, so the singleton keeps the same instance and the scope seems not to work; fix it by injecting `ObjectProvider<T>` and calling `getObject()` each time, using `@Lookup` method injection, or a scoped proxy (`proxyMode = ScopedProxyMode.TARGET_CLASS`).
4. **Are singleton beans thread-safe**: Safe if stateless, unsafe if they have mutable fields.
   - **A:** Spring gives singleton beans no thread-safety guarantees; they're shared by all request threads. Stateless beans (only injected dependencies, only local variables in methods) are inherently safe, while beans with mutable fields (counters, a cached SimpleDateFormat) must switch to locals, ThreadLocal, concurrent types or immutable objects.

**Key points:**

1. **IoC/DI**: The container creates and injects dependencies.
2. **BeanDefinition**: Configuration becomes definitions first, then instances.
3. **Constructor injection**: Immutable, complete, easy to test.
4. **Multiple implementations**: @Qualifier or inject a collection.

---

### 43. Spring bean lifecycle

**Frequency:** High

**Question:** Describe the full lifecycle of a Spring bean from creation to destruction, and the common extension points.

**Solution:**

1. **Instantiation**: `createBeanInstance` creates the object via a constructor or factory method (before that, `InstantiationAwareBeanPostProcessor.postProcessBeforeInstantiation` gets a chance to return a proxy directly).
2. **Property population**: `populateBean` injects dependencies; `@Autowired`/`@Value` are handled by `AutowiredAnnotationBeanPostProcessor`.
3. **Initialization** (`initializeBean`):
   - Aware callbacks: `BeanNameAware`, `BeanFactoryAware`, `ApplicationContextAware`.
   - `BeanPostProcessor.postProcessBeforeInitialization` (`@PostConstruct` runs here).
   - `InitializingBean.afterPropertiesSet()` → custom `init-method`.
   - `BeanPostProcessor.postProcessAfterInitialization` (**AOP proxies are created here**).
4. **In use**: After all singletons are initialized, `SmartInitializingSingleton` is called back and the container publishes `ContextRefreshedEvent`.
5. **Destruction**: On container shutdown, `@PreDestroy` → `DisposableBean.destroy()` → `destroy-method`. The container doesn't manage destruction of prototype beans.
```java
@Component
class CacheWarmer {
    @PostConstruct void init()    { /* dependencies are injected; safe to warm the cache */ }
    @PreDestroy   void cleanup() { /* release resources */ }
}
```

**Evolution:**

1. **Interface callbacks → annotations**: From `InitializingBean` to JSR-250 `@PostConstruct`, reducing coupling to Spring APIs.
2. **Spring 6 / Jakarta EE 9+**: The package moved from `javax.annotation` to `jakarta.annotation`.
3. **Startup events**: Spring Boot's `ApplicationRunner`/`ApplicationReadyEvent` are better places for "after the app is ready" logic.

**Follow-ups:**

1. **Calling a @Transactional method from @PostConstruct**: Why doesn't the transaction apply?
   - **A:** `@PostConstruct` runs during bean initialization, before the AOP proxy is created in `postProcessAfterInitialization`, and the call happens on the raw target via this, bypassing the proxy, so no transaction applies. Use an `ApplicationReadyEvent`/`ContextRefreshedEvent` listener, `SmartInitializingSingleton`, a call through another bean, or programmatic `TransactionTemplate`.
2. **Initializing BeanPostProcessors themselves**: Why can't beans that a BPP depends on be processed by other BPPs ("not eligible for getting processed")?
   - **A:** BeanPostProcessors are instantiated early, before regular beans; any beans a BPP depends on get created before all BPPs are registered, so processors like the AOP auto-proxy creator or the `@Async` processor aren't ready to process them, logged as `is not eligible for getting processed by all BeanPostProcessors`. Those beans lose transactions and AOP; fix it by declaring the BPP via a static `@Bean` and fetching dependencies lazily with `ObjectProvider` or `@Lazy`.
3. **BeanFactoryPostProcessor vs BeanPostProcessor**: The former works on definitions, the latter on instances.
   - **A:** A BeanFactoryPostProcessor runs before any bean is instantiated and works on BeanDefinition metadata, modifying or registering definitions (e.g. `PropertySourcesPlaceholderConfigurer` resolving placeholders, `ConfigurationClassPostProcessor` parsing @Configuration). A BeanPostProcessor runs around each bean's initialization and works on the instance itself, able to wrap or replace it (e.g. creating AOP proxies).
4. **Graceful shutdown**: How `server.shutdown=graceful` works with @PreDestroy.
   - **A:** With `server.shutdown=graceful`, on SIGTERM the web server stops accepting new requests and waits up to `spring.lifecycle.timeout-per-shutdown-phase` (30s default) for in-flight requests to finish. Then the context stops SmartLifecycle beans by phase and destroys beans, running `@PreDestroy`, so cleanup like closing pools or flushing buffers happens after requests drain; in Kubernetes pair it with a preStop hook and readiness probe to drain traffic.

**Key points:**

1. **Four phases**: Instantiation → population → initialization → destruction.
2. **Initialization order**: Aware → BPP before (@PostConstruct) → afterPropertiesSet → init-method → BPP after.
3. **When AOP kicks in**: Proxies are created in postProcessAfterInitialization.
4. **prototype**: The container doesn't destroy them.

---

### 44. Circular dependencies and the three-level cache

**Frequency:** High

**Question:** How does Spring resolve circular dependencies? Why does it need a three-level cache? Which circular dependencies can't be resolved?

**Solution:**

1. **Three-level cache** (`DefaultSingletonBeanRegistry`):
   - Level 1 `singletonObjects`: Fully initialized beans.
   - Level 2 `earlySingletonObjects`: Early references exposed ahead of time (possibly proxies).
   - Level 3 `singletonFactories`: `ObjectFactory`s that call `getEarlyBeanReference` to produce the early reference.
2. **Resolution flow** (A ↔ B): Create A; after instantiation put A's factory in level 3 → populating A needs B → create B, which needs A → take the factory from level 3 to produce A's early reference and put it in level 2 → B completes → A gets B injected and completes, moving to level 1.
3. **Why three levels**: If A needs an AOP proxy, the proxy is normally created at the very end of initialization; so that B receives the **proxy** rather than the raw object, the level-3 factory **defers** the decision about whether to create the proxy early (`SmartInstantiationAwareBeanPostProcessor`). The proxy is created early only when a cycle actually occurs; otherwise normal timing is kept.
4. **What can't be resolved**: Cycles through **constructor injection** (each needs the other before instantiation, so nothing can be exposed early); **prototype** scope; `@Async` and similar, which swap in a new proxy in postProcessAfterInitialization that doesn't match the early reference (throws `BeanCurrentlyInCreationException`).
```java
// Workaround for constructor cycles: inject a @Lazy proxy
OrderService(@Lazy UserService userService) { this.userService = userService; }
```
5. **Best practice**: Circular dependencies usually signal a design problem; eliminate them by extracting shared services or decoupling via events.

**Evolution:**

1. **Early Spring**: Field/setter circular dependencies allowed by default.
2. **Spring Boot 2.6**: Circular dependencies **forbidden** by default (`spring.main.allow-circular-references=false`), failing at startup.
3. **Spring 6.x**: The three-level cache remains, but the project keeps steering users toward constructor injection.

**Follow-ups:**

1. **Is a two-level cache enough**: Without AOP, could two levels solve it?
   - **A:** Without AOP two levels suffice: put the early, instantiated object in the second-level cache and let other beans reference it. The third level holds an `ObjectFactory` that only creates a proxy early via `getEarlyBeanReference` when needed, ensuring the reference injected elsewhere and the final bean are the same proxy, while keeping the normal rule of creating proxies after initialization.
2. **Why @Async fails**: How does its proxy creation differ from @Transactional's?
   - **A:** @Transactional proxies come from `AbstractAutoProxyCreator`, a `SmartInstantiationAwareBeanPostProcessor` that can expose the proxy early via `getEarlyBeanReference` during cycles. @Async proxies are created by `AsyncAnnotationBeanPostProcessor` only after initialization and don't take part in early references, so others get the raw object while the final bean is a proxy; Spring detects the mismatch and throws `BeanCurrentlyInCreationException`, so use `@Lazy` injection or remove the cycle.
3. **Prototype cycles**: Why do they throw immediately?
   - **A:** Prototype beans aren't cached and are created fresh each time, so A needs a new B which needs a new A, recursing forever with no early reference in the three-level cache to break it. Spring detects a prototype already in creation via `prototypesCurrentlyInCreation` and throws `BeanCurrentlyInCreationException`; constructor-injection cycles are unresolvable for the same reason.
4. **Detection**: How do you find the dependency cycle from the Boot 2.6+ startup error?
   - **A:** Spring Boot 2.6+ prohibits circular references by default (`spring.main.allow-circular-references=false`), and startup fails with `The dependencies of some of the beans in the application context form a cycle` plus an ASCII diagram listing every bean and injection point around the cycle. Use it to refactor: extract shared logic into a third bean, use events or `@Lazy`, and only set allow-circular-references=true as a last resort.

**Key points:**

1. **Three-level cache**: Finished beans, early references, early-reference factories.
2. **Purpose of level 3**: Defer the decision to create an AOP proxy early.
3. **Constructor injection can't be resolved**: Work around with @Lazy.
4. **Forbidden by default since Boot 2.6**: Eliminate cycles by design.

---

### 45. Spring AOP and proxying

**Frequency:** High

**Question:** How is Spring AOP implemented? What's the difference between JDK dynamic proxies and CGLIB? Why doesn't AOP apply to calls within the same class?

**Solution:**

1. **Core concepts**: Aspect, JoinPoint (Spring only supports method execution), Pointcut, Advice (Before/After/AfterReturning/AfterThrowing/Around), and weaving (Spring weaves at runtime through proxies).
2. **Proxy creation**: `AbstractAutoProxyCreator` (a BeanPostProcessor) checks in `postProcessAfterInitialization` whether a bean matches any pointcut and, if so, creates a proxy; invocations pass through a `MethodInterceptor` chain.
3. **JDK vs CGLIB**: JDK proxies require interfaces and generate an implementation of them; CGLIB generates a **subclass** of the target and can't proxy `final` classes/methods or `private` methods. **Since Spring Boot 2.0, `proxyTargetClass=true` is the default, so CGLIB is used throughout**.
4. **Self-invocation bypass**: When the proxy calls `a()` and `a()` calls `this.b()`, the call goes to the **raw object**, bypassing the proxy, so `@Transactional`/`@Async`/`@Cacheable` on b don't apply.
```java
@Service
class OrderService {
    @Lazy @Autowired private OrderService self; // option 1: inject your own proxy
    public void place() { self.audit(); }       // goes through the proxy
    @Transactional(propagation = Propagation.REQUIRES_NEW) public void audit() {}
}
// Option 2: move it to another bean; option 3: AopContext.currentProxy() (requires exposeProxy=true)
```
5. **Compared to AspectJ**: AspectJ weaves bytecode at compile time/load time, supports join points like fields and constructors, and has no self-invocation problem; Spring AOP only borrows its annotation syntax.

**Evolution:**

1. **Spring 1.x**: XML configuration based on ProxyFactoryBean.
2. **Spring 2.0**: `@AspectJ` annotation style.
3. **Spring 4 / Boot 2**: CGLIB repackaged into spring-core and made Boot's default proxy mechanism; Objenesis lets proxy classes skip the target constructor.

**Follow-ups:**

1. **Ordering of multiple aspects**: How does `@Order` control it, and how do Around advices nest?
   - **A:** Multiple aspects are ordered by `@Order` (or `Ordered`): lower values have higher precedence and sit further out, so Around advices nest like an onion, with the highest-priority aspect's before logic running first and its after logic last. Without explicit ordering the order across aspects is undefined; for example, a retry aspect must have a lower order than the transaction aspect to wrap it.
2. **Null fields in a CGLIB proxy**: Why do you get nothing when accessing a field directly on the proxy?
   - **A:** A CGLIB proxy is a subclass instance that Spring creates via Objenesis without running constructors, so the proxy's own fields are default nulls while the real state lives in the target object. Method calls are intercepted and delegated to the target, but direct field access (public fields, or fields read inside final methods that can't be intercepted) hits the proxy's empty fields, so always access state through methods.
3. **Annotations on private methods**: Why don't they work?
   - **A:** JDK dynamic proxies only intercept interface methods and CGLIB intercepts by subclassing and overriding, but private methods can't be overridden (nor can final or static), so annotations there have no effect. Private methods are also only callable from inside the class via this, which bypasses the proxy anyway; Spring 6 supports @Transactional on protected/package-private methods but never private ones.
4. **Performance**: Is the proxy invocation overhead worth worrying about?
   - **A:** Usually not: proxy invocation costs nanoseconds to sub-microseconds, negligible next to the milliseconds spent on database or network I/O. What matters is the advice logic itself (heavy logging, reflection, serializing arguments) and overly broad pointcuts proxying too many beans; only avoid AOP on extremely hot, tiny methods.

**Key points:**

1. **Runtime proxies**: Spring AOP = proxy + interceptor chain.
2. **CGLIB by default in Boot**: final/private methods can't be advised.
3. **Self-invocation bypass**: `this` calls skip the proxy.
4. **AspectJ**: Use bytecode weaving when you need more power.

---

### 46. When @Transactional silently fails

**Frequency:** High

**Question:** How does @Transactional work? In which situations does the transaction not take effect?

**Solution:**

1. **How it works**: `TransactionInterceptor`, an AOP interceptor, begins a transaction via `PlatformTransactionManager` before the method (gets a connection, `setAutoCommit(false)`), binds the connection to a `ThreadLocal` (`TransactionSynchronizationManager`), commits on normal return, and rolls back on exceptions according to the rules.
2. **Proxy-related failures**: **Self-invocation within the same class**; non-`public` methods (since Spring 6, protected/package-private work under CGLIB proxies, but private never does); `final`/`static` methods; the class isn't a Spring bean.
3. **Exception-related failures**: By default only `RuntimeException` and `Error` trigger rollback — **checked exceptions don't**; exceptions swallowed by a `catch` and never rethrown; use `rollbackFor = Exception.class`.
```java
@Transactional(rollbackFor = Exception.class)
public void transfer(long from, long to, BigDecimal amt) throws IOException {
    accountDao.debit(from, amt);
    accountDao.credit(to, amt);
    notifier.send();   // if this throws IOException and rollbackFor isn't set, the first two steps aren't rolled back
}
```
4. **Thread- and resource-related**: Database work done on a new thread or asynchronously inside the method (the connection is bound to a ThreadLocal, so different threads mean different transactions); a storage engine without transactions (MyISAM); the wrong transaction manager with multiple data sources.
5. **Misconfigured propagation**: An inner `NOT_SUPPORTED`/`NEVER` runs non-transactionally; an inner `REQUIRED` that throws and is caught by the outer method leads to `UnexpectedRollbackException` on commit (the transaction is already marked rollback-only).

**Evolution:**

1. **Programmatic → declarative**: From `TransactionTemplate` to `@Transactional`; TransactionTemplate is still better when you need precise control over scope.
2. **Spring 5.2 reactive transactions**: `ReactiveTransactionManager`, with transaction context stored in the Reactor Context rather than a ThreadLocal.
3. **Spring 6.0**: Non-private protected/package-private methods supported in class-based proxy mode.

**Follow-ups:**

1. **Large transactions**: What are the risks of calling RPC/sending MQ messages inside a transaction? How do you split them out (`TransactionSynchronization.afterCommit`, `@TransactionalEventListener`)?
   - **A:** Calling RPC or sending MQ messages inside a transaction holds the DB connection and row locks for a long time, exhausting the pool, and causes inconsistency when the remote side succeeds but the transaction rolls back (or the message is sent but the DB rolls back). Move them after commit with `TransactionSynchronizationManager.registerSynchronization`'s `afterCommit` or `@TransactionalEventListener(phase = AFTER_COMMIT)`, and use the transactional outbox pattern for reliable delivery.
2. **readOnly = true**: What does it actually do (Hibernate skips dirty checking; can route to a replica)?
   - **A:** `readOnly = true` is an optimization hint: Hibernate sets `FlushMode.MANUAL` and skips dirty checking and snapshots, saving memory and CPU, and the JDBC connection gets `setReadOnly(true)`, which databases like MySQL can optimize for. With `AbstractRoutingDataSource` plus `LazyConnectionDataSourceProxy` it can also route to read replicas, but it doesn't strictly prevent every write.
3. **Transaction timeout**: When does `timeout` take effect?
   - **A:** `timeout` counts from transaction start but is only checked when SQL executes: Spring sets JDBC `Statement.setQueryTimeout` to the remaining time, or throws `TransactionTimedOutException` before the next statement if time has run out. If the time is spent in Java code or remote calls after the last SQL, the transaction still commits; it can't interrupt non-database work.
4. **Transactions and locks**: `SELECT ... FOR UPDATE` only makes sense inside a transaction.
   - **A:** Locks from `SELECT ... FOR UPDATE` are held until the transaction ends; without a transaction (autocommit), the statement commits immediately and releases the lock, so the subsequent read-modify-write is unprotected. Run it inside a `@Transactional` method, make sure the WHERE clause uses an index or it may lock many rows or the whole table, and keep the transaction short to limit lock waits.

**Key points:**

1. **AOP + ThreadLocal connection**: Transactions rely on proxies and thread binding.
2. **Self-invocation and non-public methods**: The most common causes of failure.
3. **rollbackFor**: Checked exceptions don't roll back by default.
4. **Across threads**: Work on a new thread isn't in the same transaction.

---

### 47. Transaction propagation and isolation levels

**Frequency:** High

**Question:** What transaction propagation behaviors does Spring offer? How do REQUIRED, REQUIRES_NEW, and NESTED differ?

**Solution:**

1. **Seven propagation behaviors**: `REQUIRED` (default — join if one exists, otherwise create), `REQUIRES_NEW` (always create, suspending the outer one), `NESTED` (create a savepoint if an outer transaction exists), `SUPPORTS` (join if present, otherwise run non-transactionally), `NOT_SUPPORTED` (run non-transactionally, suspending the outer one), `MANDATORY` (a transaction must exist, else throw), `NEVER` (throw if a transaction exists).
2. **REQUIRED**: Inner and outer share one physical transaction. If the inner method throws, even if the outer catches it, the transaction is already marked rollback-only and the outer commit throws `UnexpectedRollbackException`.
3. **REQUIRES_NEW**: The inner transaction is independent and uses a **new database connection**; once it commits, an outer rollback doesn't affect it. Common for audit logs and operation records. Note that the outer method holds a connection while the inner one takes another, so under high concurrency this can exhaust the pool and deadlock.
4. **NESTED**: Built on JDBC **savepoints** — an inner rollback only rolls back to the savepoint and the outer can continue; an outer rollback takes the inner work with it. Only supported by `DataSourceTransactionManager`; JPA generally doesn't support it.
```java
@Transactional
public void placeOrder(Order o) {
    orderDao.insert(o);
    try { couponService.use(o); }          // NESTED: a failure only rolls back the coupon part
    catch (Exception e) { log.warn("coupon failed", e); }
    auditService.record(o);                // REQUIRES_NEW: committed independently
}
```
5. **Isolation levels**: `@Transactional(isolation = ...)` defaults to `DEFAULT`, i.e. the database default (REPEATABLE_READ for MySQL InnoDB, READ_COMMITTED for PostgreSQL/Oracle).

**Evolution:**

1. **Inherited from EJB**: Propagation comes from EJB CMT; Spring added NESTED.
2. **JTA distributed transactions → eventual consistency**: Cross-database/cross-service work no longer relies on XA, moving to Saga, TCC, and local message tables.
3. **Transactional events**: Spring 4.2 `@TransactionalEventListener(phase = AFTER_COMMIT)` for post-commit actions.

**Follow-ups:**

1. **REQUIRES_NEW and pool deadlock**: With a pool of 10, what happens when 10 concurrent requests each hold a connection and request another?
   - **A:** You get a pool deadlock: 10 requests each hold a connection for the outer transaction, REQUIRES_NEW suspends it (without releasing the connection) and asks for another, the pool is empty, and everyone waits for connections that will never be freed until acquisition times out. Size the pool for concurrency × (nesting depth + 1), avoid REQUIRES_NEW on hot concurrent paths, or move the inner work outside the outer transaction.
2. **NESTED vs REQUIRES_NEW**: What happens to the inner work in each case when the outer transaction rolls back?
   - **A:** REQUIRES_NEW runs an independent transaction on a new connection, so once the inner one commits it's durable and an outer rollback doesn't undo it. NESTED uses a savepoint on the same connection: the inner part can roll back to the savepoint without affecting the outer, but an outer rollback also undoes the inner changes since they're part of the same transaction (requires savepoint support, e.g. DataSourceTransactionManager).
3. **UnexpectedRollbackException**: How do you avoid it (REQUIRES_NEW/NESTED for the inner call, or don't catch)?
   - **A:** When an inner REQUIRED method throws, it marks the shared transaction rollback-only; the outer method catches the exception, carries on and tries to commit, and Spring rolls back and throws `UnexpectedRollbackException`. If the inner failure shouldn't affect the outer work, give the inner call its own boundary with REQUIRES_NEW or NESTED; otherwise don't swallow the exception and let the whole transaction roll back.
4. **Propagation with self-invocation**: Does REQUIRES_NEW apply on a same-class call?
   - **A:** No: a same-class call via this bypasses the proxy, so the transaction interceptor never runs and the inner method simply executes within the outer transaction with REQUIRES_NEW ignored. Move the method to another bean, inject the self-proxy, or use a `TransactionTemplate` configured with `PROPAGATION_REQUIRES_NEW`.

**Key points:**

1. **REQUIRED by default**: One shared transaction; an inner failure rolls back everything.
2. **REQUIRES_NEW**: Independent transaction, independent connection.
3. **NESTED**: Savepoints, partial rollback.
4. **Isolation**: DEFAULT follows the database.

---

### 48. How Spring Boot auto-configuration works

**Frequency:** High

**Question:** How is Spring Boot auto-configuration implemented? What is a starter? How do you build a custom starter?

**Solution:**

1. **Entry point**: `@SpringBootApplication` = `@SpringBootConfiguration` + `@ComponentScan` + `@EnableAutoConfiguration`. The last one loads candidate auto-configuration classes via `@Import(AutoConfigurationImportSelector.class)`.
2. **Candidate list**: Before Boot 2.7 it read `META-INF/spring.factories`; **Boot 3** reads `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`, one `@AutoConfiguration` class per line.
3. **Conditional configuration**: Auto-configuration classes lean heavily on `@ConditionalOnClass` (only if the class is on the classpath), `@ConditionalOnMissingBean` (only if the user hasn't defined one — "convention over configuration, user wins"), `@ConditionalOnProperty`, and `@ConditionalOnWebApplication`.
4. **Configuration binding**: `@ConfigurationProperties(prefix = "xxx")` binds `application.yml` to a type-safe configuration object.
```java
@AutoConfiguration
@ConditionalOnClass(SmsClient.class)
@EnableConfigurationProperties(SmsProperties.class)
public class SmsAutoConfiguration {
    @Bean @ConditionalOnMissingBean
    SmsClient smsClient(SmsProperties p) { return new SmsClient(p.endpoint(), p.apiKey()); }
}
```
5. **starter**: Just an empty jar that aggregates dependencies (e.g. `spring-boot-starter-web` pulls in spring-webmvc, Jackson, embedded Tomcat); the real logic lives in the autoconfigure module. A custom starter is `xxx-spring-boot-autoconfigure` + `xxx-spring-boot-starter`, registered in the imports file. To troubleshoot, run with `--debug` to see the **Condition Evaluation Report**, or use Actuator's `/actuator/conditions`.

**Evolution:**

1. **Spring Boot 1.x/2.x**: Based on spring.factories.
2. **Boot 2.7**: Introduced `@AutoConfiguration` and the imports file; **Boot 3.0** dropped auto-configuration support in spring.factories and raised the baseline to Java 17 + Jakarta EE.
3. **Boot 3 AOT/Native**: Evaluates conditions at build time and generates optimized bean definitions for GraalVM.

**Follow-ups:**

1. **Overriding auto-configuration**: How do you exclude an auto-configuration (`exclude`)? Why does a custom bean override the default?
   - **A:** Exclude one with `@SpringBootApplication(exclude = XxxAutoConfiguration.class)` or the `spring.autoconfigure.exclude` property. A custom bean overrides the default because auto-configurations are processed after user configuration and their bean methods are mostly `@ConditionalOnMissingBean`, so they back off when a user-defined bean of that type already exists.
2. **Ordering**: What do `@AutoConfigureBefore/After` do?
   - **A:** `@AutoConfigureBefore/After` (or `@AutoConfiguration(before=..., after=...)` in Boot 3) control the processing order among auto-configuration classes, e.g. making sure `DataSourceAutoConfiguration` runs before JPA so the latter's `@ConditionalOnBean(DataSource.class)` evaluates correctly. They only apply to auto-configurations loaded via `AutoConfiguration.imports`, not to regular @Configuration classes.
3. **Configuration precedence**: The override order of command-line args, environment variables, and application-{profile}.yml.
   - **A:** From highest to lowest: command-line args > `SPRING_APPLICATION_JSON` > Java system properties > OS environment variables > `application-{profile}.yml` outside the jar > `application.yml` outside the jar > profile-specific inside the jar > `application.yml` inside the jar > `@PropertySource` > default properties. External beats packaged and profile-specific beats generic, so ops can override packaged config with env vars or startup args.
4. **Slow startup**: How do you analyze startup time (`ApplicationStartup`, lazy init via `spring.main.lazy-initialization`)?
   - **A:** Set `BufferingApplicationStartup` and read the Actuator `/actuator/startup` endpoint for per-step timings (e.g. bean instantiation), or use `FlightRecorderApplicationStartup` with JFR to find the slowest beans. Remedies include `spring.main.lazy-initialization=true` (at the cost of slower first requests and errors surfacing later), narrowing component scanning, excluding unneeded auto-configurations, and using CDS/AOT or Native Image.

**Key points:**

1. **@EnableAutoConfiguration**: Imports candidate configuration classes.
2. **Boot 3 imports file**: Replaces spring.factories.
3. **@Conditional**: Conditional on classpath, beans, and properties.
4. **User wins**: @ConditionalOnMissingBean lets your beans override the defaults.

---

<!-- #endregion -->

<!-- #region Java · 7. Engineering practice (49–50) -->

### 49. Java serialization and alternatives

**Frequency:** Medium

**Question:** How does native Java serialization work? What is `serialVersionUID` for? Why is native serialization discouraged?

**Solution:**

1. **Usage**: A class implements the `Serializable` marker interface, and `ObjectOutputStream.writeObject` writes the object graph (class descriptors and field values, following references recursively); `transient` and static fields aren't serialized.
2. **serialVersionUID**: On deserialization the UID in the stream is checked against the local class; a mismatch throws `InvalidClassException`. If not declared, it's computed from the class structure, so **even adding a field changes it** — always declare `private static final long serialVersionUID = 1L;` explicitly.
3. **Deserialization skips constructors**: The object is created via the no-arg constructor of the first non-Serializable superclass, so constructor validation is bypassed; validate in `readObject`, and protect singletons with `readResolve`.
4. **Security**: Deserializing untrusted data can trigger **gadget chains** for remote code execution (many CVEs in Apache Commons Collections, WebLogic, etc.). Use an `ObjectInputFilter` allowlist, or drop native serialization entirely.
```java
ObjectInputFilter filter = ObjectInputFilter.Config.createFilter(
        "com.example.dto.*;java.base/*;!*");   // allow only the listed packages
ois.setObjectInputFilter(filter);
```
5. **Alternatives**: For cross-service traffic/persistence use JSON (Jackson), Protobuf, Avro, or Kryo/Hessian (common in RPC frameworks). Protobuf is compact, fast, and has an explicit schema with forward-compatibility rules.

**Evolution:**

1. **Java 9 (JEP 290)**: Deserialization filters via `ObjectInputFilter` (also backported to 8u121).
2. **Java 16 record serialization**: Record deserialization must go through the canonical constructor, so validation can't be bypassed.
3. **Java 17 (JEP 415)**: Context-specific filter factories; Oracle's long-term plan is to gradually de-emphasize native serialization.

**Follow-ups:**

1. **Superclass not Serializable**: What happens to the superclass fields?
   - **A:** If the superclass isn't Serializable, its fields aren't serialized, and on deserialization its no-arg constructor runs to initialize them, giving defaults or whatever that constructor sets. If there's no accessible no-arg constructor, deserialization throws `InvalidClassException`; to keep superclass state, handle it manually in the subclass's `writeObject`/`readObject`.
2. **Externalizable**: How does it differ from Serializable?
   - **A:** Serializable is a marker interface: the JVM reflectively serializes all non-transient fields and deserialization skips the class's own constructor. Externalizable requires implementing `writeExternal`/`readExternal` for full control over content and format, usually more compact and faster, and deserialization first calls the public no-arg constructor and then readExternal.
3. **Breaking singletons**: How does deserialization break a singleton, and how does `readResolve` fix it? Why are enums inherently safe?
   - **A:** Deserialization creates a new object without the usual constructor, so each deserialization yields another "singleton" instance. Implementing `private Object readResolve() { return INSTANCE; }` replaces the result with the existing instance; enums serialize only their name and deserialize via `Enum.valueOf` to the existing constant, and reflection can't instantiate enums, so they're inherently safe.
4. **Jackson polymorphic deserialization**: Why is `enableDefaultTyping` also a security risk?
   - **A:** `enableDefaultTyping` (now `activateDefaultTyping`) embeds class names in JSON and instantiates whatever type is named, so attackers can specify dangerous gadget classes on the classpath (JNDI or `TemplatesImpl`-related) to achieve remote code execution during deserialization, the root of many Jackson CVEs. Use `@JsonTypeInfo(use = Id.NAME)` with a `@JsonSubTypes` allowlist, or a strict `PolymorphicTypeValidator` when class names are unavoidable.

**Key points:**

1. **Explicit UID**: Avoid incompatibility when the class changes.
2. **Constructors bypassed**: Deserialization skips constructor validation.
3. **Security risk**: Never deserialize untrusted data, or use an allowlist filter.
4. **Alternatives**: Cross-language formats such as JSON/Protobuf.

---

### 50. Singleton pattern and double-checked locking

**Frequency:** High

**Question:** Write a thread-safe singleton. Why does double-checked locking need volatile? What other implementations are there?

**Solution:**

1. **Eager initialization**: Created at class load, made thread-safe by class initialization; simple, but not lazy.
2. **Double-checked locking (DCL)**:
```java
public final class Config {
    private static volatile Config instance;   // must be volatile
    private Config() {}
    public static Config getInstance() {
        Config local = instance;               // fewer volatile reads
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
3. **Why volatile is needed**: `new Config()` is three steps — allocate memory, run the constructor, assign the reference to instance. The last two can be **reordered**, so another thread's first check may see a non-null but **not yet fully initialized** object. volatile forbids that reordering and guarantees visibility (only effective after JSR-133 in Java 5).
4. **Static nested holder**: Leverages lazy class initialization and the thread safety of `<clinit>` — lock-free and lazy; recommended.
```java
private static class Holder { static final Config INSTANCE = new Config(); }
public static Config getInstance() { return Holder.INSTANCE; }
```
5. **Enum singleton**: `enum Config { INSTANCE; }` — recommended by *Effective Java*, inherently safe against **reflection** (`Constructor.newInstance` throws for enums) and **deserialization**. Other implementations must check for an existing instance in the constructor and implement `readResolve`.

**Evolution:**

1. **Before Java 5**: DCL was unsafe even with volatile (old memory model).
2. **Java 5+**: Strengthened volatile semantics made DCL work; Holder and enum became the mainstream idioms.
3. **The DI era**: In business code singletons are usually managed by the Spring container (singleton scope by default), and hand-written singletons are mostly for low-level utilities; Java 25 also previews `StableValue` (JEP 502) for lazily initialized constants.

**Follow-ups:**

1. **Dropping the second null check**: Threads queued on the lock each create a new instance.
   - **A:** Several threads can pass the first null check and queue on the lock; after the first creates the instance and releases the lock, each following thread would create yet another instance without the second check, breaking the singleton and overwriting the reference. The second check ensures only the first thread creates it, while the first check avoids locking once the instance exists.
2. **Breaking singletons via reflection**: How do you defend against it?
   - **A:** Reflection can call the private constructor via `setAccessible(true)`; you can defend by throwing from the constructor if an instance already exists (still racy if reflection runs before normal initialization). The most robust choice is an enum singleton, since `Constructor.newInstance` refuses to create enums and enums also resist serialization attacks.
3. **Spring singleton vs GoF singleton**: Different scope (one per container vs one per ClassLoader).
   - **A:** A GoF singleton guarantees one instance per ClassLoader, enforced by the class itself via a private constructor and static accessor. A Spring singleton is one instance per bean name per container, with lifecycle managed by the container; the same class can be registered as several named beans and each container has its own, and it's far friendlier to testing and DI.
4. **Downsides of singletons**: Global state, hard to test, hidden dependencies.
   - **A:** Singletons are essentially global mutable state accessible from anywhere, creating hidden coupling, hard-to-reason side effects and extra thread-safety burdens. Fetching them through static accessors hides real dependencies, makes mocking and substitution hard and lets tests pollute each other's state; prefer letting a DI container manage singleton-scoped objects and inject them via constructors.

**Key points:**

1. **DCL + volatile**: Prevents reordering from exposing a half-initialized object.
2. **Holder**: Lazy + lock-free; recommended.
3. **Enum**: Resistant to reflection and deserialization.
4. **Prefer container management**: Let the DI container manage singletons in business code.

---

<!-- #endregion -->

<!-- #region Python · 1. Language basics (51–58) -->

### 51. Mutable vs immutable objects and argument passing

**Frequency:** High

**Question:** Is Python pass-by-value or pass-by-reference? How do mutable and immutable objects behave differently when modified inside a function?

**Solution:**

1. **Everything is an object; variables are names**: A Python variable is just a **name (reference)** bound to an object. `a = b` doesn't copy anything — it makes both names point to the same object. Argument passing is **call by sharing**: the parameter receives a copy of the reference to the caller's object.

2. **Immutable objects**: `int`, `float`, `str`, `tuple`, `frozenset`, and `bytes` can't be modified in place. `x += 1` inside a function actually creates a new object and **rebinds the local name**; the caller's name is unaffected.

3. **Mutable objects**: `list`, `dict`, `set`, and custom class instances can be modified in place. `lst.append(1)` inside a function is visible to the caller, but `lst = [1]` merely rebinds the local name and the caller sees nothing.

```python
def f(nums: list[int], n: int) -> None:
    nums.append(4)   # in-place mutation, visible to caller
    nums = [0]       # rebinds local name, invisible to caller
    n += 1           # new int object, invisible to caller

a, k = [1, 2, 3], 10
f(a, k)
print(a, k)  # [1, 2, 3, 4] 10
```

4. **The `+=` trap**: On a list, `+=` calls `__iadd__` and extends in place; on a tuple it creates a new object. The classic puzzle `t = ([],); t[0] += [1]` **mutates the list successfully and then raises TypeError**, because the second step — assigning back into the tuple slot — fails.

**Evolution:**

1. **Semantics never changed**: From Python 2 through 3.13, call-by-sharing semantics have stayed the same; what changed is the tooling — type hints (`Sequence[int]` rather than `list[int]`) can express "I won't mutate your argument".

2. **Better immutability tools**: Beyond `tuple` and `frozenset`, `dataclass(frozen=True)` (3.7) and `types.MappingProxyType` provide read-only views, and 3.13 added `copy.replace()` to make "modify a copy" of immutable objects easy.

**Follow-ups:**

1. **Why can a list inside a tuple be modified**: Immutability means the references the container holds don't change — not that the referenced objects are immutable.
   - **A:** A tuple's immutability only means its slots can't be rebound to different objects; the list it references is itself mutable, so its contents can be changed in place.

2. **How to prevent a function from mutating its arguments**: Pass a copy (`list(a)`), pass a tuple, or use read-only protocols like `Sequence`/`Mapping` in the type signature.
   - **A:** Defend at the call boundary: pass a copy (`list(a)`, `copy.deepcopy`) or an immutable type (tuple, `frozenset`, `types.MappingProxyType`), and annotate with `Sequence`/`Mapping` so the type checker flags mutating calls. This is needed because Python passes object references, so the function receives the very same object.

3. **Why does `t[0] += [1]` both raise and take effect**: Break it down into the three steps `__getitem__` → `__iadd__` → `__setitem__`.
   - **A:** `t[0] += [1]` first fetches the list via `__getitem__`, then `list.__iadd__` extends it in place (the change is already done), and finally `t.__setitem__(0, ...)` tries to store the result back into the tuple and raises `TypeError` — so the mutation has happened by the time the error is raised.

**Key points:**

1. **Passing model**: Python is call by sharing — neither pure pass-by-value nor C++-style pass-by-reference.

2. **Mutation vs rebinding**: In-place mutation is visible to the caller; rebinding is not.

3. **What immutable means**: Immutability refers to the object's own state; objects referenced by a container may still be mutable.

4. **`+=` depends on type**: Mutable types mutate in place; immutable types produce a new object.

---

### 52. `is` vs `==` and small-int / string interning

**Frequency:** High

**Question:** What's the difference between `is` and `==`? Why is `a = 256; b = 256; a is b` True, while 257 is sometimes False?

**Solution:**

1. **Identity vs equality**: `is` compares **object identity** (in CPython, the memory address, i.e. `id()`) and cannot be overloaded; `==` calls `__eq__` to compare **values** and can be customized.

2. **Small-int cache**: At startup CPython preallocates int objects for **[-5, 256]**, and every integer in that range reuses the same object, so `256 is 256` is always True. 257 is outside the range and created separately at runtime, so the `is` result is implementation-dependent.

3. **Compile-time constant folding**: Identical constants within the same code block (module or function) are merged by the compiler into `co_consts`, so in a script `a = 257; b = 257; a is b` is often True, while typing it line by line in the REPL gives False — **never rely on this**.

4. **String interning**: Identifier-like string literals (letters, digits, underscores only) are interned automatically; strings built at runtime are not. Use `sys.intern(s)` to intern manually when you have lots of repeated keys, saving memory and speeding up dict comparisons.

```python
import sys
s1 = "".join(["hello", "_world"])
s2 = "hello_world"
print(s1 == s2, s1 is s2)              # True False
print(sys.intern(s1) is sys.intern(s2))  # True
```

5. **The only correct uses of `is`**: Comparing against singletons — `None`, `True/False`, `Ellipsis`, custom sentinel objects. PEP 8 mandates `if x is None`.

**Evolution:**

1. **SyntaxWarning since 3.8**: Using `is` with a literal (e.g. `x is 1`) triggers a `SyntaxWarning` to flag the misuse.

2. **Immortal objects in 3.12 (PEP 683)**: `None`, small ints, interned strings, etc. became immortal — their refcounts no longer change — paving the way for subinterpreters and free-threading, while `is` semantics stay the same.

**Follow-ups:**

1. **Why is `x == None` discouraged**: `__eq__` can be overloaded to return anything (NumPy returns an array); `is None` can't be fooled and is faster.
   - **A:** `__eq__` can be overloaded arbitrarily (NumPy returns an element-wise array, ORMs return expression objects), so the result may not even be a bool; `None` is a singleton, so `is None` compares identity only, can't be fooled, and is faster because no method is called (PEP 8 mandates it).

2. **Does the same `id()` always mean the same object**: Only if the two objects' lifetimes overlap; addresses can be reused after an object is freed.
   - **A:** Not necessarily: `id()` is unique only during an object's lifetime (it's the memory address in CPython), and the address can be reused after the object is freed, so equal ids imply the same object only if the lifetimes overlap — e.g. `id([]) == id([])` can be True.

3. **When interning pays off**: The benefit of `sys.intern` when parsing JSON/CSV with many repeated field names.
   - **A:** When many duplicate strings stay in memory for a long time (e.g. identical field names or enum values across millions of JSON/CSV rows), `sys.intern` makes them share one object, saving memory and turning dict-key comparisons into pointer comparisons; the intern-table lookup has a cost, so it doesn't pay off for short-lived or rarely repeated strings.

**Key points:**

1. **Semantic difference**: `is` compares identity, `==` compares value.

2. **Caching is an implementation detail**: The small-int cache and string interning are CPython implementation details; application code must not rely on them.

3. **Use `is` for singletons**: Use `is` for `None`/sentinels and `==` for everything else.

---

### 53. Deep copy vs shallow copy

**Frequency:** High

**Question:** What's the difference between a shallow copy and a deep copy? How does `copy.deepcopy` handle circular references, and how can a custom class control copying?

**Solution:**

1. **Assignment is not copying**: `b = a` just adds another name.

2. **Shallow copy**: Creates a new container, but the elements are still **references to the original objects**. Ways to do it: `list(a)`, `a[:]`, `a.copy()`, `dict(d)`, `copy.copy(x)`. Mutating a nested mutable element affects the original.

3. **Deep copy**: `copy.deepcopy(x)` recursively copies all mutable sub-objects. It maintains a **`memo` dict (id → new object)** that both avoids copying shared sub-objects twice and handles circular references correctly.

```python
import copy
a = [[1, 2], [3]]
s = copy.copy(a)
d = copy.deepcopy(a)
a[0].append(99)
print(s[0], d[0])   # [1, 2, 99] [1, 2]

x = []; x.append(x)            # self-reference
y = copy.deepcopy(x)
print(y[0] is y)               # True, the cycle is preserved
```

4. **Custom copying**: Implement `__copy__(self)` and `__deepcopy__(self, memo)`; without them, the `copy` module falls back to the `__reduce_ex__` protocol (the same one pickle uses). Deep-copying an immutable object (int, str, a tuple of immutables) just returns the object itself.

5. **Performance**: `deepcopy` is pure-Python recursion and expensive; in hot paths, consider immutable data structures, a `json`/`pickle` round-trip, or a hand-written copy function.

**Evolution:**

1. **`copy.replace()` (3.13)**: A uniform "copy and change some fields" API for dataclasses, namedtuples, datetime, etc.; objects opt in via `__replace__`.

2. **Immutability-first style**: With frozen dataclasses and type checking now common, more and more code avoids the need for deep copies by using immutable data.

**Follow-ups:**

1. **The `[[0]*3]*3` trap**: The outer multiplication copies references to the same inner list; use `[[0]*3 for _ in range(3)]`.
   - **A:** The outer multiplication copies references to one inner list, so all three rows are the same object and changing `a[0][0]` changes every row; the list comprehension creates a new inner list on each iteration, so the rows are independent.

2. **Which objects can't be deep-copied**: Objects holding locks, file handles, sockets, or generators raise errors or misbehave.
   - **A:** Objects holding OS resources or execution state can't be meaningfully copied: locks, generators, sockets etc. raise `TypeError: cannot pickle ...`, and file handles are logically uncopyable; the fix is to implement `__deepcopy__` (or `__getstate__`/`__setstate__`) to skip or recreate those resources.

3. **What memo is for**: Besides cycles, it guarantees that sub-objects shared in the original remain shared in the copy.
   - **A:** `memo` is a dict from original object `id` to its copy, and `deepcopy` returns the existing copy when it meets an already-copied object, which both stops infinite recursion on cycles and preserves the object graph's sharing (two fields pointing to one sub-object still point to one copy).

**Key points:**

1. **Shallow copy copies one level**: Nested mutable objects remain shared.

2. **deepcopy uses memo**: Recursively copies and handles cycles.

3. **Customizable**: Control behavior via `__copy__`/`__deepcopy__`.

4. **Mind the cost**: Deep copies are expensive; prefer immutable designs.

---

### 54. The mutable default argument trap

**Frequency:** High

**Question:** What goes wrong when the following function is called several times, and why? How do you fix it? `def add(x, items=[]): items.append(x); return items`

**Solution:**

1. **Symptom**: Calling `add(1)` then `add(2)` returns `[1]` then `[1, 2]` — the default list is shared across calls.

2. **Root cause**: **Default values are evaluated exactly once, when the `def` statement executes (function definition time)**, and stored in the `func.__defaults__` tuple. Every subsequent call that omits the argument reuses that same object.

3. **Standard fix**: Use `None` as a sentinel and create a fresh object inside the function body.

```python
def add(x: int, items: list[int] | None = None) -> list[int]:
    if items is None:
        items = []
    items.append(x)
    return items

print(add.__defaults__)  # (None,)
```

4. **When `None` is a legitimate value**: Use a module-level sentinel `_MISSING = object()` to distinguish "not passed" from "passed None".

5. **Deliberate use**: This behavior is occasionally exploited as a quick cache (`def fib(n, _cache={})`), but it hurts readability — use `functools.cache` instead. Likewise, the default timestamp in `def f(ts=time.time())` is computed only once, at definition time.

**Evolution:**

1. **Unchanged at the language level**: Python has always evaluated defaults at definition time; PEP 671 (late-bound defaults with `=>`) was proposed but not accepted.

2. **Tooling fills the gap**: Pylint `W0102`, flake8-bugbear `B006`, and Ruff's default rules all catch it statically; dataclasses reject mutable defaults outright and require `field(default_factory=list)`.

**Follow-ups:**

1. **How dataclasses handle it**: Why `items: list = []` raises `ValueError`, and how `default_factory` solves it.
   - **A:** At class creation dataclass raises `ValueError` for unhashable defaults like `list`/`dict`/`set` (the check is based on unhashability since 3.11), because a default would be shared by all instances; `field(default_factory=list)` calls the factory in every `__init__` to create a fresh object.

2. **How to inspect defaults**: The difference between `__defaults__` and `__kwdefaults__`.
   - **A:** `__defaults__` is a tuple of default values for positional(-or-keyword) parameters in order, while `__kwdefaults__` is a dict of defaults for keyword-only parameters (after `*`); both are evaluated once when `def` runs, which is why you can see an accumulated mutable default through them.

3. **The same trap with class attributes**: `items = []` in a class body is shared by all instances, for the same underlying reason.
   - **A:** `items = []` in the class body runs once at class definition and becomes a class attribute that all instances reach through attribute lookup, so `self.items.append()` mutates the same list; create it per instance in `__init__` with `self.items = []`.

**Key points:**

1. **Evaluated at definition time**: Default arguments are evaluated once, when `def` runs.

2. **None sentinel**: Always use `None` for mutable defaults and initialize inside the body.

3. **Static checks**: Let the linter (B006) catch it automatically.

---

### 55. LEGB scoping, closures, and `nonlocal`

**Frequency:** High

**Question:** Explain Python's LEGB scoping rule. How do closures capture variables? What problems do `global` and `nonlocal` each solve?

**Solution:**

1. **LEGB lookup order**: Name lookup goes **Local → Enclosing (outer functions) → Global (module) → Built-in**. Note that `if`/`for` don't create scopes — only functions, classes, and modules (plus comprehension iteration variables) do.

2. **Scope is decided at compile time**: **If a name is assigned anywhere in a function body, the compiler treats it as local.** So reading it before writing it raises `UnboundLocalError`.

3. **`global` / `nonlocal`**: `global x` makes assignment target the module-level variable; `nonlocal x` makes it target the variable in the nearest enclosing function — essential for closure-based counters.

```python
def counter():
    count = 0
    def inc() -> int:
        nonlocal count      # without this line: UnboundLocalError
        count += 1
        return count
    return inc

c = counter()
c(); print(c(), c.__closure__[0].cell_contents)  # 2 2
```

4. **How closures work**: Outer variables referenced by an inner function live in **cell objects**, accessible via `__closure__`. A closure captures **the variable (cell), not the value**, which causes late binding: `[lambda: i for i in range(3)]` all return 2. Fix it with a default argument: `lambda i=i: i`.

5. **Class scope is special**: A class body is not an enclosing scope; methods can't access class variables by bare name and must use `self.x` or `Cls.x`.

**Evolution:**

1. **Python 3 added `nonlocal` (PEP 3104)**: Before that, the workaround was a mutable container (`count = [0]`).

2. **Comprehension scoping**: Python 3 gave list comprehensions their own scope so loop variables no longer leak; 3.12 (PEP 709) **inlines** comprehensions for speed while preserving scope isolation semantics.

**Follow-ups:**

1. **Cause of `UnboundLocalError`**: Why does `x = 1; def f(): print(x); x = 2` fail?
   - **A:** Scope is decided at compile time: an assignment to `x` anywhere in the function makes `x` local for the whole function, so `print(x)` reads an unbound local and raises `UnboundLocalError`; declare `global`/`nonlocal` to rebind the outer variable.

2. **Fixing late binding**: Default arguments vs `functools.partial`.
   - **A:** Closures look up variables by name at call time, so after the loop they all see the last value; `lambda i=i: i` captures the current value because defaults are evaluated at definition, while `functools.partial(f, i)` binds it as an argument at creation — clearer, and callers can't accidentally override it.

3. **Closures vs objects**: When a closure can replace a small class, and when you should use a class.
   - **A:** A closure is more concise for a single behavior with a little state (counters, callbacks, decorators); use a class (or dataclass) when several operations share state, or you need inspectability, picklability, testability, inheritance, or a `__repr__`.

**Key points:**

1. **LEGB**: Scope lookup order is L→E→G→B.

2. **Assignment makes it local**: Scope is determined at compile time by assignment statements.

3. **Use nonlocal for outer scopes**: Use `nonlocal` to modify an enclosing function's variable and `global` for module variables.

4. **Closures capture variables**: Closures capture cells, which leads to late binding.

---

### 56. `*args`/`**kwargs` and parameter kinds

**Frequency:** High

**Question:** What are `*args` and `**kwargs`? What kinds of parameters can a Python function have, and what do `/` and `*` mean in a signature?

**Solution:**

1. **Five parameter kinds**: The full signature order is **positional-only `/` → positional-or-keyword → `*args` → keyword-only → `**kwargs`**.

```python
def f(a, b, /, c, *args, d, e=5, **kwargs): ...
#     ^pos-only ^either ^extra pos  ^kw-only  ^extra kw

f(1, 2, 3, 4, d=6, z=7)   # args=(4,), kwargs={'z': 7}
```

2. **Packing and unpacking**: In a definition, `*args` collects extra positional arguments into a **tuple** and `**kwargs` collects extras into a **dict**; at a call site, `f(*seq, **mapping)` unpacks. It also works for merging literals: `[*a, *b]`, `{**d1, **d2}`.

3. **Keyword-only parameters**: Parameters after a bare `*` must be passed by keyword — great for boolean flags and other args that are easy to pass by mistake: `def connect(host, *, timeout=5, ssl=True)`.

4. **Positional-only parameters (`/`)**: Callers can't pass them by name, so library authors can rename them freely later, and the same key can appear in `**kwargs`. Built-ins (e.g. `len(obj, /)`) have always had these semantics.

5. **Decorators and forwarding**: `def wrapper(*args, **kwargs): return func(*args, **kwargs)` is the idiom for transparently forwarding arguments; `ParamSpec` preserves its type signature.

**Evolution:**

1. **Keyword-only args in 3.0 (PEP 3102)**, **generalized unpacking in 3.5 (PEP 448)**, **positional-only `/` in 3.8 (PEP 570)**.

2. **Typed kwargs**: 3.10's `ParamSpec` (PEP 612) forwards decorator signatures; 3.12's `Unpack[TypedDict]` (PEP 692) precisely annotates the keys and types of `**kwargs`.

**Follow-ups:**

1. **Use cases for `def f(*, a)` vs `def f(a, /)`**: What API-evolution concern does each protect against?
   - **A:** `def f(*, a)` forces keyword arguments, making call sites readable and letting you reorder or insert parameters later without breaking callers; `def f(a, /)` forces positional-only, so the parameter name isn't public API and can be renamed safely, and `**kwargs` can still accept a keyword of the same name.

2. **kwargs ordering**: Since 3.6, `**kwargs` preserves the keyword order from the call (PEP 468).
   - **A:** Yes, since 3.6 (PEP 468) `**kwargs` preserves the order keywords were written at the call site, relying on dict's insertion ordering, which makes things like building query strings in argument order or `OrderedDict(a=1, b=2)` reliable.

3. **How to type `**kwargs`**: The difference between `**kwargs: int` and `**kwargs: Unpack[Opts]`.
   - **A:** `**kwargs: int` means every keyword value is an `int` (kwargs is `dict[str, int]`); `**kwargs: Unpack[Opts]` (PEP 692, 3.12) with a `TypedDict` specifies each keyword's name and its own type, with `NotRequired` for optional ones — far more precise.

**Key points:**

1. **Collected types**: `*args` is a tuple, `**kwargs` is a dict.

2. **`/` and `*`**: Everything before `/` is positional-only; everything after `*` is keyword-only.

3. **API design**: Use keyword-only args for readability and positional-only args to keep the freedom to rename.

---

### 57. How slicing works

**Frequency:** Medium

**Question:** What are the semantics of Python's `s[a:b:c]` slice? Does slicing copy data? How can a custom class support slicing?

**Solution:**

1. **Basic semantics**: `s[start:stop:step]` is half-open; defaults depend on the sign of step; negative indices count from the end; **out-of-range bounds don't raise** but are clamped (`[1,2][5:]` returns `[]`). `s[::-1]` is the idiom for reversing.

2. **Slice objects**: `s[1:5:2]` actually calls `s.__getitem__(slice(1, 5, 2))`. `slice.indices(len)` normalizes it into a concrete `(start, stop, step)`.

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

3. **Copy or not**: For `list`/`str`/`tuple`, slicing produces a **new shallow-copied object** in O(k); for `memoryview` and NumPy arrays, a slice is a **view** that doesn't copy the underlying buffer. When processing large binary data, use `memoryview(buf)[a:b]` to avoid copies.

4. **Slice assignment and deletion**: `lst[1:3] = [7, 8, 9]` can change the length; assigning to an extended slice (step ≠ 1) requires equal lengths; `del lst[::2]` deletes the even-indexed items.

**Evolution:**

1. **Unified protocol in Python 3**: Python 2's `__getslice__` was removed; everything goes through `__getitem__(slice)`.

2. **Hashable slices since 3.12**: Slice objects are hashable, so they can be dict keys or used in caches.

**Follow-ups:**

1. **`a[:] = b` vs `a = b[:]`**: The former replaces contents in place (visible through other references); the latter rebinds.
   - **A:** `a[:] = b` uses slice assignment to replace a's contents in place, keeping the same `id`, so every other reference sees the change; `a = b[:]` makes a shallow copy of b and rebinds the name a to it, leaving the original list untouched.

2. **Slicing large files/byte streams**: Why slicing `bytes` in a loop causes O(n²) copying, and how `memoryview` fixes it.
   - **A:** Slicing `bytes` always copies, so `buf = buf[n:]` in a loop repeatedly copies the remainder for O(n²) total; `memoryview(buf)[n:]` creates a view sharing the underlying buffer — zero-copy, O(1) per slice.

3. **`itertools.islice`**: Lazy slicing of iterators/generators.
   - **A:** `itertools.islice(it, start, stop, step)` lazily pulls items from any iterator without needing `__getitem__` or materializing the sequence, which suits generators and infinite streams; it doesn't support negative indices and it consumes the underlying iterator.

**Key points:**

1. **Half-open and bounds-safe**: Out-of-range slices are clamped automatically.

2. **Built-in sequence slices copy**: `memoryview`/NumPy return views.

3. **Custom slicing**: Handle `slice` objects in `__getitem__` and normalize with `indices()`.

---

### 58. Comprehensions vs generator expressions

**Frequency:** High

**Question:** What's the difference between a list comprehension and a generator expression? When should you use each?

**Solution:**

1. **Syntax**: `[x*x for x in it]` builds the whole list immediately; `(x*x for x in it)` returns a **lazy generator** that yields items on demand. There are also set comprehensions `{...}` and dict comprehensions `{k: v ...}`.

2. **Memory**: A list comprehension uses O(n) memory; a generator expression uses O(1), making it suitable for large data streams or infinite sequences.

```python
import sys
lst = [i for i in range(1_000_000)]
gen = (i for i in range(1_000_000))
print(sys.getsizeof(lst), sys.getsizeof(gen))  # ~8 MB vs ~200 B
total = sum(i * i for i in range(10**7))        # parens can be omitted when it's the sole argument
```

3. **Single-use**: A generator can be iterated only once — the second pass is empty. If you need repeated access, `len()`, or indexing, use a list.

4. **Speed**: For small data where you need the full result, list comprehensions are usually faster (no per-item suspend/resume overhead). `any()`/`all()` with a generator expression **short-circuit**, avoiding computing every element.

5. **Readability**: Once a comprehension has more than two levels of nesting or complex conditions, rewrite it as a plain loop or helper function. Comprehensions shouldn't be used for side effects (`[print(x) for x in xs]` is an anti-pattern).

**Evolution:**

1. **Scope isolation in Python 3**: Comprehension loop variables no longer leak into the enclosing scope.

2. **Comprehension inlining in 3.12 (PEP 709)**: List/dict/set comprehensions no longer create a hidden function object, giving up to ~2x speedups; generator expressions still get their own frame.

3. **Walrus operator (3.8)**: `[y for x in xs if (y := f(x)) > 0]` avoids recomputation.

**Follow-ups:**

1. **Lazy-evaluation pitfalls**: In a generator expression, the first iterable of the `for` clause is evaluated immediately while the rest is deferred; combined with late binding, this can produce surprising results.
   - **A:** Only the outermost `for` iterable is evaluated when the generator expression is created; other `for` clauses, `if` conditions and names in the element expression are looked up during iteration, so rebinding them between creation and consumption changes the result.

2. **`sum([..])` vs `sum(..)`**: How they differ in memory and speed.
   - **A:** `sum(..)` with a generator needs O(1) extra memory while `sum([..])` builds the whole list in O(n), yet the list version is often slightly faster in CPython for small-to-medium data (tighter comprehension loop, no generator frame switching); prefer the generator for large or memory-sensitive data.

3. **When does a generator expression raise**: At consumption time, not creation time (except for the first iterable source).
   - **A:** Exceptions surface at consumption time because the element expression and conditions run lazily; the one exception is the outermost iterable, evaluated at creation, so `(x for x in 1)` raises `TypeError` immediately while `(1/0 for x in range(3))` raises only on `next()`.

**Key points:**

1. **Lazy vs eager**: Generator expressions are lazy and single-use; list comprehensions are eager and reusable.

2. **Choose by need**: Use generators for big data, streaming, or short-circuiting; use lists when you need repeated access.

3. **Keep it simple**: No side effects and no excessive nesting in comprehensions.

---

<!-- #endregion -->

<!-- #region Python · 2. Built-in data structures (59–64) -->

### 59. list vs tuple: internals and complexity

**Frequency:** High

**Question:** How are list and tuple implemented in CPython? What's the time complexity of common operations? When should you use a tuple?

**Solution:**

1. **list is a dynamic array**: Internally it's an array of `PyObject*` pointers with **over-allocation** (growth factor ~1.125 plus a constant), making `append` amortized O(1). Elements are stored as pointers, which is why a list can hold mixed types.

2. **Complexity**: Indexing/assignment O(1); `append`/`pop()` amortized O(1); `insert(0, x)`/`pop(0)` O(n) (everything shifts); `x in lst` O(n); `sort` is Timsort, O(n log n) (with the Powersort merge policy since 3.11), approaching O(n) on partially sorted data.

```python
from collections import deque
q = deque()          # when you need O(1) at both ends, don't use list.pop(0)
q.append(1); q.appendleft(0); q.popleft()
```

3. **tuple is a fixed-size array**: Its size is fixed at creation, so there's no over-allocation and memory is tighter; small tuples (length < 20) are recycled via free lists; constant tuples are folded into `co_consts` at compile time.

4. **When to use a tuple**: For **heterogeneous fixed records** (e.g. a coordinate `(x, y)`), as dict keys or set members (all elements must be hashable too), for multiple return values, and to signal "this data won't change".

**Evolution:**

1. **namedtuple and dataclass**: Readability improved step by step, from bare tuples to `namedtuple`/`typing.NamedTuple` to `dataclass(slots=True, frozen=True)`.

2. **Type hints**: Since 3.9 (PEP 585) you can write `list[int]` and `tuple[int, ...]` directly instead of `typing.List`.

**Follow-ups:**

1. **Why are tuples faster to create than lists**: Constant folding, free lists, and no over-allocation.
   - **A:** Constant tuple literals are folded into a single constant at compile time; CPython keeps per-length free lists for small tuples; and a tuple is fixed-size with items stored inline in a single allocation, whereas a list needs a separate, over-allocated pointer array.

2. **Complexity of `lst * n` and `lst += other`**: O(n·len) and amortized O(len(other)) respectively.
   - **A:** `lst * n` must create and copy n·len(lst) references, so it's O(n·len); `lst += other` calls `list.extend` in place and is amortized O(len(other)) thanks to over-allocation, whereas `lst = lst + other` copies everything into a new list.

3. **Is a tuple always hashable**: Only if all its elements are hashable — `([1],)` is not.
   - **A:** No: a tuple's hash is computed by combining its elements' hashes, so if any element is unhashable (like a list), `hash(([1],))` raises `TypeError` and it can't be a dict key or set member.

**Key points:**

1. **list is an over-allocated dynamic array**: O(1) at the tail, O(n) at the head.

2. **tuple is immutable and compact**: Good for fixed records and hash keys.

3. **Use deque for queues**: Pick `collections.deque` for operations at both ends.

---

### 60. dict hashing internals and ordering

**Frequency:** High

**Question:** How is a Python dict implemented under the hood? Why are dicts guaranteed to preserve insertion order since 3.7? How are hash collisions resolved?

**Solution:**

1. **Open-addressing hash table**: CPython dicts use **open addressing**, not chaining. On a collision, a pseudo-random probe sequence perturbed by `perturb` (`i = (5*i + 1 + perturb) & mask`, with perturb shifted right each step) finds the next slot, making full use of the hash's high bits.

2. **Compact layout (3.6)**: Split into two parts: a **sparse index array** (small ints, 1/2/4/8 bytes) plus a **dense entries array** (`hash, key, value` appended in insertion order). This saves 20–25% memory and **preserves insertion order for free**. Since 3.7, ordering is part of the language spec.

```text
indices: [None, 1, None, 0, None, 2, None, None]
entries: [(h_a, 'a', 1), (h_b, 'b', 2), (h_c, 'c', 3)]   # insertion order
```

3. **Resizing and deletion**: When the load factor hits about 2/3, the table grows and the index is rebuilt; deletions leave a **DUMMY tombstone** in the index to keep probe chains intact.

4. **Key requirements**: Keys must be hashable and satisfy **`a == b` ⇒ `hash(a) == hash(b)`**. Lookup compares the hash first, then identity (`is`), then `==` — which is why `float('nan')` as a key can still be found via identity.

5. **Complexity**: Average O(1) lookup/insert/delete, worst case O(n). String hashing is randomized by default (`PYTHONHASHSEED`) to defend against hash-collision DoS.

**Evolution:**

1. **Key-sharing dicts in 3.3 (PEP 412)**: Instances of the same class share a key table, significantly reducing per-object memory.

2. **3.6 compact dict → 3.7 ordering becomes spec**; 3.9 added the `|`/`|=` merge operators (PEP 584).

3. **Inline values in 3.11+**: Instance attribute values can be stored directly in the object, further reducing `__dict__` overhead.

**Follow-ups:**

1. **Do you still need `OrderedDict`**: Yes, when you need `move_to_end` or order-sensitive `==` comparison.
   - **A:** Yes: `OrderedDict` offers O(1) `move_to_end` and `popitem(last=False)` for LRU-style structures, and its `==` is order-sensitive, whereas plain dict comparison ignores order and reordering requires delete-and-reinsert.

2. **Why can't a list be a key**: A mutable object's hash would change with its contents, breaking the table's invariants.
   - **A:** A dict locates slots by hash and requires a key's hash to stay constant; a list is mutable, so if its hash tracked its contents a mutation would make lookups probe the wrong slot, hence list sets `__hash__ = None` — use a tuple instead.

3. **Mutating a dict while iterating**: Why it raises `RuntimeError: dictionary changed size during iteration`.
   - **A:** The dict iterator records the size at creation and checks it on each step, raising `RuntimeError` if it changed, because inserts/deletes can resize or reshuffle the table and continuing would skip or repeat entries; iterate over a snapshot like `list(d)` or collect keys first and modify afterward.

**Key points:**

1. **Open addressing + perturbed probing**: CPython dicts don't use chaining.

2. **Compact structure yields ordering**: Index array + entries array; ordering is a language guarantee since 3.7.

3. **Hash contract**: Equal objects must have equal hashes.

4. **Average O(1)**: Worst case O(n); string hash randomization prevents DoS.

---

### 61. set and hashable objects: `__hash__` and `__eq__`

**Frequency:** Medium

**Question:** How does a set work internally? What does a custom class need in order to go into a set or be used as a dict key?

**Solution:**

1. **set implementation**: Also an open-addressing hash table, but storing only keys; its probing combines **linear probing + perturbation** for better cache locality. Membership tests, adds, and removes are average O(1). **Sets don't guarantee order** (unlike dicts).

2. **Set operations**: `|`, `&`, `-`, `^` are union, intersection, difference, and symmetric difference; `issubset`/`<=` test containment. Using a set for dedup and membership checks is orders of magnitude faster than a list's O(n); for order-preserving dedup use `list(dict.fromkeys(xs))`.

3. **Hashability contract**: An object needs a `__hash__` that is stable for its lifetime and consistent with `__eq__`. **Defining only `__eq__` implicitly sets `__hash__` to `None`**, making instances unhashable.

```python
from dataclasses import dataclass

@dataclass(frozen=True)        # frozen + eq auto-generates __hash__
class Point:
    x: int
    y: int

pts = {Point(1, 2), Point(1, 2)}
print(len(pts))  # 1
```

4. **Hand-written version**: `def __hash__(self): return hash((self.x, self.y))` — the fields used in the hash must be a subset of those used in `__eq__`, and must be immutable.

5. **frozenset**: An immutable, hashable set that can be a dict key or nested inside another set.

**Evolution:**

1. **dataclass (3.7) simplifies the contract**: `eq=True, frozen=True` auto-generates a consistent `__hash__`; `unsafe_hash=True` is for special cases.

2. **Type system support**: `collections.abc.Hashable` and `AbstractSet` in `typing` make read-only set interfaces expressible.

**Follow-ups:**

1. **What happens if you mutate an object after putting it in a set**: Its hash changes and the object gets "lost" — you can neither find nor remove it.
   - **A:** The set placed the object according to its hash at insertion time; after mutation the hash differs, so lookups probe the wrong slot, `in` returns False and `remove` raises `KeyError` while the object still occupies its old slot — fields used in `__hash__` must be immutable (e.g. a `frozen=True` dataclass).

2. **Putting `1`, `1.0`, and `True` in the same set**: You get a single element, because they're equal and hash the same.
   - **A:** You get `{1}` with a single element: `1 == 1.0 == True` and `hash(1) == hash(1.0) == hash(True) == 1`, so the set treats them as the same element and keeps the first one inserted.

3. **Why are sets unordered while dicts are ordered**: Sets didn't adopt the compact entries-array design, prioritizing lookup performance.
   - **A:** Dicts became insertion-ordered via the 3.6 sparse-index-plus-compact-entries design, but sets, used mainly for membership tests and set algebra, kept the plain table for cache-friendly probing and faster union/intersection/difference, so their iteration order depends on hashes and slots and must not be relied on.

**Key points:**

1. **Use sets for membership tests**: Average O(1).

2. **`__eq__` and `__hash__` go together**: Overriding only `__eq__` makes the object unhashable.

3. **Hashed fields must be immutable**: State that feeds the hash must not change during the object's lifetime.

---

### 62. Common types in the collections module

**Frequency:** High

**Question:** Walk through the commonly used data structures in the `collections` module and the scenarios each is suited for.

**Solution:**

1. **`defaultdict`**: Calls a factory to create missing keys on access — great for grouping and building graphs: `graph = defaultdict(list)`. Note that only `d[k]` triggers it; `d.get(k)` does not.

2. **`Counter`**: A counter supporting `most_common(n)`, addition/subtraction, and `total()` (3.10).

```python
from collections import Counter, defaultdict, deque

words = "a b a c b a".split()
print(Counter(words).most_common(2))   # [('a', 3), ('b', 2)]

groups: defaultdict[int, list[str]] = defaultdict(list)
for w in ["hi", "yo", "hey"]:
    groups[len(w)].append(w)

window = deque(maxlen=3)               # fixed window, oldest items dropped automatically
for i in range(5): window.append(i)
print(window)                          # deque([2, 3, 4], maxlen=3)
```

3. **`deque`**: A double-ended queue built on a linked list of blocks; O(1) at both ends, supports `maxlen` and `rotate`, but random access to the middle is O(n). It's the standard choice for BFS and sliding windows.

4. **`namedtuple`**: A lightweight immutable record with fields accessible by name and the same memory footprint as a tuple; `_replace` and `_asdict` are handy.

5. **`OrderedDict` and `ChainMap`**: `OrderedDict.move_to_end` + `popitem(last=False)` implements an LRU; `ChainMap` chains multiple mappings into a single logical view, ideal for layered config (CLI > env vars > defaults).

**Evolution:**

1. **ABCs moved**: ABCs like `collections.Mapping` moved to `collections.abc` in 3.3, and the old aliases were removed in 3.10.

2. **Typed alternatives**: `typing.NamedTuple` (class syntax + annotations) and dataclasses are gradually replacing `namedtuple`; since 3.9 `defaultdict[int, list[str]]` works directly as a generic annotation.

**Follow-ups:**

1. **Hand-rolling an LRU with OrderedDict**: `move_to_end` on `get`, `popitem(last=False)` when over capacity.
   - **A:** Subclass or wrap `OrderedDict`: on a `get` hit call `move_to_end(key)` to mark it most recent, on `put` store and `move_to_end`, and when over capacity `popitem(last=False)` evicts the least recently used; all are O(1) because OrderedDict maintains order with a doubly linked list.

2. **Is deque thread-safe**: `append`/`popleft` are atomic in CPython, but multi-step combinations still need a lock; for producer-consumer use `queue.Queue`.
   - **A:** Individual `append`/`popleft` calls are atomic in CPython and safe across threads, but compound steps like check-length-then-pop race; for producer-consumer use `queue.Queue`, which provides locking, blocking `get`/`put`, `maxsize` backpressure, and `task_done`/`join`.

3. **Negative counts in Counter**: `c1 - c2` drops non-positive counts, while `subtract()` keeps them.
   - **A:** `c1 - c2`, like the other multiset operators `+`, `&`, `|`, drops keys whose resulting count is ≤ 0, while `c1.subtract(c2)` subtracts in place and keeps zero and negative counts — useful for balances or deltas.

**Key points:**

1. **defaultdict for grouping**, **Counter for counting**.

2. **deque for queues/windows**: O(1) at both ends, with optional `maxlen`.

3. **ChainMap for layered config**, **OrderedDict for LRU** (or just `functools.lru_cache`).

---

### 63. heapq heaps and Top-K

**Frequency:** Medium

**Question:** How do you use Python's `heapq`? How would you implement a max-heap, Top-K, and a priority task queue?

**Solution:**

1. **Min-heap**: `heapq` maintains the **binary min-heap** invariant (`a[k] <= a[2k+1]`, `a[2k+2]`) on a plain list. `heappush`/`heappop` are O(log n), `heapify` is O(n), and `a[0]` is the minimum.

2. **Max-heap**: The traditional approach is to store negated values, `heappush(h, -x)`; for objects, wrap them as `(-priority, ...)`.

3. **Top-K**: `heapq.nlargest(k, it, key=...)` maintains a heap of size k internally, O(n log k); when k is close to n, plain `sorted` is faster, and for k=1 use `max`.

```python
import heapq, itertools
from dataclasses import dataclass, field

@dataclass(order=True)
class Task:
    priority: int
    seq: int                                   # tie-breaker: guarantees FIFO and never compares payload
    payload: object = field(compare=False)

counter = itertools.count()
pq: list[Task] = []
heapq.heappush(pq, Task(2, next(counter), "write"))
heapq.heappush(pq, Task(1, next(counter), "read"))
print(heapq.heappop(pq).payload)               # read
```

4. **Ties**: When priorities are equal, tuple comparison moves on to the next element, and if the payload isn't comparable you get a `TypeError` — hence the monotonically increasing sequence number.

5. **Merging sorted streams**: `heapq.merge(*iterables)` lazily merges multiple sorted sequences, useful for external sorting and multi-way log merging.

**Evolution:**

1. **Public max-heap API in 3.14**: New functions such as `heapify_max`, `heappush_max`, and `heappop_max` remove the need for the negation trick.

2. **Concurrency**: Use `queue.PriorityQueue` across threads and `asyncio.PriorityQueue` in asyncio; both are built on heapq.

**Follow-ups:**

1. **Why is heapify O(n)**: It sifts down bottom-up, and most nodes have very small height.
   - **A:** heapify sifts down from the last internal node backward, and each node's cost is proportional to its height; about half the nodes are leaves (height 0) and there are ~n/2^(h+1) nodes of height h, so Σ h·n/2^(h+1) converges to O(n), versus O(n log n) for repeated pushes.

2. **Supporting deletion / priority updates**: Lazy deletion (mark entries invalid and skip them on pop).
   - **A:** heapq has no delete-by-value or decrease-key (that needs an O(n) search), so use lazy deletion: keep a dict of each task's live entry, mark the old entry REMOVED and push a new one on update, and skip dead entries on pop; it stays amortized O(log n) at the cost of some garbage in the heap.

3. **Median of a data stream**: Maintain one max-heap plus one min-heap.
   - **A:** Keep the smaller half in a max-heap (negated values in heapq) and the larger half in a min-heap, rebalancing after each insert so their sizes differ by at most 1; the median is the max-heap top or the average of both tops — O(log n) insert, O(1) query.

**Key points:**

1. **heapq is a min-heap**: List-based, push/pop O(log n).

2. **Top-K with nlargest/nsmallest**: O(n log k).

3. **Add a sequence number for ties**: Avoids comparing non-comparable payloads and keeps ordering stable.

---

### 64. bisect: binary search and sorted sequences

**Frequency:** Low

**Question:** What does the `bisect` module provide? How do you use it to maintain a sorted list or do range mapping?

**Solution:**

1. **Core functions**: `bisect_left(a, x)` returns the leftmost insertion point for x (index of the first element `>= x`); `bisect_right` (aka `bisect`) returns the index of the first element `> x`. Lookup is O(log n).

2. **Sorted insertion**: `insort(a, x)` finds the position by binary search in O(log n), but inserting into a list shifts elements, so **the whole operation is O(n)**. For large-scale workloads with frequent inserts, use `sortedcontainers.SortedList` (third-party, roughly O(log n)).

3. **Range mapping**: Classic uses are score → grade and timestamp → shard.

```python
from bisect import bisect_right, bisect_left

def grade(score: int, cuts=(60, 70, 80, 90), letters="FDCBA") -> str:
    return letters[bisect_right(cuts, score)]

print([grade(s) for s in (33, 70, 89, 95)])  # ['F', 'C', 'B', 'A']

def contains(a: list[int], x: int) -> bool:
    i = bisect_left(a, x)
    return i < len(a) and a[i] == x
```

4. **The key parameter**: Since 3.10 the `bisect` functions accept `key=`, so you can binary-search a list of objects by field without maintaining a parallel key list. Note that `key` applies only to list elements — you must convert the search value x into a key yourself.

**Evolution:**

1. **`key` parameter added in 3.10**: Previously you had to maintain a separate key list or a wrapper class.

2. **Ecosystem**: For sorted collections with frequent inserts and deletes, the community-standard solution is the pure-Python `sortedcontainers`, which often outperforms C-extension balanced trees.

**Follow-ups:**

1. **`bisect_left` vs `bisect_right`**: Where each lands when there are duplicates.
   - **A:** With duplicates of x, `bisect_left` returns the index of the first x (inserting before them) and `bisect_right` the index just past the last x; their difference is the count of x, and `bisect_left` is the usual choice for existence checks or lower bounds.

2. **Longest increasing subsequence with bisect**: The O(n log n) patience-sorting solution.
   - **A:** Maintain `tails`, where `tails[k]` is the smallest tail of any increasing subsequence of length k+1; for each number, `bisect_left` into `tails` and replace that position or append, and `len(tails)` is the LIS length — since `tails` stays sorted, it's O(n log n) overall (use `bisect_right` for non-decreasing).

3. **Why is insort O(n)**: Search is fast, but insertion has to shift elements.
   - **A:** `insort` finds the position in O(log n) via binary search, but inserting into a Python list must shift all later elements, which is O(n); for frequent inserts use `sortedcontainers.SortedList` or a heap.

**Key points:**

1. **Binary search is O(log n)**: Requires the sequence to be sorted.

2. **insort is O(n) overall**: Switch to SortedList for heavy dynamic insertion.

3. **Range lookup tables**: bisect is a concise way to map thresholds.

---

<!-- #endregion -->

<!-- #region Python · 3. Functional and advanced features (65–72) -->

### 65. How decorators work

**Frequency:** High

**Question:** What is a decorator, fundamentally? What does the `@decorator` syntax desugar to? Write a timing decorator by hand.

**Solution:**

1. **It's a higher-order function**: A decorator is a function that takes a callable and returns a (usually new) callable. `@deco` above `def f` is equivalent to `f = deco(f)`, and it **runs once at function definition time (i.e. at module import)**.

2. **Built on closures**: The inner `wrapper` holds the original function via a closure and inserts logic before and after the call — logging, timing, auth, retries, caching.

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

3. **Stacking order**: `@a @b def f` is equivalent to `f = a(b(f))` — **applied bottom-up, executed outside-in**.

4. **Class decorators and decorating classes**: A class implementing `__call__` can serve as a decorator (useful when you need state); decorators can also be applied to classes (e.g. `@dataclass`), taking a class and returning a class.

5. **Common built-in decorators**: `@property`, `@staticmethod`, `@classmethod`, `@functools.cache`, `@contextlib.contextmanager`.

**Evolution:**

1. **Function decorators in 2.4 (PEP 318)**, **class decorators in 3.0 (PEP 3129)**, **relaxed grammar in 3.9 (PEP 614)** allowing arbitrary expressions like `@buttons[0].clicked`.

2. **Type fidelity**: 3.10's `ParamSpec` plus 3.12's generic syntax `def timed[**P, R]` let decorated functions keep their original signature in IDEs and mypy.

**Follow-ups:**

1. **When do decorators run**: The side effects of running at import time (e.g. registering routes), and why Flask's `@app.route` relies on this.
   - **A:** A decorator runs when the `def` statement executes — usually at module import — not when the function is called; Flask's `@app.route` relies on this to register views in the URL map at import, so the view module must be imported for routes to exist, and any decorator side effects fire at import time.

2. **Decorating async functions**: `wrapper` must also be `async def` and `await func(...)`; otherwise it returns a coroutine object.
   - **A:** When wrapping an `async def` function the wrapper must also be `async def` and `await func(*args, **kwargs)`; a sync wrapper only gets an unstarted coroutine, so timing, retries or try/except never cover the real execution — use `inspect.iscoroutinefunction` to handle both cases.

3. **Decorating methods**: How `self` gets passed through correctly via `*args`.
   - **A:** Functions are descriptors and the returned wrapper is a plain function too, so it gets bound on instance access: `obj.method(x)` calls `wrapper(obj, x)` and `self` flows through as `args[0]` in `*args`; if the decorator is a class instance without `__get__`, `self` isn't bound and you must implement `__get__`.

**Key points:**

1. **Syntactic sugar**: `@deco` is equivalent to `f = deco(f)` and runs at import time.

2. **Closure-based**: The wrapper closure holds the original function.

3. **Order**: Applied bottom-up, called outside-in.

4. **Preserve metadata**: Always use `functools.wraps`.

---

### 66. Parameterized decorators and `functools.wraps`

**Frequency:** High

**Question:** How do you write a decorator that takes arguments (e.g. `@retry(times=3)`)? What problem does `functools.wraps` solve?

**Solution:**

1. **Three layers**: A parameterized decorator is a **factory that returns a decorator**: `@retry(times=3)` first calls `retry(times=3)` to get the real decorator, which is then applied to the function. In other words, `f = retry(times=3)(f)`.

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
                    time.sleep(delay * 2 ** (attempt - 1))   # exponential backoff
        return wrapper
    return decorator

@retry(times=5, exc=ConnectionError)
def fetch() -> str: ...
```

2. **What `wraps` does**: Without `wraps`, the decorated function's `__name__`, `__doc__`, `__qualname__`, and `__module__` all become the wrapper's, breaking debugging, logging, doc generation, and pytest discovery. `wraps` copies these attributes, merges `__dict__`, and sets **`__wrapped__`** to point at the original function.

3. **Why `__wrapped__` matters**: `inspect.signature` follows `__wrapped__` to get the real signature (frameworks like FastAPI depend on this for parameter parsing); in tests you can bypass the decorator via `f.__wrapped__`.

4. **Supporting both `@deco` and `@deco(...)`**: Use `def deco(func=None, *, opt=1)` and return `functools.partial(deco, opt=opt)` when `func is None`.

**Evolution:**

1. **`wraps` improvements**: Since 3.2 it sets `__wrapped__` automatically; since 3.12 it also copies `__type_params__`.

2. **Third-party options**: The `wrapt` library provides "universal decorators" that preserve signatures and handle descriptors correctly — more reliable when you need to decorate functions, methods, and classmethods alike.

**Follow-ups:**

1. **Retry decorator pitfalls**: Which exceptions shouldn't be retried (4xx, non-idempotent operations), and how to add jitter.
   - **A:** Retry only transient failures (timeouts, connection errors, 5xx, 429), never 4xx client errors, business exceptions, or non-idempotent operations without an idempotency key, or you risk double charges; back off exponentially with random jitter (e.g. full jitter `random.uniform(0, base * 2**n)`) so clients don't retry in lockstep, and cap attempts and total time.

2. **Stateful decorators**: Using a class decorator to keep state such as call counts.
   - **A:** Write a class that stores the function and state in `__init__(self, func)` (e.g. `self.calls = 0`), updates the state in `__call__` before calling the function, and uses `functools.update_wrapper(self, func)` to copy metadata; to decorate methods, also implement `__get__` returning a bound version (e.g. `functools.partial(self, obj)`).

3. **Why both forms work for lru_cache**: How `@lru_cache(maxsize=128)` and bare `@lru_cache` are both supported.
   - **A:** `lru_cache` inspects its first argument: if it's callable (bare `@lru_cache` receives the function directly) it wraps it immediately with the default `maxsize=128`; if it's an int or None (`@lru_cache(maxsize=...)`) it returns the real decorator — this type check is the common trick for supporting both forms.

**Key points:**

1. **Three levels of nesting**: Factory → decorator → wrapper.

2. **Always use wraps**: Preserves name and docs and sets `__wrapped__`.

3. **Traceable signatures**: `inspect.signature` relies on `__wrapped__` to recover the original signature.

---

### 67. The iterator protocol and iterables

**Frequency:** High

**Question:** What's the difference between an Iterable and an Iterator? How does a `for` loop work under the hood?

**Solution:**

1. **Protocol definitions**: An **iterable** implements `__iter__()`, which returns an iterator; an **iterator** implements `__next__()` (raising `StopIteration` when exhausted), and its `__iter__()` returns itself.

2. **What `for` expands to**: `for x in obj` is equivalent to `it = iter(obj)`, then looping `x = next(it)` until `StopIteration` is caught.

```python
class Countdown:                       # iterable: each iter() returns a fresh iterator
    def __init__(self, n: int) -> None:
        self.n = n
    def __iter__(self):
        return CountdownIter(self.n)

class CountdownIter:                   # iterator: stateful, single-use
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
print(list(c), list(c))   # [3, 2, 1] [3, 2, 1], can be iterated repeatedly
```

3. **Why separate them**: A container (list) can be iterated many times, even concurrently, each time getting an independent iterator; an iterator (file object, generator) is single-use, and a second pass is empty.

4. **Fallback protocol**: A class that only implements `__getitem__` (starting at 0 and ending with `IndexError`) can still be iterated by `iter()`; `iter(callable, sentinel)` turns repeated function calls into an iterator, e.g. reading a file in chunks with `iter(lambda: f.read(4096), b"")`.

5. **itertools**: `chain`, `islice`, `groupby`, `tee`, `pairwise` (3.10), and `batched` (3.12) compose into lazy data pipelines.

**Evolution:**

1. **Python 3 goes lazy across the board**: `range`, `map`, `filter`, and `zip` return lazy objects, and `dict.items()` returns a view.

2. **PEP 479 (enforced in 3.7)**: A `StopIteration` leaking out of a generator is converted into `RuntimeError`, preventing silently truncated iteration.

**Follow-ups:**

1. **Limits of `isinstance(x, Iterable)`**: It returns False for classes that only implement `__getitem__`; the most reliable check is whether `iter(x)` raises `TypeError`.
   - **A:** `isinstance(x, Iterable)` only checks for `__iter__` via `__subclasshook__`, while `iter()` also accepts the legacy sequence protocol — a class with just `__getitem__` (indexed from 0 until `IndexError`) is iterable; so the reliable test is `try: iter(x)` and catching `TypeError`.

2. **Why do iterators also implement `__iter__`**: So the iterator itself can be used in a `for` loop.
   - **A:** The protocol requires `__iter__` to return self so an iterator is itself an iterable and works in `for`, `list()`, `zip` and anything else that calls `iter()` first; this is also why `iter(it) is it` and why an iterator can be traversed only once.

3. **The pitfall of iterating an argument twice inside a function**: When a generator is passed in, the second pass is empty — how to defend against it.
   - **A:** The first pass exhausts the generator and the second silently yields nothing, producing wrong results without an error; defend by materializing with `list(arg)` up front, raising `TypeError` when `iter(arg) is arg`, requiring a `Collection` in the type hint, or accepting a container that returns a fresh iterator each time.

**Key points:**

1. **Iterables produce iterators; iterators produce items**: Iterators are stateful and single-use.

2. **The for loop**: Equals `iter()` + repeated `next()` + catching `StopIteration`.

3. **Lazy pipelines**: Use itertools to build memory-friendly processing chains.

---

### 68. Generators and `yield from`

**Frequency:** High

**Question:** How do generators work? What's the difference between `yield` and `yield from`? What are a generator's `send`/`throw`/`close` for?

**Solution:**

1. **Generator functions**: Calling a function that contains `yield` doesn't run its body; it returns a **generator object**. Each `next()` runs to the next `yield`, then **suspends and saves the frame state** (locals, instruction pointer), resuming from there next time. When the function does `return v`, it raises `StopIteration(v)`.

2. **Two-way communication**: `gen.send(v)` resumes the generator and makes the current `yield` expression evaluate to v (the first call must be `send(None)` or `next()` to prime it); `throw(exc)` raises an exception at the suspension point; `close()` throws in `GeneratorExit` so `finally` cleanup runs.

3. **`yield from`**: **Delegates** iteration to a subgenerator: it not only forwards yielded values one by one but also transparently passes through `send`/`throw`/`close`, and the subgenerator's `return` value becomes the value of the `yield from` expression.

```python
def averager():
    total, n = 0.0, 0
    while (x := (yield)) is not None:
        total += x; n += 1
    return total / n

def delegator(results: list[float]):
    results.append((yield from averager()))   # receives the subgenerator's return value

res: list[float] = []
g = delegator(res); next(g)
for v in (10, 20, 30): g.send(v)
try: g.send(None)
except StopIteration: pass
print(res)   # [20.0]
```

4. **Typical uses**: Lazily reading large files (`yield` line by line), streaming pipelines, recursive tree traversal (`yield from self.left`), infinite sequences.

**Evolution:**

1. **Generators in 2.2 → `send`/coroutines in 2.5 (PEP 342) → `yield from` in 3.3 (PEP 380)**.

2. **The precursor to asyncio**: asyncio in 3.4 implemented coroutines with `@asyncio.coroutine` + `yield from`; 3.5 introduced native `async/await` (PEP 492), and the generator-based coroutine decorator was removed in 3.11.

3. **Async generators (3.6)**: Using `yield` inside `async def`, consumed with `async for`.

**Follow-ups:**

1. **When does a generator's finally run**: When it's exhausted, `close()`d, or garbage-collected.
   - **A:** `finally` runs when the generator is exhausted, when `close()` is called (raising `GeneratorExit` at the suspension point), or when it's garbage-collected (finalization calls `close()`); if it's held indefinitely or sits in a cycle the timing is nondeterministic, so use `contextlib.closing` or `with` for deterministic cleanup.

2. **Memory: generator vs list**: How you'd implement reading a 10 GB log.
   - **A:** Read lazily line by line with a generator — `with open(p) as f: for line in f: yield parse(line)` — and chain generator stages to filter and aggregate, keeping memory constant at about one line; `f.readlines()` or a list comprehension would load all 10 GB into memory.

3. **`yield from` vs `for x in sub: yield x`**: The latter can't forward send/throw and can't get the return value.
   - **A:** `yield from` sets up a two-way channel: it transparently forwards the caller's `send()`, `throw()` and `close()` to the subgenerator and evaluates to the subgenerator's `return` value; a manual `for` loop only passes values outward, dropping sent values, not propagating thrown exceptions, and losing the return value.

**Key points:**

1. **Suspend and resume**: Generators save frame state to enable lazy evaluation.

2. **Two-way coroutines**: `send`/`throw`/`close` make generators a prototype of coroutines.

3. **yield from is delegation**: Forwards transparently and captures the subgenerator's return value.

4. **Ancestor of async/await**: Native coroutines have replaced generator-based ones.

---

### 69. Context managers and `with`

**Frequency:** High

**Question:** What protocol backs the `with` statement? How do you implement a context manager? What tools does `contextlib` provide?

**Solution:**

1. **The protocol**: An object implements `__enter__()` (its return value is bound to the `as` target) and `__exit__(exc_type, exc, tb)`. `__exit__` runs whether or not the block raises; **if `__exit__` returns a truthy value, the exception is swallowed**.

2. **Class-based implementation**: Suited to stateful or reusable resources.

```python
import time
from contextlib import contextmanager

class Timer:
    def __enter__(self):
        self.t0 = time.perf_counter(); return self
    def __exit__(self, exc_type, exc, tb) -> bool:
        self.elapsed = time.perf_counter() - self.t0
        return False                  # don't swallow exceptions

@contextmanager
def transaction(conn):
    try:
        yield conn
        conn.commit()
    except Exception:
        conn.rollback()
        raise                          # must re-raise, otherwise the exception is swallowed
```

3. **`@contextmanager`**: Generator style — code before `yield` is enter, code after is exit; **the `yield` must be wrapped in `try/finally` or `try/except`** for cleanup to run on exceptions.

4. **Other contextlib tools**: `suppress(FileNotFoundError)` ignores specific exceptions; `ExitStack` dynamically manages a variable number of resources; `closing()` adapts objects that only have `close()`; `nullcontext()` is a placeholder; `chdir()` (3.11).

5. **Async versions**: `__aenter__`/`__aexit__` + `async with`, or `@asynccontextmanager` and `AsyncExitStack`.

**Evolution:**

1. **`with` introduced in 2.5 (PEP 343)**; 2.7/3.1 allowed multiple managers on one line.

2. **Parenthesized multi-line syntax in 3.10**: `with (open(a) as f, open(b) as g):` is officially supported.

3. **`contextlib.chdir` in 3.11**; objects produced by `@contextmanager` are also `ContextDecorator`s and can double as decorators.

**Follow-ups:**

1. **The risk of `__exit__` returning True**: Accidentally swallowing exceptions, leading to silent failures.
   - **A:** A truthy return from `__exit__` tells the interpreter the exception was handled, so it's swallowed and the caller believes the block succeeded, causing silent failures and inconsistent data; return None/False by default and True only after explicitly checking for an expected exception type (as `contextlib.suppress` does).

2. **What happens without try/finally in `@contextmanager`**: Cleanup code doesn't run on exceptions.
   - **A:** `@contextmanager` re-raises an exception from the `with` body at the `yield`, so without try/finally it propagates straight out and the cleanup code after `yield` never runs, leaking the resource; write `try: yield res` with `finally: cleanup()`.

3. **ExitStack use case**: Opening N files at once — how to guarantee the already-opened ones get closed if some fail.
   - **A:** Use `with ExitStack() as stack: files = [stack.enter_context(open(p)) for p in paths]`: each successful open registers its exit callback, so if a later `open` fails the stack closes the already-opened files in LIFO order on exit; `pop_all()` can transfer ownership out if needed.

**Key points:**

1. **Protocol**: `__enter__`/`__exit__`, with cleanup even on exceptions.

2. **Truthy return swallows exceptions**: Return False/None by default.

3. **Generator style**: Wrap the `yield` in `@contextmanager` with try/finally.

4. **Dynamic resources**: Use `ExitStack` for a variable number of resources.

---

### 70. functools: caching, partial, and singledispatch

**Frequency:** Medium

**Question:** Which `functools` tools do you use most? How does `lru_cache` work, and what should you watch out for?

**Solution:**

1. **`lru_cache` / `cache`**: Argument-based memoization. Internally it's a **dict + doubly linked list**: hits are O(1), and the least recently used entry is evicted beyond `maxsize`; `cache` (3.9) is equivalent to `lru_cache(maxsize=None)` — no eviction, so faster. It exposes `cache_info()` and `cache_clear()`.

2. **Caveats**: Arguments must be **hashable**; returning a mutable object lets callers mutate it and pollute the cache; **decorating an instance method holds a reference to `self`, causing memory leaks** — use `cached_property` or wrap per instance in `__init__`; `f(1)` and `f(x=1)` are treated as different keys.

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

3. **`partial`**: Freezes some arguments to produce a new callable; common for callbacks and `map`.

4. **`singledispatch`**: Function overloading based on the **type of the first argument**; the method version is `singledispatchmethod`.

5. **Others**: `reduce`, `total_ordering` (define `__eq__` plus one comparison and the rest are generated), `cached_property` (computed on first access and written into the instance `__dict__`), `cmp_to_key`.

**Evolution:**

1. **`lru_cache` in 3.2 → `cached_property` and `singledispatchmethod` in 3.8 → `cache` in 3.9**.

2. **3.12 removed `cached_property`'s internal lock**: The lock was class-wide and caused heavy contention across threads; without it, values may be computed more than once under multithreading.

**Follow-ups:**

1. **Is lru_cache thread-safe**: The cache structure itself is thread-safe, but the same key may be computed concurrently more than once.
   - **A:** `lru_cache`'s internal structure is protected by a lock (or the GIL), so concurrent calls won't corrupt it, but no lock is held while computing, so threads that miss the same key simultaneously each run the function (a cache stampede); for expensive or side-effecting work, deduplicate with per-key locks or futures.

2. **Can you use lru_cache on async functions**: It caches the coroutine object, so a second await fails; use a dedicated library (e.g. `async-lru`).
   - **A:** On an `async def` function `lru_cache` caches the returned coroutine object, which can be awaited only once, so awaiting a cache hit raises `RuntimeError: cannot reuse already awaited coroutine`; use a library like `async-lru` that caches results, or cache an `asyncio.Task` yourself.

3. **Adding a TTL to a cache**: Third-party options such as `cachetools.TTLCache`.
   - **A:** The stdlib `lru_cache` has no expiry, so use `cachetools.TTLCache` with the `cachetools.cached` decorator for time-based expiry plus a size cap; alternatively pass a time bucket as an extra argument to `lru_cache` (e.g. `ttl_hash=time.time()//600`) or rely on an external cache's TTL such as Redis.

**Key points:**

1. **Memoization**: `cache`/`lru_cache` require hashable arguments.

2. **Avoid leaks when caching methods**: Use `cached_property` or per-instance caches for instance methods.

3. **Each has its job**: partial freezes arguments; singledispatch dispatches on type.

---

### 71. lambda, higher-order functions, and closure late binding

**Frequency:** Medium

**Question:** What are the limitations of lambda? How do you choose between `map`/`filter` and comprehensions? Why do lambdas created in a loop all return the same value?

**Solution:**

1. **lambda limitations**: It can contain only a **single expression** — no statements (assignment, `try`, `return`); its `__name__` is always `<lambda>`, which hurts debugging and reading tracebacks. PEP 8 discourages assignments like `f = lambda x: ...`; use `def` instead.

2. **Legitimate uses**: As a short `key=` argument: `sorted(users, key=lambda u: (u.age, u.name))`; though `operator.attrgetter("age", "name")` / `itemgetter` are faster and picklable.

3. **map/filter vs comprehensions**: When a function already exists, `map(str, xs)` is concise and efficient; when you'd need a lambda, a comprehension reads better: `[x * 2 for x in xs if x > 0]` beats `map(lambda...)` wrapped around `filter(lambda...)`.

4. **The late-binding trap**: Closures capture variables, not values, so after the loop the variable holds its final value.

```python
fs = [lambda: i for i in range(3)]
print([f() for f in fs])          # [2, 2, 2]

fs = [lambda i=i: i for i in range(3)]          # default args are evaluated at definition time
print([f() for f in fs])          # [0, 1, 2]

from functools import partial
fs = [partial(lambda i: i, i) for i in range(3)]  # or use partial
```

5. **pickle limitation**: Lambdas can't be pickled, so they can't be passed directly to `multiprocessing.Pool.map`; you need a module-level function.

**Evolution:**

1. **reduce demoted**: Python 3 moved `reduce` into `functools`, reflecting the community's preference for explicit loops and comprehensions.

2. **Lazy `map`/`filter`**: In Python 3 they return iterators rather than lists; wrap in `list()` to evaluate eagerly.

**Follow-ups:**

1. **Binding callbacks**: The late-binding bug when binding callbacks in a loop in a GUI, and how to fix it.
   - **A:** With `Button(command=lambda: handle(i))` in a loop, every lambda looks up i when clicked and sees the final loop value; fix it by capturing at definition time with a default argument, `lambda i=i: handle(i)`, or with `functools.partial(handle, i)`.

2. **The `operator` module**: Advantages of `itemgetter`, `attrgetter`, and `methodcaller` over lambdas.
   - **A:** `itemgetter`/`attrgetter`/`methodcaller` are implemented in C, so as `sort`/`max` keys they're faster than equivalent lambdas; they support multiple fields (`itemgetter(1, 0)` returns a tuple) and dotted paths (`attrgetter('a.b')`), are picklable, have a readable `repr`, and have no late-binding issues.

3. **Why can't lambdas be pickled**: pickle references functions by "module + qualified name", and a lambda has no addressable name.
   - **A:** pickle stores a function only as its `__module__` and `__qualname__` and re-imports it on load; every lambda is named `<lambda>`, so it can't be found by name and raises `PicklingError` — which is why `multiprocessing` can't send lambdas (use a module-level function or `cloudpickle`).

**Key points:**

1. **lambda is a single expression**: Use `def` for anything complex.

2. **Comprehensions over map+lambda**: Readability first.

3. **Late binding**: Pin the current value with a default argument or `partial`.

---

### 72. Structural pattern matching with `match`

**Frequency:** Medium

**Question:** How does Python 3.10's `match` statement differ from switch in other languages? What are the common patterns and pitfalls?

**Solution:**

1. **More than a switch**: `match` is **structural pattern matching** — it can destructure data by value, type, sequence shape, mapping keys, and class attributes, **binding variables** as it matches.

```python
from dataclasses import dataclass

@dataclass
class Point:
    x: int
    y: int

def describe(cmd) -> str:
    match cmd:
        case {"action": "move", "to": [x, y]}:      # mapping + sequence pattern
            return f"move to {x},{y}"
        case Point(x=0, y=0):                       # class pattern
            return "origin"
        case Point(x=x, y=y) if x == y:             # guard
            return "diagonal"
        case [first, *rest]:                        # sequence destructuring
            return f"head={first}, tail={len(rest)}"
        case str() | bytes():                       # OR pattern
            return "text"
        case _:
            return "unknown"
```

2. **The biggest trap: a bare name is a capture**: `case RED:` binds any value to a variable named `RED` (and always matches) rather than comparing against a constant. Constants must use a **dotted name**: `case Color.RED:`.

3. **Sequence patterns don't match str**: `case [a, b]` won't match the string `"ab"`, avoiding accidental string splitting; mapping patterns only require the listed keys to exist — extra keys are ignored.

4. **Positional class patterns**: `Point(0, 0)` relies on `__match_args__`, which dataclasses and namedtuples generate automatically.

5. **Where it fits**: Parsing ASTs/commands/JSON messages, handling event protocols, replacing long `isinstance` chains. For simple value dispatch, a dict mapping is usually more concise.

**Evolution:**

1. **Introduced in 3.10 (PEP 634/635/636)**: `match`/`case` are **soft keywords**, so old code using them as variable names keeps working.

2. **Type checker support**: mypy/pyright can check `match` for exhaustiveness, and with `assert_never` (3.11) they flag missing cases when an enum or union gains a member.

**Follow-ups:**

1. **Why does `case x:` swallow every value**: Capture patterns vs the wildcard.
   - **A:** A bare name in `case x:` is a capture pattern that always matches and binds the value to x, so later cases are unreachable (the compiler raises `SyntaxError: name capture 'x' makes remaining patterns unreachable`); `case _:` is a non-binding wildcard, and to compare against a constant you need a dotted name (`case Color.RED:`) or a literal.

2. **match performance**: It's essentially a chain of conditions tried in order, not a jump table.
   - **A:** `match` compiles to sequential type checks, length checks and comparisons tried case by case, equivalent to an if/elif chain whose cost grows linearly with the number of cases — no jump table; its value is readable destructuring, and hot-path dispatch over many constants should still use a dict lookup.

3. **Making a custom class support positional patterns**: Define `__match_args__`.
   - **A:** In a class pattern `case Point(x, y)`, positional sub-patterns are mapped to attribute names via `Point.__match_args__ = ('x', 'y')` and matched with `getattr`; dataclasses and namedtuples generate `__match_args__` automatically, and without it only the keyword form `Point(x=0)` works.

**Key points:**

1. **Structural destructuring**: Match by shape and bind variables, not just compare values.

2. **Use dotted names for constants**: A bare name is a capture pattern.

3. **Pair with type checking**: Use `assert_never` for exhaustiveness checks.

---

<!-- #endregion -->

<!-- #region Python · 4. OOP and the type system (73–82) -->

### 73. Magic (dunder) methods

**Frequency:** High

**Question:** Which magic methods do you use most? What's the difference between `__str__` and `__repr__`? How do you make a custom object support `len()`, `in`, comparisons, and arithmetic?

**Solution:**

1. **The data model**: Python maps syntax to special methods through the **data model protocols**: `len(x)` → `x.__len__()`, `x[k]` → `__getitem__`, `a + b` → `__add__`, `with` → `__enter__/__exit__`. Implement the protocol and your custom type behaves like a built-in.

2. **`__repr__` vs `__str__`**: `__repr__` is for developers and should be unambiguous, ideally satisfying `eval(repr(x)) == x`; `__str__` is for users and just needs to be readable. `print`/`str()` prefer `__str__` and fall back to `__repr__`; elements inside containers always display via `__repr__`. **Always implement at least `__repr__`**.

```python
class Money:
    def __init__(self, cents: int) -> None:
        self.cents = cents
    def __repr__(self) -> str:
        return f"Money({self.cents})"
    def __add__(self, other: object) -> "Money":
        if not isinstance(other, Money):
            return NotImplemented          # let Python try other.__radd__
        return Money(self.cents + other.cents)
    def __radd__(self, other: object) -> "Money":
        return self if other == 0 else self.__add__(other)  # supports sum()
    def __eq__(self, other: object) -> bool:
        return isinstance(other, Money) and self.cents == other.cents
    __hash__ = None                       # explicitly mutable and unhashable

print(sum([Money(1), Money(2)]))  # Money(3)
```

3. **`NotImplemented`**: When a binary operation can't handle the operand, return `NotImplemented` (don't raise); the interpreter then tries the right operand's reflected method `__radd__`, and only raises `TypeError` if both fail.

4. **Common categories**: Construction (`__new__`/`__init__`/`__del__`), containers (`__len__`/`__getitem__`/`__contains__`/`__iter__`), comparison (`__eq__`/`__lt__`), callables (`__call__`), attribute access (`__getattr__`/`__getattribute__`/`__setattr__`), truthiness (`__bool__`, falling back to `__len__`).

**Evolution:**

1. **Generated by dataclass**: Since 3.7, `__init__`/`__repr__`/`__eq__`/ordering methods can be generated by `@dataclass`, cutting boilerplate.

2. **`__buffer__` in 3.12 (PEP 688)**: Pure-Python classes can implement the buffer protocol and support `memoryview`.

**Follow-ups:**

1. **`__getattr__` vs `__getattribute__`**: The former is called only when normal lookup fails; the latter intercepts every attribute access and easily causes infinite recursion if written incorrectly.
   - **A:** `__getattr__` is a fallback called only when normal lookup (`__getattribute__`) raises `AttributeError`, ideal for proxies and lazy loading; `__getattribute__` intercepts every access, so writing `self.x` inside it recurses infinitely — go through `object.__getattribute__(self, name)` or `super()`.

2. **Why are special methods looked up on the type**: `len(x)` goes straight to `type(x).__len__`; assigning `x.__len__` on the instance has no effect.
   - **A:** Implicitly invoked special methods (`len()`, `+`, `with`, etc.) are looked up by the interpreter in the type's C-level slots, bypassing the instance dict and `__getattribute__`, both for speed and for consistency (e.g. `hash(cls)` must not pick up the `__hash__` the class defines for its instances); so they must be defined on the class, and assigning them on an instance has no effect.

3. **The risks of `__del__`**: Its timing is unpredictable and exceptions are ignored; use a context manager or `weakref.finalize` instead.
   - **A:** `__del__` runs only when the refcount hits zero or the GC collects the object, so timing is unpredictable (it may never run for cycles or at interpreter shutdown), exceptions inside it are printed and ignored, and it can resurrect objects; release resources explicitly with `with`, or register a reliable callback with `weakref.finalize`.

**Key points:**

1. **Protocol-driven**: Magic methods map syntax onto object behavior.

2. **Implement at least `__repr__`**: `__str__` falls back to it.

3. **Return NotImplemented**: Let the reflected method take over when a binary op can't handle the operand.

---

### 74. `property` and controlling attribute access

**Frequency:** Medium

**Question:** What is `@property` for? What advantages does it have over exposing attributes directly or writing Java-style getters/setters?

**Solution:**

1. **Uniform access principle**: Start with plain public attributes and switch to a `property` when you need validation, computation, or lazy loading — **callers' `obj.x` code doesn't change**. That's why Python doesn't need upfront `get_x()`/`set_x()`.

2. **Usage**: `@property` defines the getter, `@x.setter` the setter, and `@x.deleter` the delete logic; defining only a getter gives a **read-only attribute**.

```python
class Temperature:
    def __init__(self, celsius: float) -> None:
        self.celsius = celsius            # goes through the setter, so construction is validated too

    @property
    def celsius(self) -> float:
        return self._celsius

    @celsius.setter
    def celsius(self, v: float) -> None:
        if v < -273.15:
            raise ValueError("below absolute zero")
        self._celsius = v

    @property
    def fahrenheit(self) -> float:        # computed, read-only
        return self._celsius * 9 / 5 + 32
```

3. **It's a descriptor underneath**: `property` is a **data descriptor** implementing `__get__`/`__set__`/`__delete__`, defined on the class, so it takes precedence over the instance `__dict__`.

4. **Naming conventions**: `_x` signals internal use (a convention, not enforced); `__x` triggers **name mangling** to `_Cls__x`, intended to prevent accidental overriding in subclasses — not access control.

5. **Mind performance and semantics**: Property access should be cheap and side-effect-free; cache expensive computations with `functools.cached_property`.

**Evolution:**

1. **property arrived in 2.2 (together with new-style classes and descriptors)**; 2.6 added the `.setter` decorator syntax.

2. **`cached_property` in 3.8**: After the first computation the value is written into the instance `__dict__`; since it's a non-data descriptor, later accesses hit the instance attribute directly.

**Follow-ups:**

1. **Why can't `cached_property` be used on `__slots__` classes**: It needs the instance `__dict__` to store the cached value.
   - **A:** `cached_property` is a non-data descriptor that computes on first access and writes the result into `instance.__dict__[name]`, after which the dict entry shadows the descriptor; a `__slots__` class has no instance `__dict__`, so this raises `TypeError` — add `'__dict__'` to the slots or cache manually in a slot.

2. **How a subclass overrides only the setter**: The `@Base.x.setter` pattern and its pitfalls.
   - **A:** In the subclass write `@Base.x.setter` over a function also named `x`; it copies the parent property's getter with the new setter into a new property on the subclass. Pitfalls: the function name must match the property name, a plain `@x.setter` fails with `NameError` because x isn't defined in the subclass body, and the getter is copied at definition time, so later changes in the parent don't propagate.

3. **Name mangling**: What `__x` is really for and how to get around it.
   - **A:** Inside a class body `__x` is rewritten by the compiler to `_ClassName__x`, whose purpose is to avoid accidental name clashes with subclasses' attributes, not access control; it's still reachable as `obj._ClassName__x`, and the convention for private is a single underscore `_x`.

**Key points:**

1. **Attributes first, property later**: Add logic without changing the interface.

2. **Read-only and computed attributes**: Define only a getter.

3. **property is a data descriptor**: It takes precedence over the instance dict.

---

### 75. The descriptor protocol

**Frequency:** Medium

**Question:** What is a descriptor? What's the difference between data and non-data descriptors? What is the attribute lookup order?

**Solution:**

1. **Definition**: An object defining any of `__get__`, `__set__`, or `__delete__` is a descriptor **when it's a class attribute**, and it intercepts attribute access. `property`, `classmethod`, `staticmethod`, and **plain functions (the source of bound methods)** are all descriptors.

2. **Two kinds**: Those defining `__set__` or `__delete__` are **data descriptors**; those defining only `__get__` are **non-data descriptors** (e.g. functions, `cached_property`).

3. **Lookup order** (`object.__getattribute__`): **data descriptor > instance `__dict__` > non-data descriptor / class attribute > `__getattr__`**. This explains why an instance attribute can shadow a method but not a property.

```python
class Positive:
    def __set_name__(self, owner, name: str) -> None:
        self.private = f"_{name}"
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self                    # accessed via the class: return the descriptor itself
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

4. **How method binding works**: A function's `__get__(obj, cls)` returns a bound method (with `obj` as the first argument) — that's where `self` comes from.

5. **Applications**: ORM fields (Django `Model` fields, SQLAlchemy `Column`), field validation, lazy attributes, type conversion.

**Evolution:**

1. **`__set_name__` in 3.6 (PEP 487)**: Descriptors automatically learn the attribute name they're bound to, with no need for a metaclass or passing the name twice.

2. **dataclass integration**: A dataclass field default can be a descriptor; the behavior was explicitly documented in 3.10+.

**Follow-ups:**

1. **Where should descriptor state live**: State stored on the descriptor itself is shared by all instances; store it in the instance `__dict__` or a `WeakKeyDictionary`.
   - **A:** A descriptor is a class attribute, so a single instance is shared by every host object, and state stored on `self` gets overwritten across objects; use `__set_name__` to learn the field name and store values in `obj.__dict__[self.name]`, or, for objects without `__dict__`, a `WeakKeyDictionary` keyed by obj so it doesn't keep them alive.

2. **What the `obj is None` branch is for**: Behavior when the descriptor is accessed via the class.
   - **A:** Class access (`Cls.attr`) calls `__get__(self, None, Cls)` with obj as None, and the convention is to return the descriptor itself so introspection, documentation tools and methods on `Cls.attr` work; otherwise the code would treat None as an instance and raise `AttributeError`.

3. **How staticmethod/classmethod are implemented**: Reimplement them as pure-Python descriptors.
   - **A:** `staticmethod.__get__(self, obj, cls=None)` simply returns the raw function `self.f` with nothing bound; `classmethod.__get__` returns `types.MethodType(self.f, cls if cls is not None else type(obj))`, binding the class as the first argument; a plain function's own `__get__` binds obj as self.

**Key points:**

1. **Descriptors intercept class-attribute access**: property, methods, and ORM fields are all built on them.

2. **Precedence**: Data descriptor > instance dict > non-data descriptor.

3. **`__set_name__`**: Lets a descriptor know its own name.

---

### 76. Metaclasses

**Frequency:** Medium

**Question:** What is a metaclass? How is a class created? When do you actually need a metaclass in practice, and what simpler alternatives are there?

**Solution:**

1. **Classes are objects too**: A class is an instance of `type`, and **a metaclass is "the class of a class"**. When `class Foo: ...` executes, the interpreter collects the class-body namespace and then calls `type(name, bases, namespace)` (or the specified metaclass) to produce the class object.

2. **Creation flow**: Determine the metaclass → `metaclass.__prepare__` prepares the namespace → execute the class body → `metaclass.__new__` creates the class → `metaclass.__init__` initializes it → `__init_subclass__` and descriptors' `__set_name__` are called.

```python
class RegistryMeta(type):
    registry: dict[str, type] = {}
    def __new__(mcls, name, bases, ns, **kw):
        cls = super().__new__(mcls, name, bases, ns, **kw)
        if bases:                              # don't register the base class itself
            mcls.registry[name.lower()] = cls
        return cls

class Plugin(metaclass=RegistryMeta): ...
class Csv(Plugin): ...

# Simpler equivalent: __init_subclass__
class Base:
    registry: dict[str, type] = {}
    def __init_subclass__(cls, /, key: str = "", **kw):
        super().__init_subclass__(**kw)
        Base.registry[key or cls.__name__.lower()] = cls

class Json(Base, key="json"): ...
```

3. **Real-world uses**: Declarative ORM models (Django `ModelBase`), ABCs (`ABCMeta`), Enum (`EnumMeta`), auto-registering plugins, enforcing interface checks at class-creation time.

4. **Prefer the alternatives**: "If you're not sure whether you need a metaclass, you don't." Most needs are met by **class decorators**, **`__init_subclass__`**, or **descriptors + `__set_name__`**, without risking metaclass conflicts (with multiple inheritance, two bases with incompatible metaclasses raise `TypeError`).

**Evolution:**

1. **Python 3 syntax**: `class A(metaclass=M)` replaced Python 2's `__metaclass__` attribute; 3.0 introduced `__prepare__` (PEP 3115).

2. **PEP 487 in 3.6 greatly reduced the need for metaclasses**: `__init_subclass__` and `__set_name__` cover the two most common scenarios.

**Follow-ups:**

1. **The three-argument form of `type`**: Creating classes dynamically with `type("A", (Base,), {"x": 1})`.
   - **A:** `type(name, bases, namespace)` is what a `class` statement does under the hood: the body is executed into a namespace dict and the metaclass (default `type`) is called to build the class, so `type('A', (Base,), {'x': 1})` equals `class A(Base): x = 1` — handy for generating classes from config at runtime (ORM models, parametrized tests).

2. **Metaclass conflicts**: How to resolve two base classes having different metaclasses.
   - **A:** The derived class's metaclass must be a (non-strict) subclass of every base's metaclass, otherwise `TypeError: metaclass conflict` is raised; fix it by defining a combined metaclass `class M(MetaA, MetaB)` and specifying it explicitly, or avoid metaclasses by using `__init_subclass__` or class decorators.

3. **A metaclass's `__call__`**: Intercepts instance creation and can implement a singleton.
   - **A:** `Cls()` actually invokes `type(Cls).__call__`, which calls `__new__` then `__init__`; overriding `__call__` in a metaclass intercepts the whole instantiation, e.g. caching in `_instances[cls]` for a singleton — and unlike a `__new__`-based singleton it avoids re-running `__init__` on every call.

**Key points:**

1. **A metaclass is a class's class**: The default metaclass is `type`.

2. **Prefer `__init_subclass__`**: More readable and conflict-free.

3. **Framework-level tool**: Metaclasses suit framework infrastructure like ORMs, ABCs, and Enum.

---

### 77. `__slots__`

**Frequency:** Medium

**Question:** What does `__slots__` do? How much memory can it save, and what are its limitations?

**Solution:**

1. **How it works**: By default every instance has a `__dict__` for attributes. With `__slots__ = ("x", "y")`, the class creates a **member descriptor** for each name, attribute values are stored in **fixed-offset slots** inside the instance, and instances no longer get a `__dict__` (or `__weakref__`, unless listed explicitly).

2. **Benefits**: Per-instance memory drops significantly (commonly 40–60%) and attribute access is slightly faster; it also **forbids dynamically adding undeclared attributes**, catching typos. Ideal when creating millions of small objects (geometric points, row records).

```python
import sys
from dataclasses import dataclass

class P:  # regular class
    def __init__(self, x, y): self.x, self.y = x, y

@dataclass(slots=True)
class SP:
    x: int
    y: int

p, sp = P(1, 2), SP(1, 2)
print(sys.getsizeof(p) + sys.getsizeof(p.__dict__), sys.getsizeof(sp))
# sp.z = 3  -> AttributeError
```

3. **Limitations**: With inheritance, **every level must declare** `__slots__` to fully drop `__dict__`; you can't multiply inherit from several bases that each define non-empty slots; slots can't coexist with a class-attribute default of the same name; features relying on `__dict__`, like `cached_property`, are unavailable; add `"__weakref__"` if you need weak references.

4. **pickle**: Objects using `__slots__` pickle fine under protocol 2+.

**Evolution:**

1. **`@dataclass(slots=True)` in 3.10**: Generates slots automatically and resolves the conflict between hand-written slots and default values.

2. **CPython optimizations narrow the gap**: Since 3.11/3.12, regular instances can store attribute values inline (without eagerly creating `__dict__`), shrinking the memory penalty of regular classes, though slots remain more compact and predictable.

**Follow-ups:**

1. **What if a subclass doesn't declare slots**: Its instances regain a `__dict__` and the savings are lost.
   - **A:** If a subclass doesn't declare `__slots__`, its instances automatically get a `__dict__` (and `__weakref__`), accept arbitrary attributes, and the parent's savings are largely lost; every class in the hierarchy must declare `__slots__` (use `__slots__ = ()` when adding no fields).

2. **Slots vs property conflicts**: Same names raise an error — how to name private slots.
   - **A:** `__slots__` creates a member descriptor on the class for each name, so a property or class attribute with the same name raises `ValueError: 'x' in __slots__ conflicts with class variable` at class creation; the convention is an underscored slot, `__slots__ = ('_x',)`, with a property `x` that reads and writes `self._x`.

3. **When not to use them**: When you need dynamic attributes, or for framework classes with heavy multiple inheritance.
   - **A:** Avoid them when you need dynamic attributes, rely on `__dict__`-based tools (`cached_property`, some serialization and mocking libraries), or use heavy multiple inheritance (several bases with non-empty slots cause a layout conflict); slots pay off for millions of small value objects and gain little for a few instances.

**Key points:**

1. **Fixed slots instead of `__dict__`**: Saves memory and forbids dynamic attributes.

2. **Every level of the inheritance chain must declare them**.

3. **Modern form**: `@dataclass(slots=True)`.

---

### 78. MRO, C3 linearization, and `super()`

**Frequency:** High

**Question:** How is the method resolution order (MRO) determined with multiple inheritance in Python? Does `super()` really call the parent class? How is diamond inheritance handled?

**Solution:**

1. **C3 linearization**: In Python 3 every class computes its MRO with the **C3 algorithm**, which guarantees that subclasses come before their bases, multiple bases keep their declared order (local precedence), and monotonicity holds. Inspect it via `Cls.__mro__` or `Cls.mro()`. If the constraints can't be satisfied, the class definition itself raises `TypeError`.

2. **`super()` means "next in the MRO"**: `super().m()` doesn't call the direct parent; it follows **the MRO of the instance's class (`type(self)`)** to the class after the current one. That's why in diamond inheritance the common base's method is **called only once**.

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

3. **Cooperative multiple inheritance**: For the chain to be complete, every class must call `super()` with compatible signatures — usually by forwarding `**kwargs`: `def __init__(self, *, a, **kw): super().__init__(**kw)`.

4. **Mixin pattern**: Small, focused classes that aren't instantiated on their own (e.g. `JSONMixin`, `LoggingMixin`), placed to the left in the base list; Django CBVs use them heavily.

5. **How zero-argument super works**: The compiler injects a `__class__` cell into the method, so `super()` is equivalent to `super(__class__, self)`.

**Evolution:**

1. **New-style classes adopted C3 in 2.3**: Classic classes used depth-first lookup, causing repeated calls in diamonds; Python 3 has only new-style classes.

2. **Zero-argument `super()` in 3.0 (PEP 3135)**: Replaced the verbose `super(Cls, self)`.

**Follow-ups:**

1. **Computing an MRO by hand**: Walk through the C3 merge for `class D(B, C)`, `B(A)`, `C(A)`.
   - **A:** L[A]=[A, object], L[B]=[B, A, object], L[C]=[C, A, object]; L[D] = D + merge([B, A, object], [C, A, object], [B, C]): take B (not in any other list's tail), skip A because it's in the tail of [C, A, object] and take C, then A and object, giving D → B → C → A → object.

2. **Why some inheritance orders fail**: `class X(A, B)` and `class Y(B, A)` both inherited by a third class.
   - **A:** X requires A before B while Y requires B before A, so when `class Z(X, Y)` runs the C3 merge every candidate head appears in another list's tail and no linearization can satisfy both local precedence and monotonicity, raising `TypeError: Cannot create a consistent method resolution order (MRO)`.

3. **The problem with calling `Base.__init__(self)` directly**: In a diamond, the common base is initialized twice.
   - **A:** In a diamond, if B and C each hard-code `A.__init__(self)`, A is initialized twice (possibly resetting state or double-registering resources), and bypassing the MRO can skip some classes entirely; cooperative `super().__init__(**kwargs)` follows the MRO so each class runs exactly once.

**Key points:**

1. **C3 linearization**: Guarantees local order and monotonicity.

2. **super follows the MRO**: It calls the next class, not the parent.

3. **Cooperative calls**: Every level calls `super()` and forwards `**kwargs`.

---

### 79. dataclass

**Frequency:** High

**Question:** What does `@dataclass` generate automatically? What problems do `field(default_factory=...)`, `frozen`, `slots`, and `kw_only` each solve? How do you choose between it, namedtuple, and Pydantic?

**Solution:**

1. **Auto-generated methods**: From the annotated fields it generates `__init__`, `__repr__`, and `__eq__`; `order=True` generates comparison methods; `frozen=True` makes instances immutable and generates `__hash__`; `__match_args__` enables pattern matching.

2. **Mutable defaults**: `items: list = []` raises `ValueError` immediately; you must use `field(default_factory=list)`.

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
c2 = replace(c, port=5432)        # how you "modify" a frozen object
print(asdict(c2))
```

3. **Key options**: `__post_init__` for validation or derived fields; `kw_only=True` solves the inheritance headache of "a field without a default can't follow one with a default"; `slots=True` saves memory; `field(compare=False, repr=False)` for fine-grained control.

4. **Choosing**:
   - **namedtuple**: A lightweight immutable record that unpacks and is tuple-compatible.
   - **dataclass**: General-purpose domain models, standard library, zero dependencies, **no runtime type validation**.
   - **Pydantic / attrs / msgspec**: Choose Pydantic when you need **runtime validation and serialization** (API input, config files); choose msgspec for maximum serialization performance.

**Evolution:**

1. **Introduced in 3.7 (PEP 557) → `slots`, `kw_only`, `match_args` in 3.10 → refinements like `weakref_slot` in 3.12**.

2. **`copy.replace()` in 3.13**: Unifies the copy-and-modify interface for dataclasses, namedtuples, etc.; 3.11's `dataclass_transform` (PEP 681) gives third-party libraries (Pydantic, SQLAlchemy) the same type-checker support.

**Follow-ups:**

1. **How frozen is implemented**: By overriding `__setattr__` to raise `FrozenInstanceError`; how to assign in `__post_init__` (`object.__setattr__`).
   - **A:** `frozen=True` generates `__setattr__`/`__delattr__` that raise `FrozenInstanceError`, and the generated `__init__` bypasses them with `object.__setattr__`; in `__post_init__` you likewise set derived fields via `object.__setattr__(self, 'name', value)` — and frozen is shallow, so a list field can still be mutated.

2. **Default-ordering problems with inheritance**: The error when a subclass adds a required field after a base with defaulted fields, and the `kw_only` fix.
   - **A:** dataclass collects fields along the MRO to build `__init__`, so a parent's defaulted fields come before a subclass's new required field, violating 'non-default argument follows default argument' and raising `TypeError`; since 3.10, `@dataclass(kw_only=True)` or the `KW_ONLY` sentinel makes fields keyword-only so ordering no longer matters.

3. **Why doesn't dataclass validate types**: Annotations are just metadata and aren't enforced at runtime.
   - **A:** dataclass only reads `__annotations__` to discover fields (and recognize `ClassVar`/`InitVar`) and never checks value types, consistent with Python's design that hints are for static checkers with zero runtime cost; for runtime validation, check in `__post_init__` or use pydantic or attrs validators.

**Key points:**

1. **Less boilerplate**: Auto-generates init/repr/eq and more.

2. **Use default_factory for mutable defaults**.

3. **frozen + slots + kw_only** is the modern recommended combination.

4. **Use Pydantic when you need validation**: dataclass doesn't type-check at runtime.

---

### 80. Abstract base classes (ABC) and Protocol

**Frequency:** Medium

**Question:** How do you define interfaces in Python? What's the difference between `abc.ABC` and `typing.Protocol`, and when is each appropriate?

**Solution:**

1. **Duck typing**: Traditionally Python doesn't need explicit interfaces — "if it quacks like a duck, it's a duck". But large projects need checkable contracts.

2. **ABC (nominal subtyping)**: Inherit from `abc.ABC` and mark methods with `@abstractmethod`; **a subclass that doesn't implement every abstract method can't be instantiated** (runtime `TypeError`). Requires explicit inheritance or virtual registration via `Base.register(Cls)`. Can provide shared template-method implementations.

3. **Protocol (structural subtyping)**: As long as a class **has matching method/attribute signatures**, static type checkers consider it to satisfy the protocol — **no inheritance needed**, which suits third-party classes and decoupled modules. By default it only applies at static-check time; with `@runtime_checkable` you can use `isinstance`, but it only checks that members exist, not their signatures.

```python
from abc import ABC, abstractmethod
from typing import Protocol, runtime_checkable

class Repository(ABC):
    @abstractmethod
    def get(self, id: int) -> dict: ...
    def get_many(self, ids: list[int]) -> list[dict]:   # template method
        return [self.get(i) for i in ids]

@runtime_checkable
class SupportsClose(Protocol):
    def close(self) -> None: ...

def shutdown(res: SupportsClose) -> None:
    res.close()

import io
shutdown(io.StringIO())      # satisfies the protocol without inheriting
```

4. **Choosing**: Need **shared implementation**, runtime-enforced constraints, or a framework class hierarchy → ABC; need **decoupling**, describing capabilities of existing classes (including third-party ones), or typing library function parameters → Protocol. `collections.abc` (`Iterable`, `Mapping`) are the standard library's ABCs, many of which support structural checks via `__subclasshook__`.

**Evolution:**

1. **ABCs introduced in 2.6/3.0 (PEP 3119)**; **Protocol introduced in 3.8 (PEP 544)**, bringing duck typing into the static type system.

2. **Generic syntax in 3.12**: `class Box[T](Protocol): ...`; in 3.12 `runtime_checkable` switched to `inspect.getattr_static` for member checks, avoiding side effects from evaluating attributes.

**Follow-ups:**

1. **What `__subclasshook__` does**: Why `isinstance([], Iterable)` is True even though list doesn't inherit from it.
   - **A:** `ABCMeta.__subclasscheck__` consults the ABC's `__subclasshook__`, and `Iterable.__subclasshook__` returns True if `__iter__` is defined anywhere in the MRO, so list counts as a virtual subclass without inheriting (the other route is `Iterable.register(cls)`) — structural duck-typing checks.

2. **Limits of runtime_checkable**: It only checks that names exist, and it's relatively slow.
   - **A:** `isinstance` against a `@runtime_checkable` protocol only checks that member names exist (like `hasattr`), not signatures, parameters or return types, so an object with same-named but incompatible methods passes; it also walks every member on each check, making it much slower than a normal `isinstance` (improved in 3.12) and unsuitable for hot paths.

3. **Abstract properties**: The correct stacking order of `@property` + `@abstractmethod`.
   - **A:** `@property` must be outermost with `@abstractmethod` directly on the function: `@property`, then `@abstractmethod`, then `def x(self)`; abstractmethod sets `__isabstractmethod__` on the function and property exposes that flag, whereas the reverse order fails because abstractmethod can't set the attribute on a property object (`abstractproperty` is deprecated).

**Key points:**

1. **ABC is nominal**: Requires inheritance; enforced at runtime.

2. **Protocol is structural**: No inheritance; checked statically.

3. **Choosing**: ABC for shared implementation, Protocol for decoupling and describing capabilities.

---

### 81. Type hints and mypy

**Frequency:** High

**Question:** Do Python type hints do anything at runtime? How do you use mypy/pyright in your projects? How do you write generics, `TypeVar`, `Optional`, and so on?

**Solution:**

1. **Essentially unenforced at runtime**: Annotations are stored in `__annotations__` and the interpreter **does no type checking**; they serve static checkers (mypy, pyright), IDE completion, and frameworks that read annotations at runtime (FastAPI, Pydantic, dataclass).

2. **Modern syntax**: Built-in generics `list[int]`, `dict[str, int]` (3.9); union types `int | None` (3.10) replace `Optional[int]`; 3.12 generic syntax and `type` aliases.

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

3. **Common tools**: `TypedDict` describes dict shapes; `Literal` restricts values; `Protocol` for structural types; `Callable[[int], str]`; `TypeGuard`/`TypeIs` for narrowing; `Final`, `ClassVar`; `cast` and `# type: ignore[code]` as escape hatches.

4. **Engineering practice**: Configure mypy in `pyproject.toml` (enable `strict = true` incrementally) — strict for new code, relaxed per module for legacy code; enforce it in CI; install `types-xxx` stub packages for untyped third-party libraries; a package that ships type information must include a `py.typed` marker file.

**Evolution:**

1. **PEP 484 in 3.5 → variable annotations in 3.6 (PEP 526) → built-in generics in 3.9 → `X | Y` in 3.10 → `Self` in 3.11 → generic/`type` syntax (PEP 695) and `@override` (PEP 698) in 3.12 → `TypeIs` and TypeVar defaults (PEP 696) in 3.13**.

2. **When annotations are evaluated**: 3.14 implements PEP 649/749, making annotations **lazily evaluated**, so forward references no longer need strings or `from __future__ import annotations`.

**Follow-ups:**

1. **Side effects of `from __future__ import annotations`**: Annotations become strings, and libraries that read annotations at runtime must resolve them with `get_type_hints`.
   - **A:** PEP 563 stores annotations as unevaluated strings, so libraries that read them at runtime (pydantic, FastAPI) must call `typing.get_type_hints()` to resolve them in the right namespace, which fails if a name was imported only under `TYPE_CHECKING` or defined in a local scope; 3.14's PEP 649/749 lazy evaluation supersedes it.

2. **Covariance and contravariance**: Why `list[Dog]` is not a subtype of `list[Animal]` but `Sequence[Dog]` is.
   - **A:** A list is mutable, so if `list[Dog]` were a subtype of `list[Animal]` you could `append(Cat())` through the latter and corrupt the former, hence mutable containers are invariant; `Sequence` is read-only and only produces elements, so it's covariant; contravariance appears in parameter positions, e.g. `Callable[[Animal], None]` is a subtype of `Callable[[Dog], None]`.

3. **mypy vs pyright**: Speed, inference strictness, IDE integration.
   - **A:** pyright, written in TypeScript, is much faster with incremental checking, powers VS Code's Pylance, and by default checks unannotated functions with more aggressive inference and narrowing; mypy is the reference implementation with a richer plugin ecosystem (Django, pydantic) and skips unannotated function bodies by default — they disagree on some inference rules, so a project should standardize on one.

**Key points:**

1. **Annotations are metadata**: Not enforced at runtime; consumed by static checkers and frameworks.

2. **Use modern syntax**: `list[int]`, `X | None`, `def f[T]`.

3. **Gradual strictness**: Run mypy/pyright in CI and tighten progressively.

---

### 82. `__new__` vs `__init__` and the singleton pattern

**Frequency:** Medium

**Question:** What's the difference between `__new__` and `__init__`? What are the ways to implement a singleton in Python, and which is most recommended?

**Solution:**

1. **Separate responsibilities**: `__new__(cls, ...)` is an **(implicit) static method** responsible for **creating and returning the instance**; `__init__(self, ...)` **initializes** the already-created instance and returns `None`. When you call `Cls(...)`, `type.__call__` invokes `__new__` first and, if it returns an instance of `cls`, then calls `__init__`.

2. **When `__new__` is necessary**: Subclassing immutable types (`int`, `str`, `tuple`), since the value must be fixed at creation; implementing object caching/interning; returning an instance of a different type.

```python
class Celsius(float):
    def __new__(cls, value: float):
        if value < -273.15:
            raise ValueError("too cold")
        return super().__new__(cls, value)   # immutable types can only set their value in __new__

# Singleton option 1: module-level instance (most Pythonic)
# config.py:  settings = Settings()

# Option 2: caching in __new__
class Singleton:
    _instance = None
    def __new__(cls, *args, **kwargs):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
        return cls._instance
```

3. **Comparing singleton implementations**:
   - **Module-level instance**: A module is imported only once (cached in `sys.modules`), so it's a natural singleton — the simplest and recommended option.
   - **Caching in `__new__`**: Beware that `__init__` **runs again on every `Cls()` call**, possibly resetting state.
   - **Metaclass `__call__`**: Fully intercepts construction and avoids repeated `__init__`.
   - **A factory function decorated with `functools.cache`**.

4. **Thread safety**: Concurrent first-time creation across threads can produce two instances; use double-checked locking — especially important on free-threaded builds.

**Evolution:**

1. **Shifting community view**: Singletons are seen as a form of global state; modern projects prefer **dependency injection** (e.g. FastAPI `Depends`) so tests can swap implementations.

2. **Free-threading (3.13+)**: Lazy-initialization code that used to rely on the GIL to "look atomic" needs explicit locks on no-GIL builds.

**Follow-ups:**

1. **When `__new__` returns an instance of another class**: `__init__` is not called.
   - **A:** `type.__call__` calls `__init__` only if the object returned by `__new__` is an instance of cls (or a subclass); otherwise it returns that object as-is without calling any `__init__`, which is what lets `__new__` act as a factory, cache, or return existing instances.

2. **Singletons and testing**: How to reset a singleton or inject a test double.
   - **A:** A singleton is global state that leaks between tests, so provide a reset hook (e.g. clear `_instance` or call `cache_clear()` in a pytest fixture) or `monkeypatch` the accessor; the better design is dependency injection — pass the dependency via parameters or a factory and hand in a fake in tests instead of calling `Singleton()` inside business code.

3. **The Borg pattern**: An alternative where all instances share the same `__dict__`.
   - **A:** In the Borg (Monostate) pattern each instance does `self.__dict__ = self._shared_state` in `__init__`, so instances are distinct (`is` is False) but share all state; it cares about shared state rather than unique identity and subclasses more naturally, but it's still global state — idiomatic Python usually just uses a module-level object.

**Key points:**

1. **new creates, init initializes**: `__new__` returns the instance; `__init__` returns None.

2. **Use `__new__` to subclass immutable types**.

3. **Prefer a module-level instance for singletons**: Or use dependency injection.

---

<!-- #endregion -->

<!-- #region Python · 5. Memory management and runtime (83–87) -->

### 83. Reference counting and generational garbage collection

**Frequency:** High

**Question:** How does CPython manage memory? What are reference counting and the generational GC each responsible for?

**Solution:**

1. **Reference counting is primary**: Every object header has an `ob_refcnt` that is incremented when referenced and decremented when a reference goes away; **when it hits zero, the object is freed immediately**. The upside is determinism and promptness (a file is closed as soon as it leaves scope); the downsides are counting overhead on every assignment and **no handling of reference cycles**. `sys.getrefcount(x)` shows the count (one higher than actual, since the argument itself is a reference).

2. **Generational cycle GC as backup**: The `gc` module tracks only **container objects** (lists, dicts, instances, etc. — not ints/strs). New objects enter generation 0, survivors are promoted to older generations, and a generation is collected when allocations exceed its threshold. It's based on the weak generational hypothesis: most objects die young.

3. **The cycle-detection algorithm**: For each object in the candidate set, copy its refcount and subtract references coming from **within** the set; objects with a remaining count > 0 are referenced from outside and reachable, and reachability is propagated from them as roots; whatever remains unreachable is cyclic garbage.

```python
import gc
print(gc.get_threshold())   # per-generation thresholds, e.g. (2000, 10, 0), varies by version
gc.disable()                # batch jobs can temporarily disable cycle GC to reduce pauses
...
gc.collect(); gc.enable()
gc.freeze()                 # 3.7+: freeze objects before fork to avoid breaking copy-on-write
```

4. **Memory allocator**: Small objects (≤512 bytes) are managed by **pymalloc** in an arena/pool/block hierarchy; freed memory often stays in pools for reuse and is **not immediately returned to the OS**, so process RSS doesn't necessarily drop.

**Evolution:**

1. **Immortal objects in 3.12 (PEP 683)**: `None`, small ints, etc. have fixed refcounts that are never modified, reducing cache-line contention and paving the way for multi-core parallelism.

2. **Free-threaded build in 3.13**: Uses **biased reference counting** and the mimalloc allocator; **3.14 introduces an incremental GC** that splits old-generation collection into small steps to reduce tail-latency pauses.

**Follow-ups:**

1. **Why `del x` doesn't necessarily free memory**: `del` only removes the name and decrements the count; other references may remain, and freed memory may stay in pymalloc.
   - **A:** `del x` only unbinds the name and decrements the refcount, so the object survives while other references exist (containers, closures, cycles, the interactive `_`); even when freed, small-object memory returns to pymalloc's arenas/pools for reuse and goes back to the OS only when a whole arena is empty, so RSS may not drop.

2. **Instagram disabling the GC**: In a prefork model, GC touching object headers broke copy-on-write — the origin of `gc.freeze()`.
   - **A:** Instagram ran uWSGI in a prefork model relying on copy-on-write to share the parent's memory, but GC passes write to object headers (GC list pointers, refcounts), copying shared pages and ballooning memory; they first disabled GC and then upstreamed `gc.freeze()` (3.7), which moves existing objects to a permanent generation before fork so the GC no longer scans them.

3. **How to track down memory leaks**: `tracemalloc` snapshot diffs, `gc.get_referrers`, objgraph, memray.
   - **A:** Take `tracemalloc` snapshots at two points and `compare_to(..., 'traceback')` to find the fastest-growing allocation sites, then use `gc.get_referrers` or objgraph's `show_growth`/`show_backrefs` to see who holds the objects; memray works with low overhead in production, and typical culprits are global caches, unregistered callbacks and unbounded queues.

**Key points:**

1. **Reference counting first**: Objects are freed as soon as the count hits zero — highly deterministic.

2. **Generational GC handles cycles**: It tracks only container objects.

3. **Memory isn't necessarily returned to the OS**: pymalloc reuses pooled memory.

4. **Tuning**: Batch jobs can adjust thresholds or freeze; prefork services use `gc.freeze()`.

---

### 84. Reference cycles and `weakref`

**Frequency:** Medium

**Question:** When do reference cycles occur? What problems do they cause? How do you use `weakref` to break cycles and build caches that don't prevent garbage collection?

**Solution:**

1. **Common sources**: Bidirectional parent/child references (tree nodes with `parent`/`children`), objects holding a callback bound to themselves (`self.cb = self.handle`), exception objects holding traceback → frame → locals (which in turn reference the exception), closures referencing themselves.

2. **The problem**: Objects in a cycle never reach a refcount of zero and must wait for the cycle GC, so **release timing is unpredictable** and peak memory rises; large object graphs make GC scans slower, causing pauses.

3. **Breaking cycles with `weakref`**: A weak reference doesn't increment the refcount; once the object is collected, the weak reference returns `None`.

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
print("k" in cache)        # False: the object was collected and the cache entry disappeared
```

4. **Related tools**: `WeakValueDictionary`/`WeakKeyDictionary`/`WeakSet` for caches and registries that don't extend lifetimes; `weakref.WeakMethod` for bound-method callbacks (a plain `ref` to a bound method dies immediately); `weakref.finalize` registers reliable cleanup callbacks in place of `__del__`.

5. **Limitations**: Instances of built-ins like `int`, `str`, `tuple`, `list`, and `dict` can't be weakly referenced (subclasses can); `__slots__` classes must declare `"__weakref__"`.

**Evolution:**

1. **Safe object finalization in 3.4 (PEP 442)**: Objects with `__del__` in a cycle can now be collected correctly; previously they ended up in `gc.garbage` and leaked forever.

2. **`weakref.finalize` in 3.4** became the recommended resource-cleanup hook; at the end of `except E as e`, `e` is automatically `del`eted, reducing cycles caused by tracebacks.

**Follow-ups:**

1. **Why is `e` unavailable after `except ... as e`**: Python 3 deletes it automatically to avoid a frame reference cycle.
   - **A:** Python 3 implicitly runs `del e` at the end of the except block because the exception's `__traceback__` references the current frame, which references the exception through its locals — a cycle that would keep all the frame's locals alive until the GC runs; assign it to another name if you need it afterward.

2. **Memory leaks in the observer pattern**: Subscribers that never unsubscribe are held indefinitely by the event source — how weak references solve this.
   - **A:** The event source holds strong references to subscribers' bound methods, so unused subscribers can never be collected; store them via `weakref.WeakMethod` (required for bound methods, since a plain weakref to one dies immediately) or a `WeakSet`, so entries disappear when the subscriber is collected, or unsubscribe in the weakref callback.

3. **WeakValueDictionary vs lru_cache**: The former doesn't bound size; entries vanish only when nobody else uses the object.
   - **A:** `WeakValueDictionary` is an identity map: an entry is available as long as something else holds a strong reference, there's no size cap or LRU eviction, and it vanishes once the object is otherwise unreferenced — good for deduplicating live objects; `lru_cache` holds strong references and evicts least-recently-used entries by size, keeping results even when unused — good for caching computations.

**Key points:**

1. **Cycles delay collection**: They depend on the GC, with unpredictable timing.

2. **Weak references don't count**: Use them for back-pointers, caches, and callbacks.

3. **Use finalize for cleanup**: Don't rely on `__del__`.

---

### 85. The GIL in depth: per-interpreter GIL in 3.12 and free-threading in 3.13

**Frequency:** High

**Question:** How exactly does the GIL schedule threads? What are Python 3.12's per-interpreter GIL and 3.13's free-threaded build, and what do they mean for production?

**Solution:**

1. **How the GIL schedules**: Since the "new GIL" in 3.2, the thread holding the GIL runs for at most one **switch interval** (`sys.getswitchinterval()`, 5 ms by default); if other threads are waiting, a "drop request" flag is set and the interpreter yields after checking it at a bytecode boundary. Blocking I/O and many C extensions (NumPy, zlib, hashlib) release the GIL voluntarily. **Multi-bytecode operations like `x += 1` are not atomic** and still need a lock.

2. **Per-interpreter GIL in 3.12 (PEP 684)**: A process can host multiple **subinterpreters**, each with its **own GIL** and module state, enabling multi-core parallelism inside one process — with faster startup than multiprocessing and no cross-process communication. In 3.12 it's exposed only via the C API; **3.14 adds the `concurrent.interpreters` module (PEP 734) and `InterpreterPoolExecutor`** for use from Python. Objects can't be shared directly across interpreters and must be passed through queues.

3. **Free-threaded build in 3.13 (PEP 703)**: A separately compiled `python3.13t` that **removes the GIL entirely**, so threads truly run Python bytecode in parallel. The implementation relies on biased reference counting, immortal objects, mimalloc, **fine-grained per-object locks** on built-in containers, deferred reference counting, and more.

```python
import sys, sysconfig
print(sysconfig.get_config_var("Py_GIL_DISABLED"))  # 1 means a free-threaded build
print(sys._is_gil_enabled())                        # 3.13+: whether the GIL is actually enabled at runtime
# Run with: PYTHON_GIL=0 python3.13t app.py  or  python3.13t -X gil=0 app.py
```

4. **Production implications and costs**: In 3.13 free-threading is **experimental**, with a sizable single-threaded slowdown (~40%, because the specializing interpreter is disabled); **in 3.14 (PEP 779) it became "officially supported but not the default"**, with single-threaded overhead down to roughly 5–10%. Importing a C extension that hasn't declared free-threading support makes the interpreter **automatically re-enable the GIL** and emit a warning. The ecosystem (NumPy, Cython, PyO3, etc.) is gradually shipping `cp313t` wheels.

5. **Current guidance**: For CPU-bound work, `multiprocessing` or GIL-releasing native extensions are still the first choice; you can pilot the free-threaded build in controlled services whose dependencies are ready; I/O-bound work with asyncio or threads is unaffected.

**Evolution:**

1. **New GIL in 3.2**: Switched from "check every 100 bytecodes" to a time-based interval, fixing the convoy effect on multi-core machines.

2. **3.12 → 3.13 → 3.14**: Per-interpreter GIL (C API) → experimental no-GIL build → officially supported no-GIL plus a Python-level subinterpreter API; PEP 703 plans to make no-GIL the default once the ecosystem matures.

**Follow-ups:**

1. **What code breaks under free-threading**: Lazy initialization implicitly protected by the GIL, non-atomic check-then-modify, global state in C extensions.
   - **A:** Code that relied on the GIL's implicit serialization exposes races under true parallelism: check-then-act (`if k not in d: d[k] = ...`), lazily initialized singletons, and `x += 1` counters need explicit locks; single operations on built-in containers are still protected by per-object locks, but C extensions with global state or GIL assumptions must declare support via the `Py_mod_gil` slot, or the GIL is re-enabled on import.

2. **Subinterpreters vs multiprocessing**: Degree of memory isolation, startup cost, how data is passed, C-extension compatibility (extensions must support multi-phase init).
   - **A:** Subinterpreters (per-interpreter GIL in 3.12, `concurrent.interpreters` in 3.14) live in one process with lower startup and memory cost than processes and exchange data via shareable objects or queues, but isolation is weaker (a crash takes down the whole process) and C extensions must support multi-phase init and per-module state; multiprocessing is fully isolated and works with any extension but has higher startup and serialization overhead.

3. **How to confirm the GIL is the bottleneck**: Multi-threaded CPU usage caps at 100% of a single core, and py-spy shows GIL waiting.
   - **A:** If a CPU-bound multi-threaded program plateaus at about 100% of one core and adding threads doesn't raise throughput, the GIL is the limit; `py-spy top --gil` or `py-spy record --gil` shows threads waiting on the GIL, and throughput scaling with cores after switching to multiprocessing confirms it.

**Key points:**

1. **The GIL switches on time slices**: I/O and C extensions release it, but it doesn't guarantee application-level atomicity.

2. **Per-interpreter GIL in 3.12**: Each subinterpreter holds its own lock; 3.14 adds a Python-level API.

3. **Free-threaded 3.13**: An optional build, officially supported but not default in 3.14, dependent on the C-extension ecosystem.

4. **Pragmatic choices**: CPU-bound work still relies mainly on multiprocessing/native extensions; pilot free-threading gradually.

---

### 86. Bytecode and the CPython interpreter

**Frequency:** Medium

**Question:** How is Python code executed? What are `.pyc` files? Why did Python 3.11 get about 25% faster?

**Solution:**

1. **Execution pipeline**: Source → tokenizer → the **PEG parser** builds an AST → the compiler emits **bytecode** (`code` objects) → the CPython virtual machine (the stack-based eval loop `ceval`) executes it instruction by instruction. Use the `dis` module to inspect bytecode.

```python
import dis

def add(a, b):
    return a + b

dis.dis(add)
#   RESUME        0
#   LOAD_FAST_LOAD_FAST (a, b)   # superinstruction in 3.13
#   BINARY_OP     0 (+)
#   RETURN_VALUE
print(add.__code__.co_varnames, add.__code__.co_consts)
```

2. **`.pyc` caching**: Imported modules are compiled and cached at `__pycache__/mod.cpython-312.pyc` (PEP 3147); the header contains a magic number plus the source timestamp/hash, and compilation is skipped if the source hasn't changed. **The main script you run directly isn't cached**. `.pyc` only saves compile time — it doesn't make execution faster.

3. **Faster CPython in 3.11**: The **specializing adaptive interpreter (PEP 659)** — hot bytecodes are replaced at runtime with versions specialized for the observed types (e.g. `BINARY_OP_ADD_INT`, `LOAD_ATTR_INSTANCE_VALUE`) and deoptimized back to the generic version when types change; **zero-cost exceptions** (try blocks cost nothing at runtime); lighter frame objects (created lazily); Python-to-Python calls no longer recurse on the C stack.

4. **Performance takeaways for code**: Local variable access (`LOAD_FAST`) is faster than globals; keeping types stable (not mixing int/float at the same call site) makes specialization more effective; built-ins and C-implemented libraries are usually faster than hand-written loops.

**Evolution:**

1. **PEG parser in 3.9 (PEP 617)** replaced LL(1), enabling syntax such as `match` and parenthesized with.

2. **Specializing interpreter in 3.11 → comprehension inlining and low-overhead `sys.monitoring` (PEP 669) in 3.12 → experimental copy-and-patch JIT in 3.13 (PEP 744, enabled at build time)**.

**Follow-ups:**

1. **CPython vs PyPy**: PyPy's tracing JIT is several times faster on pure-Python loops but has weaker C-extension compatibility.
   - **A:** PyPy's tracing JIT compiles hot loops to machine code, typically making pure-Python computation 4–10x faster, but it emulates the CPython C API via cpyext, so C extensions like NumPy are slower or incompatible, warm-up is slower, and it usually lags CPython versions; CPython has had an experimental JIT since 3.13, with modest gains so far.

2. **Why are locals faster**: Locals are accessed by array index, while globals need a dict lookup.
   - **A:** The compiler assigns locals fixed slots, and `LOAD_FAST` reads them by index from the frame's array; globals and builtins need `LOAD_GLOBAL` to consult the module and builtins dicts (3.11+ specialization and inline caches narrow the gap but it's still slower), which is why hot loops sometimes alias globals to locals.

3. **Can `.pyc` protect source code**: No — it's easily decompiled, and the bytecode format changes between versions.
   - **A:** No: `.pyc` is just a cached bytecode file that tools like `dis`, pycdc or decompyle3 can turn back into near-original source, and its format and magic number change every minor version so it doesn't run across versions; real protection means keeping core logic server-side, compiling to native code with Cython/Nuitka, or relying on licensing.

**Key points:**

1. **Source → AST → bytecode → stack-based VM**.

2. **`.pyc` only caches compilation**: It doesn't speed up execution.

3. **Core of the 3.11 speedup**: The specializing adaptive interpreter and zero-cost exceptions.

4. **A JIT is on the way**: Experimental JIT since 3.13.

---

### 87. Performance profiling: cProfile and memory profiling

**Frequency:** Medium

**Question:** A production Python service has slowed down. How would you find the bottleneck? What CPU and memory profiling tools do you commonly use?

**Solution:**

1. **Measure before optimizing**: Determine whether it's CPU, I/O wait, lock contention, or memory/GC. Use `time.perf_counter` for coarse timing and `timeit` for micro-benchmarks (it runs multiple times and disables GC interference automatically).

2. **cProfile deterministic profiling**: Records each function's call count, `tottime` (time in the function itself), and `cumtime` (including sub-calls). Its overhead is significant (can slow the program by 2x or more), so it's best for offline reproduction.

```python
import cProfile, pstats

with cProfile.Profile() as pr:          # context-manager support since 3.8
    run_job()
pstats.Stats(pr).sort_stats("cumulative").print_stats(15)
# CLI: python -m cProfile -o out.prof app.py ; visualize with snakeviz out.prof
```

3. **Sampling profilers (preferred in production)**: **py-spy** attaches directly to a running process via `py-spy top --pid` / `py-spy record -o flame.svg --pid` to produce flame graphs with near-zero overhead and no code changes; `--gil` shows which thread holds the GIL; **Scalene** separates Python vs native time and memory at the same time.

4. **Line-level and memory**: `line_profiler` (`@profile` + `kernprof`) pinpoints specific lines; `tracemalloc` compares two snapshots to find growth; **memray** tracks native allocations and generates flame graphs.

5. **Common optimization directions**: Algorithms and data structures (list lookups → set), fewer attribute/global lookups, built-ins and comprehensions, batched I/O, caching, pushing hot spots down into NumPy/Cython/Rust, concurrent I/O.

**Evolution:**

1. **3.12 supports native Linux `perf` profiling (`-X perf`)** with Python function names visible; `sys.monitoring` (PEP 669) provides low-overhead hooks for profilers and debuggers.

2. **Tooling moves from deterministic to sampling**: Production environments widely use continuous profiling such as py-spy and Pyroscope; 3.15 plans to add a sampling profiler to the standard library (the PEP 799 `profiling` package).

**Follow-ups:**

1. **How to read tottime vs cumtime**: Which one finds functions that are "slow themselves" and which finds slow call chains from the entry point.
   - **A:** tottime is time spent in the function's own code excluding callees, so sorting by it finds functions that are slow themselves; cumtime includes all sub-calls, so sorting by it lets you walk down from the entry point to the slowest branch of the call chain.

2. **cProfile's limits with async code**: Time spent suspended in coroutines is attributed to the event loop; use asyncio debug mode or a sampling profiler.
   - **A:** cProfile is a deterministic call hook, so when a coroutine suspends at `await`, the I/O wait is charged to event-loop functions like `select`/`_run_once` rather than your coroutine, and call relationships get scrambled; use an async-aware or sampling profiler such as pyinstrument or py-spy, plus asyncio debug mode (`PYTHONASYNCIODEBUG=1` reports callbacks blocking over 100 ms).

3. **Diagnosing steadily growing memory**: tracemalloc snapshot comparison grouped by traceback.
   - **A:** Call `tracemalloc.start(25)` at startup to record deep enough stacks, take periodic snapshots once steady, and use `snap2.compare_to(snap1, 'traceback')` to group by allocation stack and find the entry that keeps growing; then confirm who holds those objects with `gc.get_referrers` or objgraph.

**Key points:**

1. **Measure first**: cProfile for offline analysis, py-spy for sampling in production.

2. **Read the metrics**: tottime for self time, cumtime for call chains.

3. **Memory profiling**: tracemalloc/memray to locate growth.

4. **Optimization order**: Algorithms first, then push down into native extensions.

---

<!-- #endregion -->

<!-- #region Python · 6. Concurrency and async (88–92) -->

### 88. Choosing between threading, multiprocessing, and asyncio

**Frequency:** High

**Question:** What is each of threading, multiprocessing, and asyncio suited for in Python? Given a web crawler, an image batch processor, and a high-concurrency API gateway, which would you pick for each?

**Solution:**

1. **threading**: Limited by the GIL, so CPU-bound work can't run in parallel; but waiting on I/O releases the GIL, making threads suitable for **moderate-concurrency blocking I/O**, especially when calling libraries that only offer sync interfaces (requests, boto3, DB drivers). Threads are preemptively scheduled by the OS, need locks to protect shared state, and each takes MB-scale stack, so you typically run tens to hundreds.

2. **multiprocessing**: Each process has its own interpreter and GIL — suited to **CPU-bound** tasks (image processing, numerical computation, parsing). The costs are process startup overhead, **pickle serialization** of arguments and results, and no shared memory (though `shared_memory` exists).

3. **asyncio**: A single-threaded event loop with cooperative scheduling that switches at `await` points — suited to **massive concurrent I/O** (tens of thousands of connections). It requires async libraries across the whole call chain (httpx/aiohttp, asyncpg); any blocking call stalls the entire loop.

```python
from concurrent.futures import ProcessPoolExecutor
import asyncio, httpx

async def crawl(urls: list[str]) -> list[int]:                # I/O-bound, high concurrency
    async with httpx.AsyncClient(timeout=10) as client:
        sem = asyncio.Semaphore(100)                          # cap concurrency
        async def one(u: str) -> int:
            async with sem:
                return (await client.get(u)).status_code
        return await asyncio.gather(*(one(u) for u in urls))

def resize_all(paths: list[str]) -> None:                     # CPU-bound
    with ProcessPoolExecutor() as pool:
        list(pool.map(resize, paths, chunksize=16))
```

4. **Verdicts**: Crawler → asyncio (+ a semaphore for rate limiting); image batch → a process pool (or threads, if NumPy/OpenCV release the GIL); API gateway → an asyncio framework (FastAPI/uvicorn) + multiple worker processes to use all cores. **Hybrid setups** are common: an asyncio main loop + `to_thread` for blocking calls + a process pool for CPU work.

**Evolution:**

1. **multiprocessing in 2.6 → concurrent.futures in 3.2 → asyncio in 3.4 → async/await in 3.5 → TaskGroup in 3.11**.

2. **Free-threading and subinterpreters in 3.13/3.14**: CPU-bound work may move back to threads or `InterpreterPoolExecutor`, cutting multiprocessing's serialization cost.

**Follow-ups:**

1. **Process start methods**: The differences between `fork`, `spawn`, and `forkserver`; since 3.14 Linux defaults to `forkserver` — why mixing fork with threads is dangerous.
   - **A:** `fork` clones the parent (fast, but inherits all memory, locks and file descriptors), `spawn` starts a fresh interpreter and re-imports the main module (slow but clean, the macOS/Windows default), and `forkserver` forks from a clean single-threaded server process; fork copies only the calling thread, so locks held by other threads stay locked forever in the child and can deadlock — hence the `DeprecationWarning` for forking multi-threaded processes since 3.12 and the forkserver default on Linux since 3.14.

2. **Can asyncio use multiple cores**: A single event loop can't; deploy multiple processes (gunicorn + uvicorn workers).
   - **A:** No: an event loop runs on one thread and executes one coroutine at a time, so CPU work uses a single core; to use multiple cores run several processes, each with its own loop (e.g. `gunicorn -k uvicorn.workers.UvicornWorker -w N`), or offload CPU tasks to a `ProcessPoolExecutor` via `run_in_executor`.

3. **How to size a thread pool**: For I/O-bound work, estimate from the wait-time/compute-time ratio, bounded by downstream connection pools.
   - **A:** A rule of thumb is threads ≈ cores × (1 + wait time / compute time), so work that waits on the network 90% of the time needs about 10x the cores; the ceiling is set by downstream limits (DB connection pool size, API rate limits, file descriptors), so settle the number by load-testing for the throughput/latency knee, with timeouts on all I/O.

**Key points:**

1. **CPU-bound → multiprocessing**: Or GIL-releasing native extensions.

2. **Moderate-concurrency blocking I/O → threads**.

3. **Massive concurrent I/O → asyncio**: Requires async all the way down.

4. **Combine them**: asyncio + thread pool + process pool, split by workload.

---

### 89. asyncio event loop, coroutines, and Tasks

**Frequency:** High

**Question:** How does the asyncio event loop work? What's the difference between coroutines, Tasks, and Futures? What actually happens on `await`?

**Solution:**

1. **The event loop**: A single-threaded loop that repeatedly runs callbacks in the ready queue → waits on a selector (epoll/kqueue/IOCP) for I/O events or the nearest timer → enqueues the callbacks that became ready. `asyncio.run(main())` creates a loop, runs it to completion, and cleans up.

2. **Three concepts**:
   - **Coroutine**: The object returned by calling an `async def` function; it **doesn't run by itself** and must be awaited or wrapped in a Task.
   - **Future**: A low-level object representing a future result; its result/exception can be set, and callbacks consume it.
   - **Task**: A Future subclass that drives a coroutine; `asyncio.create_task(coro)` schedules it on the loop immediately, enabling **concurrency**.

3. **What `await` really is**: `await x` yields control until x completes. Under the hood, the coroutine passes a pending Future up the `await` chain to its Task, which registers a callback on the Future and returns to the event loop; when the Future completes, the callback puts the Task back on the ready queue and the coroutine resumes from where it suspended. **No `await`, no switch** — that's cooperative scheduling.

```python
import asyncio

async def fetch(i: int) -> int:
    await asyncio.sleep(1)               # yield control
    return i

async def main() -> None:
    # sequential: ~3 seconds
    r1 = [await fetch(i) for i in range(3)]
    # concurrent: ~1 second; any failure cancels the rest
    async with asyncio.TaskGroup() as tg:
        tasks = [tg.create_task(fetch(i)) for i in range(3)]
    print(r1, [t.result() for t in tasks])

asyncio.run(main())
```

4. **Common pitfalls**: Forgetting `await` (you get a "coroutine was never awaited" warning); not keeping a reference after `create_task`, so the Task may be garbage-collected; by default `gather` doesn't cancel the others when one fails; use `asyncio.timeout()` for timeouts — cancellation works by throwing `CancelledError` into the coroutine, so don't swallow it.

**Evolution:**

1. **asyncio in 3.4 (based on `yield from`) → `async/await` in 3.5 → `asyncio.run` and `contextvars` in 3.7**.

2. **Structured concurrency in 3.11**: `TaskGroup`, `asyncio.timeout`, `ExceptionGroup`; 3.12's eager task factory spares coroutines that can finish synchronously from scheduling overhead; 3.14 adds `python -m asyncio ps/pstree` to inspect running tasks.

**Follow-ups:**

1. **`gather` vs `TaskGroup` vs `wait`**: Differences in error propagation and cancellation semantics.
   - **A:** `gather` propagates the first exception immediately but doesn't cancel the other tasks (`return_exceptions=True` collects exceptions as results); `TaskGroup` (3.11) cancels the remaining tasks when one fails, waits for all, and raises an `ExceptionGroup` — structured concurrency; `wait` never raises and returns (done, pending) per `return_when`, leaving result checks and cancellation to the caller.

2. **Why keep a strong reference to Tasks**: The event loop only holds weak references.
   - **A:** asyncio tracks tasks only in a WeakSet, so if you don't keep the result of `asyncio.create_task(...)`, the task can be garbage-collected mid-execution and silently vanish; store tasks in a set and remove them with `add_done_callback(tasks.discard)`, or use a TaskGroup.

3. **uvloop**: A libuv-based drop-in event loop — why it yields 2–4x performance.
   - **A:** uvloop implements the asyncio event-loop interface in Cython on top of libuv (Node.js's I/O library), moving hot paths like scheduling, socket I/O and transports/protocols into C and cutting Python-level overhead, which typically yields 2–4x on network-heavy workloads; switching is just `uvloop.run()`, though it doesn't support Windows.

**Key points:**

1. **Coroutines don't run on their own**: They need await or create_task.

2. **await is a yield point**: Cooperative scheduling — no await, no switch.

3. **Use TaskGroup**: Structured concurrency that cancels sibling tasks on failure.

4. **Cancellation is an exception**: Don't swallow `CancelledError`.

---

### 90. concurrent.futures

**Frequency:** Medium

**Question:** What abstraction does `concurrent.futures` provide? What should you watch out for when using `ThreadPoolExecutor` and `ProcessPoolExecutor`?

**Solution:**

1. **A unified abstraction**: The `Executor` interface (`submit`, `map`, `shutdown`) + `Future` objects (`result(timeout)`, `exception()`, `cancel()`, `add_done_callback`) make thread pools and process pools interchangeable.

2. **Two ways to iterate results**: `executor.map(fn, items)` returns results in **input order** and raises at iteration time on the first exception; `as_completed(futures)` yields in **completion order**, good for handling results early and dealing with exceptions one by one.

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
        except Exception as e:                  # a task's exception is re-raised on result()
            print(futs[fut], "failed:", e)
```

3. **Thread pool caveats**: The default is `max_workers = min(32, os.cpu_count() + 4)`; exceptions inside tasks aren't printed automatically — **if you never call `result()`, they're silently swallowed**; don't have a pool task wait on other tasks in the same pool (easy deadlock).

4. **Process pool caveats**: Functions and arguments must be **picklable** (no lambdas or local functions); Windows/macOS use the `spawn` start method, so **the entry-point code must be under `if __name__ == "__main__":`**; use `chunksize` for small tasks to reduce IPC round-trips; `max_tasks_per_child` (3.11) periodically restarts workers to contain memory leaks.

5. **Working with asyncio**: `loop.run_in_executor(pool, fn, *args)` or `asyncio.to_thread(fn)` hands a blocking function to a pool and returns an awaitable.

**Evolution:**

1. **Introduced in 3.2 (PEP 3148)**; `shutdown(cancel_futures=True)` in 3.9; `max_tasks_per_child` in 3.11.

2. **`InterpreterPoolExecutor` in 3.14**: A subinterpreter-based executor offering process-like isolation with lower startup cost.

**Follow-ups:**

1. **What happens to other tasks after map hits an exception**: They keep running; only the iteration is interrupted.
   - **A:** `executor.map` submits every task up front, and the first exception is raised from the result iterator, after which you can't get later results, but the other submitted tasks keep running in the background (since 3.9 `shutdown(cancel_futures=True)` cancels those not yet started); use `submit` + `as_completed` to handle failures individually.

2. **A worker crash in a process pool**: What `BrokenProcessPool` means and how to recover.
   - **A:** When a worker process dies abruptly (segfault, OOM killer, `os._exit`), the pool can't tell which tasks were lost, so it marks itself broken: all pending futures raise `BrokenProcessPool` and further `submit` calls fail; recover by catching it, recreating the executor and resubmitting unfinished idempotent tasks, while fixing the root cause or recycling workers with `max_tasks_per_child`.

3. **Setting an overall timeout**: `as_completed(futs, timeout=...)` and `wait(..., return_when=FIRST_EXCEPTION)`.
   - **A:** In `as_completed(futs, timeout=T)`, T is an overall deadline measured from the call and raises `TimeoutError` when hit; `wait(futs, timeout=T, return_when=FIRST_EXCEPTION)` returns (done, not_done) without raising, so you can `f.cancel()` the rest on first failure or timeout — note that tasks already running in threads can't be forcibly stopped.

**Key points:**

1. **Unified interface**: Thread and process pools are interchangeable.

2. **Always fetch the result**: Otherwise exceptions are silently swallowed.

3. **Process pools need picklable inputs**: Put the entry point under the `__main__` guard.

4. **Bridging to asyncio**: Use `run_in_executor`/`to_thread`.

---

### 91. Misusing blocking calls in async code

**Frequency:** High

**Question:** What happens if you call `time.sleep` or `requests.get` inside an async function? How do you detect and fix this kind of problem?

**Solution:**

1. **Symptoms**: The event loop is single-threaded, so during a blocking call **no other coroutine can run** — latency spikes, heartbeats time out, and throughput collapses, while CPU usage may stay low. These problems are often invisible until load testing.

2. **Common sources of blocking**: `time.sleep`, `requests`, sync database drivers (`psycopg2`, `pymysql`), file I/O, `subprocess.run`, DNS resolution, large JSON serialization, CPU-heavy computation (crypto, image processing), and sync SDKs called from async routes.

```python
import asyncio, time, httpx

async def bad() -> None:
    time.sleep(1)                         # blocks the entire event loop

async def good(client: httpx.AsyncClient) -> None:
    await asyncio.sleep(1)                # non-blocking wait
    await client.get("https://example.com")              # async HTTP client
    data = await asyncio.to_thread(legacy_sync_call)     # offload blocking library to a thread
    loop = asyncio.get_running_loop()
    result = await loop.run_in_executor(proc_pool, cpu_heavy, data)  # CPU work goes to a process pool
```

3. **Fix strategies**:
   - **Switch to async libraries**: httpx/aiohttp, asyncpg, aiofiles, `asyncio.create_subprocess_exec`.
   - **Offload when you can't replace**: `asyncio.to_thread()` to the default thread pool (blocking I/O); process pools for CPU-bound work.
   - **Yield in long loops**: Periodically `await asyncio.sleep(0)` during large batch processing.

4. **Detection**: Enable asyncio debug mode (`PYTHONASYNCIODEBUG=1` or `asyncio.run(main(), debug=True)`), which logs callbacks exceeding `loop.slow_callback_duration` (100 ms by default); monitor event-loop lag (the difference between when a periodic task actually fires and when it should); use py-spy sampling to see where the loop thread is stuck; use `flake8-async`/Ruff `ASYNC` rules for static checks.

5. **At the framework level**: In FastAPI, `def` (sync) routes are automatically run in a thread pool, while `async def` routes run on the event loop — **calling a sync blocking library inside an `async def` route is the most common mistake**; when in doubt, write a plain `def`.

**Evolution:**

1. **`asyncio.to_thread` in 3.9** simplified offloading blocking calls; previously you had to write `run_in_executor(None, ...)` by hand.

2. **The ecosystem goes async**: Mainstream DB drivers, HTTP clients, the Django ORM (async interfaces since 4.1), and SQLAlchemy 2.0's asyncio extension have steadily matured.

**Follow-ups:**

1. **Default thread pool size**: `to_thread` concurrency is capped by the default executor, so many blocking calls queue up — how to set a custom executor.
   - **A:** `to_thread` uses the loop's default `ThreadPoolExecutor`, whose `max_workers` defaults to `min(32, cpu_count + 4)`, so excess blocking calls queue up and add latency; raise it with `loop.set_default_executor(ThreadPoolExecutor(max_workers=N))`, or isolate different kinds of blocking work in dedicated executors via `loop.run_in_executor(executor, fn, ...)`.

2. **Why `to_thread` is a poor fit for CPU-bound work**: Because of the GIL, it still competes with the event-loop thread for the GIL.
   - **A:** CPU-bound code in a worker thread holds the GIL almost continuously, so the event-loop thread only gets to run at GIL switch intervals (5 ms by default) — no parallel speedup and higher loop latency; use `run_in_executor` with a `ProcessPoolExecutor`, or C extensions that release the GIL (e.g. NumPy).

3. **Calling async functions from sync code**: `asyncio.run` can't be nested inside a running loop; across threads use `run_coroutine_threadsafe`.
   - **A:** From sync code with no running loop, just call `asyncio.run(coro())`; if a loop is already running in the current thread (Jupyter, inside an async framework) it raises `RuntimeError`, so make the caller async or submit to a loop running in another thread with `asyncio.run_coroutine_threadsafe(coro, loop).result()` (never from the loop's own thread, or it deadlocks).

**Key points:**

1. **A blocking call freezes the whole loop**: Every coroutine stalls together.

2. **Prefer async libraries**: Offload with `to_thread` when you can't replace them.

3. **Use process pools for CPU-bound work**.

4. **Use debug mode and loop-lag monitoring** to find problems.

---

### 92. Thread synchronization primitives and thread safety

**Frequency:** Medium

**Question:** Python has a GIL, so why does multithreaded code still need locks? What are `Lock`, `RLock`, `Condition`, `Event`, and `Queue` each suited for?

**Solution:**

1. **The GIL doesn't guarantee application-level atomicity**: It only guarantees that a single bytecode executes atomically. `counter += 1` is several bytecodes (`LOAD` → `BINARY_OP` → `STORE`), and a thread can be switched out in between, losing updates; check-then-act (`if k not in d: d[k] = ...`) has the same race. On free-threaded builds, these bugs surface much more often.

2. **Synchronization primitives**:
   - **`Lock`**: A mutex, used with `with`; **`RLock`**: reentrant — the same thread can acquire it multiple times (for recursive or nested calls).
   - **`Semaphore`/`BoundedSemaphore`**: Caps concurrency (e.g. a connection pool).
   - **`Event`**: A one-shot signal for threads waiting for a condition (e.g. a shutdown notice).
   - **`Condition`**: Wait/notify on top of a lock; always check the condition in a loop to guard against spurious wakeups.
   - **`Barrier`**: N threads rendezvous at the same point.

3. **Prefer `queue.Queue`**: A thread-safe FIFO with built-in locks and condition variables — the go-to for producer-consumer, avoiding hand-written locking.

```python
import threading, queue

q: queue.Queue[int | None] = queue.Queue(maxsize=100)   # a bounded queue provides backpressure
lock = threading.Lock()
total = 0

def worker() -> None:
    global total
    while (item := q.get()) is not None:
        with lock:                      # protect shared state
            total += item
        q.task_done()
    q.task_done()

threads = [threading.Thread(target=worker, daemon=True) for _ in range(4)]
for t in threads: t.start()
for i in range(1000): q.put(i)
for _ in threads: q.put(None)           # poison pill signals exit
q.join(); print(total)                  # 499500
```

4. **Avoiding deadlocks**: Use a fixed lock order, keep critical sections small, use `acquire(timeout=...)`, and prefer message passing over shared state; use `threading.local()` for thread-local data and `contextvars` for context that spans coroutines/threads.

**Evolution:**

1. **`queue.Queue.shutdown()` in 3.13**: A standard way to shut down a queue, replacing the poison-pill pattern; asyncio.Queue also gained `shutdown` in 3.13.

2. **Free-threading pushes discipline**: On no-GIL builds, built-in containers use per-object locks to keep individual operations safe, but compound operations still need explicit locking.

**Follow-ups:**

1. **Is `list.append` thread-safe**: A single operation is safe in CPython, but you shouldn't build compound logic on that.
   - **A:** A single `append` is atomic in CPython (via the GIL, or per-object locks in free-threaded builds), so the list won't be corrupted, but that's an implementation detail rather than a language guarantee; compound operations like `if x not in lst: lst.append(x)` or `lst[i] += 1` race and need a lock or a `queue.Queue`.

2. **Why check a Condition with while rather than if**: Spurious wakeups and competition between multiple consumers.
   - **A:** The condition may no longer hold when `wait()` returns: spurious wakeups happen, `notify_all` wakes several consumers but the first one takes the item, or another thread changes state between the wakeup and reacquiring the lock; so re-check in a while loop, or use `cond.wait_for(predicate)`.

3. **Risks of daemon threads**: They're killed abruptly when the interpreter exits, possibly leaving resources uncleaned.
   - **A:** Daemon threads are killed abruptly when the interpreter exits — no `finally` blocks, no buffer flushes, no transaction commits — which can leave half-written files or leaked connections; use non-daemon threads with an `Event` stop signal and `join()` for graceful shutdown of work that must finish cleanly.

**Key points:**

1. **GIL ≠ thread safety**: Compound operations must be locked.

2. **Prefer Queue**: Message passing beats shared memory.

3. **Prevent deadlocks**: Fixed lock order, small critical sections, timeouts.

---

<!-- #endregion -->

<!-- #region Python · 7. Engineering practice (93–100) -->

### 93. The import system and circular imports

**Frequency:** High

**Question:** What happens behind an `import` statement? What is a circular import, why does it fail, and how do you fix it?

**Solution:**

1. **Import flow**: First check the **`sys.modules` cache** and return on a hit (which is why module code **runs only once**); on a miss, walk the finders on `sys.meta_path`, searching `sys.path` (script directory, `PYTHONPATH`, site-packages) to obtain a **ModuleSpec**; the loader creates the module object, **inserts it into `sys.modules` first**, and then executes the module code.

2. **Packages and relative imports**: A directory with `__init__.py` is a regular package (without one, it's a namespace package); inside a package use relative imports like `from . import x` and `from ..core import y`. Run with `python -m pkg.module` so the package context is set correctly (running the file directly breaks relative imports).

3. **Why circular imports fail**: `a` imports `b`, and `b` imports `a`. At that point `a` is already in `sys.modules` but **only half-executed**, so `from a import func` in `b` fails because `func` isn't defined yet: `ImportError: cannot import name ... (most likely due to a circular import)`.

```python
# models.py
from typing import TYPE_CHECKING
if TYPE_CHECKING:                       # imported only during type checking, never at runtime
    from services import UserService

class User:
    def svc(self) -> "UserService":
        from services import UserService   # defer the import into the function
        return UserService(self)
```

4. **Fixes (in order of preference)**: **Restructure dependencies** — extract the shared part into a third module so dependencies form a DAG; put **imports needed only for type hints** under `if TYPE_CHECKING:`; **defer imports** into functions; switch to `import a` and access `a.func` at use time (the attribute is resolved at call time).

5. **Other points**: `if __name__ == "__main__":` distinguishes running directly from being imported; `importlib.reload` doesn't update references already taken via `from x import y`; avoid module names that clash with the standard library (a homegrown `json.py` or `random.py` shadows the stdlib).

**Evolution:**

1. **Namespace packages (PEP 420) and the importlib rewrite of the import system in 3.3**; ModuleSpec introduced in 3.4 (PEP 451).

2. **Startup performance**: `python -X importtime` analyzes import cost; since 3.13 error messages point out when a script shadows a stdlib module; PEP 810 explicit lazy imports (`lazy import`) are planned for 3.15.

**Follow-ups:**

1. **`import a.b` vs `from a import b`**: They bind different names and resolve at different times.
   - **A:** `import a.b` loads a and a.b but binds only a in the current namespace, with `a.b.x` resolved at use time; `from a import b` binds b directly and requires attribute b to exist on a at import time (falling back to importing submodule a.b), so it fails more easily with `ImportError` in circular imports when a is half-initialized, and b won't reflect later rebinding of a.b.

2. **What `__all__` does**: It only affects `from m import *`.
   - **A:** `__all__` only controls which names `from m import *` exports (without it, all names not starting with an underscore), and doesn't stop `import m` or explicit `from m import name`; it also declares the public API, which documentation tools and type checkers use to decide re-exports.

3. **Why avoid side effects in module-level code**: Importing executes it, hurting startup time and test isolation.
   - **A:** Module-level code runs on first import, so side effects (DB connections, reading config, starting threads, network calls) slow down startup and CLI responsiveness, trigger external dependencies as soon as a test imports the module, making mocking and isolation hard, and make import order significant; put them in functions or under `if __name__ == '__main__':` and initialize lazily.

**Key points:**

1. **The sys.modules cache**: Modules execute only once and are registered before executing.

2. **Circular imports expose half-initialized modules**.

3. **Prefer restructuring dependencies**: Then TYPE_CHECKING and deferred imports.

4. **Run in-package modules with `-m`**.

---

### 94. Virtual environments and dependency management: pip, Poetry, uv

**Frequency:** High

**Question:** Why use virtual environments? How do pip, pip-tools, Poetry, and uv differ? How do you make dependencies reproducible across the team and in production?

**Solution:**

1. **What virtual environments do**: They isolate each project's dependencies and avoid conflicts in the global site-packages. `python -m venv .venv` creates a directory with its own `site-packages` and a link to the interpreter; "activating" just modifies `PATH`.

2. **Separate declaration from locking**: `pyproject.toml` declares **direct dependencies and version ranges** (`requests>=2.31`); a **lock file** records exact versions and hashes for the entire dependency tree, guaranteeing reproducibility. Having only a `requirements.txt` without pinned transitive dependencies is the root of "works on my machine".

3. **Tool comparison**:
   - **pip**: An installer with no lock-file management; commonly paired with **pip-tools** (`pip-compile` generates hashed requirements).
   - **Poetry**: Dependency resolution + `poetry.lock` + virtual environments + packaging/publishing, all in one.
   - **uv** (written in Rust): 10–100x faster than pip, pip-compatible, and also manages Python versions, projects (`uv.lock`), tools (`uvx`), and script dependencies — quickly becoming the default for new projects.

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
uv sync --locked          # install strictly from uv.lock; fails if the lock file is stale
uv run pytest
```

4. **Production best practices**: Commit the lock file; install from it in CI and Docker (`--locked`/`--require-hashes`); use a virtual environment or `--target` in containers too, with multi-stage builds; upgrade regularly with Dependabot/Renovate and scan for vulnerabilities with `pip-audit`; applications pin exact versions, while **libraries declare only loose ranges**.

**Evolution:**

1. **setup.py → pyproject.toml**: PEP 518/621 standardized project metadata; 3.12 removed `distutils`.

2. **PEP 668 (externally managed environments)**: Modern Linux distros block pip from installing into the system Python, forcing virtual environments; **PEP 735 dependency groups** (`[dependency-groups]`) and **PEP 751's standard lock file format (`pylock.toml`)** push interoperability between tools.

**Follow-ups:**

1. **Why libraries and applications need different dependency strategies**: Over-pinning in a library causes conflicts downstream.
   - **A:** A library is installed alongside other libraries in the user's environment, so it should declare loose compatible ranges (e.g. `>=2.0,<3`) letting the resolver find a common solution, whereas pinning `==2.1.3` causes unresolvable conflicts; an application is the end of the chain and should lock the full tree with exact versions and hashes in a lock file (`uv.lock`, `poetry.lock`) for reproducible builds.

2. **Diagnosing dependency conflicts**: `pip check`, `uv tree`, `pipdeptree`.
   - **A:** `pip check` reports installed packages with unsatisfied version constraints; `pipdeptree -r -p pkg` or `uv tree --invert --package pkg` shows in reverse who depends on the conflicting package and with what constraints; then fix it by upgrading the upstream package, loosening constraints, or using uv overrides/constraints — uv and poetry's resolvers also explain conflicts at resolve time.

3. **Where conda fits**: Managing non-Python native dependencies (CUDA, MKL).
   - **A:** conda is a language-agnostic binary package and environment manager that can install native non-Python libraries like the CUDA toolkit, MKL, GDAL and compilers with ABI compatibility, which suits scientific and GPU work; pip manages only Python packages (relying on wheels to bundle binaries), so uv/pip is lighter and faster for pure-Python web projects — when mixing, install with conda first, then pip.

**Key points:**

1. **One virtual environment per project**.

2. **Separate declaration from locking**: pyproject declares ranges; the lock file pins versions and hashes.

3. **uv is the modern default**: Fast and all-in-one.

4. **Install from the lock file in production**, and scan for vulnerabilities continuously.

---

### 95. Exception handling best practices

**Frequency:** High

**Question:** What are the best practices for exception handling in Python? What does `raise ... from ...` do? What is an ExceptionGroup?

**Solution:**

1. **Catch only what you can handle**: Catch specific types; avoid bare `except:` (which catches `KeyboardInterrupt` and `SystemExit`) and blanket `except Exception: pass`. Catch, log, and translate into responses centrally at boundary layers (request handlers, job entry points).

2. **Preserve the exception chain**: Use `raise NewError(...) from e` when translating exceptions, so the traceback shows "The above exception was the direct cause..."; `from None` deliberately hides internal details. When you just need to re-raise, use a bare `raise` to keep the original traceback.

```python
class OrderError(Exception):            # domain exception hierarchy
    """Base for order domain errors."""
class PaymentDeclined(OrderError): ...

def charge(order_id: int) -> None:
    try:
        gateway.charge(order_id)
    except TimeoutError as e:
        raise PaymentDeclined(f"order {order_id}: gateway timeout") from e
    else:
        log.info("charged %s", order_id)  # runs only if no exception was raised
    finally:
        metrics.incr("charge.attempt")    # always runs
```

3. **EAFP style**: Python favors "easier to ask forgiveness than permission" (`try: d[k] except KeyError`) over "look before you leap" (LBYL), which has a race between the check and the use under concurrency. But keep `try` blocks small, containing only the statements that can raise that exception.

4. **Custom exception hierarchies**: Define a module/domain base class so callers can catch coarsely or finely; include the necessary context in messages; log full stack traces with `logger.exception()`.

5. **ExceptionGroup and `except*`**: Introduced in 3.11 for raising **multiple unrelated exceptions** at once (e.g. several tasks failing in a `TaskGroup`). `except* ValueError` matches every ValueError in the group and lets the rest propagate. `e.add_note()` attaches extra context to an exception.

**Evolution:**

1. **Exception chaining in Python 3 (PEP 3134)**: Introduced `__cause__`/`__context__` and `raise from`.

2. **`ExceptionGroup`/`except*` (PEP 654) and `add_note` (PEP 678) in 3.11**; since 3.11 tracebacks pinpoint the failing expression (PEP 657); 3.14 allows `except A, B:` without parentheses (PEP 758).

**Follow-ups:**

1. **The danger of return in `finally`**: It swallows the exception being propagated; since 3.14 this emits a `SyntaxWarning` (PEP 765).
   - **A:** A `return` (or `break`/`continue`) in `finally` overrides the try block's return value and silently discards any in-flight exception, including `KeyboardInterrupt`, hiding errors; that's why PEP 765 makes 3.14 emit a `SyntaxWarning`, and `finally` should only do cleanup.

2. **Exceptions vs error codes**: When a `Result`-style return value is the better fit.
   - **A:** When failure is an expected, frequent business outcome the caller must handle (validation errors, not-found, parsing user input), a `Result`/`Optional` or value object carrying the error is more explicit, can be enforced by the type checker, and avoids exception overhead; genuinely exceptional conditions (I/O failures, broken invariants) should still raise, as Python idiom favors EAFP.

3. **Exception performance**: With zero-cost exceptions in 3.11, try blocks themselves cost nothing, but raising and catching are still expensive and shouldn't drive regular control flow on hot paths.
   - **A:** Since 3.11, entering a try block executes no setup instruction — handlers are found via an exception table only when something is raised — so the no-exception path is nearly free; raising still allocates the exception, builds a traceback and unwinds frames, costing over an order of magnitude more than a normal branch, so frequently failing hot-path logic should use `dict.get` or a pre-check (LBYL).

**Key points:**

1. **Catch specific exceptions**: Never swallow them silently.

2. **Preserve causality with `raise from`**.

3. **Keep try blocks small**: Use else/finally to separate responsibilities.

4. **Use ExceptionGroup for multiple exceptions**: The standard approach in concurrent code.

---

### 96. pytest: fixtures, parametrization, and mocking

**Frequency:** High

**Question:** How do you write unit tests with pytest? How do fixture scopes and dependency injection work? What's the most common mistake when mocking?

**Solution:**

1. **pytest basics**: Plain `assert` is enough — assertion rewriting shows detailed diffs on failure; tests are auto-discovered via `test_*.py`/`test_*`; `pytest.raises` asserts exceptions and `pytest.approx` compares floats.

2. **Fixtures**: **Dependency injection by function parameter name**; code before `yield` is setup and code after is teardown; `scope` can be `function` (default)/`class`/`module`/`session`, with wider scopes for expensive resources (DB containers); shared fixtures go in `conftest.py` and apply automatically; built-in fixtures include `tmp_path`, `monkeypatch`, `caplog`, and `capsys`.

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
    # patch where it's used, not where it's defined
    with patch("orders.service.send_email", autospec=True) as send:
        place_order(repo, user_id=1)
    send.assert_called_once_with(1, subject="Order placed")
```

3. **The most common mocking mistake: patching the wrong place**. If `orders/service.py` does `from mailer import send_email`, the name has been copied into the `orders.service` namespace, so you must patch `"orders.service.send_email"`, not `"mailer.send_email"`.

4. **More on mocking**: Use `autospec=True` (or `create_autospec`) so mocks validate signatures — otherwise a misspelled method name still lets the test "pass"; use `AsyncMock` for async functions; mock only external boundaries (network, time, third-party services), never the logic under test; heavy mocking usually signals overly tight coupling.

5. **Tooling**: `pytest-cov` for coverage, `pytest-xdist` for parallel runs, `pytest-asyncio` for coroutines, `hypothesis` for property-based testing, `freezegun`/`time-machine` to freeze time.

**Evolution:**

1. **From unittest to pytest**: The community moved from xUnit-style classes with `setUp`/`tearDown` to function-based tests + fixtures, and pytest became the de facto standard.

2. **`AsyncMock` and `unittest.IsolatedAsyncioTestCase` in 3.8**; pytest 8 improved assertion diffs and collection.

**Follow-ups:**

1. **Fixture scope mismatch**: A session-scoped fixture can't depend on a function-scoped one.
   - **A:** pytest only lets a fixture depend on fixtures of the same or broader scope, otherwise it raises `ScopeMismatch`: a session fixture is created once for the whole run while a function fixture is torn down after each test, so the dependency would go stale; widen the dependency's scope or redesign it as a factory fixture.

2. **monkeypatch vs patch**: The former is a native pytest fixture that undoes changes automatically.
   - **A:** `monkeypatch` is a built-in pytest fixture with `setattr`, `setenv`, `setitem`, `chdir` and so on, undone automatically after the test, but it offers no call assertions; `unittest.mock.patch` works as a decorator or context manager, substitutes a `MagicMock` by default, and supports call verification like `assert_called_with` and `autospec` — with both, patch where the name is looked up.

3. **Testing code that depends on the current time**: Inject a clock or freeze time.
   - **A:** Best is to inject the clock (a `now: Callable[[], datetime]` parameter or a clock object) and pass a fixed value in tests, needing no patching tricks; for legacy code use `freezegun` or `time-machine` to freeze or advance `datetime.now()`/`time.time()` — the latter patches at the C level and is faster and more thorough — and mind time zones.

**Key points:**

1. **Fixtures are dependency injection**: yield handles setup and teardown.

2. **Parametrization** reduces duplicated test code.

3. **Patch where it's used**, and turn on autospec.

4. **Mock only boundaries**: Only external dependencies need test doubles.

---

### 97. Flask vs FastAPI vs Django

**Frequency:** High

**Question:** How do Flask, FastAPI, and Django differ? What are WSGI and ASGI? How would you choose for a new project?

**Solution:**

1. **WSGI vs ASGI**: **WSGI** (PEP 3333) is a synchronous interface — each request occupies a worker thread/process — deployed on gunicorn/uWSGI. **ASGI** is an asynchronous interface supporting `async` handlers, WebSockets, long-lived connections, and HTTP/2, deployed on uvicorn/hypercorn/granian.

2. **Flask**: A micro-framework (WSGI) whose core is just routing, request context, and Jinja2 templates; everything else comes from extensions (Flask-SQLAlchemy, Flask-Login). Flexible and easy to learn, good for small services or projects that want to compose components freely; it has supported `async` views since 2.0, but still runs on WSGI, so each request still occupies a worker.

3. **FastAPI**: Built on Starlette (ASGI) + Pydantic, it **uses type hints** to automatically handle request validation, serialization, and **OpenAPI doc generation**; it has built-in dependency injection (`Depends`) and excellent high-concurrency I/O performance. Suited to API services, microservices, and ML model serving.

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
    return {"sku": order.sku, "qty": order.qty}   # request body validated automatically; /docs generated automatically
```

4. **Django**: A "batteries-included" full-stack framework — ORM and migrations, admin, auth, forms, templates, security middleware (CSRF, XSS protection). Suited to products with complex business logic that need an admin back office and fast delivery; for APIs it's usually paired with Django REST Framework or Django Ninja. ASGI support since 3.0, async ORM interfaces since 4.1.

5. **Choosing**: Pure APIs / high-concurrency I/O / automatic docs → **FastAPI**; content management, internal systems, need for admin and a mature ORM → **Django**; small services, prototypes, heavy customization → **Flask**. Team familiarity and ecosystem often matter more than benchmarks.

**Evolution:**

1. **From sync to async**: The WSGI era (Flask/Django) → ASGI (around 2019) → the rise of FastAPI; Django and Flask have gradually added async support.

2. **Type-driven development**: Pydantic v2 (Rust core) dramatically improved validation performance; type hints became the single source of truth for API contracts and docs.

**Follow-ups:**

1. **`def` vs `async def` routes in FastAPI**: The former run in a thread pool; the latter run on the event loop.
   - **A:** FastAPI (via Starlette) runs plain `def` routes in an AnyIO thread pool (40 threads by default), so blocking libraries are safe there; `async def` routes run directly on the event loop with higher concurrency and lower overhead, but any blocking call inside them (`requests`, sync DB drivers, `time.sleep`) stalls every request on that worker.

2. **N+1 queries in the Django ORM**: The difference between `select_related` and `prefetch_related`.
   - **A:** `select_related` handles foreign-key/one-to-one relations with a SQL JOIN in the same query; `prefetch_related` handles many-to-many and reverse foreign keys with a separate `WHERE id IN (...)` query joined in Python; both turn N+1 queries into 1 or 2, detectable with `django-debug-toolbar` or `assertNumQueries`.

3. **Production deployment**: gunicorn + uvicorn workers, and how to choose the worker count.
   - **A:** Run gunicorn as the process manager with `uvicorn.workers.UvicornWorker` (or a few uvicorn processes per pod in Kubernetes) behind Nginx or a load balancer; the classic rule for sync workers is `2×CPU+1`, while async workers handle lots of concurrency per process so about one per core usually suffices — confirm with load tests and the memory budget.

**Key points:**

1. **WSGI is sync, ASGI is async**.

2. **FastAPI**: Type-driven, automatic validation and docs — great for APIs.

3. **Django**: Full-stack, batteries included — great for complex business domains.

4. **Flask**: Lightweight and flexible; compose extensions as needed.

---

### 98. Serialization: pickle's security risks and alternatives

**Frequency:** Medium

**Question:** What are pickle's security risks? When is pickle acceptable, and when should you use JSON, msgpack, or Protobuf instead?

**Solution:**

1. **How pickle works**: A pickle is a stack-based **instruction stream** executed by a small virtual machine during deserialization; an object can specify via `__reduce__` that it should be rebuilt by "calling some callable with these arguments".

2. **The core risk: deserialization is arbitrary code execution**. A crafted payload can make `pickle.loads` call any function, such as `os.system`. **Never unpickle data from untrusted sources** — including user uploads, network requests, shared caches, and downloaded ML model files.

```python
import pickle, os

class Exploit:
    def __reduce__(self):
        return (os.system, ("echo pwned",))   # runs the command on loads

payload = pickle.dumps(Exploit())
# pickle.loads(payload)   # would run echo pwned — never do this with untrusted data
```

3. **Mitigations**: Use it only on **trusted, internal** data (within a process or between trusted services, local caches, `multiprocessing` IPC); if it must cross a trust boundary, verify integrity with an **HMAC signature**; a custom `Unpickler.find_class` allowlist is only a supplementary measure, not a reliable sandbox. For ML models prefer the **safetensors** format, and use `weights_only=True` with PyTorch's `torch.load` (the default since 2.6).

4. **Other limitations**: The format is tied to Python and can't be used cross-language; it's coupled to class definitions, so old data won't load after a class is renamed or moved; objects like lambdas, generators, locks, and sockets can't be pickled.

5. **Choosing an alternative**: **JSON** — cross-language, readable, safe; good for APIs and config. **msgpack** — binary, more compact and faster. **Protobuf/Avro** — schema-based; good for inter-service communication and long-term storage that must evolve. **msgspec/Pydantic** — add type validation on top of JSON.

**Evolution:**

1. **Protocol versions**: Protocol 4 (3.4) supports very large objects; protocol 5 (3.8, PEP 574) supports out-of-band buffers for zero-copy transfer of large arrays.

2. **Growing security awareness**: Hugging Face championed safetensors; `yaml.load` has a similar risk — use `yaml.safe_load` instead.

**Follow-ups:**

1. **Are `shelve` and `joblib` safe**: Both use pickle underneath and carry the same risk.
   - **A:** No: `shelve` stores values with pickle and `joblib.load` is pickle-based too (as is `torch.load`, which defaults to `weights_only=True` since 2.6), so loading an untrusted file can execute arbitrary code via `__reduce__`; only load files you produced or whose signatures you verify, and exchange models in formats like safetensors or ONNX.

2. **How `copy.deepcopy` relates to pickle**: They share the `__reduce_ex__` protocol.
   - **A:** Without `__copy__`/`__deepcopy__`, `copy.copy`/`deepcopy` call `__reduce_ex__(4)` to get reconstruction info (callable, args, state) and rebuild the object in memory, so customizing `__reduce__` or `__getstate__`/`__setstate__` affects both pickling and copying, and unpicklable objects usually can't be deep-copied either.

3. **Caching Python objects in Redis**: Choose JSON/msgpack, or make sure the cache is read and written only by trusted services.
   - **A:** Prefer data-only formats like JSON, msgpack or protobuf (with explicit serialization via pydantic/dataclasses), so a compromised Redis can't lead to code execution and you get cross-language support and schema evolution; if you must use pickle, restrict Redis to trusted services (network isolation, ACL/auth) and HMAC-sign payloads, verifying before loading.

**Key points:**

1. **pickle.loads equals running code**: Never unpickle untrusted data.

2. **Trusted internal use only**: Sign it or switch formats when crossing boundaries.

3. **Cross-language and long-term storage**: Use schema-based formats like JSON/Protobuf.

4. **Use safetensors for ML models**.

---

### 99. str vs bytes: encodings and Unicode

**Frequency:** Medium

**Question:** What's the difference between `str` and `bytes` in Python 3? What is a `UnicodeDecodeError`, and how do you correctly handle encodings for file and network data?

**Solution:**

1. **Strict separation**: `str` is a **sequence of Unicode code points** (text); `bytes` is a **sequence of bytes** (binary). They can't be mixed implicitly (`"a" + b"a"` raises `TypeError`). Converting between them requires an encoding: `s.encode("utf-8")` / `b.decode("utf-8")`.

2. **The "Unicode sandwich"**: **Decode** to str as early as possible at the input boundary, work only with str internally, and **encode** to bytes as late as possible at the output boundary. File I/O, sockets, subprocess output, and HTTP bodies are all boundaries.

```python
text = "café €5"
data = text.encode("utf-8")
print(len(text), len(data))                 # 7 10: code points vs bytes

with open("data.csv", encoding="utf-8", newline="") as f:   # always specify the encoding explicitly
    rows = f.read()

b"\xff\xfe".decode("utf-8", errors="replace")   # '��', invalid bytes replaced
```

3. **The default-encoding trap**: Without `encoding`, `open()` uses the **platform locale encoding** — possibly cp1252/GBK on Windows — so the same code works on Linux but raises `UnicodeDecodeError` on Windows. **Always pass `encoding="utf-8"` explicitly**.

4. **Error-handling strategies**: `errors="strict"` (default, raises), `"replace"`, `"ignore"`, `"surrogateescape"` (lossless round-tripping of unknown bytes, common for filenames); use `utf-8-sig` for files with a BOM. When comparing user-entered text, mind **Unicode normalization** (`unicodedata.normalize("NFC", s)`) and use `casefold()` for case-insensitive comparison.

5. **Internal representation (PEP 393)**: CPython stores a str compactly at 1, 2, or 4 bytes per character depending on its largest code point, so pure-ASCII strings are very memory-efficient — but a single emoji makes the whole string use 4 bytes per character.

**Evolution:**

1. **The biggest change from Python 2 to 3**: In Python 2, `str` was bytes and `unicode` was text, and implicit conversions caused countless mojibake bugs; Python 3 enforces the separation.

2. **UTF-8 mode**: 3.7 introduced `-X utf8` mode (PEP 540); since 3.10, `EncodingWarning` (PEP 597) can flag `open()` calls without an encoding; **PEP 686 plans to enable UTF-8 mode by default in 3.15**.

**Follow-ups:**

1. **Why can `len("é")` be 1 or 2**: Precomposed characters vs combining character sequences.
   - **A:** `len` counts code points: the precomposed `'\u00e9'` (NFC) is 1 code point, while `'e\u0301'` (e plus a combining acute, NFD) is 2 — they look identical but aren't equal; normalize with `unicodedata.normalize('NFC', s)` before comparing or counting, and use `\X` from the `regex` library to count user-perceived characters (grapheme clusters).

2. **Detecting the encoding of an unknown file**: `charset-normalizer` can only guess; the reliable approach is agreeing on an encoding.
   - **A:** Raw bytes carry no encoding information, so `charset-normalizer`/`chardet` can only make statistical guesses from byte distributions, which fail easily on short text or similar encodings (GBK vs Big5, the Latin family); the reliable approach is to agree on the encoding at the protocol level (UTF-8 everywhere, the HTTP `Content-Type` charset, or a BOM) and pass `encoding=` with an `errors` policy explicitly when reading.

3. **`bytearray` and `memoryview`**: Uses of mutable byte buffers and zero-copy views.
   - **A:** `bytearray` is a mutable byte sequence you can modify and extend in place, good for building or editing binary data and network buffers; `memoryview` is a zero-copy view over any buffer-protocol object (bytes, bytearray, array, NumPy), whose slices don't copy, enabling things like `sock.recv_into(mv[n:])` to fill a preallocated buffer directly.

**Key points:**

1. **str is text, bytes is binary**: They can't be mixed implicitly.

2. **Unicode sandwich**: Encode/decode at the boundaries; work only with str inside.

3. **Always specify the encoding explicitly**.

4. **Normalize before comparing text**: NFC + casefold.

---

### 100. Logging best practices

**Frequency:** Medium

**Question:** Why should production code use `logging` instead of `print`? How do logging's Logger, Handler, and Formatter work together, and what are the common configuration mistakes?

**Solution:**

1. **Why not print**: logging provides **levels** (DEBUG/INFO/WARNING/ERROR/CRITICAL), **configurable destinations** (stderr, files, syslog, remote), consistent formatting (time, module, line number, thread), per-module switches, and lets **library code emit logs while the application decides whether to show them**.

2. **The hierarchy**: `Logger`s form a tree by dotted name (`app.db` is a child of `app`), and records **propagate** up to parent loggers' handlers; a `Handler` decides where output goes and at what level; a `Formatter` decides the format; a `Filter` provides fine-grained filtering or injects context.

```python
import logging, logging.config

log = logging.getLogger(__name__)       # one logger per module, named by package path

logging.config.dictConfig({             # configure once, at the application entry point
    "version": 1,
    "disable_existing_loggers": False,
    "formatters": {"std": {"format": "%(asctime)s %(levelname)s %(name)s: %(message)s"}},
    "handlers": {"console": {"class": "logging.StreamHandler", "formatter": "std"}},
    "root": {"level": "INFO", "handlers": ["console"]},
    "loggers": {"sqlalchemy.engine": {"level": "WARNING"}},
})

user_id = 42
log.info("user %s logged in", user_id)  # lazy formatting: no string building if the level is filtered out
try:
    1 / 0
except ZeroDivisionError:
    log.exception("division failed")    # stack trace attached automatically
```

3. **Common mistakes**: Calling `logging.basicConfig()` or adding handlers in library code (libraries should only add a `NullHandler` and leave configuration to the application); logging via the root logger directly (`logging.info`); using f-strings in log calls, paying for formatting unnecessarily; adding handlers repeatedly, causing duplicate log lines; forgetting `disable_existing_loggers: False` in `dictConfig`, which silently disables loggers created earlier.

4. **Production practice**: Emit **structured JSON logs** to stdout for a collection pipeline (Fluent Bit, Loki, ELK); inject request/trace IDs via `contextvars` + a Filter; for high throughput use `QueueHandler` + `QueueListener` so I/O doesn't block business threads; never log passwords, tokens, or other secrets.

**Evolution:**

1. **`dictConfig` and `QueueHandler` in 3.2**; `basicConfig(force=True)` in 3.8; in 3.12 `QueueHandler` can be configured directly in dictConfig, and `getHandlerByName` was added.

2. **Ecosystem trends**: Structured logging libraries (structlog, loguru) and OpenTelemetry log–trace correlation have become the mainstream observability approach.

**Follow-ups:**

1. **Why `log.info("x=%s", x)` rather than an f-string**: Lazy formatting, plus log aggregation systems group messages by template.
   - **A:** With `%s`-style arguments, formatting happens only if the level is enabled and the record is actually handled, so filtered-out debug logs cost almost nothing, whereas an f-string is always evaluated eagerly; also `record.msg` keeps a constant template, so aggregators like Sentry can group messages by template and treat the arguments as structured fields.

2. **Multiple processes writing to the same file**: Interleaved lines or rotation conflicts — write to stdout per process or funnel through a QueueHandler instead.
   - **A:** Each process holds its own file handle, so writes can interleave, and when one process's `RotatingFileHandler` rotates (renames) the file, others keep writing to the old file or rotate again, losing logs; instead have each process write to stdout/stderr for systemd, Docker or Kubernetes to collect, or send records through a `QueueHandler` to a single process whose `QueueListener` does all the writing.

3. **Changing log levels dynamically in production**: How to adjust a module's log level without restarting the service.
   - **A:** Log levels are mutable at runtime: `logging.getLogger('app.db').setLevel(logging.DEBUG)` takes effect immediately for that logger and its children; trigger it via an admin HTTP endpoint, a signal handler (e.g. SIGUSR1), or by watching a config center/file and calling `logging.config.dictConfig` (with `disable_existing_loggers=False`) — no restart needed.

**Key points:**

1. **`getLogger(__name__)` per module**: Configure centrally at the application entry point.

2. **Libraries add only a NullHandler**: Leave configuration to the application.

3. **Lazy formatting + `log.exception`**: Performance and stack traces both covered.

4. **Use structured logs in production**: And inject request context.

---

<!-- #endregion -->

<!-- #region Angular · 1. Core concepts (101–108) -->

### 101. Components vs directives vs pipes

**Frequency:** High

**Question:** In Angular, what are components, attribute directives, structural directives, and pipes, and what problem is each best suited to solve?

**Solution:**

1. **A component is a directive with a template**: `@Component` is essentially a directive that owns its own view (template + styles). It is the basic building block of the UI; each component creates its own view and change-detection node on its host element.

2. **Attribute directives**: `@Directive` has no template. It attaches to an existing element to change its appearance or behavior (e.g. `ngClass`, a custom `appHighlight`) and manipulates the host via `host` metadata or `ElementRef`/`Renderer2`.

3. **Structural directives**: Add and remove DOM views via `TemplateRef` + `ViewContainerRef` (`*ngIf`, `*ngFor`); the `*` shorthand desugars into an `<ng-template>`. Since v17 most use cases are covered by built-in control flow (`@if/@for`).

4. **Pipes**: `@Pipe` is a pure, function-style transform used in templates (`date`, `currency`, a custom `truncate`). Pipes default to `pure: true`, recomputing only when the input reference changes, so they're effectively memoized.

```ts
@Directive({ selector: '[appHighlight]', host: { '(mouseenter)': 'on.set(true)', '[class.hl]': 'on()' } })
export class HighlightDirective { on = signal(false); }
```

**Evolution:**

1. **Standalone everywhere**: Since v14 all three can be `standalone: true`, and since v19 that is the default — you use them directly in a component's `imports` with no NgModule declaration.

2. **Host directives (v15)**: `hostDirectives` lets you compose multiple directives onto a component, enabling "composition over inheritance" for behavior reuse.

**Follow-ups:**

1. **Can a component have no template?**: No — if there's no template it should be a directive; if you need a view, use a component.
   - **A:** No — `@Component` requires a `template` or `templateUrl`; a component is essentially a directive with a view, so if you only add behavior (attributes, events, styles) to a host element, write a `@Directive`, which is lighter and reusable on any element.

2. **Desugaring `*`**: `*ngIf="x; else tpl"` expands to `<ng-template [ngIf]="x" [ngIfElse]="tpl">` — explain the microsyntax.
   - **A:** `*` is sugar: the compiler wraps the host element in an `<ng-template>` and splits the microsyntax into directive inputs — the first expression binds to `[ngIf]`, `else tpl` gets the directive prefix to become `[ngIfElse]`, and `let x` maps to template context variables; the directive then uses `TemplateRef` + `ViewContainerRef` to decide whether to create the view.

3. **Multiple structural directives on one element**: Why can't the same element have both `*ngIf` and `*ngFor`, and how does `ng-container` solve it?
   - **A:** Each `*` wraps the element in its own `<ng-template>`, so two structural directives would make the nesting order ambiguous (if-then-for or for-then-if), and Angular forbids it; wrap with a DOM-less `<ng-container *ngIf>` to make the nesting explicit — the new `@if`/`@for` blocks nest naturally and avoid the problem entirely.

**Key points:**

1. **Component**: A directive with a view; the basic unit of UI and change detection.

2. **Directive**: Attribute directives change behavior; structural directives change DOM structure.

3. **Pipe**: Pure transform in templates; pure pipes are cached by default.

---

### 102. Lifecycle hook execution order

**Frequency:** High

**Question:** List the Angular component lifecycle hooks in order, and explain what each one is good for.

**Solution:**

1. **Construction**: The `constructor` should only handle dependency injection and field initialization. Inputs haven't been set yet, so don't touch the DOM or inputs here.

2. **Initialization order**: `ngOnChanges` (if there are inputs; first call happens before `ngOnInit`) → `ngOnInit` (once; good for fetching data and input-based setup) → `ngDoCheck` → `ngAfterContentInit` → `ngAfterContentChecked` → `ngAfterViewInit` → `ngAfterViewChecked`.

3. **Every change-detection pass**: Each subsequent CD run fires `ngOnChanges` (when an input reference changes), `ngDoCheck`, `ngAfterContentChecked`, and `ngAfterViewChecked`. The `*Checked` hooks run very often, so keep heavy logic out of them.

4. **Destruction**: `ngOnDestroy` is for cleaning up subscriptions, timers, and event listeners; the modern approach prefers `inject(DestroyRef).onDestroy()` or `takeUntilDestroyed()`.

```ts
export class Demo implements OnChanges, OnInit, AfterViewInit, OnDestroy {
  ngOnChanges(c: SimpleChanges) {} ngOnInit() {} ngAfterViewInit() {} ngOnDestroy() {}
}
```

**Evolution:**

1. **DestroyRef (v16)**: Teardown logic can be registered from any injection context, no longer tied to a class hook, which makes reusable functions easy to write.

2. **afterNextRender / afterEveryRender**: v16–v17 introduced post-render callbacks for safe DOM access (they don't run during SSR); v20 renamed `afterRender` to `afterEveryRender`.

3. **Signal inputs reduce ngOnChanges**: From v17.1+, `input()` combined with `computed`/`effect` reacts to input changes, drastically shrinking the use cases for `ngOnChanges`.

**Follow-ups:**

1. **Parent/child hook order**: Why does the parent's `ngAfterViewInit` run after every child's `ngAfterViewInit`?
   - **A:** Because `ngAfterViewInit` means the component's view and all its child views are fully initialized; Angular processes the view tree depth-first, so children must finish creation and checking before the parent can consider its own view complete, hence the parent's hook runs last.

2. **When ngOnChanges doesn't fire**: When a property inside an input object is mutated (the reference stays the same).
   - **A:** Right — `ngOnChanges` fires only when an input binding's value changes by `===` comparison, and mutating a nested property keeps the same reference, so it doesn't fire; use immutable updates (new objects) or signal inputs with `computed`.

3. **Changing state in ngAfterViewInit**: Why does it trigger `ExpressionChangedAfterItHasBeenCheckedError`?
   - **A:** Because the parent's bindings were already checked in this pass, so changing state then makes dev mode's second verification pass (checkNoChanges) see a different value, violating unidirectional data flow; compute it earlier, derive it with signals/`computed`, or defer to the next cycle (`afterNextRender`, `queueMicrotask`) if necessary.

4. **Hooks under SSR**: Which hooks run on the server, and where should DOM manipulation go?
   - **A:** The constructor, `ngOnChanges`, `ngOnInit`, `ngDoCheck` and the `ngAfterContent*`/`ngAfterView*` hooks all run on the server (and `ngOnDestroy` at request end), but there is no real DOM there; put DOM work in browser-only `afterNextRender`/`afterRender` (or `afterRenderEffect` in v19+), or guard with `isPlatformBrowser`.

**Key points:**

1. **Order**: Changes → Init → DoCheck → Content → View → Destroy.

2. **Initialize in ngOnInit**: The constructor only injects; it doesn't touch inputs or the DOM.

3. **Keep Checked hooks light**: They run on every CD pass.

4. **Clean up with DestroyRef**: `takeUntilDestroyed` is the modern first choice.

---

### 103. The four forms of data binding and how two-way binding works

**Frequency:** High

**Question:** What forms of data binding does Angular offer? What is `[(ngModel)]` two-way binding really doing under the hood?

**Solution:**

1. **Interpolation** `{{ expr }}`: Component → view; converts the expression result to a string and writes it into a text node.

2. **Property binding** `[prop]="expr"`: Component → view; binds to the DOM **property**, not the HTML attribute. To bind an attribute, write `[attr.aria-label]`; there are also `[class.x]` and `[style.width.px]`.

3. **Event binding** `(event)="handler($event)"`: View → component; listens to DOM events or a component `output`.

4. **Two-way binding** `[(x)]`: "Banana in a box" is just syntactic sugar for `[x]="v" (xChange)="v = $event"`. Any custom component with an `x` input and an `xChange` output supports it.

```ts
@Component({ selector: 'app-counter', template: `<button (click)="count.set(count() + 1)">{{ count() }}</button>` })
export class Counter { count = model(0); } // parent: <app-counter [(count)]="n" />
```

**Evolution:**

1. **model() (v17.2)**: A single `model()` signal generates both the input and the `xChange` output, replacing the hand-written `@Input` + `@Output` pair.

2. **Two-way binding to signals**: Since v17.2, `[(count)]="mySignal"` can bind directly to a writable signal; Angular reads and writes it automatically.

**Follow-ups:**

1. **Property vs attribute**: What's the difference between `[value]` and `[attr.value]`, and why does `colspan` need `attr.`?
   - **A:** `[value]` binds the DOM object's property (the live runtime value), while `[attr.value]` calls `setAttribute` on the HTML attribute (the initial value); `colspan` has no same-named DOM property (it's `colSpan`), and many attributes such as ARIA, `colspan` and SVG attributes lack matching properties, so `attr.` is required.

2. **Template expression restrictions**: Why can't templates use chained assignments, `new`, or global variables?
   - **A:** Template expressions are meant to be side-effect free and scoped to the component: change detection re-evaluates them often, so assignments and `new` would cause side effects or fresh references every pass, and the scope is limited to the component instance and template variables (no `window` etc.) to keep them predictable, type-checkable at compile time and SSR-safe.

3. **Custom two-way binding**: Given only `@Input() size` and `@Output() sizeChange`, can you use `[(size)]`?
   - **A:** Yes — `[(size)]` is just sugar for `[size]="x" (sizeChange)="x=$event"`, so any `xxx` input paired with an `xxxChange` output works; in modern code `size = model<number>()` generates both in one line.

**Key points:**

1. **Four forms**: Interpolation, property, event, two-way.

2. **Two-way is sugar**: `[()]` = `[]` + `()Change`.

3. **Bindings target properties**: Attributes need the `attr.` prefix.

---

### 104. Signal-based inputs and outputs: input() / output() / model()

**Frequency:** High

**Question:** What advantages do `input()`, `output()`, and `model()` have over the classic `@Input`/`@Output`?

**Solution:**

1. **input() is a read-only signal**: `name = input<string>()` returns an `InputSignal`, read in templates as `name()`. It can feed directly into `computed`, and changes automatically propagate to dependents — no more `ngOnChanges` or setters.

2. **Required and transforms**: `input.required<User>()` forces the parent to pass a value at compile time; `input(false, { transform: booleanAttribute })` handles attribute-style usage like `<x disabled>`; `alias` renames the input.

3. **output()**: `saved = output<Item>()` returns an `OutputEmitterRef`; call `this.saved.emit(item)`. It no longer depends on RxJS `EventEmitter`, and `outputFromObservable()` turns an Observable into an output.

4. **model()**: A writable input signal — calling `.set()` inside the component also notifies the parent, which suits components that need to work both controlled and uncontrolled.

```ts
export class UserCard {
  user = input.required<User>();
  compact = input(false, { transform: booleanAttribute });
  select = output<string>();
  initials = computed(() => this.user().name.slice(0, 2).toUpperCase());
}
```

**Evolution:**

1. **v16**: `@Input({ required: true, transform })` introduced required inputs and transforms first.

2. **v17.1–v17.3**: `input()`, `model()`, and `output()` landed in turn; all were stable in v19, with an official migration schematic `ng g @angular/core:signal-input-migration`.

**Follow-ups:**

1. **Can you set an input?**: No, `InputSignal` is read-only; if you need internal writability use `model()` or `linkedSignal`.
   - **A:** No — `InputSignal` is read-only because the parent owns that data and a child write would break one-way flow; use `model()` for two-way sync, or `linkedSignal(() => this.value())` for a locally editable copy that resets when the input changes.

2. **Behavior under OnPush**: How does a signal input change precisely mark the component dirty?
   - **A:** The template is a reactive consumer that tracks the signals it reads, so when a signal input changes Angular marks exactly that component's view dirty and schedules change detection, rather than dirtying all ancestors like `markForCheck`, giving OnPush components precise updates.

3. **Versus ngOnChanges**: Why is `computed` cleaner when several inputs feed one derived value?
   - **A:** `computed(() => f(a(), b()))` tracks dependencies automatically, evaluates lazily and memoizes, recomputing correctly when any input changes; `ngOnChanges` forces you to inspect which `SimpleChanges` keys changed, handle the first call and partial inputs manually, scattering and bug-prone logic.

**Key points:**

1. **input() is a read-only signal**: Naturally composes into computed.

2. **required/transform**: Compile-time checking plus type coercion.

3. **output drops RxJS**: Lighter weight.

4. **model is two-way**: Replaces the Input+Output pair.

---

### 105. ViewChild / ContentChild and signal queries

**Frequency:** High

**Question:** What's the difference between `ViewChild` and `ContentChild`? How do the `static` option and the new `viewChild()` signal query work?

**Solution:**

1. **View vs content**: `ViewChild` queries elements/child components in the component's **own template**; `ContentChild` queries content the parent **projects in** via `<ng-content>`.

2. **When results are available**: `ViewChild` results are available after `ngAfterViewInit`, `ContentChild` after `ngAfterContentInit`. `{ static: true }` makes elements that aren't inside `@if/@for` available as early as `ngOnInit`.

3. **The read option**: `@ViewChild('ref', { read: ElementRef })` specifies which token to read — `ElementRef`, `ViewContainerRef`, `TemplateRef`, or a particular directive instance.

4. **Signal queries**: `viewChild()`, `viewChildren()`, `contentChild()`, and `contentChildren()` return signals whose results update automatically as the view changes, so you don't have to worry about hook timing.

```ts
export class Panel {
  input = viewChild.required<ElementRef<HTMLInputElement>>('box');
  tabs = contentChildren(TabComponent);
  count = computed(() => this.tabs().length);
  focus() { this.input().nativeElement.focus(); }
}
```

**Evolution:**

1. **Ivy (v9)**: The semantics of the `static` option were clarified, defaulting to `false`.

2. **Signal queries (v17.2, stable in v19)**: Eliminate `undefined` timing issues; the `required` variants provide non-nullable types.

**Follow-ups:**

1. **Dynamic ViewChildren**: How does the classic `QueryList.changes` differ from a `computed` over a signal query?
   - **A:** `QueryList.changes` is an Observable you must subscribe to and clean up, notifying only after results change; a signal query `viewChildren()` returns `Signal<readonly T[]>`, so you derive with `computed` or read it in templates with automatic dependency tracking and no subscription management.

2. **The descendants option**: `ContentChildren` only queries direct children by default — how do you query deeper?
   - **A:** Pass `{ descendants: true }`, e.g. `contentChildren(Item, { descendants: true })`; the default is direct children only to avoid matching same-type items nested deeper, and even with descendants it never reaches into another component's own view.

3. **Undefined in ngOnInit**: Why it happens and how to fix it.
   - **A:** Dynamic queries (target inside `@if`/`@for` or `static: false`) resolve only after the view is created and checked, so they're `undefined` in `ngOnInit`; access them in `ngAfterViewInit` (or `ngAfterContentInit` for content), use `static: true` if the element always exists, or use signal queries with `computed`/`effect` that react once it's available.

**Key points:**

1. **View queries the own template; Content queries projected content**.

2. **Timing**: Available after AfterViewInit / AfterContentInit.

3. **Signal queries**: Reactive, no timing pitfalls — the first choice for new code.

---

### 106. Content projection: ng-content and ngTemplateOutlet

**Frequency:** Medium

**Question:** How do you implement multi-slot projection with `ng-content`? When must you switch to `ngTemplateOutlet`?

**Solution:**

1. **Single vs multi-slot**: `<ng-content />` projects everything; `<ng-content select="[card-title]" />` splits content into slots by CSS selector, with unmatched content going to the default slot.

2. **Limits of ng-content**: Projected content is **always created and initialized by the parent** — even if it sits inside an `@if` in the child and isn't shown, it's still instantiated. You also can't project it multiple times or create it lazily on a condition.

3. **ngTemplateOutlet**: The parent passes a `TemplateRef`, and the child decides when, how many times, and with what context to render it — true "lazy/repeated/parameterized" projection, commonly used for list-item templates and table cells.

4. **ngProjectAs**: When content is wrapped in an `ng-container`, use `ngProjectAs="[card-title]"` so it matches the intended slot.

```ts
// Child component
itemTpl = contentChild.required<TemplateRef<{ $implicit: Item }>>('item');
// template: @for (i of items(); track i.id) { <ng-container *ngTemplateOutlet="itemTpl(); context: { $implicit: i }" /> }
// Parent: <app-list [items]="data"><ng-template #item let-i>{{ i.name }}</ng-template></app-list>
```

**Evolution:**

1. **Default content (v18)**: You can put fallback content inside the `<ng-content>` tag, shown when nothing is projected.

2. **Pairing with control flow**: Combining v17's `@if/@for` with `ngTemplateOutlet` became the standard pattern for building reusable UI libraries.

**Follow-ups:**

1. **Why conditional projection doesn't work**: With `@if (show) { <ng-content/> }` in the child, what happens to the projected component's lifecycle?
   - **A:** Projected content is created and owned by the parent, so the projected component is instantiated and runs `ngOnInit` etc. regardless of whether the child renders `<ng-content>` — `@if` only controls attaching it to the DOM; for true lazy creation, have the parent pass an `<ng-template>` and the child instantiate it via `ngTemplateOutlet`.

2. **Type-safe context**: How do you use `ngTemplateContextGuard` to type the template context?
   - **A:** Declare a static method on the directive hosting the template, `static ngTemplateContextGuard(dir: MyDir, ctx: unknown): ctx is MyCtx { return true; }`, and the template type checker uses it to narrow context variables like `let-item` to the types in `MyCtx`.

3. **Versus React children/render props**: Which mechanism maps to which?
   - **A:** `<ng-content>` (with `select` for multiple slots) maps to React `children`/named slot props — static content pre-rendered by the parent; `ng-template` + `ngTemplateOutlet` with a context maps to render props, letting the child instantiate it on demand, repeatedly, with arguments.

**Key points:**

1. **ng-content is static projection**: Content is created by the parent.

2. **select for multiple slots**: Based on CSS selectors.

3. **Use templates for lazy/repeated/parameterized rendering**: `ngTemplateOutlet`.

---

### 107. ViewEncapsulation and component style scoping

**Frequency:** Medium

**Question:** How do Angular's three ViewEncapsulation modes isolate styles? How do you use `:host` and `::ng-deep`?

**Solution:**

1. **Emulated (default)**: At compile time Angular adds `_ngcontent-xxx` / `_nghost-xxx` attributes to the component's elements and rewrites CSS selectors to include them, emulating scoping. The styles are still injected globally into `<head>`.

2. **ShadowDom**: Uses the browser's native Shadow DOM for true isolation, but external global styles (e.g. design-system CSS) can't get in either. Best suited to Web Components / Angular Elements.

3. **None**: Styles are left untouched and apply globally — equivalent to writing global CSS, so you rely on naming conventions to avoid collisions.

4. **Selectors**: `:host` targets the host element, `:host(.active)` targets it by host state; `:host-context(.dark)` matches by ancestor; `::ng-deep` pierces into child components (deprecated but with no replacement — always scope it under `:host`).

```ts
@Component({ selector: 'app-card', styles: `:host { display:block } :host(.compact) .body { padding: 4px }`, template: `<div class="body"><ng-content/></div>` })
export class Card {}
```

**Evolution:**

1. **String styles / styleUrl (v17)**: `styles` can be a plain string, and the singular `styleUrl` simplifies the syntax.

2. **CSS variables instead of ng-deep**: Modern design systems expose CSS custom properties as their theming API, reducing the need to pierce encapsulation.

**Follow-ups:**

1. **Why parent styles don't leak into children**: How the attribute-selector mechanism works.
   - **A:** In the default `Emulated` mode the compiler stamps each component's template elements with a unique attribute (e.g. `_ngcontent-abc`) and rewrites its CSS selectors to `.btn[_ngcontent-abc]`; a child's internal elements carry the child's own attribute, so parent styles can't match them (only the child's host element).

2. **Where global styles go**: Precedence and load order of `styles.scss` versus component styles.
   - **A:** Global styles go in `styles.scss` (or the `styles` array in `angular.json`) and ship as a separate stylesheet loaded first in `<head>`; component styles are injected when the component first renders, later and with higher specificity from the attribute selector, so they usually win — prefer CSS custom properties over `::ng-deep` for cross-component overrides.

3. **Icon fonts under ShadowDom**: Why do they break, and how do you fix it?
   - **A:** `@font-face` declared inside a shadow root is ignored and document-level icon classes (like `.fa-xxx`) can't penetrate the shadow boundary, so icons break; declare `@font-face` in global styles and import the icon CSS into the component's `styles`, or switch to SVG icons or `Emulated` encapsulation.

**Key points:**

1. **Emulated by default**: Selector rewriting emulates isolation.

2. **ShadowDom is real isolation**: External styles can't get in either.

3. **Pierce sparingly**: Scope with `:host ::ng-deep`; prefer CSS variables.

---

### 108. Built-in control flow: @if / @for / @switch

**Frequency:** High

**Question:** What does v17's built-in control flow improve over `*ngIf`/`*ngFor`? Why does `@for` require `track`?

**Solution:**

1. **Built into the syntax**: `@if`, `@for`, and `@switch` are compiler-level syntax — no need to import `CommonModule`/`NgIf` — with better type narrowing (`@if (user; as u)`).

2. **Mandatory track in @for**: `track item.id` lets Angular diff the DOM by key instead of rebuilding the whole list; making it mandatory prevents the performance issues caused by forgetting `trackBy`. Backed by a new diffing algorithm, it significantly outperforms `NgFor`.

3. **@empty and context variables**: `@empty` handles empty lists; built-in `$index`, `$first`, `$last`, `$even`, `$count`, and more are available.

4. **@let (v18.1)**: Declares local variables in the template, cutting down on repeated `async` pipes or complex expressions.

```html
@let total = cart().length;
@if (loading()) { <app-spinner /> } @else if (error(); as e) { <p>{{ e }}</p> }
@for (item of items(); track item.id; let i = $index) { <li>{{ i }}. {{ item.name }}</li> } @empty { <li>No data</li> }
@switch (role()) { @case ('admin') { <admin-panel/> } @default { <user-panel/> } }
```

**Evolution:**

1. **Introduced in v17, stable in v18**: `ng g @angular/core:control-flow` provides automated migration.

2. **Structural directives phased out**: Since v20, `*ngIf/*ngFor/*ngSwitch` are deprecated and the official recommendation is to migrate fully to built-in control flow.

**Follow-ups:**

1. **The risk of track $index**: Why does it scramble state when items are inserted or reordered?
   - **A:** `track $index` ties DOM nodes to positions rather than data identity, so on insert or reorder Angular reuses the node at each position and only updates bindings, leaving unbound DOM state (input text, focus, child component state, animations) attached to the wrong row; use `track item.id`.

2. **Relationship to @defer**: Both are block syntax — what different problem does `@defer` solve?
   - **A:** `@if`/`@for` decide what to render at runtime, while `@defer` decides when to load the code: the compiler splits the standalone components/directives/pipes inside into a separate chunk lazily loaded on triggers like `on viewport`/`on idle`/`when`, with `@placeholder`/`@loading`/`@error` sub-blocks.

3. **Are custom structural directives still useful?**: Which scenarios still need `TemplateRef` + `ViewContainerRef`?
   - **A:** Yes — built-in control flow covers conditionals and loops, but reusable view logic still needs custom structural directives: permission directives like `*hasRole`, virtual scrolling with `*cdkVirtualFor`, feature-flag/breakpoint rendering, portals, or rendering a template elsewhere with a custom context.

**Key points:**

1. **Built in, no imports, better types**.

2. **track is required**: Use a stable, unique id.

3. **@empty / @let**: Less template boilerplate.

---

<!-- #endregion -->

<!-- #region Angular · 2. Dependency injection (109–114) -->

### 109. providedIn and tree-shakable services

**Frequency:** High

**Question:** What's the difference between `@Injectable({ providedIn: 'root' })` and registering a service in a `providers` array?

**Solution:**

1. **providedIn: 'root'**: Registers the service in the root environment injector as an app-wide singleton. The key benefit is that it's **tree-shakable** — if nothing injects it, the bundler removes it.

2. **Registering in a providers array**: Registering in `bootstrapApplication`, route `providers`, or component `providers` scopes the service by where it's registered; but the class is explicitly referenced, so it can't be tree-shaken.

3. **Route-level scope**: Registering in a lazy route's `providers: [FeatureStore]` creates a child environment injector for that route — a singleton within the route, isolated from root.

4. **Component-level**: Registering in a component's `providers` gives one instance per component instance; the service's `ngOnDestroy` is called when the component is destroyed. Good for local state.

```ts
@Injectable({ providedIn: 'root' }) export class AuthService {}
export const routes: Routes = [{ path: 'admin', providers: [AdminStore], loadChildren: () => import('./admin.routes') }];
```

**Evolution:**

1. **providedIn introduced in v6**: Replaced centralized registration in `AppModule.providers` and enabled tree-shaking.

2. **'any' and 'platform'**: `providedIn: 'any'` once gave each lazy-loaded module its own instance and has been deprecated since v15; `'platform'` is for sharing across multiple apps.

**Follow-ups:**

1. **Singleton trap in lazy modules**: What happens if you register a root service in a lazy-loaded NgModule's providers?
   - **A:** A lazy module gets its own child injector, so re-registering there creates a second instance that shadows the root singleton, and code inside vs outside the module sees different instances with divergent state; rely on `providedIn: 'root'` alone.

2. **Injecting components into services**: Can a service inject a component, and why or why not?
   - **A:** Generally no — components aren't providers in the environment injector; they live at the element-injector level, which a root service can't see downward; only a service provided in a component's/element's `providers` can inject its host component, and usually you should invert it so components inject services or communicate via callbacks/events.

3. **A service's ngOnDestroy**: When is a root service destroyed?
   - **A:** A root service lives as long as the root environment injector, so its `ngOnDestroy` runs only when the app is destroyed (`appRef.destroy()`, or at the end of each SSR request); component-level providers die with the component, and you can also register cleanup via `inject(DestroyRef).onDestroy()`.

**Key points:**

1. **root + tree-shakable**: The default first choice.

2. **Registration location determines scope and lifetime**.

3. **Route providers**: Feature-level singletons.

---

### 110. The inject() function and injection context

**Frequency:** High

**Question:** What advantages does the `inject()` function have over constructor injection? What is an "injection context," and where does calling `inject()` throw?

**Solution:**

1. **Usage**: `private http = inject(HttpClient)` injects at the field initializer — no constructor parameters, and subclasses don't have to forward arguments through `super(...)`.

2. **Injection context**: You can only call it during construction (constructor, field initializers), inside a provider's `useFactory`, in functional guards/interceptors/resolvers, and within `runInInjectionContext`. Calling it in `ngOnInit`, event callbacks, or `setTimeout` throws `NG0203`.

3. **Composable functions**: You can wrap injection + logic in `injectXxx()` helpers for reuse, similar to React hooks — e.g. `injectQueryParam('id')`.

4. **Options**: `inject(Token, { optional: true, self: true, skipSelf: true, host: true })` correspond to decorators like `@Optional`.

```ts
export function injectRouteParam(name: string) {
  return toSignal(inject(ActivatedRoute).paramMap.pipe(map(p => p.get(name))));
}
export class Detail { id = injectRouteParam('id'); private api = inject(ApiService); }
```

**Evolution:**

1. **Introduced in v14**: It also unlocked a family of functional APIs such as functional guards and interceptors.

2. **Now mainstream**: Official docs and a schematic (`ng g @angular/core:inject`, v19+) recommend migrating to `inject()`; it's also safer with TypeScript's `useDefineForClassFields`.

**Follow-ups:**

1. **Debugging NG0203**: What do you do when you need a service inside an async callback (inject up front, or keep an `Injector` and use `runInInjectionContext`)?
   - **A:** NG0203 means `inject()` was called outside an injection context; inject the service into a field during construction/field initialization and use it in the callback, or if you truly need it later, keep `inject(Injector)` and call `runInInjectionContext(injector, () => inject(X))` there.

2. **Testing impact**: How do you `new` up a class that uses `inject()` in tests?
   - **A:** A bare `new` throws NG0203; get it via `TestBed.inject(MyService)` (overriding dependencies with `providers`), or instantiate it inside `TestBed.runInInjectionContext(() => new MyClass())`.

3. **assertInInjectionContext**: How can custom helpers produce a friendly error?
   - **A:** Call `assertInInjectionContext(injectXxx)` at the start of your custom `injectXxx()` helper so it throws a clear error naming your function instead of an opaque NG0203 from some inner `inject()`; optionally accept an `injector` parameter as an escape hatch.

**Key points:**

1. **Field injection**: More concise and inheritance-friendly.

2. **Only call within an injection context**.

3. **Composable**: Wrap reusable logic in `injectXxx` helpers.

---

### 111. InjectionToken and non-class dependencies

**Frequency:** Medium

**Question:** When do you need an `InjectionToken`? How do you use it to inject a config object or an interface type?

**Solution:**

1. **Why it's needed**: TypeScript interfaces and types don't exist at runtime, so they can't serve as DI tokens, and string tokens collide easily. `InjectionToken<T>` provides a unique, typed token.

2. **Injecting config**: Define `APP_CONFIG = new InjectionToken<AppConfig>('APP_CONFIG')`, provide `{ provide: APP_CONFIG, useValue: {...} }` in `bootstrapApplication`, and consume it with `inject(APP_CONFIG)`.

3. **Built-in factory**: `new InjectionToken('x', { providedIn: 'root', factory: () => ... })` gives the token a default value and makes it tree-shakable; the factory can `inject()` other dependencies.

4. **Abstract classes as tokens**: You can also use an abstract class as a token to "program to an interface," e.g. `{ provide: Logger, useClass: ConsoleLogger }`.

```ts
export const WINDOW = new InjectionToken<Window>('WINDOW', { providedIn: 'root', factory: () => inject(DOCUMENT).defaultView! });
export const API_URL = new InjectionToken<string>('API_URL');
// main.ts: bootstrapApplication(App, { providers: [{ provide: API_URL, useValue: '/api' }] });
```

**Evolution:**

1. **Environment provider functions**: Since v15, libraries tend to expose `provideXxx(config)` functions (returning `EnvironmentProviders`) that carry config via tokens internally, replacing `forRoot()`.

2. **makeEnvironmentProviders**: Ensures such providers can only go into an environment injector and can't be misused on components.

**Follow-ups:**

1. **Abstract class vs InjectionToken**: When is each appropriate?
   - **A:** An abstract class is both token and type contract, ideal for services with swappable implementations (e.g. different `Logger`s) since it exists at runtime; `InjectionToken<T>` suits non-class dependencies like config objects, strings, functions, or interfaces (which vanish at runtime and can't be tokens).

2. **WINDOW under SSR**: Why wrap `window` in a token?
   - **A:** There's no `window` on the server, so direct access throws a ReferenceError; wrapping it in an `InjectionToken` lets you provide the real `window` in the browser and a mock or `null` on the server, and makes code testable and swappable.

3. **Migrating the forRoot pattern**: How do you convert it to `provideXxx()`?
   - **A:** Write a function returning `EnvironmentProviders`, e.g. `provideXxx(config) { return makeEnvironmentProviders([{ provide: XXX_CONFIG, useValue: config }, XxxService]); }`, and call it in `bootstrapApplication`'s `providers`; `makeEnvironmentProviders` also prevents it from being misused in component providers.

**Key points:**

1. **Interfaces can't be tokens**: Use InjectionToken.

2. **factory + providedIn**: Built-in default value and tree-shakable.

3. **Use provideXxx for library config**.

---

### 112. useClass / useValue / useFactory / useExisting

**Frequency:** Medium

**Question:** When is each of the four provider configurations appropriate? What's the difference between `useExisting` and `useClass`?

**Solution:**

1. **useClass**: Swaps in another class as the implementation, e.g. `{ provide: Logger, useClass: environment.prod ? RemoteLogger : ConsoleLogger }` — this **creates a new instance**.

2. **useValue**: Provides a constant, config object, or test mock directly.

3. **useFactory**: For runtime logic or when depending on other services; the factory can call `inject()` (the older style needed `deps: [...]`).

4. **useExisting**: Creates an **alias** for an existing token, so both tokens resolve to the **same instance**; `useClass` would create a second instance — a common source of singleton bugs.

```ts
providers: [
  { provide: Logger, useClass: ConsoleLogger },
  { provide: FEATURE_FLAGS, useFactory: () => inject(ConfigService).flags() },
  { provide: NG_VALUE_ACCESSOR, useExisting: forwardRef(() => RatingInput), multi: true },
]
```

**Evolution:**

1. **inject() in factories**: Since v14 the `deps` array is no longer needed, making factories easier to read.

2. **provideAppInitializer (v19)**: Replaces the `APP_INITIALIZER` + `useFactory` pattern — just pass a function.

**Follow-ups:**

1. **What forwardRef is for**: Why is it needed when `useExisting` references the current class?
   - **A:** When decorator metadata references the class being defined, the class isn't initialized yet (it's in the TDZ/undefined), so `forwardRef(() => MyComp)` defers resolution until runtime — the classic case is `useExisting` for `NG_VALUE_ACCESSOR`.

2. **Double instances from useClass**: Give an example of the problem and the fix.
   - **A:** E.g. `providers: [NewLogger, { provide: OldLogger, useClass: NewLogger }]` creates two `NewLogger` instances, so injecting `OldLogger` vs `NewLogger` yields different objects with unshared state; use `useExisting: NewLogger` so the alias points to the same instance.

3. **Replacing dependencies in tests**: Which approach fits best?
   - **A:** Typically `useValue` with a simple stub or a spy object (`jasmine.createSpyObj`/`jest.fn()`) for easy call assertions; use `useClass` with a Fake class when you need a fuller implementation, and `TestBed.overrideComponent` for component-level providers.

**Key points:**

1. **useClass creates a new instance; useExisting aliases**.

2. **useFactory**: Runtime decisions plus DI.

3. **useValue**: Constants and mocks.

---

### 113. Multi providers: multi: true

**Frequency:** Medium

**Question:** How does the `multi: true` multi-provider mechanism work? Where does Angular use it internally?

**Solution:**

1. **Mechanism**: When the same token is registered multiple times, each with `multi: true`, injecting it yields an **array of all the values** instead of the last registration overriding the earlier ones.

2. **Uses within the framework**: `NG_VALUE_ACCESSOR`, `NG_VALIDATORS` (forms), `HTTP_INTERCEPTORS` (class-based interceptors), `APP_INITIALIZER`, and `ENVIRONMENT_INITIALIZER` are all multi providers, implementing plugin-style extension points.

3. **Custom extension points**: In application code you can define `PLUGINS = new InjectionToken<Plugin[]>('PLUGINS')`, have each feature register its own plugin, and let core logic iterate over them — the open/closed principle in action.

4. **Caveats**: Mixing multi and non-multi registrations for the same token throws; array order follows registration order.

```ts
export const PLUGINS = new InjectionToken<Plugin[]>('PLUGINS');
providers: [{ provide: PLUGINS, useClass: AnalyticsPlugin, multi: true }, { provide: PLUGINS, useClass: AuditPlugin, multi: true }]
// inject(PLUGINS).forEach(p => p.init());
```

**Evolution:**

1. **Functional alternatives**: `withInterceptors([...])` (v15) and `provideAppInitializer(fn)` (v19) wrap multi providers in functional APIs, lowering the cognitive load.

2. **Still multi underneath**: Understanding multi remains key to reading the framework's extension points.

**Follow-ups:**

1. **Ordering**: What determines the execution order of class-based interceptors?
   - **A:** They run in the order registered in `HTTP_INTERCEPTORS` (requests in that order, responses in reverse); functional interceptors follow the `withInterceptors([...])` array order, and when mixed the order follows the feature order passed to `provideHttpClient`.

2. **Adding in a child injector**: Do multi registrations in a child injector merge with the parent's?
   - **A:** No — a multi registration in a child injector creates a new array that shadows the parent's, so the child scope sees only its own values; this is why registering `HTTP_INTERCEPTORS` in a lazy module yields only the local interceptors (and requires re-providing HttpClient).

3. **Custom validators**: Why must `NG_VALIDATORS` be registered with `multi: true`?
   - **A:** Because one element can have multiple validators (`required`, `minlength`, custom), and the forms directive injects `NG_VALIDATORS` expecting an array of all of them to compose; without `multi: true` your registration would replace the built-in ones.

**Key points:**

1. **Same token collected into an array**.

2. **Foundation of the framework's extension points**.

3. **Functional APIs wrap it**.

---

### 114. Environment injector, element injector, and resolution modifiers

**Frequency:** Medium

**Question:** During DI resolution, how do `@Self`, `@SkipSelf`, `@Optional`, and `@Host` change the lookup path? How do `providers` and `viewProviders` differ?

**Solution:**

1. **The two trees, recapped**: Lookup first walks up the element injector tree (component/directive providers), then the environment injector tree (route/root/platform); if nothing is found it throws `NullInjectorError`.

2. **Modifiers**: `self` checks only the current element injector; `skipSelf` skips the current one and starts at the parent (common for "nested same-type services," like a nested menu getting its parent menu); `optional` returns `null` instead of throwing; `host` stops at the host component and doesn't cross the component boundary.

3. **viewProviders**: Visible only to the component's **own view** — projected content (`ng-content`) can't see them; `providers` are visible to both the view and projected content. Used to keep internal implementation from leaking to consumers.

4. **Typical use**: Forms use `ControlContainer` with `{ skipSelf: true }` + `viewProviders` so a child component attaches to the parent form.

```ts
export class TreeNode {
  parent = inject(TreeNode, { optional: true, skipSelf: true });
  depth = (this.parent?.depth ?? -1) + 1;
}
```

**Evolution:**

1. **inject options object (v14)**: `inject(T, { self, skipSelf, optional, host })` replaces parameter decorators.

2. **Route environment injectors**: Since v14+, route `providers` give lazy-loaded standalone routes their own environment injector.

**Follow-ups:**

1. **Debugging NullInjectorError**: How do you tell whether the service is unregistered or registered in the wrong place?
   - **A:** Read the injection path in the error (e.g. `R3InjectorError(Standalone[App])[A -> B -> C]`) to identify the missing token and requester; check for `providedIn` or a `providers` entry, and if registered, verify that level is an ancestor of the requester's injector (not a sibling component or another lazy route) — Angular DevTools' injector tree shows it directly.

2. **@Host and content projection**: Which providers can a directive projected into a component find with `host`?
   - **A:** `host: true` stops resolution at the host component, so a projected directive can find providers on the host component's element injector (and intermediate elements), but not the host's `viewProviders`, because projected content logically belongs to the parent's view, not the host's view.

3. **Why viewProviders prevent leakage**: Give a UI-library scenario.
   - **A:** `viewProviders` are visible only to the component's own template, not to projected content; e.g. a UI library's `Tabs` component provides a private `TabsInternalState` via `viewProviders`, so consumer components projected inside can't accidentally inject it, keeping internals out of the public API.

**Key points:**

1. **Element tree first, then environment tree**.

2. **self/skipSelf/optional/host**: Control the lookup boundary.

3. **viewProviders**: Invisible to projected content.

---

<!-- #endregion -->

<!-- #region Angular · 3. Change detection & signals (115–122) -->

### 115. How Zone.js works and runOutsideAngular

**Frequency:** High

**Question:** How does Zone.js let Angular "automatically" know when to update the view? When do you need `runOutsideAngular`?

**Solution:**

1. **Monkey patching**: At startup Zone.js patches browser async APIs (`setTimeout`, `Promise`, `addEventListener`, XHR, etc.) so every async task runs inside the Angular zone and can be tracked.

2. **Triggering CD**: When the microtask queue drains, `NgZone` emits `onMicrotaskEmpty` and `ApplicationRef.tick()` runs change detection top-down. So the end of any async event triggers a full-tree check.

3. **Performance cost**: High-frequency events (`mousemove`, `scroll`, `requestAnimationFrame`, polling in third-party charting libraries) cause lots of pointless CD.

4. **runOutsideAngular**: Run such logic outside the zone, and when the UI needs to update, call `zone.run()` or just set a signal.

```ts
private zone = inject(NgZone);
pos = signal({ x: 0, y: 0 });
ngAfterViewInit() {
  this.zone.runOutsideAngular(() => document.addEventListener('mousemove', e => this.pos.set({ x: e.x, y: e.y })));
}
```

**Evolution:**

1. **Event coalescing**: `provideZoneChangeDetection({ eventCoalescing: true })` merges multiple CD runs triggered within the same bubbling cycle.

2. **Toward zoneless**: Experimental in v18, stable in v20, and from v21 new projects no longer include Zone.js by default — signals become the main path for update notifications.

**Follow-ups:**

1. **The async/await problem**: Native `async/await` can't be patched — how does the CLI handle it (downleveling to Promises)?
   - **A:** Zone.js can only patch the global `Promise`, and native `async/await` uses the engine's internal Promise, bypassing the patch; so with zones enabled the CLI downlevels `async/await` to generators + Promises via Babel, while zoneless apps can ship native syntax.

2. **CD storms from third-party libraries**: How do you pinpoint them (Angular DevTools Profiler)?
   - **A:** Record with the Angular DevTools Profiler to see each change detection cycle's trigger and cost; if many come from `mousemove`, `scroll`, `requestAnimationFrame` or `setInterval`, use the Chrome Performance call stacks to trace them to the library, then initialize it inside `ngZone.runOutsideAngular` and re-enter the zone or set a signal only when an update is needed.

3. **zone.run vs signals**: Why does setting a signal outside the zone still update the view under zoneless?
   - **A:** Because the signal write itself notifies the scheduler: setting a signal marks the template views that read it dirty and schedules change detection, without relying on zones to intercept async events, so it updates the view inside or outside the zone.

**Key points:**

1. **Patch async APIs → automatic tick**.

2. **Full-tree checks have a cost**.

3. **Move high-frequency events outside the zone**.

---

### 116. markForCheck vs detectChanges under OnPush

**Frequency:** High

**Question:** When is an OnPush component actually checked? What's the difference between `markForCheck()` and `detectChanges()`?

**Solution:**

1. **OnPush triggers**: An input reference changes; an event binding fires in the component's or a child's template; the `async` pipe receives a new value; a signal read in the template changes; or `markForCheck()` is called manually.

2. **markForCheck()**: Marks the current component **and all its ancestors** dirty so they're checked on the **next** `tick` — it doesn't run immediately. This is the standard way to handle external data (manual subscriptions) under OnPush.

3. **detectChanges()**: **Immediately and synchronously** runs CD on the current component and its subtree, dirty or not. Useful outside the zone or when the DOM must reflect changes right away, but overuse leads to redundant checks.

4. **detach/reattach**: `ChangeDetectorRef.detach()` takes the component out of CD entirely, and you call `detectChanges()` yourself as needed — for extremely high-frequency scenarios.

```ts
private cdr = inject(ChangeDetectorRef);
constructor() {
  this.socket.messages$.pipe(takeUntilDestroyed()).subscribe(m => { this.msgs = [...this.msgs, m]; this.cdr.markForCheck(); });
}
```

**Evolution:**

1. **Precise marking with signals**: Since v17, a change to a signal read in a template marks only the current component (ancestors are only marked as "having a dirty child"), enabling localized checks under OnPush.

2. **Zoneless favors OnPush**: Under zoneless, `markForCheck` also schedules CD, and OnPush + signals becomes the default best practice.

**Follow-ups:**

1. **Mutating a property inside an input object**: Why doesn't the OnPush component update?
   - **A:** An OnPush component is checked only when an input reference changes, a template event fires, the `async` pipe/a signal notifies, or it's manually marked; mutating a nested property keeps the reference, so Angular sees no input change and skips it — use immutable updates or signals.

2. **Changing a field in setTimeout**: Will an OnPush component update?
   - **A:** No — `setTimeout` triggers a global change detection pass via the zone, but the OnPush component isn't marked dirty so it's skipped; call `markForCheck()` or make the field a signal, which marks it dirty automatically.

3. **Calling detectChanges in ngOnInit**: What are the risks?
   - **A:** The view may not be fully created and child inputs not yet set, so a synchronous check runs the subtree prematurely, causing redundant checks and wasted work and potentially `ExpressionChangedAfterItHasBeenCheckedError` in dev mode; you rarely need it — rely on normal change detection or use `markForCheck`/signals.

**Key points:**

1. **OnPush checks only on a few triggers**.

2. **markForCheck marks for the next pass; detectChanges runs immediately**.

3. **Signals make OnPush nearly zero mental overhead**.

---

### 117. ExpressionChangedAfterItHasBeenCheckedError

**Frequency:** High

**Question:** Have you run into `ExpressionChangedAfterItHasBeenCheckedError`? Why does it happen, and how do you fix it properly?

**Solution:**

1. **Root cause**: In dev mode, after each CD pass Angular runs an extra "check pass" to verify bound values haven't changed. If something modifies an already-checked parent binding during the pass (e.g. a child's `ngAfterViewInit`, or a getter with side effects), it throws. It signals that **unidirectional data flow has been violated**.

2. **Typical scenarios**: A child modifies parent state in `ngAfterViewInit`; a getter returns a new object or random number each time; a `@ViewChild` result is used in a template binding only after initialization.

3. **Proper fixes**: Move the state computation earlier, into `ngOnInit` or construction; derive it with `computed` instead of assigning in a hook; or update it through a service/signal at an appropriate time.

4. **Workarounds to avoid**: Deferring with `setTimeout`/`Promise.resolve().then()` or calling `detectChanges()` manually just masks the problem and can introduce flicker and extra CD.

```ts
// Wrong: ngAfterViewInit() { this.title = this.child.name; }
// Right: title = computed(() => this.child()?.name ?? ''); child = viewChild(ChildCmp);
```

**Evolution:**

1. **Dev mode only**: Production builds skip the check pass, so the problem is hidden but can still cause an inconsistent view.

2. **Signals make it rarer**: `computed` and signal queries decouple derived state from hook timing; v19+ has a dedicated error for signals written during template evaluation.

**Follow-ups:**

1. **Why production doesn't throw**: What does production mode omit?
   - **A:** Dev mode runs an extra `checkNoChanges` pass after each change detection to verify bindings are stable; production skips it for performance, so nothing throws but the UI may show stale values — the bug is still there.

2. **A getter returning a new array**: Why does it trigger this error?
   - **A:** Each evaluation returns a new array reference, so the verification pass compares by `!==` and sees a change, throwing the error (or causing endless updates in `@for`/input bindings); cache the result or use `computed` so a new array is produced only when dependencies change.

3. **Locating the culprit**: How do you find the offending binding from the error message?
   - **A:** The message gives the binding's previous and current values (e.g. `Previous value: 'false'. Current value: 'true'`) and the binding name, and the dev-mode stack trace points to the component template; search the template for that binding, then find who mutates it after the check (typically a child hook or service callback changing parent state).

**Key points:**

1. **A sign of broken unidirectional data flow**.

2. **Fix the root cause, not with setTimeout**.

3. **Derive state with computed**.

---

### 118. Migrating to zoneless change detection

**Frequency:** Medium

**Question:** What is zoneless Angular? What do you need to watch for when migrating an existing app to zoneless?

**Solution:**

1. **How it works**: Instead of relying on Zone.js to guess "when something might have changed," CD is scheduled by explicit notifications: signal updates, `markForCheck()` (which the `async` pipe calls internally), template events, `ComponentRef.setInput()`, attaching a view, and so on.

2. **Enabling it**: `bootstrapApplication(App, { providers: [provideZonelessChangeDetection()] })`, and remove `zone.js` from `polyfills` in `angular.json`.

3. **Migration checklist**: Make components OnPush + signals wherever possible; replace manual Observable subscriptions with `toSignal` or the `async` pipe; mutating a plain field in `setTimeout` will no longer update the view; drop dependencies on `NgZone.onStable`/`onMicrotaskEmpty`.

4. **Benefits**: Smaller bundles (tens of KB), faster startup, cleaner stack traces, better interop with third-party libraries, and no more pointless CD.

```ts
bootstrapApplication(App, { providers: [provideZonelessChangeDetection(), provideRouter(routes)] });
// In SSR, use PendingTasks to tell the framework async work is still pending
const done = inject(PendingTasks).add(); fetchData().finally(done);
```

**Evolution:**

1. **Experimental in v18**: `provideExperimentalZonelessChangeDetection()`.

2. **Stable in v20**: Renamed to `provideZonelessChangeDetection()`; new projects are zoneless by default from v21.

**Follow-ups:**

1. **Updating tests**: How do `fixture.detectChanges()` and `await fixture.whenStable()` differ under zoneless?
   - **A:** Without zones nothing auto-triggers; `fixture.detectChanges()` just runs one synchronous check and doesn't wait for async work, while `await fixture.whenStable()` lets the real scheduler run — the recommended approach because it mirrors production and exposes missing notifications (no signal/`markForCheck`).

2. **When SSR serializes**: Without zones, how does the framework know the app is "stable"?
   - **A:** Via `PendingTasks`: HttpClient, router navigation, `resource` etc. register pending tasks automatically, and once all complete with no scheduled change detection the app is stable and gets serialized; custom async work must register itself with `inject(PendingTasks).add()` (or `run()`).

3. **Library compatibility**: How do you transition third-party components that depend on zones?
   - **A:** First adopt OnPush + signals everywhere while zones are still on so components stop depending on them, then switch to `provideZonelessChangeDetection()`; for third-party components that still rely on zones, wrap their callbacks to call `markForCheck()` or set a signal, and upgrade or replace the library if needed.

**Key points:**

1. **Explicit notifications replace monkey patching**.

2. **OnPush + signals is the prerequisite**.

3. **Stable in v20, default in v21**.

---

### 119. signal / computed / effect fundamentals

**Frequency:** High

**Question:** What are the semantics of Angular's `signal`, `computed`, and `effect`? How are dependencies tracked?

**Solution:**

1. **signal**: A writable reactive value — read with `count()`, replace with `set()`, or derive from the previous value with `update(fn)`. Equality defaults to `Object.is`; pass `equal` to customize it.

2. **computed**: A read-only derived value, **lazily evaluated and memoized** — it recomputes only when a dependency changed and it's read. Dependencies are **tracked dynamically**: whichever signals were read during the last execution are the dependencies.

3. **effect**: A side effect that runs when dependencies change — at least once, scheduled asynchronously. It must be created in an injection context, is cleaned up automatically when the component/injector is destroyed, and can register cleanup via `onCleanup`.

4. **How tracking works**: When a signal is read, the currently active "consumer" (computed/effect/template) is recorded as a dependent; on write, consumers are notified they're dirty. The push-pull model avoids glitches.

```ts
count = signal(0);
double = computed(() => this.count() * 2);
constructor() { effect(onCleanup => { const id = setInterval(() => console.log(this.double()), 1000); onCleanup(() => clearInterval(id)); }); }
```

**Evolution:**

1. **Preview in v16, stable in v17**: signal/computed became stable; effect stabilized in v20.

2. **Ecosystem growth**: Signal inputs/queries/model (v17+), linkedSignal/resource (v19), and Signal Forms (experimental in v21) extend signals across the whole framework.

**Follow-ups:**

1. **Array push doesn't update**: Why doesn't `items().push(x)` trigger anything, and how should you update it?
   - **A:** Signals detect change with `Object.is`, and `push` mutates in place without calling `set`/`update` and without a new reference, so no consumer is notified; update immutably: `items.update(arr => [...arr, x])`.

2. **Writing signals inside computed**: Why isn't it allowed?
   - **A:** `computed` must be a pure derivation; writing signals inside causes side effects, potential cycles and unpredictable evaluation order, so Angular throws; use `effect` for side effects and `linkedSignal` for a writable derived value.

3. **Versus Vue ref / Solid**: Similarities and differences.
   - **A:** All three are fine-grained reactivity (auto dependency tracking, derivations, effects); Angular `signal()` reads via a function call like Solid's `createSignal` and favors immutable updates, while Vue's `ref` uses `.value` and deep Proxy reactivity on objects; Angular currently re-renders at component-view granularity, whereas Solid updates DOM nodes directly.

**Key points:**

1. **signal is writable, computed is derived and cached, effect is for side effects**.

2. **Dynamic dependency tracking**.

3. **Only immutable updates trigger changes**.

---

### 120. effect use cases and pitfalls

**Frequency:** Medium

**Question:** When should you use `effect`, and when shouldn't you? What is `untracked` for?

**Solution:**

1. **Good use cases**: Syncing to the non-signal world — writing to `localStorage`, logging/analytics, drawing on canvas or driving third-party charts, interacting with imperative DOM APIs.

2. **Anti-pattern**: Using an effect to sync state between signals (when A changes, set B) causes extra scheduling, loops, and hard-to-trace data flow; use `computed` or `linkedSignal` instead.

3. **untracked**: When an effect needs to read a signal **without creating a dependency**, use `untracked(() => this.user())` — e.g. log only when `query` changes, while attaching the current user.

4. **Timing**: Component effects run during change detection, before rendering; for work after the DOM updates, use `afterRenderEffect` or `afterNextRender`.

```ts
constructor() {
  effect(() => {
    const q = this.query();
    untracked(() => this.analytics.track('search', { q, user: this.user().id }));
  });
}
```

**Evolution:**

1. **v19 timing change**: Component effects now run as part of CD, and the `allowSignalWrites` restriction was removed (writing signals is allowed by default, though still officially discouraged).

2. **afterRenderEffect (v19)**: Phased (earlyRead/write/mixedReadWrite/read) post-render side effects that avoid layout thrashing.

**Follow-ups:**

1. **Infinite effect loops**: What happens if an effect reads and writes the same signal?
   - **A:** Reading the signal makes it a dependency, so writing it re-triggers the effect, risking an infinite loop (Angular detects/errors or keeps rerunning); read it with `untracked()` if it needn't be tracked, or express the relation with `computed`/`linkedSignal`.

2. **Creating an effect in ngOnInit**: Why does it throw, and how do you pass an `injector`?
   - **A:** `effect()` needs an injection context to obtain `DestroyRef` and the scheduler, and `ngOnInit` isn't one, so it throws NG0203; create it in the constructor/field initializer, or save `inject(Injector)` and call `effect(fn, { injector: this.injector })`.

3. **Manual teardown**: How do you use the `EffectRef` returned by `effect()`?
   - **A:** An effect is destroyed automatically with its component/injector's `DestroyRef`; to stop it earlier keep the returned ref and call `effectRef.destroy()`, pass `manualCleanup: true` for fully manual lifecycle, and use the `onCleanup` callback parameter for per-run cleanup inside the effect.

**Key points:**

1. **Effects are only for outward side effects**.

2. **Derive state with computed/linkedSignal**.

3. **untracked cuts dependencies**.

---

### 121. toSignal / toObservable: interop between signals and RxJS

**Frequency:** High

**Question:** Will signals replace RxJS? What should you watch for when using `toSignal` and `toObservable`?

**Solution:**

1. **Division of labor**: Signals excel at **synchronous state** (current value, derivations, template binding); RxJS excels at **async event streams** (debouncing, cancelling races, retries, merging sources). They're complementary — convert at the boundary.

2. **toSignal**: Subscribes to an Observable and exposes it as a signal, unsubscribing automatically when the injection context is destroyed. The initial value is `undefined` unless you provide `initialValue` or `requireSync: true` (for synchronously emitting sources like BehaviorSubject). Errors are thrown on read.

3. **toObservable**: Converts a signal to an Observable using an effect internally; it **emits asynchronously** and only emits the settled final value (multiple `set`s in the same turn yield just the last one).

4. **Typical combination**: A search box — signal → `toObservable` → `debounceTime` + `switchMap` → `toSignal` back to the template.

```ts
query = signal('');
results = toSignal(toObservable(this.query).pipe(
  debounceTime(300), distinctUntilChanged(), switchMap(q => this.api.search(q))), { initialValue: [] });
```

**Evolution:**

1. **rxjs-interop in v16**: `@angular/core/rxjs-interop` includes `toSignal`, `toObservable`, and `takeUntilDestroyed`.

2. **resource/rxResource in v19**: First-class APIs for "param signal → async load → result signal," reducing hand-written bridging.

**Follow-ups:**

1. **toSignal in a service**: When does the subscription end if used in a root service?
   - **A:** `toSignal` unsubscribes when the current injection context's `DestroyRef` is destroyed, which in a root service means it lives until the app is destroyed; for infinite streams that's a permanent subscription, so end it earlier with `take`/`takeUntil` on the source or pass an appropriate `injector`.

2. **Each toSignal call subscribes**: Why must you not call it from a template method?
   - **A:** Each `toSignal` call creates a new subscription and signal, and template methods run on every change detection pass, causing endless resubscriptions (duplicate requests, leaks) — plus it requires an injection context and would throw; call it once in a field initializer and read the signal in the template.

3. **Team conventions**: When do you stick with RxJS, and when do you go all-in on signals?
   - **A:** Use signals for synchronous state and view bindings (component state, derived values, inputs); keep RxJS for time-based async event streams — debounced search, race cancellation, WebSockets, complex merging and retries — and bridge at the boundary with `toSignal`/`toObservable` or `rxResource`.

**Key points:**

1. **Signals manage state; RxJS manages event streams**.

2. **toSignal cleans up automatically — mind the initial value**.

3. **toObservable is async and coalesces multiple synchronous writes**.

---

### 122. linkedSignal and resource / httpResource

**Frequency:** Medium

**Question:** What problem does `linkedSignal` solve? How do `resource` / `httpResource` handle async data loading?

**Solution:**

1. **linkedSignal**: A **writable** signal that **resets** when its source changes. Example: a selected item that resets to the first entry when the list changes, but can still be selected manually. It avoids the "sync state with an effect" anti-pattern.

2. **resource**: Declarative async loading — `params` are reactive parameters and `loader` returns a Promise. When params change it automatically aborts the old request (`abortSignal`) and reloads. It exposes `value()`, `status()`, `error()`, `isLoading()`, and `reload()`.

3. **httpResource**: The `HttpClient`-based variant — pass a function returning a URL/request; it goes through the interceptor chain and suits GET-style reads. `rxResource` takes a loader that returns an Observable.

4. **Boundaries**: resource is for reading data, **not for mutations** (POST/PUT); writes still use HttpClient with explicit calls.

```ts
products = input.required<Product[]>();
selected = linkedSignal(() => this.products()[0]);
userId = input.required<string>();
user = httpResource<User>(() => `/api/users/${this.userId()}`);
// Template: @if (user.isLoading()) {...} @else if (user.hasValue()) { {{ user.value().name }} }
```

**Evolution:**

1. **Experimental in v19**: linkedSignal, resource, rxResource; httpResource added in v19.2.

2. **linkedSignal stable in v20**: The resource API renamed `request` to `params` and continues moving toward stable.

**Follow-ups:**

1. **linkedSignal's previous**: How do you keep the selection when it still exists after the source changes?
   - **A:** Use `linkedSignal({ source: this.options, computation: (opts, previous) => opts.find(o => o.id === previous?.value?.id) ?? opts[0] })`; `previous` holds the prior value, so on source change you keep the old selection if it still exists and otherwise fall back to a default.

2. **Race handling**: How does resource keep a stale response from overwriting a newer one?
   - **A:** When `params` (formerly `request`) change, `resource` aborts the previous load via the `abortSignal` passed to the loader and only accepts the latest request's result — `switchMap` semantics — so stale responses can't overwrite newer ones; custom loaders should pass `abortSignal` to `fetch`.

3. **Versus NgRx/TanStack Query**: Differences in caching and deduplication.
   - **A:** `resource`/`httpResource` are per-instance async state primitives with no global cache, request deduplication, staleness/background revalidation or retry policies; TanStack Query provides key-based caching, dedup and stale-while-revalidate, while NgRx offers centralized global state with traceable side effects for cross-page sharing and complex flows.

**Key points:**

1. **linkedSignal**: Writable + resets with its source.

2. **resource**: Declarative async reads with automatic cancellation.

3. **Don't use resource for mutations**.

---

<!-- #endregion -->

<!-- #region Angular · 4. RxJS (123–129) -->

### 123. Observable vs Promise

**Frequency:** High

**Question:** Why does Angular use Observables rather than Promises in APIs like HttpClient? What are the core differences between the two?

**Solution:**

1. **Lazy vs eager**: A Promise executes as soon as it's created; an Observable is **lazy** — no `subscribe`, no request. That's the source of the classic "forgot to subscribe, request never went out" bug.

2. **Single vs multiple values**: A Promise resolves once; an Observable can emit 0..N values, fitting events, WebSockets, and progress updates.

3. **Cancellable**: Unsubscribing aborts the HTTP request (XHR abort), and `switchMap` automatically cancels stale requests; native Promises can't be cancelled.

4. **Operator ecosystem**: Declarative composition via `retry`, `debounceTime`, `combineLatest`, and more, whereas Promises only have `then/all/race`.

```ts
const user = await firstValueFrom(this.http.get<User>('/api/me')); // when you need a Promise
this.http.get('/api/me'); // no request is sent without a subscription
```

**Evolution:**

1. **toPromise deprecated**: RxJS 7 replaced it with `firstValueFrom`/`lastValueFrom`, which have clearer semantics.

2. **Signal-based reads**: v19's `httpResource` lets simple GETs avoid dealing with Observables directly.

**Follow-ups:**

1. **Subscribing to the same http Observable multiple times**: How many requests are sent?
   - **A:** One request per subscription, because `HttpClient` returns a cold Observable that re-executes on every subscribe; to share the result use `shareReplay(1)` or convert to a signal so it's subscribed once.

2. **Are Observables always async?**: What does the synchronous emission of `of(1)` tell you?
   - **A:** No — whether an Observable is async depends on its source, and `of(1)` emits and completes synchronously during `subscribe`; a Promise's `then` always runs asynchronously in a microtask, which is a key difference between them.

3. **When is a Promise a better fit?**: Route guards, one-off initialization, and similar cases.
   - **A:** Single-value, one-shot operations that need no cancellation or composition fit Promises better — loading config in `provideAppInitializer`, one-off checks in guards/resolvers, integrating with `async/await` code; convert with `firstValueFrom`/`lastValueFrom`.

**Key points:**

1. **Lazy, multi-value, cancellable**.

2. **Cold Observables execute on every subscription**.

3. **Use firstValueFrom to convert to a Promise**.

---

### 124. The four Subject types

**Frequency:** High

**Question:** What's the difference between `Subject`, `BehaviorSubject`, `ReplaySubject`, and `AsyncSubject`? How do you choose among them in Angular services?

**Solution:**

1. **Subject**: Multicast with no initial value; late subscribers miss earlier values. Good for an event bus (e.g. "refresh" notifications).

2. **BehaviorSubject**: Requires an initial value and holds the **current value**; new subscribers immediately receive the latest value, and you can call `.getValue()`. The workhorse of classic service-based state management.

3. **ReplaySubject(n, windowTime)**: Buffers the last n values and replays them to new subscribers; no initial value needed. Good for caching recent messages.

4. **AsyncSubject**: Emits only the last value, and only on `complete` — Promise-like and rarely used.

```ts
@Injectable({ providedIn: 'root' })
export class CartService {
  private items$$ = new BehaviorSubject<Item[]>([]);
  readonly items$ = this.items$$.asObservable();
  add(i: Item) { this.items$$.next([...this.items$$.value, i]); }
}
```

**Evolution:**

1. **asObservable encapsulation**: Expose only a read-only stream so outside code can't call `next`.

2. **Signals replacing BehaviorSubject**: From v17+, "hold the current value" scenarios are better served by `signal` + `asReadonly()`, leaving Subjects for pure event streams.

**Follow-ups:**

1. **BehaviorSubject vs signal**: Why are signals better suited to synchronous state?
   - **A:** Signal reads are synchronous with an always-present value, need no subscribe/unsubscribe, support glitch-free `computed` derivation, and drive precise change detection directly; `BehaviorSubject` requires the `async` pipe or manual subscriptions and operator composition for derivation, making it better for async event streams.

2. **ReplaySubject memory**: What happens without a buffer limit?
   - **A:** By default `ReplaySubject` buffers every value, so a long-running stream grows the buffer without bound (a memory leak) and late subscribers receive a flood of stale values; set a `bufferSize` (and optionally `windowTime`).

3. **Subscribing after a Subject completes**: What do you receive?
   - **A:** A plain `Subject` or `BehaviorSubject` delivers just the `complete` notification immediately, a `ReplaySubject` replays its buffered values then completes, and an `AsyncSubject` delivers its last value then completes; if it ended with an error, every type delivers that error.

**Key points:**

1. **Subject has no memory, Behavior holds the current value, Replay keeps history**.

2. **Expose via asObservable**.

3. **Prefer signals for state, Subjects for events**.

---

### 125. switchMap / mergeMap / concatMap / exhaustMap

**Frequency:** High

**Question:** How do the four higher-order mapping operators differ? Give a typical Angular use case for each.

**Solution:**

1. **switchMap**: When a new value arrives it **cancels** the previous inner Observable and keeps only the latest; good for search typeahead and loading details when route params change.

2. **mergeMap**: Runs all inner Observables **in parallel**, with results arriving interleaved; good for independent batch operations (e.g. concurrent uploads). A second argument caps concurrency.

3. **concatMap**: **Queues them serially** — the next runs only after the previous completes, preserving order; good for ordered saves and queued writes.

4. **exhaustMap**: **Ignores** new values while an inner Observable is in flight; good for login buttons that must not double-submit and for token refresh.

```ts
save$ = new Subject<Form>();
constructor() {
  this.save$.pipe(exhaustMap(f => this.api.save(f)), takeUntilDestroyed()).subscribe();
  this.route.paramMap.pipe(switchMap(p => this.api.get(p.get('id')!))).subscribe(d => this.data.set(d));
}
```

**Evolution:**

1. **RxJS 7**: The `flatMap` alias was removed in favor of `mergeMap`.

2. **The signal era**: `resource` has built-in "cancel the old request when params change," i.e. switchMap semantics, but complex race strategies still need RxJS.

**Follow-ups:**

1. **switchMap for saves**: Why can it lose data?
   - **A:** `switchMap` cancels the previous inner Observable when a new value arrives, so an earlier save may be aborted mid-flight or its outcome lost even if it reached the server; use `concatMap` (preserves order) or `exhaustMap` (ignores repeat submits) for saves.

2. **Capping mergeMap concurrency**: How do you limit it to at most 3 concurrent requests?
   - **A:** `mergeMap` takes a concurrency limit as its second argument: `mergeMap(id => this.http.get(url(id)), 3)`; extra inner Observables queue until a slot frees, ideal for throttling batch requests.

3. **exhaustMap vs a disabled button**: Pros and cons of each.
   - **A:** `exhaustMap` drops repeats at the stream level while a request is in flight — robust and covering every trigger (shortcuts, multiple buttons) but invisible to the user; a `disabled` button gives clear visual feedback but depends on correct state management and only guards that button — combine both.

**Key points:**

1. **switch cancels the old, merge runs in parallel, concat queues, exhaust ignores the new**.

2. **switch for reads, concat/exhaust for writes**.

3. **The wrong choice causes races or data loss**.

---

### 126. Unsubscribing and memory leaks: takeUntilDestroyed

**Frequency:** High

**Question:** Which subscriptions in Angular need manual unsubscription? What advantages does `takeUntilDestroyed` have over the classic `takeUntil(destroy$)`?

**Solution:**

1. **Needs unsubscribing**: Infinite streams — `interval`, `fromEvent`, Store/Subject state streams, `valueChanges`, WebSockets. Callbacks that keep firing after the component is destroyed leak memory and touch a destroyed view.

2. **Usually doesn't**: `HttpClient` requests (they complete), `ActivatedRoute` observables (the router cleans them up), and the `async` pipe and `toSignal` (managed automatically). Still, cancelling an in-flight HTTP request when leaving the page avoids pointless callbacks.

3. **takeUntilDestroyed()**: In an injection context it picks up `DestroyRef` automatically — no `destroy$` Subject or `ngOnDestroy` needed. Elsewhere, pass in a `destroyRef`.

4. **Operator placement**: Put it last in the `pipe`, so inner subscriptions from a later `switchMap` and the like can't escape.

```ts
private destroyRef = inject(DestroyRef);
constructor() { interval(1000).pipe(takeUntilDestroyed()).subscribe(t => this.tick.set(t)); }
ngOnInit() { this.form.valueChanges.pipe(takeUntilDestroyed(this.destroyRef)).subscribe(v => this.save(v)); }
```

**Evolution:**

1. **DestroyRef + takeUntilDestroyed in v16**: Replaced the `destroy$` boilerplate.

2. **Declarative first**: The `async` pipe and `toSignal` mean most components never need a manual `subscribe` at all.

**Follow-ups:**

1. **Misplaced takeUntil**: What happens if it's placed before switchMap?
   - **A:** `takeUntil` only completes what's upstream of it, so if placed before `switchMap`, the outer source stops on destroy but an already-created inner Observable (polling, WebSocket) keeps running and leaks; put `takeUntil`/`takeUntilDestroyed` last in the pipe.

2. **Subscriptions in services**: When do subscriptions in a root service need cleanup?
   - **A:** A root service lives as long as the app, so app-wide long-lived subscriptions usually need no cleanup; but if the service subscribes per caller (e.g. subscribing to an infinite stream inside a method) they accumulate and leak, so let callers own them by returning Observables, and clean up on app destroy under SSR.

3. **Hunting leaks**: How do you spot detached DOM nodes in a Chrome Memory heap snapshot?
   - **A:** Navigate into and out of the suspect page several times, take a heap snapshot in the Memory panel, filter by `Detached`, and inspect the detached nodes' Retainers chain — if a subscription callback, event listener or component instance holds them, that's the leak; comparing two snapshots makes the growth obvious.

**Key points:**

1. **Infinite streams must be unsubscribed**.

2. **Put takeUntilDestroyed last**.

3. **Prefer declarative subscriptions**.

---

### 127. The async pipe

**Frequency:** Medium

**Question:** What does the `async` pipe do? Why is it considered the perfect partner for OnPush components?

**Solution:**

1. **Automatic subscribe/unsubscribe**: Subscribes to the Observable/Promise when the view is created and unsubscribes automatically when the component is destroyed or the reference changes, eliminating leaks.

2. **Triggers updates**: Calls `markForCheck()` internally on every new emission, so OnPush components need no manual handling.

3. **Avoiding multiple subscriptions**: Using `| async` on the same cold Observable several times in a template subscribes several times (multiple requests); use `@if (data$ | async; as data)` or `@let` to subscribe once.

4. **Initial value is null**: Before the first emission it returns `null`, so the template must handle the empty state.

```html
@let user = user$ | async;
@if (user) { <h2>{{ user.name }}</h2> <p>{{ user.email }}</p> } @else { <app-skeleton /> }
```

**Evolution:**

1. **@let (v18.1)**: Solves the old problem of reusing one async result in several places, replacing the `*ngIf="x$ | async as x"` trick.

2. **Competition from toSignal**: New code increasingly uses `toSignal`, reading `user()` directly in the template, and the type no longer carries a `null` union (with `initialValue`).

**Follow-ups:**

1. **A method returning an Observable**: Why does `getData() | async` fire requests endlessly?
   - **A:** Every change detection pass calls `getData()` and gets a new Observable, so the `async` pipe unsubscribes from the old one and subscribes to the new one, firing a new request whose response triggers another pass — a loop; store the Observable in a field or use a signal.

2. **Error handling**: What happens when the async pipe hits an error?
   - **A:** The `async` pipe doesn't handle errors — it rethrows to the `ErrorHandler`, the stream terminates, and the view stays on the last value; use `catchError` on the source to map it into a displayable error state.

3. **async vs toSignal**: When is each appropriate?
   - **A:** The `async` pipe suits consuming an Observable only in the template, with subscription tied to the view; `toSignal` suits cases where you need the current value in TS, `computed` derivations or multiple consumers, and fits zoneless naturally — it's generally preferred in new code.

**Key points:**

1. **Automatic subscription and cleanup**.

2. **Calls markForCheck internally**: OnPush-friendly.

3. **Avoid multiple async pipes on the same stream**.

---

### 128. RxJS error handling and retries

**Frequency:** Medium

**Question:** How do you handle HTTP errors gracefully in RxJS and implement retries with backoff? Why does an error "kill" a stream?

**Solution:**

1. **Errors terminate**: Once an Observable emits `error` it's done, and no further values arrive. If the error hits the outer stream (e.g. a `fromEvent` click stream), the whole interaction stops working.

2. **Where catchError goes**: Put `catchError` on the inner Observable **inside** `switchMap`, returning a fallback (`of(null)` or `EMPTY`), so the outer stream stays alive.

3. **Retry config**: RxJS 7's `retry({ count: 3, delay: (err, i) => timer(2 ** i * 500) })` implements exponential backoff, and you can decide whether to retry based on status code (don't retry 4xx).

4. **Layering**: Interceptors handle global concerns (redirect to login on 401, notifications); components handle local UI fallbacks.

```ts
search$.pipe(switchMap(q => this.api.search(q).pipe(
  retry({ count: 2, delay: (e: HttpErrorResponse, i) => e.status >= 500 ? timer(i * 1000) : throwError(() => e) }),
  catchError(() => { this.error.set('Search failed'); return of([]); }))))
```

**Evolution:**

1. **retryWhen deprecated**: RxJS 7 replaces it with `retry`'s config object.

2. **resource's error()**: Signal-based loading APIs expose errors as state, so templates can just use `@if (res.error())`.

**Follow-ups:**

1. **catchError on the outer stream**: What are the consequences?
   - **A:** The error terminates the outer stream and the replacement from `catchError` completes it, so subsequent events (search input, clicks) are no longer handled; put `catchError` inside the inner Observable of `switchMap` etc. so only that single request fails.

2. **Retrying non-idempotent requests**: What are the risks of retrying a POST?
   - **A:** POST isn't idempotent — the server may have processed it and only the response timed out or was lost, so a retry can double-charge or duplicate an order; retry only GETs or requests carrying an idempotency key, and only on network errors/5xx.

3. **finalize**: How do you guarantee the loading state is always reset?
   - **A:** Use `finalize(() => this.loading.set(false))` in the pipe — it runs on completion, error, or unsubscription, so it's more reliable than resetting in `next`/`error` callbacks and covers `switchMap` cancellations too.

**Key points:**

1. **Errors terminate the stream**.

2. **Put catchError on the inner stream**.

3. **Retry with backoff, distinguishing status codes**.

---

### 129. Cold vs hot Observables and shareReplay

**Frequency:** Medium

**Question:** What's the difference between cold and hot Observables? How do you cache HTTP results with `shareReplay`, and what are the pitfalls?

**Solution:**

1. **Cold**: Each subscriber triggers its own producer execution — e.g. `HttpClient` requests, `of`, `interval`. Two subscriptions mean two requests.

2. **Hot**: The producer exists independently of subscriptions and is shared by all subscribers — e.g. `Subject`, `fromEvent`, router events; late subscribers miss earlier values.

3. **shareReplay**: Turns a cold stream hot and caches the last n values; commonly used to cache config/lookup data: `shareReplay({ bufferSize: 1, refCount: true })`.

4. **Pitfalls**: With `refCount: false` (the default), the source isn't torn down even after all subscribers unsubscribe, which can leak; errors aren't cached (it resubscribes); and there's no invalidation, so pair it with a refresh Subject.

```ts
@Injectable({ providedIn: 'root' })
export class ConfigService {
  readonly config$ = inject(HttpClient).get<Config>('/api/config').pipe(shareReplay({ bufferSize: 1, refCount: false }));
}
```

**Evolution:**

1. **Configurable share**: RxJS 7's `share({ connector, resetOnRefCountZero })` unifies multicasting config, replacing deprecated operators like `publish`/`refCount`.

2. **Signal caching**: Holding a one-time load result in a service via `toSignal` or `resource` also achieves sharing.

**Follow-ups:**

1. **refCount true vs false**: One-off config vs live streams.
   - **A:** `refCount: false` (the default) keeps the source subscription and cache even with zero subscribers, good for one-off config that should be cached globally; `refCount: true` unsubscribes from the source when subscribers drop to zero, good for live streams like WebSockets or polling to avoid leaks and idle connections.

2. **Cache invalidation**: How do you implement a "manual refresh"?
   - **A:** Drive it with a refresh trigger: `refresh$ = new BehaviorSubject<void>(undefined); data$ = refresh$.pipe(switchMap(() => http.get(url)), shareReplay(1))`, and calling `refresh$.next()` refetches and updates the cache; with signals, just use `resource.reload()`.

3. **share vs shareReplay**: What's the difference?
   - **A:** `share()` only multicasts without caching, so late subscribers miss past values, and it resets when subscribers drop to zero; `shareReplay(n)` also replays the last n values to late subscribers and by default keeps the source subscription alive after subscribers reach zero.

**Key points:**

1. **Cold streams run per subscription; hot streams are shared**.

2. **shareReplay caches the latest values**.

3. **Mind refCount and invalidation strategy**.

---

<!-- #endregion -->

<!-- #region Angular · 5. Routing & forms (130–138) -->

### 130. Lazy-loading routes: loadComponent / loadChildren

**Frequency:** High

**Question:** How do you configure lazy-loaded routes in the standalone era? How does lazy loading affect bundles and dependency injection?

**Solution:**

1. **loadComponent**: Lazy-loads a single standalone component: `{ path: 'about', loadComponent: () => import('./about').then(m => m.About) }`; if the component is a `default export`, you can drop the `.then`.

2. **loadChildren**: Lazy-loads a set of child routes (a file exporting a `Routes` array), replacing the old lazy-loaded NgModule.

3. **Code splitting**: The builder emits a separate chunk for each dynamic `import()`; the initial load only fetches the main bundle, and the rest is pulled on navigation. Shared dependencies are extracted into common chunks.

4. **DI impact**: A lazy route with `providers` creates a child environment injector, isolating its service instances from root.

```ts
export const routes: Routes = [
  { path: '', loadComponent: () => import('./home/home') },
  { path: 'admin', canMatch: [adminGuard], providers: [AdminApi], loadChildren: () => import('./admin/admin.routes') },
];
bootstrapApplication(App, { providers: [provideRouter(routes, withComponentInputBinding())] });
```

**Evolution:**

1. **loadComponent in v14**: Standalone components can be lazy-loaded directly, without a wrapper module.

2. **provideRouter + default exports in v15**: Functional router configuration and default-export support simplify setup.

3. **@defer as a complement**: Beyond route-level splitting, v17's `@defer` provides component-level lazy loading.

**Follow-ups:**

1. **canMatch vs canActivate**: Why does `canMatch` avoid downloading the chunk when the user lacks permission?
   - **A:** `canMatch` runs during route matching, and returning false makes the route a non-match, so the router never calls `loadComponent`/`loadChildren` and the chunk isn't downloaded (and matching can fall through to other routes); `canActivate` only runs after matching and loading.

2. **Chunk naming**: How do you identify each route's chunk in the build output?
   - **A:** Dev builds enable `namedChunks` by default, so filenames include the source name (e.g. `chunk-admin-routes-XXXX.js`); for production enable `namedChunks` in `angular.json`, or run `ng build --stats-json` and inspect chunks with an esbuild bundle analyzer or source-map-explorer.

3. **Lazy-load failures**: How do you handle 404s for old chunks after deploying a new version?
   - **A:** Old pages reference hashed chunks deleted by the new deployment, causing `ChunkLoadError`; keep previous versions' assets on the server for a while, and on the client detect failures via `SwUpdate.versionUpdates` or a global `ErrorHandler`/router `NavigationError` to prompt a refresh or auto `location.reload()`.

**Key points:**

1. **loadComponent for a single component, loadChildren for child routes**.

2. **One chunk per import()**.

3. **Route providers create a child injector**.

---

### 131. Functional route guards

**Frequency:** High

**Question:** What route guards does Angular offer? How do you write a functional guard, and what's the benefit of returning a `UrlTree`?

**Solution:**

1. **Guard types**: `canActivate` (can you enter), `canActivateChild`, `canDeactivate` (can you leave — e.g. an unsaved-changes prompt), `canMatch` (whether the route participates in matching; useful for loading different components by role), and `resolve` (prefetch data).

2. **Functional style**: `CanActivateFn = (route, state) => ...`, using `inject()` for services inside; it can return `boolean | UrlTree | RedirectCommand` or an Observable/Promise of those.

3. **Returning a UrlTree**: Better than calling `router.navigate()` and returning `false` — the router handles the redirect itself, avoiding races and duplicate navigations.

4. **Parameterizable**: A guard factory like `roleGuard('admin')` returns a `CanActivateFn`, making guards highly reusable.

```ts
export const authGuard: CanActivateFn = (_r, state) => {
  const auth = inject(AuthService);
  return auth.isLoggedIn() ? true : inject(Router).createUrlTree(['/login'], { queryParams: { returnUrl: state.url } });
};
export const roleGuard = (role: string): CanMatchFn => () => inject(AuthService).hasRole(role);
```

**Evolution:**

1. **Functional guards in v14.2/v15**: Officially recommended since v15.2; class-based guards can be adapted with `mapToCanActivate`.

2. **RedirectCommand (v18)**: Guards can return a redirect carrying navigation options (e.g. `skipLocationChange`).

**Follow-ups:**

1. **Implementing canDeactivate**: How do you prompt about unsaved changes?
   - **A:** Define a `CanDeactivateFn<HasUnsaved>`: `(component) => component.hasUnsavedChanges() ? confirm('Discard unsaved changes?') : true`, or return an Observable/Promise from a custom dialog; tab close/refresh additionally needs a `beforeunload` listener.

2. **Guard execution order**: Do multiple guards run in parallel or serially?
   - **A:** Multiple guards on the same route run concurrently, but the router resolves results in declaration order, so an earlier guard's `false`/`UrlTree` takes precedence; for strict sequencing (auth then permissions) combine them into one guard or orchestrate with `concatMap` inside it.

3. **Are guards a security measure?**: Why must the backend still enforce authorization?
   - **A:** No — guards run on the client, where users can modify the JS or call the API directly, so they're only UX-level navigation control; real authorization must be enforced by the backend on every API request.

**Key points:**

1. **Five guard types, each with its own job**.

2. **Functional + inject is the modern style**.

3. **Return a UrlTree to redirect**.

---

### 132. Resolvers and binding route data to inputs

**Frequency:** Medium

**Question:** What problem do resolvers solve, and what are their drawbacks? How does `withComponentInputBinding` simplify getting route data?

**Solution:**

1. **Resolvers**: Prefetch data before the navigation activates, rendering the component only once the data is ready, so the page never shows an empty state. The functional form is `ResolveFn<T>`.

2. **Drawbacks**: Until the resolver finishes, the page "hangs" without navigating and the user gets no feedback; failed requests must be handled inside the resolver or the navigation is cancelled. For slow endpoints, consider loading inside the component and showing a skeleton.

3. **withComponentInputBinding()**: Automatically binds route params, query params, `data`, and resolver results to same-named `input()`s on the component, so it doesn't need to inject `ActivatedRoute`.

4. **Global loading indicator**: Listen to `NavigationStart/End` on `Router.events` to show a top progress bar, softening the resolver wait.

```ts
export const productResolver: ResolveFn<Product> = route => inject(ProductApi).get(route.paramMap.get('id')!);
// { path: 'product/:id', component: ProductPage, resolve: { product: productResolver } }
export class ProductPage { id = input.required<string>(); product = input.required<Product>(); }
```

**Evolution:**

1. **Input binding in v16**: `withComponentInputBinding` was introduced, and it's even cleaner with signal inputs (v17.1).

2. **Trend**: More teams load in the component with `resource`/`httpResource` plus route-param inputs instead of resolvers.

**Follow-ups:**

1. **Resolver errors**: How do you redirect to an error page?
   - **A:** Catch it with `catchError` in the resolver and return a `RedirectCommand` (v18+), e.g. `return of(new RedirectCommand(router.parseUrl('/error')))`, or return `EMPTY` to cancel and navigate manually; you can also centralize this with `withNavigationErrorHandler`.

2. **Param changes**: Does the resolver rerun when only the params of the same route change (`runGuardsAndResolvers`)?
   - **A:** Yes — the default `runGuardsAndResolvers: 'paramsChange'` reruns resolvers when path params change (the component instance is reused), but not for query-param-only changes; set it to `'paramsOrQueryParamsChange'`, `'always'`, or a custom function as needed.

3. **Input name collisions**: When a route param and a query param share a name, which wins?
   - **A:** `withComponentInputBinding()` merges by precedence: resolved/static route `data` beats path params, and path params beat query params, so a same-named path param overrides the query param; avoid name collisions to prevent ambiguity.

**Key points:**

1. **Resolvers prefetch but block navigation**.

2. **Input binding removes the need to inject ActivatedRoute**.

3. **Prefer skeletons for slow requests**.

---

### 133. Ways to read route parameters

**Frequency:** Medium

**Question:** Route parameters can be read via `snapshot`, the `paramMap` Observable, or input binding. When is each appropriate?

**Solution:**

1. **snapshot**: `route.snapshot.paramMap.get('id')` reads once. If the component is **reused** (e.g. navigating from `/user/1` to `/user/2` with the same route config), it isn't recreated and the snapshot doesn't update — a common bug.

2. **paramMap Observable**: `route.paramMap.pipe(switchMap(...))` reacts to param changes within the same component instance and cancels stale requests automatically.

3. **Input binding**: With `withComponentInputBinding()` enabled, use `id = input<string>()`; the signal updates automatically when the param changes. The most concise option.

4. **Other sources**: `queryParamMap` (query params), `fragment`, `data` (static data); parent route params require `paramsInheritanceStrategy: 'always'` or accessing `route.parent`.

```ts
id = input.required<string>();             // Option 3
user = httpResource<User>(() => `/api/users/${this.id()}`);
// Option 2: inject(ActivatedRoute).paramMap.pipe(map(p => p.get('id')), switchMap(...))
```

**Evolution:**

1. **params → paramMap (v4)**: `ParamMap` provides `get/getAll/has`, handling multi-value params more safely.

2. **Input binding in v16**: Route params become part of the component's API, making testing easier.

**Follow-ups:**

1. **Component reuse**: How do you verify whether the component is recreated when switching params on the same route?
   - **A:** Log (or set a DevTools breakpoint) in the constructor or `ngOnInit`/`ngOnDestroy`; if they don't fire again when switching params, the component was reused — the default router reuses it when only params change on the same route config, so subscribe to `paramMap` or use signal inputs to react.

2. **Custom RouteReuseStrategy**: When would you need one?
   - **A:** When you need to cache page state — e.g. returning from detail to a list while keeping scroll position, filters and loaded data (keep-alive style), or tab-style navigation without rebuilding components — or conversely to force recreation on param changes; mind memory management of detached views.

3. **Updating query params**: How do you change a single query param while preserving the rest (`queryParamsHandling: 'merge'`)?
   - **A:** Call `router.navigate([], { relativeTo: this.route, queryParams: { page: 2 }, queryParamsHandling: 'merge' })`; `merge` combines new values with existing query params, passing `null` removes one, and `replaceUrl: true` avoids polluting history.

**Key points:**

1. **snapshot doesn't react when the component is reused**.

2. **Observables or input binding react to changes**.

3. **Parent params need an inheritance strategy**.

---

### 134. Preloading strategies

**Frequency:** Low

**Question:** What preloading strategies does the Angular router offer? How do you preload only routes marked as important?

**Solution:**

1. **NoPreloading (default)**: Lazy routes are downloaded only when visited.

2. **PreloadAllModules**: After the initial render, preloads all lazy routes when idle. Fine for small-to-medium apps, but in large apps it wastes bandwidth and hurts mobile users.

3. **Custom strategy**: Implement `PreloadingStrategy.preload(route, load)` and decide based on `route.data?.preload` or network conditions (`navigator.connection.saveData`).

4. **Notes**: Routes rejected by `canMatch` aren't preloaded; preloading only downloads code and doesn't instantiate components.

```ts
@Injectable({ providedIn: 'root' })
export class SelectivePreload implements PreloadingStrategy {
  preload(route: Route, load: () => Observable<unknown>) { return route.data?.['preload'] ? load() : of(null); }
}
provideRouter(routes, withPreloading(SelectivePreload));
```

**Evolution:**

1. **withPreloading (v14+)**: Part of the functional router configuration.

2. **@defer prefetching**: v17's `@defer (on viewport; prefetch on idle)` offers component-level prefetch granularity; the community `ngx-quicklink` preloads based on link visibility.

**Follow-ups:**

1. **Preloading and SSR**: Does preloading happen during server-side rendering?
   - **A:** No — preloading is triggered by the router in the browser after navigation completes, and the server only renders the chunks needed for the current route; strategies like `PreloadAllModules` effectively don't run during SSR and begin after client hydration.

2. **Behavior-driven**: How do you preload on mouse hover?
   - **A:** Implement a custom `PreloadingStrategy` that keeps a set of routes to preload, and have a link directive mark the route and call its `load()` on `mouseenter`; alternatively use `ngx-quicklink` (viewport-based) or call `import()` on hover to prefetch the chunk.

3. **Measurement**: How do you evaluate the benefit of preloading?
   - **A:** Compare route-transition latency (INP, navigation-to-render time) and initial-load metrics (LCP, TBT — does preloading compete for bandwidth?) before and after via RUM or Lighthouse/WebPageTest, and check in the Network panel how often preloaded chunks are actually used versus the extra bytes, weighing mobile data cost.

**Key points:**

1. **No preloading by default**.

2. **PreloadAllModules is simple but blunt**.

3. **Custom strategies preload on demand**.

---

### 135. Template-driven vs reactive forms

**Frequency:** High

**Question:** What's the difference between template-driven and reactive forms? How would you choose in a team project?

**Solution:**

1. **Template-driven**: `FormsModule` + `ngModel`; the form model is **created implicitly** by directives in the template and set up asynchronously. Simple to write; good for login and simple settings pages.

2. **Reactive**: `ReactiveFormsModule`; you build `FormGroup/FormControl/FormArray` **explicitly** in the component class, accessible synchronously — easier to add/remove fields dynamically, handle complex validation, and unit test.

3. **Data flow**: Reactive forms push changes via the `valueChanges`/`statusChanges` Observables, ideal for dependent fields (pick a country → load cities); template-driven forms rely on two-way binding.

4. **Recommendation**: Standardize on reactive forms for medium-to-large apps (testable, strongly typed); template-driven is fine for simple cases; don't mix them in one form.

```ts
private fb = inject(NonNullableFormBuilder);
form = this.fb.group({ email: ['', [Validators.required, Validators.email]], tags: this.fb.array<string>([]) });
addTag() { this.form.controls.tags.push(this.fb.control('')); }
```

**Evolution:**

1. **Typed Forms (v14)**: Reactive forms gained full type inference.

2. **Signal Forms (experimental in v21)**: A new signal-based forms API (`form()` + schema validation) is evolving and may change how you choose in the future.

3. **Unified event stream (v18)**: `control.events` provides a single stream for value, status, touched, and pristine events.

**Follow-ups:**

1. **Why template-driven is async**: What happens if you read an `ngModel` value immediately in `ngOnInit`?
   - **A:** You get the initial value or undefined, because template-driven `NgModel` registers controls and writes values asynchronously (in a microtask) after directive init to avoid `ExpressionChanged` errors, so they aren't ready in `ngOnInit`; read after `ngAfterViewInit` or via `valueChanges`, or switch to reactive forms for synchronous access.

2. **Dynamic forms**: How do you generate a form from a JSON schema?
   - **A:** Use reactive forms: iterate the schema to build a `FormControl` per field (mapping rules to `Validators`) into a `FormGroup`/`FormRecord`, then render with `@for` over field configs and `@switch` on type to choose the control component bound via `[formControlName]`; libraries like Formly cover complex cases.

3. **setValue vs patchValue**: What's the difference?
   - **A:** `setValue` requires a value matching the control tree exactly and throws on missing or extra fields, enforcing completeness; `patchValue` updates only the provided fields and ignores missing or unknown ones, suiting partial updates.

**Key points:**

1. **Template-driven is implicit; reactive is explicit**.

2. **Use reactive forms for complex scenarios**.

3. **Keep an eye on Signal Forms**.

---

### 136. Custom sync and async validators

**Frequency:** Medium

**Question:** How do you write custom synchronous, cross-field, and asynchronous validators? How do you keep async validation from flooding the server with requests?

**Solution:**

1. **Sync validators**: `ValidatorFn = (c: AbstractControl) => ValidationErrors | null` returns an error object or `null`; parameterize it with a factory function.

2. **Cross-field validation**: Attach it to the `FormGroup` and compare multiple controls from the group (e.g. password confirmation, start/end dates).

3. **Async validators**: `AsyncValidatorFn` returns `Observable<ValidationErrors | null>`; while validating, the control's status is `PENDING`. The Observable must complete.

4. **Avoiding request floods**: Set `updateOn: 'blur'`, or use `timer(300).pipe(switchMap(...))` in the validator — Angular unsubscribes from the previous async validation on every value change, which effectively debounces it.

```ts
export const match = (a: string, b: string): ValidatorFn => g =>
  g.get(a)?.value === g.get(b)?.value ? null : { mismatch: true };
export const uniqueName = (api: UserApi): AsyncValidatorFn => c =>
  timer(300).pipe(switchMap(() => api.exists(c.value)), map(e => (e ? { taken: true } : null)), catchError(() => of(null)));
```

**Evolution:**

1. **Functional validators**: With `inject()` widespread, async validators can `inject` services in a factory instead of implementing an `AsyncValidator` class.

2. **Signal Forms validation**: The experimental v21 API declares rules in schema functions (`required(path)`, `validateAsync`), unifying sync and async validation.

**Follow-ups:**

1. **When async validators run**: Do they still run if sync validation fails?
   - **A:** No — async validators run only after all sync validators pass, avoiding pointless server calls for obviously invalid values, and the control is `PENDING` while they run.

2. **When to show errors**: How do you use touched/dirty to avoid showing errors as soon as the form loads?
   - **A:** Gate error display on `control.invalid && (control.touched || control.dirty)` in the template and call `form.markAllAsTouched()` on submit to reveal everything; `updateOn: 'blur'` further reduces noisy errors while typing.

3. **Custom validators in template-driven forms**: What do you need to register (`NG_VALIDATORS`)?
   - **A:** Write a directive implementing `Validator` and register `{ provide: NG_VALIDATORS, useExisting: MyValidatorDirective, multi: true }` in its providers (`NG_ASYNC_VALIDATORS` for async); `NgModel` injects and composes them.

**Key points:**

1. **Return an error object or null**.

2. **Attach cross-field validators to the group**.

3. **Debounce async validators and handle errors**.

---

### 137. Custom form controls with ControlValueAccessor

**Frequency:** Medium

**Question:** How do you make a custom component (e.g. a star rating) work with `formControlName` and `ngModel`? What do the four `ControlValueAccessor` methods do?

**Solution:**

1. **Purpose**: A CVA is the bridge between the Forms API and the DOM/component; implementing it lets your component plug into any form like a native input.

2. **The four methods**: `writeValue(v)` — model → view; `registerOnChange(fn)` — store the callback and call it on value changes to notify the form; `registerOnTouched(fn)` — call on blur; `setDisabledState(d)` — optional, reacts to disabling.

3. **Registration**: Register the component itself via the `NG_VALUE_ACCESSOR` multi provider with `useExisting` + `forwardRef`.

4. **Built-in validation**: You can also implement `Validator` and register `NG_VALIDATORS` so the control carries its own validation.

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

**Evolution:**

1. **setDisabledState change in v15**: `setDisabledState` is now always called on attach (configurable via `callSetDisabledState`).

2. **Signal Forms**: In the new API, a custom control only needs to expose conventional signal properties like `value = model()`, dramatically reducing CVA boilerplate.

**Follow-ups:**

1. **Calling onChange in writeValue**: Why shouldn't you?
   - **A:** `writeValue` is the model-to-view direction, so calling `onChange` there writes the same value back to the model, wrongly marking the form dirty, emitting extra `valueChanges`, or even looping; call `onChange` only on user interaction.

2. **Accessing the outer NgControl**: How do you read the error state inside the component (inject `NgControl` and set `valueAccessor` manually)?
   - **A:** Drop the `NG_VALUE_ACCESSOR` provider (it would cause a circular dependency), inject `NgControl` with `inject(NgControl, { self: true, optional: true })` in the constructor and set `ngControl.valueAccessor = this`, then read `ngControl.control.errors`, `touched`, etc.

3. **Versus model()**: If you only need `[(value)]`, do you still need a CVA?
   - **A:** No — `model()` alone supports `[(value)]` and is simpler; but to integrate with `formControl`/`formControlName`/`ngModel` (validation, touched/dirty, disabled state) you still need a CVA.

**Key points:**

1. **A CVA bridges forms and controls**.

2. **Four methods: write, change, touch, disable**.

3. **Register via NG_VALUE_ACCESSOR + useExisting**.

---

### 138. Typed Forms

**Frequency:** Medium

**Question:** What did Angular 14's Typed Forms bring? What problems do `NonNullableFormBuilder` and `getRawValue()` solve?

**Solution:**

1. **Type inference**: `new FormControl('')` infers `FormControl<string | null>`; `form.value` and `form.controls.x` are precisely typed, so typos are caught at compile time.

2. **Why null?**: `reset()` resets the value to `null` by default; with `{ nonNullable: true }` or `NonNullableFormBuilder`, reset restores the initial value and `null` drops out of the type.

3. **value vs getRawValue**: `form.value` excludes disabled controls, so its type is `Partial<...>`; `getRawValue()` includes every field with the complete type.

4. **Dynamic keys**: `FormRecord<FormControl<boolean>>` covers cases where keys aren't fixed; `UntypedFormGroup` supports incremental migration.

```ts
interface Profile { name: FormControl<string>; age: FormControl<number | null>; }
form = new FormGroup<Profile>({ name: new FormControl('', { nonNullable: true }), age: new FormControl<number | null>(null) });
save() { const v = this.form.getRawValue(); /* { name: string; age: number | null } */ }
```

**Evolution:**

1. **Introduced in v14**: Upgrades automatically migrated code to `UntypedFormControl` and friends to stay compatible.

2. **Unified events in v18**: `control.events` is a typed event stream.

3. **Signal Forms (experimental in v21)**: Derives form types directly from a signal model, simplifying things further.

**Follow-ups:**

1. **Why value is Partial**: The effect of disabled controls.
   - **A:** Disabled controls are excluded from `form.value`, and the type system can't know at compile time which are disabled, so every field is optional; use `getRawValue()` for the full value including disabled fields, which returns a non-Partial type.

2. **Migration strategy**: Steps for incrementally migrating a large project off Untyped forms?
   - **A:** `ng update` first rewrites existing forms to `UntypedFormGroup`/`UntypedFormControl` so everything compiles, then you migrate module by module to typed `FormGroup`, preferring `NonNullableFormBuilder` (`fb.nonNullable`) to avoid `null` types and using compiler errors to fix mismatched access.

3. **FormArray typing**: How do you declare the element type?
   - **A:** Declare the element control type generically, e.g. `FormArray<FormControl<string>>` or `FormArray<FormGroup<{ name: FormControl<string> }>>`, usually inferred from the initial value; `at(i)` and `value` are then typed accordingly.

**Key points:**

1. **Compile-time type safety**.

2. **nonNullable removes null**.

3. **Use getRawValue for the complete value**.

---

<!-- #endregion -->

<!-- #region Angular · 6. HTTP & performance (139–143) -->

### 139. HttpClient and functional interceptors

**Frequency:** High

**Question:** How do you use functional interceptors to attach tokens, refresh on 401, and handle errors globally? What order does the interceptor chain run in?

**Solution:**

1. **Setup**: `provideHttpClient(withInterceptors([authInterceptor, errorInterceptor]), withFetch())`; an interceptor is an `HttpInterceptorFn = (req, next) => Observable<HttpEvent>`.

2. **Immutable requests**: `HttpRequest` is immutable, so modify it via `req.clone({ setHeaders: {...} })` and pass the result to `next(req)`.

3. **Order**: Requests pass through in array order and responses come back in **reverse order** (the onion model); put auth first and logging/timing on the outside.

4. **401 refresh**: `catchError` catches the 401 → call the refresh endpoint (via a shared Observable so concurrent failures don't trigger multiple refreshes) → replay the request with the new token; the refresh call itself must bypass the interceptor. `HttpContext` lets you tag individual requests (e.g. skip the loading indicator).

```ts
export const authInterceptor: HttpInterceptorFn = (req, next) => {
  const token = inject(AuthService).token();
  return next(token ? req.clone({ setHeaders: { Authorization: `Bearer ${token}` } }) : req);
};
export const errorInterceptor: HttpInterceptorFn = (req, next) => {
  const router = inject(Router); // must be called synchronously within the injection context
  return next(req).pipe(catchError((e: HttpErrorResponse) => { if (e.status === 401) router.navigate(['/login']); return throwError(() => e); }));
};
```

**Evolution:**

1. **Functional interceptors in v15**: Replace class-based `HTTP_INTERCEPTORS` interceptors (still supported via `withInterceptorsFromDi()`).

2. **withFetch (v17)**: Uses the Fetch API and is recommended for SSR; since v18 `HttpClientModule` is deprecated in favor of `provideHttpClient()`.

**Follow-ups:**

1. **inject in catchError**: Why must `inject(Router)` be called in the synchronous body of the interceptor rather than inside the `catchError` callback?
   - **A:** A functional interceptor is in an injection context only during its synchronous execution; the `catchError` callback runs later when the response arrives, outside that context, so `inject()` throws NG0203 — inject `const router = inject(Router)` at the top and use it via closure.

2. **Concurrent 401s**: When several requests get 401 at once, how do you refresh only once?
   - **A:** Keep a shared refresh state: the first 401 starts the refresh and stores it as a shared Observable (`shareReplay(1)`) or `BehaviorSubject`, later 401s wait on that same refresh (`filter` + `take(1)`), then `switchMap` to retry the cloned request with the new token, logging out once if refresh fails.

3. **HttpContext**: How do you make a specific request skip the global loading indicator?
   - **A:** Define `const SKIP_LOADING = new HttpContextToken<boolean>(() => false)`, pass `{ context: new HttpContext().set(SKIP_LOADING, true) }` on the request, and in the interceptor skip the loading counter when `req.context.get(SKIP_LOADING)` is true; this metadata is never sent as a header.

**Key points:**

1. **Functional interceptors + provideHttpClient**.

2. **Clone to modify requests; onion ordering**.

3. **Guard 401 refresh against concurrency**.

---

### 140. List rendering performance: @for track and trackBy

**Frequency:** High

**Question:** How would you optimize a large list that renders sluggishly? How does the `track` expression affect DOM reuse?

**Solution:**

1. **What track does**: Angular compares old and new lists by the key track returns; matching keys reuse the DOM and component instances, and only the differences are moved/added/removed. Without a stable key (e.g. every HTTP response returns new objects), all the DOM is destroyed and rebuilt.

2. **Choosing a key**: Use a unique business id (`track item.id`); `track $index` only suits static lists that never reorder; `track item` breaks with immutable data because the reference changes every time.

3. **Pair with OnPush**: With OnPush row components and immutable data, only the changed rows are re-checked.

4. **Very large lists**: Use CDK virtual scrolling (`cdk-virtual-scroll-viewport`) to render only the visible area, or paginate/render incrementally.

```html
<cdk-virtual-scroll-viewport itemSize="48" class="h-96">
  <div *cdkVirtualFor="let row of rows(); trackBy: trackById">{{ row.name }}</div>
</cdk-virtual-scroll-viewport>
@for (row of rows(); track row.id) { <app-row [row]="row" /> }
```

**Evolution:**

1. **Optional trackBy → mandatory track**: v17's `@for` requires track and uses a faster diffing algorithm.

2. **Dev-time warnings**: Since v17+, a console performance warning (NG0956) fires when track causes the whole collection to be recreated.

**Follow-ups:**

1. **Bugs from track $index**: In a list with input fields, what happens when you delete the first item?
   - **A:** After deleting the first item, rows reuse DOM by position and only bound data shifts up, while unbound user-typed values in inputs (or child component state) stay in their original DOM nodes, so it looks like the last row was removed and inputs end up attached to the wrong items.

2. **Verifying DOM reuse**: Watch in DevTools whether nodes get replaced.
   - **A:** In the Elements panel, store a list item as a global variable or add a custom marker attribute, then add/remove/reorder; if the node is still connected (`isConnected` is true) with its marker, it was reused — Paint flashing in Rendering and DOM subtree-modification breakpoints also show what gets replaced.

3. **Virtual scrolling limits**: How do you handle variable-height items?
   - **A:** CDK's `cdk-virtual-scroll-viewport` defaults to `FixedSizeVirtualScrollStrategy`, which needs a fixed `itemSize`; for variable heights use the experimental `autosize` strategy from `@angular/cdk-experimental`, a custom `VirtualScrollStrategy` that measures and caches real heights, a third-party library with estimated sizes, or fall back to pagination/infinite loading.

**Key points:**

1. **Track by a stable, unique id**.

2. **OnPush + immutable data**.

3. **Virtual scrolling for very large lists**.

---

### 141. Deferrable views with @defer

**Frequency:** High

**Question:** What is a `@defer` block? What triggers does it support, and how does it differ from lazy-loaded routes?

**Solution:**

1. **What it does**: Splits a chunk of the template and the standalone components/directives/pipes it depends on into a separate chunk that's downloaded and rendered only when a condition is met — component-level code splitting.

2. **Triggers**: `on idle` (default), `on viewport`, `on interaction`, `on hover`, `on immediate`, `on timer(2s)`, plus custom conditions via `when cond()`; `prefetch on ...` downloads early but renders later.

3. **Sub-blocks**: `@placeholder (minimum 500ms)` for the initial stand-in, `@loading (after 100ms; minimum 1s)` while loading, and `@error` as a fallback; the parameters prevent flicker.

4. **Prerequisite**: Deferred dependencies must be standalone and **must not be referenced elsewhere in the same file**, or they can't be split out (they'll be loaded eagerly).

```html
@defer (on viewport; prefetch on idle) {
  <app-comments [postId]="id()" />
} @placeholder { <div class="h-40">Comments</div> } @loading (after 150ms) { <app-spinner /> } @error { <p>Failed to load</p> }
```

**Evolution:**

1. **Introduced in v17, stable in v18**.

2. **Incremental hydration (preview in v19, stable in v20)**: Under SSR, `@defer (hydrate on viewport)` defers activation of server-rendered content, reducing JS execution on initial load.

**Follow-ups:**

1. **Why wasn't it split?**: What happens if the component is in `imports` but also used outside `@defer`?
   - **A:** The compiler only splits a dependency into its own chunk when it's standalone and used exclusively inside `@defer` blocks with no other references in the file; if it's used in the template outside `@defer` or referenced in TS (e.g. `viewChild(Comp)`), it's eagerly bundled, and `@defer` then delays rendering but not loading.

2. **SEO impact**: During SSR, does `@defer` render the placeholder or the main content by default?
   - **A:** By default SSR renders only the `@placeholder` for `@defer` (triggers don't fire on the server), so crawlers may not see the deferred content; keep SEO-critical content out of `@defer`, or use incremental hydration (`hydrate on ...`) so the server renders the main content and defers only hydration.

3. **Versus loadComponent**: Page-level vs section-level.
   - **A:** `loadComponent` is page-level, splitting code per route and loading the whole page on navigation; `@defer` is section-level within a page, lazily loading heavy below-the-fold pieces (charts, comments, editors) on viewport, interaction or idle triggers — they're commonly combined.

**Key points:**

1. **Template-level code splitting**.

2. **Rich triggers + prefetch**.

3. **Dependencies must be standalone with no eager references**.

---

### 142. Pure vs impure pipes

**Frequency:** Medium

**Question:** What's the difference between pure and impure pipes? Why is calling a method in a template worse than using a pure pipe?

**Solution:**

1. **Pure pipes (default)**: Re-run only when the input is a **changed primitive or a new object reference**, and the result is cached — effectively a memoized pure function.

2. **Impure pipes**: `pure: false` runs on every change-detection pass, like the built-in `async` and `json`; they must be very cheap or they slow down every CD run.

3. **The problem with template method calls**: `{{ format(price) }}` runs on every CD pass; switching to a pure pipe `{{ price | money }}` recomputes only when the input changes, which makes a big difference in large lists.

4. **Pitfall**: Pure pipes don't notice internal mutation (a filter pipe won't update after `arr.push`), so use immutable updates.

```ts
@Pipe({ name: 'fileSize' })
export class FileSizePipe implements PipeTransform {
  transform(bytes: number, unit: 'KB' | 'MB' = 'KB') { return (bytes / (unit === 'KB' ? 1024 : 1024 ** 2)).toFixed(1) + unit; }
}
```

**Evolution:**

1. **Standalone pipes**: Since v14 they can be used directly in a component's imports.

2. **computed as an alternative**: Since v17+, derived data inside a component can use `computed`, which is also cached and not tied to template position; pure pipes are better for formatting reused across components.

**Follow-ups:**

1. **Filter/sort pipes**: Why doesn't Angular ship built-in filter/orderBy pipes?
   - **A:** Filtering/sorting must notice in-place array changes, so they'd have to be impure and recompute on every change detection pass — terrible for large lists, and property-name-based sorting breaks under minification; the guidance is to precompute with `computed` in the component.

2. **Caching in impure pipes**: How do you cache manually (as the `async` pipe does internally)?
   - **A:** Store the last input reference and result on the pipe instance and return the cached value from `transform` when the input hasn't changed; the `async` pipe does exactly this — it remembers the current subscribed object and latest value, returns `_latestValue` while the reference is unchanged, resubscribes only on a new reference, and calls `markForCheck` on new emissions.

3. **Injecting services into pipes**: Is it allowed, and what should you watch for (e.g. i18n language switching)?
   - **A:** Yes, pipes support DI; but a pure pipe recomputes only when its inputs change, so it won't update when service state like the current language changes — make it `pure: false` (with your own caching), pass the language as an extra argument, or have the service expose a signal read by the pipe.

**Key points:**

1. **Pure pipes cache by reference**.

2. **Impure pipes run every pass**.

3. **Use pipes/computed instead of method calls in templates**.

---

### 143. SSR, hydration, and incremental hydration

**Frequency:** Medium

**Question:** How does Angular SSR work end to end? What problems do non-destructive hydration and incremental hydration each solve?

**Solution:**

1. **SSR**: The app runs on the server to produce HTML, improving initial LCP and SEO. Integrate with `ng new --ssr` or `ng add @angular/ssr`; it supports SSG prerendering and per-route render modes (`RenderMode.Server/Client/Prerender`).

2. **Non-destructive hydration**: `provideClientHydration()` lets the client **reuse** the server-rendered DOM and attach event listeners instead of tearing it down and rebuilding, eliminating flicker and CLS. It requires the server and client DOM structures to match (direct DOM manipulation causes mismatches).

3. **Event replay**: `withEventReplay()` records user clicks that happen before hydration completes and replays them afterward, so no interactions are lost.

4. **HTTP transfer cache**: Server request results are serialized into the page and reused during client hydration, avoiding duplicate requests; browser APIs (`window`, `localStorage`) must be isolated with `isPlatformBrowser` or `afterNextRender`.

```ts
bootstrapApplication(App, { providers: [provideClientHydration(withEventReplay(), withIncrementalHydration()), provideHttpClient(withFetch())] });
// Template: @defer (hydrate on viewport) { <app-heavy-chart /> }
```

**Evolution:**

1. **Universal → @angular/ssr (v17)**: SSR was folded into the CLI; non-destructive hydration arrived in v16.

2. **Event replay in v18; incremental hydration and route-level render modes in v19**; incremental hydration stable in v20.

**Follow-ups:**

1. **Debugging hydration mismatches**: What are the common causes (invalid HTML nesting, direct DOM manipulation)?
   - **A:** Common causes: invalid HTML nesting (a `<div>` inside `<p>`, a `<table>` without `<tbody>`) that the browser parser auto-corrects; direct DOM manipulation (`innerHTML`, `appendChild`, third-party libraries); server/client rendering different content (dates, random values, `isPlatformBrowser` branches); and CDNs/minifiers stripping comment nodes.

2. **ngSkipHydration**: When should you use it?
   - **A:** When a component can't be hydrated because it manipulates the DOM directly or wraps an incompatible third-party library, add `ngSkipHydration` to its host as a stopgap; that subtree is destroyed and re-rendered on the client, costing performance and possibly flicker, so fix the root cause later.

3. **Auth under SSR**: How do cookies get forwarded to HTTP requests made during server rendering?
   - **A:** HttpClient requests made on the server don't carry the browser's cookies automatically, so an interceptor must inject the `REQUEST` token (v19+, or the Express `req` previously), read the incoming `cookie` header and clone it onto outgoing requests — only for your own API origin to avoid leaking it.

**Key points:**

1. **SSR improves initial load and SEO**.

2. **Hydration reuses the DOM; event replay prevents lost interactions**.

3. **Incremental hydration activates on demand**.

---

<!-- #endregion -->

<!-- #region Angular · 7. State management, testing & tooling (144–150) -->

### 144. State management with services + signals

**Frequency:** High

**Question:** Without bringing in NgRx, how do you design a maintainable state layer using services and signals?

**Solution:**

1. **Private writes, public reads**: Inside the service, `private state = signal<State>(initial)`; expose `computed` selectors or `asReadonly()` so components can't `set` directly, preserving unidirectional data flow.

2. **Methods as actions**: All mutations go through meaningfully named methods (`addItem`, `load`) that use `update` for immutable updates, making changes easy to trace and test.

3. **Async loading**: Methods call HttpClient and update `loading/error` state; or use `resource` to automate the loading state.

4. **Scope**: Global state uses `providedIn: 'root'`; page-level state is provided in route or component `providers` and resets automatically when the page is destroyed.

```ts
@Injectable({ providedIn: 'root' })
export class CartStore {
  private readonly state = signal<{ items: Item[]; loading: boolean }>({ items: [], loading: false });
  readonly items = computed(() => this.state().items);
  readonly total = computed(() => this.items().reduce((s, i) => s + i.price * i.qty, 0));
  add(item: Item) { this.state.update(s => ({ ...s, items: [...s.items, item] })); }
}
```

**Evolution:**

1. **The BehaviorSubject era**: Before v16, "Subject in a Service" was typically built with `BehaviorSubject` + a `select` operator.

2. **Signals take over**: Since v17+, signals replace BehaviorSubject with synchronous reads and no subscriptions; NgRx's SignalStore packages the same idea in a more structured way.

**Follow-ups:**

1. **When to graduate to NgRx**: Criteria such as team size, debugging tooling, and side-effect complexity.
   - **A:** Graduate to NgRx (or SignalStore as a middle step) when a larger team needs enforced state-change conventions, you want Redux DevTools time travel and action logs, side effects get complex (multi-step, cancellation, polling, optimistic updates), or state is shared across many features; services + signals suffice for small-to-medium apps.

2. **Persisting state**: How do you sync to localStorage with an effect?
   - **A:** In the store constructor create `effect(() => localStorage.setItem(KEY, JSON.stringify(this.state())))` and hydrate the initial signal value from `localStorage`; guard with `isPlatformBrowser` or `afterNextRender` for SSR, and consider debouncing and schema versioning.

3. **Testing**: How do you test the store's computed values?
   - **A:** Get the instance via `TestBed.inject(Store)`, call the state-changing methods (or `set` the underlying signal), then read `store.total()` and assert; `computed` evaluates synchronously on read, so no `fakeAsync` or change detection is needed — only effects need `TestBed.flushEffects()` (or `tick()`).

**Key points:**

1. **Private writes, public reads**.

2. **Methods as actions, immutable updates**.

3. **Provide stores at the right scope**.

---

### 145. NgRx core concepts and SignalStore

**Frequency:** Medium

**Question:** Walk through NgRx Store's core concepts and data flow. When is NgRx worth adopting, and what does SignalStore bring?

**Solution:**

1. **Data flow**: A component calls `dispatch(action)` → a **reducer** (pure function) produces new state → **selectors** (memoized) derive data → the component subscribes/reads. Async side effects are handled by **effects**, which listen for actions, call APIs, and dispatch success/failure actions.

2. **Value**: A single source of truth, predictability, time-travel debugging with Redux DevTools, and a consistent team-wide pattern; the cost is boilerplate and a learning curve.

3. **When it fits**: Complex state shared across pages, heavy async interaction, auditing/replay requirements, and large teams; for small apps, services + signals suffice.

4. **SignalStore**: `@ngrx/signals` offers functional composition via `signalStore(withState, withComputed, withMethods, withHooks)` — signal-based with little boilerplate — plus `rxMethod` for RxJS streams and `withEntities` for managing collections.

```ts
export const TodoStore = signalStore({ providedIn: 'root' },
  withState({ todos: [] as Todo[], filter: 'all' as Filter }),
  withComputed(({ todos, filter }) => ({ visible: computed(() => todos().filter(t => filter() === 'all' || t.done === (filter() === 'done'))) })),
  withMethods(store => ({ toggle(id: string) { patchState(store, s => ({ todos: s.todos.map(t => t.id === id ? { ...t, done: !t.done } : t) })); } })));
```

**Evolution:**

1. **createAction/createReducer/createFeature**: NgRx 8–12 drastically cut boilerplate; `provideStore()` supports standalone.

2. **store.selectSignal and SignalStore (NgRx 17+)**: The global Store can be read as signals directly, and SignalStore is the lightweight default for new projects.

**Follow-ups:**

1. **Why reducers must be pure**: It's the prerequisite for time travel and testing.
   - **A:** A pure reducer guarantees the same state and action always yield the same new state, which lets DevTools replay action sequences for time travel and makes unit tests simple input-to-output assertions without mocks; side effects belong in effects.

2. **Error handling in effects**: Why must catchError go inside the inner switchMap?
   - **A:** With `catchError` on the outer stream, one failed request completes the effect's whole actions stream so later actions are never handled; placed on the inner HTTP Observable inside `switchMap`, it just maps that failure to a failure action and the effect stays alive.

3. **ComponentStore vs SignalStore**: Differences and migration.
   - **A:** ComponentStore is RxJS-based (`select`/`updater`/`effect` Observables), while SignalStore is signal-based, composed functionally with `signalStore(withState, withComputed, withMethods, rxMethod)`, extensible via custom features and with better type inference; migrate `select` to `withComputed`, `updater` to methods calling `patchState`, and `effect` to `rxMethod`.

**Key points:**

1. **Action → Reducer → Selector, with Effects for side effects**.

2. **Only worth it for complex shared state**.

3. **SignalStore is lightweight and signal-based**.

---

### 146. TestBed and component testing

**Frequency:** Medium

**Question:** How do you test a standalone component with TestBed? How do you replace dependencies and verify DOM interactions?

**Solution:**

1. **Setup**: `TestBed.configureTestingModule({ imports: [MyComp], providers: [{ provide: Api, useValue: apiMock }] })`; standalone components go straight into `imports`. Providers declared on the component itself must be replaced with `TestBed.overrideComponent`.

2. **Creation and detection**: `fixture = TestBed.createComponent(MyComp)`; set inputs with `fixture.componentRef.setInput('name', 'x')` (works with signal inputs); trigger rendering with `fixture.detectChanges()` or `await fixture.whenStable()`.

3. **Interaction assertions**: Grab elements via `fixture.nativeElement.querySelector` or `DebugElement.query(By.css())`, `click()`, then detect and assert on text; Testing Library–style queries by role/text are preferred.

4. **Async**: `fakeAsync` + `tick()` controls time (zone-dependent); under zoneless, use `await fixture.whenStable()` or Jasmine/Vitest fake timers.

```ts
it('increments the count on click', async () => {
  await TestBed.configureTestingModule({ imports: [Counter] }).compileComponents();
  const f = TestBed.createComponent(Counter);
  f.componentRef.setInput('start', 1); await f.whenStable();
  f.nativeElement.querySelector('button').click(); await f.whenStable();
  expect(f.nativeElement.textContent).toContain('2');
});
```

**Evolution:**

1. **Test runners**: Karma was deprecated in v16; Jest / Web Test Runner were experimental across v16–v20; new projects default to Vitest in v21.

2. **Component harnesses**: Angular CDK's `TestbedHarnessEnvironment` provides a stable API for interacting with components, especially Material components.

**Follow-ups:**

1. **Why setting component.input directly doesn't work**: Why must signal inputs use `setInput`?
   - **A:** A signal input is a read-only `InputSignal` and can't be assigned — overwriting it destroys reactivity; `fixture.componentRef.setInput('name', value)` goes through the same path as template bindings, updating the signal, marking OnPush views dirty and firing `ngOnChanges`.

2. **Shallow rendering**: How do you replace child components (`overrideComponent` with `remove/add imports`)?
   - **A:** Use `TestBed.overrideComponent(Parent, { remove: { imports: [RealChild] }, add: { imports: [FakeChild] } })`, where FakeChild is a stub with the same selector and inputs, isolating the parent and avoiding the child's dependencies.

3. **Testing routed components**: How do you use `RouterTestingHarness`?
   - **A:** Configure `provideRouter(routes)` in `providers`, then `const harness = await RouterTestingHarness.create(); const comp = await harness.navigateByUrl('/items/1', ItemComponent);` — it runs the real routing pipeline (guards, resolvers, input binding) and returns the activated component, with `harness.detectChanges()` to update the view.

**Key points:**

1. **Standalone goes in imports; replace dependencies via providers**.

2. **setInput + whenStable**.

3. **Vitest is the default in v21**.

---

### 147. Testing HTTP with HttpTestingController

**Frequency:** Medium

**Question:** How do you test a service that calls HttpClient? What do `HttpTestingController`'s `expectOne`, `flush`, and `verify` do?

**Solution:**

1. **Setup**: `providers: [provideHttpClient(), provideHttpClientTesting()]` — order matters (testing comes last); then `inject(HttpTestingController)`.

2. **expectOne**: Asserts that exactly one request matching the URL/predicate was made and returns a `TestRequest` for inspecting method, headers, and body.

3. **flush / error**: `req.flush(data)` simulates a successful response; `req.flush(msg, { status: 500, statusText: 'Error' })` or `req.error(new ProgressEvent('error'))` simulates failure.

4. **verify**: Call `httpMock.verify()` in `afterEach` to ensure there are no unexpected outstanding requests.

```ts
beforeEach(() => TestBed.configureTestingModule({ providers: [provideHttpClient(withInterceptors([authInterceptor])), provideHttpClientTesting()] }));
it('loads a user', () => {
  const svc = TestBed.inject(UserService), http = TestBed.inject(HttpTestingController);
  let result: User | undefined; svc.get('1').subscribe(u => (result = u));
  const req = http.expectOne('/api/users/1'); expect(req.request.method).toBe('GET');
  req.flush({ id: '1', name: 'Ann' }); expect(result?.name).toBe('Ann'); http.verify();
});
```

**Evolution:**

1. **HttpClientTestingModule deprecated (v18)**: Replaced by the `provideHttpClientTesting()` function.

2. **Testing httpResource**: It also goes through HttpClient, so you flush the same way, but you need to let signal scheduling run (`TestBed.tick()`/`whenStable`).

**Follow-ups:**

1. **Testing interceptors**: How do you assert that a header was added?
   - **A:** Configure `provideHttpClient(withInterceptors([authInterceptor]))` plus `provideHttpClientTesting()`, make the request, then `const req = httpTesting.expectOne('/api/x')`, assert `req.request.headers.get('Authorization')` equals the expected value, `req.flush()`, and finally `verify()`.

2. **Testing retry logic**: How do you flush multiple requests individually?
   - **A:** Each retry issues a new request, so call `expectOne(url)` repeatedly: fail the first ones with `flush(null, { status: 500, statusText: 'Error' })` or `error(new ProgressEvent('error'))`, then `flush(data)` the last one successfully; `retry({ delay })` needs `fakeAsync` + `tick()`.

3. **Why not mock HttpClient?**: What are the downsides compared with HttpTestingController?
   - **A:** Mocking `HttpClient` directly bypasses the interceptor chain, URL/params/header construction and response handling, only verifying method calls and coupling tests to implementation details; `HttpTestingController` keeps the real HttpClient pipeline and fakes only the backend, so you can assert exact requests and simulate errors, delays and multiple calls.

**Key points:**

1. **provideHttpClientTesting intercepts real requests**.

2. **expectOne to assert, flush to respond**.

3. **verify catches stray requests**.

---

### 148. AOT vs JIT and the Ivy compiler

**Frequency:** Medium

**Question:** What's the difference between AOT and JIT compilation? What key improvements did the Ivy engine bring?

**Solution:**

1. **JIT**: Compiles templates at runtime in the browser, so the compiler must ship in the bundle; startup is slower and template errors only surface at runtime.

2. **AOT**: Compiles templates into JS instructions at build time, which the browser executes directly. Bundles are smaller (no compiler), rendering is faster, template type errors are caught at build time, and it's more secure (no dynamic template evaluation, reducing injection risk).

3. **Ivy locality**: Each component compiles independently into static definitions (`ɵcmp`, `ɵfac`) that depend only on its own metadata, making incremental builds faster and allowing libraries to be precompiled (published to npm in the partial compilation format).

4. **Ivy is tree-shakable**: Template instructions (`ɵɵelementStart`, `ɵɵtext`) are plain functions, so unused framework features can be tree-shaken by the bundler; it also paved the way for standalone, signals, and later features.

```ts
// Illustrative compiled output
static ɵcmp = ɵɵdefineComponent({ type: Hello, selectors: [['app-hello']], template: (rf, ctx) => {
  if (rf & 1) { ɵɵelementStart(0, 'h1'); ɵɵtext(1); ɵɵelementEnd(); }
  if (rf & 2) { ɵɵadvance(); ɵɵtextInterpolate1('Hi ', ctx.name(), ''); } } });
```

**Evolution:**

1. **Ivy default in v9, View Engine deprecated in v12, removed in v13**; AOT has been the default since v9.

2. **Strict template checking**: `strictTemplates` makes AOT fully type-check templates; since v19 the compiler also reports unused standalone imports.

**Follow-ups:**

1. **Is JIT still useful?**: Which testing/dynamic scenarios still use it?
   - **A:** Production builds are fully AOT (and tests are AOT by default too); JIT remains only for runtime compilation, such as creating components from server-supplied template strings (which ships the compiler and is a security risk), some legacy test setups, or test overrides like `TestBed.overrideTemplate`; new projects practically never need it.

2. **Partial compilation**: Why are libraries published in the partial format, and why did `ngcc` go away?
   - **A:** The partial format is a stable intermediate output (`ɵɵngDeclare*` calls) that doesn't depend on a specific Angular version's private instructions; the app build's linker finishes compilation, so libraries work across versions; `ngcc` only converted View Engine libraries to Ivy, and it went away once View Engine was removed in v13.

3. **Template type checking**: The purpose and risks of `$any()`.
   - **A:** `$any(expr)` casts an expression to `any` in the template to disable strict type checking at that spot, useful for inaccurate third-party typings or temporary false positives; the risk is hiding real type errors and silent breakage during refactors, so use it sparingly and prefer fixing types or using type guards.

**Key points:**

1. **AOT: smaller, faster, errors caught earlier**.

2. **Ivy: local compilation + tree-shakable**.

3. **View Engine was removed in v13**.

---

### 149. Angular CLI builds and bundle optimization

**Frequency:** Medium

**Question:** What is the modern Angular CLI build toolchain? If the production main bundle is too large, how would you analyze and optimize it?

**Solution:**

1. **Build toolchain**: Since v17, new projects default to `@angular-devkit/build-angular:application` (built on **esbuild**), with a **Vite**-based dev server; builds are significantly faster than webpack, with native SSR/prerendering support.

2. **Analysis**: Run `ng build --stats-json` and inspect per-dependency sizes with the esbuild analyzer or `source-map-explorer`; set `budgets` in `angular.json` to warn or fail when limits are exceeded.

3. **Optimizations**: Lazy routes and `@defer`; replace heavy dependencies (moment → date-fns / Intl) and import selectively (lodash-es); eliminate CommonJS dependencies (they block tree-shaking, and the CLI warns about them); use `NgOptimizedImage` for images (`ngSrc`, `priority`, lazy loading, srcset).

4. **Runtime performance complements**: OnPush/signals, going zoneless to drop Zone.js, and SSR + hydration to improve LCP.

```json
"budgets": [
  { "type": "initial", "maximumWarning": "500kB", "maximumError": "1MB" },
  { "type": "anyComponentStyle", "maximumWarning": "4kB" }
]
```

**Evolution:**

1. **webpack → esbuild/Vite (preview in v16, default in v17)**: `ng update` provides a schematic to migrate to the application builder; in v19 the builder moved to the `@angular/build` package.

2. **HMR**: Since v19, hot replacement of styles and templates is on by default, with no full-page reload.

**Follow-ups:**

1. **CommonJS warnings**: Why can't CJS modules be tree-shaken?
   - **A:** CommonJS `require`/`module.exports` are dynamic at runtime — exports can be conditional or computed — so bundlers can't statically know which are used and must include the whole module; ESM `import`/`export` are static and tree-shakable, so prefer ESM builds like `lodash-es`.

2. **Initial budget exceeded**: How do you find which import pulled in the large package?
   - **A:** Run `ng build --stats-json` and load the stats into the esbuild bundle analyzer (`esbuild.github.io/analyze`) or `source-map-explorer` to see module sizes and import chains in the initial chunk, then lazy-load, `@defer`, import granularly, or swap in a lighter library.

3. **NgOptimizedImage**: How does it help LCP?
   - **A:** `NgOptimizedImage` (`ngSrc`) sets `fetchpriority=high` and generates preload/preconnect hints for the LCP image marked `priority`, requires dimensions to prevent CLS, auto-generates `srcset` for right-sized loading, lazy-loads non-critical images by default, and warns in dev mode when the LCP image lacks `priority`.

**Key points:**

1. **esbuild + Vite is the default toolchain**.

2. **Budgets + analysis tools keep size in check**.

3. **Lazy load, replace heavy dependencies, drop CJS**.

---

### 150. Angular security: XSS protection and DomSanitizer

**Frequency:** Medium

**Question:** What XSS protections does Angular build in? When do you need `DomSanitizer.bypassSecurityTrust*`, and how do you use it safely?

**Solution:**

1. **Untrusted by default**: Values in interpolation and property bindings are handled according to context — interpolation is escaped as text; binding to `[innerHTML]` is **sanitized** (stripping `<script>`, `onerror`, etc.); URL contexts block dangerous schemes like `javascript:`.

2. **Four security contexts**: HTML, Style, URL, and Resource URL (e.g. `iframe src`, `script src`). Resource URL is the strictest and disallows arbitrary bindings by default.

3. **bypassSecurityTrust***: `bypassSecurityTrustHtml/Url/ResourceUrl` explicitly tells Angular "I trust this value." Use it only for **trusted sources** or content you've **sanitized yourself** (e.g. with DOMPurify), and centralize it in a single reviewed pipe/service.

4. **Other defenses**: Don't bypass the framework with `ElementRef.nativeElement.innerHTML`; AOT doesn't compile templates dynamically; `HttpClient` has built-in XSRF token support (`withXsrfConfiguration`); combine with CSP and Trusted Types.

```ts
@Pipe({ name: 'safeEmbed' })
export class SafeEmbedPipe implements PipeTransform {
  private s = inject(DomSanitizer);
  transform(id: string) { return this.s.bypassSecurityTrustResourceUrl(`https://www.youtube.com/embed/${encodeURIComponent(id)}`); }
}
```

**Evolution:**

1. **Trusted Types (v11+)**: Angular supports browser Trusted Types, which together with CSP fundamentally lock down DOM XSS sinks.

2. **CSP nonce (v16)**: The `ngCspNonce` attribute / `CSP_NONCE` token makes inline styles compatible with strict CSP; under SSR, `autoCsp` (v19) can inject it automatically.

**Follow-ups:**

1. **Sanitization warnings**: What should you do when the console shows "sanitizing HTML stripped some content"?
   - **A:** It means unsafe content in `[innerHTML]` (like `<script>`, `onclick`, `javascript:` URLs) was stripped; check the content source, and if needed markup was removed adjust the format or render it via components — use `bypassSecurityTrustHtml` only for trusted content, never for user input.

2. **Displaying user rich text**: How do you safely render user-submitted HTML?
   - **A:** Bind it with `[innerHTML]`, letting Angular's built-in sanitizer strip scripts and dangerous attributes; for a stricter allowlist sanitize with DOMPurify on server and client before rendering, add CSP (including Trusted Types) for defense in depth, and never apply `bypassSecurityTrust*` to it.

3. **XSRF protection**: How does HttpClient's XSRF mechanism work, and is the token sent on cross-origin requests?
   - **A:** The server sets a cookie (default `XSRF-TOKEN`), and `HttpClient` reads it and sends it as an `X-XSRF-TOKEN` header on mutating (non-GET/HEAD) requests; the server compares them, defeating CSRF because attacker sites can't read same-origin cookies; it's only attached to relative (same-origin) URLs, never to absolute cross-origin ones to avoid leaking the token, and names are configurable via `withXsrfConfiguration`.

**Key points:**

1. **Context-aware escaping and sanitization by default**.

2. **Bypass only for trusted content, and centralize it**.

3. **Defense in depth with CSP and Trusted Types**.

---

<!-- #endregion -->
