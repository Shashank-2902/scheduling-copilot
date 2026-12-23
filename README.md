# scheduling-copilot

Ask what-if questions about a factory schedule in plain English and get answers from a real solver. A new plan is saved only after a person approves it.

![Schedule after a machine breakdown](docs/images/ft06_breakdown_proposal.png)

*A new plan after machine 2 breaks down. The total time goes from 55 to 61.*

## How it works

```mermaid
flowchart LR
    Q[Question] --> L[Language model<br/>picks a tool]
    L --> T{Tool}
    T -->|solve| S[Find the best plan]
    T -->|compare| C[Compare with<br/>simple rules]
    T -->|disrupt| D[Plan again after<br/>a breakdown]
    S --> A[Answer with<br/>the solver's numbers]
    C --> A
    D --> A
    D --> H{Person approves?}
    H -->|yes| P[(Plan saved)]
    H -->|no| R[(Only logged)]
```

1. The **language model** reads the question and picks one of three tools. It never builds or changes a schedule itself.
2. The **solver** calculates the plan, and the language model explains the numbers.
3. After a breakdown, work that has already started stays in place and the rest is planned again.
4. A new plan waits until a **person** approves or rejects it. Every decision is logged.

## Tools

| Tool | Used for |
| --- | --- |
| Python 3.11 | All code |
| OR-Tools CP-SAT | Calculates the schedules |
| LangGraph | Runs the steps and waits for the approval |
| Groq, or Ollama as fallback | Language model that picks the tool and explains the numbers |
| FastAPI | API with a test page in the browser |
| PostgreSQL | Stores waiting plans, approved plans and the log |
| Docker Compose | Starts the API and the database |
| pytest + GitHub Actions | 117 tests on every push |

## Run it

You need Docker Desktop.

```bash
cp .env.example .env
docker compose up -d --build
```

Open http://localhost:8000/docs and try `POST /solve` or `POST /compare`. They need no language model.

To ask questions with `POST /ask`, put a free Groq key in `.env`. To try it without a key, set `LLM_BACKEND=regex` instead: a simple parser then answers regularly written questions. After changing `.env`, run `docker compose up -d` again.

Example questions, the approval steps and running the tests: see [docs/details.md](docs/details.md).

## Results

**The solver against two simple rules** (total time of the plan, lower is better):

| Problem | Best known | First in, first out | Shortest job first | This solver |
| --- | --- | --- | --- | --- |
| ft06 | 55 | 65 | 94 | **55** |
| la01 | 666 | 772 | 1185 | **666** |
| ft10 | 930 | 1184 | 1429 | **930** |

**Understanding the question** (30 test questions): the language model got 28 right and a simple text parser got 23. With only 30 questions, this difference could be chance.

Both mistakes of the language model were on unclear questions where it should have asked back. For example, it read "2 hours" as 2 time units.

## Folders

```text
scheduler/   solver, simple rules, breakdown logic, Gantt chart
agent/       language model, the three tools, approval step
api/         API endpoints
evals/       the 30 test questions and their results
data/        the public scheduling problems
db/          database tables
tests/       automated tests
```

## Limits

- The problems are public benchmark data, not data from a real factory.
- The 30 test questions were written with an AI assistant. The correct answers come from the solver.
- After a breakdown, the solver only looks for the shortest total time. It does not try to move as few jobs as possible.
- If two plans are made from the same starting plan, both can be approved. The second ignores the first.
- The API has no login, so use it only on your own computer.

The design choices, all results and all limits are explained in [docs/details.md](docs/details.md).

## Data and licence

Data: OR-Library (J. E. Beasley), MIT licence, see [data/README.md](data/README.md). Code: MIT, see [LICENSE](LICENSE).
