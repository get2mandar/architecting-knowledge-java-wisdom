# Post #90: Primitive Patterns in Switch - What Changed and Why

**Series:** Architecting Knowledge - Java Wisdom Series  
**Published:** December 13, 2026  
**Topic:** Primitive Type Patterns, instanceof, switch, Safe Conversions, Preview Features

---

## The Problem

A payment integration received an amount as a `long` of cents and had to pass it to a legacy API that accepts an `int`. The developer wrote a cast. It worked for months, until a large corporate payment overflowed and the legacy system received a negative number.

Pattern matching in Java began with reference types, while primitives stayed outside. Primitive type patterns close that gap and bring the same "test and bind in one step" idea to numbers, with a built-in safety rule: a pattern matches only when the conversion loses nothing.

A status note first: this feature is still a preview feature in current Java releases (it remains in preview in Java 27), so you need `--enable-preview`, and the details may still change. Treat these examples as a look ahead for learning and review readiness, not as production guidance.

## Code Example

### ❌ Without Primitive Patterns: Silent Casts And Hand-Written Range Checks

```java
long cents = payment.cents();

// Failure Scenario
// A Large Value Overflows Without Any Error
// The Legacy API Receives A Negative Amount
int legacyAmount = (int) cents;

// The Defensive Version Works But Turns A Normal Check Into Exception Handling
try {
    legacyAmount = Math.toIntExact(cents);
} catch (ArithmeticException e) {
    rejectAsTooLarge(cents);
}

// Status Mapping Needs A Separate Range Check Outside The Switch
String level;
if (httpStatus >= 500) {
    level = "Server Error";
} else if (httpStatus >= 400) {
    level = "Client Error";
} else {
    level = "Other";
}
```

### ✅ Solution 1: instanceof Asks Whether The Conversion Is Exact

```java
// Preview Feature
// Compile And Run With The Same JDK Release And --enable-preview

void sendToLegacy(long cents, double taxRate) {
    // Matches Only When The Value Fits In An int
    if (cents instanceof int amount) {
        legacy.send(amount);
    } else {
        rejectAsTooLarge(cents);
    }

    // A double Matches int Only When It Has No Fractional Part
    // 18.0 Matches, 18.5 Does Not
    if (taxRate instanceof int wholePercent) {
        legacy.setTaxPercent(wholePercent);
    } else {
        legacy.setTaxRate(taxRate);
    }
}
```

### ✅ Solution 2: Switch Over Primitives With Guards

```java
// Preview Feature
String statusLevel(int httpStatus) {
    return switch (httpStatus) {
        case 200 -> "OK";
        case 404 -> "Not Found";
        case int s when s >= 500 -> "Server Error " + s;
        case int s when s >= 400 -> "Client Error " + s;
        case int s -> "Other " + s;
    };
}

// Long Selectors Use Long Constants And Patterns
String feeBand(long cents) {
    return switch (cents) {
        case 0L -> "Free";
        case long c when c < 10_000L -> "Standard";
        case long c -> "Premium";
    };
}

// Boolean Selectors Are Exhaustive With true And false
String describe(boolean active) {
    return switch (active) {
        case true  -> "Active";
        case false -> "Inactive";
    };
}
```

### ✅ Solution 3: Use Primitive Patterns Inside Record Patterns

```java
// Preview Feature
record Reading(String sensor, double value) {}

String describe(Reading reading) {
    return switch (reading) {
        // Whole Numbers Get A Cleaner Message
        case Reading(var sensor, int whole) -> sensor + " Reads Exactly " + whole;
        case Reading(var sensor, double v)  -> sensor + " Reads " + v;
    };
}

// describe(new Reading("T1", 21.0)) -> "T1 Reads Exactly 21"
// describe(new Reading("T1", 21.5)) -> "T1 Reads 21.5"
```

## Why This Matters

The important change is not new syntax but a new guarantee: a pattern matches only when the conversion is safe, so range and precision checks stop being hand-written arithmetic or exception handling. As an architect, the practical advice is to experiment on a branch, keep preview features out of production code, and track the status of the proposal before adopting it. Understanding what the feature promises now helps your team review code confidently when it is finalized.

## Key Takeaway

Primitive patterns let the language answer "can this number be safely converted?".

They extend pattern matching to instanceof, switch and record patterns with every primitive type.

The feature is still in preview, so use it to learn and experiment, and ship it only when it is final.

---

**Tags:** `#Java` `#JavaWisdom` `#PatternMatching` `#PreviewFeatures` `#ProjectAmber` `#ModernJava` `#JUG` `#JavaUserGroup` `#JUGIndia` `#JavaDevs` `#JavaDeveloper` `#SpringDeveloper` `#BackendDeveloper` `#EnterpriseJava` `#ServerSide` `#JavaCommunity` `#CommunityDayForJava` `#DevCommunity` `#TechCommunity`
