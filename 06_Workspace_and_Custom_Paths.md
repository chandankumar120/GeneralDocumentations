# Workspace & Custom Paths

## Recommended Structure

```bash
mkdir -p ~/Projects
mkdir -p ~/Sites
mkdir -p ~/Workspace
mkdir -p ~/Temp
mkdir -p ~/Logs
mkdir -p ~/Scripts
mkdir -p ~/Certificates
mkdir -p ~/Library/Custom
```

## Custom Library Layout

```text
~/Library/Custom/
├── bin/
├── lib/
├── include/
├── tools/
└── pkgconfig/
```

Create:

```bash
mkdir -p ~/Library/Custom/bin
mkdir -p ~/Library/Custom/lib
mkdir -p ~/Library/Custom/include
mkdir -p ~/Library/Custom/tools
mkdir -p ~/Library/Custom/pkgconfig
```

## Permanent PATH Setup

Add to ~/.zshrc

```bash
export PATH="$HOME/Scripts:$PATH"
export PATH="$HOME/Library/Custom/bin:$PATH"
export PATH="$HOME/.local/bin:$PATH"
```

Reload:

```bash
source ~/.zshrc
```

## Environment Variables

```bash
export PROJECTS="$HOME/Projects"
export SITES="$HOME/Sites"
export WORKSPACE="$HOME/Workspace"
export TEMP_DIR="$HOME/Temp"
export CUSTOM_LIB="$HOME/Library/Custom"
```

## Library Variables

```bash
export LD_LIBRARY_PATH="$HOME/Library/Custom/lib:$LD_LIBRARY_PATH"
export CPATH="$HOME/Library/Custom/include:$CPATH"
export LIBRARY_PATH="$HOME/Library/Custom/lib:$LIBRARY_PATH"
export PKG_CONFIG_PATH="$HOME/Library/Custom/pkgconfig:$PKG_CONFIG_PATH"
```

## Temporary Files

Cleanup files older than 30 days:

```bash
find ~/Temp -type f -mtime +30 -delete
```

## Verify

```bash
echo $PATH
echo $PROJECTS
echo $CUSTOM_LIB

which php
which node
which git
```