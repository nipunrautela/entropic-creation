# Entropic Creation marketplace research

Reviewed December 12, 2026.

Start with a Git-backed catalog and one first-party, skills-only plugin. Use the agent that the first users already work in and test an install from the private GitHub repo before supporting another client. This tests the full distribution path with one package and gives Entropic Creation a concrete compatibility baseline.

## What the repository distributes

A marketplace manifest lists available plugins and where to fetch them. A plugin manifest describes a single package and gives it a stable identity. The package can contain **skills**, which give an agent reusable workflow instructions, and **MCP servers**, which expose tools or data. The Agent Plugins 1.0 specification defines a root `plugin.json`, `skills/`, and optional `mcp.json`. Codex and Copilot document support for that package format. Features such as hooks, custom agents, and client UI require separate compatibility checks. [Agent Plugins specification](https://agent-plugins.org/specification), [Compatible clients](https://agent-plugins.org/compatible-clients), [VS Code compatibility reference](https://code.visualstudio.com/docs/agents/reference/agent-plugin-reference)

## How clients discover the catalog

| Client | Repository catalog | Install and distribution path |
| --- | --- | --- |
| **Codex / ChatGPT desktop** | `.agents/plugins/marketplace.json`. An in-repo entry uses a `source` object with `source: "local"` and a `path`. OpenAI documents `policy.installation`, `policy.authentication`, and `category` for each entry. | Register the Git or local source with `codex plugin marketplace add`, then use the desktop Plugins Directory to install and test. The desktop app also documents a Claude-compatible catalog fallback. [OpenAI packaging guide](https://developers.openai.com/plugins/build/plugins) |
| **Claude Code** | `.claude-plugin/marketplace.json` with `name`, `owner`, and `plugins`. An in-repo entry can use a `./plugins/<id>` source string. An optional `.claude-plugin/plugin.json` in the package adds metadata and configuration. | Add the Git repository with `/plugin marketplace add`, then use `/plugin install <plugin>@<marketplace>`. For a private repo, the user's Git credentials need to work without an interactive prompt. [Marketplace reference](https://code.claude.com/docs/en/plugins/marketplace-reference), [Hosting and updates](https://code.claude.com/docs/en/plugins/host-marketplace), [Plugin manifest reference](https://code.claude.com/docs/en/plugins/manifest-reference) |
| **GitHub Copilot** | The CLI documents `.github/plugin/marketplace.json` and also looks for a Claude-style catalog. | Add the repo with `copilot plugin marketplace add`. In VS Code, add the source from **Agent Customizations → Browse → Configure Marketplaces**. Test the intended interface because VS Code's editor and in-session commands currently maintain separate inventories. [Copilot CLI reference](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-plugin-reference), [VS Code authoring reference](https://code.visualstudio.com/docs/agents/reference/agent-plugin-reference) |
| **Cursor** | `.cursor-plugin/marketplace.json` lists entries. Each package uses `.cursor-plugin/plugin.json` in the published template. | For private team distribution, a Teams or Enterprise admin can configure a team marketplace. Public discovery uses Cursor's marketplace submission process. [Cursor plugin template](https://github.com/cursor/plugin-template), [Team marketplaces](https://cursor.com/changelog/2-6), [Public marketplace](https://prod.cursor.com/blog/marketplace) |

Use a full Git repository source for plugins stored alongside the catalog. Both Codex and Claude Code resolve `./plugins/<id>` from the marketplace root. With Claude Code, adding only a hosted `marketplace.json` downloads the catalog alone, so each entry needs a separately fetchable source. [OpenAI marketplace metadata](https://developers.openai.com/plugins/build/plugins#marketplace-metadata), [Claude Code hosting guide](https://code.claude.com/docs/en/plugins/host-marketplace#avoid-relative-path-entries-in-a-url-hosted-marketplace)

## Proposed repository structure

The example assumes a Codex pilot and uses `release-notes` as an illustrative plugin ID. For a Claude Code pilot, use the Claude catalog and package manifest described above. For dual support, both catalogs can reference the same plugin directory while the skills live in one place.

```text
entropic-creation/
├── README.md
├── catalog.json
├── docs/
│   └── marketplace-research.md
├── .agents/
│   └── plugins/
│       └── marketplace.json
└── plugins/
    └── release-notes/
        ├── plugin.json
        ├── README.md
        └── skills/
            └── release-notes/
                └── SKILL.md
```

Use `entropic-creation` as the marketplace ID and **Entropic Creation** as its display name where supported. Give each plugin a stable ID that matches its package manifest and marketplace entry. The plugin README should describe its purpose, supported client and version, setup, example usage, and what data or permissions it needs. Give each package its own version and record changes that affect users.

Store first-party packages under `plugins/` so a catalog change and its package can be reviewed together. When a plugin has its own maintainers or release schedule, a separate repository makes sense. For reviewed external sources, prefer a full commit SHA where the client supports it so users fetch the revision you reviewed. Keep one native catalog by hand during the pilot. If multiple catalogs later repeat the same entries and metadata, generate the repeated fields from a shared inventory and validate the resulting files for each client. [OpenAI marketplace metadata](https://developers.openai.com/plugins/build/plugins#marketplace-metadata), [Claude Code source types](https://code.claude.com/docs/en/plugins/marketplace-reference#plugin-sources)

## Pilot and release process

1. **Package one workflow.** Write a skill with a clear trigger and a representative example. A release-notes skill could take a known Git commit range and produce a Markdown draft for the user to review. This is enough to exercise discovery, installation, and invocation before introducing servers or hooks.
2. **Add and validate the first catalog.** Check JSON, unique IDs, matching manifest names, existing package paths, and skill frontmatter. Validate portable manifests against their declared schema. For Claude Code, run `claude plugin validate .` from the marketplace root and validate the package directory separately. [Agent Plugins schemas](https://agent-plugins.org/schemas), [Claude Code validation](https://code.claude.com/docs/en/plugins/create-marketplace)
3. **Test the path users will take.** Use a clean client profile or test user with read access to the private repo. Register `nipunrautela/entropic-creation`, confirm the plugin shows up, install it, and run the sample task. Repeat through the Git source even if a local path works. Then test a versioned update and verify that disabling or uninstalling removes the skill from the active session after any required reload.
4. **Version and document releases.** Start with `0.1.0` and bump the package version when shipping a change. Claude Code uses an explicit package version to decide when to replace a cached Git-backed install. For Codex, `codex plugin marketplace upgrade entropic-creation` refreshes the marketplace. Test whether an installed copy picks up the change in the supported client. If a release needs to be reversed, restore the last working package contents under a new version and check that the update reaches an existing install. [Claude Code release behavior](https://code.claude.com/docs/en/plugins/host-marketplace#release-a-new-version), [Codex marketplace commands](https://developers.openai.com/plugins/build/plugins#add-a-marketplace-from-the-cli)
5. **Review what the package can do.** If later plugins add hooks, local executables, or MCP connections, review the code and dependencies, document external services and scopes, and explain which tools can change data. Keep credentials out of source control. If outside contributions are accepted, use a restricted workflow for manifest checks and reserve tests that run submitted plugin code for an isolated environment without credentials. [VS Code plugin guidance](https://code.visualstudio.com/docs/agent-customization/agent-plugins), [GitHub Actions secure use](https://docs.github.com/en/actions/reference/security/secure-use)

Once the pilot package and the matching catalog are committed, use the commands for the selected client. For Codex, register with `codex plugin marketplace add nipunrautela/entropic-creation` and select **Entropic Creation** in the desktop Plugins Directory. For Claude Code, run `claude plugin marketplace add nipunrautela/entropic-creation` followed by `claude plugin install release-notes@entropic-creation`. [Codex marketplace commands](https://developers.openai.com/plugins/build/plugins#add-a-marketplace-from-the-cli), [Claude Code publishing guide](https://code.claude.com/docs/en/plugins/publish#tell-users-how-to-install)

## Distribution decisions

| Decision | Practical starting point | When to expand |
| --- | --- | --- |
| First client | Pick the client you use day to day. If that is Codex, use its native catalog and an Agent Plugins 1.0 package. | Add a second client once a real user needs it and can test installs and updates. |
| Audience | Keep the repo private for the pilot and grant testers GitHub read access. | For centrally managed ChatGPT distribution, an admin can authorize GitHub access and configure marketplace sync and plugin availability. For public discovery, choose between sharing the Git catalog and submitting individual plugins to vendor directories. |
| Who can publish | Start with first-party packages reviewed in the repo. | Add contributor intake once a maintainer can review source provenance, permission changes, updates, and removal requests. |
| Discovery interface | Use the agent's native plugin browser and the repository README. | Consider a website once users need discovery or documentation beyond what the client and README provide. |

Publishing an individual plugin to the public ChatGPT/Codex directory involves uploading a package and submitting it for review. Claude Code has its own directory submission process. Use the Git catalog to prove the install and update flow before deciding whether either public listing is worthwhile. [ChatGPT workspace import](https://learn.chatgpt.com/docs/enterprise/plugin-management), [OpenAI submission guide](https://developers.openai.com/plugins/deploy/submission), [Claude Code publishing guide](https://code.claude.com/docs/en/plugins/publish)
