# n8n 3-Day Learning Path AI Agent

An n8n workflow that uses an AI Agent powered by Google Gemini to generate a personalized 3-day study plan from a chat message, research reference materials, save the plan to Google Docs, and schedule sessions on Google Calendar.

## How It Works

1. **Trigger (`When chat message received`):** Starts when a user sends a topic request in chat (e.g., *"generate 3 days plan for java"*).
2. **AI Agent (`Google Gemini Chat Model`):** Plans a structured 3-day curriculum with daily descriptions, key learning points, durations, and reference links.
3. **Web Research (`google_search` via SerpApi):** Searches for relevant articles and YouTube tutorials for each day's topics.
4. **Document Creation (`create_document` & `update_document`):** Creates a Google Doc (e.g., *3-Day Java Learning Path*) and writes the full 3-day plan into it.
5. **Calendar Scheduling (`create_event`):** Creates Google Calendar events for the study sessions.

## Prerequisites & Credentials

Before running this workflow after importing the `.json` file into n8n, connect your own credentials for:

- **Google Gemini (PaLM) API**
- **SerpApi**
- **Google Docs OAuth2**
- **Google Calendar OAuth2**

## Setup

1. Download the `.json` workflow file from this repository.
2. In n8n, open a workflow, click **`...`** > **Import JSON**, and select the file.
3. Open each node and attach your own credentials.
4. Open the chat panel and send a prompt such as `generate 3 days plan for java`.
