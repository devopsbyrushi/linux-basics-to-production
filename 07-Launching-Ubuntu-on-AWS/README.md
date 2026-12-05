# Lecture 07 - Launching an Ubuntu Server from AWS

[Section 01 index](../README.md)

### Step-01: Lab architecture
![Ubuntu EC2 lab](images/ec2-lab.svg)

### Step-02: Configuration

| Component | Suggested lab configuration |
|---|---|
| Name | linux-devops-lab |
| Region | Your chosen region; use it consistently |
| AMI | Ubuntu Server LTS, x86_64 |
| Instance type | Small, eligible type after checking cost and account plan |
| Key pair | New RSA key pair, `.pem` format |
| Network | Public subnet with internet route, public IPv4 for this lab |
| Security group | Inbound TCP 22 from My IP only |
| Root storage | Default small EBS volume; review deletion on termination |

### Step-03: Launch
1. Open the EC2 console and choose **Launch instances**.
2. Enter the name and select the Ubuntu AMI and instance type.
3. Create a key pair and save the private key securely on your laptop. Do not upload it to GitHub.
4. Configure network access and restrict SSH to your current public IP. Do not use `0.0.0.0/0` for SSH.
5. Review storage and estimated costs, then launch the instance.

### Step-04: Verify
Wait until the instance is running and status checks pass. Copy the public IPv4 address and confirm that the SSH username for the official Ubuntu AMI is `ubuntu`. Keep the instance available for Lectures 09–12.

### References
- [EC2 SSH connections](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect-to-linux-instance.html)
