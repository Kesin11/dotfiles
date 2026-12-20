# My dotfiles

## SETUP
### VSCode Remote Container or Codespaces
```bash
sh ~/dotfiles/install.sh
```

### macOS or WSL or desktop Linux
```bash
sh ~/dotfiles/install_for_desktop.sh

# Install homebrew or linuxbrew
bash ~/dotfiles/brew-install.sh
```

## Copilot skills

Install the skills as a plugin by adding `Kesin11/dotfiles` as a marketplace
in the GitHub Copilot app, then installing `dotfiles-skills`. In Copilot CLI:

```bash
copilot plugin marketplace add Kesin11/dotfiles
copilot plugin install dotfiles-skills@kesin11-dotfiles
```

Alternatively, install an individual skill with GitHub CLI:

```bash
gh skill install Kesin11/dotfiles oss-pr --allow-hidden-dirs --scope user
```

GitHub CLI uses the latest release by default, falling back to the default
branch when there is no release.
