# Post #92: Small Java - Instance Main for Scripts and Glue Code

**Series:** Architecting Knowledge - Java Wisdom Series  
**Published:** December 20, 2026  
**Topic:** Compact Source Files, Instance Main Methods, Java Scripting, Glue Code, Developer Experience  

---

## The Problem

An operations engineer needed a small utility to reconcile two order exports at month end. She reached for Python because "Java needs a class, a public static void main, a build file and a compile step." The utility grew, was rewritten in Java a year later, and the team ended up maintaining the same logic twice.

Part of what stopped her was ceremony, not capability. Java 25 finalized a smaller front door for small programs, so glue code can start as a single file and grow into a proper project only when it needs to.

## Code Example

### ❌ Without Small Java: Ceremony Before The First Line Of Logic

```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.List;
import java.util.Map;

public class ReconcileOrders {

    public static void main(String[] args) throws IOException {
        // Failure Scenario
        // A Class, Imports, A Public Modifier And A Static Method Come First
        // Every Helper Must Also Be Static
        // Small Scripts Move To Other Languages And The Logic Gets Duplicated
        System.out.println("Starting");
    }
}
```

### ✅ Solution 1: An Instance Main Method In A Compact Source File

```java
// File: Hello.java
// No Class Declaration, No Static, No Args Needed
void main() {
    System.out.println("Starting");
}

// Run It Directly Without A Separate Compile Step
// java Hello.java
```

### ✅ Solution 2: A Real Glue Script With Helpers And A Record

```java
// File: ReconcileOrders.java
// Packages Exported By java.base Are Imported Automatically In A Compact Source File
// So List, Map, Path, Files And Collectors Need No Import Lines

record Row(String id, long cents) {}

void main(String[] args) throws IOException {
    if (args.length != 2) {
        System.err.println("Usage: java ReconcileOrders.java <fileA> <fileB>");
        return;
    }

    Map<String, Row> left  = load(Path.of(args[0]));
    Map<String, Row> right = load(Path.of(args[1]));

    List<String> missingInB = left.keySet().stream()
        .filter(id -> !right.containsKey(id))
        .sorted()
        .toList();

    List<String> mismatched = left.values().stream()
        .filter(r -> right.containsKey(r.id()) && right.get(r.id()).cents() != r.cents())
        .map(Row::id)
        .sorted()
        .toList();

    System.out.println("Missing In B   : " + missingInB.size() + " " + missingInB);
    System.out.println("Amount Differs : " + mismatched.size() + " " + mismatched);
}

Map<String, Row> load(Path file) throws IOException {
    try (var lines = Files.lines(file)) {
        return lines.skip(1)                 // Skip The Header Row
                    .map(this::parse)
                    .collect(Collectors.toMap(Row::id, r -> r));
    }
}

Row parse(String line) {
    String[] parts = line.split(",");
    return new Row(parts[0].trim(), Long.parseLong(parts[1].trim()));
}

// Run It With
// java ReconcileOrders.java orders-a.csv orders-b.csv
```

### ✅ Solution 3: Know When To Graduate To A Real Project

```java
// The Script Becomes A Normal Class When It Needs Tests, Dependencies Or More Contributors
// The Logic Moves Over Unchanged, Only The Wrapper Is Added

public final class OrderReconciler {

    record Row(String id, long cents) {}
    record Result(List<String> missingInB, List<String> mismatched) {}

    // A Pure Function Is Easy To Unit Test Without Touching Files
    static Result compare(Map<String, Row> left, Map<String, Row> right) {
        var missing = left.keySet().stream()
            .filter(id -> !right.containsKey(id)).sorted().toList();
        var mismatched = left.values().stream()
            .filter(r -> right.containsKey(r.id()) && right.get(r.id()).cents() != r.cents())
            .map(Row::id).sorted().toList();
        return new Result(missing, mismatched);
    }
}

// Good Fit For A Single File
// One-Off Utilities, Data Fixes, Migration Helpers, Teaching Examples
//
// Move To A Real Project When
// The Code Needs Dependencies, Tests, Packaging Or Several Contributors
```

## Why This Matters

Small Java is not about replacing production services. It lowers the cost of the first step, which keeps useful glue code in the language your team already knows and reviews. Because the file is still ordinary Java, graduating it later means wrapping it in a class, not rewriting it. It also helps onboarding, since newcomers meet variables, methods and loops before they meet access modifiers and static.

## Key Takeaway

A compact source file with an instance `main` removes the ceremony for scripts and glue code.

You can run it directly with `java File.java`, with no separate build step.

The code is ordinary Java, so it can graduate to a normal class and project when it earns the structure.

---

**Tags:** `#Java` `#JavaWisdom` `#Java25` `#InstanceMain` `#DeveloperExperience` `#ModernJava` `#JUG` `#JavaUserGroup` `#JUGIndia` `#JavaDevs` `#JavaDeveloper` `#SpringDeveloper` `#BackendDeveloper` `#EnterpriseJava` `#ServerSide` `#JavaCommunity` `#CommunityDayForJava` `#DevCommunity` `#TechCommunity`
