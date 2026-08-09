# Continuing the PwnKit demo on the MacBook Air

Handoff notes for picking this demo back up on the MacBook Air instead of
SSH'd into the iMac. `audit.sh` orchestrates the full CVE-2021-4034 (PwnKit)
privilege-escalation walkthrough against the `01-Local1` VM — see
`AUDITME.md` / `README.md` for the exploit writeup.

## 0. On the iMac first — sync git state
    cd /Users/michelledelon/PINKHAT/local
    git add audit.sh
    git commit -m "<describe the audit.sh changes>"
    git push origin main
Decide separately whether `demo.cast` / the screenshot belong in the repo —
they're currently untracked and not required for `audit.sh` to run.

## 1. On the MacBook Air — clone the repo
    git clone https://learn.01founders.co/git/tmachado/local.git
    cd local

## 2. Install prerequisites (Homebrew)
    brew install nmap hydra sshpass gobuster
    brew install --cask utm
Optional, only needed for section 5c (web enumeration):
    curl -o /tmp/common.txt https://raw.githubusercontent.com/danielmiessler/SecLists/master/Discovery/Web-Content/common.txt

## 3. Transfer the VM bundle (NOT in git — must move it manually)
`01-Local1.utm.zip` / `01-Local1.utm/` is gitignored (too large for git) and
was not found anywhere on the iMac at handoff time. Copy it from wherever it
currently lives to this MacBook Air's `local/` folder, via AirDrop, external
drive, or:
    scp <source>:/path/to/01-Local1.utm.zip ./
Then verify it matches the checksum `audit.sh` expects:
    sha1sum 01-Local1.utm.zip
    # must equal: d4a40ca50044778ddc01a57ac16382e4140000e0
Unzip/import it into UTM so it shows up as VM "01-Local1".

## 4. Run the demo
    cd local
    ./audit.sh
It auto-detects the active network interface, prompts you to boot the VM in
UTM, then MAC-matches to find its IP and runs the full scan/exploit chain.

## Note on the MacBook Air's 8GB RAM
VM boot and nmap's full 65535-port scan (section 5a) may run slower here than
on the iMac — `audit.sh` already accounts for this with its 12x15s retry loop
for VM discovery, so just let it run rather than assuming it hung.
