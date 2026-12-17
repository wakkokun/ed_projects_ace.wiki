# 1. Install Dependencies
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

# 2. Log into GitHub
```bash
gh auth login
```

# 3. Create Repository
```bash
cd ed_projects_ace && git init
echo "# ed_projects_ace" >> README.md
git branch -m main
git add README.md
git commit -m "first commit"
gh repo create ed_projects_ace --public
git push -u origin main
```

# 4. **Clone Repository**
```bash
git clone https://github.com/wakkokun/ed_projects_ace.git
```
