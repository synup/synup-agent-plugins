# Synup for Cursor, Claude Code, Antigravity, Devin, Cline and other AI tools

[Synup](https://www.synup.com) helps agencies and multi-location businesses keep their business listings accurate across directories, answer reviews, publish posts to Google and social networks, and track how they rank in local search. This repository connects AI tools to your Synup account: one plugin that works in Cursor, Claude Code, Google Antigravity and Devin, an extension for Gemini CLI, install notes for Cline, and Synup's entry for the official MCP Registry.

The plugin adds two things to your AI tool:

- **The Synup MCP server.** The tool's agent can look things up and get work done in your Synup workspace: clients, locations, listings, reviews, posts and rankings.
- **Three skills** that the agent reads when your request matches one:
  - **Synup workflows**: everyday jobs through the MCP server. It shows you drafts and asks before it changes anything.
  - **Synup API**: writing code against Synup's REST API.
  - **Synup webhooks**: receiving and checking the events Synup sends to your server.

The plugin is configuration and instructions only. Nothing in it runs on your machine, and it holds no keys.

## Install in Cursor

1. In Cursor, open the Marketplace, search for **Synup** and install it.
2. In Cursor's MCP settings, **synup** shows as needing sign-in. Click the sign-in button next to it. Cursor also asks the first time its agent needs Synup.
3. Your browser opens Synup's sign-in page. Sign in, choose the workspace Cursor should use (if you belong to more than one), and click **Agree & Allow Access**.
   - **List tools upfront** is your choice. Ticked, Cursor sees every Synup action at once. Unticked, it can find actions as needed. Cursor works either way.
4. Back in Cursor, Synup shows as connected.

Cursor never sees your Synup password. To disconnect, open **Developer → MCP Connections** in Synup and click **Revoke** next to Cursor.

## Connect Claude to Synup

For Claude on the web, open the [Synup connector](https://claude.ai/directory/synup), connect your account and select your workspace. Try “How many unanswered reviews does my client have?” to check the connection. The connector gives Claude the tools. The plugin also includes the three skills above.

## Use in Claude Code

1. Get a copy of the [synup/synup-agent-plugins](https://github.com/synup/synup-agent-plugins) folder and review its contents. Start Claude Code with the `--plugin-dir` flag set to the folder's local path. The flag loads the plugin for that session only, so pass it each time you start Claude Code. See the [Claude Code plugin installation guide](https://code.claude.com/docs/en/plugins/install) for details.
2. Type `/mcp`, choose the **synup** server and pick **Authenticate**. Sign in to Synup, select the workspace and approve access in the browser.
3. To test it, ask "List my Synup clients". This only reads data.

Claude picks up the three skills when your request matches one. You can also call one yourself, for example `/synup:synup-workflows`.

If you change the plugin, check it with `claude plugin validate ./synup-agent-plugins`.

## Install in Google Antigravity

1. Follow the [Antigravity CLI plugin instructions](https://antigravity.google/docs/plugins/?tab=cli) and use the GitHub URL of the [Synup plugin repository](https://github.com/synup/synup-agent-plugins) as the plugin source. It works in the Antigravity app, IDE and CLI.
2. Start the sign-in:
   - **CLI:** type `/mcp`, choose **synup_synup** and pick **Restart**. Antigravity opens Synup's sign-in in your browser.
   - **App:** open **Customizations → Installed**. Under **MCP Servers**, click **Authenticate** next to Synup.
3. Sign in to Synup, select the workspace and approve access in the browser. Antigravity then shows a code. Paste it where Antigravity asks for the authorization code (in the CLI, the terminal) and confirm.

Synup then shows as authenticated, with its tools listed. If the CLI says Synup isn't connected even though the plugin is installed, open `/mcp` and pick **Restart** on **synup_synup**: the CLI can skip plugin servers while it's still loading your Google sign-in.

## Install in Devin

1. In the Devin CLI, use the `plugins install` subcommand. The plugin source is the owner and repository name, [synup/synup-agent-plugins](https://github.com/synup/synup-agent-plugins). It works in the Devin CLI and Devin Desktop.
2. The first time Devin uses Synup, it opens your browser to sign in to Synup as above.

To use Synup in Devin's cloud sessions, connect it in Devin's web app:

1. Open **Customize → MCPs** and add a **New MCP**.
2. Fill it in:
   - **Name:** Synup.
   - **Transport:** **HTTP**.
   - **Server URL:** `https://ai.synup.com/mcp`.
   - **Authentication:** **OAuth**.
3. Click **Add**, then sign in to Synup in the browser window that opens. Synup then shows as **Connected**.

## Install in Cline

1. In Cline, open **MCP Servers → Remote Servers**.
2. Add a server named `synup` with the URL `https://ai.synup.com/mcp` and the transport **Streamable HTTP**.
3. Click **Authenticate** next to `synup`, then sign in to Synup in your browser as above.

Or ask Cline to "set up the Synup MCP server from https://github.com/synup/synup-agent-plugins". It follows [llms-install.md](llms-install.md).

## Install in Gemini CLI

Follow the [Gemini CLI extension instructions](https://geminicli.com/docs/extensions/) and use the GitHub URL of the [Synup extension repository](https://github.com/synup/synup-agent-plugins) as the source.

Then run `/mcp auth synup` in Gemini CLI and sign in to Synup in your browser.

## Any other MCP app

Point it at `https://ai.synup.com/mcp` (Streamable HTTP). Sign-in uses OAuth 2.1 in your browser, so there are no keys to copy.

## Just the skills

The three skills also install on their own into agents that read Agent Skills, such as Claude Code, Codex, Cursor and OpenClaw:

Follow the [Skills CLI installation instructions](https://skills.sh/docs/cli) and use `synup/synup-agent-plugins` as the source.

[![skills.sh](https://skills.sh/b/synup/synup-agent-plugins)](https://skills.sh/synup/synup-agent-plugins)

The Synup workflows skill works through the MCP server, so connect that as well (see above). The API and webhooks skills need nothing else.

## Things to ask

Working in your Synup account:

- "Which locations for Bright Smile Dental have listing problems right now?"
- "Show me last week's 1- and 2-star Google reviews for our Austin location and draft replies. Don't post anything yet."
- "Draft a Google post about our holiday hours for every Dallas location and schedule it for Monday at 9am Central."
- "How is the downtown location ranking for 'emergency plumber'?"

Writing code:

- "Write a TypeScript script that exports every review for one client to CSV using the Synup API."
- "Add an Express route that receives Synup webhooks, checks the signature and logs new reviews."
- "Our Synup API calls are getting 429 errors. Add proper retry handling."

## Plans and access

- **MCP server:** works on Synup plans that include the Developer API, and during a Synup free trial.
- **REST API and webhooks:** need a plan that includes the Developer API. You create API keys and webhook endpoints under **Developer** in Synup.
- Your AI tool can see and do only what you can in that workspace, under your role and client access.
- Changes made through your AI tool are real: a review reply is posted publicly, and a post goes out on the dates it's given. Synup's Autonomy settings (Automatic, Ask first, Off) govern Synup's own assistant, Sydekick, not other AI tools. Read what the agent proposes before you approve it.

## Data handling

The plugin connects your AI tool to Synup's authenticated MCP server at `https://ai.synup.com/mcp`. What gets sent and stored depends on your permissions and what you ask for.

- **When you read a record**, Synup receives the request and returns the results to your AI tool. These can include business information, contact details, reviews and content.
- **When you save a change**, Synup stores the records you create or edit, such as location details, drafts and scheduled posts. They live in your workspace and can remain there after the chat ends or is deleted.
- **When you publish a post or review reply**, Synup may send it to a connected third-party platform, such as Google or Facebook.
- **When you use the API skill**, it tells your AI tool to fetch public documentation from `synup.com/developers/`. This is separate from the MCP connection to your workspace. Its example code runs in your own app, which manages its own Synup API key.
- **When you use the webhooks skill**, it shows how your server verifies incoming deliveries with a signing secret.
- **When you set up a webhook endpoint**, Synup sends events to that URL. New endpoints receive all live events by default, which can include reviewer names and review text. Select only the events you need.

Keep API keys and webhook secrets in your application or secret manager. Never share them in chat.

See Synup's [Privacy Policy](https://synup.com/privacy-policy) and [Data Processing Agreement](https://synup.com/dpa) for how Synup handles and retains data.

## What's in this repository

| Path | What it does |
| --- | --- |
| `.cursor-plugin/plugin.json` | The plugin's name, description and logo for Cursor |
| `.claude-plugin/plugin.json` | The plugin's name, version and description for Claude Code |
| `.antigravity-plugin/plugin.json` | The same for Google Antigravity, with starter prompts |
| `.devin-plugin/plugin.json` | The same for Devin |
| `mcp.json` | Connects Cursor and Devin to `https://ai.synup.com/mcp`; you sign in through your browser |
| `.mcp.json` | The same connection for Claude Code |
| `mcp_config.json` | The same connection for Antigravity |
| `gemini-extension.json` | The Gemini CLI extension: the same connection |
| `skills/synup-workflows/SKILL.md` | How the agent finds and uses Synup's tools, and when it must ask you first |
| `skills/synup-api/SKILL.md` | API keys, auth header, paging, rate limits and errors, with links to the API reference |
| `skills/synup-webhooks/SKILL.md` | Checking webhook signatures, event payloads, retries and setup |
| `llms-install.md` | Step-by-step setup that Cline and other AI agents can follow |
| `server.json` | Synup's entry for the official MCP Registry |
| `assets/` | The Synup logo (SVG, a padded SVG, and PNG at 400 and 512 pixels) |

## Developer documentation

- API reference: https://synup.com/developers/
- MCP server: https://synup.com/developers/mcp/
- Webhooks: https://synup.com/developers/webhooks/

## Support

Email support@synup.com.

## License

[MIT](LICENSE)
