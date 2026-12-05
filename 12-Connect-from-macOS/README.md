# Lecture 12 - Connect to Linux from macOS

[Section 01 index](../README.md)

### Step-01: Open Terminal
macOS includes an SSH client. Open Terminal and verify it is available.

```bash
ssh -V
```

### Step-02: Prepare the key
```bash
cd ~/Downloads
chmod 400 linux-devops-lab.pem
```

### Step-03: Connect
Replace the sample address with your running instance public IP and use your actual key path.

```bash
ssh -i linux-devops-lab.pem ubuntu@203.0.113.10
```

Verify the remote host fingerprint before accepting it.

### Step-04: Verify and disconnect
```bash
whoami
hostname
pwd
cat /etc/os-release
exit
```

### Step-05: Complete the lab
You only need one successful SSH client for future lessons. When finished, follow [Lecture 08](../08-Terminating-an-EC2-Instance/README.md) to clean up, or stop the instance if you will resume and accept any remaining storage charges.

### Reference
- [AWS SSH client instructions](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect-linux-inst-ssh.html)

### Common connection issues

| Symptom | Check |
|---|---|
| Connection timed out | Instance state, correct public IP, current source IP in security group, network route and local firewall |
| Permission denied (publickey) | Ubuntu username, matching private key, key file permissions |
| Host key changed | Confirm the server identity and any instance replacement before updating saved host keys |
