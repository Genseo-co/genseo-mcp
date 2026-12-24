# Genseo Agent Plugin

Connect an AI assistant to Genseo through the public Streamable HTTP MCP endpoint at `https://api.genseo.co/mcp`.

The server exposes project-scoped AI visibility KPIs, trends, tracked prompts, competitors, cited sources, and quota alongside SEO audit, keyword, content, publishing, and webhook workflows.

## What the tools can do

Most tools only read data. The tools below change data, publish, delete, or send data outside Genseo:

- **Publish:** `genseo_posts_publish` publishes a post to the website or CMS connected to the project. `genseo_autopilot_update` turns on Autopilot, which then generates and publishes posts on a schedule; `genseo_autopilot_bootstrap` creates that schedule.
- **Delete:** `genseo_post_delete` soft-deletes a post, `genseo_keyword_delete` deletes a keyword, and `genseo_webhooks_delete` deletes a webhook. `genseo_reports_archive` archives an agency report.
- **Send data out:** `genseo_webhooks_create` creates a webhook that sends Genseo event data to a URL you choose. `genseo_integration_mapping_save` saves which fields are sent to a publishing integration.
- **Change data:** create or edit keywords, posts, tracked visibility prompts (create, archive, restore), brand data, project settings, issue and opportunity statuses, and agency reports.
- **Use quota:** `genseo_posts_generate`, `genseo_keywords_generate`, `genseo_audit_start`, `genseo_audit_recheck`, `genseo_visibility_prompt_track` and `genseo_reports_start` start AI generation, site audits or AI visibility tracking runs that count against the plan's limits.

No tool can make payments, manage billing, change team access or roles, manage credentials, or delete a project.

Safeguards: every tool works only on the project the user selected and respects the user's role. For OAuth connections, write, generation, audit and publish tools only work after the project owner turns on Agent Autonomy in the Genseo dashboard; Agent Autonomy cannot be turned on from the connector. The assistant is instructed to ask before publishing. Agency report tools are limited to Genseo admin accounts. Reading data never starts tracking, generation, audits or publishing.

## Public installation

The public connection uses OAuth 2.1 Authorization Code with PKCE and refresh tokens. Install or add Genseo from the platform's plugin/connector UI, sign in to Genseo, review the requested scopes, and approve the connection. No API key should be entered for a public installation.

After connecting:

1. Call `genseo_me` and `genseo_projects_list`.
2. Ask the user to choose exactly one accessible `project_id`.
3. Include that `project_id` in every project operation.
4. Respect membership, selected-project, expiration, viewer, and Agent Autonomy restrictions.

OAuth-connected agents cannot manage billing, team access, credentials, or delete projects.

## Developer and CI fallback

For non-interactive development or CI only, create a project-bound Genseo API key with the minimum required scopes and configure the MCP client to send `Authorization: Bearer $GENSEO_API_KEY`. Never commit the key or add it to a public manifest.

## Package layout

- `plugin.json` and `mcp.json`: portable Agent Plugins 1.0 package.
- `.codex-plugin/plugin.json`: Codex compatibility manifest using the OAuth-first `.mcp.json` connection.
- `.claude-plugin/plugin.json`: Claude compatibility manifest.
- `.cursor-plugin/plugin.json`: Cursor compatibility manifest.
- `.mcp.json`: Claude, Cursor, and Grok-compatible remote MCP declaration.
- `skills/`: safe project-selection and setup workflows.

Support: support@genseo.co · [Privacy](https://www.genseo.co/legal/privacy-policy) · [Terms](https://www.genseo.co/legal/terms)
