# ChatGPT Web

## Account facts

- Open ChatGPT at https://chatgpt.com/ through `browser.browse`. Sign in with your own ChatGPT account in the browser first. Check the plan and usage banner in the interface instead of assuming limits.

- When the session has expired, sign in the way the user normally does (email, Google, Apple or Microsoft). Ask if it is not clear which account to use.

- Expect an email verification code step. The code goes to the account email, and the user may need to enter it or approve it through the secure flow. Never ask for the password or the code in chat; use the secure sign-in flow.

- Re-check the model selector and plan in the interface instead of assuming names or limits, since model names change.

## When to use ChatGPT

- Use ChatGPT when the user asks for it by name, or when a second opinion, research pass, writing draft or code review would clearly benefit from another model and the user agrees.

- Keep the work in Muse by default. ChatGPT is an outside service, so sending material there is a disclosure decision, not a routing detail.

- Never paste credentials, verification codes, payment details or private personal data into ChatGPT. Ask the user before sending their documents, business data or unpublished plans, and send only the excerpt the task needs.

## Run a ChatGPT task

- Carry a self-contained prompt into the `browser.browse` task, with the exact text to send, any model or tool choice that matters, and what a complete answer looks like. The browser cannot see the conversation.

- Start a new chat for a new task so old context does not leak into the answer. Reuse an existing chat only when the user points to it.

- Wait for the full response to finish streaming before reporting it. Long answers may need scrolling or a copy action to capture completely, and cited sources should be opened and checked when the user will act on them.

- Report ChatGPT output as ChatGPT output, with its claims checked against sources when they matter. Do not present its answer as verified fact or as your own work.

- Save useful ChatGPT results into the workspace with the date and the prompt that produced them, so the work survives the chat.

## Limits and failures

- Watch for Free plan usage limits during long tasks. When a limit or upgrade wall appears, stop, report what was completed, and let the user decide whether to wait or upgrade.

- Stop and report when sign-in needs the user, instead of retrying codes or account choices repeatedly.

- Do not change account settings, memory, connectors or plan options in ChatGPT unless the user explicitly asks.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [ChatGPT](https://chatgpt.com/) for chat, writing, analysis, research and code help in the user's signed in account. Carry the exact prompt into the browser task and verify the full response there.
