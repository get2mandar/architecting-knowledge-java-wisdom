# Post #88: Records as Data Carriers in Spring Services

**Series:** Architecting Knowledge - Java Wisdom Series  
**Published:** December 6, 2026  
**Topic:** Java Records, Spring Boot, DTOs, ConfigurationProperties, Query Projections, Domain Events

---

## The Problem

A controller returned the `Order` entity directly because it was quick. Months later, a lazy association triggered a hundred extra queries during serialization, and an internal "costPrice" field showed up in an external API response. The fix was a DTO, and the DTO was a class with fields, setters, getters and a constructor nobody trusted.

The architect's question is simple: which objects exist only to carry data across a boundary? Requests, responses, events, configuration and read models all share the same needs. They should be immutable, small, and cheap to write. That is exactly what records are for.

## Code Example

### ❌ Without Records: Entity On The Wire, Mutable Beans Everywhere

```java
@GetMapping("/orders/{id}")
Order get(@PathVariable long id) {
    // Failure Scenario
    // The Entity Is Now The API Contract
    // Internal Fields Leak And Lazy Loading Fires During Serialization
    return orderRepository.findById(id).orElseThrow();
}

public class CreateOrderDto {
    private String customerId;
    private long cents;

    // Default Constructor, Getters And Setters
    // Any Layer Can Change The Data After Validation
    // Validation Rules Are Repeated In Three Different Places
}
```

### ✅ Solution 1: Immutable Request And Response Types

```java
record CreateOrderRequest(
        @NotBlank String customerId,
        @Positive long cents,
        @NotEmpty List<@Valid OrderLine> lines) {

    // Defensive Copy Keeps The Request Truly Immutable
    CreateOrderRequest {
        lines = List.copyOf(lines);
    }
}

record OrderLine(@NotBlank String sku, @Positive int quantity) {}

record OrderResponse(long id, String status, long cents) {
    static OrderResponse from(Order order) {
        return new OrderResponse(order.getId(), order.getStatus().name(), order.getCents());
    }
}

@RestController
@RequestMapping("/orders")
class OrderController {
    private final OrderService orderService;

    OrderController(OrderService orderService) {
        this.orderService = orderService;
    }

    @PostMapping
    ResponseEntity<OrderResponse> create(@Valid @RequestBody CreateOrderRequest request) {
        return ResponseEntity.status(HttpStatus.CREATED).body(orderService.create(request));
    }
}
```

### ✅ Solution 2: Type-Safe Configuration And Domain Events

```java
@Validated
@ConfigurationProperties(prefix = "shop.payment")
record PaymentProperties(
        @NotBlank String url,
        @DefaultValue("5s") Duration timeout,
        @DefaultValue("3") int maxRetries) {}

// Application.yml
// shop.payment.url: https://pay.example.com
// shop.payment.timeout: 3s

// Enable With @ConfigurationPropertiesScan On The Application Class
// Values Are Bound Through The Canonical Constructor And Cannot Change Later

record OrderCreated(long orderId, String customerId, long cents) {}

@Service
class OrderService {
    private final OrderRepository repository;
    private final ApplicationEventPublisher events;

    OrderService(OrderRepository repository, ApplicationEventPublisher events) {
        this.repository = repository;
        this.events = events;
    }

    @Transactional
    OrderResponse create(CreateOrderRequest request) {
        var order = repository.save(Order.newOrder(request.customerId(), request.cents()));
        // The Event Is An Immutable Fact That Listeners Cannot Alter
        events.publishEvent(new OrderCreated(order.getId(), order.getCustomerId(), order.getCents()));
        return OrderResponse.from(order);
    }
}
```

### ✅ Solution 3: Read Models Straight From The Query

```java
record OrderSummary(long id, String status, long cents) {}

interface OrderRepository extends JpaRepository<Order, Long> {

    // Only The Needed Columns Are Read And No Entity Reaches The Controller
    @Query("""
        select new com.acme.shop.OrderSummary(o.id, o.status, o.cents)
        from Order o
        where o.customerId = :customerId
        order by o.id desc
        """)
    List<OrderSummary> summariesFor(@Param("customerId") String customerId);
}

@GetMapping("/customers/{customerId}/orders")
List<OrderSummary> list(@PathVariable String customerId) {
    return orderRepository.summariesFor(customerId);
}
```

## Why This Matters

Records make the boundary visible. Every object that crosses a layer becomes a small, immutable type with value-based equality, which is easy to test and safe to share across threads. Validation annotations on the components keep the rules beside the data, and the compact constructor gives you one place for defensive copies. One caution: records are not a replacement for JPA entities, which need a no-argument constructor and mutable state for the persistence provider. Use records at the edges and keep entities inside the domain.

## Key Takeaway

Use records for requests, responses, events, configuration and read models.

Keep JPA entities inside the service layer so they never become your API contract.

Immutable carriers make boundaries explicit and code easier to test and reason about.

---

**Tags:** `#Java` `#JavaWisdom` `#JavaRecords` `#SpringBoot` `#DTO` `#ModernJava` `#JUG` `#JavaUserGroup` `#JUGIndia` `#JavaDevs` `#JavaDeveloper` `#SpringDeveloper` `#BackendDeveloper` `#EnterpriseJava` `#ServerSide` `#JavaCommunity` `#CommunityDayForJava` `#DevCommunity` `#TechCommunity`
