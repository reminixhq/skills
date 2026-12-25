---
name: reminix
description: Connect AI assistants and coding agents to shared Reminix project workspaces via Remote MCP and keep project state, facts, decisions, docs, files, and rules synchronized.
---

# Reminix Remote MCP Skill

Use this skill when working with a user's shared **Reminix** projects via the Remote MCP server (`https://mcp.reminix.com/mcp`).

## Connection

* **Remote MCP Endpoint:** `https://mcp.reminix.com/mcp`
* **Authentication:** OAuth 2.1 (PKCE `S256` + Dynamic Client Registration). Discover metadata via `/.well-known/oauth-protected-resource`.
* **Permissions:** Access is scoped per connection to specific projects (or all projects) and either `read` or `write`.

## Recommended Workflow

1. **Discover authorized projects first:** Call `list_projects` to see project slugs, current status excerpts, `write_mode`, and your `access_level` (`read` or `write`).
2. **Load full context before acting:** Call `get_project_overview` with the project UUID or slug (e.g., `q3-product-launch`). Read:
   * `project.current_state` (**Where Things Stand**)
   * Active `facts` and `decisions`
   * Enabled `rules` and `playbooks` (follow these standing instructions throughout the session)
   * `docs` summaries and `files` metadata
3. **Inspect details on demand:**
   * Use `search_project` for deterministic full-text search across state, facts, docs, rules, and file notes.
   * Use `read_doc` with a doc UUID or slug to read full Markdown contents.
   * Use `list_files` and `get_file` to inspect uploaded diagrams, images, PDFs, or text files.
4. **Write cleanly with plain-language summaries:**
   * `upsert_state`: Keep **Where Things Stand** concise and current.
   * `upsert_fact`: Record or update structured truths and decisions.
   * `supersede_fact`: When a fact or decision changes (e.g., launch date moves from October 1 to October 15), prefer `supersede_fact` with `replacement` over deleting so history stays clear.
   * `write_doc`: Pass `doc_id` or `slug` to update an existing document; omit both to create a new document with an automatic unique slug.
   * `create_rule`: Add a new standing rule or playbook (create-only; owners edit or pause existing rules in Reminix).
5. **Respect `outcome`:**
   * If `outcome === "applied"`, the update is live immediately (and reversible by the owner with 1-click Undo).
   * If `outcome === "proposed"`, tell the user concisely that the change is saved in their Reminix **Proposals** inbox awaiting approval.
