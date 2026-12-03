# Post #87: Same Feature, Fewer Lines - Java 8 vs Java 25 Side by Side
 
**Series:** Architecting Knowledge - Java Wisdom Series  
**Published:** December 2, 2026  
**Topic:** Modern Java, Records, Switch Expressions, Text Blocks, Pattern Matching, Streams  
 
---
 
## The Problem
 
A new joiner opened a ten-year-old order module and counted lines. A simple `Order` value object took forty lines. Grouping revenue by status took another fifteen. The status-to-label mapping and the report text added twenty more. A reviewer later admitted that a missing field in `equals` had been hiding in that module for two releases.
 
Nothing in that code was wrong because the team was careless. It was written in the Java the team had at the time. The platform has since learned to carry the ceremony for us. Let us take one small feature, an "order report", and build it twice: once the Java 8 way, and once step by step in modern Java.
 
## Code Example
 
### ❌ Without Modern Java: The Java 8 Way
 
```java
public final class Order {
    private final String id;
    private final String customer;
    private final long cents;
    private final Status status;
 
    public Order(String id, String customer, long cents, Status status) {
        this.id = id;
        this.customer = customer;
        this.cents = cents;
        this.status = status;
    }
 
    public String getId()       { return id; }
    public String getCustomer() { return customer; }
    public long getCents()      { return cents; }
    public Status getStatus()   { return status; }
 
    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof Order)) return false;
        Order other = (Order) o;
        return cents == other.cents && id.equals(other.id) && customer.equals(other.customer);
    }
 
    @Override
    public int hashCode() {
        return Objects.hash(id, customer, cents);
    }
}
 
// Failure Scenario
// Status Was Added Later And Never Included In equals And hashCode
// Two Orders With Different Status Compare As Equal
// A Set Of Orders Silently Drops One Of Them
 
Map<Status, Long> totals = new HashMap<>();
for (Order o : orders) {
    Long current = totals.get(o.getStatus());
    if (current == null) {
        current = 0L;
    }
    totals.put(o.getStatus(), current + o.getCents());
}
 
String label;
switch (order.getStatus()) {
    case NEW:
    case PAID:
        label = "Open";
        break;
    case SHIPPED:
        label = "In Transit";
        break;
    default:
        label = "Closed";    // A New Status Silently Lands Here
}
 
String report = "Order Report\n" +
                "------------\n" +
                "Open Orders : " + openCount + "\n" +
                "Revenue     : " + revenue + "\n";
```
 
### ✅ Solution 1: Records Carry The Boilerplate
 
```java
enum Status { NEW, PAID, SHIPPED, CANCELLED }
 
// Equals, HashCode, ToString And Accessors Come From The Components
// Adding A Component Updates All Of Them Automatically
record Order(String id, String customer, long cents, Status status) {
 
    // Compact Constructor Keeps Validation Next To The Data
    Order {
        Objects.requireNonNull(id, "Id Is Required");
        Objects.requireNonNull(status, "Status Is Required");
        if (cents < 0) {
            throw new IllegalArgumentException("Cents Must Not Be Negative");
        }
    }
 
    boolean isOpen() {
        return status == Status.NEW || status == Status.PAID;
    }
}
```
 
### ✅ Solution 2: Switch Expressions And Text Blocks
 
```java
// An Expression Returns A Value, Has No Fall Through And Must Cover Every Constant
static String label(Status status) {
    return switch (status) {
        case NEW, PAID -> "Open";
        case SHIPPED   -> "In Transit";
        case CANCELLED -> "Closed";
    };
}
 
// Text Block With formatted Replaces Manual Concatenation
static String report(long openCount, long revenueCents) {
    return """
        Order Report
        ------------
        Open Orders : %d
        Revenue     : %d.%02d
        """.formatted(openCount, revenueCents / 100, revenueCents % 100);
}
```
 
### ✅ Solution 3: Streams And Pattern Matching Remove The Loops
 
```java
// Group And Sum In One Declarative Step
Map<Status, Long> totals = orders.stream()
    .collect(Collectors.groupingBy(Order::status, Collectors.summingLong(Order::cents)));
 
// toList Replaces The Collectors Ceremony And Returns An Unmodifiable List
List<String> largeOpenIds = orders.stream()
    .filter(Order::isOpen)
    .filter(o -> o.cents() > 100_000)
    .map(Order::id)
    .toList();
 
// Test And Cast Happen In One Step
for (Object event : events) {
    if (event instanceof OrderPaid paid && paid.cents() > 0) {
        ledger.record(paid.orderId(), paid.cents());
    }
}
 
long openCount = orders.stream().filter(Order::isOpen).count();
System.out.println(report(openCount, totals.getOrDefault(Status.PAID, 0L)));
```
 
## Why This Matters
 
Fewer lines are not the goal; fewer places for bugs to hide are. A record cannot forget a field in `equals`. A switch expression cannot silently fall into a default when a new status appears. A text block keeps report templates readable. Each feature removes a category of mistake while the code remains plain Java, so reviewers spend their attention on business rules instead of plumbing. This is the same feature with the same behavior, only with less room for error.
 
## Key Takeaway
 
Records remove the boilerplate that used to hide bugs, such as a forgotten field in `equals`. Switch expressions make the compiler check that every case is handled. Streams, text blocks and pattern matching turn loops and string plumbing into code that states its intent. Modern Java lets the language carry the ceremony so your code can carry the business rules.
 
---
 
**Tags:** `#Java` `#JavaWisdom` `#Java25` `#ModernJava` `#Records` `#CleanCode` `#JUG` `#JavaUserGroup` `#JUGIndia` `#JavaDevs` `#JavaDeveloper` `#SpringDeveloper` `#BackendDeveloper` `#EnterpriseJava` `#ServerSide` `#JavaCommunity` `#CommunityDayForJava` `#DevCommunity` `#TechCommunity`
