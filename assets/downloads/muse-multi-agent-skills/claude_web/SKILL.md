# Claude Web

## Account facts

- Open Claude at https://claude.ai/new through `browser.browse`. Sign in with your own Claude account in the browser first. Check the plan in the interface instead of assuming limits.

- When the session has expired, sign in the way the user normally does. The user may need to approve the account choice or a challenge in the browser. Never ask for a password in chat.

- Re-check the model selector in the interface instead of trusting remembered model names or effort levels.

- Some sidebar features may be upgrade-only depending on the plan. Chat, Projects, file attachments and the prompt box are the reliable basics.

- If you keep a Claude Project for a recurring topic, update its knowledge file locally first, then re-upload it.

## When to use Claude

- Use Claude when the user asks for it by name, or when a second opinion, long-form writing, document analysis or code review would clearly benefit from a second model and the user agrees.

- Keep the work in Muse by default. Claude is an outside service, so sending material there is a disclosure decision, not a routing detail.

- Never paste credentials, verification codes, payment details or private personal data into Claude. Ask the user before sending their documents, business data or unpublished plans, and send only the excerpt the task needs.

## Run a Claude task

- Carry a self-contained prompt into the `browser.browse` task, with the exact text to send, the model to select when it matters, and what a complete answer looks like. The browser cannot see the conversation.

- Start a new chat for a new task so old context does not leak into the answer. Reuse an existing chat only when the user points to it.

- Wait for the full response to finish streaming before reporting it. Long answers may need scrolling or a copy action to capture completely.

- Report Claude output as Claude output, with its claims checked against sources when the user will act on them. Do not present its answer as verified fact or as your own work.

- Save useful Claude results into the workspace with the date and the prompt that produced them, so the work survives the chat.

## Limits and failures

- Watch for Free plan usage limits during long tasks. When a limit banner appears, stop, report what was completed, and let the user decide whether to wait or upgrade.

- Stop and report when sign-in needs the user, instead of retrying account choices or challenges repeatedly.

- Do not change account settings, memory import, connectors or plan options in Claude unless the user explicitly asks.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Claude](https://claude.ai/new) for chat, writing, analysis and code help in the user's signed in account. Carry the exact prompt into the browser task and verify the full response there.
