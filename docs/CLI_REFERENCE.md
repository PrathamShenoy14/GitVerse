# GitVerse CLI Reference

## Synopsis
`gitverse [flags] [username]`

`gitverse completion <bash|zsh|fish|powershell>`

## Flags
* `--all`: Print the complete catalog including retired and internal badges.
* `--json`: Output raw structured JSON for automated pipelines.
* `--no-color`: Output plain text without colors (also honours the `NO_COLOR` environment variable).
* `--version`: Print the version.
* `--help`: Display help documentation.

## Shell completion

`gitverse completion <shell>` prints a completion script to stdout covering the flags, the `completion` subcommand and the shell names; an unsupported shell exits with status 1 and an error on stderr.

### Bash

```bash
# Current session
source <(gitverse completion bash)

# Persist
echo 'source <(gitverse completion bash)' >> ~/.bashrc
```

### Zsh

Requires `compinit` to be enabled. Install the script, then restart the shell:

```zsh
gitverse completion zsh > "${fpath[1]}/_gitverse"
```

Alternatively, add this to `~/.zshrc` after `compinit`:

```zsh
source <(gitverse completion zsh)
```

### Fish

```fish
gitverse completion fish > ~/.config/fish/completions/gitverse.fish
```

### PowerShell

```powershell
# Current session
gitverse completion powershell | Out-String | Invoke-Expression

# Persist
Add-Content $PROFILE 'gitverse completion powershell | Out-String | Invoke-Expression'
```
