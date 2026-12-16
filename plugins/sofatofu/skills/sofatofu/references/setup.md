# Setup and sign-in

## Check the connection

- If you have the Sofatofu tools, call `auth_whoami`.
- If you have the `sofatofu` command, run `sofatofu auth whoami`.

A network or service error does not mean the user is signed out, so do not connect again or install anything because of it.

When the check returns the user and the workspace, make sure they are the ones the task needs. Then read [Sofatofu](../SKILL.md) before the first operation.

## Sign in

If you need a new connection, ask the user to sign in, choose the workspace and approve access in their browser. Name the workspace if the task specifies one. Check the connection after approval.

- **Connector:** offer the [official Claude plugin](https://claude.ai/plugins/id/plugin_012EuntBUbGjd5seGsdNTo5b) or the [official ChatGPT app](https://chatgpt.com/plugins/plugin_asdk_app_6ae9b62bae6481918de138ac09ff76cc). In another app that supports MCP, ask the user to add a custom connector with the URL `https://sofatofu.com/mcp`.
- **CLI:** if the `sofatofu` command is missing, ask the user to install the CLI. Install it only if the user asks you to. Do not install or use it in a chat app's temporary sandbox. When the command is available, run `sofatofu auth login`. Until the user approves access, it returns a link (`verification_uri_complete`) and a code (`user_code`). Give the user the link and code once. Run the same command again to check. If you get the same link again, approval is still pending, so do not ask the user again. You are signed in when the command returns the user and the workspace.

After a new sign-in, follow [Choose a next action](../SKILL.md#choose-a-next-action).

## Switch workspace

- **Connector:** ask the user to disconnect Sofatofu in the app, connect again, and choose the other workspace.
- **CLI:** run `sofatofu auth logout`, then `sofatofu auth login`, and ask the user to choose the other workspace.

To create a workspace, ask the user to choose New workspace in the account portal at `https://sofatofu.com/portal`. An agent cannot create one.

## Update

- **Connector:** no update needed.
- **CLI:** ask the user to run `sofatofu update`. It updates the CLI and the installed copies of this skill.
- **Skill only:** ask the user to update the skill.

Read the updated `SKILL.md` after either skill update.

## Sign out

- **Connector:** ask the user to revoke the connection in their account settings at `https://sofatofu.com/portal/account`.
- **CLI:** `sofatofu auth logout` asks the server to end the connection, then removes the local credential and any saved approval request. It succeeds even if there was no credential. Ask the user before you use `--force`.

## Uninstall

Uninstall only when the user asks you to remove Sofatofu.

- **Connector:** ask the user to remove the connector in the app and revoke the connection in their account settings.
- **CLI:** `sofatofu uninstall` signs out and removes the CLI, its local configuration, and skill copies from the home folder. It returns the removed paths as JSON. Show the user any `warning`. Project skill copies remain. Remove those only if the user asks.
- **Skill only:** ask the user to remove the skill.
