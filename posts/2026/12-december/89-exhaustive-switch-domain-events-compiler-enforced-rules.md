# Post #89: Exhaustive Switch on Domain Events - Compiler-Enforced Business Rules

**Series:** Architecting Knowledge - Java Wisdom Series  
**Published:** December 9, 2026  
**Topic:** Sealed Interfaces, Exhaustive Switch, Domain Events, Pattern Matching, Compile-Time Safety

---

## The Problem

The business added a new event, `OrderRefunded`. Everyone updated the producer. Nobody remembered the three handlers that decide how events affect the ledger, the invoice and the customer notification. One of them had a `default` branch that quietly ignored unknown events, so refunds never reached the ledger for two weeks.

The most expensive bugs are the rules we forgot to update. A sealed hierarchy plus an exhaustive switch moves that reminder from a production incident into the compiler.

## Code Example

### ❌ Without Exhaustiveness: Open Types And A Default Branch

```java
List<LedgerEntry> ledgerEntries(Object event) {
    if (event instanceof OrderPlaced) {
        return List.of();
    } else if (event instanceof OrderPaid) {
        OrderPaid paid = (OrderPaid) event;
        return List.of(new LedgerEntry("CASH", paid.cents()));
    }
    // Failure Scenario
    // OrderRefunded Arrives In A Later Release
    // It Falls Through To This Line And Nobody Is Told
    // The Ledger Quietly Drifts From Reality
    return List.of();
}
```

### ✅ Solution 1: Close The Set Of Events

```java
sealed interface OrderEvent permits OrderPlaced, OrderPaid, OrderShipped, OrderRefunded {}

record OrderPlaced(String orderId, long cents)   implements OrderEvent {}
record OrderPaid(String orderId, long cents)     implements OrderEvent {}
record OrderShipped(String orderId)              implements OrderEvent {}
record OrderRefunded(String orderId, long cents) implements OrderEvent {}

record LedgerEntry(String account, long cents) {}
```

### ✅ Solution 2: One Rule Per Handler, Every Event Answered

```java
@Component
class LedgerRules {

    // No Default Branch
    // Every Permitted Event Must Be Handled Or The Code Does Not Compile
    List<LedgerEntry> entriesFor(OrderEvent event) {
        return switch (event) {
            case OrderPlaced e   -> List.of();
            case OrderPaid e     -> List.of(new LedgerEntry("CASH", e.cents()),
                                            new LedgerEntry("RECEIVABLE", -e.cents()));
            case OrderShipped e  -> List.of();
            case OrderRefunded e -> List.of(new LedgerEntry("CASH", -e.cents()),
                                            new LedgerEntry("REFUNDS", e.cents()));
        };
    }
}

@Component
class CustomerNotifier {

    String messageFor(OrderEvent event) {
        return switch (event) {
            case OrderPlaced e   -> "We received your order " + e.orderId();
            case OrderPaid e     -> "Payment received for " + e.orderId();
            case OrderShipped e  -> "Your order " + e.orderId() + " is on its way";
            // Guards Refine A Case Without Losing Exhaustiveness
            case OrderRefunded e when e.cents() > 50_000 -> "Large refund issued for " + e.orderId();
            case OrderRefunded e -> "Refund issued for " + e.orderId();
        };
    }
}
```

### ✅ Solution 3: Let The Compiler List What You Forgot

```java
// A Spring Listener On The Sealed Supertype Receives Every Event
@Component
class EventDispatcher {
    private final LedgerRules ledgerRules;
    private final LedgerRepository ledger;

    EventDispatcher(LedgerRules ledgerRules, LedgerRepository ledger) {
        this.ledgerRules = ledgerRules;
        this.ledger = ledger;
    }

    @EventListener
    void on(OrderEvent event) {
        ledger.saveAll(ledgerRules.entriesFor(event));
    }
}

// Tomorrow The Business Adds A New Event
// sealed interface OrderEvent permits ..., OrderCancelled {}
//
// Every Switch Above Now Fails To Compile
// error: the switch expression does not cover all possible input values
//
// The Build Produces A Precise To-Do List Before Anything Reaches Production
```

## Why This Matters

Business rules usually fail at the edges, when something new is added and something old is forgotten. With a sealed hierarchy, each switch over the events becomes a checklist the compiler enforces. Adding `OrderCancelled` produces a list of every place that needs a decision, in the ledger, the notifier and anywhere else. Resist the urge to add `default`: it trades safety for convenience, and it is the exact line that hid the refund bug.

## Key Takeaway

Model domain events as a sealed hierarchy so the set of events is closed and known.

Write switch expressions without `default`, so a new event breaks the build instead of production.

Let the compiler produce the list of rules that need an update.

---

**Tags:** `#Java` `#JavaWisdom` `#SealedClasses` `#PatternMatching` `#DomainEvents` `#DDD` `#JUG` `#JavaUserGroup` `#JUGIndia` `#JavaDevs` `#JavaDeveloper` `#SpringDeveloper` `#BackendDeveloper` `#EnterpriseJava` `#ServerSide` `#JavaCommunity` `#CommunityDayForJava` `#DevCommunity` `#TechCommunity`
