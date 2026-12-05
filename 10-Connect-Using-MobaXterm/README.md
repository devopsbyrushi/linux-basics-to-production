# Lecture 10 - Connect to Linux Using MobaXterm

[Section 01 index](../README.md)

### Step-01: Install MobaXterm
Download from [MobaXterm](https://mobaxterm.mobatek.net/download.html) and open the application on Windows.

### Step-02: Create an SSH session
1. Select **Session → SSH**.
2. Enter the EC2 public IP as Remote host.
3. Specify username `ubuntu` and port `22`.
4. Open Advanced SSH settings and select **Use private key**.
5. Browse to your `.pem` key, then open the session. Verify the server fingerprint using a trusted source when prompted.

### Step-03: Verify
```bash
whoami
hostname
pwd
exit
```

MobaXterm also provides an SFTP file browser for supported SSH sessions. Avoid uploading private keys or credentials to the server.

### Reference
- [MobaXterm documentation](https://mobaxterm.mobatek.net/documentation.html)

### Common connection issues

| Symptom | Check |
|---|---|
| Connection timed out | Instance state, correct public IP, current source IP in security group, network route and local firewall |
| Permission denied (publickey) | Ubuntu username, matching private key, key file permissions |
| Host key changed | Confirm the server identity and any instance replacement before updating saved host keys |
