# Linux Sessions 6, 7, and 8 - Complete Notes

These notes combine the content from Linux Session 6, Session 7, and Session 8.

Language style: Simple English with light Hinglish.

Target system: RHEL 10 or any RHEL-based Linux system.

Important: Many commands in these notes change users, passwords, shells, and system files. Practice on a lab machine or virtual machine. Do not test user-management commands on an important production server.

---

## Chapter Index - What You Will Learn

| Session | Topic | Main Idea |
|---|---|---|
| Session 6 | User IDs and `useradd` defaults | New user ka UID kaise assign hota hai |
| Session 6 | `/etc/default/useradd` | New user creation ke default settings |
| Session 6 | `/etc/login.defs` | Login and password policy settings |
| Session 6 | Linux directory structure | `/`, `/etc`, `/home`, absolute path |
| Session 6 | Home directory | User login ke baad landing directory |
| Session 6 | `/etc/passwd` home field | User ka home directory field |
| Session 6 | `/etc/skel` | New users ke liye default files |
| Session 6 | Hidden files | Dot files like `.bashrc` |
| Session 7 | `getent` and NSS | System database se entries read karna |
| Session 7 | Shell concept | CLI shell kya hota hai |
| Session 7 | `/etc/shells` and `/etc/passwd` shell field | User ka default shell |
| Session 7 | `su` and `su -` | User switch karna |
| Session 7 | `usermod` | Existing user modify karna |
| Session 7 | `userdel` and home deletion | User delete karna |
| Session 7 | Logs and `last` command | Login history check karna |
| Session 8 | `/etc/shadow` | Hashed password storage |
| Session 8 | Hashing vs encryption | Password actually kaise verify hota hai |
| Session 8 | `md5sum`, `mkpasswd`, `openssl passwd` | Hash generate karna |
| Session 8 | Shadow password hash format | `$id$salt$hash` structure |
| Session 8 | Password aging and `chage` | Password expiry policies |

---

# Before You Start on RHEL 10

## Recommended Lab Setup

Use a test server or VM with RHEL 10. Login as a normal user with sudo access, or login as root in a lab environment.

Check your OS:

```bash
cat /etc/redhat-release
```

Expected output example:

```text
Red Hat Enterprise Linux release 10.x
```

If you are using Fedora, CentOS Stream, Rocky Linux, or AlmaLinux, most commands will be almost same.

## Root vs sudo

Many commands need administrator permission. You can run them in two ways.

Option 1: Use `sudo` before every admin command:

```bash
sudo useradd testuser
```

Option 2: Switch to root first:

```bash
sudo -i
```

Then run commands without `sudo`.

In these notes, commands are written mostly with `sudo` because it is safer and clear.

---

# Session 6 - User Defaults, Home Directory, and Skeleton Files

## Chapter 1 - How Linux Assigns User IDs

Whenever you create a new user, Linux assigns a UID, which means User ID.

Simple meaning:

Linux users have names, but internally Linux identifies users by numbers. That number is called UID.

Example:

```bash
id root
```

Expected output:

```text
uid=0(root) gid=0(root) groups=0(root)
```

Explanation:

| Part | Meaning |
|---|---|
| `uid=0(root)` | Root user ka UID 0 hai |
| `gid=0(root)` | Root user ka primary group ID 0 hai |
| `groups=0(root)` | Root user group list |

Root ka UID always `0` hota hai. Normal users usually higher UID range mein create hote hain, for example 1000 or above.

## Create a Normal User

Command:

```bash
sudo useradd student1
```

Now check the user:

```bash
id student1
```

Expected output example:

```text
uid=1001(student1) gid=1001(student1) groups=1001(student1)
```

Your UID may be different. Linux next available UID assign karta hai.

## How Linux Chooses Next UID

Linux previous users ke UID check karta hai, then next available UID assign karta hai. UID ranges and related rules mostly `/etc/login.defs` file mein defined hote hain.

Check UID range:

```bash
grep -E '^(UID_MIN|UID_MAX)' /etc/login.defs
```

Expected output example:

```text
UID_MIN                  1000
UID_MAX                 60000
```

Explanation:

| Setting | Meaning |
|---|---|
| `UID_MIN` | Normal users ke liye minimum UID |
| `UID_MAX` | Normal users ke liye maximum UID |

---

## Chapter 2 - Create User with Custom UID

Kabhi-kabhi hume user ko custom UID dena hota hai. Example: same UID across multiple servers maintain karna.

Command:

```bash
sudo useradd -u 1500 customuser
```

Check:

```bash
id customuser
```

Expected output:

```text
uid=1500(customuser) gid=1500(customuser) groups=1500(customuser)
```

Detailed explanation:

| Command Part | Meaning |
|---|---|
| `sudo` | Admin permission |
| `useradd` | New user create karne ka command |
| `-u 1500` | User ka UID manually 1500 set karo |
| `customuser` | New username |

Important: Custom UID unique hona chahiye. Agar same UID already kisi aur user ke paas hai, command fail ho sakta hai.

## Try Duplicate UID

Command:

```bash
sudo useradd -u 1500 anotheruser
```

Expected output:

```text
useradd: UID 1500 is not unique
```

Meaning:

UID already use ho raha hai. Linux duplicate UID normally allow nahi karta.

## Force Same UID

Linux duplicate UID allow kar sakta hai with `-o`, but ye generally recommended nahi hai.

Command:

```bash
sudo useradd -o -u 1500 duplicateuser
```

Explanation:

| Option | Meaning |
|---|---|
| `-o` | Non-unique UID allow karo |
| `-u 1500` | Same UID assign karo |

Warning:

Same UID wale users files par same ownership behave kar sakte hain. Security confusion ho sakta hai. Production server par avoid karo.

---

## Chapter 3 - Passwords Are Stored as Hashes

Linux password ko plain text mein store nahi karta. Password ka hash store hota hai.

When you set password:

```bash
sudo passwd student1
```

Expected interaction:

```text
Changing password for user student1.
New password:
Retype new password:
passwd: all authentication tokens updated successfully.
```

Password type karte waqt screen par kuch visible nahi hota. Ye normal behavior hai.

Password hash `/etc/shadow` file mein stored hota hai, not in `/etc/passwd`.

Check shadow entry:

```bash
sudo grep '^student1:' /etc/shadow
```

Expected output example:

```text
student1:$6$randomsalt$longhashedvalue:19880:0:99999:7:::
```

Do not copy real password hashes publicly.

---

## Chapter 4 - `/etc/default/useradd`

`/etc/default/useradd` file new user creation ke default settings store karti hai.

View file:

```bash
cat /etc/default/useradd
```

Expected output example:

```text
GROUP=100
HOME=/home
INACTIVE=-1
EXPIRE=
SHELL=/bin/bash
SKEL=/etc/skel
CREATE_MAIL_SPOOL=yes
```

Note: Output system ke hisaab se thoda different ho sakta hai.

### Important Fields

| Field | Meaning |
|---|---|
| `HOME=/home` | New users ke home directory ka base location |
| `SHELL=/bin/bash` | Default shell |
| `SKEL=/etc/skel` | Default files copy karne ka template directory |
| `INACTIVE=-1` | Password expiry ke baad account inactive setting |
| `EXPIRE=` | Account expiry date |

## Check Current useradd Defaults

Command:

```bash
useradd -D
```

Expected output:

```text
GROUP=100
HOME=/home
INACTIVE=-1
EXPIRE=
SHELL=/bin/bash
SKEL=/etc/skel
CREATE_MAIL_SPOOL=yes
```

Explanation:

`useradd -D` defaults show karta hai. Ye command helpful hai jab hume dekhna ho ki new user kis shell, home base, and skeleton directory ke saath create hoga.

---

## Chapter 5 - `/etc/login.defs`

`/etc/login.defs` file login process and user account policies define karti hai.

Important settings:

- UID range
- GID range
- Password aging defaults
- Home directory creation behavior
- Mail settings

View important values:

```bash
grep -E '^(UID_MIN|UID_MAX|GID_MIN|GID_MAX|PASS_MAX_DAYS|PASS_MIN_DAYS|PASS_WARN_AGE|CREATE_HOME)' /etc/login.defs
```

Expected output example:

```text
PASS_MAX_DAYS   99999
PASS_MIN_DAYS   0
PASS_WARN_AGE   7
UID_MIN         1000
UID_MAX         60000
GID_MIN         1000
GID_MAX         60000
CREATE_HOME     yes
```

Explanation:

| Setting | Meaning |
|---|---|
| `PASS_MAX_DAYS` | Password maximum kitne days valid rahega |
| `PASS_MIN_DAYS` | Password change karne ke beech minimum days |
| `PASS_WARN_AGE` | Expiry se kitne din pehle warning |
| `CREATE_HOME yes` | User create hone par home directory create hogi |

---

## Chapter 6 - Linux Root Directory `/`

Linux mein `/` root directory hoti hai. Ye top-level directory hai. All files and directories root ke andar hote hain.

Command:

```bash
ls /
```

Expected output example:

```text
bin  boot  dev  etc  home  root  run  tmp  usr  var
```

Simple explanation:

`/` Linux file system ka starting point hai. Windows mein jaise `C:\` hota hai, Linux mein top level `/` hota hai.

Only root user normally `/` mein write kar sakta hai.

---

## Chapter 7 - Absolute Path

Absolute path complete path hota hai jo `/` se start hota hai.

Examples:

```text
/etc/passwd
/home/student1
/var/log
/root
```

Command:

```bash
ls /etc/passwd
```

Expected output:

```text
/etc/passwd
```

Explanation:

`/etc/passwd` absolute path hai because ye `/` se start hota hai.

## Relative Path

Relative path current directory ke according hota hai.

Example:

```bash
cd /etc
ls passwd
```

Here `passwd` relative path hai because command current directory `/etc` se file find kar raha hai.

---

## Chapter 8 - `/etc` Directory

Almost every important Linux configuration file `/etc` directory mein hoti hai.

Examples:

| File | Purpose |
|---|---|
| `/etc/passwd` | User account information |
| `/etc/shadow` | Password hash and aging information |
| `/etc/group` | Group information |
| `/etc/default/useradd` | New user default settings |
| `/etc/login.defs` | Login and account policy settings |
| `/etc/shells` | Valid login shells |
| `/etc/nsswitch.conf` | Name Service Switch configuration |

Command:

```bash
ls /etc | head
```

Expected output:

```text
adjtime
aliases
bashrc
chrony.conf
...
```

Output system ke according different ho sakta hai.

---

## Chapter 9 - Home Directory

User login ke baad jis directory mein land karta hai, usse home directory bolte hain.

Check current user home:

```bash
echo $HOME
```

Expected output example:

```text
/home/student1
```

Check current directory after login:

```bash
pwd
```

Expected output:

```text
/home/student1
```

Usually normal users ke home directories `/home` ke andar hote hain.

Example:

```text
/home/rahul
/home/student1
/home/devops
```

Root user ka home:

```text
/root
```

---

## Chapter 10 - Home Directory Field in `/etc/passwd`

`/etc/passwd` file mein each user ka information colon-separated fields mein hota hai.

Command:

```bash
grep '^student1:' /etc/passwd
```

Expected output example:

```text
student1:x:1001:1001::/home/student1:/bin/bash
```

Fields:

| Field Number | Example | Meaning |
|---|---|---|
| 1 | `student1` | Username |
| 2 | `x` | Password placeholder; real hash `/etc/shadow` mein hai |
| 3 | `1001` | UID |
| 4 | `1001` | GID |
| 5 | empty | Comment or GECOS field |
| 6 | `/home/student1` | Home directory |
| 7 | `/bin/bash` | Default shell |

Important:

Session 6 ka main point: `/etc/passwd` ka 6th field home directory hota hai.

---

## Chapter 11 - Change Default Home Base for New Users

By default, new users ka home `/home/username` banta hai. Ye `HOME=/home` setting se aata hai.

Check default:

```bash
useradd -D | grep '^HOME'
```

Expected output:

```text
HOME=/home
```

Suppose aap new users ka home `/students/username` mein banana chahte ho.

Step 1: Create base directory:

```bash
sudo mkdir -p /students
```

Step 2: Change useradd default base directory:

```bash
sudo useradd -D -b /students
```

Step 3: Verify:

```bash
useradd -D | grep '^HOME'
```

Expected output:

```text
HOME=/students
```

Step 4: Create new user:

```bash
sudo useradd student2
```

Step 5: Check `/etc/passwd`:

```bash
grep '^student2:' /etc/passwd
```

Expected output:

```text
student2:x:1002:1002::/students/student2:/bin/bash
```

Explanation:

Now new user ka home `/students/student2` create hoga because default base directory changed.

Reset back to `/home`:

```bash
sudo useradd -D -b /home
```

---

## Chapter 12 - `/etc/skel` Skeleton Directory

`/etc/skel` ek template directory hai. Jab new user create hota hai, Linux `/etc/skel` ke files new user ke home directory mein copy karta hai.

Check skeleton directory:

```bash
ls -la /etc/skel
```

Expected output example:

```text
.bash_logout
.bash_profile
.bashrc
```

These files are hidden because they start with dot `.`.

## Hidden Files

Linux mein file ya folder ka naam dot `.` se start ho, to wo hidden hota hai.

Examples:

```text
.bashrc
.bash_profile
.config
```

View hidden files:

```bash
ls -la
```

Explanation:

| Command | Meaning |
|---|---|
| `ls` | Normal files show karta hai |
| `ls -a` | Hidden files bhi show karta hai |
| `ls -l` | Long listing format |
| `ls -la` | Long format plus hidden files |

## Add Default File for Every New User

Suppose aap chahte ho ki every new user ke home directory mein `welcome.txt` file automatically aaye.

Step 1: Create file in `/etc/skel`:

```bash
sudo sh -c 'echo "Welcome to RHEL 10 Linux practice." > /etc/skel/welcome.txt'
```

Step 2: Create new user:

```bash
sudo useradd demo1
```

Step 3: Check user home:

```bash
sudo ls -la /home/demo1
```

Expected output:

```text
.bash_logout
.bash_profile
.bashrc
welcome.txt
```

Step 4: Read file:

```bash
sudo cat /home/demo1/welcome.txt
```

Expected output:

```text
Welcome to RHEL 10 Linux practice.
```

Explanation:

New user create hone par `/etc/skel` ke files user ke home directory mein copy ho jaate hain.

## Add Default `.bashrc` Customization

`.bashrc` shell startup file hoti hai. Agar aap `/etc/skel/.bashrc` mein kuch add karte ho, new users ko wo setting by default mil sakti hai.

Example:

```bash
sudo sh -c 'echo "alias ll=\"ls -la\"" >> /etc/skel/.bashrc'
```

Now new users ke `.bashrc` mein `ll` alias available hoga.

Important: Existing users par ye change automatically apply nahi hota. Ye only future new users ke liye hota hai.

---

# Session 7 - getent, Shells, User Modification, and Logs

## Chapter 13 - What is `getent`?

`getent` means "get entries". Ye command system databases se information fetch karta hai.

It can read:

- passwd database
- group database
- hosts database
- services database

It uses NSS, which means Name Service Switch. NSS configuration mostly `/etc/nsswitch.conf` mein hoti hai.

## Check User Entry with getent

Command:

```bash
getent passwd student1
```

Expected output:

```text
student1:x:1001:1001::/home/student1:/bin/bash
```

Explanation:

`getent passwd student1` passwd database se `student1` user ki entry fetch karta hai. Ye local files ya network sources, dono se data la sakta hai depending on NSS.

## Check Group Entry

```bash
getent group student1
```

Expected output:

```text
student1:x:1001:
```

## Check NSS Configuration

```bash
grep '^passwd' /etc/nsswitch.conf
```

Expected output example:

```text
passwd:     files systemd
```

Meaning:

| Value | Meaning |
|---|---|
| `files` | Local files like `/etc/passwd` |
| `systemd` | systemd user database integration |
| `sss` | SSSD, often used in enterprise login systems |

If server uses LDAP or AD, output may include `sss`.

---

## Chapter 14 - CLI, GUI, and Shell

If user wants to interact with OS, two common ways are:

| Interface | Meaning |
|---|---|
| GUI | Graphical User Interface |
| CLI | Command Line Interface |

In CLI, the program that takes user commands and runs them is called shell.

Common shells:

```text
/bin/bash
/bin/sh
/bin/zsh
/bin/ksh
/sbin/nologin
```

On RHEL, default shell is usually Bash.

Check current shell:

```bash
echo $SHELL
```

Expected output:

```text
/bin/bash
```

## Shell Prompt

The prompt is where you type commands.

Example:

```text
[student1@server ~]$
```

Meaning:

| Part | Meaning |
|---|---|
| `student1` | Current user |
| `server` | Hostname |
| `~` | Current directory, home directory |
| `$` | Normal user prompt |
| `#` | Root user prompt |

---

## Chapter 15 - Available Shells

Check available shells:

```bash
cat /etc/shells
```

Expected output example:

```text
/bin/sh
/bin/bash
/usr/bin/sh
/usr/bin/bash
/sbin/nologin
```

Explanation:

`/etc/shells` valid login shells list karta hai.

---

## Chapter 16 - Default Shell in `/etc/passwd`

`/etc/passwd` ka 7th field user ka default shell hota hai.

Command:

```bash
grep '^student1:' /etc/passwd
```

Expected output:

```text
student1:x:1001:1001::/home/student1:/bin/bash
```

Here `/bin/bash` 7th field hai.

## Create User with Custom Shell

Command:

```bash
sudo useradd -s /bin/bash shelluser
```

Check:

```bash
getent passwd shelluser
```

Expected output:

```text
shelluser:x:1003:1003::/home/shelluser:/bin/bash
```

## Create User with No Login Shell

System users or service users ko sometimes login shell nahi dena hota.

Command:

```bash
sudo useradd -s /sbin/nologin appsvc
```

Check:

```bash
getent passwd appsvc
```

Expected output:

```text
appsvc:x:1004:1004::/home/appsvc:/sbin/nologin
```

If someone tries to login:

```bash
su - appsvc
```

Expected output example:

```text
This account is currently not available.
```

Explanation:

`/sbin/nologin` login block karta hai. Ye service accounts ke liye useful hota hai.

---

## Chapter 17 - `su` vs `su -`

`su` means switch user.

## Use `su`

Command:

```bash
su student1
```

Meaning:

User switch hota hai, but current environment mostly same rehta hai. Current directory bhi same reh sakti hai.

## Use `su -`

Command:

```bash
su - student1
```

Meaning:

Full login shell start hoti hai. User ka environment load hota hai, home directory mein land karta hai.

Check:

```bash
pwd
echo $HOME
```

Expected output:

```text
/home/student1
/home/student1
```

Comparison:

| Command | Behavior |
|---|---|
| `su username` | User switch, but full login environment nahi |
| `su - username` | Full login environment load |

Practical tip:

Mostly admin work mein `su - username` better hota hai because it behaves like a fresh login.

---

## Chapter 18 - Change User Shell

Existing user ka shell change karne ke liye `usermod` use hota hai.

Command:

```bash
sudo usermod -s /bin/bash appsvc
```

Check:

```bash
getent passwd appsvc
```

Expected output:

```text
appsvc:x:1004:1004::/home/appsvc:/bin/bash
```

Explanation:

| Command Part | Meaning |
|---|---|
| `usermod` | Existing user modify |
| `-s /bin/bash` | Shell set to `/bin/bash` |
| `appsvc` | Target username |

Set back to no login:

```bash
sudo usermod -s /sbin/nologin appsvc
```

---

## Chapter 19 - `usermod` Command

`usermod` existing user account settings modify karta hai.

Common examples:

| Task | Command |
|---|---|
| Change shell | `sudo usermod -s /bin/bash user1` |
| Change home path only | `sudo usermod -d /data/user1 user1` |
| Move home directory also | `sudo usermod -d /data/user1 -m user1` |
| Add user to group | `sudo usermod -aG wheel user1` |
| Lock account | `sudo usermod -L user1` |
| Unlock account | `sudo usermod -U user1` |

Example: Add user to `wheel` group for sudo access:

```bash
sudo usermod -aG wheel student1
```

Check:

```bash
id student1
```

Expected output example:

```text
uid=1001(student1) gid=1001(student1) groups=1001(student1),10(wheel)
```

Important:

`-aG` ka matlab append to supplementary group. Agar sirf `-G` use karte ho without `-a`, old supplementary groups replace ho sakte hain.

---

## Chapter 20 - Delete User

Delete user:

```bash
sudo userdel student2
```

Important:

`userdel student2` user account delete karta hai, but by default home directory delete nahi karta.

Check home:

```bash
ls -ld /home/student2
```

Expected output example:

```text
drwx------. 3 student2 student2 78 Jun 11 10:30 /home/student2
```

This means home directory still exists.

## Delete User with Home Directory

Command:

```bash
sudo userdel -r student2
```

Explanation:

| Option | Meaning |
|---|---|
| `-r` | User ka home directory and mail spool bhi remove karo |

Expected output:

Usually no output means success.

## Remove Non-Empty Directory

Command:

```bash
sudo rm -rf /home/student2
```

Explanation:

| Option | Meaning |
|---|---|
| `-r` | Recursive, directory ke andar ka content bhi remove |
| `-f` | Force, confirmation nahi poochega |

Warning:

`rm -rf` dangerous command hai. Wrong path diya to important data delete ho sakta hai. Always check path before running.

Safer check:

```bash
ls -ld /home/student2
```

Then delete only if path is correct.

---

## Chapter 21 - Linux Logs and `last`

Linux system activity logs store karta hai. Logs mostly `/var/log` directory mein hote hain.

Check logs directory:

```bash
ls /var/log
```

Expected output example:

```text
audit  boot.log  btmp  cron  dnf.log  messages  secure  wtmp
```

Output system configuration ke according different ho sakta hai.

## `last` Command

`last` command recent logins, reboots, and shutdowns show karta hai. Ye usually `/var/log/wtmp` file read karta hai.

Command:

```bash
last
```

Expected output example:

```text
student1 pts/0        192.168.1.10     Thu Jun 11 10:20   still logged in
reboot   system boot  5.14.0           Thu Jun 11 09:50   still running
```

Show only last 5 entries:

```bash
last -n 5
```

Explanation:

| Command | Meaning |
|---|---|
| `last` | Login history show |
| `last -n 5` | Last 5 records show |

For failed login attempts:

```bash
sudo lastb
```

Note:

`lastb` reads failed login database, usually `/var/log/btmp`.

---

# Session 8 - Shadow File, Hashing, and Password Aging

## Chapter 22 - `/etc/shadow` File

`/etc/shadow` critical system file hai. Ye users ke password hashes and password aging details store karta hai.

View one user entry:

```bash
sudo grep '^student1:' /etc/shadow
```

Expected output example:

```text
student1:$6$abcSalt$veryLongHashValue:19880:0:99999:7:::
```

Only root or privileged users can read `/etc/shadow`.

Check permissions:

```bash
sudo ls -l /etc/shadow
```

Expected output example:

```text
----------. 1 root root 1200 Jun 11 10:00 /etc/shadow
```

Permission output may vary, but normal users should not be able to read it.

---

## Chapter 23 - 9 Fields of `/etc/shadow`

Shadow file fields are separated by colon `:`.

Example:

```text
student1:$6$abcSalt$hash:19880:0:99999:7:::
```

Fields:

| Field | Example | Meaning |
|---|---|---|
| 1 | `student1` | Username |
| 2 | `$6$abcSalt$hash` | Password hash |
| 3 | `19880` | Last password change date, days since Jan 1, 1970 |
| 4 | `0` | Minimum days before password can be changed again |
| 5 | `99999` | Maximum password age |
| 6 | `7` | Warning days before password expires |
| 7 | empty | Inactive days after password expiry |
| 8 | empty | Account expiry date |
| 9 | empty | Reserved field |

Important:

Field 2 does not store actual password. It stores hash.

---

## Chapter 24 - Locked Password and `!!`

In `/etc/shadow`, password field may show `!!` or `!`.

Example:

```text
newuser:!!:19880:0:99999:7:::
```

Meaning:

User exists, but password is locked or not set yet.

Set password:

```bash
sudo passwd newuser
```

After setting password, field 2 will contain a hash.

Important safety note:

Do not manually remove `!!` from `/etc/shadow` on a real server. Some training notes say removing it can create no-password login, but on RHEL systems passwordless login is usually blocked by PAM unless special settings allow null passwords. Manual shadow editing is risky. Use proper commands like `passwd`, `passwd -l`, `passwd -u`, and `chage`.

Lock user password:

```bash
sudo passwd -l student1
```

Unlock user password:

```bash
sudo passwd -u student1
```

---

## Chapter 25 - Hashing vs Encryption

Linux passwords are stored using hashing, not normal encryption.

Simple difference:

| Concept | Meaning |
|---|---|
| Encryption | Two-way. Data encrypt and decrypt ho sakta hai if key is available |
| Hashing | One-way. Original password hash se wapas nahi nikal sakte |

When you login:

1. You enter password.
2. Linux same algorithm and salt use karke entered password ka hash banata hai.
3. Linux new hash ko `/etc/shadow` ke stored hash se compare karta hai.
4. Agar hash match hota hai, login successful.

Important:

Linux ko password yaad nahi hota. Linux ko password ka hash compare karna hota hai.

---

## Chapter 26 - Hashing Algorithms

Common algorithms:

| Algorithm | Shadow ID | Notes |
|---|---|---|
| MD5 | `$1$` | Old, not recommended for new passwords |
| SHA-256 | `$5$` | Better than MD5 |
| SHA-512 | `$6$` | Common and stronger |
| yescrypt | `$y$` | Modern Linux systems may use it |

On RHEL, default password hashing depends on system crypto/auth settings.

Check current password hashing method:

```bash
grep -E '^ENCRYPT_METHOD' /etc/login.defs
```

Expected output example:

```text
ENCRYPT_METHOD SHA512
```

If no output, system may use PAM/authselect settings.

---

## Chapter 27 - `md5sum` Command

`md5sum` file or input ka MD5 checksum generate karta hai. Ye password storage ke liye recommended nahi hai, but hash concept samajhne ke liye useful hai.

Create a file:

```bash
echo "hello" > demo.txt
```

Generate MD5:

```bash
md5sum demo.txt
```

Expected output example:

```text
b1946ac92492d2347c6235b4d2611184  demo.txt
```

Now change file:

```bash
echo "hello world" > demo.txt
md5sum demo.txt
```

Expected output will be different.

Explanation:

Small change in input gives different hash. This is called hash sensitivity.

## Hash a String

Use `echo -n` to avoid adding newline:

```bash
echo -n "password" | md5sum
```

Expected output:

```text
5f4dcc3b5aa765d61d8327deb882cf99  -
```

Explanation:

| Command Part | Meaning |
|---|---|
| `echo -n "password"` | Print password text without newline |
| `|` | Pipe output to next command |
| `md5sum` | Generate MD5 hash |

---

## Chapter 28 - Shadow Hash Format

Shadow password hash often looks like this:

```text
$6$abcSalt$VeryLongHashValue
```

Breakdown:

| Part | Meaning |
|---|---|
| `$6$` | Algorithm ID, here SHA-512 |
| `abcSalt` | Salt value |
| `VeryLongHashValue` | Final password hash |

## What is Salt?

Salt is a random string added before hashing. Salt ka main use same password ke different hashes create karna hai.

Example:

Same password:

```text
redhat123
```

Different salts can create different hashes:

```text
$6$saltA$hashvalue1
$6$saltB$hashvalue2
```

This helps protect against rainbow table attacks.

---

## Chapter 29 - Generate Password Hash with `openssl passwd`

RHEL systems usually have `openssl`.

Check:

```bash
openssl version
```

Generate SHA-512 password hash:

```bash
openssl passwd -6 'redhat123'
```

Expected output example:

```text
$6$randomSalt$longHashValue
```

Generate with custom salt:

```bash
openssl passwd -6 -salt mysalt 'redhat123'
```

Expected output example:

```text
$6$mysalt$8eJ...longHashValue
```

Explanation:

| Option | Meaning |
|---|---|
| `passwd` | OpenSSL password hash command |
| `-6` | SHA-512 based hash |
| `-salt mysalt` | Custom salt use karo |
| `'redhat123'` | Input password |

Warning:

Avoid putting real passwords directly in command history. For real work, use interactive prompt:

```bash
openssl passwd -6
```

Then type password when asked.

---

## Chapter 30 - `mkpasswd` Command

`mkpasswd` hashed password generate karne ke liye use hota hai. On RHEL, it may come from the `whois` package or may not be installed by default.

Check:

```bash
which mkpasswd
```

If missing, install package if available:

```bash
sudo dnf install -y whois
```

Generate hash:

```bash
mkpasswd --method=sha-512 'redhat123'
```

Expected output example:

```text
$6$randomSalt$longHashValue
```

If `mkpasswd` is not available, use `openssl passwd` instead.

---

## Chapter 31 - Change Password Hash Manually

Training concept:

If you generate a valid password hash and place it in `/etc/shadow`, password can be changed.

But recommended method:

```bash
sudo passwd username
```

Safer automation method:

```bash
echo 'username:redhat123' | sudo chpasswd
```

Expected output:

Usually no output means success.

Explanation:

`chpasswd` username and password pair read karta hai and safely password update karta hai.

Manual `/etc/shadow` editing avoid karo unless you are doing recovery work and you know exactly what you are doing.

---

## Chapter 32 - Password Aging with `chage`

`chage` command user password aging policies view and modify karta hai.

View password aging:

```bash
sudo chage -l student1
```

Expected output example:

```text
Last password change                                    : Jun 11, 2026
Password expires                                        : never
Password inactive                                       : never
Account expires                                         : never
Minimum number of days between password change          : 0
Maximum number of days between password change          : 99999
Number of days of warning before password expires       : 7
```

Explanation:

This output mostly `/etc/shadow` fields ko readable format mein show karta hai.

## Shadow Field 3 - Last Password Change

Field 3 stores days since Jan 1, 1970.

Example:

```text
student1:$6$hash:19880:0:99999:7:::
```

Here `19880` means password last changed 19880 days after Jan 1, 1970.

You usually do not calculate this manually. Use `chage -l`.

## Shadow Field 4 - Minimum Days

Field 4 tells minimum days user must wait before changing password again.

Set minimum days to 2:

```bash
sudo chage -m 2 student1
```

Check:

```bash
sudo chage -l student1
```

Expected output line:

```text
Minimum number of days between password change          : 2
```

Meaning:

User password change karne ke baad 2 din tak dubara password change nahi kar sakta.

## Set Maximum Password Age

Set max password age to 30 days:

```bash
sudo chage -M 30 student1
```

Expected output line in `chage -l`:

```text
Maximum number of days between password change          : 30
```

## Set Warning Days

Warn user 7 days before password expiry:

```bash
sudo chage -W 7 student1
```

## Force Password Change on Next Login

Command:

```bash
sudo chage -d 0 student1
```

Meaning:

Next login par user ko password change karna padega.

## Set Account Expiry Date

Command:

```bash
sudo chage -E 2026-12-31 student1
```

Meaning:

User account Dec 31, 2026 ke baad expire ho jayega.

Remove account expiry:

```bash
sudo chage -E -1 student1
```

---

# Practical Lab - Full RHEL 10 Implementation

This lab combines Session 6, 7, and 8.

## Lab Goal

You will:

1. Create test users.
2. Check UID and home directory.
3. Add default files using `/etc/skel`.
4. Set and change shell.
5. Use `getent`.
6. Check logs.
7. Set password and password aging.
8. Clean up users safely.

## Step 1 - Create a Test User

```bash
sudo useradd linuxdemo
sudo passwd linuxdemo
```

Expected password output:

```text
Changing password for user linuxdemo.
New password:
Retype new password:
passwd: all authentication tokens updated successfully.
```

## Step 2 - Check UID and Home

```bash
id linuxdemo
getent passwd linuxdemo
```

Expected output example:

```text
uid=1005(linuxdemo) gid=1005(linuxdemo) groups=1005(linuxdemo)
linuxdemo:x:1005:1005::/home/linuxdemo:/bin/bash
```

Explanation:

UID, GID, home directory, and shell visible hain.

## Step 3 - Check Home Directory Files

```bash
sudo ls -la /home/linuxdemo
```

Expected output:

```text
.bash_logout
.bash_profile
.bashrc
```

These files came from `/etc/skel`.

## Step 4 - Create a Default File for Future Users

```bash
sudo sh -c 'echo "This file came from /etc/skel" > /etc/skel/training-note.txt'
sudo useradd futureuser
sudo ls -la /home/futureuser
```

Expected output includes:

```text
training-note.txt
```

Explanation:

`futureuser` ke home mein new file copied hai because file was present in `/etc/skel` before user creation.

## Step 5 - Check Shell

```bash
getent passwd futureuser
```

Expected output example:

```text
futureuser:x:1006:1006::/home/futureuser:/bin/bash
```

Change shell to no-login:

```bash
sudo usermod -s /sbin/nologin futureuser
getent passwd futureuser
```

Expected output:

```text
futureuser:x:1006:1006::/home/futureuser:/sbin/nologin
```

## Step 6 - Check Login History

```bash
last -n 5
```

Expected output:

```text
recent login or reboot records
```

Exact output system ke login history par depend karta hai.

## Step 7 - Check Shadow and Password Aging

```bash
sudo grep '^linuxdemo:' /etc/shadow
sudo chage -l linuxdemo
```

Expected output:

```text
linuxdemo:$6$...:19880:0:99999:7:::
```

and readable aging policy from `chage`.

## Step 8 - Set Password Policy

```bash
sudo chage -m 1 -M 30 -W 7 linuxdemo
sudo chage -l linuxdemo
```

Expected important lines:

```text
Minimum number of days between password change          : 1
Maximum number of days between password change          : 30
Number of days of warning before password expires       : 7
```

## Step 9 - Generate Hash for Learning

```bash
openssl passwd -6 -salt training 'redhat123'
```

Expected output example:

```text
$6$training$someLongHashValue
```

Explanation:

This shows how password hash format looks. Do not use weak demo passwords in real systems.

## Step 10 - Clean Up Lab Users

```bash
sudo userdel -r linuxdemo
sudo userdel -r futureuser
```

Expected output:

Usually no output means success.

Check:

```bash
getent passwd linuxdemo
getent passwd futureuser
```

Expected output:

No output, because users are deleted.

---

# Quick Reference Cheatsheet

## User Creation and Defaults

| Task | Command |
|---|---|
| Create user | `sudo useradd user1` |
| Create user with UID | `sudo useradd -u 1500 user1` |
| Force duplicate UID | `sudo useradd -o -u 1500 user2` |
| Set password | `sudo passwd user1` |
| Show user ID | `id user1` |
| Show user entry | `getent passwd user1` |
| Show useradd defaults | `useradd -D` |
| Change default home base | `sudo useradd -D -b /students` |

## Important Files

| File | Purpose |
|---|---|
| `/etc/passwd` | User account details |
| `/etc/shadow` | Password hash and aging |
| `/etc/group` | Group details |
| `/etc/default/useradd` | useradd default settings |
| `/etc/login.defs` | Login and password policy |
| `/etc/skel` | New user default files |
| `/etc/shells` | Valid shells |
| `/etc/nsswitch.conf` | NSS database lookup order |

## Shell and User Modification

| Task | Command |
|---|---|
| Check current shell | `echo $SHELL` |
| List shells | `cat /etc/shells` |
| Create user with shell | `sudo useradd -s /bin/bash user1` |
| Create no-login user | `sudo useradd -s /sbin/nologin appsvc` |
| Change shell | `sudo usermod -s /bin/bash user1` |
| Switch user | `su user1` |
| Full switch user | `su - user1` |
| Delete user | `sudo userdel user1` |
| Delete user with home | `sudo userdel -r user1` |

## Password and Shadow

| Task | Command |
|---|---|
| Check shadow entry | `sudo grep '^user1:' /etc/shadow` |
| Lock password | `sudo passwd -l user1` |
| Unlock password | `sudo passwd -u user1` |
| View aging | `sudo chage -l user1` |
| Set min days | `sudo chage -m 1 user1` |
| Set max days | `sudo chage -M 30 user1` |
| Set warning days | `sudo chage -W 7 user1` |
| Force change next login | `sudo chage -d 0 user1` |
| Generate SHA-512 hash | `openssl passwd -6` |

---

# Final Summary

## Session 6 Key Points

- Linux users have UID and GID.
- New user ka UID automatically next available range se assign hota hai.
- Custom UID `useradd -u` se set kar sakte hain.
- Duplicate UID possible hai with `-o`, but avoid karna chahiye.
- `/etc/default/useradd` new user defaults store karta hai.
- `/etc/login.defs` login and password policies define karta hai.
- `/` root directory hai.
- Absolute path `/` se start hota hai.
- `/etc` configuration files ka main directory hai.
- User ka home directory `/etc/passwd` ke 6th field mein hota hai.
- `/etc/skel` ke files new user ke home mein copy hote hain.

## Session 7 Key Points

- `getent` system databases se entries fetch karta hai.
- Shell CLI commands ko read and execute karta hai.
- `/etc/shells` valid shells list karta hai.
- `/etc/passwd` ka 7th field default shell hota hai.
- `/sbin/nologin` no-login users ke liye use hota hai.
- `su` user switch karta hai.
- `su -` full login environment load karta hai.
- `usermod` existing user modify karta hai.
- `userdel` user delete karta hai.
- `userdel -r` user ke saath home directory bhi delete karta hai.
- Logs mostly `/var/log` mein store hote hain.
- `last` recent login and reboot history show karta hai.

## Session 8 Key Points

- `/etc/shadow` password hashes and aging details store karta hai.
- Password plain text mein store nahi hota.
- Hashing one-way process hai.
- Login ke time entered password ka hash stored hash se compare hota hai.
- Shadow hash format often `$id$salt$hash` hota hai.
- Salt same password ke different hashes create karta hai.
- `md5sum` hash concept samajhne ke liye useful hai.
- `openssl passwd -6` SHA-512 style password hash generate kar sakta hai.
- `chage` password aging policies view and modify karta hai.
- `/etc/shadow` fields password expiry, warning, inactive, and account expiry control karte hain.

## Practice Advice

Ye topics sirf read karne se strong nahi honge. RHEL 10 lab machine par commands run karo, output observe karo, and phir files check karo:

1. User create karo and UID check karo.
2. `/etc/passwd` mein user ka 6th and 7th field identify karo.
3. `/etc/skel` mein file add karo and new user create karke verify karo.
4. User shell `/bin/bash` se `/sbin/nologin` change karo.
5. `su` and `su -` ka difference test karo.
6. `getent passwd username` and `grep username /etc/passwd` compare karo.
7. Password set karo and `/etc/shadow` entry observe karo.
8. `chage -l username` run karo.
9. Password aging policy set karo.
10. Lab users ko `userdel -r` se clean up karo.

Happy Learning.
