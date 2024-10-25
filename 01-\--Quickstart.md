To get started, you can do as follow.

```bash
$ brew install iterm2 tmux neovim oh-my-zsh prettier ripgrep stow

$ git clone https://github.com/Xavier-IV/dev.zafranudin.dotfiles.git ~/.dotfiles

$ (cd ~/.dotfiles && stow .)
```

This will install all the required dependencies.

# Tmux

```bash
$ git clone https://github.com/tmux-plugins/tpm ~/.tmux/plugins/tpm

$ tmux
# Hit 
#  [Ctrl + B] I 
# to install tmux plugins
```