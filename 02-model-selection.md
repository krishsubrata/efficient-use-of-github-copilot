# Choosing the Right GitHub Copilot Model

> **Purpose:** Help developers choose a Copilot model that is capable enough for the task without consuming unnecessary AI credits.
>
> **Last verified:** 31 July 2026

GitHub Copilot supports multiple AI models with different strengths. Some prioritise speed and cost efficiency, while others are better at agentic coding, deep reasoning, debugging, architecture-level analysis, or multimodal work.

The best model is not always the most powerful model. The best model is the **least expensive model that can complete the task reliably, safely, and with an acceptable number of retries**.

GitHub itself recommends choosing models by task rather than by model name. Model availability, pricing, supported clients, and organisation policies can change, so always verify the current options in the official documentation.

- [AI model comparison](https://docs.github.com/en/copilot/reference/ai-models/model-comparison)
- [Supported AI models in GitHub Copilot](https://docs.github.com/en/copilot/reference/ai-models/supported-models)
- [Models and pricing](https://docs.github.com/en/copilot/reference/copilot-billing/models-and-pricing)

---

## Learning objectives

After completing this module, you should be able to:

1. Classify a task before choosing a model.
2. Decide when to use **Auto** and when to select a model manually.
3. Match simple, coding-focused, agentic, and reasoning-heavy tasks to an appropriate model category.
4. Recognise when larger context windows or higher reasoning levels are justified.
5. Escalate to a stronger model only when evidence shows it is necessary.
6. Reduce waste caused by oversized context, repeated retries, and unnecessarily long agent sessions.

---

## 1. Start with the task, not the model

Before opening the model picker, classify the work.

### A. Simple and repetitive work

Examples:

- Explain a small function.
- Rename variables.
- Convert JavaScript to TypeScript.
- Add comments or documentation.
- Generate a regular expression.
- Fix a syntax error.
- Create a small mock object.
- Summarise a short file.

These tasks usually need speed and acceptable accuracy, not deep reasoning.

**Recommended starting point:** Auto or a fast, lower-cost general-purpose model.

---

### B. Normal software implementation

Examples:

- Implement a well-defined feature.
- Generate unit tests.
- Refactor a component.
- Add validation and error handling.
- Update an API integration.
- Modify several related files.
- Investigate a failing test with a clear error message.

These tasks benefit from a coding-focused model that understands implementation patterns and can produce structured changes.

**Recommended starting point:** Auto or a coding-focused model such as GPT-5.3-Codex, when available and permitted by your organisation.

GitHub currently describes GPT-5.3-Codex as suited to **agentic software development**. Because model availability changes, confirm its current status in the [supported-models documentation](https://docs.github.com/en/copilot/reference/ai-models/supported-models).

---

### C. Complex debugging and deep reasoning

Examples:

- Diagnose an intermittent production issue.
- Trace a bug across multiple services.
- Analyse a race condition or memory leak.
- Compare architectural alternatives.
- Plan a large migration.
- Explain an unfamiliar subsystem with many dependencies.
- Review a security-sensitive design.

These tasks may justify a stronger reasoning model because they require multi-step analysis rather than straightforward code generation.

**Recommended starting point:** Auto. Select an advanced reasoning model manually only when the task remains unresolved or requires deliberate architectural analysis.

GitHub’s model comparison currently groups models such as GPT-5.4 and GPT-5.5 under deep reasoning and debugging. Treat these as examples rather than permanent recommendations, because the catalogue changes frequently.

---

### D. Agentic, multi-step work

Examples:

- Explore a codebase and identify all affected files.
- Implement a feature, run tests, fix failures, and repeat.
- Upgrade a dependency across the project.
- Create a migration plan and apply the changes.
- Use terminal tools or MCP integrations.

In VS Code Agent mode, Copilot can determine which files to edit, suggest terminal commands, and iterate until the task is complete. That autonomy can be useful, but it can also consume more tokens because the agent may inspect many files, run tools, and produce several rounds of output.

**Recommended starting point:** Auto or a coding-focused/agentic model, with a tightly scoped task and clear completion criteria.

Use Agent mode only when the task genuinely requires multiple steps. For a small, defined change, Edit mode or inline chat usually gives more control and may require fewer model calls.

- [Chat, Edit mode, and Agent mode in the IDE](https://docs.github.com/en/copilot/how-tos/chat-with-copilot/chat-in-ide)

---

### E. Visual or multimodal work

Examples:

- Analyse a screenshot of an error.
- Read a diagram.
- Compare a UI image with implementation code.
- Review a PDF specification together with source files.

Choose a model that supports the required visual capability in your current Copilot client. Do not assume every model supports every attachment type or client.

- [Supported models and extended capabilities](https://docs.github.com/en/copilot/reference/ai-models/supported-models)

---

## 2. Use Auto as the default

For most developers, **Auto** should be the default starting option.

GitHub states that Auto model selection chooses a model based on task complexity, availability, performance, and organisation policies. It is designed to route straightforward work to faster, lower-cost models while reserving more capable models for tasks that need them.

Benefits include:

- Less time spent manually choosing a model.
- Better cost efficiency.
- Lower exposure to rate limits or temporary model availability problems.
- Automatic routing based on the task rather than the language used in the prompt.
- A **10% discount on model costs** for paid Copilot plans in supported Copilot products.

Auto is subject to:

- Your Copilot plan.
- The Copilot client you are using.
- Models allowed by your organisation or enterprise.
- Data-residency, FedRAMP, or evaluation-model policies.

Use manual selection when:

- You are comparing model quality for training or evaluation.
- You need a known coding-focused model for a specialised implementation task.
- You need a particular reasoning capability.
- Auto repeatedly produces inadequate results.
- Your team has an approved model for a regulated or high-risk workflow.

Avoid switching models repeatedly within the same session without a clear reason. GitHub notes that switching models mid-session can increase cost without providing enough improvement in quality.

- [About Copilot Auto model selection](https://docs.github.com/en/copilot/concepts/models/auto-model-selection)

---

## 3. Practical model-selection matrix

The following table is a starting framework, not a guarantee. Availability and behaviour vary by client and policy.

| Task | Start with | Escalate when |
|---|---|---|
| Explain a small function | Auto or fast general-purpose model | The code depends on several files or unclear domain rules |
| Write documentation or comments | Auto or fast general-purpose model | The documentation requires architectural or domain analysis |
| Fix syntax, lint, or simple type errors | Auto or fast model | The error is caused by runtime state or cross-file behaviour |
| Generate unit tests | Auto or coding-focused model | Tests require complex mocking, concurrency, or integration setup |
| Implement a normal feature | Auto or coding-focused model | The feature spans many subsystems or requires architectural decisions |
| Refactor related files | Coding-focused model | Behaviour is unclear or regressions appear across modules |
| Diagnose a failing test | Auto or coding-focused model | The failure is intermittent, environmental, or concurrency-related |
| Diagnose a production issue | Advanced reasoning model may be justified | Begin with logs, traces, reproduction steps, and focused files |
| Plan a migration | Auto for initial plan; advanced model for difficult trade-offs | Dependencies, compatibility, or rollout risks are complex |
| Perform agentic multi-file work | Auto or agentic coding model | The agent fails repeatedly or cannot reason about the architecture |
| Review architecture or security-sensitive design | Advanced reasoning model with human review | Never rely on model output alone for approval |
| Analyse screenshot or diagram | A model supporting visual input | The model cannot access or interpret the attachment in that client |

---

## 4. A simple decision process

Use this sequence before selecting an expensive model:

```text
1. Is the task small, local, and well-defined?
   └─ Yes → Use Auto or a fast general-purpose model.

2. Is the main requirement implementation, testing, or refactoring?
   └─ Yes → Use Auto or a coding-focused model.

3. Does the task require multiple autonomous steps or tool use?
   └─ Yes → Use Agent mode with Auto or an agentic coding model.

4. Does the task require deep reasoning across files, services, or architecture?
   └─ Yes → Consider an advanced reasoning model.

5. Is the first result inadequate?
   └─ Improve the prompt and context before changing the model.

6. Is the task still unresolved after focused retries?
   └─ Escalate to a stronger model and explain exactly what failed.
```

---

## 5. Improve context before escalating the model

A stronger model cannot compensate for missing or confusing information.

Before switching models, check whether Copilot has:

- The exact error message.
- Expected and actual behaviour.
- The smallest reproducible code sample.
- Relevant types and interfaces.
- Framework and library versions.
- The related test file.
- Constraints such as security, performance, accessibility, or backwards compatibility.
- A clear definition of done.

### Weak prompt

```text
Fix this app.
```

### Better prompt

```text
The React Native login screen remains in a loading state after a 401 response.

Expected behaviour:
- Clear the stored token.
- Stop the loading indicator.
- Navigate to the sign-in screen.

Review only LoginScreen.tsx, authClient.ts, and authStore.ts.
First explain the likely cause. Do not edit files until I approve the plan.
```

The second prompt may allow a lower-cost model to succeed because the task, scope, and expected behaviour are explicit.

---

## 6. Control the amount of context

Copilot interactions consume input, output, and cached tokens. The selected model and number of tokens determine AI-credit consumption.

More context can help, but unnecessary context can:

- Increase AI-credit usage.
- Add irrelevant information.
- Distract the model from the real problem.
- Increase latency.
- Produce broader and riskier edits.

Use the smallest context that contains the necessary evidence.

### Prefer

- The selected function.
- The error and relevant stack trace.
- A few related files.
- A targeted code search result.
- A concise architecture summary.

### Avoid by default

- Attaching the whole repository for a local bug.
- Keeping unrelated earlier conversations in the same session.
- Adding every log from a long-running process.
- Using a one-million-token context window when normal context is sufficient.

GitHub recommends using the regular context window and normal reasoning level by default. Larger context windows and higher reasoning levels consume more tokens and should be reserved for genuinely complex tasks.

- [Supported models and extended capabilities](https://docs.github.com/en/copilot/reference/ai-models/supported-models)
- [Models and pricing](https://docs.github.com/en/copilot/reference/copilot-billing/models-and-pricing)

---

## 7. Choose the right interaction mode as well as the model

Model selection is only one part of efficient Copilot usage.

### Ask or Chat

Use when you need:

- An explanation.
- A plan.
- A comparison.
- Debugging guidance.
- A review before changing code.

### Inline Chat

Use when:

- The change is local to a selected code block or current file.
- You want the smallest possible scope.

### Edit mode

Use when:

- You know which files should change.
- You want to control the working set.
- You want to accept or reject changes per file.
- You want more control over the number of model requests.

### Agent mode

Use when:

- The task is complex and multi-step.
- Copilot must discover the affected files.
- The task requires running terminal commands or tools.
- Iteration is expected.

Do not use Agent mode merely because it is available. For a one-file change, inline chat or Edit mode is often simpler, safer, and more predictable.

- [Asking Copilot questions and using Copilot Edits](https://docs.github.com/en/copilot/how-tos/chat-with-copilot/chat-in-ide)

---

## 8. Escalation strategy

Use a controlled escalation path instead of immediately selecting the most expensive model.

### Step 1: Start efficiently

Use Auto or a fast model with focused context.

### Step 2: Improve the request

Add missing evidence, narrow the scope, and state the expected outcome.

### Step 3: Use a coding-focused model

Escalate for implementation, test generation, refactoring, or agentic software-development tasks.

### Step 4: Use advanced reasoning selectively

Escalate when the problem requires architecture-level analysis, complex debugging, or multi-step reasoning.

### Step 5: Stop repeated unproductive retries

After two or three unsuccessful attempts:

- Start a fresh session.
- Summarise what has already been tried.
- Reduce or reorganise the context.
- Reproduce the issue manually.
- Ask a human reviewer or domain expert.

Repeatedly sending the same vague prompt to different models is not an efficient workflow.

---

## 9. Examples

### Example 1: Explain a utility function

**Task:** Explain a 20-line date-formatting function.

**Choice:** Auto or a fast general-purpose model.

**Reason:** Small, local, low-risk, and primarily explanatory.

---

### Example 2: Generate tests for a service

**Task:** Generate Jest tests for a service with three dependencies.

**Choice:** Auto or a coding-focused model.

**Provide:** The service, interfaces, existing test conventions, and required edge cases.

**Escalate only if:** Mocking, asynchronous behaviour, or framework-specific setup causes repeated failures.

---

### Example 3: Implement a multi-file feature

**Task:** Add offline retry support across API client, state store, and UI.

**Choice:** Start with Auto or a coding-focused model.

**Workflow:**

1. Ask for an implementation plan.
2. Review affected files.
3. Use Edit mode if the file set is known.
4. Use Agent mode only when discovery, commands, and iteration are required.

---

### Example 4: Diagnose an intermittent memory leak

**Task:** A React Native screen retains subscriptions after repeated navigation.

**Choice:** Advanced reasoning may be justified after collecting evidence.

**Provide:** Reproduction steps, profiler evidence, relevant hooks, navigation lifecycle, subscription creation, and cleanup code.

**Reason:** The task may require tracing lifecycle behaviour across multiple components and native integrations.

---

### Example 5: Correct a typo

**Task:** Correct a label on one screen.

**Choice:** Inline suggestion or inline chat. Do not use a long Agent session.

---

## 10. Cost-awareness without sacrificing quality

Under usage-based billing, Copilot interactions consume tokens, and GitHub converts token cost into AI credits. One AI credit equals USD $0.01.

For Copilot Business and Enterprise, included AI credits are pooled at the billing entity level. A long agent session using a frontier model across many files will generally consume more than a short question using a lightweight model.

However, cost should not be reduced at the expense of correctness. A cheaper model that generates incorrect code, causes repeated retries, or introduces defects may cost more overall.

Optimise for:

```text
Total engineering value
= useful result
- AI-credit cost
- developer review time
- retry time
- defect and security risk
```

Also remember that code completions and next-edit suggestions remain unlimited on paid plans and are not billed as AI credits under the current usage-based model.

- [Usage-based billing for organisations and enterprises](https://docs.github.com/en/copilot/concepts/billing/usage-based-billing-for-organizations-and-enterprises)
- [Models and pricing](https://docs.github.com/en/copilot/reference/copilot-billing/models-and-pricing)

---

## 11. Model names change—use categories in long-lived guidance

Model catalogues change frequently. Models may be added, updated, restricted, or retired.

For durable team guidance, write policies using task categories:

- Fast/general-purpose model
- Coding-focused model
- Agentic coding model
- Advanced reasoning model
- Multimodal model

Then maintain a separate pricing and availability document mapping current model names to those categories.

This repository should keep current prices in a dedicated file such as:

```text
docs/03-model-cost-comparison.md
```

That avoids making the core model-selection guidance obsolete whenever GitHub updates the catalogue.

---

## 12. Developer checklist

Before sending a request, ask:

- What kind of task is this?
- Can Auto handle it?
- Is the task local, multi-file, agentic, or reasoning-heavy?
- Am I using the correct interaction mode?
- Have I provided focused context?
- Is a large context window genuinely necessary?
- Is higher reasoning genuinely necessary?
- Can I use inline suggestions for this small change?
- Have I defined the expected result?
- Should I improve the prompt before escalating the model?
- Have I reviewed and tested the generated code?

---

## 13. Recommended organisation guidance

A practical default policy for developers could be:

1. Use **Auto** for normal Copilot Chat work.
2. Use inline suggestions or inline chat for small local changes.
3. Use a coding-focused model for implementation, testing, and refactoring when manual selection is justified.
4. Use Edit mode when the affected files are known.
5. Use Agent mode only for well-scoped, multi-step work.
6. Use advanced reasoning models for complex debugging or architecture—not routine documentation or syntax fixes.
7. Use regular context and normal reasoning by default.
8. Escalate only after improving the prompt and context.
9. Start a fresh session when the task changes or context becomes noisy.
10. Review, test, and validate every generated change.

This policy should be adapted to your organisation’s approved models, security requirements, regulatory obligations, and user-level budgets.

---

## Official references

The following GitHub sources were reviewed for this module:

- [AI model comparison](https://docs.github.com/en/copilot/reference/ai-models/model-comparison)
- [Supported AI models in GitHub Copilot](https://docs.github.com/en/copilot/reference/ai-models/supported-models)
- [About Copilot Auto model selection](https://docs.github.com/en/copilot/concepts/models/auto-model-selection)
- [Changing the model used by Copilot Chat](https://docs.github.com/en/copilot/how-tos/use-ai-models/change-the-chat-model)
- [Models and pricing for GitHub Copilot](https://docs.github.com/en/copilot/reference/copilot-billing/models-and-pricing)
- [Usage-based billing for organisations and enterprises](https://docs.github.com/en/copilot/concepts/billing/usage-based-billing-for-organizations-and-enterprises)
- [Asking Copilot questions and using Edit/Agent modes](https://docs.github.com/en/copilot/how-tos/chat-with-copilot/chat-in-ide)

> **Maintenance note:** Recheck the supported-models and pricing pages before each training session. GitHub explicitly states that model availability is subject to change.
