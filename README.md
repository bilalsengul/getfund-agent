# getfund agent

Plugin for Claude Code and Codex: the getfund MCP server (sign in with your getfund account) and the getfund
skill. Version 2.16.2, server `https://getfund.space/mcp`.

Claude Code (2.1.292 or newer):

```sh
claude plugin install getfund --marketplace bilalsengul/getfund-agent
```

Then sign in: run `/mcp`, pick getfund (listed as `plugin:getfund:getfund`) and choose Authenticate.

Codex:

```sh
codex plugin marketplace add bilalsengul/getfund-agent && codex plugin add getfund@getfund
```

Then sign in: `codex mcp login getfund`.

Start a new session and say `getfund`: the skill completes your setup, finds programs, prepares the answers
from your company brain and asks before it submits.

Filling a program's form needs a browser tool in your client, for example Claude in Chrome or a Playwright MCP
server you add yourself; this plugin installs none. Without one, your brain, your queue and the program search
still work, and the skill tells you when an application needs a browser tool.

What the plugin runs and sends: nothing runs on your computer. It connects to getfund over HTTPS (the MCP
server `https://getfund.space/mcp`, or the API `https://getfund.space/api/v1` when a client has no MCP), where your company brain,
queue and applications are read and saved under getfund's privacy policy. With a browser tool, the skill types
your answers into the program's own form and submits only after you say yes; for a file field it downloads that
document from your getfund account into `.getfund-files/` in your working directory and deletes the folder
when the form is done.

Help: https://getfund.space/en/help/ · Privacy: https://getfund.space/en/legal/privacy/ · Terms: https://getfund.space/en/legal/terms/

This repository is generated; a change made here is overwritten by the next publish.
