# ZenMode MCP server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-zenmode87-zenmode-mcp-e8984627/badge.svg)](https://www.tensorblock.co/mcp/servers/github-zenmode87-zenmode-mcp-e8984627)

[ZenMode](https://www.zen-mode.io) is LinkedIn outreach software that runs in the cloud, so campaigns keep going
with your computer off. Its remote MCP server lets an AI assistant work with your ZenMode account in plain
language: start a free trial, find people showing buying intent, build a campaign, read replies, and pause it all.

It works with Claude, ChatGPT and other MCP clients.

- **Server address:** `https://www.zen-mode.io/api/mcp`
- **Transport:** Streamable HTTP
- **Sign-in:** approve the connection in your client (OAuth), or use a ZenMode API key as a Bearer token
- **Plan:** Practitioner and above. There is a 7-day free trial on Practitioner, Master and Dojo only.- **Contact:** hello@zen-mode.io
- **Official MCP Registry:** `io.zen-mode/zenmode`

This repository holds documentation only. The server runs at the address above and its source is not published here.

## Start a free trial from an assistant

1. Add the server to your assistant (see Set up below).
2. Approve the connection on the ZenMode page that opens, and create your account there. You do this step yourself.
3. Ask the assistant to start a trial. `start_trial` returns a Stripe checkout link for Practitioner, Master or Dojo.
4. Open the link and complete checkout yourself. Nothing is charged during the trial.
5. The assistant calls `get_setup_status` and tells you what to do next.

## What it can do

The main tools are below. Your client lists every tool your account has. Everything is scoped to the ZenMode account
you sign in with.

**Read**

| tool | what it returns |
|---|---|
| `get_account_summary` | plan, campaigns by status, and the last 30 days of results |
| `list_campaigns` | your campaigns with status, daily limit and results for a date window |
| `get_campaign` | one campaign: type, status, daily limit, business hours, targeting, contacts per stage, results |
| `search_contacts` | contacts across your campaigns by name, company, job title or LinkedIn URL |
| `get_contact` | one contact: profile details, campaign, status, outreach state, do-not-contact status |
| `list_conversations` | your conversations, to find the ones that need a reply |
| `get_conversation` | the LinkedIn conversation history with one contact, oldest first |
| `get_campaign_targeting` | who a campaign is set to find |
| `get_safety_status` | what ZenMode's own limits say about the account right now |
| `get_setup_status` | where the account is in setup, and the next step |
| `start_trial` | a checkout link for the 7-day free trial on Practitioner, Master or Dojo (accounts with no plan only) |

**Change** (each is marked as a change, so a client can ask you to confirm it)

| tool | what it does |
|---|---|
| `add_leads_to_campaign` | add up to 100 people to a campaign by LinkedIn profile URL; invalid URLs, your do-not-contact list, the campaign's exclusion list and duplicates are refused and reported per person |
| `remove_leads_from_campaign` | remove up to 100 contacts from a campaign |
| `set_contact_outreach_state` | pause a contact, put them on your do-not-contact list, or mark them not interested |
| `update_campaign_targeting` | change job titles, locations, industries and companies a campaign finds |

**Signals** (people showing buying intent on LinkedIn)

| tool | what it does |
|---|---|
| `search_signal_leads` | the people Signals has found, and what each one did |
| `find_signal_leads` | look for new people; shows the credit cost first and spends nothing until you say yes |
| `add_signal_leads_to_campaign` | put the people you choose into a campaign |

**Campaigns and messages**

| tool | what it does |
|---|---|
| `draft_from_website` | draft a campaign from your own website |
| `validate_message` | check a connection note or follow-up against ZenMode's message rules before it is saved; changes nothing |
| `create_campaign` | create a connect campaign with a name, targeting and daily limit; always created paused |
| `set_campaign_messages` | write a campaign's connection note and up to three follow-ups; the server checks each one again |
| `launch_campaign` | start a paused campaign in two calls: a preflight that changes nothing and returns a summary and a confirm token, then the same tool with that token after you say yes |
| `resume_campaign` | the same preflight for a paused campaign; it starts nothing |
| `pause_campaign` | pause a running campaign |
| `send_message` | write to one of your own contacts in two calls: a preview of the person and the exact text, then the send after you say yes |

## Nothing is sent without your yes

A campaign starts only through `launch_campaign`'s two calls, and a message goes out only through `send_message`'s two
calls. The first call shows you what will happen and changes nothing. The second needs your yes. ZenMode then works
through the campaign in the cloud, inside the account's daily and weekly limits and business hours.

If the account is restricted, paused for the week, cooling down or switched off, a change that would widen who
can be contacted is refused with the reason and when it lifts.

## Set up

### Claude (claude.ai)

1. Open **Customize → Connectors**, click **+**, then **Add custom connector**. On a Team or Enterprise plan an
   owner adds it under **Organization settings → Connectors → Add → Custom → Web**.
2. Name it **ZenMode** and paste `https://www.zen-mode.io/api/mcp`. Leave the advanced OAuth settings empty.
3. Click **Connect**. Sign in to ZenMode if asked, choose **Read only** (the default) or **Read and change**,
   pick the API key to connect with, and click **Allow**.
4. In a new chat, open the **+** menu, go to **Connectors**, and switch **ZenMode** on.

### Claude Code

```bash
claude mcp add --transport http zenmode https://www.zen-mode.io/api/mcp --header "Authorization: Bearer YOUR_ZENMODE_API_KEY"
```

Run `claude mcp list` to check it connected.

### ChatGPT

Add ZenMode as a custom MCP server in ChatGPT, approve it on a ZenMode page, and keep the scopes on read only
unless you want ChatGPT to make changes. Step by step, from a real run on a Plus account:
https://www.zen-mode.io/integrations/chatgpt. Which ChatGPT plans can add a custom MCP server is up to OpenAI.

### Cursor

[Add ZenMode to Cursor](https://cursor.com/install-mcp?name=zenmode&config=eyJ1cmwiOiJodHRwczovL3d3dy56ZW4tbW9kZS5pby9hcGkvbWNwIiwiaGVhZGVycyI6eyJBdXRob3JpemF0aW9uIjoiQmVhcmVyICR7ZW52OlpFTk1PREVfQVBJX0tFWX0ifX0%3D) (one-click install; it reads your key from the `ZENMODE_API_KEY`
environment variable). Or add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "zenmode": {
      "url": "https://www.zen-mode.io/api/mcp",
      "headers": {
        "Authorization": "Bearer ${env:ZENMODE_API_KEY}"
      }
    }
  }
}
```

Set `ZENMODE_API_KEY` in your environment so the key is not stored in the file.

### VS Code (GitHub Copilot)

Add this to your user `mcp.json`. VS Code asks for the key and keeps it out of the file:

```json
{
  "servers": {
    "zenmode": {
      "type": "http",
      "url": "https://www.zen-mode.io/api/mcp",
      "headers": {
        "Authorization": "Bearer ${input:zenmode-api-key}"
      }
    }
  },
  "inputs": [
    {
      "type": "promptString",
      "id": "zenmode-api-key",
      "description": "ZenMode API key",
      "password": true
    }
  ]
}
```

### Gemini CLI

Install the extension from this repository. It adds the server; Gemini CLI then asks you to sign in to ZenMode:

```bash
gemini extensions install https://github.com/zenmode87/zenmode-mcp
```

Or add the server yourself with an API key:

```bash
gemini mcp add --scope user --transport http -H "Authorization: Bearer YOUR_ZENMODE_API_KEY" zenmode https://www.zen-mode.io/api/mcp
gemini mcp list
```

Create an API key in the ZenMode dashboard at https://www.zen-mode.io/dashboard/api. Revoking the key ends the
connection.

### Grok Build

This repository is also a Grok Build plugin: `.grok-plugin/plugin.json` and `.mcp.json` point Grok Build at the
same server address. Sign in to ZenMode when it first connects.

## Example prompts

- "How are my LinkedIn campaigns doing over the last 30 days?" uses `list_campaigns`.
- "Find everyone at Acme I've been talking to and show me the latest conversation." uses `search_contacts`, then `get_conversation`.
- "Add these five LinkedIn profiles to my Q4 founders campaign and tell me if any were refused." uses `add_leads_to_campaign`.

## Limits

Per ZenMode API key (a connection made through sign-in shares the budget of the key it uses):

- 60 tool calls a minute
- 10 changes a minute and 300 a day
- 500 leads added per day, up to 100 per call

## Links

- Setup guides for every client: https://www.zen-mode.io/integrations/mcp
- Guide for Claude: https://www.zen-mode.io/integrations/claude
- Pricing: https://www.zen-mode.io/pricing
- Privacy policy: https://www.zen-mode.io/privacy
- Terms: https://www.zen-mode.io/terms
- Service status: https://www.zen-mode.io/status
- `llms.txt`: https://www.zen-mode.io/llms.txt

## Licence

The documentation in this repository is licensed under
[Creative Commons Attribution 4.0 International](LICENSE). That licence covers the text of these files only.
It does not cover the ZenMode name or logo, and it does not grant any right to the ZenMode software or service.
