# AI & Automation Pipeline (mock)

See how a council could keep track of its AI and automation ideas, from "someone had a thought" to "it's live and saving us time".

**Everything here is invented.** The council, requests, people and dollar figures are made up for demonstration.

## Get started

There's nothing to install and you can't break it.

1. [Open the live page](https://ashley-pettit.github.io/ai-automation-pipeline-mock/).
2. Look at **Executive** first. It's the summary of everything.
3. Go to **Opportunities**, open any request and try assigning it to someone.
4. Look at **Benefit register** to see what the finished work has given back.

Your changes only save in your own browser, so nobody else sees them. To start again, use **Import and export > Reset demo data**.

## Ask Claude

Paste one of these into [Claude](https://claude.ai) (or another AI):

- "Read https://github.com/Ashley-Pettit/ai-automation-pipeline-mock and explain this process to a manager in five dot points."
- "Using that process, what questions should we ask before we say yes to an AI idea?"
- "Here's how our team handles requests now. Compare it with that process and tell me what we're missing."

---

# The nerdy bit

Everything below is for people who want to know how it works or change it.

## How the process works

A working mock of a council's AI and automation request pipeline. Every request starts Unassigned. Assigning a BA or coach moves it to business review automatically, where they understand the problem, coach on existing tools including Copilot, book AI champion training where appropriate, or draft a business case for Dev triage. Dev triage sends work to a lightweight Copilot Studio build or to consideration of an enterprise bespoke app.

## The three main screens

- **Executive** is the summary of the whole pipeline.
- **Opportunities** lists requests by stage, with list, board and map views. Open a ticket to assign it, mark a meeting, coaching or AI champion training as booked, draft a business case, or move it to its next stage. **Assigned to me** shows your own tickets, and "Viewing as" switches person.
- **Benefit register** tracks what delivered work has returned.

## Saving

Decisions save in your own browser only, so nobody else sees your changes. Use **Import and export > Reset demo data** to start again.

The page is one self-contained file, `index.html`.

## Versions

- **v1**, at the main link above: the reworked flow, from Unassigned to Business review, Dev triage and build. Tagged `v1`.
- **v2 (polish)**, at https://ashley-pettit.github.io/ai-automation-pipeline-mock/polish/: the original process from Assessment to Triage, In progress and Complete, with the interface tidied. Open a ticket to assign it to someone from the top of the panel. Assigning never changes a stage or a score.

Each version saves its decisions separately in your browser.
