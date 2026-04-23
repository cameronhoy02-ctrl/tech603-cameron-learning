# Linux For Dev Ops

---

## Commands

* `cd`
→ Change directory

* `cd foldername` → go into a folder
cd → go to home directory

`cd .ssh`
→ Move into the .ssh folder (where SSH keys are usually stored)

* `cd ..`
→ Go up one directory

* `cd ~`
→ Jump to your home directory from anywhere 

## Listing files

* `ls`
→ Lists files in current directory

* `ls -a`
→ Shows all files, including hidden ones (those starting with .)

* `ls -l`
→ Shows detailed info (permissions, owner, size, date)

* `ls -la`
→ Combines both: detailed + hidden files


## Security

* `chmod 400 [filename]`
→ Sets file permissions to read-only for the owner
 Commonly used for SSH private keys (required for security)

 ## SSH connection

 * `ssh -i` [keyfile] [user]@[host]
→ Connects to a remote machine using a private key

### Example:

* `ssh -i` mykey.pem ubuntu@192.168.1.1

---

## Breakdown:

-i → specifies the identity file (private key)
* `[user]` → username on the remote machine (e.g. ubuntu, ec2-user)
* `[host]` → IP address or domain

## Exit sesion:

* `exit`
→ Closes the SSH session or terminal session

## System information

* `uname`
→ Prints basic system info (usually just the kernel name, e.g. Linux)

* `uname -a`
→ Shows full system details, including:
kernel version
hostname
architecture
OS info

---

## Directory

* `whoami`

→ Prints the current logged-in user

* `pwd`

→ “Print Working Directory”
→ Shows your current location in the filesystem

---

## Processes

* `ps`

→ Shows currently running processes

Basic output includes:

process ID (PID)
terminal
CPU time
command name

Often used with flags like:

* `ps aux` → shows all processes in detail (very common)

## History

* `history`

→ Displays a list of previous commands you've run

### Example:

1.  ls
2.  cd .ssh
3. ssh -i key.pem ubuntu@host

## File downloading

* `curl [URL]`

→ Fetches data from a URL (outputs to terminal by default)

### Example:

* curl https://example.com


* `curl [URL] --output [filename]`

→ Downloads and saves to a file

### Example:

* curl https://example.com/file.zip --output file.zip


* `wget [URL]`

→ Downloads a file from the internet

## Example:

* wget https://example.com/file.zip


* `wget [URL] -O [filename]`

→ Save with a custom filename


### Example:

* wget https://example.com/file.zip -O myfile.zip

---

## File directory and management

* `mv`

→ Move or rename files

* `cp`

→ Copy files or directories

* `rm`

→ Delete files

* `rm -r`

→ Delete directories and their contents recursively

* `rm -d`

→ Remove an empty directory

* `mkdir`

→ Create a new directory

## Navigation and listing

* `cd`

→ Change directory

* `ls`

→ Lists files in the current directory

* `ls -l`

→ Detailed list view:

* permissions
* owner
* file size
* last modified date

* `touch`

→ Create a new empty file

* `file`

→ Tells you what type of file something is

* `nano`

→ Opens a file in a simple terminal text editor

* `cat`

→ Displays file contents in the terminal



## Notes

* SSH keys (.pem, .ssh) must have strict permissions → that’s why chmod 400 matters

* `cd ..` vs `cd ~:`

* .. = up one level

* ~ = home directory

* ls -la is one of the most useful combos when debugging file issues

* Use whoami after SSH → confirms you're the right user
  
* Use pwd when lost (happens a lot)
  
* Avoid history -c unless you really mean it
  
* Prefer wget for quick downloads, curl for flexibility
  
* Combine ps with grep later when you learn more (e.g. finding specific processes)