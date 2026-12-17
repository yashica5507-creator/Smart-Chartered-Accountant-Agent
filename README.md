
# Smart Chartered Accountant Agent
### AI-Powered Financial Assistance & Conversational Memory using n8n and Google Gemini

## Project Overview

The **Smart Chartered Accountant Agent** is an AI-powered financial assistance chatbot built using n8n workflow automation and Google's Gemini API.

The project aims to create an intelligent assistant that can answer financial and banking-related queries, maintain conversational context, perform calculations, and support member management through structured data storage.

The agent is designed to provide practical guidance for banking scenarios, including failed transactions where money is debited from the sender's account but not credited to the beneficiary.

## Objectives

- Build an AI-powered financial assistance chatbot.
- Integrate Google Gemini for intelligent response generation.
- Implement short-term conversational memory.
- Introduce member management using n8n Data Tables.
- Store and retrieve member information using unique Member IDs.
- Provide safe guidance for banking and financial transaction issues.

## Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| Google Gemini API | AI response generation |
| AI Agent | Intelligent query handling |
| Simple Memory | Short-term conversational memory |
| n8n Data Tables | Member information storage |
| Calculator Tool | Financial calculations |

## Workflow Architecture

The current workflow consists of the following components:

1. **Chat Trigger** – Receives messages from users.
2. **AI Agent** – Processes financial questions and generates responses.
3. **Google Gemini Chat Model** – Provides AI intelligence.
4. **Simple Memory** – Maintains conversation context within a chat session.
5. **Calculator Tool** – Supports mathematical calculations.
6. **Data Tables** – Stores sample member information.

### Workflow Structure

```text
                 Chat Trigger
                      |
                      v
                   AI Agent
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
       Gemini     Simple       Calculator
       Model      Memory         Tool


       MEMBER DATA SETUP

       List Data Tables
              |
              v
         Insert Rahul
              |
              v
         Insert Priya
              |
              v
          CA_Members
```

## Implemented Features

### 1. AI Financial Assistant

The chatbot uses Google Gemini to answer financial and banking-related questions.

It provides:
- Banking transaction guidance.
- Financial explanations.
- Step-by-step recommendations.
- Basic financial calculations.

### 2. Short-Term Memory

Simple Memory is connected to the AI Agent.

It maintains conversational context within the same chat session, allowing the assistant to use previous messages when answering subsequent questions.

### 3. Member Database

An n8n Data Table named `CA_Members` has been created.

Sample member records:

| Member ID | Name | Status |
|---|---|---|
| R101 | Rahul | Registered |
| P101 | Priya | Registered |

The Member ID is intended to support future member identification and personalized conversation retrieval.

### 4. Financial Transaction Assistance

The AI Agent has been configured with instructions to handle banking transaction problems.

**Example scenario:**

A sender transfers ₹50,000. The sender's account is debited, but the beneficiary does not receive the money.

The agent is instructed to recommend:

1. Checking the sender's bank statement.
2. Verifying the transaction status.
3. Obtaining the UTR/RRN reference number.
4. Checking beneficiary details.
5. Contacting the bank and raising a complaint.
6. Avoiding duplicate payments until the transaction is verified.

The agent does not claim to verify actual bank transactions.

## Sample Test Scenarios

### Test Case 1 – Basic AI Interaction

**Input:**
```text
Hi, my name is Rahul.
I need help understanding bank transactions.
```

**Expected result:**
The Gemini-powered agent responds to the user and maintains conversational context.

### Test Case 2 – Short-Term Memory

**Input:**
```text
What is my name?
```

**Expected result:**
The agent recalls the name provided earlier in the same session.

### Test Case 3 – Failed Bank Transaction

**Input:**
```text
Someone transferred ₹50,000 to me.
The sender's account was debited,
but I have not received the money.
What should I do?
```

**Expected result:**
The agent provides a structured explanation and safe banking guidance.

### Test Case 4 – Member Database

Sample records are stored in the `CA_Members` Data Table for member management development and testing.

## Current Implementation Status

**Completed milestones**

- n8n workflow creation.
- Chat Trigger configuration.
- Google Gemini API integration.
- AI Agent configuration.
- Simple Memory integration.
- Calculator tool integration.
- Basic chatbot testing.
- CA_Members Data Table creation.
- Sample member records for Rahul and Priya.
- Initial Data Table operations and member lookup testing in the development environment.

**Planned enhancements**

- Automatic identification of new and existing members.
- Member registration workflow.
- Short-term to long-term memory migration.
- Persistent long-term conversation memory.
- Financial knowledge retrieval (RAG).
- Advanced multi-user testing.

## Repository Structure

```text
Smart-Chartered-Accountant-Agent/
│
├── README.md
│
├── workflow/
│   └── Smart Chartered Accountant Agent.json
│
├── screenshots/
│   ├── workflow-overview.png
│   ├── chatbot-interface.png
│   ├── gemini-response.png
│   ├── short-term-memory.png
│   └── member-database.png
│
└── outputs/
    └── sample-test-results.md
```

## How to Import the Workflow

1. Download the workflow JSON file from this repository.
2. Open your n8n workspace.
3. Create a new workflow.
4. Select the workflow import option.
5. Upload the JSON file.
6. Configure your own Google Gemini API credentials.
7. Ensure the `CA_Members` Data Table exists and reconnect it if necessary.
8. Test the workflow using the chat interface.

**Important:** Never upload API keys, passwords, private webhook URLs or sensitive account information to GitHub. Configure your own credentials after importing.

The sample Data Table insertion nodes should be executed only when setting up the sample records. Avoid repeatedly running them, as that can create duplicate entries.

## Learning Outcomes

Through this project, I explored:

- AI Agent development.
- LLM integration using Google Gemini.
- Workflow automation using n8n.
- Conversational memory concepts.
- Structured data management.
- Financial problem-solving using AI.
- Designing multi-user AI applications.

## Future Scope

The project will be extended into a more advanced financial assistance system with persistent member memory, automatic user identification, retrieval-augmented generation, and intelligent financial knowledge retrieval.

---

**Project:** Smart Chartered Accountant Agent  
**Built with:** n8n | Google Gemini | AI Agents | Simple Memory  
**Status:** Initial prototype – Under Development
