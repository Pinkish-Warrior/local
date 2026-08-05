# My Narrative — Local Privilege Escalation

My own account of walking through the `local` project, start to finish.

## 1. Finding the Target

I got the VM's MAC address (a fixed ID number every network device has, like a serial
number that never changes) straight from the virtual machine itself, before ever
touching the network: in UTM, select the VM → **Edit** → **Network**, and the MAC
Address field shows it. Since the VM had no visible IP address yet, I swept the whole
local network and looked for the one device whose MAC matched — that told me its
current IP.

## 2. Mapping the Surface

Once I had the IP, I ran a full port scan on it:

```
sudo nmap -sV -p- -e $IFACE 10.106.3.28
```

`-sV` identifies the version of whatever service is running behind each open port, and
`-p-` checks all 65,535 possible "doors" instead of just the common ~1000, so nothing
could hide on an unusual port. I found two open: 
- **FTP** (file transfer) and 
- **SSH** (remote login).

## 3. The First Lead — and a Dead End

The FTP server let anyone log in without a password — a red flag. Before getting excited,

  > note  "One of the two open ports (21) was running FTP. When I connected to it, it let me log in without needing a real password.

I checked whether it was also vulnerable to a known bug called `mod_copy` (a flaw that
lets an anonymous visitor copy files around the server without permission). It wasn't —
a dead end, ruled out with one command instead of assumed.

"when I curled ftp://TARGET, it let me log in as anonymous without needing a real password"

## 4. Gaining a Foothold

With that path closed, I tried SSH next. Instead of guessing thousands of random passwords, I used a small, targeted list of usernames and passwords built from clues I'd
already picked up. Within seconds, one combination worked — username `ftp`, password
`ftp` — and I was in, but only as a low-privilege account, not an administrator.

## 5. The Pivot to Root

From there I checked whether I could act as an administrator directly (`sudo -l`) — the
answer came back empty, meaning that account had no admin rights configured at all. So I
searched the whole system for programs that are always allowed to run with administrator
power, no matter who starts them. One of them, `pkexec`, turned out to be an old,
unpatched version with a known bug (nicknamed **PwnKit**). I used a small pre-made
program that exploits that exact flaw, and it flipped my access from a normal user
straight to administrator (root).

## 6. Capturing the Flag

Only the administrator account can read the file `root.txt`, so being able to open it
was the final proof the whole chain worked. I read it, captured the flag inside, and
that's where the audit ended.
