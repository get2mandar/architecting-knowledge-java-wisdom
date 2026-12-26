# Post #94: Flexible Constructor Bodies - Validating Before super()

**Series:** Architecting Knowledge - Java Wisdom Series  
**Published:** December 27, 2026  
**Topic:** Flexible Constructor Bodies, super(), Constructor Validation, Object Initialization, Inheritance Safety  

---

## The Problem

A base class called an overridable method from its constructor to print a startup message. The subclass overrode that method and used a field it had just received through its own constructor. At runtime the field was still `null`, because Java runs the superclass constructor first, before the subclass had assigned anything. The result was a `NullPointerException` in a constructor, with a stack trace that confused everyone.

For years the language gave us a rigid rule: `super(...)` must be the first statement. Anything we wanted to check or prepare had to be squeezed into the call itself. Java 25 finalized flexible constructor bodies, which allow statements before `super(...)` as long as they do not touch the object that is not yet built.

## Code Example

### ❌ Without Flexible Bodies: Super First, Validate Later

```java
class Base {
    Base() {
        log();                                   // Calls An Overridable Method
    }
    void log() { }
}

class Child extends Base {
    private final String prefix;

    Child(String prefix) {
        super();                                 // Runs First, Before prefix Is Assigned
        this.prefix = prefix;
    }

    @Override
    void log() {
        // Failure Scenario
        // This Runs From The Base Constructor
        // prefix Is Still null At This Point And The Constructor Fails
        System.out.println(prefix.length());
    }
}

class RefundPayment extends Payment {
    RefundPayment(String id, long cents) {
        super(id, -cents);                       // A Negative Input Is Accepted Silently
        // Validation Can Only Run After The Parent Is Already Built
    }
}
```

### ✅ Solution 1: Validate Arguments Before Calling super

```java
class Payment {
    protected final String id;
    protected final long cents;

    Payment(String id, long cents) {
        this.id = id;
        this.cents = cents;
    }
}

class RefundPayment extends Payment {

    RefundPayment(String id, long cents) {
        // Statements Before super Are Allowed As Long As They Do Not Use this
        Objects.requireNonNull(id, "Id Is Required");
        if (cents <= 0) {
            throw new IllegalArgumentException("Refund Amount Must Be Positive");
        }
        super(id, -cents);
    }
}
```

### ✅ Solution 2: Prepare The Argument You Pass To super

```java
class Customer extends Party {

    Customer(String rawEmail) {
        // Normalize And Check Once, Then Pass The Clean Value Up
        var email = rawEmail.trim().toLowerCase(Locale.ROOT);
        if (!email.contains("@")) {
            throw new IllegalArgumentException("Invalid Email");
        }
        super(email);
    }
}

// Before This Change The Usual Workaround Was A Static Helper
// super(normalize(rawEmail))
// Which Spread One Rule Across Two Places
```

### ✅ Solution 3: Initialize Your Own Fields Before The Parent Runs

```java
class Child extends Base {
    private final String prefix;

    Child(String prefix) {
        // Assigning A Field Of This Class Before super Is Allowed
        this.prefix = Objects.requireNonNull(prefix);
        super();
    }

    @Override
    void log() {
        // Now The Base Constructor Sees A Fully Prepared Field
        System.out.println(prefix.length());
    }
}

// Not Allowed Before super
// Reading A Field, Calling An Instance Method Or Using this In Any Other Way
```

## Why This Matters

Constructors are where invariants are born, and the earlier you can reject bad input, the fewer half-built objects exist. Flexible constructor bodies let validation and preparation live in the constructor that owns them, in reading order, with no helper methods acting as workarounds. They also fix a quiet class of inheritance bugs where a parent constructor reaches into the child before it is ready. The restriction is sensible: you can prepare, but you cannot use an object that is not constructed yet.

## Key Takeaway

Statements before `super(...)` let you validate and prepare arguments in the constructor that owns them.

A subclass can now assign its own fields before the parent constructor runs, which closes a common initialization bug.

The rule is simple: you may prepare, but you may not use `this` before the parent is built.

---

**Tags:** `#Java` `#JavaWisdom` `#Java25` `#Constructors` `#ObjectOrientedDesign` `#ModernJava` `#JUG` `#JavaUserGroup` `#JUGIndia` `#JavaDevs` `#JavaDeveloper` `#SpringDeveloper` `#BackendDeveloper` `#EnterpriseJava` `#ServerSide` `#JavaCommunity` `#CommunityDayForJava` `#DevCommunity` `#TechCommunity`
