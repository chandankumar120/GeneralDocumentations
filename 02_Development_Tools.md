# MacBook M5 - Development Tools

## Core Packages

```bash
brew install git php composer node mysql redis
brew install tmux htop jq
brew install fzf bat eza ripgrep tree
brew install wget curl ncdu watch yq
brew install zsh-autosuggestions zsh-syntax-highlighting
```

## Service Management

Start:

```bash
brew services start mysql
brew services start redis
```

List:

```bash
brew services list
```

Stop:

```bash
brew services stop mysql
brew services stop redis
```

## Git Setup

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

Verify:

```bash
git config --list
```