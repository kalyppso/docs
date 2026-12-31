# KALYPSO docs

The documentation site for [KALYPSO](https://github.com/kalyppso/kalypso), built with [Mintlify](https://mintlify.com).

## Run it locally

You need Node 20 or newer.

```bash
npx mint dev --port 3333      # preview at http://localhost:3333
npx mint broken-links         # check internal links
```

## Layout

```
docs.json        site config: theme, colours, logo, navigation
index.mdx        introduction
get-started/     install and quickstart
concepts/        namespaces, sandboxes, gateway, rules, vault, agents, board, links, inbox, memory
guides/          playbooks, forks, terminal app, debugger, free model providers, Claude Code,
                 server mode, MCP and skills, servers, budgets
reference/       kx CLI, settings, data, architecture, security
changelog.mdx    release notes
logo/, favicon.png
```

To add a page, create the `.mdx` file and list it under `navigation` in `docs.json`.

## Writing

Plain and specific: what it does, how, the limits, the commands. Short sentences, sentence-case headings, no emoji. Check every command and setting name against the code in the main repository, and say what is not built yet.

## Deployment

The site is deployed by Mintlify's GitHub app. Once the app is connected to this repository in the Mintlify dashboard, every push to `main` publishes the site. Pull requests get a preview build.

## License

MIT, see [LICENSE](LICENSE). The free provider table in `guides/free-model-providers.mdx` is drawn from [Awesome Free AI APIs](https://github.com/RitOnchain/awesome-free-ai-apis) by @RitOnchain, CC BY 4.0.
