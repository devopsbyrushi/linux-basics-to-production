# Lecture 09 - Connect to Linux Using Git Bash

[Section 01 index](../README.md)

### Step-01: Install Git for Windows
Download [Git for Windows](https://git-scm.com/download/win) and open Git Bash. Git Bash supplies an SSH client; Git itself is not the remote connection protocol.

### Step-02: Locate your private key
Store your `.pem` file in a private directory on your laptop. In Git Bash, check the key and SSH client:

```bash
ssh -V
cd ~/Downloads
ls -l linux-devops-lab.pem
chmod 400 linux-devops-lab.pem
```

If Windows permissions cause an SSH error, restrict the file's Windows ACL to your account.

### Step-03: Connect to Ubuntu
Replace `203.0.113.10` with your instance public IPv4 and adapt the key filename and directory. The example address is reserved for documentation.

```bash
ssh -i linux-devops-lab.pem ubuntu@203.0.113.10
```

Verify the server host-key fingerprint against a trusted source before accepting it. Never disable host-key verification merely to bypass a warning.

### Step-04: Verify and disconnect
```bash
whoami
hostname
pwd
cat /etc/os-release
exit
```

Expected: `whoami` prints `ubuntu`, and the OS information identifies Ubuntu.

### Reference
- [Connect with an SSH client](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect-linux-inst-ssh.html)

### Common connection issues

| Symptom | Check |
|---|---|
| Connection timed out | Instance state, correct public IP, current source IP in security group, network route and local firewall |
| Permission denied (publickey) | Ubuntu username, matching private key, key file permissions |
| Host key changed | Confirm the server identity and any instance replacement before updating saved host keys |
