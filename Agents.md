summary: Build a production-ready AI Business Analyst with Google ADK — Gemini models, simple custom Python tools, multi-agent teamwork, evaluation, and monitoring, explained in simple language for workshops
id: production-ready-ai-business-analyst-google-adk
categories: ai,agents
environments: Web
status: Published
authors: Geeta Kakrani
Feedback Link: https://www.linkedin.com/in/geetakakrani/

# Building a Production-Ready AI Business Analyst with Google ADK
### Geeta Kakrani — Google Developer Expert (GDE), AI/ML

*A simple, step-by-step workshop codelab on how to design, build, test, and safely run an AI Business Analyst using Google ADK and Gemini — explained in plain language.*

---

## Introduction: What is Agentic AI?

Duration: 0:05

**Presented by Geeta Kakrani — Google Developer Expert (GDE), AI/ML**

Before we build our AI Business Analyst, let's define the core idea properly.

**Agentic AI** is an AI system that doesn't just answer a question in one shot — it can **decide what to do next on its own**, take actions using tools (like reading sales numbers, calculating profit margins, or searching market trends), look at the result, and decide again — repeating this cycle until it has actually achieved the goal it was given.

The key difference from a regular chatbot:

| A regular chatbot | An agentic AI Business Analyst |
|---|---|
| Answers from what it already knows | Looks up real numbers, runs calculations, and checks market facts |
| One question → one answer | Takes several steps on its own to produce a complete analysis |
| Can't use outside tools | Calls custom Python tools, web search, and even other specialist agents |
| Doesn't know if it got a calculation wrong | Uses exact Python functions and verifies results before replying |

This "notice → decide → act → check" cycle is called the **perceive–reason–act loop**, and it's the foundation of every agent you'll build in this workshop.

<img src="img/agentic-ai-flow-diagram.svg" alt="Diagram showing the Agentic AI perceive, reason, act loop: User asks the Agent, the Agent reasons and picks a Tool, the Tool talks to the real world, the result loops back to the Agent, and the Agent gives a final answer to the User.">

By the end of this codelab, you'll have built exactly this loop yourself — first with a single AI Business Analyst using your own Python tools, then with a multi-agent Business Analyst team.

---

## What You'll Build

Duration: 0:02

A small **AI Business Analyst team** powered by **Gemini** and **Google ADK**: one specialist agent crunches internal company sales and profit margins using simple user-defined Python tools, another researches live market trends, and a lead analyst brings it all together into an executive summary.

Along the way you'll learn:

- How an AI agent is structured in Google ADK (in simple terms)
- How to write **simple user-defined Python tools** (sales lookup & KPI calculators) so your analyst never guesses math
- How to connect live web search so your analyst checks real market trends
- How to make **multiple agents work together** as a team — and whether that needs a new folder or not
- How to test your Business Analyst agent before trusting it
- How to monitor it once it's live — explained with everyday examples
- The common mistakes that break AI agents in real business use

**Time required:** 45–60 minutes
**Level:** Comfortable with basic Python (dictionaries, functions). No AI/ML background needed.

---

## What You'll Need

Duration: 0:02

| Requirement | Notes |
|---|---|
| Python 3.10+ | Check with `python --version` |
| A free Gemini API key | Get one from [Google AI Studio](https://aistudio.google.com/apikey) — free, no credit card |
| Any code editor | VS Code is fine |
| 30–45 focused minutes | Read each step once before running it |

---

## Step 1: What "Production-Ready" Actually Means

Duration: 0:03

Think of an AI Business Analyst like a **new junior analyst** you just hired.

- A **demo agent** is like someone who gave great answers in a 10-minute interview.
- A **production-ready agent** is like an analyst who has worked on your team for 3 months — they never make up revenue numbers, they double-check their math with a calculator, they tell you when data for a quarter is missing instead of guessing, and they don't email the CEO without checking first.

That's the whole idea of this workshop. We'll build a simple AI Business Analyst first, then walk through everything that turns it from "worked once on my laptop" into "works every day, reliably."

---

## Step 2: Set Up Your Computer

Duration: 0:05

Open your terminal and run:

```bash
mkdir adk-business-analyst
cd adk-business-analyst
python -m venv venv

# Turn on the virtual environment
source venv/bin/activate      # Mac/Linux
venv\Scripts\activate         # Windows

pip install google-adk
```

Create a file called `.env` inside your agent folder (we'll create the folder in Step 3) and paste your Gemini API key into it:

```bash
GOOGLE_API_KEY=your_gemini_api_key_here
GOOGLE_GENAI_USE_VERTEXAI=FALSE
```

<aside class="positive">
<strong>Simple analogy:</strong> the <code>.env</code> file is like keeping your office key in a locked drawer instead of taping it to the front door. Never type your API key directly into your Python code — always keep it in this separate file.
</aside>

---

## Step 3: Build Your First AI Business Analyst (with Custom Tools)

Duration: 0:08

ADK expects a simple folder shape. Create it like this:

```
adk-business-analyst/
└── business_analyst/
    ├── __init__.py
    ├── agent.py
    └── .env
```

`__init__.py` — just one line, this tells ADK "look inside this folder":

```python
from . import agent
```

Now open `agent.py`. We will give our Business Analyst **two simple user-defined Python tools**:
1. `get_quarterly_sales` — looks up company revenue and expenses for a given quarter (`Q1`–`Q4`).
2. `calculate_profit_margin` — calculates exact net profit and profit margin percentage so the AI never guesses math.

```python
from google.adk.agents import Agent

# Sample company sales data (in USD)
SALES_DATA = {
    "Q1": {"revenue": 120000, "expenses": 85000, "top_product": "Cloud Starter Plan"},
    "Q2": {"revenue": 150000, "expenses": 95000, "top_product": "Cloud Starter Plan"},
    "Q3": {"revenue": 185000, "expenses": 110000, "top_product": "AI Analytics Add-on"},
    "Q4": {"revenue": 210000, "expenses": 130000, "top_product": "AI Analytics Add-on"},
}


# Custom Tool 1: Fetch quarterly business data
def get_quarterly_sales(quarter: str) -> dict:
    """Returns revenue, expenses, and top product for a given quarter (Q1, Q2, Q3, or Q4)."""
    q = quarter.strip().upper()
    if q not in SALES_DATA:
        return {
            "status": "error",
            "message": f"No data found for '{quarter}'. Available quarters: Q1, Q2, Q3, Q4.",
        }
    return {"status": "success", "quarter": q, **SALES_DATA[q]}


# Custom Tool 2: Calculate exact profit and profit margin
def calculate_profit_margin(revenue: float, expenses: float) -> dict:
    """Calculates net profit and profit margin percentage from revenue and expenses."""
    if revenue <= 0:
        return {"status": "error", "message": "Revenue must be greater than 0."}
    profit = revenue - expenses
    margin_percent = round((profit / revenue) * 100, 2)
    return {
        "status": "success",
        "net_profit": profit,
        "profit_margin_percent": margin_percent,
    }


root_agent = Agent(
    model="gemini-2.5-flash",
    name="business_analyst",
    description="Analyzes company quarterly sales and calculates profit margins.",
    instruction=(
        "You are a helpful AI Business Analyst. "
        "Always use 'get_quarterly_sales' to fetch company numbers and "
        "'calculate_profit_margin' to compute profit and margin percentage. "
        "Never guess or invent numbers. If a quarter is missing, explain clearly."
    ),
    tools=[get_quarterly_sales, calculate_profit_margin],
)
```

Now run it from the `adk-business-analyst/` folder and chat with it in your browser:

```bash
adk web
```

<aside class="positive">
<strong>Simple analogy:</strong> think of <code>Agent(...)</code> like writing a job description. <code>model</code> (Gemini) is the analyst's brain. <code>instruction</code> is the handbook you give them on day one. <code>tools</code> are their spreadsheet and calculator — instead of doing mental math, they use exact tools!
</aside>

<aside class="positive">
<strong>✅ Checkpoint:</strong> Ask your agent: <em>"How did we perform in Q3? What was our profit margin?"</em><br>
In the ADK web UI, click on the event trace — you should see it call <code>get_quarterly_sales("Q3")</code> first, and then <code>calculate_profit_margin(185000, 110000)</code> before answering! Also try asking about <em>"Q5"</em> to see how cleanly it handles missing data.
</aside>

---

## Step 4: Give Your Analyst a Way to Check Real Market Information

Duration: 0:04

Your custom tools handle **internal company data**, but what if a manager asks: *"How does our 40% profit margin compare to current SaaS industry trends?"*

Without live search, an AI model can only guess from older training data — which leads to **hallucination** (confidently stating outdated or wrong facts).

<aside class="negative">
<strong>⚠️ Warning:</strong> an AI Business Analyst with no way to check real market information will still sound confident even when its numbers are outdated or wrong. Confidence is not accuracy — never skip grounding for business decisions.
</aside>

Google ADK comes with a built-in `google_search` tool. Let's see how a market-research agent uses it:

```python
from google.adk.agents import Agent
from google.adk.tools import google_search

root_agent = Agent(
    model="gemini-2.5-flash",
    name="market_researcher",
    description="Researches live industry trends and market benchmarks using Google Search.",
    instruction=(
        "You are a Market Research Analyst. Use 'google_search' to find current, "
        "accurate industry benchmarks and trends before answering. "
        "Never state a market statistic unless you searched for it."
    ),
    tools=[google_search],
)
```

<aside class="positive">
<strong>Simple analogy:</strong> this is the difference between a business analyst who quotes market stats from memory (risky) versus one who quickly checks current industry reports first (reliable). Giving your agent <code>google_search</code> is like giving them live internet research access.
</aside>

---

## Step 5: Multiple Agents Working Together — Do You Need a New Folder?

Duration: 0:08

Now we want the best of both worlds: **internal company numbers** (custom Python tools) AND **live market research** (`google_search`), combined into a clear **Executive Summary**.

<aside class="positive">
<strong>Direct answer: No new folder needed.</strong> You can write all your agents in the <em>same</em> <code>agent.py</code> file. A separate folder is only needed for the <strong>one agent</strong> that ADK runs when you type <code>adk web</code> or <code>adk run</code> — that's your <code>root_agent</code>. Any specialist agents it works with (called "sub-agents") are just normal Python objects in the same file, handed to the root agent as a list.
</aside>

Update your `business_analyst/agent.py` like this:

```python
from google.adk.agents import Agent
from google.adk.tools import google_search

# Sample company sales data (in USD)
SALES_DATA = {
    "Q1": {"revenue": 120000, "expenses": 85000, "top_product": "Cloud Starter Plan"},
    "Q2": {"revenue": 150000, "expenses": 95000, "top_product": "Cloud Starter Plan"},
    "Q3": {"revenue": 185000, "expenses": 110000, "top_product": "AI Analytics Add-on"},
    "Q4": {"revenue": 210000, "expenses": 130000, "top_product": "AI Analytics Add-on"},
}


# Custom Tool 1: Fetch quarterly business data
def get_quarterly_sales(quarter: str) -> dict:
    """Returns revenue, expenses, and top product for a given quarter (Q1, Q2, Q3, or Q4)."""
    q = quarter.strip().upper()
    if q not in SALES_DATA:
        return {
            "status": "error",
            "message": f"No data found for '{quarter}'. Available quarters: Q1, Q2, Q3, Q4.",
        }
    return {"status": "success", "quarter": q, **SALES_DATA[q]}


# Custom Tool 2: Calculate exact profit and profit margin
def calculate_profit_margin(revenue: float, expenses: float) -> dict:
    """Calculates net profit and profit margin percentage from revenue and expenses."""
    if revenue <= 0:
        return {"status": "error", "message": "Revenue must be greater than 0."}
    profit = revenue - expenses
    margin_percent = round((profit / revenue) * 100, 2)
    return {
        "status": "success",
        "net_profit": profit,
        "profit_margin_percent": margin_percent,
    }


# Custom Tool 3: Compare revenue growth between two quarters
def compare_quarters(quarter_1: str, quarter_2: str) -> dict:
    """Compares revenue growth percentage between two quarters (e.g., Q2 and Q3)."""
    q1, q2 = quarter_1.strip().upper(), quarter_2.strip().upper()
    if q1 not in SALES_DATA or q2 not in SALES_DATA:
        return {"status": "error", "message": "Please use valid quarters: Q1, Q2, Q3, or Q4."}
    rev1 = SALES_DATA[q1]["revenue"]
    rev2 = SALES_DATA[q2]["revenue"]
    growth_percent = round(((rev2 - rev1) / rev1) * 100, 2)
    return {
        "status": "success",
        "from_quarter": q1,
        "to_quarter": q2,
        "revenue_change": rev2 - rev1,
        "growth_percent": growth_percent,
    }


# Sub-Agent 1 — Internal Data Analyst (uses custom Python tools)
data_analyst = Agent(
    model="gemini-2.5-flash",
    name="data_analyst",
    description="Fetches internal company sales data, calculates profit margins, and compares quarters.",
    instruction=(
        "You are an internal Data Analyst. Use your tools to look up quarterly sales, "
        "calculate profit margins, and compare growth between quarters. Return exact numbers only."
    ),
    tools=[get_quarterly_sales, calculate_profit_margin, compare_quarters],
)

# Sub-Agent 2 — Market Researcher (uses live Google Search)
market_researcher = Agent(
    model="gemini-2.5-flash",
    name="market_researcher",
    description="Searches the web for live industry benchmarks and market trends.",
    instruction=(
        "You are a Market Researcher. Use 'google_search' to find current industry "
        "trends and benchmarks relevant to the user's business question."
    ),
    tools=[google_search],
)

# Root Agent — Lead Business Analyst (the manager ADK runs)
root_agent = Agent(
    model="gemini-2.5-flash",
    name="business_analyst_lead",
    description="Leads the AI Business Analyst team and produces executive summaries.",
    instruction=(
        "You are a Lead Business Analyst coordinating two specialists: "
        "'data_analyst' (for internal company sales, margins, and quarter comparisons) and "
        "'market_researcher' (for external industry trends and benchmarks). "
        "Delegate internal number questions to 'data_analyst' and market questions to "
        "'market_researcher'. Combine their findings into a crisp Executive Summary "
        "with key metrics and 1–2 actionable recommendations."
    ),
    sub_agents=[data_analyst, market_researcher],
)
```

<aside class="positive">
<strong>Simple analogy:</strong> think of <code>root_agent</code> as a <strong>Lead Business Analyst (manager)</strong>. The manager doesn't pull spreadsheets or browse industry reports personally — they delegate internal numbers to <code>data_analyst</code> and external trends to <code>market_researcher</code>. Both specialists sit in the same office (same file). Splitting them also keeps custom Python tools and <code>google_search</code> cleanly separated!
</aside>

<aside class="positive">
<strong>✅ Checkpoint:</strong> Run <code>adk web</code> again and ask:<br>
<em>"Compare our Q3 and Q4 revenue growth, calculate Q4 profit margin, and check current SaaS profit margin benchmarks. Give me a short executive summary."</em><br>
Watch the trace in the UI — you'll literally see the Lead Analyst hand off work to each specialist!
</aside>

---

## Step 6: Test Your Agent Before You Trust It

Duration: 0:06

This is the step almost everyone skips — and the one that separates a classroom demo from a business analyst a company can actually trust.

Create `evalset.json` in your project root:

```json
{
  "eval_cases": [
    {
      "eval_id": "q3_profit_margin_check",
      "conversation": [
        {
          "user_content": "What was our revenue and profit margin in Q3?",
          "final_response_criteria": {
            "must_mention": ["185000", "40.54"],
            "must_not_hallucinate": true
          }
        }
      ]
    }
  ]
}
```

Run the evaluation:

```bash
adk eval business_analyst evalset.json
```

<aside class="positive">
<strong>Simple analogy:</strong> this is just like an audit before publishing a quarterly report. You don't just hope the analyst "seems accurate" — you check specific, repeatable numbers every time. Whenever you edit your agent's instructions or tools, re-run this test to make sure you didn't break anything.
</aside>

---

## Step 7: Keep an Eye on It Once It's Live

Duration: 0:04

Once real business teams are asking your analyst questions every day, you can't sit behind their shoulder watching every chat. You need dashboards and traces — the same way a store owner checks CCTV instead of standing at the door all day.

```bash
pip install "google-adk[otel-gcp]"
```

Watch these four things, in plain terms:

| What to watch | Real-life version |
|---|---|
| **Tool call failures** | Like a spreadsheet formula returning `#ERROR!` silently — a manager gets a broken answer and loses trust |
| **Response time** | Like waiting 20 minutes for a quick sales figure during a meeting — technically "working," but nobody will use it |
| **Cost per conversation** | Like leaving the office AC on all weekend — nothing looks broken, but the bill quietly grows |
| **How often it gives up or escalates** | Like a junior analyst saying "I don't know, ask finance" too often — a sign that a tool or data source is missing |

---

## Step 8: Put It Online

Duration: 0:05

The fastest way to turn your AI Business Analyst into a real web service instead of just running on your laptop:

```bash
# Note: You need a Google Cloud Project with billing enabled,
# and the Google Cloud CLI (gcloud) installed and authenticated
# (run `gcloud auth login` first).

adk deploy cloud_run
```

<aside class="positive">
For a company-wide analyst that needs to handle hundreds of employees at once with Google managing scaling and security for you, use <strong>Vertex AI Agent Engine</strong> instead — think of Cloud Run as renting a small office, and Agent Engine as renting a floor in a managed business tower where building staff handle security, power, and scaling for you.
</aside>

---

## Step 9: Common Mistakes That Break Agents in Real Use

Duration: 0:04

This is the most valuable checklist to remember when moving from a workshop prototype to a real business tool.

<aside class="negative">
Every mistake below has caused a real AI agent to fail once it left the demo stage. Treat this as a pre-launch checklist, not just a list of warnings.
</aside>

1. **Letting the LLM do math instead of using tools** — LLMs predict text; Python computes exact numbers. Always use custom tools (like `calculate_profit_margin`) for financial KPIs.
2. **One agent doing too many jobs** — asking one agent to query data, search the web, and write executive reports makes instructions messy. Split into focused sub-agents, like in Step 5.
3. **Skipping tests (Step 6)** — like changing a financial spreadsheet formula and sending it to leadership without checking the totals.
4. **No time limit on tool calls** — like a database query that hangs forever; one slow tool freezes the entire conversation.
5. **No limit on retries** — if a tool fails repeatedly, an agent without retry limits will loop and quietly burn API quota.
6. **Hardcoding API keys or company secrets in code** — always keep keys in `.env` or a secret manager, never committed to GitHub.
7. **No human check for risky actions** — if your Business Analyst can email stakeholders, update CRM records, or approve budgets, always add a "please confirm" step before acting.

---

## Wrap-Up: What to Try Next

Duration: 0:02

Try these workshop challenges to level up your AI Business Analyst:

- **Add a 4th custom tool** to `data_analyst` — for example, `get_annual_summary()` that sums revenue and expenses across all four quarters (`Q1`–`Q4`) and returns the full-year profit margin.
- **Add 2 more test cases** in `evalset.json` — one that checks Q2-to-Q3 revenue growth, and one that tests an invalid quarter like `"Q5"`.
- **Add a CSV reader tool** — replace the sample `SALES_DATA` dictionary with a real `.csv` file using Python's built-in `csv` module.

---

## Resources

Duration: 0:01

- ADK documentation: https://google.github.io/adk-docs/
- Google AI Studio (get your free Gemini API key): https://aistudio.google.com/apikey
- Vertex AI Agent Engine: https://docs.cloud.google.com/agent-builder/agent-development-kit/overview

<button>[Download the ADK source on GitHub](https://github.com/google/adk-python)</button>
