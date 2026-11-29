# Post #86: Evaluating Domain Agents - Golden Datasets and Regression Tests
 
**Series:** Architecting Knowledge - Java Wisdom Series  
**Published:** November 29, 2026  
**Topic:** Agent Evaluation, Golden Datasets, Regression Testing, JUnit 5, Quality Gates  
 
---
 
## The Problem
 
The team improved the claims prompt on Tuesday. Everyone tried three questions, all looked better, and it shipped. By Friday, a question about deductibles that had worked for weeks started returning the wrong number.
 
With ordinary code, a regression test would have caught it. With an AI agent, teams often fall back on "it feels better." A golden dataset brings back the discipline we already trust: known questions, known expectations, and a build that fails when quality drops.
 
## Code Example
 
### ❌ Without Evaluation: Manual Eyeballing
 
```java
// Change The Prompt
// Ask Three Questions In The Console
// "Looks Good" Ship It
 
// Failure Scenario
// Older Behavior Breaks Silently
// Nobody Notices Until A Customer Does
```
 
### ✅ Solution 1: Capture Expectations As A Golden Dataset
 
```java
record GoldenCase(String question, String mustContain, String expectedTool) {}
 
static Stream<GoldenCase> goldenCases() {
    return Stream.of(
        new GoldenCase("What is the deductible for policy P-100?", "5,000", "policyDetails"),
        new GoldenCase("Is claim C-9 approved?", "UNDER_REVIEW", "claimStatus")
    );
}
```
 
### ✅ Solution 2: Assert On Facts And Behavior, Not Exact Wording
 
```java
@ParameterizedTest
@MethodSource("goldenCases")
void agentAnswersGoldenCases(GoldenCase c) {
    var result = agent.ask(c.question());
 
    // Check The Business Fact And The Tool That Was Used
    assertThat(result.answer()).contains(c.mustContain());
    assertThat(result.toolsCalled()).contains(c.expectedTool());
}
```
 
### ✅ Solution 3: Gate The Pipeline On A Pass Rate
 
```java
@Test
void passRateStaysAboveThreshold() {
    double passRate = evaluator.run(goldenCases()).passRate();
 
    // Models Vary Slightly, So Use A Threshold For Free Text Checks
    assertThat(passRate).isGreaterThanOrEqualTo(0.95);
}
```
 
## Why This Matters
 
Prompts, models, and retrieval settings all change over time, and each change can help one case while hurting another. A small golden dataset, grown from real failures, becomes your safety net. Run it before every prompt or model change, and add a new case every time production teaches you something.
 
## Key Takeaway
 
You cannot improve what you do not measure. Turn every agent failure into a permanent regression test.
 
---
 
**Tags:** `#Java` `#JavaWisdom` `#SpringAI` `#AIEvaluation` `#TestAutomation` `#JUnit5` `#AIArchitecture` `#JUG` `#JavaUserGroup` `#JUGIndia` `#JavaDevs` `#JavaDeveloper` `#SpringDeveloper` `#BackendDeveloper` `#EnterpriseJava` `#ServerSide` `#JavaCommunity` `#CommunityDayForJava` `#DevCommunity` `#TechCommunity`
