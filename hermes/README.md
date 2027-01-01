# Pugi for Hermes Agent

Pugi is a full-stack AI product team: ten AI specialists, one complete product. Describe a website or an app in a Hermes chat, and the team builds it, tests it and puts it live when you ask. It also makes logos and checks sites for security issues.

This package has no code. It connects Hermes to Pugi's hosted MCP server and adds one skill.

## Install

```sh
hermes plugins install pugi
hermes mcp login pugi
```

Sign in with your Pugi account in the browser. A free plan is available at https://pugi.io.

## Try it

- "Is https://example.com secure? Check it with Pugi."
- "Build a website for my yoga studio in Lisbon: home, schedule, contact. Calm colours."
- "Change the headline on my yoga site to Morning classes from 7."
- "Put it online."

## What to know before you install

- **Network:** Hermes connects to `api.pugi.io`. Your requests and the text you give for a site go to Pugi.
- **Account:** building, changing and publishing need a Pugi account. Hermes stores the sign-in token.
- **Cost:** builds, changes and repository checks can use your plan allowance or prepaid credit. Spending from AI assistants is off until you turn it on in Pugi Settings, and you set the daily limit there. No tool takes a card payment.
- **Customer data:** if your account has the Pugi CRM, signed-in tools can read and change its contacts, deals and messages.
- **Public content:** only `publish` puts a site on the internet.
- **Approvals:** the server is marked untrusted, so Hermes asks before every tool call until you approve that tool.
- **Updates:** the tool list comes from Pugi's server and is not covered by the pinned commit.

Privacy: https://pugi.io/privacy. Help: support@pugi.io
