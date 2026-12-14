# Post #91: Record Patterns - Destructuring Domain Data Cleanly

**Series:** Architecting Knowledge - Java Wisdom Series  
**Published:** December 16, 2026  
**Topic:** Record Patterns, Nested Patterns, Unnamed Patterns, Pattern Matching for switch, Domain Modeling  

---

## The Problem

A shipping rule read: "Orders to remote regions above five thousand rupees ship free for gold customers, and everyone else pays a surcharge." The code that implemented it was a staircase of getters: get the order, get the customer, get the tier, get the address, check for null at each level, then compare. Three weeks later someone reordered two checks and the rule silently stopped applying in one region.

When data is modeled as records, we do not need to ask objects for their parts one call at a time. We can describe the shape we expect and let Java take the object apart for us.

## Code Example

### ❌ Without Record Patterns: A Staircase Of Getters

```java
double shippingFee(Object obj) {
    if (obj instanceof Order) {
        Order order = (Order) obj;
        Customer customer = order.getCustomer();
        Address address = order.getAddress();
        if (customer != null && address != null) {
            if (customer.getTier() == Tier.GOLD && order.getTotal() > 5_000) {
                return 0.0;
            }
            if (address.getZone() == Zone.REMOTE) {
                // Failure Scenario
                // Each Level Repeats A Cast, A Getter And A Null Check
                // Reordering Two Checks Changes The Business Rule Silently
                return 250.0;
            }
        }
    }
    return 50.0;
}
```

### ✅ Solution 1: Match The Shape And Bind The Parts

```java
enum Tier { STANDARD, SILVER, GOLD }
enum Zone { METRO, REGIONAL, REMOTE }

record Customer(String name, Tier tier) {}
record Address(String city, Zone zone) {}
record Order(String id, Customer customer, Address address, long total) {}

// Test The Type And Extract The Nested Components In One Expression
boolean qualifiesForFreeShipping(Object obj) {
    return obj instanceof Order(var id, Customer(var name, var tier), var address, var total)
            && tier == Tier.GOLD
            && total > 5_000;
}
```

### ✅ Solution 2: Nested Patterns, Guards And Unnamed Patterns In A Switch

```java
double shippingFee(Order order) {
    return switch (order) {
        // Underscore Marks A Component We Do Not Need
        case Order(_, Customer(_, Tier t), _, long total)
                when t == Tier.GOLD && total > 5_000 -> 0.0;

        case Order(_, _, Address(_, Zone z), _)
                when z == Zone.REMOTE -> 250.0;

        case Order(_, Customer(_, Tier t), _, _)
                when t == Tier.SILVER -> 25.0;

        case Order o -> 50.0;
    };
}
```

### ✅ Solution 3: Combine With Sealed Types For Safe Branching

```java
sealed interface Payment permits Card, Upi, NetBanking {}
record Card(String last4, String network)  implements Payment {}
record Upi(String handle)                  implements Payment {}
record NetBanking(String bank)             implements Payment {}

record Checkout(Order order, Payment payment) {}

// Two Levels Of Destructuring And An Exhaustive Switch
String receiptLine(Checkout checkout) {
    return switch (checkout) {
        case Checkout(Order(var id, _, _, var total), Card(var last4, var network))
                -> id + ": " + total + " Paid By " + network + " Ending " + last4;
        case Checkout(Order(var id, _, _, var total), Upi(var handle))
                -> id + ": " + total + " Paid By UPI " + handle;
        case Checkout(Order(var id, _, _, var total), NetBanking(var bank))
                -> id + ": " + total + " Paid By Net Banking " + bank;
    };
}
```

## Why This Matters

Record patterns make the shape of your data visible in the code that uses it. Reviewers read the rule once instead of tracing getters, and the compiler checks the types. They pair naturally with sealed hierarchies, which keeps branching exhaustive, and unnamed patterns keep the focus on the components that matter. One guideline: keep patterns shallow and readable. If a pattern needs more than two levels of nesting, that is often a sign the model deserves a method of its own.

## Key Takeaway

Describe the shape of the data you expect and let the language destructure it for you.

Use guards for business conditions and `_` for components you do not need.

Combine record patterns with sealed types to keep every branch checked by the compiler.

Keep nesting shallow so the rule stays readable.

---

**Tags:** `#Java` `#JavaWisdom` `#RecordPatterns` `#PatternMatching` `#ModernJava` `#DomainModeling` `#JUG` `#JavaUserGroup` `#JUGIndia` `#JavaDevs` `#JavaDeveloper` `#SpringDeveloper` `#BackendDeveloper` `#EnterpriseJava` `#ServerSide` `#JavaCommunity` `#CommunityDayForJava` `#DevCommunity` `#TechCommunity`
