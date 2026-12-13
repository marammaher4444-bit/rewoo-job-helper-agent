# Job-Helper agent, ReWOO (LangGraph + Groq)

A notebook that builds a ReWOO (Reasoning WithOut Observation) agent for CV and job-posting questions. A planner writes the whole plan up front as numbered steps, an executor runs the steps one at a time and stores each result under a variable name, and a solver writes the final answer from the plan and the evidence it collected.

Everything lives in `ReWOO_Agent.ipynb`. The model is Groq `openai/gpt-oss-120b`, reached through `langchain_groq.ChatGroq`.

## Architecture

```text
START ──▶ plan ──▶ tool ──router──▶ tool   (while plan steps remain)
                     │
                     └──▶ solve ──▶ END     (when every step has a result)
```

| Node | Function | What it does |
| :--- | :--- | :--- |
| `plan` | `planner_node` | Sends the task to the model with a planner prompt that asks for `Plan: ...` lines and `#E1 = TOOL[input]` variables. The raw answer is parsed with the regular expression `Plan:\s*(.+?)\s*(#E\d+)\s*=\s*(\w+)\[(.+?)\]` into `(plan text, variable, tool, input)` tuples, which are stored in `steps`. |
| `tool` | `executor_node` | Runs the next unexecuted step. Earlier `#E` results are substituted into the step's input, the matching tool is called, and the output is stored in `results` under that step's variable name. One step per visit. |
| `solve` | `solver_node` | Builds a block of every plan step with its evidence and asks the model for the final answer, which is stored in `result`. |

The router sends the graph back to `tool` while any step is still unexecuted and to `solve` once all of them are done.

### State

`ReWOO` is a `TypedDict` with `task`, `plan_string` (the raw plan), `steps` (the parsed steps), `results` (variable to output) and `result` (the final answer).

### Step types

The planner is allowed three tools, and the executor handles exactly those:

| Plan step | Executor behaviour |
| :--- | :--- |
| `LLM[input]` | Calls the model with the input and stores its answer. These are reasoning steps, and the executor does call the model for them. |
| `CV[input]` | Calls `extract_cv_text` on the local path. |
| `JobPost[input]` | Calls `job_posting_tool` on the URL. The tool fetches that page and uses the model to summarise it. |

A step with any other tool name raises `ValueError`.

## Tools

| Tool | What it does |
| :--- | :--- |
| `extract_cv_text(file_path)` | Returns the text of a CV. `.pdf` is read with `pdfplumber`, `.docx` with `python-docx`. For `.doc` it runs `soffice --headless --convert-to docx`, reads the converted file with `python-docx`, then deletes it. Unsupported formats and read errors come back as a message string. |
| `job_posting_tool(job_link)` | Fetches the one URL you pass it with `requests` (browser user agent, 10 second timeout), strips the page to text, keeps the first 8000 characters, and asks the model for a bullet summary of the posting. |

`@traceable` decorates `planner_node` ("Planner Node"), `executor_node` ("Executor Node"), `solver_node` ("Solver Node") and `job_posting_tool` ("Job Posting Tool").

## Files

| File | Contents |
| :--- | :--- |
| `ReWOO_Agent.ipynb` | The agent: planner prompt, tools, nodes, graph, and a streamed sample run. |
| `cv-template.pdf` | A sample CV used by the sample task in the notebook. Replace it with your own or point the task at another path. |
| `README.md` | This file. |

## Requirements

- Python 3.10 or newer with Jupyter
- A Groq API key
- **LibreOffice**, because the `.doc` branch of `extract_cv_text` calls the `soffice` command. Install LibreOffice and make sure `soffice` is on your `PATH`; without it, `.doc` files return the conversion error and only `.pdf` and `.docx` work.
- Optional: a LangSmith API key for tracing.

## Install

The repository has no `requirements.txt`, so install directly:

```bash
pip install langgraph langchain-groq langchain-core langsmith requests beautifulsoup4 python-docx pdfplumber ipython
```

`ipython` provides the `IPython.display` helpers the notebook uses; `typing_extensions` comes with pydantic.

## Configure

The notebook does not set any environment variables, so set both keys in your shell before you start Jupyter.

**Groq:**

```bash
export GROQ_API_KEY="your_groq_api_key"
```

**LangSmith tracing.** The `@traceable` decorators are in the notebook but the LangSmith variables are not, so nothing is sent until you set them:

```bash
export LANGSMITH_TRACING="true"
export LANGSMITH_API_KEY="your_langsmith_api_key"
export LANGSMITH_ENDPOINT="https://api.smith.langchain.com"
export LANGSMITH_PROJECT="Job-Helper-Agent"
```

`LANGSMITH_PROJECT` sets the project name the runs are filed under; set it to whatever name you want in your workspace. To run without tracing, leave `LANGSMITH_TRACING` unset or set it to `"false"`.

**CV.** The sample task reads `cv-template.pdf` from the notebook's folder. Keep that file or change the path in the task string.

## Run

```bash
jupyter notebook ReWOO_Agent.ipynb
```

Run the cells in order. The first cell prints a plan for a sample task without running the graph, which shows the format the planner produces. The graph cell renders the compiled graph as a Mermaid image, and the last cell streams the graph over the sample request, printing each node's output and then the final answer.

## Behaviour and limits

- **One URL per call.** `job_posting_tool` fetches exactly the link it is given. It does not search job boards, so pass the URL of a single posting. The sample task uses `https://www.python.org/jobs/`, a listing page, and the tool reads that page as it stands.
- **No checkpointing.** The graph is compiled without a checkpointer, so state is not persisted between runs.
- **No retry and no error handling.** Model and HTTP calls are not retried. A failed fetch comes back to the plan as an error string; a failed model call raises.
- **The plan must match the format.** Steps are extracted with a regular expression, so a plan written in a different shape is parsed into fewer steps or none. Every parsed step must also produce a result, because the solver looks each step's evidence up by its variable name.
