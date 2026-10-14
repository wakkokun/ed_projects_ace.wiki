# Creating Repository
Using linux Bash, git package, OpenSSH Client and GitHub.

* **Dependency Installing**
```bash
# Debian/Ubuntu
sudo apt update && sudo apt upgrade -y
sudo apt install -y git gh

# Fedora
sudo dnf update --refresh && sudo dnf upgrade -y
sudo dnf install -y git gh

# Arch Linux
sudo pacman -Syyu
sudo pacman -Sy --needed git gh
```

* **Loggging in to GitHub**
```bash
gh auth login
```
Then you should follow the steps of the assistant and specify the use of HTTPS protocol (this will ask to open a link with a web browser and put a code shown in the command line).

* **Create Repository**
```bash
cd example && git init
echo "example" >> README.md
git branch -m main
git add README.md
git commit -m "first commit"
gh repo create example --public --source=.
git push -u origin main
```

# Important Notes
Remember to replace the word *example* by your repository name.