# turnitin-assignment
# Spring Boot Cognitive Skills Assessment
## Answers to Questions 1–10

Each answer below explains what is wrong with the original snippet, why the problem occurs at runtime, and what a corrected implementation looks like.

---

## Q1. The main class

**What's wrong**

The class carries no `@SpringBootApplication` annotation. That single annotation bundles together `@Configuration`, `@EnableAutoConfiguration` and `@ComponentScan`, so without it there is no auto-configuration, no component scanning and no embedded server.

The imports for `SpringApplication` and `SpringBootApplication` are also missing.

Passing `args` through to `SpringApplication.run` is good practice — not an error, but worth keeping.

**Corrected version**

```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

---

## Q2. Stereotype annotations

**What's wrong**

`OrderService` is annotated with `@Repository`, but it is a service-layer class and should use `@Service`.

`OrderRepository` has no stereotype annotation at all (`@Repository` or `@Component`), so Spring never registers it as a bean. Injection then fails with `NoSuchBeanDefinitionException`, wrapped in an `UnsatisfiedDependencyException`.

**Corrected version**

```java
@Service
public class OrderService {

    private final OrderRepository orderRepository;

    public OrderService(OrderRepository orderRepository) {
        this.orderRepository = orderRepository;
    }

    public List<Order> findAll() {
        return orderRepository.findAll();
    }
}

@Repository
public class OrderRepository {

    public List<Order> findAll() {
        return new ArrayList<>();
    }
}
```

---

## Q3. Dependency injection and the constructor

**The error:** a `NullPointerException` during bean creation, surfacing as a `BeanInstantiationException`.

Spring calls the constructor first and only performs field injection afterwards. So when `gateway.init()` runs inside the constructor, `gateway` is still `null`.

**Fix 1 — constructor injection**

```java
@Service
public class PaymentService {

    private final PaymentGateway gateway;

    public PaymentService(PaymentGateway gateway) {
        this.gateway = gateway;
        gateway.init();
    }
}
```

**Fix 2 — lifecycle callback**

`@PostConstruct` runs after injection is complete:

```java
@Service
public class PaymentService {

    @Autowired
    private PaymentGateway gateway;

    @PostConstruct
    public void init() {
        gateway.init();
    }
}
```

---

## Q4. Ambiguity

**The exception:** `NoUniqueBeanDefinitionException`, wrapped in an `UnsatisfiedDependencyException`.

Two beans — `emailNotifier` and `smsNotifier` — both implement `Notifier`, and Spring has no way to decide which one to inject.

**Fix 1 — `@Primary`**

```java
@Component
@Primary
public class EmailNotifier implements Notifier { ... }
```

**Fix 2 — `@Qualifier`**

```java
public AlertService(@Qualifier("emailNotifier") Notifier notifier) {
    this.notifier = notifier;
}
```

Two further options work as well: inject `List<Notifier>` to receive all implementations, or name the constructor parameter to match the bean name.

---

## Q5. IoC and bean configuration

**The violation:** `new AppConfig().dataSource()` builds the configuration class by hand, stepping around the Spring container entirely. That has several consequences:

- The CGLIB proxy that `@Configuration` relies on to enforce singleton semantics is skipped.
- Every call constructs a fresh `HikariDataSource`, which means multiple connection pools and leaked connections.
- Lifecycle management — including closing the pool on shutdown — is no longer handled by Spring.
- The service becomes tightly coupled to the configuration class and hard to test in isolation.

**The fix:** let the container inject the bean.

```java
@Service
public class ReportService {

    private final DataSource ds;

    public ReportService(DataSource ds) {
        this.ds = ds;
    }

    public void run() {
        /* use ds */
    }
}
```

Note also that `new HikariDataSource()` needs explicit configuration (`jdbcUrl`, `username` and so on). A better route is to use Spring Boot's auto-configured `DataSource`, driven from `application.properties`.

---

## Q6. JPA entity

**What's wrong**

- A semicolon is missing after `private String email`.
- There is no `@Id` field. Every `@Entity` needs a primary key, so add `@Id` — and usually `@GeneratedValue(strategy = GenerationType.IDENTITY)` — on `id`.
- There are no getters or setters.
- The `jakarta.persistence.*` imports are missing (or `javax.persistence.*` on older versions).
- Optional refinements: add `@Table(name = "student")`, and make the no-arg constructor at least `protected`.

**Corrected version**

```java
@Entity
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    @Column(name = "email")
    private String email;

    public Student() {
    }

    // getters and setters
}
```

---

## Q7. JPA repository

**What's wrong**

- A repository must be an **interface**, not a class. `JpaRepository` is itself an interface, so a class cannot extend it.
- The generics are incomplete: `JpaRepository` needs two type arguments, the entity and the ID type — `<Student, Long>`.
- `findByNameAndAge(String name)` declares one parameter, but the method name implies two. It needs `(String name, Integer age)`, and `Student` must actually have an `age` field.
- `@Repository` is unnecessary on Spring Data interfaces, since the proxy bean is created automatically.

**Corrected version**

```java
public interface StudentRepository extends JpaRepository<Student, Long> {

    List<Student> findByNameAndAge(String name, Integer age);
}
```

---

## Q8. JDBC

**What's wrong**

- **Security:** the statement is vulnerable to SQL injection, because the query is assembled by string concatenation — a value such as `x' OR '1'='1` breaks it open. Parameterized queries are the answer.
- **Resource leak:** `Connection`, `Statement` and `ResultSet` are never closed. Use try-with-resources.

**Fix with plain JDBC**

```java
public List<String> getNames(String city) throws SQLException {
    String sql = "SELECT name FROM users WHERE city = ?";
    List<String> names = new ArrayList<>();

    try (Connection conn = DriverManager.getConnection(url, user, pass);
         PreparedStatement ps = conn.prepareStatement(sql)) {

        ps.setString(1, city);

        try (ResultSet rs = ps.executeQuery()) {
            while (rs.next()) {
                names.add(rs.getString("name"));
            }
        }
    }

    return names;
}
```

**Fix with `JdbcTemplate`**

```java
public List<String> getNames(String city) {
    return jdbcTemplate.queryForList(
        "SELECT name FROM users WHERE city = ?", String.class, city);
}
```

---

## Q9. REST controller

**What's wrong**

- `@Controller` should be `@RestController` (or `@ResponseBody` should be added). Otherwise the returned `User` is treated as a view name rather than serialized to JSON.
- `getUser(Long id)` is missing `@PathVariable`, so `id` is not bound from `/5`; it is treated as a query parameter and arrives as `null`.
- `create(User user)` is missing `@RequestBody`, so the JSON body is never bound and the fields come out `null`.
- Optional improvement: return `201 Created` for `POST`.

**Corrected version**

```java
@RestController
@RequestMapping("/api/users")
public class UserController {

    private final UserService userService;

    public UserController(UserService userService) {
        this.userService = userService;
    }

    @GetMapping("/{id}")
    public User getUser(@PathVariable Long id) {
        return userService.findById(id);
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public User create(@RequestBody User user) {
        return userService.save(user);
    }
}
```

---

## Q10. HTTP semantics and error handling

**What's wrong**

- **Optional handling:** `findById(id).get()` throws `NoSuchElementException` when the ID is absent, which produces a 500 instead of a 404.
- **HTTP method and URI convention:** `@PostMapping("/delete/{id}")` puts a verb in the URI and uses the wrong method. It should be `@DeleteMapping("/{id}")`.
- **Status codes:** returning the string `"deleted"` yields a 200 with a meaningless body. Return `204 No Content` on success and `404` when the record does not exist.
- Prefer constructor injection over field `@Autowired`.

**Corrected version**

```java
@RestController
@RequestMapping("/api/products")
public class ProductController {

    private final ProductRepository repo;

    public ProductController(ProductRepository repo) {
        this.repo = repo;
    }

    @GetMapping("/{id}")
    public ResponseEntity<Product> get(@PathVariable Long id) {
        return repo.findById(id)
            .map(ResponseEntity::ok)
            .orElse(ResponseEntity.notFound().build());
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> delete(@PathVariable Long id) {
        if (!repo.existsById(id)) {
            return ResponseEntity.notFound().build();
        }
        repo.deleteById(id);
        return ResponseEntity.noContent().build();
    }
}
```

An alternative for `get` is `orElseThrow(() -> new ResponseStatusException(HttpStatus.NOT_FOUND))`.

---

## A note on this revision

The answers themselves are unchanged. Formatting and a handful of code-typing slips carried over from the source document have been corrected so that every snippet compiles and reads consistently:

- Q1 — malformed imports (`SpringApplication`, `SpringBootApplication`) repaired.
- Q2 — class and method braces closed; `ArrayList` import implied.
- Q4 — `this(notifier = notifier;` replaced with `this.notifier = notifier;`; code fence language corrected.
- Q6 — `GenerationType(IDENTITY)` corrected to `GenerationType.IDENTITY`.
- Q7 — code block relabelled from plain text to Java.
- Q10 — closing braces added to the class and `delete` method.
