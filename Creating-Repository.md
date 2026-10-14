# Creating Repository
Using linux Bash, git package, OpenSSH Client and GitHub.

* **Dependency Installing**
```bash
# Debian/Ubuntu
sudo apt update && sudo apt upgrade -y
sudo apt install -y git openssh-client

# Fedora
sudo dnf update --refresh && sudo dnf upgrade -y
sudo dnf install -y git openssh-client

# Arch Linux
sudo pacman -Syyu
sudo pacman -Sy --needed git openssh
```

* **Editing local SSH Config**
```bash
ssh-keygen -t ed25519 -b 256
ssh-add ~/.ssh/id_ed25519

* **Adding key to GitHub Account**
```bash

```

* **Create Repository**
```bash
mkdir example && cd example
echo "example" >> README.md
git init
git remote add https://github.com/someone/example.git
git add README.md
git commit -m "first commit"
```