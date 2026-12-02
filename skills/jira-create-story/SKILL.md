---
name: jira-create-story
description: Turn a technical subject into a Jira Story. Reads prior tickets, maps every consumer in the code, settles data questions with queries the user runs, agrees the architecture, then creates the Story with its blocking links. Never writes code.
disable-model-invocation: true
---

# Create a Story from a technical subject

Input: `$ARGUMENTS` = the subject, in any form: a sentence, diagrams, the key of a previous increment, an Epic key.

Output: one Story in Jira, under its Epic, with its blocking links, written so that `/jira-plan-story` can split it without asking what the Story means. Creation stops there: no subtask, no code, no branch.

This skill is for Stories a developer writes about a technical change. The architecture is decided with the user: the skill brings the facts and the questions, the user decides.

Settings: read `.ai-toolbox.yaml` at the repo root if it exists, else `~/.config/ai-toolbox/config.yaml` (format: `config.example.yaml` in the ai-toolbox repo). Keys used: `jira.cloudId`, `jira.defaultProject`, `vault.path` (optional). A required key missing → stop and say which one.

Jira: Atlassian MCP, `cloudId` = `jira.cloudId`.

## Steps

1. **Read prior tickets first, before any code or proposal.** Find the Epic (given, or the parent of the ticket the user cites). List every ticket under it, then read the description of each one that touches the same flow, the same service or the same contract, closed ones included. Done when you can list:
   - the **decisions in force** (a closed ticket that says "X stays", "Y is out of scope"), with their key,
   - the **overlapping tickets**: open tickets that change the same thing,
   - the candidate **blockers**: tickets that must land first.

   If `vault.path` is set, check `<vault.path>/Home.md` for prior knowledge on the subject.
2. **Map the code.** Load the domain skills that the repo's `AGENTS.md` names for the areas touched. Delegate wide exploration to an `Explore` subagent that returns `path:line` facts, not file dumps. Done when every interface that changes (endpoint, contract field, shared service, port, event) has its full list of **consumers**: every caller in the repo, plus the external clients the contract serves. A consumer missing from the user's diagram is a finding: say it.
3. **Settle data questions with data.** When a decision depends on what production data looks like (how often a case happens, whether two fields always match), write the query. Test it on a local or non-production database, inside a read-only transaction, and fix it until it runs. Give it to the user to run on production, with how to read each outcome. Never run anything on production yourself. The numbers they return, with their date and scope, go into the Story.
4. **Agree the architecture: blocking.** Load the `asking-the-user` skill. Post, in this order: the findings of steps 1 to 3 (each decision in force it contradicts, each consumer, each number), the proposed design with its deployment order, then the questions. Questions come in batches of at most 4, most structuring first. Every question the user does not settle becomes an **open question** of the Story. No draft before the answers are back.
5. **Draft the Story.** Load the `writing-for-humans` skill and use § STORY FORMAT. Show the summary and the description in full. Then ask what to do with each overlapping ticket (close it, narrow it, link it, leave it) and which tickets block the Story. Wait for the user's OK.
6. **Create.** Call `createJiraIssue` with `projectKey` = the Epic's project (else `jira.defaultProject`), `parent` = the Epic, `contentFormat: "markdown"`, and the project's Story type (read it from `getJiraProjectIssueTypesMetadata`, the name may be localized). Leave assignee, priority, sprint and status to Jira's defaults unless the user asks. Then add each agreed link with the `Blocks` link type: the blocking ticket is the inward issue, the new Story the outward issue. Change another ticket only when the user asked for that change in step 5.
7. **Recap.** The key as a link, the links created, every fact in the Story you did not verify yourself, and the next step: `/jira-plan-story <KEY>`.

## Story format

Everything in **English**, whatever the conversation language.

- **Summary**: under 80 characters, names the change and, for an increment, which one ("... (second increment)").
- **Description**:

```markdown
<2-3 sentences: what changes and why now. Name the ticket whose decisions this one replaces, if any.>

## Done when

* <Observable criterion: a metric that drops, a response that changes, a screen that stays the same.>
* <A behaviour change for users or callers, stated with the number that sizes it, its date and scope.>

## Prerequisites

* <Ticket key: what it must have delivered before this Story starts.>

## Open questions

* <Question: the options, and the recommendation if there is one.>

## Pitfalls

* <A non-obvious consequence found during analysis: a case that behaves differently than today.>
```

Drop a section that would be empty. Keep `path:line` and class names out of the Story, except a contract or endpoint name a reader needs to recognise: the implementation detail belongs in the subtasks `/jira-plan-story` writes.

## Red flags

- A design proposed before step 1: the decisions in force were not read.
- A consumer found after the user agreed the design.
- A query run on production, or a number in the Story without its date and scope.
- A Story created before the user's OK on the draft.
- A subtask created, or a ticket other than the new Story changed without the user asking.
