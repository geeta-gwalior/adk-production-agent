summary: Build production-ready AI agents with Google ADK — architecture patterns, tools, evaluation, and monitoring, explained in simple language
id: production-ready-ai-agents-google-adk
categories: ai,agents
environments: Web
status: Published
authors: Geeta Kakrani
Feedback Link: https://www.linkedin.com/in/geetakakrani/

# Building Production-Ready AI Agents with Google ADK
### Geeta Kakrani — Google Developer Expert (GDE), AI/ML

*A simple, step-by-step codelab on how to design, build, test, and safely run AI agents — using patterns real companies use, explained in plain language.*

---

## Introduction: What is Agentic AI?

Duration: 0:05

**Presented by Geeta Kakrani — Google Developer Expert (GDE), AI/ML**

Before we build anything, let's define the term properly.

**Agentic AI** is an AI system that doesn't just answer a question in one shot — it can **decide what to do next on its own**, take actions using tools (like searching the web, calling an API, or running code), look at the result, and decide again — repeating this cycle until it has actually achieved the goal it was given.

The key difference from a regular chatbot:

| A regular chatbot | An agentic AI system |
|---|---|
| Answers from what it already knows | Can look things up, take actions, and check its own results |
| One question → one answer | Can take several steps on its own to reach a goal |
| Can't use outside tools | Can call tools, APIs, and even other agents |
| Doesn't know if it got something wrong | Can observe the outcome and try again |

This "notice → decide → act → check" cycle is often called the **perceive–reason–act loop**, and it's the foundation of every agent you'll build in this codelab.

<img src="img/agentic-ai-flow-diagram.svg" alt="Diagram showing the Agentic AI perceive, reason, act loop: User asks the Agent, the Agent reasons and picks a Tool, the Tool talks to the real world, the result loops back to the Agent, and the Agent gives a final answer to the User.">

By the end of this codelab, you'll have built exactly this loop yourself — first with one agent, then with two agents working as a team.

---

## What You'll Build

Duration: 0:02

A small team of AI agents that work together: one agent researches a topic, another writes a summary. Along the way you'll learn:

- How an AI agent is structured (in simple terms)
- How to give an agent "hands" (tools) to actually do things
- How to make **two agents work together**, and whether that needs a new folder or not
- How to test an agent before trusting it
- How to keep an eye on it once it's live — explained with everyday examples
- The common mistakes that make agents fail once real users touch them

**Time required:** 45–60 minutes
**Level:** Comfortable with basic Python (loops, functions). No AI/ML background needed.

---

## What You'll Need

Duration: 0:02

| Requirement | Notes |
|---|---|
| Python 3.10+ | Check with `python --version` |
| A free Gemini API key | Get one from [Google AI Studio](https://aistudio.google.com/apikey) — free, no credit card |
| Any code editor | VS Code is fine |
| 30 quiet minutes | Read each step once before running it |

---

## Step 1: What "Production-Ready" Actually Means

Duration: 0:03

Think of an AI agent like a **new employee**.

- A demo agent is like someone who did well in one interview.
- A production-ready agent is like someone who has actually worked the job for 3 months — they know what to do when a customer is angry, when the system is down, when they don't know the answer, and they don't disappear without telling anyone.

That's the whole idea of this session. We'll build a simple agent, then walk through everything that turns it from "worked once" into "works every day, reliably."

---

## Step 2: Set Up Your Computer

Duration: 0:05

Open your terminal and run:

```bash
mkdir adk-production-agent
cd adk-production-agent
python -m venv venv

# Turn on the virtual environment
source venv/bin/activate      # Mac/Linux
venv\Scripts\activate         # Windows

pip install google-adk
```

Create a file called `.env` in this folder and paste your API key into it:

```bash
GOOGLE_API_KEY=your_gemini_api_key_here
GOOGLE_GENAI_USE_VERTEXAI=FALSE
```

<aside class="positive">
<strong>Simple analogy:</strong> the <code>.env</code> file is like keeping your house key in a locked drawer instead of taping it to your front door. Never type your API key directly into your code — always keep it in this separate file.
</aside>

---

## Step 3: Build Your First Agent

Duration: 0:08

ADK expects a specific folder shape. Create it like this:

```
adk-production-agent/
└── research_agent/
    ├── __init__.py
    ├── agent.py
    └── .env
```

`__init__.py` — just one line, this tells ADK "look inside this folder":
```python
from . import agent
```

`agent.py` — your actual agent:

```python
from google.adk.agents.llm_agent import Agent

def get_word_count(text: str) -> dict:
    """Counts how many words are in a piece of text."""
    return {"status": "success", "word_count": len(text.split())}

root_agent = Agent(
    model="gemini-flash-latest",
    name="research_agent",
    description="Helps users research topics and summarize findings.",
    instruction=(
        "You are a research assistant. Whenever you summarize something, "
        "always tell the user the word count of your summary, using the "
        "'get_word_count' tool, before finishing your answer."
    ),
    tools=[get_word_count],
)
```

Now run it and chat with it in your browser:

```bash
adk web
```

<aside class="positive">
<strong>Simple analogy:</strong> think of <code>Agent(...)</code> like writing a job description. <code>model</code> is who you're hiring (which brain). <code>instruction</code> is the job description you hand them on day one. <code>tools</code> are the equipment you give them — like giving a plumber a wrench, not just telling them to "fix the pipe."
</aside>

<aside class="positive">
<strong>✅ Checkpoint:</strong> Ask it <em>"Summarize what an AI agent is in two sentences."</em> It should use the word-count tool before replying.
</aside>

---

## Step 4: Give Your Agent a Way to Check Real Information

Duration: 0:04

Right now, your agent can only guess from what it already knows — which means it can confidently say wrong things. This is called **hallucination**.

<aside class="negative">
<strong>⚠️ Warning:</strong> an agent with no way to check real information will still sound confident even when it's wrong. Confidence is not the same as accuracy — never skip this step for anything client-facing.
</aside>

```python
from google.adk.agents.llm_agent import Agent
from google.adk.tools import google_search

root_agent = Agent(
    model="gemini-flash-latest",
    name="research_agent",
    description="Researches topics using live web search and summarizes findings.",
    instruction=(
        "Use the 'google_search' tool to find current, accurate information "
        "before answering. Never state something as fact unless you searched for it."
    ),
    tools=[google_search],
)
```

<aside class="positive">
<strong>Simple analogy:</strong> this is the difference between an employee who answers a customer question from memory (risky) versus one who quickly checks the company database first (reliable). Giving your agent a search tool is like giving that employee access to the database.
</aside>

---

## Step 5: Multiple Agents Working Together — Do You Need a New Folder?

Duration: 0:08

<aside class="positive">
<strong>Direct answer: No new folder needed.</strong> You can write both agents in the <em>same</em> <code>agent.py</code> file. A separate folder is only needed for the <strong>one agent</strong> that ADK runs when you type <code>adk web</code> or <code>adk run</code> — that's your <code>root_agent</code>. Any other agents it works with (called "sub-agents") are just written as normal Python objects in the same file, and handed to the root agent as a list.
</aside>

Update your `agent.py` like this:

```python
from google.adk.agents.llm_agent import Agent
from google.adk.tools import google_search

# Agent 1 — finds information
researcher = Agent(
    model="gemini-flash-latest",
    name="researcher",
    description="Finds and verifies facts using web search.",
    instruction="Research the user's topic using google_search. Return raw findings with sources.",
    tools=[google_search],
)

# Agent 2 — turns findings into a clean summary
writer = Agent(
    model="gemini-flash-latest",
    name="writer",
    description="Turns research findings into a clear, short summary.",
    instruction="Take research findings and write a crisp 3-sentence summary for a general audience.",
)

# The main agent — the one ADK actually runs
root_agent = Agent(
    model="gemini-flash-latest",
    name="coordinator",
    description="Coordinates research and writing to answer user questions.",
    instruction=(
        "For any question, first send it to 'researcher' to gather facts, "
        "then send those facts to 'writer' to produce the final summary."
    ),
    sub_agents=[researcher, writer],
)
```

<aside class="positive">
<strong>Simple analogy:</strong> think of <code>root_agent</code> as a <strong>manager</strong>. The manager doesn't do the research or the writing personally — they just know who on the team to hand each task to. <code>researcher</code> and <code>writer</code> are two employees sitting at desks in the same office (same file). You'd only give an employee their <em>own separate office</em> (a separate folder) if you wanted to deploy them independently, as their own standalone service — most teams don't need that starting out.
</aside>

Run `adk web` again and watch the trace — you'll literally see the manager hand off work to each employee, one after another.

---

## Step 6: Test Your Agent Before You Trust It

Duration: 0:06

This is the step almost everyone skips — and the one that separates a hobby project from something you can hand to a client.

Create `evalset.json`:

```json
{
  "eval_cases": [
    {
      "eval_id": "basic_research_query",
      "conversation": [
        {
          "user_content": "What is Google ADK used for?",
          "final_response_criteria": {
            "must_mention": ["agent", "framework"],
            "must_not_hallucinate": true
          }
        }
      ]
    }
  ]
}
```

Run the test:

```bash
adk eval research_agent evalset.json
```

<aside class="positive">
<strong>Simple analogy:</strong> this is exactly like a driving test before someone gets a license. You don't just trust that a new driver "seems fine" — you check specific, repeatable things every time. Every time you change your agent's instructions, run this test again, the same way a driving instructor re-checks the same skills, not just a new one.
</aside>

---

## Step 7: Keep an Eye on It Once It's Live

Duration: 0:04

Once real users are talking to your agent, you can't watch every conversation yourself. You need dashboards — the same way a shop owner checks CCTV instead of standing at the door all day.

```bash
pip install "google-adk[otel-gcp]"
```

Watch these four things, in plain terms:

| What to watch | Real-life version |
|---|---|
| **Tool call failures** | Like a cashier's card machine failing silently — customer walks away confused, and you never find out unless you check |
| **Response time** | Like a waiter taking 20 minutes to bring water — technically "working," but users leave |
| **Cost per conversation** | Like leaving the shop's lights on all night — nothing looks broken, but the bill quietly grows |
| **How often it gives up or escalates** | Like a support agent saying "let me transfer you" too often — a sign something upstream needs fixing |

---

## Step 8: Put It Online

Duration: 0:05

The fastest way to make it a real, working service instead of just something on your laptop:

```bash
gcloud run deploy research-agent-service \
  --source . \
  --region us-central1 \
  --allow-unauthenticated
```

<aside class="positive">
For something that needs to handle many users at once with Google managing the scaling for you, use <strong>Vertex AI Agent Engine</strong> instead — think of Cloud Run as renting a small shop, and Agent Engine as renting space in a mall where the mall handles security, power, and crowd control for you.
</aside>

---

## Step 9: Common Mistakes That Break Agents in Real Use

Duration: 0:04

This is the most valuable part for your audience — save it for last.

<aside class="negative">
Every mistake below has caused a real agent to fail once it left the demo stage. Treat this as a pre-launch checklist, not just a list of warnings.
</aside>

1. **No time limit on tool calls** — like a phone call on hold with no time limit; one slow step freezes the whole conversation.
2. **One agent doing too many jobs** — like asking one employee to be the receptionist, accountant, and technician at once. Split into separate agents, like in Step 5.
3. **Skipping tests (Step 6)** — like changing a recipe at a restaurant without ever tasting it before serving customers.
4. **Blaming the AI model for wrong answers** — usually it's not a smarter brain that's needed, it's better tools to check facts with (Step 4).
5. **No limit on how many times the agent can retry itself** — like a printer stuck in a paper-jam retry loop, quietly wasting paper (or here, money) until someone notices.
6. **Storing passwords/API keys directly in code** — like writing your house alarm code on a sticky note on the front door.
7. **No human check for risky actions** — if your agent can send money, delete data, or send an email on someone's behalf, always add a "please confirm" step, the same way a bank calls to confirm a large transaction instead of just processing it.

---

## Wrap-Up: What to Try Next

Duration: 0:02

- Give your `researcher` agent a second tool and see how the `coordinator` decides which one to use.
- Write two more test cases in `evalset.json` for a question your agent currently struggles with.
- Try Step 7's monitoring setup and look at what a full conversation trace looks like.

---

## Resources

Duration: 0:01

- ADK documentation: https://google.github.io/adk-docs/
- Google AI Studio (get your API key): https://aistudio.google.com/apikey
- Vertex AI Agent Engine: https://docs.cloud.google.com/agent-builder/agent-development-kit/overview

<button>[Download the ADK source on GitHub](https://github.com/google/adk-python)</button>

<aside class="positive">
Have a question, or want feedback on an agent you're building? Connect with Geeta on LinkedIn — link in the Feedback section of this codelab.
</aside>

---

## Connect with Geeta

Duration: 0:01

<div style="display:flex; align-items:center; gap:24px; flex-wrap:wrap;">
<img src="img/geeta-avatar.png" alt="Geeta Kakrani" width="120" style="border-radius:50%;">
<div>

### Geeta Kakrani
**Google Developer Expert (GDE), AI/ML**
AI Consultant | Founder, Kanishka IT

</div>
</div>

Thanks for building this with me today! If you have questions, want feedback on an agent you're building, or want to talk about AI consulting for your team — let's connect.

<img src="img/geeta-linkedin-qr.png" alt="QR code linking to Geeta Kakrani's LinkedIn profile" width="180">

**Scan to connect on LinkedIn**, or visit: https://www.linkedin.com/in/geetakakrani/

<aside class="positive">
Found this codelab useful? A follow, a share, or a comment on the LinkedIn post for this session means a lot — it's how sessions like this reach more people who'd find it useful too.
</aside>

---


*Geeta Kakrani | Google Developer Expert (GDE), AI/ML*