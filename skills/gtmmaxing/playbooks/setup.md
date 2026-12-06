# Set up GTMMAXING

On a local machine, start with `npx -y gtmmaxing setup --agent <client> --yes` for the agent you are running in.
Setup ends when the CLI shows a balance, or when the hosted app lists the connector.
Setup alone does not authorize paid work.

## Hosted assistant without a local terminal

Connect the remote MCP server `https://gtmmaxing.com/mcp` in the app's settings.
Guide the user through https://gtmmaxing.com/add-to-agent/ and sign-in and approval.
A CLI installed in a temporary sandbox does not connect the user's chat app.

## Local agent with a terminal

1. Run `npx -y gtmmaxing setup --agent <client> --yes` with Node.js 22.20 or newer.
   `<client>` is the agent you are running in: `claude-code`, `codex` or `cursor`.
   It installs this skill and adds the user-wide MCP connection for that client only.
   Set up other clients only when the user asks, with one `--agent` per client.
   Without `--agent`, setup changes every detected Claude Code, Codex and Cursor installation.
   Add `--dry-run` to list what would change.
2. If prompted, show the user the sign-in link and matching code, and wait for them to approve.
   Claude Code and supported Codex versions reuse the CLI login.
   Cursor and older Codex versions use the client's own MCP sign-in for native tools.
3. Run `npx -y gtmmaxing doctor` if any step fails.
   For direct CLI use on Node.js 20+, run `npm install -g gtmmaxing` or use `npx -y gtmmaxing`.
   Use `gtm login` for device sign-in and `gtm whoami` to confirm the balance.
4. For manual installation, use the published skill installer for the client, for example:

   ```sh
   npx -y skills add getbagsapp/gtmmaxing-skills --skill gtmmaxing --global --agent codex --yes
   ```

   With a global CLI installation, configure Claude Code to share the CLI login:

   ```sh
   claude mcp add-json --scope user gtmmaxing '{"type":"http","url":"https://gtmmaxing.com/mcp","headersHelper":"gtm auth-header"}'
   ```

   See https://gtmmaxing.com/add-to-agent/ for other clients.
5. Report the balance and offer one first job that fits what the user is working on.
   The CLI is ready for this chat once device sign-in is approved.

Keep setup inside this skill, the CLI and the MCP entry; leave AGENTS.md, CLAUDE.md, hooks, shell profiles and other skills unchanged.

## Without Node

Call the same tools over HTTPS with an agent token from the user's account:

```sh
curl -s https://api.gtmmaxing.com/v1/agent/tools/gtm_account \
  -H "Authorization: Bearer $GTM_TOKEN" -H "Accept: text/plain" -d '{}'
```

`GET https://api.gtmmaxing.com/v1/agent/tools` lists the tools with their JSON input schemas; paid tools take `max_credits` and `dry_run`.
