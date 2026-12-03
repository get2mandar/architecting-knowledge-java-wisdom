# Post #85: Domain-Aware Prompts - Injecting Business Context into LLMs
 
**Series:** Architecting Knowledge - Java Wisdom Series  
**Published:** November 25, 2026  
**Topic:** Domain-Aware Prompts, Ubiquitous Language, Bounded Context, Prompt Templates, Spring AI  
 
---
 
## The Problem
 
An insurance team asked their assistant, "Is this claim within limit?" The answer was polished and wrong. In the business, "limit" means the per-incident ceiling for this policy type, while the model understood it as a generic spending limit.
 
A general model knows the world but not your domain. Domain-Driven Design taught us that language is the model. Giving the LLM your ubiquitous language, scoped to the right bounded context, is how it starts sounding like a colleague instead of a tourist.
 
## Code Example
 
### ❌ Without Context: Generic Question, Generic Answer
 
```java
String answer = chatClient.prompt()
    .user("Is this claim within limit?")
    .call()
    .content();
 
// Failure Scenario
// "Limit" Is Interpreted In A Generic Way
// The Answer Sounds Right And Misleads The Adjuster
```
 
### ✅ Solution 1: Teach The Glossary In A System Prompt
 
```text
You are an assistant for claims adjusters.
Use these business terms exactly:
- Limit: the maximum payable amount per incident for the policy type.
- Deductible: the amount the insured pays before coverage applies.
- Claim Status: one of FILED, UNDER_REVIEW, APPROVED, REJECTED.
If a term is not defined here, say you are unsure.
```
 
### ✅ Solution 2: Scope Context To The Bounded Context
 
```java
// One Glossary Per Bounded Context, Chosen By The Use Case
String glossary = glossaries.forContext("claims");
 
String answer = chatClient.prompt()
    .system(s -> s.text(claimsPrompt).param("glossary", glossary))
    .user(question)
    .call()
    .content();
```
 
### ✅ Solution 3: Treat Prompts As Versioned Artifacts
 
```java
@Value("classpath:/prompts/claims-system-v3.st")
private Resource claimsPrompt;
 
// The Prompt Lives In Source Control
// Changes Go Through Review And Are Covered By Evaluation Tests
```
 
## Why This Matters
 
Most "hallucinations" in business applications are really vocabulary mismatches. Injecting a short, precise glossary and the facts for the current case is cheaper and safer than hoping the model guesses your meaning. Keep contexts small and scoped, because stuffing every term of the enterprise into one prompt recreates the big ball of mud.
 
## Key Takeaway
 
Give the model your ubiquitous language, one bounded context at a time, and keep prompts under version control.
 
---
 
**Tags:** `#Java` `#JavaWisdom` `#SpringAI` `#DDD` `#PromptEngineering` `#DomainDrivenDesign` `#AIArchitecture` `#JUG` `#JavaUserGroup` `#JUGIndia` `#JavaDevs` `#JavaDeveloper` `#SpringDeveloper` `#BackendDeveloper` `#EnterpriseJava` `#ServerSide` `#JavaCommunity` `#CommunityDayForJava` `#DevCommunity` `#TechCommunity`
