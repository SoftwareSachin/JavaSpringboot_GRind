# ☕ Complete Java + Spring Boot Guide

> **The ultimate Java & Spring Boot sheet — basics to production.**
> Java fundamentals → OOP → Collections → Streams → Spring Boot REST APIs → JPA → Security → Microservices → Production.

---

## 📑 Table of Contents

**1. JAVA FOUNDATIONS (1–12)**
1. JDK / JRE / JVM Explained
2. Setup, Hello World, Compiling & Running
3. Primitive Types & Wrapper Classes
4. Strings & String Pool
5. Operators & Control Flow
6. Arrays
7. Methods & Variable Arguments (varargs)
8. Object-Oriented Programming Basics
9. Inheritance, Polymorphism, Abstract Classes, Interfaces
10. Exception Handling — Checked vs Unchecked
11. Generics
12. Java 8+ Features (Lambdas, Method References, Optional)

**2. CORE JAVA APIs (13–22)**
13. Collections Framework (List, Set, Map, Queue)
14. Iterator vs Iterable, ListIterator, Comparable vs Comparator
15. Streams API
16. Functional Interfaces (Predicate, Function, Supplier, Consumer)
17. Concurrency Basics (Thread, Runnable, ExecutorService)
18. Synchronized, volatile, Atomic
19. CompletableFuture & Async Programming
20. File I/O (NIO.2 — Path, Files)
21. Date & Time API (java.time)
22. Annotations & Reflection

**3. JAVA ADVANCED (23–28)**
23. JVM Memory Model & Garbage Collection
24. Records, Sealed Classes, Pattern Matching (Java 17+)
25. Java Modules
26. Maven Project Structure
27. Gradle Project Structure
28. Logging with SLF4J + Logback

**4. SPRING BOOT FOUNDATIONS (29–40)**
29. Spring vs Spring Boot — What & Why
30. Project Setup (Spring Initializr / start.spring.io)
31. Project Structure & `application.properties` / `application.yml`
32. Spring Boot Starters Explained
33. Inversion of Control & Dependency Injection
34. `@Component`, `@Service`, `@Repository`, `@Controller`
35. `@Autowired` & Constructor Injection (best practice)
36. Configuration Classes (`@Configuration`, `@Bean`)
37. Profiles (`@Profile`, `application-dev.yml`)
38. `@Value`, `@ConfigurationProperties`
39. Spring Boot Auto-Configuration Magic
40. Application Lifecycle (`CommandLineRunner`, `@PostConstruct`)

**5. BUILDING REST APIs (41–50)**
41. `@RestController` & Basic Endpoints
42. Request Mapping — `@GetMapping`, `@PostMapping`, etc.
43. Path Variables, Request Params, Request Body
44. Response Entity & Status Codes
45. Bean Validation (`@Valid`, Jakarta Validation)
46. Exception Handling — `@ControllerAdvice`, `@ExceptionHandler`
47. DTOs and Mappers (MapStruct)
48. Pagination & Sorting
49. File Upload & Download
50. Documenting APIs with OpenAPI / Swagger

**6. DATA ACCESS — SPRING DATA JPA (51–60)**
51. Setting Up JPA & H2 / PostgreSQL / MySQL
52. `@Entity`, Primary Keys, Generated Values
53. Relationships — `@OneToOne`, `@OneToMany`, `@ManyToMany`
54. Cascade & Fetch Types (Lazy vs Eager)
55. Spring Data JPA Repositories
56. Derived Query Methods
57. JPQL & `@Query`
58. Native Queries
59. Transactions — `@Transactional`
60. Database Migrations (Flyway / Liquibase)

**7. SPRING SECURITY & AUTH (61–66)**
61. Spring Security Basics
62. Form Login & In-Memory Users
63. Database-Backed UserDetailsService
64. JWT Authentication End-to-End
65. Method-Level Security (`@PreAuthorize`)
66. CORS, CSRF, Headers

**8. ADVANCED SPRING BOOT (67–76)**
67. Spring Profiles & External Configuration
68. Caching (`@Cacheable`, Redis, Caffeine)
69. Scheduled Tasks (`@Scheduled`)
70. Async Methods (`@Async`)
71. Spring Boot Actuator — Health, Metrics
72. AOP — `@Aspect`, `@Around`
73. Sending Emails (JavaMailSender)
74. Spring Events (`ApplicationEventPublisher`)
75. WebSockets / STOMP
76. WebClient (Reactive HTTP Client)

**9. MICROSERVICES (77–82)**
77. Microservices Architecture Overview
78. Spring Cloud Eureka — Service Discovery
79. Spring Cloud Gateway — API Gateway
80. Feign Client — Inter-service Calls
81. Resilience4j — Circuit Breaker
82. Distributed Tracing (Micrometer + Zipkin)

**10. TESTING (83–87)**
83. JUnit 5 Basics
84. Mockito — Mocking Dependencies
85. `@SpringBootTest` & `@WebMvcTest`
86. `@DataJpaTest` & Testcontainers
87. Integration Testing Best Practices

**11. PRODUCTION & DEPLOYMENT (88–92)**
88. Building Executable JAR/WAR
89. Dockerizing Spring Boot Apps
90. CI/CD with GitHub Actions
91. Logging in Production (Logback patterns, JSON logs)
92. Monitoring (Actuator + Prometheus + Grafana)

---

## ⚡ The Modern Java/Spring Stack (2026)

| Layer | Pick |
|-------|------|
| **JDK** | 21 LTS (or 17 LTS if older) |
| **Build tool** | Maven (popular) or Gradle (faster) |
| **Framework** | Spring Boot 3.x |
| **Persistence** | Spring Data JPA + Hibernate |
| **Database** | PostgreSQL (prod), H2 (dev/test) |
| **Migration** | Flyway |
| **Validation** | Jakarta Validation (Hibernate Validator) |
| **Mapper** | MapStruct |
| **Tests** | JUnit 5 + Mockito + Testcontainers |
| **Container** | Docker (multi-stage) |
| **Deploy** | Kubernetes / AWS ECS / Azure / GCP |

---

# 1️⃣ JAVA FOUNDATIONS

---

## 1. JDK / JRE / JVM Explained

```
┌───────────────────────────────────────────┐
│ JDK (Java Development Kit)                │
│ ┌─────────────────────────────────────┐   │
│ │ JRE (Java Runtime Environment)      │   │
│ │ ┌─────────────────────────────────┐ │   │
│ │ │ JVM (Java Virtual Machine)      │ │   │
│ │ │  - executes bytecode            │ │   │
│ │ │  - garbage collection           │ │   │
│ │ │  - JIT compiler                 │ │   │
│ │ └─────────────────────────────────┘ │   │
│ │  + Class libraries (java.*)         │   │
│ └─────────────────────────────────────┘   │
│  + Tools: javac, jar, javadoc, jdb...     │
└───────────────────────────────────────────┘
```

- **JVM** runs `.class` (bytecode) files. Platform-specific.
- **JRE** = JVM + standard libraries. Just to RUN Java apps.
- **JDK** = JRE + compiler & tools. To DEVELOP Java apps.

---

## 2. Setup, Hello World, Compile & Run

```bash
# Best practice: use SDKMAN to manage versions
curl -s "https://get.sdkman.io" | bash
sdk install java 21-tem        # Eclipse Temurin (Adoptium)
sdk use java 21-tem
java --version
```

```java
// HelloWorld.java
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hello, World!");
    }
}
```

```bash
javac HelloWorld.java          # compile -> HelloWorld.class
java HelloWorld                # run

# Java 11+ — single-file shortcut
java HelloWorld.java
```

---

## 3. Primitive Types & Wrapper Classes

| Primitive | Size  | Wrapper   | Default |
|-----------|-------|-----------|---------|
| `byte`    | 8 bit | `Byte`    | 0       |
| `short`   | 16    | `Short`   | 0       |
| `int`     | 32    | `Integer` | 0       |
| `long`    | 64    | `Long`    | 0L      |
| `float`   | 32    | `Float`   | 0.0f    |
| `double`  | 64    | `Double`  | 0.0d    |
| `char`    | 16    | `Character` | '\u0000' |
| `boolean` | 1     | `Boolean` | false   |

```java
int a = 42;
Integer b = 42;                      // autoboxing
int c = b;                           // unboxing

// Parsing
int n = Integer.parseInt("123");
double d = Double.parseDouble("3.14");

// Constants
Integer.MAX_VALUE; Integer.MIN_VALUE;

// Use BigInteger / BigDecimal for precision (money!)
import java.math.BigDecimal;
BigDecimal price = new BigDecimal("19.99");
BigDecimal total = price.multiply(BigDecimal.valueOf(3));
```

---

## 4. Strings & String Pool

```java
String a = "hello";                  // string pool (interned)
String b = "hello";                  // same reference as a
String c = new String("hello");      // new heap object
System.out.println(a == b);          // true (same reference)
System.out.println(a == c);          // false
System.out.println(a.equals(c));     // true (compare content)

// Common methods
"hello".length();
"hello".charAt(1);                   // 'e'
"hello".toUpperCase();
"  hi  ".strip();                    // Java 11+; trim() is older
"a,b,c".split(",");
String.join("-", "a", "b", "c");     // "a-b-c"
"hello".substring(1, 4);             // "ell"
"hello".replace("l", "L");
"hello".contains("ell");
"hello".startsWith("he");
String.format("pi = %.2f", 3.14159);

// StringBuilder for many concatenations (mutable, fast)
StringBuilder sb = new StringBuilder();
for (int i = 0; i < 100; i++) sb.append(i).append(",");
String result = sb.toString();

// Text blocks (Java 15+)
String html = """
    <html>
        <body>Hello</body>
    </html>
    """;
```

> **Strings are immutable.** Every modification creates a new object — that's why `StringBuilder` exists.

---

## 5. Operators & Control Flow

```java
// Arithmetic, logical, bitwise — same as C/Java family
int x = 5 + 3;
boolean y = (a > 0) && (b < 10);

// if / else if / else
if (x > 0)      System.out.println("positive");
else if (x < 0) System.out.println("negative");
else            System.out.println("zero");

// switch expression (Java 14+) — much cleaner
String day = switch (dayNum) {
    case 1, 7   -> "weekend";
    case 2,3,4,5,6 -> "weekday";
    default     -> "unknown";
};

// Pattern matching switch (Java 21+)
String describe(Object obj) {
    return switch (obj) {
        case Integer i when i > 0 -> "positive int " + i;
        case Integer i            -> "non-positive int";
        case String s             -> "string: " + s;
        case null                 -> "null";
        default                   -> "other";
    };
}

// Loops
for (int i = 0; i < 10; i++) { ... }
for (String s : list) { ... }                 // enhanced for
while (cond) { ... }
do { ... } while (cond);

// break, continue, labeled break
outer:
for (int i = 0; i < n; i++) {
    for (int j = 0; j < m; j++) {
        if (cond) break outer;
    }
}
```

---

## 6. Arrays

```java
int[] a = new int[5];                        // zeroed
int[] b = {1, 2, 3, 4, 5};
int[][] grid = new int[3][3];                // 2D

a.length;
a[0] = 10;

// Common operations
import java.util.Arrays;
Arrays.sort(b);
int[] copy = Arrays.copyOf(b, b.length);
int[] slice = Arrays.copyOfRange(b, 1, 4);
String s = Arrays.toString(b);
Arrays.fill(a, 7);
boolean eq = Arrays.equals(a, b);

// Stream from array
Arrays.stream(b).sum();
Arrays.stream(b).max().getAsInt();
```

---

## 7. Methods & Varargs

```java
public int add(int a, int b) {
    return a + b;
}

// Varargs — any number of args, treated as array internally
public int sum(int... nums) {
    int total = 0;
    for (int n : nums) total += n;
    return total;
}
sum(1, 2, 3, 4);                  // 10

// Method overloading — same name, different params
public int max(int a, int b)     { return Math.max(a, b); }
public double max(double a, double b) { return Math.max(a, b); }

// Static method
public static int square(int x) { return x * x; }
```

---

## 8. OOP Basics

```java
public class Person {
    // Fields (encapsulated with private)
    private String name;
    private int age;

    // Constructor
    public Person(String name, int age) {
        this.name = name;
        this.age  = age;
    }

    // Getter / setter
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }

    // Instance method
    public String greet() {
        return "Hi, I'm " + name;
    }

    // Static (class-level)
    public static Person ofAge(int age) {
        return new Person("anonymous", age);
    }

    // toString — used by println, debuggers
    @Override
    public String toString() {
        return "Person{name='" + name + "', age=" + age + "}";
    }

    // equals & hashCode — required for Collections
    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof Person p)) return false;     // pattern match
        return age == p.age && name.equals(p.name);
    }
    @Override
    public int hashCode() {
        return Objects.hash(name, age);
    }
}
```

---

## 9. Inheritance, Polymorphism, Abstract, Interfaces

```java
// Abstract class — partial implementation, can't be instantiated
public abstract class Animal {
    protected String name;
    public Animal(String name) { this.name = name; }
    public abstract String speak();             // subclasses MUST implement
    public String describe() { return name + " says " + speak(); }
}

public class Dog extends Animal {
    public Dog(String name) { super(name); }
    @Override public String speak() { return "Woof"; }
}

// Interface — pure contract; can have default & static methods (Java 8+)
public interface Drawable {
    void draw();                                // implicitly abstract
    default void clear() { System.out.println("clearing"); }
    static Drawable empty() { return () -> {}; }
}

// Multiple interfaces
public class Square implements Drawable, Comparable<Square> {
    @Override public void draw() { ... }
    @Override public int compareTo(Square other) { ... }
}

// final — can't be overridden / extended
public final class Constants { ... }
public final void doNotOverride() { ... }

// Polymorphism
Animal a = new Dog("Rex");
System.out.println(a.speak());                  // Woof
```

---

## 10. Exceptions — Checked vs Unchecked

```java
// Checked — compile-time enforced (must catch or declare)
public void readFile() throws IOException {
    Files.readString(Path.of("missing.txt"));
}

// Unchecked — RuntimeException & subclasses; not enforced
throw new IllegalArgumentException("bad input");

// try / catch / finally
try {
    risky();
} catch (IOException e) {
    log.error("io failed", e);
} catch (RuntimeException e) {
    throw e;
} finally {
    cleanup();                  // always runs
}

// Multi-catch
catch (IOException | SQLException e) { ... }

// try-with-resources — auto-closes AutoCloseable
try (var reader = Files.newBufferedReader(path);
     var writer = Files.newBufferedWriter(out)) {
    reader.lines().forEach(writer::write);
}

// Custom exception
public class NotFoundException extends RuntimeException {
    public NotFoundException(String msg) { super(msg); }
}

// Common built-ins
NullPointerException, IllegalArgumentException, IllegalStateException,
IndexOutOfBoundsException, NumberFormatException, ClassCastException,
UnsupportedOperationException, ArithmeticException, IOException, SQLException
```

---

## 11. Generics

```java
// Generic method
public <T> T firstOf(List<T> list) {
    return list.isEmpty() ? null : list.get(0);
}

// Generic class
public class Box<T> {
    private T value;
    public T get() { return value; }
    public void set(T value) { this.value = value; }
}

Box<Integer> b = new Box<>();
b.set(42);

// Bounded types
public <T extends Comparable<T>> T max(List<T> list) {
    return list.stream().max(Comparator.naturalOrder()).orElseThrow();
}

// Wildcards
List<? extends Number> producers;          // can READ Number (covariant)
List<? super Integer>  consumers;          // can WRITE Integer (contravariant)

// PECS — Producer Extends, Consumer Super
public static void copy(List<? extends T> src, List<? super T> dst) { ... }
```

---

## 12. Java 8+ Features

```java
// Lambda expressions
Runnable r = () -> System.out.println("hi");
Comparator<String> byLen = (a, b) -> a.length() - b.length();
Function<Integer, Integer> sq = x -> x * x;

// Method references
list.forEach(System.out::println);         // System.out::println
list.sort(String::compareToIgnoreCase);
Function<String, Integer> parse = Integer::parseInt;
Supplier<List<String>> factory = ArrayList::new;

// Optional — avoid null pollution
Optional<User> user = repo.findByEmail(email);
String name = user.map(User::getName).orElse("unknown");
user.ifPresent(u -> notify(u));
user.orElseThrow(() -> new NotFoundException("no user"));

// Default methods on interfaces (already shown)
// Streams (covered in section 15)
```

---

# 2️⃣ CORE JAVA APIs

---

## 13. Collections Framework

```
              ┌──────────┐
              │ Iterable │
              └─────┬────┘
              ┌─────┴────┐
              │ Collection│
              └┬─────┬───┬┘
        List──┘     │   └──Queue (Deque)
                    Set
```

```java
import java.util.*;

// List — ordered, allows duplicates
List<Integer> list = new ArrayList<>();          // dynamic array, fast random access
List<Integer> linked = new LinkedList<>();       // fast insert/remove at ends
list.add(1); list.add(2);
list.get(0); list.set(0, 99); list.remove(0);
list.size(); list.contains(99); list.indexOf(99);

// Immutable list (Java 9+)
List<Integer> immut = List.of(1, 2, 3);

// Set — unique elements
Set<String> set = new HashSet<>();               // O(1) avg, no order
Set<String> ordered = new LinkedHashSet<>();     // insertion order
Set<String> sorted = new TreeSet<>();            // sorted

// Map — key/value
Map<String, Integer> map = new HashMap<>();
map.put("a", 1); map.put("b", 2);
map.get("a"); map.getOrDefault("c", 0);
map.containsKey("a"); map.containsValue(1);
map.remove("a");
for (var e : map.entrySet()) {
    System.out.println(e.getKey() + "=" + e.getValue());
}

// Map types
new HashMap<>();           // unordered, fastest
new LinkedHashMap<>();     // insertion order
new TreeMap<>();           // sorted by key
new ConcurrentHashMap<>(); // thread-safe

// Queue / Deque
Queue<Integer> q = new LinkedList<>();
q.offer(1); q.poll(); q.peek();

Deque<Integer> stack = new ArrayDeque<>();
stack.push(1); stack.pop(); stack.peek();         // use as stack

// PriorityQueue (heap)
PriorityQueue<Integer> pq = new PriorityQueue<>();
pq.offer(5); pq.offer(1); pq.poll();              // returns 1
PriorityQueue<Integer> max = new PriorityQueue<>(Comparator.reverseOrder());
```

---

## 14. Iterator, Comparable vs Comparator

```java
// Iterator
Iterator<Integer> it = list.iterator();
while (it.hasNext()) {
    int v = it.next();
    if (v < 0) it.remove();             // safe removal during iteration
}

// Comparable — natural ordering, implemented by the class
public class User implements Comparable<User> {
    @Override public int compareTo(User other) {
        return this.age - other.age;
    }
}
Collections.sort(users);

// Comparator — external ordering, more flexible
Comparator<User> byName = Comparator.comparing(User::getName);
Comparator<User> byAgeDesc = Comparator.comparingInt(User::getAge).reversed();
Comparator<User> chained = byAgeDesc.thenComparing(User::getName);

users.sort(byName);
users.sort(Comparator.comparing(User::getCreatedAt).reversed());
```

---

## 15. Streams API

```java
import java.util.stream.*;

List<Integer> nums = List.of(1, 2, 3, 4, 5);

// Filter + map + collect
List<Integer> doubled = nums.stream()
    .filter(n -> n % 2 == 0)
    .map(n -> n * 2)
    .collect(Collectors.toList());          // [4, 8]

// Modern: .toList() (Java 16+) — immutable
List<Integer> result = nums.stream().filter(n -> n > 2).toList();

// Aggregations
int sum = nums.stream().mapToInt(Integer::intValue).sum();
double avg = nums.stream().mapToInt(Integer::intValue).average().orElse(0);
long count = nums.stream().filter(n -> n > 2).count();

// Reduce
int product = nums.stream().reduce(1, (a, b) -> a * b);

// Collectors
Map<Boolean, List<Integer>> split = nums.stream()
    .collect(Collectors.partitioningBy(n -> n % 2 == 0));

Map<String, List<User>> byCity = users.stream()
    .collect(Collectors.groupingBy(User::getCity));

Map<String, Long> countByCity = users.stream()
    .collect(Collectors.groupingBy(User::getCity, Collectors.counting()));

String csv = nums.stream().map(Object::toString).collect(Collectors.joining(", "));

// Sorting
List<User> sorted = users.stream()
    .sorted(Comparator.comparingInt(User::getAge).reversed())
    .toList();

// Find / match
Optional<User> first = users.stream().filter(u -> u.getAge() > 30).findFirst();
boolean any = users.stream().anyMatch(u -> u.getAge() > 65);
boolean all = users.stream().allMatch(u -> u.getAge() > 0);
boolean none = users.stream().noneMatch(u -> u.getAge() < 0);

// Parallel — use CAREFULLY for CPU-bound work on big data
long total = nums.parallelStream().mapToLong(Integer::longValue).sum();

// Stream of files lazily
try (Stream<String> lines = Files.lines(Path.of("big.log"))) {
    lines.filter(l -> l.contains("ERROR")).forEach(System.out::println);
}
```

---

## 16. Functional Interfaces

```java
// Built-in (java.util.function)
Predicate<String> nonEmpty = s -> !s.isEmpty();
Function<String, Integer> length = String::length;
BiFunction<Integer, Integer, Integer> add = Integer::sum;
Supplier<List<String>> newList = ArrayList::new;
Consumer<String> printer = System.out::println;
UnaryOperator<Integer> increment = x -> x + 1;
BinaryOperator<Integer> sum = Integer::sum;

// Combine
Predicate<String> nonEmptyAndLong = nonEmpty.and(s -> s.length() > 5);
Function<String, Integer> twice = length.andThen(n -> n * 2);

// Custom functional interface
@FunctionalInterface
interface Transformer<T, R> {
    R transform(T input);
}
```

---

## 17. Concurrency Basics

```java
// Thread (rarely used directly)
Thread t = new Thread(() -> System.out.println("hi"));
t.start(); t.join();

// Runnable / Callable
Runnable r = () -> doWork();
Callable<Integer> c = () -> 42;

// ExecutorService (the right way)
import java.util.concurrent.*;
ExecutorService exec = Executors.newFixedThreadPool(4);

Future<Integer> future = exec.submit(() -> heavyComputation());
Integer result = future.get(5, TimeUnit.SECONDS);

exec.shutdown();
exec.awaitTermination(60, TimeUnit.SECONDS);

// Common factories
Executors.newCachedThreadPool();           // grows as needed
Executors.newSingleThreadExecutor();
Executors.newScheduledThreadPool(2);
Executors.newVirtualThreadPerTaskExecutor();   // Java 21+ — virtual threads (Project Loom)

// Virtual threads (Java 21+) — millions cheap threads
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    IntStream.range(0, 10_000).forEach(i ->
        executor.submit(() -> { Thread.sleep(1000); return i; }));
}
```

---

## 18. Synchronized, volatile, Atomic

```java
// synchronized — mutex
public synchronized void increment() { count++; }

// or fine-grained
private final Object lock = new Object();
public void increment() {
    synchronized (lock) { count++; }
}

// volatile — ensures visibility (NOT atomicity)
private volatile boolean running = true;

// Atomic — lock-free atomics
import java.util.concurrent.atomic.*;
AtomicInteger counter = new AtomicInteger();
counter.incrementAndGet();
counter.compareAndSet(5, 10);

AtomicReference<String> ref = new AtomicReference<>("hello");

// Concurrent collections — thread-safe & efficient
ConcurrentHashMap<String, Integer> map = new ConcurrentHashMap<>();
CopyOnWriteArrayList<String> list = new CopyOnWriteArrayList<>();
BlockingQueue<Task> queue = new LinkedBlockingQueue<>();

// Locks
ReentrantLock lock = new ReentrantLock();
lock.lock();
try { ... } finally { lock.unlock(); }

ReadWriteLock rwLock = new ReentrantReadWriteLock();   // many readers OR one writer
```

---

## 19. CompletableFuture

```java
// Async with CompletableFuture
CompletableFuture<String> f = CompletableFuture.supplyAsync(() -> {
    return slowFetch();
});

f.thenApply(s -> s.toUpperCase())
 .thenAccept(System.out::println)
 .exceptionally(e -> { log.error(e.getMessage()); return null; });

// Combine multiple
var f1 = CompletableFuture.supplyAsync(() -> fetchUser(id));
var f2 = CompletableFuture.supplyAsync(() -> fetchOrders(id));

CompletableFuture<UserWithOrders> combined = f1.thenCombine(f2, (u, o) -> new UserWithOrders(u, o));

// Wait for all
CompletableFuture.allOf(f1, f2, f3).join();

// First to complete
CompletableFuture.anyOf(f1, f2).thenAccept(System.out::println);

// Custom executor
ExecutorService exec = Executors.newFixedThreadPool(8);
CompletableFuture.supplyAsync(() -> work(), exec);
```

---

## 20. File I/O (NIO.2)

```java
import java.nio.file.*;
import java.io.*;

Path p = Path.of("data.txt");

// Read
String all = Files.readString(p);                    // whole file
List<String> lines = Files.readAllLines(p);
try (Stream<String> s = Files.lines(p)) {
    s.forEach(System.out::println);                 // streaming
}
byte[] bytes = Files.readAllBytes(p);

// Write
Files.writeString(p, "hello");
Files.write(p, List.of("line1","line2"));
Files.write(p, bytes, StandardOpenOption.APPEND);

// Files / dirs
Files.exists(p); Files.isDirectory(p); Files.size(p);
Files.createDirectories(Path.of("a/b/c"));
Files.copy(src, dst, StandardCopyOption.REPLACE_EXISTING);
Files.move(src, dst);
Files.delete(p);
Files.walk(Path.of(".")).filter(Files::isRegularFile).forEach(System.out::println);

// Buffered for big files
try (BufferedReader r = Files.newBufferedReader(p)) {
    String line;
    while ((line = r.readLine()) != null) { ... }
}
```

---

## 21. Date & Time API

```java
import java.time.*;
import java.time.format.DateTimeFormatter;

LocalDate today = LocalDate.now();           // 2026-05-07
LocalTime now   = LocalTime.now();
LocalDateTime ldt = LocalDateTime.now();
ZonedDateTime zdt = ZonedDateTime.now();
Instant ts = Instant.now();                  // UTC, epoch-based — STORE THIS in DBs

// Build
LocalDate dob = LocalDate.of(1995, 5, 15);
LocalDateTime appointment = LocalDateTime.of(2026, 6, 1, 10, 30);

// Arithmetic
LocalDate tomorrow = today.plusDays(1);
LocalDate lastYear = today.minusYears(1);
Duration d = Duration.between(start, end);
Period p   = Period.between(dob, today);

// Compare
today.isBefore(other); today.isAfter(other); today.isEqual(other);

// Format / parse
DateTimeFormatter fmt = DateTimeFormatter.ofPattern("dd-MM-yyyy");
String s = today.format(fmt);
LocalDate parsed = LocalDate.parse("07-05-2026", fmt);

// ISO format (default)
ldt.toString();                              // 2026-05-07T10:30:00
LocalDateTime.parse("2026-05-07T10:30:00");

// Zones
ZoneId tokyo = ZoneId.of("Asia/Tokyo");
ZonedDateTime zt = ZonedDateTime.now(tokyo);

// Old Date (avoid in new code; convert if you must)
Date legacy = Date.from(Instant.now());
Instant back = legacy.toInstant();
```

---

## 22. Annotations & Reflection

```java
// Built-in annotations
@Override
@Deprecated(since = "1.2", forRemoval = true)
@SuppressWarnings("unchecked")
@FunctionalInterface

// Custom annotation
import java.lang.annotation.*;

@Retention(RetentionPolicy.RUNTIME)         // visible at runtime
@Target(ElementType.METHOD)
public @interface Loggable {
    String value() default "";
}

@Loggable("user-action")
public void doStuff() { ... }

// Reflection — read annotations
Method m = MyClass.class.getMethod("doStuff");
if (m.isAnnotationPresent(Loggable.class)) {
    String tag = m.getAnnotation(Loggable.class).value();
}

// Reflection basics (use sparingly!)
Class<?> cls = Class.forName("com.example.User");
Object instance = cls.getDeclaredConstructor().newInstance();
Field f = cls.getDeclaredField("name");
f.setAccessible(true);
f.set(instance, "Alice");
Method method = cls.getMethod("getName");
String name = (String) method.invoke(instance);
```

---

# 3️⃣ JAVA ADVANCED

---

## 23. JVM Memory Model & GC

```
┌────────────────────────────────────┐
│ JVM Memory                         │
├────────────────────────────────────┤
│ Heap (objects, GC managed)         │
│ ├ Young Gen (Eden + Survivor)      │ ← short-lived objects
│ └ Old Gen (Tenured)                │ ← long-lived
├────────────────────────────────────┤
│ Metaspace (class metadata)         │ (replaced PermGen in Java 8)
├────────────────────────────────────┤
│ Stack (per-thread, locals + frames)│
├────────────────────────────────────┤
│ Code cache (JIT-compiled methods)  │
└────────────────────────────────────┘
```

```bash
# Common JVM flags
-Xms512m -Xmx2g                      # initial / max heap
-XX:+UseG1GC                         # G1 collector (default 9+)
-XX:+UseZGC                          # low-latency (Java 15+)
-XX:+HeapDumpOnOutOfMemoryError
-XX:HeapDumpPath=./heapdump.hprof
-Xlog:gc*:file=gc.log                # GC logging

# Profiling tools
jps                       # list JVMs
jstat -gc <pid>           # GC stats
jcmd <pid> Thread.print   # thread dump
jcmd <pid> GC.heap_dump   # heap dump
```

---

## 24. Records, Sealed Classes, Pattern Matching (Java 17+)

```java
// Record — immutable data class with auto equals/hashCode/toString
public record User(String name, int age) {}

User u = new User("Alice", 25);
u.name(); u.age();
// also gets: equals, hashCode, toString — for free

// Compact constructor for validation
public record Email(String value) {
    public Email {
        if (!value.contains("@")) throw new IllegalArgumentException();
    }
}

// Sealed classes — restricted inheritance
public sealed interface Shape permits Circle, Square, Triangle {}
public final class Circle    implements Shape { ... }
public final class Square    implements Shape { ... }
public final class Triangle  implements Shape { ... }

// Compiler now KNOWS all subtypes — exhaustive switch
double area(Shape s) {
    return switch (s) {
        case Circle c   -> Math.PI * c.radius() * c.radius();
        case Square sq  -> sq.side() * sq.side();
        case Triangle t -> 0.5 * t.base() * t.height();
        // no default needed — exhaustive!
    };
}

// instanceof pattern matching
if (obj instanceof User u && u.age() >= 18) {
    System.out.println(u.name() + " is adult");
}
```

---

## 25. Java Modules

```java
// module-info.java (in src root of module)
module com.myapp {
    requires java.base;                        // implicit
    requires java.sql;
    requires transitive com.myapp.shared;       // re-export
    exports  com.myapp.api;                     // public to others
    opens    com.myapp.entity to org.hibernate; // for reflection
    uses     com.myapp.spi.Provider;
    provides com.myapp.spi.Provider with com.myapp.impl.MyProvider;
}
```

> Most non-modular projects (including Spring Boot) just rely on the classpath. Modules matter for libraries with strong encapsulation.

---

## 26. Maven Project Structure

```
myapp/
├── pom.xml
├── src/
│   ├── main/
│   │   ├── java/         com/myapp/...
│   │   └── resources/    application.yml
│   └── test/
│       ├── java/
│       └── resources/
└── target/                 # build output (gitignore)
```

```xml
<!-- pom.xml -->
<project xmlns="http://maven.apache.org/POM/4.0.0">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.myapp</groupId>
    <artifactId>myapp</artifactId>
    <version>0.0.1-SNAPSHOT</version>
    <packaging>jar</packaging>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.3.0</version>
    </parent>

    <properties>
        <java.version>21</java.version>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>
</project>
```

```bash
mvn clean install              # build + run tests
mvn spring-boot:run            # run app
mvn test                       # tests only
mvn package -DskipTests        # jar without tests
mvn dependency:tree            # see dep tree
```

---

## 27. Gradle Project Structure

```kotlin
// build.gradle.kts
plugins {
    java
    id("org.springframework.boot") version "3.3.0"
    id("io.spring.dependency-management") version "1.1.5"
}

group   = "com.myapp"
version = "0.0.1-SNAPSHOT"

java { toolchain { languageVersion.set(JavaLanguageVersion.of(21)) } }

repositories { mavenCentral() }

dependencies {
    implementation("org.springframework.boot:spring-boot-starter-web")
    implementation("org.springframework.boot:spring-boot-starter-data-jpa")
    runtimeOnly("org.postgresql:postgresql")
    testImplementation("org.springframework.boot:spring-boot-starter-test")
}

tasks.test { useJUnitPlatform() }
```

```bash
./gradlew bootRun
./gradlew test
./gradlew build
./gradlew dependencies
```

---

## 28. Logging with SLF4J + Logback

```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

public class UserService {
    private static final Logger log = LoggerFactory.getLogger(UserService.class);

    public User findById(Long id) {
        log.debug("Looking up user {}", id);            // lazy, parameterized
        try {
            return repo.findById(id).orElseThrow();
        } catch (Exception e) {
            log.error("User lookup failed for id={}", id, e);
            throw e;
        }
    }
}
```

```xml
<!-- src/main/resources/logback-spring.xml -->
<configuration>
    <appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <pattern>%d{HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>
        </encoder>
    </appender>

    <logger name="com.myapp" level="DEBUG"/>
    <root level="INFO">
        <appender-ref ref="STDOUT"/>
    </root>
</configuration>
```

---

# 4️⃣ SPRING BOOT FOUNDATIONS

---

## 29. Spring vs Spring Boot

- **Spring Framework** = comprehensive Java framework (DI, MVC, AOP, security…). Lots of XML/config historically.
- **Spring Boot** = opinionated layer on top:
    - Auto-configuration (sensible defaults)
    - Embedded servers (Tomcat, Netty)
    - Starter dependencies (one dep brings the right combo)
    - Actuator (health/metrics out of the box)
    - No XML — just code & YAML

---

## 30. Project Setup

Easiest: **start.spring.io**, pick:
- Project: Maven / Gradle
- Language: Java
- Spring Boot version: latest 3.x
- Java: 17 or 21
- Dependencies: Spring Web, Spring Data JPA, Validation, etc.

```java
// MyappApplication.java
@SpringBootApplication
public class MyappApplication {
    public static void main(String[] args) {
        SpringApplication.run(MyappApplication.class, args);
    }
}
```

`@SpringBootApplication` = `@Configuration` + `@EnableAutoConfiguration` + `@ComponentScan`.

---

## 31. Project Structure & Configuration

```
src/main/java/com/myapp/
├── MyappApplication.java
├── controller/
├── service/
├── repository/
├── entity/
├── dto/
├── config/
└── exception/

src/main/resources/
├── application.yml
├── application-dev.yml
├── application-prod.yml
└── static/                # served as-is by Spring
```

```yaml
# application.yml
server:
  port: 8080
  servlet:
    context-path: /api

spring:
  application:
    name: myapp
  datasource:
    url: jdbc:postgresql://localhost:5432/myapp
    username: ${DB_USER}
    password: ${DB_PASS}
  jpa:
    hibernate:
      ddl-auto: validate
    properties:
      hibernate:
        format_sql: true
    show-sql: false
  jackson:
    default-property-inclusion: NON_NULL

logging:
  level:
    com.myapp: DEBUG
    org.hibernate.SQL: DEBUG
```

---

## 32. Spring Boot Starters

| Starter | What it brings |
|---------|----------------|
| `spring-boot-starter-web` | Spring MVC + embedded Tomcat |
| `spring-boot-starter-data-jpa` | Spring Data JPA + Hibernate |
| `spring-boot-starter-security` | Spring Security |
| `spring-boot-starter-validation` | Bean Validation (Hibernate Validator) |
| `spring-boot-starter-actuator` | Health, metrics, info |
| `spring-boot-starter-test` | JUnit 5, Mockito, AssertJ, Spring Test |
| `spring-boot-starter-webflux` | Reactive (non-blocking) web |
| `spring-boot-starter-data-redis` | Redis client + auto-config |
| `spring-boot-starter-mail` | JavaMailSender |
| `spring-boot-starter-thymeleaf` | Thymeleaf templating |

---

## 33. Inversion of Control & DI

**IoC**: framework manages object creation/wiring. **DI**: dependencies are injected, not created internally.

```java
// Without DI — tight coupling
public class UserService {
    private UserRepository repo = new UserRepositoryImpl();   // hardcoded
}

// With DI — Spring manages it
@Service
public class UserService {
    private final UserRepository repo;
    public UserService(UserRepository repo) { this.repo = repo; }   // injected
}
```

---

## 34. `@Component`, `@Service`, `@Repository`, `@Controller`

All are stereotypes — Spring scans for them and registers as beans.

```java
@Component       // generic Spring-managed bean
@Service         // marker for service layer (business logic)
@Repository      // data access; also adds DB exception translation
@Controller      // web layer (returns view names)
@RestController  // = @Controller + @ResponseBody (returns JSON/XML)
@Configuration   // class containing @Bean methods
```

---

## 35. `@Autowired` & Constructor Injection

```java
// ❌ Field injection (avoid — hard to test, hides dependencies)
@Service
public class OrderService {
    @Autowired private UserRepository userRepo;
}

// ✅ Constructor injection (recommended)
@Service
public class OrderService {
    private final UserRepository userRepo;
    private final EmailService email;

    public OrderService(UserRepository userRepo, EmailService email) {
        this.userRepo = userRepo;
        this.email    = email;
    }
}

// With Lombok (less boilerplate)
@Service
@RequiredArgsConstructor             // generates constructor for finals
public class OrderService {
    private final UserRepository userRepo;
    private final EmailService    email;
}

// Setter injection — for optional dependencies
@Autowired(required = false)
public void setCache(Cache cache) { this.cache = cache; }
```

---

## 36. Configuration Classes

```java
@Configuration
public class AppConfig {
    @Bean
    public RestTemplate restTemplate() {
        return new RestTemplate();
    }

    @Bean
    @ConditionalOnProperty(name = "app.cache.enabled", havingValue = "true")
    public Cache cache() { return new InMemoryCache(); }

    @Bean
    public ObjectMapper objectMapper() {
        return new ObjectMapper()
            .registerModule(new JavaTimeModule())
            .disable(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS);
    }
}
```

---

## 37. Profiles

```yaml
# application.yml — common
spring:
  profiles:
    active: dev

# application-dev.yml
spring:
  datasource:
    url: jdbc:h2:mem:testdb

# application-prod.yml
spring:
  datasource:
    url: jdbc:postgresql://prod-host/myapp
```

```java
@Service
@Profile("dev")           // bean only registered in dev profile
public class FakeEmailService implements EmailService { ... }

@Service
@Profile({"prod", "staging"})
public class RealEmailService implements EmailService { ... }
```

```bash
java -jar app.jar --spring.profiles.active=prod
# Or env: SPRING_PROFILES_ACTIVE=prod
```

---

## 38. `@Value`, `@ConfigurationProperties`

```java
// Single value
@Value("${app.name:DefaultName}")          // : provides default
private String appName;

// Group of properties — preferred
@Component
@ConfigurationProperties(prefix = "app.mail")
@Data                                       // Lombok getters/setters
public class MailProperties {
    private String host;
    private int    port;
    private String username;
    private String password;
    private boolean tls = true;
}

// application.yml
app:
  mail:
    host: smtp.example.com
    port: 587
    username: noreply
    password: secret
    tls: true

// Use anywhere
@Service
@RequiredArgsConstructor
public class EmailService {
    private final MailProperties props;
}
```

---

## 39. Auto-Configuration Magic

When you add a starter (e.g. `spring-boot-starter-data-jpa`):
- Spring Boot scans the classpath
- Finds Hibernate, JDBC, etc.
- Reads `application.yml` for `spring.datasource.*`
- Auto-creates `DataSource`, `EntityManagerFactory`, transaction manager, repositories…

You can override any auto-configured bean by defining your own `@Bean`.

```bash
# Debug what was auto-configured
java -jar app.jar --debug
# Or hit /actuator/conditions
```

---

## 40. Application Lifecycle

```java
// CommandLineRunner — runs once at startup
@Component
@RequiredArgsConstructor
public class DataSeeder implements CommandLineRunner {
    private final UserRepository repo;
    @Override public void run(String... args) {
        if (repo.count() == 0) {
            repo.save(new User("admin", "admin@example.com"));
        }
    }
}

// Lifecycle annotations
@Component
public class SomeBean {
    @PostConstruct
    public void init() { System.out.println("after construction"); }

    @PreDestroy
    public void cleanup() { System.out.println("before shutdown"); }
}

// ApplicationListener
@Component
public class StartupListener {
    @EventListener(ApplicationReadyEvent.class)
    public void onReady() { System.out.println("app fully ready"); }
}
```

---

# 5️⃣ BUILDING REST APIs

---

## 41. `@RestController` Basics

```java
@RestController
@RequestMapping("/api/users")
public class UserController {

    @GetMapping
    public List<User> all() { return List.of(); }

    @GetMapping("/{id}")
    public User one(@PathVariable Long id) { return null; }
}
```

---

## 42. Mappings

```java
@GetMapping("/users")
@PostMapping("/users")
@PutMapping("/users/{id}")
@PatchMapping("/users/{id}")
@DeleteMapping("/users/{id}")

// Equivalent
@RequestMapping(value = "/users", method = RequestMethod.GET)

// Multiple paths / consumes / produces
@PostMapping(value = "/users", consumes = "application/json", produces = "application/json")
```

---

## 43. Path Variables, Request Params, Request Body

```java
@RestController
@RequestMapping("/api")
public class ApiController {

    @GetMapping("/users/{id}")
    public User getUser(@PathVariable Long id) { ... }

    // GET /api/search?q=foo&page=2&size=20
    @GetMapping("/search")
    public List<User> search(@RequestParam String q,
                             @RequestParam(defaultValue = "0") int page,
                             @RequestParam(defaultValue = "20") int size) {
        return ...;
    }

    @PostMapping("/users")
    public User create(@RequestBody @Valid CreateUserDto dto) {
        return userService.create(dto);
    }

    @GetMapping("/me")
    public User me(@RequestHeader("Authorization") String auth) { ... }

    @GetMapping("/cookie")
    public void cookie(@CookieValue(name = "session", required = false) String session) { ... }
}
```

---

## 44. ResponseEntity & Status Codes

```java
@PostMapping
public ResponseEntity<User> create(@RequestBody @Valid CreateUserDto dto) {
    User u = service.create(dto);
    URI location = URI.create("/api/users/" + u.getId());
    return ResponseEntity.created(location).body(u);
}

@GetMapping("/{id}")
public ResponseEntity<User> get(@PathVariable Long id) {
    return service.findById(id)
        .map(ResponseEntity::ok)
        .orElse(ResponseEntity.notFound().build());
}

@DeleteMapping("/{id}")
public ResponseEntity<Void> delete(@PathVariable Long id) {
    service.delete(id);
    return ResponseEntity.noContent().build();        // 204
}

// Or with @ResponseStatus
@PostMapping
@ResponseStatus(HttpStatus.CREATED)
public User create(@RequestBody CreateUserDto dto) { ... }
```

---

## 45. Bean Validation

```java
public record CreateUserDto(
    @NotBlank @Size(min = 2, max = 50)
    String name,

    @NotBlank @Email
    String email,

    @NotNull @Min(0) @Max(150)
    Integer age,

    @NotBlank @Size(min = 8)
    String password
) {}

@PostMapping("/users")
public User create(@RequestBody @Valid CreateUserDto dto) {
    return service.create(dto);
}

// Validate path variables / query params (need @Validated on class)
@RestController
@Validated
@RequestMapping("/api/users")
public class UserController {
    @GetMapping("/{id}")
    public User get(@PathVariable @Positive Long id) { ... }
}

// Common annotations
@NotNull, @NotBlank, @NotEmpty,
@Size(min=, max=), @Min, @Max, @Positive, @Negative,
@Email, @Pattern(regexp=),
@Past, @Future, @PastOrPresent, @FutureOrPresent
```

---

## 46. Exception Handling — `@ControllerAdvice`

```java
public class NotFoundException extends RuntimeException {
    public NotFoundException(String msg) { super(msg); }
}

public record ErrorResponse(String error, String message, Instant timestamp) {}

@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(NotFoundException.class)
    @ResponseStatus(HttpStatus.NOT_FOUND)
    public ErrorResponse handleNotFound(NotFoundException e) {
        return new ErrorResponse("NOT_FOUND", e.getMessage(), Instant.now());
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    public Map<String, String> handleValidation(MethodArgumentNotValidException e) {
        Map<String, String> errors = new HashMap<>();
        e.getBindingResult().getFieldErrors().forEach(err ->
            errors.put(err.getField(), err.getDefaultMessage()));
        return errors;
    }

    @ExceptionHandler(Exception.class)
    @ResponseStatus(HttpStatus.INTERNAL_SERVER_ERROR)
    public ErrorResponse handleAll(Exception e) {
        log.error("Unhandled exception", e);
        return new ErrorResponse("INTERNAL", "Something went wrong", Instant.now());
    }
}
```

---

## 47. DTOs and MapStruct

```java
// Entity (database)
@Entity
public class User {
    @Id @GeneratedValue Long id;
    String name;
    String email;
    String passwordHash;             // never expose this!
}

// DTOs
public record UserDto(Long id, String name, String email) {}
public record CreateUserDto(@NotBlank String name, @Email String email, @Size(min=8) String password) {}

// Manual mapping is fine for small projects
public UserDto toDto(User u) { return new UserDto(u.getId(), u.getName(), u.getEmail()); }

// MapStruct — generates the mapping at compile time
@Mapper(componentModel = "spring")
public interface UserMapper {
    UserDto toDto(User user);
    @Mapping(target = "id", ignore = true)
    @Mapping(target = "passwordHash", source = "password")
    User toEntity(CreateUserDto dto);
}

// Maven plugin needed:  org.mapstruct:mapstruct-processor
```

---

## 48. Pagination & Sorting

```java
// Spring Data — built-in
@GetMapping
public Page<UserDto> list(Pageable pageable) {
    return repo.findAll(pageable).map(mapper::toDto);
}

// Client: GET /api/users?page=0&size=20&sort=name,asc&sort=createdAt,desc

// Manual
@GetMapping
public Page<UserDto> list(
        @RequestParam(defaultValue = "0") int page,
        @RequestParam(defaultValue = "20") int size,
        @RequestParam(defaultValue = "id") String sortBy) {
    var pageable = PageRequest.of(page, size, Sort.by(sortBy));
    return repo.findAll(pageable).map(mapper::toDto);
}
```

---

## 49. File Upload & Download

```java
@PostMapping(value = "/upload", consumes = "multipart/form-data")
public Map<String, String> upload(@RequestParam("file") MultipartFile file) throws IOException {
    if (file.isEmpty()) throw new IllegalArgumentException("empty file");
    if (file.getSize() > 5 * 1024 * 1024) throw new IllegalArgumentException("too large");
    Path dest = Path.of("uploads").resolve(file.getOriginalFilename());
    Files.createDirectories(dest.getParent());
    file.transferTo(dest);
    return Map.of("filename", file.getOriginalFilename(), "size", String.valueOf(file.getSize()));
}

@GetMapping("/download/{name}")
public ResponseEntity<Resource> download(@PathVariable String name) throws IOException {
    Path p = Path.of("uploads", name);
    if (!Files.exists(p)) return ResponseEntity.notFound().build();
    var resource = new InputStreamResource(Files.newInputStream(p));
    return ResponseEntity.ok()
        .contentType(MediaType.APPLICATION_OCTET_STREAM)
        .header(HttpHeaders.CONTENT_DISPOSITION, "attachment; filename=\"" + name + "\"")
        .body(resource);
}
```

```yaml
# application.yml — limits
spring:
  servlet:
    multipart:
      max-file-size:    10MB
      max-request-size: 10MB
```

---

## 50. OpenAPI / Swagger Docs

```xml
<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
    <version>2.5.0</version>
</dependency>
```

Visit `/swagger-ui.html` and `/v3/api-docs`. Annotate for richer docs:

```java
@Tag(name = "Users", description = "User management API")
@RestController
public class UserController {

    @Operation(summary = "Get user by ID")
    @ApiResponses({
        @ApiResponse(responseCode = "200", description = "Found"),
        @ApiResponse(responseCode = "404", description = "Not found"),
    })
    @GetMapping("/{id}")
    public UserDto get(@Parameter(description = "User ID") @PathVariable Long id) { ... }
}
```

---

# 6️⃣ DATA ACCESS — SPRING DATA JPA

---

## 51. Setup

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
<dependency>
    <groupId>org.postgresql</groupId>
    <artifactId>postgresql</artifactId>
    <scope>runtime</scope>
</dependency>
<!-- For dev/test -->
<dependency>
    <groupId>com.h2database</groupId>
    <artifactId>h2</artifactId>
    <scope>runtime</scope>
</dependency>
```

```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/myapp
    username: ${DB_USER}
    password: ${DB_PASS}
  jpa:
    hibernate:
      ddl-auto: validate            # NEVER use 'update' or 'create-drop' in prod
    properties:
      hibernate:
        format_sql: true
        jdbc.batch_size: 20
    open-in-view: false             # disable OSIV antipattern
```

---

## 52. `@Entity`

```java
@Entity
@Table(name = "users")
@Getter @Setter
@NoArgsConstructor
public class User {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, length = 50)
    private String name;

    @Column(nullable = false, unique = true)
    private String email;

    @Column(name = "password_hash", nullable = false)
    private String passwordHash;

    @Enumerated(EnumType.STRING)
    private Role role = Role.USER;

    @CreationTimestamp
    private Instant createdAt;

    @UpdateTimestamp
    private Instant updatedAt;
}
```

ID generation strategies:
- `IDENTITY` — DB auto-increment (Postgres serial / MySQL auto_increment)
- `SEQUENCE` — explicit DB sequence
- `UUID` — `@GeneratedValue(strategy = UUID)` (Hibernate 6+)

---

## 53. Relationships

```java
// One-to-many / many-to-one
@Entity
public class User {
    @Id @GeneratedValue Long id;
    @OneToMany(mappedBy = "author", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<Post> posts = new ArrayList<>();
}

@Entity
public class Post {
    @Id @GeneratedValue Long id;
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "user_id")
    private User author;
}

// One-to-one
@OneToOne(fetch = FetchType.LAZY)
@JoinColumn(name = "profile_id")
private Profile profile;

// Many-to-many
@ManyToMany
@JoinTable(name = "user_role",
    joinColumns        = @JoinColumn(name = "user_id"),
    inverseJoinColumns = @JoinColumn(name = "role_id"))
private Set<Role> roles = new HashSet<>();
```

---

## 54. Cascade & Fetch Types

```
Cascade types:
  PERSIST, MERGE, REMOVE, REFRESH, DETACH, ALL

Fetch types:
  EAGER  — load immediately (default for @ManyToOne, @OneToOne)
  LAZY   — load on first access (default for @OneToMany, @ManyToMany)
```

> **Best practice:** make EVERYTHING lazy. Force-load with `JOIN FETCH` or entity graphs when needed. Eager fetch is the #1 cause of N+1 queries and slow APIs.

```java
@ManyToOne(fetch = FetchType.LAZY)             // override eager default
private User author;

// Solving N+1
@Query("SELECT p FROM Post p JOIN FETCH p.author WHERE p.published = true")
List<Post> findPublishedWithAuthor();

// Or @EntityGraph
@EntityGraph(attributePaths = {"author", "tags"})
List<Post> findAll();
```

---

## 55. Spring Data JPA Repositories

```java
public interface UserRepository extends JpaRepository<User, Long> {
}

// You GET FOR FREE:
// - save(entity), saveAll(list)
// - findById(id), findAll(), findAllById(ids)
// - existsById(id), count()
// - deleteById(id), delete(entity), deleteAll()
// - Pagination & sorting via Pageable / Sort

// Inject and use
@Service
@RequiredArgsConstructor
public class UserService {
    private final UserRepository repo;

    public User create(CreateUserDto dto) {
        return repo.save(new User(dto.name(), dto.email()));
    }

    public User getById(Long id) {
        return repo.findById(id)
            .orElseThrow(() -> new NotFoundException("user " + id));
    }
}
```

---

## 56. Derived Query Methods

Spring Data parses method names and generates queries:

```java
public interface UserRepository extends JpaRepository<User, Long> {

    Optional<User> findByEmail(String email);

    List<User> findByRole(Role role);

    List<User> findByAgeGreaterThanEqual(int age);

    List<User> findByNameContainingIgnoreCase(String name);

    List<User> findByCreatedAtBetween(Instant start, Instant end);

    List<User> findByRoleAndAgeGreaterThan(Role role, int age);

    List<User> findTop5ByOrderByCreatedAtDesc();

    long countByRole(Role role);

    boolean existsByEmail(String email);

    void deleteByEmail(String email);
}
```

Keywords: `And`, `Or`, `Between`, `LessThan`, `GreaterThan`, `Like`, `In`, `OrderBy`, `Top`, `Distinct`, `Containing`, `IgnoreCase`, …

---

## 57. JPQL & `@Query`

```java
public interface UserRepository extends JpaRepository<User, Long> {

    // JPQL — query against ENTITY model, not tables
    @Query("SELECT u FROM User u WHERE u.email = :email")
    Optional<User> byEmail(@Param("email") String email);

    @Query("SELECT u FROM User u WHERE u.createdAt > :since ORDER BY u.createdAt DESC")
    List<User> recent(@Param("since") Instant since);

    // Update
    @Modifying
    @Transactional
    @Query("UPDATE User u SET u.role = :role WHERE u.id = :id")
    int updateRole(@Param("id") Long id, @Param("role") Role role);

    // Projection (DTO direct)
    @Query("SELECT new com.myapp.dto.UserSummary(u.id, u.name) FROM User u")
    List<UserSummary> summaries();
}
```

---

## 58. Native Queries

```java
@Query(value = "SELECT * FROM users WHERE LENGTH(name) > :len",
       nativeQuery = true)
List<User> withLongNames(@Param("len") int len);

// Native + DTO projection
public interface UserSummaryProjection {
    Long getId();
    String getName();
}

@Query(value = """
    SELECT id, name FROM users
    WHERE created_at > :since
    """, nativeQuery = true)
List<UserSummaryProjection> recent(Instant since);
```

---

## 59. Transactions

```java
@Service
@RequiredArgsConstructor
public class TransferService {
    private final AccountRepository accounts;

    @Transactional
    public void transfer(Long from, Long to, BigDecimal amount) {
        Account a = accounts.findById(from).orElseThrow();
        Account b = accounts.findById(to).orElseThrow();
        if (a.getBalance().compareTo(amount) < 0)
            throw new IllegalStateException("insufficient funds");
        a.setBalance(a.getBalance().subtract(amount));
        b.setBalance(b.getBalance().add(amount));
        accounts.save(a); accounts.save(b);
        // If anything throws, ALL changes roll back automatically
    }
}

// Read-only
@Transactional(readOnly = true)
public List<User> findAll() { ... }

// Propagation
@Transactional(propagation = Propagation.REQUIRES_NEW)   // forces new tx
@Transactional(propagation = Propagation.NOT_SUPPORTED)  // suspends current

// Isolation
@Transactional(isolation = Isolation.READ_COMMITTED)

// Rollback rules
@Transactional(rollbackFor = Exception.class)            // also roll back on checked
```

> **Important:** `@Transactional` only works on Spring beans, only on **public** methods, and only when called from outside the bean (proxy-based AOP).

---

## 60. Database Migrations — Flyway

```xml
<dependency>
    <groupId>org.flywaydb</groupId>
    <artifactId>flyway-core</artifactId>
</dependency>
```

```
src/main/resources/db/migration/
├── V1__create_users_table.sql
├── V2__add_role_column.sql
└── V3__create_posts_table.sql
```

```sql
-- V1__create_users_table.sql
CREATE TABLE users (
    id BIGSERIAL PRIMARY KEY,
    name VARCHAR(50) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

```yaml
spring:
  flyway:
    enabled: true
    baseline-on-migrate: true
  jpa:
    hibernate:
      ddl-auto: validate              # let Flyway own the schema
```

---

# 7️⃣ SPRING SECURITY & AUTH

---

## 61. Spring Security Basics

Adding `spring-boot-starter-security` enables:
- All endpoints secured by default
- A login form
- A default user `user` with a generated password printed to console

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain chain(HttpSecurity http) throws Exception {
        return http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/public/**", "/auth/**").permitAll()
                .requestMatchers("/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated()
            )
            .csrf(csrf -> csrf.disable())                  // disable for stateless APIs
            .sessionManagement(s -> s.sessionCreationPolicy(STATELESS))
            .formLogin(form -> form.disable())
            .httpBasic(Customizer.withDefaults())
            .build();
    }

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }
}
```

---

## 62. Form Login & In-Memory Users

```java
@Bean
public UserDetailsService users() {
    var user  = User.withUsername("alice").password(encoder.encode("pass"))
                    .roles("USER").build();
    var admin = User.withUsername("admin").password(encoder.encode("admin"))
                    .roles("ADMIN").build();
    return new InMemoryUserDetailsManager(user, admin);
}
```

---

## 63. Database-Backed UserDetailsService

```java
@Service
@RequiredArgsConstructor
public class DbUserDetailsService implements UserDetailsService {
    private final UserRepository repo;

    @Override
    public UserDetails loadUserByUsername(String username) {
        AppUser u = repo.findByEmail(username)
            .orElseThrow(() -> new UsernameNotFoundException(username));
        return new org.springframework.security.core.userdetails.User(
            u.getEmail(),
            u.getPasswordHash(),
            List.of(new SimpleGrantedAuthority("ROLE_" + u.getRole().name()))
        );
    }
}
```

---

## 64. JWT Authentication (sketch)

```java
@Service
public class JwtService {
    private final SecretKey key = Keys.hmacShaKeyFor("super-long-secret-32+chars".getBytes());

    public String generate(UserDetails user) {
        return Jwts.builder()
            .subject(user.getUsername())
            .issuedAt(Date.from(Instant.now()))
            .expiration(Date.from(Instant.now().plus(1, ChronoUnit.HOURS)))
            .signWith(key)
            .compact();
    }

    public Claims parse(String token) {
        return Jwts.parser().verifyWith(key).build()
                   .parseSignedClaims(token).getPayload();
    }
}

@Component
@RequiredArgsConstructor
public class JwtAuthFilter extends OncePerRequestFilter {
    private final JwtService jwt;
    private final UserDetailsService users;

    @Override
    protected void doFilterInternal(HttpServletRequest req, HttpServletResponse res, FilterChain chain)
            throws IOException, ServletException {
        String h = req.getHeader("Authorization");
        if (h != null && h.startsWith("Bearer ")) {
            try {
                String username = jwt.parse(h.substring(7)).getSubject();
                UserDetails ud  = users.loadUserByUsername(username);
                var authn = new UsernamePasswordAuthenticationToken(ud, null, ud.getAuthorities());
                SecurityContextHolder.getContext().setAuthentication(authn);
            } catch (Exception ignored) {}
        }
        chain.doFilter(req, res);
    }
}

// Wire into security chain
http.addFilterBefore(jwtAuthFilter, UsernamePasswordAuthenticationFilter.class);
```

---

## 65. Method-Level Security

```java
@Configuration
@EnableMethodSecurity
public class MethodSecurityConfig {}

@Service
public class AdminService {
    @PreAuthorize("hasRole('ADMIN')")
    public void deleteUser(Long id) { ... }

    @PreAuthorize("hasAuthority('SCOPE_users:write')")
    public void create(...) { ... }

    @PreAuthorize("#userId == authentication.principal.id")
    public void update(Long userId, ...) { ... }

    @PostAuthorize("returnObject.owner == authentication.name")
    public Document fetch(Long id) { ... }
}

// Get current user
@GetMapping("/me")
public Map<String, String> me(Authentication auth) {
    return Map.of("user", auth.getName());
}
```

---

## 66. CORS, CSRF, Headers

```java
@Bean
public SecurityFilterChain chain(HttpSecurity http) throws Exception {
    return http
        .cors(c -> c.configurationSource(corsConfig()))
        .csrf(csrf -> csrf.disable())          // for token-based APIs
        .headers(h -> h
            .contentTypeOptions(Customizer.withDefaults())
            .frameOptions(f -> f.deny())
            .xssProtection(Customizer.withDefaults())
            .strictTransportSecurity(s -> s.maxAgeInSeconds(31536000))
        )
        .build();
}

@Bean
public CorsConfigurationSource corsConfig() {
    var cfg = new CorsConfiguration();
    cfg.setAllowedOrigins(List.of("https://myapp.com"));
    cfg.setAllowedMethods(List.of("GET","POST","PUT","DELETE","PATCH"));
    cfg.setAllowedHeaders(List.of("*"));
    cfg.setAllowCredentials(true);
    var src = new UrlBasedCorsConfigurationSource();
    src.registerCorsConfiguration("/**", cfg);
    return src;
}
```

---

# 8️⃣ ADVANCED SPRING BOOT

---

## 67. External Configuration

Spring Boot reads properties in this order (highest wins):
1. Command line: `--server.port=9000`
2. Env vars: `SERVER_PORT=9000`
3. `application-{profile}.yml`
4. `application.yml`
5. Defaults

```bash
java -jar app.jar --server.port=9000 --spring.profiles.active=prod
SERVER_PORT=9000 java -jar app.jar
```

---

## 68. Caching

```xml
<!-- Caffeine for in-memory; redis for distributed -->
<dependency>
    <groupId>com.github.ben-manes.caffeine</groupId>
    <artifactId>caffeine</artifactId>
</dependency>
```

```java
@SpringBootApplication
@EnableCaching
public class App { ... }

@Service
public class UserService {
    @Cacheable(value = "users", key = "#id")
    public User findById(Long id) { ... }

    @CacheEvict(value = "users", key = "#user.id")
    public User save(User user) { ... }

    @CacheEvict(value = "users", allEntries = true)
    public void clearAll() { ... }
}
```

```yaml
spring:
  cache:
    type: caffeine
    caffeine:
      spec: maximumSize=1000,expireAfterWrite=10m
```

---

## 69. Scheduled Tasks

```java
@SpringBootApplication
@EnableScheduling
public class App { ... }

@Component
public class Scheduler {
    @Scheduled(fixedRate = 60_000)               // every minute
    public void heartbeat() { ... }

    @Scheduled(fixedDelay = 5_000)               // 5s after previous finished
    public void poll() { ... }

    @Scheduled(cron = "0 0 9 * * MON-FRI")       // 9am on weekdays
    public void dailyReport() { ... }
}
```

---

## 70. Async Methods

```java
@SpringBootApplication
@EnableAsync
public class App { ... }

@Bean(name = "taskExecutor")
public Executor taskExecutor() {
    var ex = new ThreadPoolTaskExecutor();
    ex.setCorePoolSize(4);
    ex.setMaxPoolSize(16);
    ex.setQueueCapacity(100);
    ex.setThreadNamePrefix("async-");
    ex.initialize();
    return ex;
}

@Service
public class EmailService {
    @Async("taskExecutor")
    public CompletableFuture<Void> send(String to, String subject, String body) {
        // sent on background thread
        return CompletableFuture.completedFuture(null);
    }
}
```

---

## 71. Spring Boot Actuator

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics,prometheus
  endpoint:
    health:
      show-details: when-authorized
```

Endpoints:
- `/actuator/health` — liveness/readiness
- `/actuator/info` — app info
- `/actuator/metrics` — JVM, HTTP, DB metrics
- `/actuator/prometheus` — Prometheus scraping
- `/actuator/loggers` — change log levels at runtime

```java
// Custom health indicator
@Component
public class ExternalApiHealth implements HealthIndicator {
    @Override
    public Health health() {
        try {
            ping();
            return Health.up().build();
        } catch (Exception e) {
            return Health.down().withException(e).build();
        }
    }
}
```

---

## 72. AOP — Aspects

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-aop</artifactId>
</dependency>
```

```java
@Aspect
@Component
@Slf4j
public class LoggingAspect {

    @Around("@annotation(org.springframework.web.bind.annotation.RestController) " +
            "|| within(@org.springframework.web.bind.annotation.RestController *)")
    public Object logExecution(ProceedingJoinPoint pjp) throws Throwable {
        long start = System.currentTimeMillis();
        try {
            Object result = pjp.proceed();
            log.info("{}.{} took {}ms", pjp.getTarget().getClass().getSimpleName(),
                     pjp.getSignature().getName(), System.currentTimeMillis() - start);
            return result;
        } catch (Throwable t) {
            log.error("{} threw", pjp.getSignature(), t);
            throw t;
        }
    }
}

// Pointcut shorthand
@Before("execution(* com.myapp.service.*.*(..))")
public void beforeServiceCall(JoinPoint jp) { ... }
```

---

## 73. Sending Emails

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-mail</artifactId>
</dependency>
```

```yaml
spring:
  mail:
    host: smtp.gmail.com
    port: 587
    username: ${MAIL_USER}
    password: ${MAIL_PASS}
    properties:
      mail.smtp.auth: true
      mail.smtp.starttls.enable: true
```

```java
@Service
@RequiredArgsConstructor
public class EmailService {
    private final JavaMailSender mailer;

    public void send(String to, String subject, String body) {
        var msg = new SimpleMailMessage();
        msg.setTo(to);
        msg.setSubject(subject);
        msg.setText(body);
        mailer.send(msg);
    }

    public void sendHtml(String to, String subject, String html) throws MessagingException {
        var msg = mailer.createMimeMessage();
        var helper = new MimeMessageHelper(msg, true, "UTF-8");
        helper.setTo(to);
        helper.setSubject(subject);
        helper.setText(html, true);
        mailer.send(msg);
    }
}
```

---

## 74. Spring Events

```java
public record UserRegisteredEvent(Long userId, String email) {}

@Service
@RequiredArgsConstructor
public class UserService {
    private final ApplicationEventPublisher publisher;

    public User register(CreateUserDto dto) {
        User u = repo.save(...);
        publisher.publishEvent(new UserRegisteredEvent(u.getId(), u.getEmail()));
        return u;
    }
}

@Component
public class WelcomeEmailListener {
    @EventListener
    @Async                    // optional: handle on background thread
    public void handle(UserRegisteredEvent e) {
        emailService.sendWelcome(e.email());
    }
}

// Transactional listener — runs after DB commit
@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
public void handle(UserRegisteredEvent e) { ... }
```

---

## 75. WebSockets / STOMP

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-websocket</artifactId>
</dependency>
```

```java
@Configuration
@EnableWebSocketMessageBroker
public class WsConfig implements WebSocketMessageBrokerConfigurer {
    @Override
    public void configureMessageBroker(MessageBrokerRegistry r) {
        r.enableSimpleBroker("/topic");
        r.setApplicationDestinationPrefixes("/app");
    }
    @Override
    public void registerStompEndpoints(StompEndpointRegistry r) {
        r.addEndpoint("/ws").withSockJS();
    }
}

@Controller
public class ChatController {
    @MessageMapping("/chat")
    @SendTo("/topic/messages")
    public ChatMessage onMessage(ChatMessage msg) {
        return msg;
    }
}
```

---

## 76. WebClient (Reactive HTTP Client)

```java
WebClient client = WebClient.builder()
    .baseUrl("https://api.example.com")
    .defaultHeader("Authorization", "Bearer " + token)
    .build();

// GET (blocking — fine in non-reactive apps)
User u = client.get().uri("/users/{id}", id)
    .retrieve()
    .bodyToMono(User.class)
    .block();

// POST
client.post().uri("/users")
    .bodyValue(new CreateUserDto(...))
    .retrieve()
    .bodyToMono(User.class)
    .block();

// Reactive (returns Mono / Flux)
Mono<User> userMono = client.get().uri("/users/1").retrieve().bodyToMono(User.class);
Flux<User> all = client.get().uri("/users").retrieve().bodyToFlux(User.class);
```

---

# 9️⃣ MICROSERVICES

---

## 77. Microservices Architecture Overview

```
        ┌────────────────┐
        │ API Gateway    │   ← Spring Cloud Gateway / Nginx
        └────────┬───────┘
   ┌────────────┼─────────────┐
   ▼            ▼             ▼
┌──────┐    ┌──────┐    ┌────────┐
│ Auth │    │Orders│    │Products│   ← independent Spring Boot services
└──┬───┘    └──┬───┘    └───┬────┘
   ▼           ▼            ▼
        ┌────────────┐
        │  Eureka    │   ← service discovery
        │  Config    │   ← centralized config
        │  Tracing   │   ← Zipkin
        └────────────┘
   ▼           ▼            ▼
┌─────────┐ ┌──────┐  ┌──────────┐
│ AuthDB  │ │ord DB│  │product DB│   ← own database per service
└─────────┘ └──────┘  └──────────┘
```

When microservices make sense:
- Multiple teams owning different domains
- Different scaling/release cadences
- Need for tech diversity

When they don't:
- Small team / app — start with a monolith first.

---

## 78. Spring Cloud Eureka — Service Discovery

```xml
<!-- Server -->
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-server</artifactId>
</dependency>
```

```java
@SpringBootApplication
@EnableEurekaServer
public class EurekaServerApp { ... }
```

```yaml
# eureka-server application.yml
server:
  port: 8761
eureka:
  client:
    register-with-eureka: false
    fetch-registry: false
```

```yaml
# microservice (client)
spring:
  application:
    name: order-service
eureka:
  client:
    service-url:
      defaultZone: http://localhost:8761/eureka/
```

---

## 79. Spring Cloud Gateway

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-gateway</artifactId>
</dependency>
```

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: orders
          uri: lb://order-service              # load-balanced via Eureka
          predicates: [Path=/api/orders/**]
          filters:
            - StripPrefix=1
        - id: products
          uri: lb://product-service
          predicates: [Path=/api/products/**]
```

---

## 80. Feign Client — Inter-service Calls

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-openfeign</artifactId>
</dependency>
```

```java
@SpringBootApplication
@EnableFeignClients
public class OrderServiceApp { ... }

@FeignClient(name = "product-service")          // resolved via Eureka
public interface ProductClient {
    @GetMapping("/api/products/{id}")
    Product getById(@PathVariable("id") Long id);
}

@Service
@RequiredArgsConstructor
public class OrderService {
    private final ProductClient products;
    public Order create(Long productId, ...) {
        Product p = products.getById(productId);
        ...
    }
}
```

---

## 81. Resilience4j — Circuit Breaker

```xml
<dependency>
    <groupId>io.github.resilience4j</groupId>
    <artifactId>resilience4j-spring-boot3</artifactId>
</dependency>
```

```yaml
resilience4j:
  circuitbreaker:
    instances:
      productService:
        failureRateThreshold:    50
        waitDurationInOpenState: 10s
        slidingWindowSize:       10
  retry:
    instances:
      productService:
        maxAttempts: 3
        waitDuration: 1s
```

```java
@Service
@RequiredArgsConstructor
public class OrderService {
    private final ProductClient products;

    @CircuitBreaker(name = "productService", fallbackMethod = "fallback")
    @Retry(name = "productService")
    public Product getProduct(Long id) {
        return products.getById(id);
    }

    private Product fallback(Long id, Throwable t) {
        log.warn("product fetch failed, returning placeholder", t);
        return new Product(id, "Unavailable", BigDecimal.ZERO);
    }
}
```

---

## 82. Distributed Tracing (Micrometer + Zipkin)

```xml
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-tracing-bridge-brave</artifactId>
</dependency>
<dependency>
    <groupId>io.zipkin.reporter2</groupId>
    <artifactId>zipkin-reporter-brave</artifactId>
</dependency>
```

```yaml
management:
  tracing:
    sampling:
      probability: 1.0
  zipkin:
    tracing:
      endpoint: http://localhost:9411/api/v2/spans
```

Each request gets a trace ID propagated across service calls — see them all in Zipkin UI.

---

# 🔟 TESTING

---

## 83. JUnit 5 Basics

```java
import org.junit.jupiter.api.*;
import static org.junit.jupiter.api.Assertions.*;

class CalculatorTest {

    @BeforeAll  static void beforeAll() { /* once */ }
    @AfterAll   static void afterAll()  { /* once */ }
    @BeforeEach void setUp()  { /* before each test */ }
    @AfterEach  void tearDown() { /* after each test */ }

    @Test
    @DisplayName("Adding 2 + 3 = 5")
    void add() {
        assertEquals(5, 2 + 3);
        assertTrue(true);
        assertNotNull(new Object());
        assertThrows(IllegalArgumentException.class, () -> {
            throw new IllegalArgumentException();
        });
    }

    @ParameterizedTest
    @ValueSource(ints = {1, 2, 3, 4})
    void positive(int n) { assertTrue(n > 0); }

    @ParameterizedTest
    @CsvSource({"1,2,3", "4,5,9", "0,0,0"})
    void add(int a, int b, int sum) { assertEquals(sum, a + b); }

    @Disabled("temp disabled")
    @Test
    void skipped() { fail(); }
}
```

---

## 84. Mockito

```java
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
class UserServiceTest {

    @Mock UserRepository repo;
    @Mock EmailService email;
    @InjectMocks UserService service;

    @Test
    void create_savesAndSendsEmail() {
        // Given
        var dto = new CreateUserDto("Alice", "a@b.com", "secret");
        when(repo.save(any(User.class))).thenAnswer(inv -> {
            User u = inv.getArgument(0);
            u.setId(1L);
            return u;
        });

        // When
        User result = service.create(dto);

        // Then
        assertEquals(1L, result.getId());
        verify(email, times(1)).sendWelcome("a@b.com");
        verify(repo).save(argThat(u -> u.getName().equals("Alice")));
    }
}
```

---

## 85. `@SpringBootTest` & `@WebMvcTest`

```java
// Full app context — slowest, most realistic
@SpringBootTest
@AutoConfigureMockMvc
class FullStackTest {
    @Autowired MockMvc mvc;

    @Test
    void getUsers() throws Exception {
        mvc.perform(get("/api/users"))
           .andExpect(status().isOk())
           .andExpect(jsonPath("$").isArray());
    }
}

// Slice — only web layer (controllers); fast
@WebMvcTest(UserController.class)
class UserControllerTest {
    @Autowired MockMvc mvc;
    @MockBean UserService service;

    @Test
    void getUser() throws Exception {
        when(service.findById(1L)).thenReturn(new User(1L, "Alice", "a@b.com"));
        mvc.perform(get("/api/users/1"))
           .andExpect(status().isOk())
           .andExpect(jsonPath("$.name").value("Alice"));
    }
}
```

---

## 86. `@DataJpaTest` & Testcontainers

```java
// In-memory H2 by default
@DataJpaTest
class UserRepositoryTest {
    @Autowired UserRepository repo;
    @Autowired TestEntityManager em;

    @Test
    void findByEmail() {
        em.persist(new User("Alice", "a@b.com", "hash"));
        em.flush();
        assertTrue(repo.findByEmail("a@b.com").isPresent());
    }
}

// Real Postgres via Testcontainers — slower but realistic
@SpringBootTest
@Testcontainers
class IntegrationTest {
    @Container
    static PostgreSQLContainer<?> pg =
        new PostgreSQLContainer<>("postgres:16-alpine");

    @DynamicPropertySource
    static void props(DynamicPropertyRegistry reg) {
        reg.add("spring.datasource.url",      pg::getJdbcUrl);
        reg.add("spring.datasource.username", pg::getUsername);
        reg.add("spring.datasource.password", pg::getPassword);
    }
}
```

---

## 87. Integration Testing Best Practices

- Test the **HTTP contract** with `MockMvc`/`WebTestClient`, not internal classes.
- Use **Testcontainers** for real DBs/Redis/Kafka. In-memory is fine but inadequate for advanced features.
- Reset state between tests (`@Sql`, `@Transactional`).
- Avoid `@SpringBootTest` for everything — slow context startup. Prefer slices.
- Run a few **end-to-end smoke tests** in CI.

---

# 1️⃣1️⃣ PRODUCTION & DEPLOYMENT

---

## 88. Building Executable JAR

```bash
mvn clean package -DskipTests
java -jar target/myapp-0.0.1-SNAPSHOT.jar

# Run with profile + memory limits
java -Xms256m -Xmx1g -jar app.jar --spring.profiles.active=prod

# As a Linux service via systemd or a process manager
```

---

## 89. Dockerizing Spring Boot

```dockerfile
# Multi-stage Dockerfile
FROM eclipse-temurin:21-jdk-jammy AS build
WORKDIR /app
COPY .mvn .mvn
COPY mvnw pom.xml ./
RUN ./mvnw dependency:go-offline
COPY src ./src
RUN ./mvnw package -DskipTests

FROM eclipse-temurin:21-jre-jammy
WORKDIR /app
RUN useradd -ms /bin/bash app
COPY --from=build /app/target/*.jar app.jar
RUN chown app:app app.jar
USER app
EXPOSE 8080
ENV JAVA_OPTS="-XX:MaxRAMPercentage=75"
ENTRYPOINT ["sh","-c","java $JAVA_OPTS -jar app.jar"]
```

```yaml
# docker-compose.yml
services:
  app:
    build: .
    ports: ["8080:8080"]
    environment:
      DB_USER: postgres
      DB_PASS: postgres
      SPRING_DATASOURCE_URL: jdbc:postgresql://db:5432/myapp
    depends_on: { db: { condition: service_healthy } }
  db:
    image: postgres:16
    environment:
      POSTGRES_DB: myapp
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
    volumes: ["pgdata:/var/lib/postgresql/data"]
volumes:
  pgdata:
```

---

## 90. CI/CD with GitHub Actions

```yaml
# .github/workflows/ci.yml
name: CI
on: [push, pull_request]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with: { distribution: 'temurin', java-version: '21', cache: 'maven' }
      - run: mvn -B verify
      - name: Build Docker image
        if: github.ref == 'refs/heads/main'
        run: |
          docker build -t myapp:${{ github.sha }} .
          # docker push, or trigger your platform deploy
```

---

## 91. Logging in Production

```xml
<!-- src/main/resources/logback-spring.xml -->
<configuration>
    <springProfile name="dev">
        <appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
            <encoder>
                <pattern>%d{HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>
            </encoder>
        </appender>
    </springProfile>

    <springProfile name="prod">
        <!-- JSON output for ELK / Loki / Datadog -->
        <appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
            <encoder class="net.logstash.logback.encoder.LogstashEncoder"/>
        </appender>
    </springProfile>

    <root level="INFO">
        <appender-ref ref="STDOUT"/>
    </root>
</configuration>
```

---

## 92. Monitoring (Actuator + Prometheus + Grafana)

```xml
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-registry-prometheus</artifactId>
</dependency>
```

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,info,prometheus,metrics
  metrics:
    tags:
      application: ${spring.application.name}
```

```yaml
# prometheus.yml
scrape_configs:
  - job_name: 'spring-boot-app'
    metrics_path: '/actuator/prometheus'
    static_configs:
      - targets: ['app:8080']
```

Custom metrics:

```java
@Service
@RequiredArgsConstructor
public class OrderService {
    private final MeterRegistry registry;
    private final Counter ordersCounter;
    private final Timer createOrderTimer;

    public OrderService(MeterRegistry r) {
        this.registry = r;
        this.ordersCounter   = r.counter("orders.created");
        this.createOrderTimer = r.timer("orders.create.duration");
    }

    public Order create(...) {
        return createOrderTimer.record(() -> {
            ordersCounter.increment();
            return doCreate();
        });
    }
}
```

---

# 🎯 Bonus — Quick Reference

## ⭐ Top 15 Spring Boot Annotations

| Annotation | Purpose |
|-----------|---------|
| `@SpringBootApplication` | Main app — composite of Configuration + ComponentScan + AutoConfig |
| `@RestController` | REST endpoints returning JSON |
| `@Service` | Business logic component |
| `@Repository` | Data access component |
| `@Component` | Generic Spring-managed bean |
| `@Autowired` | DI (constructor preferred) |
| `@Configuration` + `@Bean` | Define beans manually |
| `@RequestMapping` / `@GetMapping` etc | Map HTTP routes |
| `@PathVariable` / `@RequestParam` / `@RequestBody` | Input binding |
| `@Valid` | Trigger Bean Validation |
| `@ControllerAdvice` + `@ExceptionHandler` | Global error handling |
| `@Transactional` | Wrap method in DB transaction |
| `@Entity` / `@Table` | JPA entity |
| `@ConfigurationProperties` | Bind YAML to a class |
| `@Profile` | Active in named profile |
| `@Cacheable` / `@CacheEvict` | Method-level caching |
| `@Scheduled` / `@Async` | Cron and async execution |
| `@PreAuthorize` | Method-level security |
| `@SpringBootTest` / `@WebMvcTest` / `@DataJpaTest` | Test slices |

---

## ⭐ Common Interview Questions

> **Q: What is Spring Boot vs Spring?**
> A: Spring is the broader framework. Spring Boot is an opinionated layer over Spring that auto-configures sane defaults, embeds servers, and uses starter dependencies — so you can build production apps with minimal config.

> **Q: What is IoC and DI?**
> A: Inversion of Control: framework manages object lifecycle. Dependency Injection: dependencies are provided to a class (via constructor/setter) rather than created internally — enables testability and loose coupling.

> **Q: Why prefer constructor injection?**
> A: Forces final fields, fails fast if a dependency is missing, makes dependencies explicit, easy to unit test without Spring.

> **Q: How does `@Transactional` work?**
> A: Spring creates a proxy around the bean. When the annotated public method is invoked from outside the bean, the proxy starts a transaction, calls the method, then commits/rolls back. Calls from within the same bean BYPASS the proxy and won't be transactional.

> **Q: N+1 query problem & solutions?**
> A: Loading a parent + each child's relationship triggers 1 + N queries. Solutions: `JOIN FETCH`, `@EntityGraph`, batch fetching, second-level cache, or DTO projections.

> **Q: Difference between `@Component`, `@Service`, `@Repository`?**
> A: All are stereotypes for Spring beans. Functionally similar. `@Repository` adds DB exception translation. `@Service` and `@Repository` are semantic markers — they document intent.

> **Q: What's the difference between `@RequestParam` and `@PathVariable`?**
> A: `@RequestParam` binds query strings (`?name=val`). `@PathVariable` binds URL path segments (`/users/{id}`).

> **Q: How does Spring Security filter chain work?**
> A: A chain of `Filter`s processes each request. Authentication, authorization, CSRF, CORS, etc. are filters. The `SecurityFilterChain` bean defines which filters run for which patterns.

> **Q: REST vs SOAP?**
> A: REST = stateless, JSON over HTTP, lightweight, resource-oriented. SOAP = XML envelopes, strict contracts (WSDL), heavyweight, used in enterprise/legacy.

> **Q: What's `@SpringBootApplication`?**
> A: Combines `@Configuration` + `@EnableAutoConfiguration` + `@ComponentScan`. One annotation that bootstraps everything.

> **Q: What's a `Bean`?**
> A: An object instantiated, assembled, and managed by the Spring IoC container.

> **Q: Difference between `@RequestBody` and `@ModelAttribute`?**
> A: `@RequestBody` deserializes JSON/XML into an object. `@ModelAttribute` binds form data (URL-encoded) and exposes the object to views.

> **Q: How do you handle validation errors globally?**
> A: With `@ControllerAdvice` + `@ExceptionHandler(MethodArgumentNotValidException.class)` returning a structured error response.

> **Q: What's the lifecycle of a Spring Bean?**
> A: Instantiation → populate properties → BeanNameAware/BeanFactoryAware → BeanPostProcessor before-init → `@PostConstruct` / InitializingBean.afterPropertiesSet → BeanPostProcessor after-init → bean ready → `@PreDestroy` / DisposableBean.destroy on shutdown.

> **Q: Microservices vs Monolith?**
> A: Monolith = single deployable, simple. Microservices = many small services, independent scaling/deployment, but operational complexity (networking, distributed tracing, eventual consistency). Start with a monolith; split when you have a real reason.

---

## ⭐ Common Pitfalls

✅ **`@Transactional` on private methods** — won't work. Proxies wrap public methods only.
✅ **Self-invocation** — `this.someTransactionalMethod()` skips the proxy. Inject the bean into itself or refactor.
✅ **N+1 queries** — measure with SQL logs; fix with `JOIN FETCH` / `@EntityGraph`.
✅ **Eager fetch by default** on `@ManyToOne` and `@OneToOne` — explicit `LAZY` is safer.
✅ **`open-in-view: true`** (default) leaks DB sessions into the web layer; **disable it**.
✅ **`equals/hashCode` based on `@Id` for unsaved entities** — both nulls collide. Use natural keys or be careful.
✅ **Mutable defaults in `@ConfigurationProperties`** — use immutable records.
✅ **Hardcoded secrets in `application.yml`** — use env vars / Vault.
✅ **`ddl-auto: update`** in production — corrupts schema. Use Flyway/Liquibase.
✅ **Catching `Exception` everywhere** — masks bugs.
✅ **`System.out.println`** instead of a logger.
✅ **Skipping integration tests** — unit tests miss wiring bugs.

---

## ⭐ When to Pick What

| Need | Pick |
|------|------|
| Classic REST API | Spring Boot Web (MVC) |
| Reactive non-blocking API | Spring WebFlux |
| Background jobs / microservices via Kafka | Spring Cloud Stream |
| GraphQL API | Spring for GraphQL |
| Enterprise auth (SSO/OAuth2/OIDC) | Spring Security + OAuth2 Resource Server |
| Microservices stack | Spring Cloud (Eureka, Gateway, Config) |
| Monitoring/metrics | Actuator + Micrometer + Prometheus |
| Embedded DB for tests | H2 |
| Real DB testing | Testcontainers |

---

## ⭐ Project Ideas

| Idea | Stack |
|------|-------|
| Task / Todo API | Spring Boot Web + JPA + H2/Postgres + Security (JWT) |
| URL shortener | Spring Boot + Redis + Postgres |
| Blog backend | Spring Boot + JPA + Flyway + JWT + Swagger |
| E-commerce microservices | Eureka + Gateway + Order/Product/User services + Feign + Redis + Kafka |
| Real-time chat | Spring Boot + WebSocket + STOMP + Redis pub/sub |
| File upload service | Spring Boot + S3 SDK + async processing |
| Banking transactions | Spring Boot + JPA + transactions + auditing |
| Booking system | Spring Boot + JPA + Quartz scheduler |
| API gateway / BFF | Spring Cloud Gateway + WebClient |
| Analytics ingestion | Spring Boot + Kafka + Postgres |

---

# 💪 GO BUILD WITH SPRING BOOT!

> **Final advice:**
> 1. Start with **Spring Initializr** — `web`, `data-jpa`, `validation`, `security`, `actuator`, `flyway`.
> 2. Master the layered structure: **Controller → Service → Repository → Entity**.
> 3. Write integration tests with **Testcontainers** from day 1.
> 4. Use **Flyway** for schema; never `ddl-auto: update` in prod.
> 5. **Externalize config** — env vars, profiles.
> 6. Add **Actuator + Prometheus** before going live.
> 7. Containerize early; deploy to a real environment fast.
> 8. Read source of `spring-boot-autoconfigure` — magic becomes code.
>
> **Now go ship.** ☕🚀
