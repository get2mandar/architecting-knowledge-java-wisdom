# Post #95: Retiring Static Factory Workarounds - Constructors Done Right

**Series:** Architecting Knowledge - Java Wisdom Series  
**Published:** December 30, 2026  
**Topic:** Static Factory Methods, Constructor Chaining, this(), Flexible Constructor Bodies, API Design  

---

## The Problem

A `Money` class had a private constructor and three static factory methods: `of`, `parse`, and `fromDecimal`. A new developer asked why. The honest answer from the team was history: constructors could not parse a string and then delegate to another constructor, so every conversion had to become a static method that did the work and then called `new`.

Static factories are a valuable design tool, but some of ours exist only as workarounds for a language limitation. After flexible constructor bodies, we can sort them into two groups: the ones that carry meaning, and the ones that were a detour around the constructor rule.

## Code Example

### ❌ Without Flexible Bodies: A Factory That Exists Only To Work Around The Rule

```java
public final class Money {
    private final long cents;
    private final String currency;

    private Money(long cents, String currency) {
        this.cents = cents;
        this.currency = currency;
    }

    // Failure Scenario
    // The Parsing And Validation Had To Live Outside The Constructor
    // Because this(...) Had To Be The First Statement
    // The Public API Hides The Constructors And New Callers Cannot Find The Rules
    public static Money parse(String text) {
        String[] parts = text.trim().split(" ");
        if (parts.length != 2) {
            throw new IllegalArgumentException("Expected: <amount> <currency>");
        }
        return new Money(toCents(parts[0]), parts[1]);
    }

    private static long toCents(String amount) {
        return new BigDecimal(amount).movePointRight(2).longValueExact();
    }
}
```

### ✅ Solution 1: Parse In The Constructor, Then Delegate With this(...)

```java
public final class Money {
    private final long cents;
    private final String currency;

    public Money(long cents, String currency) {
        this.cents = cents;
        this.currency = Objects.requireNonNull(currency);
    }

    // A Convenience Constructor Prepares Its Arguments, Then Delegates
    public Money(String text) {
        String[] parts = text.trim().split(" ");
        if (parts.length != 2) {
            throw new IllegalArgumentException("Expected: <amount> <currency>");
        }
        long parsedCents = new BigDecimal(parts[0]).movePointRight(2).longValueExact();
        this(parsedCents, parts[1]);
    }
}
```

### ✅ Solution 2: Keep Validation Inside Subclass Constructors

```java
abstract class Document {
    protected final String id;
    Document(String id) { this.id = id; }
}

class Invoice extends Document {
    private final long totalCents;

    Invoice(String id, long totalCents) {
        // No Static Create Method Needed To Reject Bad Input Early
        if (!id.startsWith("INV-")) {
            throw new IllegalArgumentException("Invoice Ids Start With INV-");
        }
        if (totalCents < 0) {
            throw new IllegalArgumentException("Total Must Not Be Negative");
        }
        super(id);
        this.totalCents = totalCents;
    }
}
```

### ✅ Solution 3: Keep Factories That Add Meaning

```java
public final class Currency {
    private static final Map<String, Currency> CACHE = new ConcurrentHashMap<>();
    private final String code;

    private Currency(String code) { this.code = code; }

    // A Factory That Caches Instances Is A Real Design Choice
    public static Currency of(String code) {
        return CACHE.computeIfAbsent(code, Currency::new);
    }
}

// Keep A Static Factory When It
// Has A Meaningful Name Such As fromCents Or ofDays
// Returns A Cached Or Shared Instance
// May Return A Subtype Or Hide Implementation Classes

// Retire A Static Factory When It
// Exists Only To Run Code Before this(...) Or super(...)
```

## Why This Matters

Good API design makes the common path obvious. When every conversion hides behind a private constructor, callers have to discover factories by reading documentation. Moving workaround factories back into constructors keeps the rules next to the fields they protect and shortens the public surface. Static factories that carry a name, a cache, or a subtype remain the right tool. The skill is knowing which kind you have.

## Key Takeaway

Many static factories were workarounds for the rule that this(...) and super(...) must come first.

Flexible constructor bodies let constructors parse, validate and delegate on their own.

Keep factories that add meaning, such as clear names, caching or subtype hiding, and retire the ones that only add a detour.

---

**Tags:** `#Java` `#JavaWisdom` `#Java25` `#APIDesign` `#Constructors` `#CleanCode` `#JUG` `#JavaUserGroup` `#JUGIndia` `#JavaDevs` `#JavaDeveloper` `#SpringDeveloper` `#BackendDeveloper` `#EnterpriseJava` `#ServerSide` `#JavaCommunity` `#CommunityDayForJava` `#DevCommunity` `#TechCommunity`
