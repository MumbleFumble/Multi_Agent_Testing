# Solo vs. Collaborative AI Agents: A Performance Comparison

This project investigates whether two AI agents working together outperform a single agent working alone on the same tasks. It runs identical tasks under two conditions - **solo agent** and **two-agent collaboration** - and compares their performance across a set of metrics.

## Overview

Multi-agent systems are often assumed to be more capable than single agents, but that assumption isn't always tested directly. This project builds a small, controlled experiment:

- **Condition A (Solo):** One agent receives a task and must complete it alone, with no help.
- **Condition B (Collaborative):** Two agents receive the same task and must communicate with each other to complete it.

Both conditions are run on the same set of tasks, and results are logged and compared to answer questions like:

- Does collaboration improve accuracy or task success rate?
- Does it cost more time, tokens, or messages than it's worth?
- Does performance depend on the type of task (e.g., tasks requiring divided information vs. tasks that don't)?
- Do two agents ever perform *worse* than one (e.g., due to miscommunication or redundant work)?

## How It Works

### Solo Agent Condition
The single agent receives the full task description and any necessary information, reasons through it, and produces a final answer or action. This acts as the **baseline**.

### Collaborative Agent Condition
Two agents receive the task, but information or sub-goals may be split between them (depending on the task design). They exchange messages in a turn-based loop until:
- They reach a final answer together, or
- A maximum number of turns is hit, or
- A stopping condition (e.g., explicit "done" signal) is triggered

All messages exchanged between the two agents are logged for later analysis.

### Shared Task Suite
Both conditions run on the **same tasks**, so results are directly comparable. Tasks are designed to vary in whether they *require* collaboration (e.g., one agent holds half the clues) versus tasks solvable solo just as easily.

## Metrics Tracked

| Metric | Description |
|---|---|
| Success rate | Did the agent(s) complete the task correctly? |
| Time / turns to completion | How many reasoning steps or turns were needed? |
| Token usage | Total tokens consumed (cost proxy) |
| Message count (collaborative only) | How many messages agents exchanged |
| Solution quality | Where applicable, a graded score rather than pass/fail |
| Failure modes | Notes on *how* a run failed (e.g., miscommunication, one agent dominating, deadlock) |

## Project Structure

```
.
├── agents/
│   ├── agent.py          # Core agent class (shared by solo & collaborative modes)
│   └── prompts/          # System prompts / personas for each agent
├── tasks/
│   ├── task_definitions.py  # Task suite: descriptions, success criteria, split info
│   └── task_1.json, task_2.json, ...
├── runner/
│   ├── solo_runner.py       # Runs a task with a single agent
│   ├── collab_runner.py     # Runs a task with two agents communicating
│   └── logger.py            # Structured logging of transcripts and metrics
├── results/
│   ├── raw/                 # Raw transcripts per run
│   └── summary.csv          # Aggregated metrics across runs
├── analysis/
│   └── compare_results.ipynb # Notebook comparing solo vs collaborative performance
├── config.yaml               # Model choice, max turns, task list, number of trials
├── requirements.txt
└── README.md
```

## Installation

**Prerequisites:**
- Python 3.10+
- API key for your chosen LLM provider (e.g., Anthropic, OpenAI)


Set your API key as an environment variable:

```bash
export ANTHROPIC_API_KEY="your-key-here"
```

## Usage

Run a single task in solo mode:

```bash
python -m runner.solo_runner --task task_1 --trials 5
```

Run the same task in collaborative mode:

```bash
python -m runner.collab_runner --task task_1 --trials 5 --max-turns 10
```

Run the full task suite in both modes and generate a comparison report:

```bash
python run_experiment.py --config config.yaml
```

This produces:
- Per-run transcripts in `results/raw/`
- An aggregated `results/summary.csv`
- A comparison table/chart via `analysis/compare_results.ipynb`

## Configuration

Key settings in `config.yaml`:

```yaml
model: claude-sonnet-4-6
tasks:
  - task_1
  - task_2
trials_per_task: 5       # repeat each run N times (LLM outputs are stochastic)
max_turns: 10            # cap on collaborative back-and-forth
agent_personas:
  agent_a: "prompts/agent_a.txt"
  agent_b: "prompts/agent_b.txt"
```

Adjust `trials_per_task` upward for more statistically reliable comparisons — a single run isn't enough to conclude collaboration helps or hurts.

## Task Design Notes

Tasks are split into two categories to make the comparison meaningful:

- **Divisible tasks** — information or sub-goals are split between agents, so solo mode must work with a disadvantage (or the full task, as a fairness check) while collaborative mode can pool information.
- **Non-divisible tasks** — both agents have access to the same full information, isolating whether *communication itself* (e.g., catching each other's mistakes) adds value, independent of information sharing.

This split matters: without it, any performance difference could just reflect an information handicap rather than genuine collaborative benefit.

## Results & Analysis

Results are stored as structured JSON per run (not just final answers) so transcripts can be reviewed later. The analysis notebook produces:

- Success rate: solo vs. collaborative, by task type
- Cost/efficiency trade-off (token and turn usage)
- Example transcripts illustrating notable failure or success modes

## Roadmap

- [ ] Add a three-agent condition to test whether trends continue or plateau
- [ ] Add a "coordinator" agent variant for comparison against peer-to-peer collaboration
- [ ] Support mixed-model pairings (e.g., two different model families collaborating)
- [ ] Add human evaluation of transcript quality, not just automated scoring


