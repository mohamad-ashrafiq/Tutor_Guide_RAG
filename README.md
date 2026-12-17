# Tutor Handbook Assistant (n8n RAG agent)

A chat assistant that answers tutors' questions using a medical school's Tutor Handbook as a source of truth. It is built entirely in n8n and runs on three workflows that work together.

The AI agent was built to solve a simple but recurring problem. The Tutor Handbook is long, written by many departments, and revised twice a year. The document is mainly used by tutors, which consist of faculty and university staff, and busy clinicians, doctors, and medical practitioners from hospitals, polyclinics, and other institutions. Most of the time, their questions are already answered somewhere in the Tutor Handbook but often struggle to find the right page quickly. The AI agent assist with finding the relevant section, answers in plain language, and cites the chapter it used.

> Note: The workflow files are included as a JSON file, but credentials, IDs, links and the school's name have been replaced with placeholders or redacted, as a condition of sharing this project publicly. See [Using The Workflow Files](#using-the-workflow-files) section.

## Contents

- [1. What The Agent Does](#1-what-the-agent-does)
- [2. Demo](#2-demo)
- [3. Components of the AI Agent](#3-components-of-the-ai-agent)
  - [a. AI Tutor Handbook (Main Workflow)](#a-ai-tutor-handbook-main-workflow)
  - [b. SharePoint to Data Tables Sync](#b-sharepoint-to-data-tables-sync)
  - [c. Reference Lookup (sub-workflow)](#c-reference-lookup)
- [4. Design Decisions](#4-design-decisions)
- [5. What I would improve next](#5-what-i-would-improve-next)
- [6. Using the workflow files](#6-using-the-workflow-files)
- [7. Tools used](#7-tools-used)

## 1. What The Agent Does

- Answers questions about teaching, assessment and tutor responsibilities using only the approved Tutor Handbook content
- Cites the chapter and excerpt behind each point, so tutors can check the source
- Remembers earlier messages in the same chat session
- Declines questions outside its scope to avoid misuse
- Points tutors to the right department via email when the Tutor Handbook can't help
- Logs every exchange so the team can spot common questions and improve the handbook

## 2. Demo

**<ins>Example 1: Answering from the handbook, with citations</ins>**

![basic chat function](images/chat-function.png)

On the right of the screenshot is the agent's raw output. Every reply ends with two tags, `STATUS` and `CATEGORY`. The workflow reads these tags to decide what happens next, and are removed before the reply reaches the user.

**<ins>Example 2: Escalating to a human upon explicit request or when the agent is unable to answer</ins>**

![human escalation](images/human-escalation-1.png)

The agent replies with an email link. Clicking it opens the user's own email app with the department's address, a subject line and a summary of the chat already filled in, so the user doesn't have to explain everything again.

![human_escalation](images/human-escalation-2.png)

***

## 3. Components of the AI Agent

| Workflow | What it does | When it runs |
| --- | --- | --- |
| AI Tutor Handbook | Loads the handbook into a vector store, and runs the chat | Chat: every message. Loading: when the handbook is revised |
| SharePoint to Data Tables Sync | Copies two reference lists from Excel into n8n data tables | When someone updates the Excel files |
| Reference Lookup | Lets the agent look up restricted documents and department contacts | When the agent calls it as a tool |

The handbook chapters and the reference lists are kept in SharePoint, because that is where the team already works. n8n reads from there, so nobody has to learn a new tool to keep the assistant up to date.

### a. AI Tutor Handbook (Main Workflow)

This workflow has two separate part. The first is to load the vector store, and the second is the main workflow.

#### Loading the Vector Store

![Load Vector](images/load-vector.png)

1. **When clicking 'Execute workflow'**: started by hand, since the handbook only changes twice a year.
2. **HTTP Request**: calls the Microsoft Graph API to list the chapter files in the SharePoint folder.
3. **Split Out**: turns the list into one item per file.
4. **Download file**: downloads each Word document.
5. **Simple Vector Store**: splits each chapter into chunks (Recursive Character Text Splitter), creates embeddings with OpenAI, and stores them for searching.

Only Word documents are loaded. Each chapter is its own file, so every chunk keeps the chapter name as its source. That is what makes the citations possible.

#### Answering a Message

![Main Agent](images/main-workflow.png)

1. **When chat message received**: the chat trigger.
2. **Read Memory** and **Build History**: fetch earlier messages from this session and format them as a short conversation history.
3. **Search Handbook**: searches the vector store for the 10 chunks closest to the question.
4. **Format Handbook Context**: turns those chunks into numbered excerpts with their chapter names.
5. **AI Agent**: an OpenAI chat model that gets the question, the history and the excerpts. It can call one tool, **Reference Lookup**.
6. **Parse Reply**: separates the answer from the `STATUS` and `CATEGORY` tags.
7. **Escalating?**: if the agent decided a department should handle the question, **Read Departments for Email** and **Build Mailto** create a ready-to-send email link.
8. **Reply** and **Send Reply to Chat**: send the final answer to the user.
9. **Save Memory** and **Save to Excel Log**: store the exchange for the session's memory and append it to an Excel log in SharePoint.

If the agent fails (for example, a timeout), the error branch sends a polite message (**Friendly Error Reply**) instead of leaving the user waiting with no answer.

> Note: The code nodes such as `Parse Reply` and `Format Handbook Context` uses Javascript generated by AI, and manually checked and tested by me to ensure accuracy.

#### b. SharePoint to Data Tables Sync

![SharePoint to Data Tables Sync workflow](images/sharepoint-sync.png)

The agent needs two lists that change more often than the handbook:

- **Confidential index**: Contains metadata and SharePoint link of the restricted or confidential document. The link can be shared upon request or semantic match, but can only be opened by users with the relevant permission using Microsoft's Entra ID.
- **Departments**: Contains each department's email address, scope of duty, and trigger phrase.

Both lists are maintained in Excel. This workflow copies them into n8n data tables, which allows for a faster data lookup timing as compared to calling on the HTTP request.

1. **Read Index (Excel)** and **Read Departments (Excel)**: Read both sheets through the Graph API.
2. **Check Sheets**: Checks that both sheets were read and still have the expected columns. If anything is wrong, it stops the run, so the existing tables are never wiped by a bad read.
3. **Clear** then **Insert**: Empties each data table and refills it from the sheet instead of appending new data. This ensures that the n8n data tables always match the Excel sheet.

The rule for maintainers is simple: edit the Excel file, then run this workflow. Rows are never typed into the data tables directly.

#### c. Reference Lookup

![Reference Lookup sub-workflow](images/reference-lookup.png)

A small sub-workflow that the agent can call as a tool. It reads the confidential index and the departments table and returns them in a compact format (**Format Lookup Data**).

The agent uses this when a question involves a restricted document (it gives the link instead of the contents) or when it needs to send the user to the right department.

Keeping this in its own workflow means the lookup logic is in one place. It can be tested on its own without running a full chat.

## 4. Design Decisions

**Searching before the agent, not as a tool.**
The Tutor Handbook is searched first and the excerpts go straight into the prompt. The agent doesn't have to decide to search, which saves a round trip and makes replies faster.

**Memory in a table.**
The n8n instance I used doesn't offer the built-in chat memory node. Instead, each exchange is saved with its session ID and the last few messages are read back on the next turn. This also gives the team a record of real questions.

**Personal details masked before logging.**
The log keeps each question and reply so the team can review real usage. Before anything is saved, a code node masks personal details such as NRIC numbers, matriculation numbers and phone numbers, so they never end up in the log.

**Escalation only when it helps.**
Not every unanswered question needs an email to a department. The agent decides whether to answer, decline, or hand over. A contact link is only built when handing over makes sense, and forms are included only where a department uses them.

**Easy to hand over.**
The workflow is designed to ensure that someone less technical can maintain it. Everything that needs to change lives in Excel and Sharepoint, with a detailed SOP to guide them. Nothing needs to be edited inside n8n, except to manually execute a workflow.

**No AI rewriting at load time.**
Chapters are split and embedded as written. The model doesn't generate summaries or extra text during loading, so the source stays exactly what the authors wrote.

## 5. What I Would Improve Next

- Replace the in-memory vector store with a managed search service, so the index survives restarts
- Track returning users (without making anyone log in) to see whether the assistant is being used
- Speed up replies further. The longest step is still the model call.

## 6. Using the Workflow Files

| File | Workflow |
| --- | --- |
| `ai-tutor-handbook.json` | AI Tutor Handbook |
| `sharepoint-data-table-sync.json` | SharePoint to Data Tables Sync |
| `reference-lookup.json` | Reference Lookup |

To try them, import each file into n8n (Workflows → Import from File). Then fill in the placeholders:

- **Credentials** (`YOUR_..._CREDENTIAL_ID`): select your own OpenAI, SharePoint and Excel credentials on each node.
- **SharePoint** (`YOUR_TENANT`, `YOUR_SITE_ID`, `YOUR_FOLDER_ID`, `YOUR_WORKBOOK_ID`, `YOUR_LOG_WORKBOOK_ID`): point these to your own site, folder and Excel files.
- **Data tables** (`YOUR_..._TABLE_ID`): create the tables in n8n and select them on each data table node.
- **Sub-workflow** (`YOUR_REFERENCE_LOOKUP_WORKFLOW_ID`): select the imported Reference Lookup workflow on the agent's tool node.
- **Agent prompt** (`[SCHOOL NAME]`): replace with your organisation's name.

Import Reference Lookup first, so it's there to select when you set up the main workflow.

## 7. Tools Used

- n8n (self-hosted)
- OpenAI chat and embedding models
- Microsoft SharePoint and Graph API
- n8n Data Tables
- JavaScript (Code nodes)
