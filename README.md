# ALLYK Diagnostics for Grok

## Choose the next customer assumption to test

Before you build another feature or change your offer, bring the business
context and customer needs you know. ALLYK Diagnostics, by MAYAYAI, returns a
focused next customer check you can discuss in your AI conversation.

- **Assess before committing:** give your context or your own scores and
  preview a diagnostic with its limits.
- **Keep the review:** choose one of your ALLYK tasks and save only when ready.
- **Return with new evidence:** read earlier saved reviews in that task.

Try asking: "What should I test with customers before building this feature?"
Give the context or scores it asks for; a diagnostic does not collect or
verify customer evidence for you.

## Tools

| Tool | Access | What it does |
|---|---|---|
| `allyk_diagnostics_preview` | read | Previews a next customer check from the context or scores you give. Nothing is saved. |
| `allyk_diagnostics_targets` | read | Lists your active ALLYK tasks, so you can choose where to save. |
| `allyk_diagnostics_save` | write | Saves one review to the task you chose, after you ask. A retry never saves twice. |
| `allyk_diagnostics_history` | read | Reads saved reviews in the task you chose. |

No tool deletes anything, pays, sends messages or runs work.

## Do more on ALLYK

Diagnostics is one part of ALLYK. Your saved reviews are waiting in ALLYK
Roadmap at https://allyk.app, where you can chat with your own AI agents,
work on your projects, and act on the next check with the rest of ALLYK.
Start a free trial at https://allyk.app/start.

Every result ends with **Continue in ALLYK**: a one-time link, valid for a few
minutes, that opens allyk.app already signed in to the same ALLYK account, at
the task the result belongs to, or your workspace. Plans and credits are bought on
https://allyk.app only; this plugin has no purchase inside it.

## Sign-in and access

Your host opens ALLYK in the browser. Sign in, read what the connection may
do, and choose Allow connection. ALLYK uses OAuth with PKCE: you never paste
a password, key or token into the chat. Access lasts one hour; sign in again
after that. See or end a connection at https://allyk.app/plugins/connections.

## Cost

Use an ALLYK trial or any paid ALLYK plan; there is no separate plugin
subscription and no model key. Each completed assessment uses ALLYK credits
at the rate listed on https://allyk.app/pricing, previewed or saved
(previewing and then saving the same assessment on the same day counts once;
reopening a saved review uses none). Your host's own plan and usage charges
still apply.

## Privacy

Your host sees what you send and what ALLYK returns, under its own policies.
Reviews are advisory: they do not check evidence for you, promise results or
approve any action.

Address: https://allyk.app/connect/mcp. Help: https://allyk.app/mcp.
Privacy: https://allyk.app/privacy. Terms: https://allyk.app/terms.
Support: https://allyk.app/contact.

## Distribution

This folder is the source package for Grok marketplace review; availability is
subject to xAI review. For controlled testing, add the public repository as a
Grok marketplace and install `allyk-diagnostics` only after reviewing its files.

## License

This package is proprietary to MAYAYAI. See [LICENSE](LICENSE).
