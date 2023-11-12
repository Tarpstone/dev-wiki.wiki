## Useful for ~/.zshrc

```bash
######################
### terminal tools ###
######################

# https://starship.rs/
eval "$(starship init zsh)"

# https://github.com/cantino/mcfly
eval "$(mcfly init zsh)"

# https://github.com/lsd-rs/lsd
alias ls=lsd

# https://github.com/sharkdp/bat
# no pagination, line numbers removed
alias cat='bat --paging=never'

# https://github.com/muesli/duf
alias df=duf

# https://github.com/BurntSushi/ripgrep
alias grep=rg

# https://github.com/dalance/procs
alias ps=procs

######################
### language tools ###
######################

# nvm
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"  # This loads nvm
[ -s "$NVM_DIR/bash_completion" ] && \. "$NVM_DIR/bash_completion"

# rtx
eval "$(~/.local/share/rtx/bin/rtx activate -s zsh)"

# bun completions
[ -s "~/.bun/_bun" ] && source "~/.bun/_bun"

# bun
export BUN_INSTALL="$HOME/.bun"
export PATH="$BUN_INSTALL/bin:$PATH"
```

## Useful for ~/.config/kitty/kitty.conf
```bash
# my go-to
font_family        IBM Plex Mono
font_size          16
cursor_shape       block
shell_integration  no-cursor
editor             nano
```
