# devtool_setup

Personal dotfiles + bootstrap scripts for setting up a macOS laptop.

## Layout

```
devtool_setup/
├── Brewfile              # brew formulae, casks, and VS Code extensions
├── install.sh            # set up a fresh machine: brew + apps + oh-my-zsh + plugins
├── apply-configs.sh      # copy configs from configs/ into ~ and ~/.config
├── snapshot.sh           # refresh this repo from current system state
└── configs/
    ├── zshrc             # → ~/.zshrc
    ├── zshrc.work        # sourced by ~/.zshrc.local on work machines only
    ├── zprofile          # → ~/.zprofile (puts Homebrew on PATH)
    ├── gitconfig         # → ~/.gitconfig
    ├── gitconfig.work    # included by ~/.gitconfig.local on work machines only
    ├── git_global_ignore # → ~/.config/git/ignore
    ├── starship.toml     # → ~/.config/starship.toml
    ├── nvim/init.lua     # → ~/.config/nvim/init.lua
    ├── ghostty/config    # → ~/.config/ghostty/config
    ├── fastfetch/        # → ~/.config/fastfetch/
    ├── vscode/settings.json  # → ~/Library/Application Support/Code/User/settings.json
    └── claude/           # → ~/.claude/ (settings.json, statusline-command.sh)
```

## Per-machine settings

Nothing machine-specific is tracked in this repo. `apply-configs.sh` prompts for
your git `user.name` / `user.email` and whether this is a work machine, then
generates two untracked files:

| File | Holds |
| --- | --- |
| `~/.gitconfig.local` | `[user]` identity; on work machines, `[include]` of `configs/gitconfig.work` |
| `~/.zshrc.local` | on work machines, `source` of `configs/zshrc.work` |

`configs/gitconfig` ends with `[include] path = ~/.gitconfig.local`, so identity
always wins over anything shared. Re-running `apply-configs.sh` leaves an existing
`~/.gitconfig.local` alone — **delete it and re-run to change identity.**

For unattended runs (agents, CI), skip the prompts with environment variables:

```sh
GIT_NAME="Ray Lu" GIT_EMAIL=me@example.com MACHINE=personal bash apply-configs.sh
```

`MACHINE` must be `work` or `personal`. All three are required together;
otherwise the script prompts.

The `.work` overlays carry Trend Micro settings: the `trend-ctcs` →
`git@github.com-emu:` URL rewrite, the `adc.github.trendmicro.com` credential
helper, and `GOPRIVATE`. The URL rewrite depends on the `github.com-emu` host
alias in the work `~/.ssh/config`; applying it on a personal machine would
silently break `trend-ctcs` clones, which is why it is opt-in per machine.

`configs/claude/settings.json` is the exception: it is applied on every machine
and points Claude Code at the Trend Micro AI endpoint. Its auth token is
replaced with `REPLACE_WITH_YOUR_TOKEN` by `snapshot.sh`. `apply-configs.sh`
keeps the token already in `~/.claude/settings.json`, so re-runs don't wipe it;
on a fresh machine you paste it in once (step 6 below).

## On a new laptop

These live outside this repo and have to be done by hand: **SSH keys**,
`~/.ssh/config`, `gh` auth, and for Claude Code the auth token, the MCP
servers, the claude.ai login, and the `smith` repo. Everything else is scripted.

Keep the same macOS username (`ray_lu`). Claude Code keys its memory folders by
absolute project path, and the status line command hardcodes `/Users/ray_lu`.

**0. Migrating? Export from the old laptop first.** Bundle what this repo does
not track — SSH keys, AWS and kube credentials, Claude Code memory, prompt
history and plans — into one encrypted archive. `age -p` prompts for a
passphrase; don't send the passphrase over the same channel as the file.

```sh
cd ~ && tar --exclude .ssh/agent --exclude '.ssh/_archive_*' -czf - \
  .claude/projects/*/memory .claude/history.jsonl .claude/plans \
  .ssh .aws/config .aws/credentials .kube/config \
  | age -p > ~/Desktop/migrate.tar.gz.age
```

To keep old sessions for `claude --resume`, replace `.claude/projects/*/memory`
with `.claude/projects` (adds the transcripts, ~80 MB).

Also export Raycast (Settings → Advanced → Export), then AirDrop both files to
the new laptop. Don't copy `~/.claude.json` or Keychain items: they hold this
machine's login state, and step 6 recreates them.

Don't run `snapshot.sh` on the old laptop after this. Casks for apps that were
installed outside brew would drop out of the Brewfile (see Notes).

**1. Clone over HTTPS.** The `origin` remote is SSH, but a fresh machine has no
keys yet, so an SSH clone fails. (macOS prompts to install the Xcode command
line tools if `git` is missing — accept.)

```sh
git clone https://github.com/uray-lu/devtool_setup.git ~/personal/devtool_setup
cd ~/personal/devtool_setup
```

**2. Install everything.** This is what puts `gh` on the machine, so it must
come before step 4.

```sh
bash install.sh
```

The `nordvpn` and `zoom` casks are pkg installers and ask for your password. If
an entry fails (for example, an app IT already installed), the script warns and
carries on with oh-my-zsh; fix it and re-run `brew bundle install`.

**3. SSH keys and `~/.ssh/config`.** When migrating, restore the archive from
step 0. This also puts back Claude Code memory and the AWS and kube configs.
Do it before the first `claude` start, or the restore overwrites the new
`history.jsonl`.

```sh
cd ~ && age -d ~/Downloads/migrate.tar.gz.age | tar -xzf -
ssh -T git@github.com
ssh -T git@github.com-emu    # work only
```

On a fresh machine, generate a key and add it to GitHub instead:

```sh
ssh-keygen -t ed25519 -C "your-email" -f ~/.ssh/id_rsa_personal
gh auth login    # or paste ~/.ssh/id_rsa_personal.pub into GitHub → Settings → SSH keys
```

Then write `~/.ssh/config`. On a **personal** machine that is all you need:

```
Host github.com
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_rsa_personal
```

A **work** machine also needs the `github.com-emu` alias, because
`configs/gitconfig.work` rewrites `trend-ctcs` URLs to it — without this block
those clones break:

```
Host github.com-emu
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_trend_emu
    IdentitiesOnly yes
```

Copy the matching private keys over, `chmod 600` them, and check with
`ssh -T git@github.com`.

**4. Log in to `gh`.** The credential helpers in `configs/gitconfig` shell out
to `gh auth git-credential`, so HTTPS operations fail until this is done. On a
work machine, log in with the EMU account. Do it before the first `claude`
start: one plugin comes from a private marketplace repo that Claude Code clones
with your git credentials.

```sh
gh auth login
```

**5. Apply configs.** Prompts for `user.name`, `user.email`, and whether this is
a work machine. Answer **n** on a personal machine. This also writes
`~/.zprofile` and the VS Code user settings.

```sh
bash apply-configs.sh
```

**6. Claude Code.** In this order:

1. Replace `REPLACE_WITH_YOUR_TOKEN` in `~/.claude/settings.json` with your
   auth token.
2. Open Obsidian once so the iCloud vault downloads. Then clone `smith` and run
   its setup. It symlinks `CLAUDE.md`, skills and agents into `~/.claude`, and
   links `~/ObsidianAsset` to the vault. If the vault isn't there yet it skips
   that link; re-run it once iCloud has synced.

   ```sh
   git clone https://github.com/ray-lu_tmemu/smith.git ~/smith
   bash ~/smith/setup.sh
   ```

3. Re-add the MCP servers. They live in `~/.claude.json`, which is not tracked.

   ```sh
   claude mcp add --scope user --transport http atlassian https://mcp.atlassian.com/v2/mcp
   (cd ~/.claude && claude mcp add jev -- npx -y @jkudish/jev-mcp)   # optional
   ```

4. Start `claude`. Run `/login` to sign in to claude.ai; that brings back the
   claude.ai connectors (Microsoft 365 is what the `daily-report` agent uses).
   Then run `/mcp` to authenticate Atlassian.
5. Plugins and marketplaces are listed in `settings.json`. Check `/plugin`
   shows them all installed; install any missing ones from there.

The status line command in `settings.json` hardcodes `/Users/ray_lu`, so it
needs editing if the new account has a different username.

**7. Verify.**

```sh
git var GIT_AUTHOR_IDENT                                  # this machine's identity
git ls-remote --get-url https://github.com/trend-ctcs/x   # personal: unchanged
                                                          # work: git@github.com-emu:...
```

In Claude Code, `/memory` should list the restored memory files and the status
line should render.

Open a new terminal — done.

## Not covered by this repo

Set these up by hand:

- **App Store** (signed in with your Apple ID): LINE, Keynote, Numbers, Pages,
  GarageBand, iMovie.
- **IT-managed apps** (work machine; from the IT image, Company Portal or
  Managed Software Center): Microsoft Office and Teams, OneDrive, Trend Micro
  Security, BIG-IP Edge Client, F5 Endpoint Inspector, Zero Trust Secure Access.
- **App settings that live in the app's own account or export**: Raycast
  (import the export from step 0), Logi Options+, Arc and Dia, Notion, NordVPN,
  Zoom, and `docker login`.
- **macOS system settings** (Dock, trackpad, keyboard, and so on).

## When you change a config on your current laptop

```sh
cd ~/personal/devtool_setup
bash snapshot.sh         # pulls latest configs + regenerates Brewfile
git add -A && git commit -m "update configs" && git push
```

Then on your other laptop: `git pull && bash apply-configs.sh`.

## Notes

- `apply-configs.sh` backs up any existing file as `<file>.bak-<timestamp>` before overwriting, so it's safe to re-run.
- `snapshot.sh` aborts if `~/.gitconfig` has grown a `[user]` section — usually from a stray `git config --global user.email ...`. Move it to `~/.gitconfig.local` and `git config --global --unset` it, or the next `apply-configs.sh` pushes that identity onto your other laptop.
- `snapshot.sh` regenerates the Brewfile from what brew manages, so a cask for an app you installed outside brew drops out. Adopt the app first with `brew install --cask --adopt <cask>`. That doesn't work for pkg casks such as `nordvpn` and `zoom`; re-add those lines by hand.
- SSH keys are NOT in this repo. Copy `~/.ssh/` manually or set up new keys per machine.
- oh-my-zsh itself is installed by `install.sh`; the zsh plugins (`zsh-autosuggestions`, `zsh-syntax-highlighting`, `zsh-completions`) are cloned into `$ZSH_CUSTOM/plugins/`.
- To put this on GitHub: `cd ~/personal/tool_setup && git init && gh repo create tool_setup --private --source=. --push`.
