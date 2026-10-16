# Creating Repository
This tutorial will use Linux Bash and git package. However, you can use any other command line interface compatible with the Git tool, if you don't mind searching about the dependency installing process for this tutorial.

## 1. **Dependency Installing**
```bash
# Debian/Ubuntu
sudo apt update && sudo apt upgrade -y
sudo apt install -y git

# Fedora
sudo dnf update --refresh && sudo dnf upgrade -y
sudo dnf install -y git

# Arch Linux
sudo pacman -Syyu
sudo pacman -Sy --needed git
```

## 2. **Clone Repository**
```bash
git clone https://github.com/someone/example.git
```

# Important Notes
Remember to replace the words *example* and *someone* the repository name and it's owner username respectively.