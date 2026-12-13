# Week 5 · AIE11 Certification Challenge

**NOTE:** an early draft

*A peer-support guide for choosing, building, evaluating, and explaining your AI product*

**Start here.** Pick one person you can talk to. Ask them to walk you through the last time they did a frustrating task. Write down what they started with, where they got stuck, and what they needed at the end. Save one real question from that conversation, with any sensitive details removed. You now have the beginnings of a product and your first test case.

> **What AIE11 confirms**
>
> The [course syllabus](https://docs.google.com/document/d/1onNOmjOdn7NlWGhzbdU82X7vbd4XdXUoE22i5ymHgcc/edit?tab=t.0) says certification requires completing all weekly technical challenges and passing the final challenge. Week 5 asks you to complete *Getting to Concreteness*, identify a user and their current workflow, define measurable success and constraints, and scope the smallest useful end-to-end product.
>
> **How to use this guide**
>
> The seven tasks and suggested evidence below adapt a previous cohort's challenge. Follow the official AIE11 brief and rubric for grading and submission rules. Check the deadline, submission channel, required features, hosting, access permissions, and video format with course staff before committing to a stack or recording your demo.

[Reuse earlier work](#reuse-earlier-work) · [Scope your project](#getting-to-concreteness) · [Work through seven tasks](#seven-tasks) · [Plan your build](#plan-your-build) · [Prepare your demo](#prepare-your-demo) · [Final checklist](#final-checklist)

## Reuse earlier work

Open your four completed decision logs. Pick one decision you would make again and one you would revisit for a different user or corpus. The reasons behind those choices are useful even if you start a fresh repo.

| Revisit | What you can bring forward | Ask yourself |
| --- | --- | --- |
| [Week 1 · Retrieval](../Week%201/README.md) · [Decisions](../Week%201/DECISIONS.md) | Chunking, embeddings, a simple baseline, and questions that broke it | What information did a failed search leave out? |
| [Week 2 · Agentic search](../Week%202/README.md) · [Decisions](../Week%202/DECISIONS.md) | Tool selection, a FastAPI response with sources and a trace, and a frontend | When should the agent search, ask for clarification, or stop? |
| [Week 3 · Agent harness](../Week%203/README.md) · [Decisions](../Week%203/DECISIONS.md) | Planning, delegation, and memory across conversations | What should survive a restart? What should stay private? |
| [Week 4 · Evaluation and retrieval](../Week%204/README.md) · [Decisions](../Week%204/DECISIONS.md) | Reviewed test cases, retrieval comparisons, and a measured change | Would the same retriever win on my new data? |

The Pocket Wellness Coach appears throughout as an example. Apply the questions to your own project. Choose features because they help your user or satisfy the current brief. You can leave unrelated features out.

## Getting to Concreteness

Use these prompts alongside the Session 9 exercise. If you're deciding between ideas, favor one where you can reach a user, access representative data with permission, and recognize a good result.

- **User and moment.** Who is doing the work? What triggered their last attempt?
- **Current workflow.** What do they open, search, compare, or copy? Where do they lose time or make mistakes?
- **Smallest useful outcome.** What single result would let them take their next step? What can wait?
- **Success.** How often do they succeed today, or how long does it take? What improvement would matter to them? How will you check?
- **Constraints.** What limits apply to data access, cost, response time, or mistakes? When should a person review the result?

For example, “build a better wellness coach” leaves you guessing what to test. A learner who keeps leaving a plan to look up unfamiliar abbreviations has a smaller, observable problem. Watch how they find a definition today. Could they find and verify it faster inside the plan? That question gives you a way to judge the product.

## Seven tasks

### 1. Define the problem, audience, and scope

Write one sentence describing the difficulty without naming a technology. In a paragraph or two, explain who experiences it, what they do today, and why that falls short. Sketch the current workflow, marking the tools, handoffs, and slow or error-prone steps.

**Save** the problem statement, current workflow diagram, and a short list of user questions paired with expected outcomes. Include an ordinary request, an ambiguous one, and one the available data cannot answer.

**Check** — Would your user recognize their day in this description? If every question assumes success, what would a responsible failure look like?

### 2. Propose a solution

Describe your proposed solution in one sentence. Use these three views to explain it to a teammate. The first is the sketch you made in Task 1.

| Diagram | Question it answers | What to show |
| --- | --- | --- |
| Current workflow | How does the person do this today? | Steps, documents, tools, and friction before your app exists |
| Infrastructure | What runs where? | Interface, service, model, storage, tools, evaluation, and connections between them |
| Agent workflow | What happens during one request? | Input, decision points, retrieval or tool calls, fallback, human review where needed, and output |

**Save** the two new diagrams, a short walkthrough of one request, and one sentence per component explaining the choice. Revisit Week 2 for tool routing and Week 3 for memory. If you add memory, describe how a user corrects an outdated preference.

**Check** — Trace a request that fails. Can you point to where the app detects the failure and what the user sees? A diagram of vendor logos alone won't tell you.

### 3. Choose and prepare your data

For each document collection or external API, record its origin, permitted use, freshness, and role. Decide which questions need your corpus and which need current information from a tool. Explain how you handle conflicting or missing sources.

**Save** a source inventory and your initial chunking strategy. Show one representative chunk and explain why its boundaries preserve the context a user needs. For the coach, inspect whether a glossary term stays with its definition.

**Check** — Run a Week 1 search and read the returned text. Could a person answer from that text alone? If the answer spans two chunks, investigate the split before rewriting your prompt.

### 4. Build one complete user journey

Connect a real input to a useful output through the simplest working path. For retrieval-augmented generation (RAG), start with a question, retrieve a passage, and generate an answer whose source the user can inspect. Then connect the interface and any required tools. The Week 2 service and frontend are useful references.

**Save** a runnable baseline, setup instructions, an example request and response, and a way for a reviewer to try it. Record the version you plan to evaluate. If hosting is required, test the deployed app early from a fresh browser session.

**Check** — Can someone else complete the task without your terminal open? Try a missing source or unavailable tool. A successful notebook run can hide a broken connection between the interface and service.

### 5. Establish a baseline

Turn the questions from Task 1 into a reviewed test set. For each case, record the expected behavior and any supporting sources. See the [Week 4 cases](../Week%204/data/eval_cases.jsonl) for a compact example. If you generate questions, review them for realism and verify the expected answers.

Choose measures that help you locate failures. For the coach question “What does DOMS mean?” you might check three different things.

| Layer | What to check |
| --- | --- |
| Retrieval | Did the glossary appear in the top *k* results? Recall@k measures the fraction of known relevant items retrieved in those results. |
| Answer | Did the response explain the term accurately using that source? Inspect an answer alongside the source to check the judge's verdict. |
| Product | Could the learner verify the definition and return to their plan? Compare task completion or time with the original workflow. |

**Save** the test set, repeatable evaluation instructions, baseline results, and a short interpretation of the main failures. [Session 7](../../07_Evals_And_Error_Analysis/README.md) covers error analysis and introduces checking a judge against human scores. DeepEval is one option for repeatable checks.

**Check** — Could a correct passage still lead to a poor answer? Read a failure trace before choosing a fix. Label any product outcome you haven't tested with users as an open question.

### 6. Improve and compare

Choose a failure you can reproduce. Write down why a change should help before running it. For example, if dense retrieval misses exact abbreviations, compare it with keyword or hybrid retrieval. [Session 8](../../08_Improving_Retrieval_Pipelines_GraphRAG/README.md) also covers reranking.

Then try a separate change elsewhere in the application, such as how the agent handles missing evidence. Change one thing per comparison. Keep the test cases, scoring rules, and unrelated settings fixed. Record which version each experiment builds on.

| Version | Change and hypothesis | Cases and metric | Result | Cost or latency | Regression or remaining failure |
| --- | --- | --- | --- | --- | --- |
| Baseline | | | | | |
| Retrieval experiment | | | | | |
| Second experiment | | | | | |

**Save** the comparison table, one before-and-after response to the same question, and your decision. Use the weekly log prompts *What changed? Why? What would change my mind?*

**Check** — Did the change help the cases you targeted? Did anything get worse? If the baseline wins, keep the result, explain the tradeoff, and describe what you would test next. Avoid claiming improvement from one handpicked example.

### 7. Reflect and choose the next step

Return to the success criterion from Session 9. Explain what the evidence supports, what remains uncertain, and which parts you would keep, change, or remove for a future demo.

**Save** a short reflection tying the next experiment to a specific failure or user observation.

**Check** — If you had one more afternoon, what would you test, and what result would make you change direction? A prioritized question is more useful than a list of extra features.

## Plan your build

| Milestone | Move on when you can… |
| --- | --- |
| Scope | Describe one user, one task, and how you'll recognize success. |
| Baseline | Run one request end to end and reproduce a failure. |
| Evaluation | Rerun a small set of cases and explain a score by inspecting a trace. |
| Improvement | Compare versions fairly and justify the one you kept. |
| Handoff | Watch someone else follow your instructions and try the product. |

If time gets tight, trim optional features first. Protect time for evaluation, a clean run, and the demo.

## Prepare your demo

1. **Introduce the user.** Show the step that causes trouble today and define success.
2. **Run a real request.** Let the viewer see the input, the result, and how the user can verify it.
3. **Explain one decision.** Follow the request through the workflow diagram. Show a source or tool call that mattered.
4. **Show the evidence.** Compare the baseline with your chosen version. Explain one failure that remains and what you would do next.

Rehearse with sample data. Hide keys, private traces, and personal information. Open the recording and project links with the same access a reviewer will have.

### If you get stuck

| Symptom | First check |
| --- | --- |
| The answer sounds plausible but is wrong | Read the retrieved passages. If evidence is missing, inspect retrieval. If it's present, inspect how the answer used it. |
| The agent keeps calling tools | Follow one Week 2 trace. Identify what should have ended the loop. |
| Memory works only in the original chat | Repeat the Week 3 restart test and check which state survives. |
| The score rose but users still struggle | Compare the metric with the task you observed in Session 9. Inspect cases where they disagree. |
| A reviewer can't run the app | Try the documented setup in a clean environment and check configuration names, data paths, and permissions. |

When asking a peer for help, share one sanitized input, what you expected, what happened, and the smallest trace or comparison that shows the problem.

## Final checklist

**Historical context.** The earlier cohort used a 100-point rubric and asked for a browser-based agentic retrieval app with memory, an LLM gateway, students' own data, public search, and a public deployment. Its submission included a shared GitHub repository, code, a written response, and a live Loom demo of at most ten minutes. Confirm which details apply to AIE11 before relying on them.

Use this checklist for a peer review. Add any requirements from the current brief.

- [ ] I can explain the user, current workflow, constraints, and measurable goal.
- [ ] My diagrams match the working application, and I can explain each major choice.
- [ ] I documented my data sources, permissions, chunking, and tool behavior.
- [ ] A reviewer can run or access the prototype and try a representative request.
- [ ] My test cases, evaluation instructions, baseline, comparisons, and conclusions are easy to find.
- [ ] I can show a failure, explain my decision, and name the next test.
- [ ] My project README points to the relevant code, written evidence, and demo. I tested access and removed secrets and private data.
- [ ] I checked the AIE11 brief for required artifacts, due date, time zone, and submission channel.
