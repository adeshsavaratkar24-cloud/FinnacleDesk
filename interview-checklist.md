# Your interview checklist

Eight questions an interviewer is likely to ask about a project like this. At the end of each module, fill in the rows that module covers, **from your own build**: the file that does it, what you saw in a done check, and one number from the steps under a reply or from LangSmith. By the end of Module 6, this page is your script.

Page 01 copies this file into your `FinnacleDesk` project; fill it in there. Git saves it with your work, and the starters never overwrite it.

Some answers come from what **you** built, and some from the full FinnacleDesk your facilitator shows. Say which is which: "I built the claims tool; the full version adds an allow-list of tools" is a strong, honest answer.

| # | The question | Modules that give you the answer | What to point to |
|---|---|---|---|
| 1 | Walk me through your architecture. Why this many parts? | 1, 3a, 3b, 6 | The chat page, the server, `handle()`, the agent and its tools; what you would not add, and why |
| 2 | How do you know the AI's answer is right? | 2, 6 | The rule ID quoted from the search; the code that removes a made-up rule ID; your evals |
| 3 | What is the agent not allowed to do, and how is that enforced? | 3a, 3b, 4, 5 | The claims tool with no employee-ID input; the refusal before any AI call; the 4-call limit; the code deciding the claim; the manager's approval |
| 4 | What happens when the model's API fails or limits you? | 1 | Three tries with a growing wait, then an apology; the Wi-Fi done check |
| 5 | What data goes to the model, and should it? | 1, 3a | Made-up data only; keys in `.env`; the asker never taken from the message |
| 6 | Which data structure or algorithm does your system rely on, and why? | 2, 3b, 4, 5 | See the table below |
| 7 | What does one answer cost, and how slow is it? | 1 to 4, 6 | The tokens and seconds under a reply; the cost in LangSmith; why Module 3b needs two or three AI calls; the cost and latency lines in your eval report |
| 8 | What did you build, and how did you work? | All | Your Git tags; the piece you built in each module and what was given; Kiro's notes in `guide-history`; one Kiro recommendation you rejected, and why |

## The data structures and algorithms in your build (question 6)

| Module | Where | What it is | Why it matters |
|---|---|---|---|
| 1 | The retries | A wait that doubles each time (exponential backoff) | Gives a busy service room to recover |
| 2 | The handbook search | Vectors compared by similarity; the best k kept (top-k) | Finds meaning, not matching words |
| 2 | The rule-ID check | A set of the IDs the search returned | Membership is checked in one step, however many rules there are |
| 3b | The agent | A graph: a model step, a tool step, and an edge that checks the limits | The path is fixed and testable; it can't loop forever |
| 3b | The guard | A pattern match on staff IDs, before any AI call | No wording can reach the model with someone else's ID |
| 4 | The rule card | A decision table, read from a file | A limit changes without a code change |
| 4 | The duplicate check | A set of (vendor, date) pairs from the employee's earlier claims | Each duplicate check is one lookup, however many claims there are |
| 5 | The claim's life | A state machine: waiting, then approved or rejected | No claim can skip a step or go back |
| 5 | Exactly once | One conditional update, with a signature (a hash) on the link | The first click wins; a changed link is refused |

## Your notes

For each question, write two or three sentences in your own words, with one real number or file name from your build.

1. The app is split into four separate parts so each file has one clear job- the chat screen (ui/), the server (main.py), the main desk logic (handler.py) and the file that talks to Gemini (gemini_client.py). Keeping the Gemini code in its own file makes it easy to test and lets us handle retries, token counting and LangSmith tracking in one place without affecting the chat screen.(Module 1)

It Follows a modular architecture where different components perform different responsibilities and activities .(Module 3a)

2.

3.The agent is not allowed to decide or change the employee's identity or access another employee's private expense claims.(Module 3a)

The agent is blocked in Python code never by AI prompts from three actions : seeing other employee's claim, looping endlessly, citing fake rules(Module 3b)

4. When the model's API fails or hits a rate limit, the app does not crash right away. Instead, call_gemini() automatically tries again up to 3 times, waiting a bit longer between each try (1 second, then 2 seconds). If all 3 tries fail, it stops retrying and shows a polite message in the chat telling the user it is having trouble connecting without ever showing a scary error screen or exposing your secret API keys(Module 1)

The agent is not allowed to approve or decide expense claims on its own even if a receipt tries to trick it with text like "pre-approved" nor can it access other employees' claims, exceed 4 AI calls per message, or cite unverified handbook rules.(Module 4)

5.yes, the model can receive the employee's own claim information when needed to answer their question. However, it must never receive another employee's private claims.(Module 3a)

6.The System relies on the 2 data structure 1.vector index 2.State Graph(LangGraph) (Module 3b)

The System uses ChromaDB Vector Index, LangGraph StateGraph, Hash Set.(Module 4)

7.A single answer typically uses ~150–300 tokens costing under $0.001 ( $0 on the free tier) and taking 1–3 seconds for one call or 3–8 seconds across a multi-step agent loop.(Module 4)

8.
