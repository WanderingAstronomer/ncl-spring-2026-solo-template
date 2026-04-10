# NCL Spring 2026 Solo — Starter Template

A ready-to-use workspace template for the **National Cyber League (NCL) Spring 2026 Solo Game**. Clone it, bootstrap the environment, and start solving challenges immediately.

---

## What's Included

- Pre-organized category folders matching every NCL category
- `CHALLENGE_TEMPLATE.md` — standardized write-up format
- `CATEGORY_REFERENCE.md` — tool references and tips for every category
- `requirements.txt` + `setup_env.sh` — one-command Python venv bootstrap with 60+ CTF tools pre-listed
- `.github/copilot-instructions.md` — AI agent instructions for GitHub Copilot / VS Code (cranky CTF expert persona, problem-solving frameworks baked in)

---

## Quick Start

### 1. Use This Template

Click **Use this template** on GitHub, or clone directly:

```bash
git clone https://github.com/WanderingAstronomer/ncl-spring-2026-solo-template.git ncl-spring-2026-solo
cd ncl-spring-2026-solo
```

Point it at your own repo:

```bash
git remote set-url origin https://github.com/<YOUR_USERNAME>/<YOUR_REPO>.git
git push -u origin main
```

### 2. Bootstrap the Environment

```bash
bash setup_env.sh
source .venv/bin/activate
```

System tools (install separately if not already present):

```bash
sudo apt install nmap john hashcat tshark wireshark exiftool steghide foremost testdisk
```

### 3. Start Solving

For each challenge:

```bash
mkdir -p "Category/Challenge_Name_(Difficulty)"
cp templates/CHALLENGE_TEMPLATE.md "Category/Challenge_Name_(Difficulty)/writeup.md"
# solve the challenge, write the script, fill the template
git add "Category/Challenge_Name_(Difficulty)/"
git commit -m "solve(category): Challenge Name (Difficulty)"
git push
```

---

## Repository Structure

```
ncl-spring-2026-solo/
├── Cryptography/
├── Enumeration_Exploitation/
├── Forensics/
├── Log_Analysis/
├── Network_Traffic_Analysis/
├── Open_Source_Intelligence/
├── Password_Cracking/
│   └── wordlists/               # gitignored — drop rockyou.txt etc. here
├── Scanning_Recon/
├── Web_App_Exploitation/
├── templates/
│   └── CHALLENGE_TEMPLATE.md
├── CATEGORY_REFERENCE.md
├── requirements.txt
└── setup_env.sh
```

Each challenge gets its own folder: `Category/Challenge_Name_(Difficulty)/`

- `writeup.md` — filled-out challenge template
- `solve.py` — solve script (if applicable)
- Any supporting files (hashes, PCAPs, images, etc.)

---

## Flag Format

`SKY-XXXXX` — NCL standard prefix. Always verify before submitting.

---

## Wordlists

Large wordlists are gitignored. Drop them in `Password_Cracking/wordlists/`:

```bash
# rockyou.txt (if not already on your system)
cp /usr/share/wordlists/rockyou.txt Password_Cracking/wordlists/
```

---

## AI Integration (GitHub Copilot / VS Code)

The `.github/copilot-instructions.md` file configures any VS Code AI agent as a cranky-but-effective CTF partner. It includes:

- Full NCL competition context
- Problem-solving frameworks (IPO model, decomposition strategies, recovery tactics)
- Guided vs. auto-solve mode selection
- Commit discipline and documentation standards

No extra setup needed — Copilot picks it up automatically in VS Code.
