# chrome-agents setup

**Needs:** Google Chrome (or Chromium on Linux), [agent-browser](https://www.npmjs.com/package/agent-browser) (`npm i -g agent-browser`) and [uv](https://docs.astral.sh/uv/). The management script is a uv script, and its dependencies (aiohttp, Pillow, typer) install on first run.

## Install (symlink the script)

macOS and Linux:
```bash
mkdir -p ~/ChromeAgents/bin
ln -sf "<skill dir>/scripts/chrome-agents" ~/ChromeAgents/bin/chrome-agents
ln -sf "<skill dir>/scripts/chrome-agents" ~/ChromeAgents/bin/ab     # same script: invoked as `ab` it drives agent-browser
export PATH="$HOME/ChromeAgents/bin:$PATH"                           # add to your shell profile
```

Windows (PowerShell): `uv run "<skill dir>\scripts\chrome-agents" list`, and `... chrome-agents ab <project> <args>` stands in for `ab`. A symlink (`New-Item -ItemType SymbolicLink`) needs Developer Mode or an admin shell.

`CHROME_AGENTS_HOME` overrides `~/ChromeAgents`. `CHROME_AGENTS_CHROME` overrides the Chrome binary path.

## Registry

`~/ChromeAgents/projects.json` gives each project a unique port. Keep away from 9222, which a main Chrome may use.

```json
{
  "projects": {
    "acme":   {"port": 9228, "account": "you@acme.com",   "repos": ["~/Projects/acme"],   "desktop": 2},
    "widget": {"port": 9229, "account": "you@widget.dev", "repos": ["~/Projects/widget"], "desktop": 3}
  }
}
```

`desktop` is optional, and macOS only: the Mission Control desktop the browser lives on (see "Desktops" below).

## Add a project

1. **Registry:** add it to `projects.json`.
2. **Logo:** put a square logo at `~/ChromeAgents/icons/logo-<project>.png` (512px PNG is ideal). For an SVG: `rsvg-convert -w 512 -h 512 logo.svg -o ~/ChromeAgents/icons/logo-<project>.png`.
3. **Profile, icon and launcher:**
   ```bash
   chrome-agents profiles                          # your main Chrome's profile folders: name and account per folder
   chrome-agents setup acme                        # fresh profile
   chrome-agents setup acme --from "<a folder from 'profiles'>"   # copy bookmarks, settings, installed extensions
   ```
   - A copied profile keeps its extensions installed but disabled (they need **Repair**).
   - **Logins never carry over.**
   - **Account bookmarks don't come with the copy:** Chrome drops the bookmarks stored for a signed-in Chrome account. Once the browser runs, `chrome-agents bookmarks acme --from "<the same folder>"` re-creates them, plus any local ones missing, in a background tab. It skips bookmarks already there, so it's safe to re-run.
   - Copying a profile that's open may skip a few changing files, which is harmless.
4. **Start it:** `chrome-agents start acme`. It opens in the background. On macOS, `--when-on-desktop` waits until you switch to the project's desktop and opens it there.
5. **First run, by the user:**
   - open the window;
   - click **Repair** on any disabled extensions (`chrome://extensions`);
   - approve the password manager's browser connection if asked;
   - sign in to the project's accounts once.
6. **Check:** `chrome-agents list` shows it `running`, and `ab acme tab list` lists its tabs.

`chrome-agents icon <project>` rebuilds and re-applies the badge after a logo change.

**Launch without the CLI (macOS):** `setup` also puts a badged `Chrome (<project>).app` in `~/Applications/Chrome Agents/`.
- **Clicking it** (Spotlight, Raycast, Alfred) starts the project's browser if needed and brings it to the front.
- **Browser pickers:** it registers as an http/https browser with its own bundle id, so pickers (Velja, Choosy, the system's default-browser setting) list each project as a separate browser. A link sent to it opens in that project's Chrome.
- **Why it's needed:** pickers can't tell the Chrome copies apart, because they share Chrome's bundle id and pickers only read profiles from Chrome's standard folder. Velja may need *More › Reset Access* to see `~/Applications`.
- **Rebuild:** `chrome-agents launchers` re-creates them all, e.g. after moving the script.
- **Don't click the badged copy in `apps/` itself:** launched without its arguments, Chrome opens its default profile.

## How it works, per platform

**Focus guard (all platforms):** Chrome listens on an internal port (project port + 10000). The project port is a small CDP proxy, run by `chrome-agents guard`, which `start` launches in the background. It forwards everything except the two calls that raise the window and steal keyboard focus (`Page.bringToFront`, `Target.activateTarget`), which get an empty success, and it forces `Target.createTarget` into the background. So any agent, through any CDP client, can switch and open tabs without interrupting the user. A Chrome that was started without the guard must be quit once so `start` can relaunch it behind the guard.

**All platforms:** Chrome 136+ refuses `--remote-debugging-port` on its default profile folder. A dedicated `--user-data-dir` serves CDP with no prompt, so agents can work unattended. One instance per project also keeps logins apart: profile windows inside one Chrome process share a CDP endpoint, so an agent would see every account.

| | Badge in the task switcher | Launch | Updates |
|---|---|---|---|
| **macOS** | Each project runs from `~/ChromeAgents/apps/Chrome <project>.app`: an **APFS clone** of Chrome.app (instant, no extra disk) with a Finder custom icon. | `open -g` (background, no focus steal) | Chrome's updater only updates `/Applications`. `start` re-clones a stopped copy that's behind; a running copy updates on its next launch. |
| **Linux** | A `~/.local/share/applications/chrome-agents-<project>.desktop` launcher with the badged icon. The browser runs with `--class=chrome-agents-<project>`, so the dock and Alt-Tab group and badge it separately. | detached process | Uses the system Chrome binary, so the normal package updates apply. |
| **Windows** | A Start-menu shortcut "Chrome (<project>)" with the badged `.ico`. The taskbar may still group it with Chrome. | detached process | Uses the installed `chrome.exe`, so the normal updates apply. |

**macOS notes:**
- A wrapper whose `Contents` is a symlink launches as the real Chrome, so it can't carry a badge. That's why the copies are clones.
- The custom icon breaks the copy's static code seal; the vendor-signed executable and its Team ID are unchanged. Check that your password manager's browser integration still connects in each new copy.

## Desktops (macOS)

If you keep each project on its own Mission Control desktop, set `desktop` per project in `projects.json`.

- `chrome-agents list` shows the desktop each running browser's windows are on, and flags one that's elsewhere: `4 (belongs on 2)`.
- After `start` launches a stopped browser, it warns if the windows opened on another desktop.
- The focus guard turns every agent request for a new window into a background tab in an existing window. A new window would otherwise open on whatever desktop you're looking at.

What it can't do: macOS gives no supported way to move another app's window to a desktop (it needs SIP disabled), and Dock "Assign To" works per app bundle ID, which every Chrome copy shares. Session restore puts a freshly launched browser on the desktop you're on. So drag it to its desktop once, in Mission Control, and it stays there while it runs. Nothing in chrome-agents quits a running browser.

Detection reads window positions through the private SkyLight framework, read-only. If that ever fails, the column shows `-` and nothing else changes.

## Browser switchers

Point a switcher that can load profiles from custom folders (e.g. Velja on macOS) at `~/ChromeAgents`. Each project folder is a user-data-dir, with its profile in `Default`.

## Start at login (optional)

`chrome-agents start <project>` is idempotent. To start a browser at login, run it from a macOS LaunchAgent (`RunAtLoad`), a Linux XDG autostart `.desktop` file or a systemd user unit, or a Windows Startup-folder shortcut.

## Remove a project

1. Quit its window.
2. Delete its launcher (macOS: `apps/Chrome <project>.app`; Linux: the `.desktop` file; Windows: the Start-menu shortcut) and its profile folder `~/ChromeAgents/<project>/`. The profile folder holds that project's logins, so be sure before deleting it.
3. Remove its line from `projects.json`.
