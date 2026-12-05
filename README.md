# GTMMAXING

[GTMMAXING](https://gtmmaxing.com) helps you find and enrich leads, research companies and markets, and monitor go-to-market signals using prepaid credits.

## Install in Claude Code

Run these commands in Claude Code to add the marketplace and install the skill and MCP connector together.

```text
/plugin marketplace add getbagsapp/gtmmaxing-skills
/plugin install gtmmaxing@gtmmaxing
```

Run `/reload-plugins` or open a new session.
Open `/mcp`, select the GTMMAXING connector, and choose **Authenticate** to sign in in your browser.
The plugin connects to `https://gtmmaxing.com/mcp` and adds the `/gtmmaxing:gtmmaxing` skill.

## Install the standalone skill

```sh
npx skills add getbagsapp/gtmmaxing-skills
```

The skill and its playbooks are under [skills/gtmmaxing](skills/gtmmaxing).
For more setup options, see the [GTMMAXING agent guide](https://gtmmaxing.com/llms.txt).
