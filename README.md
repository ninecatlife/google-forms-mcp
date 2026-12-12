<p align="center"><img src="assets/logo.png" width="96" alt="FormGPT logo"></p>

# FormGPT: Google Forms MCP server

Let Claude, ChatGPT, Codex, Cursor, Gemini CLI or VS Code **create Google Forms**, **add questions to existing forms** and **read form responses**, in plain English.

FormGPT is a hosted remote MCP server. There is nothing to install or run, and no API keys to create.

> This repository holds the setup guide and registry file for the FormGPT MCP server. The service runs at [formgpt.co](https://formgpt.co/), and its source code is not public.

| | |
|---|---|
| **Server URL** | `https://formgpt.co/mcp` |
| **Transport** | Streamable HTTP |
| **Sign-in** | OAuth 2.1 with PKCE and dynamic client registration (Google account) |
| **Price** | Free plan with daily limits; Pro is $3.99/week, $12/month or $39/year |

## What you can ask

- "Create a 10-question biology quiz and publish it to Google Forms."
- "Turn these meeting notes into a feedback form."
- "Read this Google Form and summarize its questions."
- "Add five harder questions to this quiz."
- "List the forms I created with FormGPT."
- "Show me the latest responses to my registration form."

## Setup

First, open [FormGPT MCP onboarding](https://formgpt.co/mcp-onboarding) and connect the Google account you use for Google Forms.

### Claude Code

```bash
claude mcp add --transport http formgpt https://formgpt.co/mcp
```

Then type `/mcp`, choose **formgpt** and sign in.

### Claude (web, desktop and mobile)

Open **Settings → Connectors → Add custom connector**, name it FormGPT and paste `https://formgpt.co/mcp`.

### ChatGPT

Open **Settings → Connectors → Add custom connector**, name it FormGPT, paste `https://formgpt.co/mcp` and sign in when asked.

### Codex CLI

```bash
codex mcp add formgpt --url https://formgpt.co/mcp
```

### Gemini CLI

```bash
gemini mcp add formgpt https://formgpt.co/mcp --transport http
```

### Cursor

Add to `~/.cursor/mcp.json`, then sign in from Cursor's MCP settings:

```json
{
  "mcpServers": {
    "formgpt": { "url": "https://formgpt.co/mcp" }
  }
}
```

### VS Code

```bash
code --add-mcp '{"name":"formgpt","type":"http","url":"https://formgpt.co/mcp"}'
```

[Full setup guide for every client](https://formgpt.co/google-form-mcp)

## Tools

| Tool | What it does | Changes anything? |
|---|---|---|
| `generate_google_form` | Writes a complete quiz, survey or form from your prompt and publishes it to your Google Drive | Creates a new form |
| `add_questions_to_google_form` | Writes new questions and adds them to an existing form you can edit | Adds questions |
| `get_google_form` | Loads a form from its link or ID and summarizes its questions | No |
| `get_form_responses` | Reads responses from a form created through FormGPT, a page at a time | No |
| `list_formgpt_forms` | Lists the forms you created with FormGPT | No |
| `get_account_status` | Shows your plan, usage and Google Forms connection | No |

FormGPT never deletes forms or responses.

## Question types

Multiple choice, checkboxes, dropdowns, short and long answer, linear scales, and quiz answer keys with points.

## Privacy

- FormGPT only acts on Google Forms when your AI app calls one of the tools above.
- It reads responses only from forms that were created through your FormGPT account.
- You can disconnect at any time from your FormGPT or Google account.

[Privacy policy](https://formgpt.co/privacy) · [Terms](https://formgpt.co/terms)

## Links

[Website](https://formgpt.co/) · [Pricing](https://formgpt.co/subscription/pricing) · [Setup guide](https://formgpt.co/google-form-mcp) · [llms.txt](https://formgpt.co/llms.txt) · [Contact](https://formgpt.co/contact)
