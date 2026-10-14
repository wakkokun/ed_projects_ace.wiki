# Creating Repository
Using linux Bash, git package, OpenSSH Client and GitHub.

* **Dependency Installing**
```bash
# Debian/Ubuntu
sudo apt update && sudo apt upgrade -y
sudo apt install -y git hub openssh-client xclip

# Fedora
sudo dnf update --refresh && sudo dnf upgrade -y
sudo dnf install -y git hub openssh-client xclip

# Arch Linux
sudo pacman -Syyu
sudo pacman -Sy --needed git hub openssh xclip
```

* **Editing local SSH Config**
```bash
ssh-keygen -t ed25519 -b 256
ssh-add ~/.ssh/id_ed25519
```

* **Adding key to GitHub Account**
```bash
xclip -sel clip < ~/.ssh/id_ed25519.pub
```
Then add it to your GitHub account settings by the SSH keys feature (It's recommended to use a name that describes the device assigned to that key).

* **Test SSH Connection**
```bash
ssh -T git@github.com

```

* **Create Repository**
```bash
git init example && cd example
echo "example" >> README.md
git branch -m main
git remote add origin https://github.com/someone/example.git
git add README.md
git commit -m "first commit"
hub create
git push -u origin HEAD
```

# Important Notes
Remember to replace the words *example* and *someone* by your repository name and GitHub username respectively.