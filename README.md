# Git + GitHub Setup Guide (Windows, macOS, Linux)

A clean, end-to-end guide for setting up Git, SSH keys, GitHub access, and handling custom SSH hosts — for contributors working across Windows, macOS, and Linux.

---

## 🚀 Overview

This documentation covers:

* Installing Git
* Setting up SSH keys
* Configuring SSH for multiple GitHub accounts or custom host aliases
* Testing SSH connections
* Common troubleshooting commands
* Windows-specific setup (Git Bash + OpenSSH)

---

## 🧰 1. Install Git

### **Windows**

1. Download Git for Windows: [https://git-scm.com/download/win](https://git-scm.com/download/win)
2. During installation:

   * Select **Git Bash**
   * Choose **Use bundled OpenSSH**
   * Select **Checkout Windows-style, commit Unix-style line endings** (recommended)
   * Enable **Git Credential Manager** if you also use HTTPS

### **macOS**

```bash
git --version
```

If missing:

```bash
brew install git
```

### **Linux (Ubuntu/Debian)**

```bash
sudo apt update
sudo apt install git
```

---

## 🔑 2. Generate SSH Key

You may want separate keys for different GitHub accounts.

### **macOS & Linux**

```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
```

Save as:

```
~/.ssh/id_ed25519
```

(or a custom name for multiple accounts)

### **Windows (Git Bash)**

Run inside **Git Bash**:

```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
```

Keys will be stored under:

```
C:/Users/<your-username>/.ssh/
```

---

## 🔧 3. Add SSH Key to ssh-agent

### **macOS & Linux**

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

### **Windows (Git Bash)**

```bash
eval $(ssh-agent -s)
ssh-add ~/.ssh/id_ed25519
```

If using a custom key name:

```bash
ssh-add ~/.ssh/<custom-key-name>
```

---

## ☁️ 4. Add Public Key to GitHub

Copy the public key:

```bash
cat ~/.ssh/id_ed25519.pub
```

Windows:

```bash
cat /c/Users/<your-username>/.ssh/id_ed25519.pub
```

Go to:
**GitHub → Settings → SSH and GPG Keys → New SSH key**
Paste the key.

---

## 🏷️ 5. Configure SSH for Multiple GitHub Accounts

Create (or edit) your SSH config file:

```bash
nano ~/.ssh/config
```

Add an entry:

```text
Host github.com-personal
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_personal
    IdentitiesOnly yes

Host github.com-work
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_work
    IdentitiesOnly yes
```

Example remote usage:

```bash
git remote set-url origin git@github.com-personal:username/repo.git
```

---

## 🧪 6. Test SSH Connection

Example with custom alias:

```bash
ssh -T git@github.com-personal
```

You may see:

```
The authenticity of host 'github.com (20.xxx.xxx.xxx)' can't be established.
Are you sure you want to continue connecting (yes/no)?
```

Type:

```
yes
```

Expected success message:

```
Hi username! You've successfully authenticated...
```

---

## 🔍 7. Troubleshooting

### **Check available SSH keys:**

```bash
ssh-add -l
```

### **List all keys (macOS/Linux):**

```bash
ls ~/.ssh
```

### **Windows:**

```bash
ls /c/Users/<your-username>/.ssh
```

### **Verbose SSH debugging:**

```bash
ssh -vvv git@github.com-personal
```

### **Remove conflicting SSH key:**

```bash
ssh-add -d ~/.ssh/old_key
```

---

## 📂 Example: Using a Custom Host for Git Operations

If you configured:

```
Host github.com-suarej
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_suarej
```

Clone using:

```bash
git clone git@github.com-suarej:owner/repo.git
```

Push / pull:

```bash
git push origin main
git pull origin main
```

---

## 🧹 Optional: Rename GitHub Web Editor Branch (browser-based contribution)

When editing a file directly on GitHub, GitHub creates a branch named `patch-1`, `patch-2`, etc.

You can rename it:

1. Go to the **Pull Request** page.
2. Click the branch name dropdown (`patch-1`).
3. Rename it to something meaningful.

---

## 🎉 You're Ready!

You now have:

* Git installed
* SSH keys generated
* SSH agent configured
* GitHub access working
* Custom host aliases setup
* Windows/macOS/Linux compatibility

This guide is safe to publish in any GitHub repository and works for all contributors.

For improvements or corrections, feel free to open a PR! 🙌
