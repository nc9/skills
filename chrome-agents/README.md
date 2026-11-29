# chrome-agents

One dedicated Chrome per project, shared by you and your coding agents.

- **Separate logins:** each project has its own profile.
- **A fixed CDP port:** agents drive it with [agent-browser](https://www.npmjs.com/package/agent-browser), with no browser extension and no approval prompt.
- **A badged launcher:** the project's logo is overlaid on the Chrome icon, so the task switcher tells the browsers apart.
- **No focus stealing:** agents connect through a focus guard on the project port, so tabs open in the background and windows never jump over your work.
- **Launch without the CLI (macOS):** `Chrome (<project>)` apps in `~/Applications` show up in Spotlight and Raycast. Browser pickers like Velja list each project as its own browser.
- **Desktop aware (macOS):** `chrome-agents list` shows which desktop each browser is on against the one you set for it.

You sign in once; your agent reuses the session. Works on macOS, Linux and Windows.

```bash
chrome-agents list                # acme 9228 running, widget 9229 stopped, ...
ab acme tab list                  # agent-browser on acme's Chrome (starts it in the background if needed)
ab acme read                      # read the current page
```

| File | What |
|---|---|
| [SKILL.md](SKILL.md) | How agents use it: commands, rules, troubleshooting |
| [references/setup.md](references/setup.md) | Install (symlink the script), the `projects.json` registry, adding or removing a project, per-platform details, browser switchers |
| `scripts/chrome-agents` | The single management script (uv; aiohttp, Pillow, typer). Symlink it as `chrome-agents` and as `ab`. |

**Requirements:** Google Chrome (or Chromium on Linux), agent-browser and uv.
