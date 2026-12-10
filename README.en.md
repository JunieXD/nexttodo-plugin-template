# NextTodo plugin template

[简体中文](README.md)

A start for writing [NextTodo](https://github.com/JunieXD/NextTodo) plugins with TypeScript and Vite. It is a plugin itself, "Due today": a page listing the tasks due today or overdue.

`README.md` goes into the plugin's package and shows in its details in NextTodo: once your plugin is written, put its introduction there.

## Getting started

1. On GitHub, click "Use this template" to make your own repository, and clone it.
2. Edit `plugin.json`: the name, description, author, categories, permissions and pages. VS Code suggests and checks its fields.
3. `npm install`, then `npm run build`, which makes `dist/plugin.zip`.
4. In NextTodo, pick it in Settings → Plugins → Add plugin → Install from file to see it. After changing the code, build and install from the file again.

The page is `index.html` and `src/`. Build the interface with the components NextTodo puts in the page (`<nt-button>`, `<nt-row>`, `<nt-task>` and others) and the theme variables starting with `--nt-`: it then follows NextTodo's theme, light or dark and text size.

## Releasing

1. Change `version` in `plugin.json` and commit.
2. Tag and push; the tag's message is what's new: `git tag -a v1.0.1 -m "Fixed …"`, `git push origin v1.0.1`.
3. GitHub Actions checks it and makes a Release with `plugin.zip`. Anyone can then install it by pasting the repository's address in Add plugin, and it updates itself daily.
4. To be on the community list, open a PR to [nexttodo-plugins](https://github.com/JunieXD/nexttodo-plugins).

## Commands

| Command | What it does |
|---|---|
| `npm run build` | Checks the types and makes `dist/plugin.zip` |
| `npm run check` | Checks the package; with `-- --strict` it also fails on what goes against the rules for plugins, as the community list checks |
