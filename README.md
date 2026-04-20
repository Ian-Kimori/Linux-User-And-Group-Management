# Linux-User-And-Group-Management

# Linux User & Group Management — Complete Reference

> Covers everything from a fresh install: user types, shells, groups, sudo, passwords, sudoers, key files, and post-install setup runbooks.

---

## Table of Contents

1. [Core Concepts](#1-core-concepts)
2. [The /etc/passwd File](#2-the-etcpasswd-file)
3. [The /etc/shadow File](#3-the-etcshadow-file)
4. [The /etc/group File](#4-the-etcgroup-file)
5. [Shells — End to End](#5-shells--end-to-end)
6. [User Types & When to Use Each](#6-user-types--when-to-use-each)
7. [Managing Users](#7-managing-users)
8. [Managing Passwords](#8-managing-passwords)
9. [Managing Groups](#9-managing-groups)
10. [sudo & su — Privilege Escalation](#10-sudo--su--privilege-escalation)
11. [The sudoers File](#11-the-sudoers-file)
12. [Post-Install Setup Runbook](#12-post-install-setup-runbook)
13. [Inspecting Users & Groups](#13-inspecting-users--groups)
14. [Key System Files Reference](#14-key-system-files-reference)
15. [Quick Reference Cheatsheet](#15-quick-reference-cheatsheet)

---

## 1. Core Concepts

### What is a user account?

A Linux user account is a record in `/etc/passwd`. It has:

- A **username** (login name)
- A **UID** (User ID — the kernel uses numbers, not names)
- A **primary group** (GID)
- A **home directory**
- A **login shell**

The account being "active" means it exists and is not expired/locked. It does **not** require `/bin/bash` — the shell only matters for interactive terminal sessions.

### What is a group?

A group is a collection of users sharing a permission set. Every file on Linux has an owner (UID) and an owning group (GID). Permissions are granted at three levels: owner, group, others.

### UID ranges (Debian/Kali/Ubuntu defaults)

| Range | Type | Defined in |
|-------|------|------------|
| 0 | root | hardcoded |
| 1–99 | Static system accounts | `/etc/login.defs` |
| 100–999 | Dynamic system/service accounts | `/etc/login.defs` |
| 1000–65533 | Human users | `/etc/login.defs` |
| 65534 | nobody | special |

---

## 2. The /etc/passwd File

Every line is one user. Format:

```
username:x:UID:GID:GECOS:home_directory:login_shell
```

### Field breakdown

| Field | Example | Meaning |
|-------|---------|---------|
| username | `kali` | Login name |
| password | `x` | Password is in /etc/shadow (always `x` now) |
| UID | `1000` | Numeric user ID |
| GID | `1000` | Primary group ID |
| GECOS | `Kali User,,,` | Full name / comment (comma-separated: name, room, work phone, home phone, other) |
| home | `/home/kali` | Home directory path |
| shell | `/usr/bin/zsh` | Program launched on login |

### Real examples

```
root:x:0:0:root:/root:/bin/bash
daemon:x:1:1:daemon:/usr/sbin:/usr/sbin/nologin
www-data:x:33:33:www-data:/var/www:/usr/sbin/nologin
mysql:x:104:110:MySQL Server,,,:/nonexistent:/bin/false
kali:x:1000:1000:,,,:/home/kali:/usr/bin/zsh
```

**Edit safely:**

```bash
sudo vipw        # validates before saving, like visudo does for sudoers
```

---

## 3. The /etc/shadow File

Stores password hashes. Root-readable only (`chmod 640 root:shadow`).

Format:

```
username:hash:lastchange:min:max:warn:inactive:expire:reserved
```

### Field breakdown

| Field | Example | Meaning |
|-------|---------|---------|
| username | `kali` | Must match /etc/passwd |
| hash | `$y$j9T...$...` | Hashed password |
| lastchange | `19900` | Days since epoch of last change |
| min | `0` | Min days between changes |
| max | `99999` | Max days before forced change |
| warn | `7` | Days warning before expiry |
| inactive | (empty) | Days after expiry before lock |
| expire | (empty) | Account expiry date (days since epoch) |

### Hash prefixes

| Prefix | Algorithm | Status |
|--------|-----------|--------|
| `$1$` | MD5 | Weak — legacy only |
| `$5$` | SHA-256 | Acceptable |
| `$6$` | SHA-512 | Standard on most distros |
| `$y$` | yescrypt | Modern — Debian 11+/Kali |
| `!hash` | (any) | Account locked |
| `*` | — | No password — no login |

---

## 4. The /etc/group File

Format:

```
group_name:x:GID:member1,member2,member3
```

### Example

```
sudo:x:27:kali
docker:x:999:kali,alice,bob
www-data:x:33:
```

The password field (`x`) is almost never used — group passwords via `gpasswd` are a legacy feature.

### Primary vs supplementary groups

- **Primary group** — set in `/etc/passwd` field 4. New files you create are owned by this group.
- **Supplementary groups** — listed in `/etc/group`. These grant additional permissions.

> After adding a user to a new group, the change only takes effect in **new sessions**. Use `newgrp groupname` to activate it in the current shell without logging out.

---

## 5. Shells — End to End

### No — users do NOT need /bin/bash to be active

The shell field only answers: *what program launches when this user opens an interactive login session?* A user is fully "active" (owns files, runs services, receives jobs) regardless of shell — even with `nologin` set.

### All available shells

| Shell | Path | Use case |
|-------|------|----------|
| Bash | `/bin/bash` | Default interactive shell, rich scripting |
| Zsh | `/usr/bin/zsh` | Default on Kali/macOS, powerful completion |
| sh (dash) | `/bin/sh` | Fast POSIX shell, system scripts |
| Dash | `/bin/dash` | What `/bin/sh` points to on Debian/Ubuntu |
| Fish | `/usr/bin/fish` | Modern UX, not POSIX-compatible |
| Ksh | `/bin/ksh` | Enterprise/UNIX legacy |
| Tcsh | `/bin/tcsh` | C-like syntax, BSD legacy |
| rbash | `/usr/bin/rbash` | Restricted bash — security jail |
| git-shell | `/usr/bin/git-shell` | Git-only SSH accounts |
| **nologin** | `/usr/sbin/nologin` | Blocks login, prints message — service accounts |
| **false** | `/bin/false` | Blocks login silently (exit code 1) |

### Three login categories

| Shell value | Can log in interactively? | Account still works? |
|-------------|--------------------------|----------------------|
| `/bin/bash`, `/usr/bin/zsh`, etc. | Yes | Yes |
| `/usr/sbin/nologin` | No (polite message) | Yes — services run fine |
| `/bin/false` | No (silent) | Yes — services run fine |

### What happens when a user logs in (end to end)

```
1. PAM authentication  →  checks /etc/shadow, LDAP, MFA, etc.
2. Shell lookup        →  reads field 7 of /etc/passwd for the user
3. nologin check       →  if shell is nologin/false → print message → exit
4. /etc/shells check   →  su/chsh verify shell is listed in /etc/shells
5. Shell is exec'd     →  started as a login shell (argv[0] = "-bash")
6. /etc/profile loads  →  /etc/profile → /etc/profile.d/*.sh
7. User profile loads  →  ~/.bash_profile or ~/.profile
8. ~/.bashrc loads     →  for interactive non-login sub-shells
9. Prompt appears      →  user gets $ or #
```

### Login shell vs non-login shell vs interactive shell

| Type | Started by | Reads |
|------|-----------|-------|
| Login shell | `ssh`, `login`, `su -` | `/etc/profile` + `~/.bash_profile` |
| Non-login interactive | New terminal tab, `bash` inside bash | `~/.bashrc` only |
| Non-interactive | Running a script (`bash script.sh`) | Nothing (unless `BASH_ENV` is set) |

> This is why `.bashrc` changes don't appear after SSH login unless `~/.bash_profile` sources it:
> ```bash
> # Add to ~/.bash_profile
> [[ -f ~/.bashrc ]] && source ~/.bashrc
> ```

### Check and change your shell

```bash
echo $SHELL                      # your login shell
echo $0                          # currently running shell process

chsh -s /bin/zsh                 # change your own shell (must be in /etc/shells)
sudo chsh -s /bin/bash username  # root changes any user's shell
sudo usermod -s /bin/zsh username  # alternative via usermod
```

### /etc/shells — the valid shells list

Only shells listed here can be set by `chsh` (by non-root users). `nologin` is deliberately excluded.

```bash
cat /etc/shells                          # view valid shells
echo $(which fish) | sudo tee -a /etc/shells  # register a new shell
```

### Run a command as a nologin service account

```bash
sudo -u www-data bash              # get a bash shell as www-data
sudo su -s /bin/bash - www-data    # full login environment
sudo -u mysql /bin/bash -c "mysql" # run single command
```

---

## 6. User Types & When to Use Each

### Type 1: Root (UID 0)

The superuser. Has unrestricted access to everything. Never log in as root directly — use `sudo` instead.

```bash
sudo -i        # root login shell via sudo (preferred)
sudo su -      # root shell via sudo → su
su -           # direct root login (requires root password)
```

### Type 2: Human users (UID ≥ 1000)

Regular interactive users who need a home directory and a shell.

```bash
sudo adduser alice                              # interactive (Debian-style, recommended)
sudo useradd -m -s /bin/bash -G sudo alice     # non-interactive
```

### Type 3: Service/system accounts (UID 1–999)

Run daemons and services. No home directory needed. Shell set to `nologin` or `false`. Never used for interactive login.

```bash
sudo useradd --system --no-create-home --shell /usr/sbin/nologin myservice
```

### Type 4: Restricted users

Human users with intentionally limited capabilities (kiosk, shared accounts, git-only).

```bash
sudo useradd -m -s /usr/bin/rbash restricted_user   # rbash jail
sudo useradd -m -s /usr/bin/git-shell git            # git-only SSH
```

---

## 7. Managing Users

### Create a user

```bash
# Interactive — prompts for name, password, etc. (Debian/Ubuntu/Kali)
sudo adduser username

# Non-interactive — minimal flags
sudo useradd -m -s /bin/bash username

# Full options
sudo useradd -m \              # create home directory
             -s /bin/bash \    # set login shell
             -G sudo,docker \  # add to supplementary groups
             -u 1500 \         # specific UID
             -c "Full Name" \  # GECOS comment
             username

# System (service) account
sudo useradd --system \
             --no-create-home \
             --shell /usr/sbin/nologin \
             --comment "My Service" \
             myservice
```

### Modify an existing user

```bash
sudo usermod -l newname oldname          # rename login name
sudo usermod -d /new/home -m username   # move & rename home directory
sudo usermod -s /bin/zsh username       # change shell
sudo usermod -aG docker username        # add to group (keep existing groups)
sudo usermod -G grp1,grp2 username      # set groups exactly (REPLACES all!)
sudo usermod -L username                # lock account (prepend ! to hash)
sudo usermod -U username                # unlock account
sudo usermod -e 2026-12-31 username     # set account expiry date
sudo usermod -e 1 username              # expire immediately (block all login)
sudo usermod -u 1500 username           # change UID
sudo usermod -g newgroup username       # change primary group
```

> **Warning:** `usermod -G` without `-a` replaces all supplementary groups. Always use `-aG` to append.

### Delete a user

```bash
sudo userdel username          # remove account, keep home directory
sudo userdel -r username       # remove account AND home directory + mail spool
```

> Before deleting, check what the user owns:
> ```bash
> find / -user username 2>/dev/null
> find / -uid 1001 2>/dev/null    # by UID even after user is deleted
> ```

### Switch between users

```bash
su - username          # switch to username (full login shell, prompts for their password)
su -                   # switch to root (prompts for root password)
sudo su -              # switch to root using YOUR password via sudo
sudo -u username bash  # run bash as username without full switch
```

---

## 8. Managing Passwords

### Set / change passwords

```bash
passwd                              # change your own password (interactive)
sudo passwd username                # root sets any user's password
sudo passwd root                    # set root password (needed for `su` on Kali)
echo "user:newpass" | sudo chpasswd # non-interactive (never log this)
```

### Password ageing (chage)

```bash
sudo chage -l username        # list all ageing info
sudo chage -M 90 username     # max days before forced change
sudo chage -m 7 username      # min days between changes
sudo chage -W 14 username     # warn N days before expiry
sudo chage -E 2026-12-31 username  # account expires on date
sudo chage -d 0 username      # force password change on next login
```

### Lock and unlock accounts

```bash
sudo passwd -l username        # lock (prepend ! to hash in /etc/shadow)
sudo passwd -u username        # unlock
sudo usermod -L username       # same as passwd -l
sudo usermod -U username       # same as passwd -u
```

> Locking the password does **not** block SSH key authentication. To fully block all access, also expire the account:
> ```bash
> sudo usermod -L -e 1 username
> ```

### Where passwords live

```
/etc/shadow  —  root:shadow readable only (640)

Line format:
user:$6$salt$hash:19900:0:99999:7:::
       ^              ^
       SHA-512        days since epoch of last change

Special values:
  !$6$...  =  locked (! prepended)
  *        =  no password set, cannot log in
  (empty)  =  no password required (dangerous!)
```

---

## 9. Managing Groups

### Create and delete groups

```bash
sudo groupadd groupname             # create group (auto GID)
sudo groupadd -g 1500 groupname     # create with specific GID
sudo groupdel groupname             # delete group
```

> Cannot delete a group that is any user's primary group. Change their primary group first with `usermod -g`.

### Group membership

```bash
sudo usermod -aG groupname username     # add user to group (KEEP existing groups)
sudo gpasswd -a username groupname      # alternative add
sudo gpasswd -d username groupname      # remove user from group
sudo gpasswd -M user1,user2 groupname   # set full member list (replaces)
```

### Rename / modify a group

```bash
sudo groupmod -n newname oldname    # rename
sudo groupmod -g 1600 groupname     # change GID
```

> Changing GID does not re-own existing files. Fix orphaned files:
> ```bash
> find / -gid OLDGID -exec chgrp newname {} +
> ```

### Common system groups (Kali / Debian)

| Group | Grants access to |
|-------|-----------------|
| `sudo` | Full sudo (all commands) |
| `adm` | System log files in /var/log |
| `cdrom` | CD/DVD devices |
| `plugdev` | USB/hotplug devices |
| `netdev` | NetworkManager control |
| `bluetooth` | Bluetooth hardware |
| `docker` | Docker daemon — **effective root, treat carefully** |
| `kali-trusted` | Kali-specific privilege grants |
| `www-data` | Web server process identity |
| `shadow` | Read /etc/shadow |
| `disk` | Raw block device access — **very dangerous** |
| `lpadmin` | Printer administration |
| `audio` | Audio devices |
| `video` | Video/GPU devices |

---

## 10. sudo & su — Privilege Escalation

### How sudo works

When you run `sudo cmd`:

1. sudo reads `/etc/sudoers` and all files in `/etc/sudoers.d/` in order
2. It finds a matching rule for your username (or your groups)
3. It prompts for **your** password (not root's), caches it for 15 min
4. It exec's the command as root (or another specified user)

### sudo commands

```bash
sudo command                  # run command as root
sudo -u www-data command      # run as another user
sudo -i                       # root login shell (full environment)
sudo su -                     # root shell via su
sudo -l                       # list your sudo permissions
sudo -k                       # invalidate cached credentials immediately
sudo -v                       # extend credential cache timeout
sudo !!                       # re-run last command with sudo
sudo -e /etc/hosts            # edit a file as root safely (uses $EDITOR)
```

### su commands

```bash
su -                          # switch to root (needs root password)
su - username                 # switch to username (needs their password)
su -s /bin/bash username      # switch but override shell
```

### Difference: sudo vs su

| | `sudo` | `su` |
|-|--------|------|
| Password needed | Your own | Target user's |
| Root password required | No | Yes (for root) |
| Audited in logs | Yes (/var/log/auth.log) | Partially |
| Granular control | Yes (per-command rules) | No |
| Preferred on | Ubuntu/Kali/Debian | RHEL/older systems |

---

## 11. The sudoers File

### Never edit directly — always use visudo

```bash
sudo visudo                          # edit /etc/sudoers safely
sudo visudo -f /etc/sudoers.d/alice  # edit/create a drop-in file
```

`visudo` validates syntax before saving. A broken sudoers file **locks you out of sudo entirely**.

### Syntax

```
WHO    WHERE=(AS_WHOM)    WHAT
```

| Example | Meaning |
|---------|---------|
| `alice ALL=(ALL) ALL` | alice can run any command as any user anywhere |
| `alice ALL=(ALL) NOPASSWD:ALL` | Same, no password prompt |
| `%sudo ALL=(ALL:ALL) ALL` | All members of the sudo group |
| `alice ALL=/bin/systemctl` | alice can only run systemctl as root |
| `alice ALL=(ALL) NOPASSWD:/sbin/reboot` | Passwordless reboot only |
| `alice server1=(root) /usr/bin/apt` | Only on server1, only apt |

### /etc/sudoers.d/ drop-in files

Preferred over editing `/etc/sudoers` directly. Files here are auto-included.

```bash
# Create a drop-in entry
echo "alice ALL=(ALL) ALL" | sudo tee /etc/sudoers.d/alice
sudo chmod 440 /etc/sudoers.d/alice    # REQUIRED — sudo ignores world-writable files
```

> File naming: no dots, no tildes, no extensions. Name it after the user or purpose. `kali-grant-root` is the Kali default that gives the kali user NOPASSWD:ALL.

### Check and validate

```bash
sudo -l                         # show your own sudoers rules
sudo -l -U username             # show rules for another user (as root)
sudo visudo -c                  # check /etc/sudoers for syntax errors
sudo visudo -c -f /etc/sudoers.d/alice  # check a specific drop-in
```

---

## 12. Post-Install Setup Runbook

### Scenario A: Fresh Kali / Debian install — setting up users from scratch

#### Step 1: Verify root password is set (needed if you want `su`)

```bash
sudo passwd root
```

#### Step 2: Check what sudoers files already exist

```bash
ls /etc/sudoers.d/
cat /etc/sudoers.d/kali-grant-root   # Kali default — likely already NOPASSWD:ALL
```

#### Step 3: Create a standard human user

```bash
sudo adduser alice                   # interactive — prompts for password, name, etc.
# OR non-interactive:
sudo useradd -m -s /bin/bash -c "Alice Smith" alice
sudo passwd alice
```

#### Step 4: Add the user to appropriate groups

```bash
sudo usermod -aG sudo alice          # grant sudo access
sudo usermod -aG adm alice           # access to /var/log
sudo usermod -aG docker alice        # if using Docker (note: effective root)
sudo usermod -aG netdev alice        # NetworkManager
```

#### Step 5: Create a sudoers drop-in (optional — if fine-grained control needed)

```bash
sudo visudo -f /etc/sudoers.d/alice
# Add:  alice ALL=(ALL) ALL
# Then: sudo chmod 440 /etc/sudoers.d/alice
```

#### Step 6: Verify

```bash
id alice                             # confirm UID, GID, groups
sudo -l -U alice                     # confirm sudo rules
su - alice                           # test login
```

---

### Scenario B: Create a service/daemon account

```bash
sudo useradd \
  --system \                         # UID in system range (< 1000)
  --no-create-home \                 # no home directory
  --shell /usr/sbin/nologin \        # block interactive login
  --comment "My App Service" \
  myapp

# Verify
id myapp
grep myapp /etc/passwd
```

---

### Scenario C: Create a restricted / limited user

```bash
# rbash jail (cannot cd, cannot change PATH, cannot use absolute paths)
sudo useradd -m -s /usr/bin/rbash limiteduser
sudo passwd limiteduser

# Further restrict: allow only specific commands
sudo mkdir -p /home/limiteduser/bin
sudo ln -s /bin/ls /home/limiteduser/bin/ls
sudo ln -s /bin/cat /home/limiteduser/bin/cat
sudo chown -R root:root /home/limiteduser
sudo chmod 755 /home/limiteduser
```

---

### Scenario D: Create a git-only SSH user

```bash
# Install git-shell if not present
which git-shell || sudo apt install git

# Add to /etc/shells
echo $(which git-shell) | sudo tee -a /etc/shells

# Create user
sudo useradd -m -s /usr/bin/git-shell -c "Git SSH" git
sudo passwd -l git                  # lock password auth, SSH keys only

# Set up authorized_keys
sudo mkdir -p /home/git/.ssh
sudo touch /home/git/.ssh/authorized_keys
sudo chmod 700 /home/git/.ssh
sudo chmod 600 /home/git/.ssh/authorized_keys
sudo chown -R git:git /home/git/.ssh
```

---

### Scenario E: Disable a user temporarily

```bash
sudo usermod -s /usr/sbin/nologin username  # block interactive login
sudo passwd -l username                     # lock password
# To fully block including SSH keys:
sudo usermod -e 1 username
```

### Scenario F: Re-enable a disabled user

```bash
sudo usermod -s /bin/bash username          # restore shell
sudo passwd -u username                     # unlock password
sudo usermod -e "" username                 # remove expiry date
```

### Scenario G: Clean up / delete a user

```bash
# Find what they own first
find / -user username 2>/dev/null
find / -group username 2>/dev/null

# Remove user (keep home dir)
sudo userdel username

# Remove user AND home directory
sudo userdel -r username

# Reassign orphaned files if needed
sudo find / -nouser -exec chown newowner {} +
```

---

## 13. Inspecting Users & Groups

### User inspection

```bash
id                              # your own UID, GID, groups
id username                     # another user's UID, GID, groups
whoami                          # current effective username
who                             # currently logged-in users
w                               # logged-in users + what they're running
last username                   # login history
last -n 10                      # last 10 logins (all users)
lastb                           # failed login attempts (root only)
getent passwd username          # full /etc/passwd entry (works with LDAP too)
finger username                 # if installed: detailed user info
```

### List all users

```bash
cut -d: -f1 /etc/passwd                        # all usernames
awk -F: '$3 >= 1000 {print $1}' /etc/passwd    # human users only (UID ≥ 1000)
compgen -u                                      # via bash completion
getent passwd | sort -t: -k3 -n                # sorted by UID
```

### Group inspection

```bash
groups                          # your own groups
groups username                 # another user's groups
id -nG username                 # groups as names only
getent group groupname          # full group entry
cat /etc/group | grep username  # find all groups a user is in
getent group | awk -F: '$3 >= 1000'  # non-system groups
```

### Audit sudo access

```bash
sudo -l                         # your sudo rules
sudo -l -U username             # another user's sudo rules (as root)
grep -r 'NOPASSWD' /etc/sudoers /etc/sudoers.d/  # find passwordless sudo grants
```

---

## 14. Key System Files Reference

### /etc/passwd

```
root:x:0:0:root:/root:/bin/bash
```
- World-readable (`644 root:root`)
- Edit with: `sudo vipw`

### /etc/shadow

```
kali:$y$j9T...:19900:0:99999:7:::
```
- Root + shadow group only (`640 root:shadow`)
- Never edit directly — use `passwd`, `chage`, `usermod`

### /etc/group

```
sudo:x:27:kali,alice
```
- World-readable (`644 root:root`)
- Edit with: `sudo vigr` or `sudo groupmod`

### /etc/gshadow

```
sudo:!::kali,alice
```
- Group passwords (legacy, rarely used)
- Root + shadow only (`640 root:shadow`)

### /etc/sudoers

```
root    ALL=(ALL:ALL) ALL
%sudo   ALL=(ALL:ALL) ALL
```
- Root-readable only (`440 root:root`)
- **Never edit directly** — always use `sudo visudo`

### /etc/sudoers.d/

- Drop-in directory for sudoers rules
- Files must be `chmod 440`
- Files with `.` or `~` in the name are ignored
- Parsed after `/etc/sudoers`

### /etc/shells

```
/bin/bash
/usr/bin/zsh
/usr/bin/fish
```
- Valid login shells
- Required for `chsh` by non-root users
- `nologin` and `false` are deliberately excluded

### /etc/login.defs

Controls defaults for new accounts:

```bash
grep -v '^#' /etc/login.defs | grep -v '^$'
```

Key settings:

| Setting | Default | Meaning |
|---------|---------|---------|
| `UID_MIN` | 1000 | Minimum UID for human users |
| `UID_MAX` | 60000 | Maximum UID for human users |
| `GID_MIN` | 1000 | Minimum GID for human groups |
| `SYS_UID_MIN` | 100 | Minimum UID for system accounts |
| `ENCRYPT_METHOD` | yescrypt | Password hashing algorithm |
| `UMASK` | 022 | Default file creation mask |
| `PASS_MAX_DAYS` | 99999 | Default max password age |

### /etc/skel/

Template directory — files here are copied to every new user's home directory when created with `useradd -m` or `adduser`.

```bash
ls -la /etc/skel/        # .bash_profile, .bashrc, .profile
sudo cp myconfig /etc/skel/.myconfig   # add to all future users
```

---

## 15. Quick Reference Cheatsheet

### Users

| Task | Command |
|------|---------|
| Create human user (interactive) | `sudo adduser username` |
| Create user (non-interactive) | `sudo useradd -m -s /bin/bash username` |
| Create system account | `sudo useradd --system --no-create-home --shell /usr/sbin/nologin svcname` |
| Rename user | `sudo usermod -l newname oldname` |
| Move home dir | `sudo usermod -d /new/home -m username` |
| Change shell | `sudo usermod -s /bin/zsh username` |
| Lock account | `sudo usermod -L username` |
| Unlock account | `sudo usermod -U username` |
| Expire account | `sudo usermod -e 2026-12-31 username` |
| Delete user | `sudo userdel -r username` |
| Switch to user | `su - username` |

### Passwords

| Task | Command |
|------|---------|
| Change own password | `passwd` |
| Set any user's password | `sudo passwd username` |
| Set root password | `sudo passwd root` |
| Force change on next login | `sudo chage -d 0 username` |
| Lock password auth | `sudo passwd -l username` |
| Unlock password auth | `sudo passwd -u username` |
| View ageing info | `sudo chage -l username` |

### Groups

| Task | Command |
|------|---------|
| Create group | `sudo groupadd groupname` |
| Delete group | `sudo groupdel groupname` |
| Add user to group | `sudo usermod -aG groupname username` |
| Remove user from group | `sudo gpasswd -d username groupname` |
| Rename group | `sudo groupmod -n newname oldname` |
| View user's groups | `groups username` |
| View group members | `getent group groupname` |

### Shells

| Task | Command |
|------|---------|
| Check current shell | `echo $SHELL` |
| Change own shell | `chsh -s /bin/zsh` |
| Change any user's shell | `sudo usermod -s /bin/bash username` |
| Disable login (with message) | `sudo usermod -s /usr/sbin/nologin username` |
| Disable login (silent) | `sudo usermod -s /bin/false username` |
| Shell as nologin user | `sudo -u www-data bash` |
| List valid shells | `cat /etc/shells` |
| Register new shell | `echo $(which fish) \| sudo tee -a /etc/shells` |

### sudo

| Task | Command |
|------|---------|
| Run as root | `sudo command` |
| Run as another user | `sudo -u username command` |
| Root shell | `sudo -i` |
| List my sudo rules | `sudo -l` |
| Edit sudoers safely | `sudo visudo` |
| Create drop-in | `sudo visudo -f /etc/sudoers.d/username` |
| Invalidate cache | `sudo -k` |
| Repeat last cmd as root | `sudo !!` |

---

*Reference covers Debian 11+ / Ubuntu 20.04+ / Kali Linux. UID ranges and default shells may differ slightly on RHEL/Fedora/Arch.*
