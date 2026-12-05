# Lecture 11 - Connect to Linux Using PuTTY

[Section 01 index](../README.md)

### Step-01: Download PuTTY and PuTTYgen
Install from the [official PuTTY download page](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html).

### Step-02: Convert PEM to PPK
1. Open PuTTYgen and choose **Load** (show all files if needed).
2. Select your lab `.pem` file.
3. Choose **Save private key** and save the `.ppk` locally. Use a passphrase where appropriate; protect both private key files.

### Step-03: Configure SSH
1. Open PuTTY and enter `ubuntu@YOUR_PUBLIC_IP` as the Host Name.
2. Set port `22` and connection type SSH.
3. Under Connection → SSH → Auth → Credentials (or Auth in older versions), select the `.ppk` private key.
4. Open the connection and verify the host fingerprint before trusting it.

### Step-04: Verify and exit
```bash
whoami
hostname
pwd
exit
```

### Reference
- [AWS: Connect using PuTTY](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect-linux-inst-from-windows.html)

### Common connection issues

| Symptom | Check |
|---|---|
| Connection timed out | Instance state, correct public IP, current source IP in security group, network route and local firewall |
| Permission denied (publickey) | Ubuntu username, matching private key, key file permissions |
| Host key changed | Confirm the server identity and any instance replacement before updating saved host keys |
