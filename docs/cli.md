---
sidebar_position: 8
---

# Command line reference

The Rojo command line interface (CLI) can build a place, sync files into Studio, or generate a sourcemap for your editor. If you haven't installed the CLI yet, see [Installation](./getting-started/installation.mdx).

Check which version your terminal is running. Use `--help` after a command to see the options available in that version.

```sh
rojo --version
rojo --help
rojo build --help
```

## Start a project with `rojo init`

For a new place, run these commands from the folder where you keep your projects.

```sh
rojo init my-game
cd my-game
```

Rojo creates a place project by default and tries to initialize a Git repository if Git is installed. Pass `--skip-git` to skip that step.

Use `--kind model` or `--kind plugin` to start from a different template. If you already have a project, skip this step and open a terminal in the folder containing your project file.

## Choose the project

When you run `rojo build` or `rojo serve` in a directory with a `default.project.json`, you can omit the project path. If you keep multiple places in the same repository, pass the [project file](./project-format.md) explicitly. For example, if your lobby and arena have separate project files, you can build one without touching the other.

```sh
rojo build lobby.project.json -o lobby.rbxl
rojo build arena.project.json -o arena.rbxl
```

Quote paths that contain spaces, such as `"test places/lobby.project.json"`.

## Build a file with `rojo build`

Use `-o` to choose the output file. For a place project, this command creates a local file you can open in Studio.

```sh
rojo build -o game.rbxl
```

Choose the extension that matches your project and the file format you need.

| Project | Binary | XML |
| --- | --- | --- |
| Place | `.rbxl` | `.rbxlx` |
| Model | `.rbxm` | `.rbxmx` |

Add `--watch` to rebuild the file when your source files change. Keep the output outside any directory mapped into your game. To see changes directly in an open Studio session, use `rojo serve`.

## Connect Studio with `rojo serve`

Start a live sync server and leave the terminal open.

```sh
rojo serve
```

Open the Rojo plugin in Studio. Check the place you're editing, match the address and port to the terminal output, then click **Connect**. Review any proposed changes before accepting them. Press **Ctrl+C** in the terminal to stop the server.

The default port is `34872`. If another session is using that port, start the second server on a different port and enter that port in the plugin.

```sh
rojo serve --port 34873
```

The `--port` option takes precedence over `servePort` in the project file. For a walkthrough, see [Creating a New Game](./getting-started/new-game.mdx).

## Generate a sourcemap with `rojo sourcemap`

A sourcemap tells tools such as a Luau language server where files in your project appear in the Roblox instance tree. Generate it from the same project file you use for live sync.

```sh
rojo sourcemap default.project.json -o sourcemap.json
```

By default, Rojo includes scripts and their ancestors. Add `--include-non-scripts` if your tool needs the whole instance tree.

If your editor already runs Rojo to generate a sourcemap, let it manage that file. Otherwise, add `--watch` to keep the map up to date as you work.

## Bring Studio changes back with `rojo syncback`

Rojo 7.7 and later can write changes from a saved place or model into your project files. Commit or back up your work first. Try this on a copy of your project with a matching place file.

For example, save a copy of your place as `edited.rbxl` next to `default.project.json`. Preview the changes from that directory first.

```sh
rojo syncback default.project.json --input edited.rbxl --dry-run --list
```

With `--dry-run`, Rojo leaves your files unchanged. The `--list` flag shows which paths Rojo would write or remove. If those paths look right, run the command again without the flags and confirm when prompted.

```sh
rojo syncback default.project.json --input edited.rbxl
```

The project file controls where Rojo writes instances. Review the diff and any new files before starting another live sync session.

## Other commands

| Command | Use it to |
| --- | --- |
| `rojo plugin install` | Install or update the Rojo plugin for Studio. |
| `rojo fmt-project --help` | Check the options for formatting a project file. |
| `rojo upload --help` | Check upload options for your version before publishing to Roblox. |
| `rojo doc` | Open the Rojo documentation in your browser. |
