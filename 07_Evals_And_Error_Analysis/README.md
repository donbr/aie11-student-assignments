<p align="center" draggable="false"><img src="https://github.com/AI-Maker-Space/LLM-Dev-101/assets/37101144/d1343317-fa2f-41e1-8af1-1dbb18399719"
     width="200px"
     height="auto"/>
</p>

## <h1 align="center" id="heading">Session 7: Evals & Error Analysis</h1>

Find the Session 7 recording, slides, and feedback form in the syllabus on [AIE11 Maven](https://maven.com/aimakerspace/ai-eng-bootcamp/11/home).

### Outline:

In Sessions 3-6 you **built** the Pocket Wellness Coach; every session ended with *"it seems to work."* This session is the sentence a stakeholder asks next - **"how do you know, and how sure are you?"** We point an eval *at* the coach and turn a vibe into a number a reviewer can act on, the **framework-first** way: adopting [DeepEval](https://deepeval.com) end to end - its `EvaluationDataset`, its `evaluate()` runner, its shipped metrics, and its `Synthesizer`. Less custom code, a number in an afternoon, and one honest question in your pocket the whole way: **what did the framework decide for me?** Nine tasks across two rooms - **measure it**, then **believe it** - ending on the slice that un-averages the score. Same wellness use case and cloud models as Sessions 4-6 (`gpt-5.6-sol` + `text-embedding-3-small`), with a cheaper `gpt-5-mini` as the GEval judge.

🤜 BREAKOUT ROOM #1 - Measure it:
- **⭐ The golden set** - our ground truth, the one part no framework writes for you
- Task 1: The framework first - `evaluate()` in one call *(plus a 🔍 aside: what `evaluate()` is, in ~15 lines)*
- Task 2: Deterministic baselines - `ExactMatch` & `PatternMatch`
- Task 3: The golden set as an `EvaluationDataset`
- Task 4: Grow the dataset - the `Synthesizer`
- Task 5: Change the coach, read the cheap delta

🤜 BREAKOUT ROOM #2 - Believe it:
- Task 6: RAG metrics
- Task 7: Agent trajectory metrics
- Task 8: Multi-turn - the `ConversationalTestCase`
- Task 9: Error analysis - slice the scores, read the traces

> The notebook introduces checking a judge against human scores, estimating a confidence interval, and using evaluation as a CI gate.

### Steps to Run:

1. Install `uv` - see the [Initial Setup guide](../00_Docs/Prerequisites/Initial_Setup/README.md).
2. Run `uv sync` (installs the Session 4-6 agent stack **plus** `deepeval` and `numpy`).
3. Copy `.env.example` to `.env` and add your OpenAI key (see [API Keys & `.env`](#api-keys--env)).
4. Open the [Session 7 notebook](Evals_and_Error_Analysis.ipynb) and select `.venv` as your kernel. Run it from top to bottom.

> 💡 Same cloud models as Sessions 4-6 (`gpt-5.6-sol` + `text-embedding-3-small`); the GEval judge runs on the cheaper `gpt-5-mini`. DeepEval's judge and the RAG/agent metrics are **cloud model calls**, so a full run takes a while and uses API credit.

## API Keys & `.env`

This folder reads your OpenAI key from a **`.env` in this folder** - each project keeps its own, so keys stay scoped per project.

```bash
cp .env.example .env
# then edit .env and set OPENAI_API_KEY=sk-...
```

The notebook calls `load_dotenv()` and reads it automatically (prompting once if no `.env` exists). `.env` is gitignored, so your key is never committed - only `.env.example` is tracked.

### Starting Claude Code or Codex in this folder

```bash
cd 07_Evals_And_Error_Analysis
claude      # or: codex
```

The `OPENAI_API_KEY` in `.env` is for the **application code** (the coach, the judge, the metrics), not the agent itself.

# Build 🏗️

Work through the notebook and answer Questions #1–2. You'll follow one loop end to end - adopt `evaluate()` for a first number, grow a golden set with DeepEval's `Synthesizer`, iterate the coach on cheap deterministic signal, escalate to RAG, agent and multi-turn metrics, write two wellness-specific `GEval` judges, and slice the traces to find the failure the average hides.

# Ship 🚢 & Share 🚀 - Technical Challenge

The [Week 4 Technical Challenge](../00_Technical_Challenges/Week%204/README.md) applies Sessions 7 and 8 to the Pocket Wellness Coach. Follow its Evaluate, Improve, and Share checklists. You'll compare retrievers on a reviewed evaluation set, run a judged metric for the selected retriever, and document one measured improvement.
