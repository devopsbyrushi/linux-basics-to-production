# Lecture 06 - If I Stop the Server, Will I Get Charged?

[Section 01 index](../README.md)

### Step-01: Understand EC2 instance states

![EC2 billing and lifecycle](images/ec2-lifecycle.svg)

| Resource | Running | Stopped | Terminated |
|---|---|---|---|
| On-demand instance compute | Normally billed | No instance usage charge | No instance usage charge |
| EBS storage | Billed while provisioned | Can still be billed | Retained volumes can still be billed |
| Auto-assigned public IPv4 | May be billed | Normally released | Released |
| Elastic IP | May be billed | May be billed | May be billed until released |
| Snapshots | May be billed | May be billed | May be billed until deleted |

Credits and free allowances may offset eligible costs. Other commitments or resources can still incur costs. Stop is not the same as delete.

### Step-02: Stop and start a lab instance
After Lecture 07 creates an EBS-backed instance, select it in EC2, choose **Instance state → Stop instance**, and wait for `Stopped`. Start it again before practicing SSH. Its automatically assigned public IPv4 address may change; copy the new address.

### Step-03: Choose the appropriate action
Stop if you need to resume later; terminate only when the lab is finished and necessary data has been saved. Check billing and remaining resources in either case.

### References
- [EC2 lifecycle and billing](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-lifecycle.html)
- [How stop and start works](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/how-ec2-instance-stop-start-works.html)
