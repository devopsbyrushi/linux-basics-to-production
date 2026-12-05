# Lecture 08 - Terminate the Server After Use

[Section 01 index](../README.md)

> [!WARNING]
> Termination is permanent. Complete Lectures 09–12 first, or demonstrate termination on a separate disposable instance. You cannot SSH to a terminated instance.

### Step-01: Prepare for cleanup
Save required files and confirm the instance name, ID and region. Review the EBS delete-on-termination setting and whether any attached volumes need to be retained.

### Step-02: Terminate
1. Open EC2 → Instances.
2. Select only your lab instance.
3. Choose **Instance state → Terminate (delete) instance** and confirm.
4. Wait for the terminated state.

### Step-03: Verify resource cleanup
Check for unattached EBS volumes, snapshots and allocated Elastic IPs that were created for the lab. Delete or release only resources you own and no longer need. Review the billing dashboard for residual costs.

### Reference
- [Terminate EC2 instances](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/terminating-instances.html)
