# Entropic Creation marketplace research

Reviewed December 12, 2026.

Start with a Git-backed catalog and one standalone skill for a workflow that applies across domains. Research, writing, data analysis, creative work, operations, education, and software development can all use the same skill format. Choose the first delivery method based on the agent your users already use. An agent with a skill uploader can take the skill directly, while a client with a native plugin marketplace can install it as part of a plugin.

## What the repository distributes

A **skill** lives in a directory with a `SKILL.md` file. The Agent Skills specification requires `name` and `description` in the file's frontmatter and allows supporting files such as references, assets, or scripts. The description helps a compatible agent decide when to load the workflow. A **plugin** gives a distributable bundle its own identity and can package one or more skills alongside integrations. An agent-specific **marketplace manifest** lists the available plugins and where to fetch them. Agent Plugins 1.0 defines a root `plugin.json`, `skills/`, and optional `mcp.json`. Features such as hooks, custom agents, and client UI require separate compatibility checks. [Agent Skills specification](https://agentskills.io/specification), [Agent Plugins specification](https://agent-plugins.org/specification), [VS Code compatibility reference](https://code.visualstudio.com/docs/agents/reference/agent-plugin-reference)

## Standalone skill distribution

| Agent surface | How users add a skill |
| --- | --- |
| **ChatGPT and workspace agents** | Eligible ChatGPT users can upload a skill from the **Skills** tab. Workspace agent builders can upload a skill or select one they already have access to. Availability depends on workspace settings. [Skills in ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt), [ChatGPT workspace agents](https://help.openai.com/en/articles/20001143-chatgpt-workspace-agents-for-enterprise-and-business) |
| **Claude chat and Cowork** | Package the skill directory as a ZIP and follow Claude's upload flow. [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude) |
| **Claude Managed Agents** | Upload a custom skill through the Skills API and attach it to the agent. [Claude Managed Agents skills](https://platform.claude.com/docs/en/managed-agents/skills) |
| **Custom agents** | A runtime can implement Agent Skills discovery and loading, then read skill folders from its configured locations. [Agent Skills implementation guide](https://agentskills.io/client-implementation/adding-skills-support) |

For each skill, publish the workflow, example input and output, required tools or data, and tested installation methods. Organize discovery by task or domain. Record compatibility by client and delivery method because an agent can support the skill format and still lack Git marketplace installation.

## How clients discover the catalog

| Client | Repository catalog | Install and distribution path |
| --- | --- | --- |
| **Codex / ChatGPT desktop** | `.agents/plugins/marketplace.json`. An in-repo entry uses a `source` object with `source: "local"` and a `path`. OpenAI documents `policy.installation`, `policy.authentication`, and `category` for each entry. | Register the Git or local source with `codex plugin marketplace add`, then use the desktop Plugins Directory to install and test. The desktop app also documents a Claude-compatible catalog fallback. [OpenAI packaging guide](https://developers.openai.com/plugins/build/plugins) |
| **Claude Code** | `.claude-plugin/marketplace.json` with `name`, `owner`, and `plugins`. An in-repo entry can use a `./plugins/<id>` source string. An optional `.claude-plugin/plugin.json` in the package adds metadata and configuration. | Add the Git repository with `/plugin marketplace add`, then use `/plugin install <plugin>@<marketplace>`. For a private repo, the user's Git credentials need to work without an interactive prompt. [Marketplace reference](https://code.claude.com/docs/en/plugins/marketplace-reference), [Hosting and updates](https://code.claude.com/docs/en/plugins/host-marketplace), [Plugin manifest reference](https://code.claude.com/docs/en/plugins/manifest-reference) |
| **GitHub Copilot** | The CLI documents `.github/plugin/marketplace.json` and also looks for a Claude-style catalog. | Add the repo with `copilot plugin marketplace add`. In VS Code, add the source from **Agent Customizations → Browse → Configure Marketplaces**. Test the intended interface because VS Code's editor and in-session commands currently maintain separate inventories. [Copilot CLI reference](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-plugin-reference), [VS Code authoring reference](https://code.visualstudio.com/docs/agents/reference/agent-plugin-reference) |
| **Cursor** | `.cursor-plugin/marketplace.json` lists entries. Each package uses `.cursor-plugin/plugin.json` in the published template. | For private team distribution, a Teams or Enterprise admin can configure a team marketplace. Public discovery uses Cursor's marketplace submission process. [Cursor plugin template](https://github.com/cursor/plugin-template), [Team marketplaces](https://cursor.com/changelog/2-6), [Public marketplace](https://prod.cursor.com/blog/marketplace) |

Use a full Git repository source for plugins stored alongside the catalog. Both Codex and Claude Code resolve `./plugins/<id>` from the marketplace root. With Claude Code, adding only a hosted `marketplace.json` downloads the catalog alone, so each entry needs a separately fetchable source. [OpenAI marketplace metadata](https://developers.openai.com/plugins/build/plugins#marketplace-metadata), [Claude Code hosting guide](https://code.claude.com/docs/en/plugins/host-marketplace#avoid-relative-path-entries-in-a-url-hosted-marketplace)

## Proposed repository structure

The example uses `meeting-brief` as the first standalone skill. Keep `skills/` as the source for reusable workflows. When a native marketplace needs a plugin, build a package containing a copy of the relevant skill directory and its supporting files. Keep the copy synchronized from the source at packaging time. Add `plugins/<plugin-id>/` and the selected client's marketplace manifest when that delivery path is needed.

```text
entropic-creation/
├── README.md
├── catalog.json
├── docs/
│   └── marketplace-research.md
└── skills/
    └── meeting-brief/
        └── SKILL.md
```

Use `entropic-creation` as the marketplace ID and **Entropic Creation** as its display name where supported. Give each plugin a stable ID that matches its package manifest and marketplace entry. The plugin README should describe its purpose, supported client and version, setup, example usage, and what data or permissions it needs. Give each package its own version and record changes that affect users.

Store first-party packages under `plugins/` so a catalog change and its package can be reviewed together. When a plugin has its own maintainers or release schedule, a separate repository makes sense. For reviewed external sources, prefer a full commit SHA where the client supports it so users fetch the revision you reviewed. Keep one native catalog by hand during the pilot. If multiple catalogs later repeat the same entries and metadata, generate the repeated fields from a shared inventory and validate the resulting files for each client. [OpenAI marketplace metadata](https://developers.openai.com/plugins/build/plugins#marketplace-metadata), [Claude Code source types](https://code.claude.com/docs/en/plugins/marketplace-reference#plugin-sources)

## Pilot and release process

1. **Write one workflow.** A meeting-brief skill could turn user-provided notes into decisions, open questions, and action items, marking missing owners or deadlines as unspecified. Use a sample that works with the provided text alone. The same input and expected output can be used to check the skill on each agent.
2. **Validate the skill and any package.** Check the skill frontmatter and referenced files. If distributing it as a plugin, check catalog JSON, unique IDs, matching manifest names, existing package paths, and the declared schema. For Claude Code, run `claude plugin validate .` from the marketplace root and validate the package directory separately. [Agent Skills specification](https://agentskills.io/specification), [Agent Plugins schemas](https://agent-plugins.org/schemas), [Claude Code validation](https://code.claude.com/docs/en/plugins/create-marketplace)
3. **Test the path users will take.** Upload the standalone skill in the target agent and run the sample in a fresh session. If offering a native marketplace install, use a clean client profile with read access to `nipunrautela/entropic-creation`, add the Git source, install the plugin, and run the same sample. Test an update and check that disabling or uninstalling removes the skill from the active session after any required reload. Document how users replace a manually uploaded copy.
4. **Version and document releases.** Start with `0.1.0` and bump the package version when shipping a change. Claude Code uses an explicit package version to decide when to replace a cached Git-backed install. For Codex, `codex plugin marketplace upgrade entropic-creation` refreshes the marketplace. Test whether an installed copy picks up the change in the supported client. If a release needs to be reversed, restore the last working package contents under a new version and check that the update reaches an existing install. [Claude Code release behavior](https://code.claude.com/docs/en/plugins/host-marketplace#release-a-new-version), [Codex marketplace commands](https://developers.openai.com/plugins/build/plugins#add-a-marketplace-from-the-cli)
5. **Review what the package can do.** If later plugins add hooks, local executables, or MCP connections, review the code and dependencies, document external services and scopes, and explain which tools can change data. Keep credentials out of source control. If outside contributions are accepted, use a restricted workflow for manifest checks and reserve tests that run submitted plugin code for an isolated environment without credentials. [VS Code plugin guidance](https://code.visualstudio.com/docs/agent-customization/agent-plugins), [GitHub Actions secure use](https://docs.github.com/en/actions/reference/security/secure-use)

If the skill ships as a `meeting-brief` plugin, use the commands for the selected client after its catalog and package are committed. For Codex, register with `codex plugin marketplace add nipunrautela/entropic-creation` and select **Entropic Creation** in the desktop Plugins Directory. For Claude Code, run `claude plugin marketplace add nipunrautela/entropic-creation` followed by `claude plugin install meeting-brief@entropic-creation`. [Codex marketplace commands](https://developers.openai.com/plugins/build/plugins#add-a-marketplace-from-the-cli), [Claude Code publishing guide](https://code.claude.com/docs/en/plugins/publish#tell-users-how-to-install)

## Distribution decisions

| Decision | Practical starting point | When to expand |
| --- | --- | --- |
| First delivery method | Pick the agent your initial users already use. Offer a standalone skill upload if available, or a native plugin package if the install path calls for one. | Add a second route once a real user needs it and can test installs and updates. |
| Audience | Keep the repo private for the pilot and grant testers GitHub read access. | For centrally managed ChatGPT distribution, an admin can authorize GitHub access and configure marketplace sync and plugin availability. For public discovery, choose between sharing the Git catalog and submitting individual plugins to vendor directories. |
| Who can publish | Start with first-party packages reviewed in the repo. | Add contributor intake once a maintainer can review source provenance, permission changes, updates, and removal requests. |
| Discovery interface | List skills by task in the repository catalog, with instructions for each supported agent. List plugin bundles in any supported native marketplaces. | Consider a website once users need discovery or documentation beyond what the client and README provide. |

Publishing an individual plugin to the public ChatGPT/Codex directory involves uploading a package and submitting it for review. Claude Code has its own directory submission process. Use the Git catalog to prove the install and update flow before deciding whether either public listing is worthwhile. [ChatGPT workspace import](https://learn.chatgpt.com/docs/enterprise/plugin-management), [OpenAI submission guide](https://developers.openai.com/plugins/deploy/submission), [Claude Code publishing guide](https://code.claude.com/docs/en/plugins/publish)
