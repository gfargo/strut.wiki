# Installation

Install strut on macOS or Linux with a single command. No build step — it's a pure bash application that clones from git and symlinks to your PATH.

## Quick Install

```bash
curl -fsSL https://raw.githubusercontent.com/gfargo/strut/main/install.sh | bash
```

This clones strut to `~/.strut` and symlinks the `strut` binary to your PATH.

## Manual Install

```bash
git clone https://github.com/gfargo/strut.git ~/.strut
export PATH="$HOME/.strut:$PATH"
```

Add the PATH export to your shell profile (`~/.bashrc`, `~/.zshrc`, etc.) to persist it.

## Environment Variables

The installer respects these environment variables:

| Variable | Default | Description |
|----------|---------|-------------|
| `STRUT_HOME` | `~/.strut` | Installation directory |
| `STRUT_REPO` | `https://github.com/gfargo/strut.git` | Git repository URL |
| `STRUT_BRANCH` | `main` | Branch to install from |

## Upgrade

```bash
# Using the CLI
strut upgrade

# Or re-run the installer
curl -fsSL https://raw.githubusercontent.com/gfargo/strut/main/install.sh | bash
```

Both methods pull the latest from the configured branch and preserve your project files.

## Upgrade Details (since v0.29.0)

`strut upgrade` is install-method-aware. It detects how strut was installed and uses the appropriate mechanism:

| Install method | Upgrade behavior |
|----------------|-----------------|
| git (default) | `git pull` on `STRUT_HOME` |
| Homebrew | `brew upgrade gfargo/tap/strut` |
| Unknown | Prints guidance to re-run the installer |

### Homebrew Tap

```bash
brew install gfargo/tap/strut
```

After installing via Homebrew, `strut upgrade` delegates to `brew upgrade` automatically.

### Suppressing the Update Check

strut checks for new versions on every invocation (once per 24 hours). To silence the nag:

```bash
export STRUT_NO_UPDATE_CHECK=1
```

Or pass the variable inline: `STRUT_NO_UPDATE_CHECK=1 strut my-stack deploy --env prod`.

## Uninstall

```bash
curl -fsSL https://raw.githubusercontent.com/gfargo/strut/main/install.sh | bash -s -- --uninstall
```

This removes the symlink and deletes `~/.strut`. Your project directories (stacks, configs, env files) are not touched.

## Symlink Behavior

The installer creates a symlink to the `strut` binary:
- If `/usr/local/bin` is writable → symlinks there
- Otherwise → symlinks to `~/.local/bin` (and reminds you to add it to PATH)

## AI Agent Skills

strut ships with Kiro skills for operational workflows. After installation:

```bash
# Copy skills to your project
cp -r ~/.strut/.kiro/skills/ <your-project>/.kiro/skills/strut/

# Or symlink (auto-updates with strut upgrade)
mkdir -p <your-project>/.kiro/skills
ln -s ~/.strut/.kiro/skills <your-project>/.kiro/skills/strut
```

Use `--no-skills` to suppress the skills notice during install:
```bash
curl -fsSL https://raw.githubusercontent.com/gfargo/strut/main/install.sh | bash -s -- --no-skills
```

## Prerequisites

- **git** — required for installation and VPS operations
- **Docker** + **Docker Compose** — required on any machine running stacks
- **bash** 4+ — strut is a bash application
- **shellcheck** + **bats-core** — optional, for development/testing

## Supported Platforms

- macOS (Intel and Apple Silicon)
- Linux (Ubuntu, Debian, and other distributions with bash 4+)
