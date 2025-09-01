# Onboarding Tools - Environment Setup Checklist 

## Core Tools Installation
- [ ] Install **Visual Studio Code**
  - Verify: `code --version`
- [ ] Install **.NET SDK (LTS)**
  - Verify: `dotnet --version`
- [ ] Install **Node.js (LTS)**
  - Verify: `node -v && npm -v`
- [ ] Install **Git**
  - Verify: `git --version`
- [ ] Install **Azure Data Studio**

---

## VS Code Configuration
- [ ] Install Extensions:
  - [ ] C# (OmniSharp)
  - [ ] ESLint
  - [ ] Prettier - Code Formatter
  - [ ] GitHub Copilot

---

## Terminal Basics
- [ ] Navigation
  - `pwd`, `ls`, `cd`, `cd ..`
- [ ] File Operations
  - `mkdir`, `cat`, `rm`, `rmdir`
- [ ] Aliases
    ```powershell
    Set-Alias ll Get-ChildItem
    Set-Alias gs git status
    ```

### Windows PowerShell Tips
- Create an empty file: `New-Item hello.txt -ItemType File`
  ```powershell
  Set-Alias ll Get-ChildItem
  Set-Alias gs git status
  ```

---

