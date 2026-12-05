# Lecture 03 - What is an Operating System?

[Section 01 index](../README.md)

### Step-01: Introduction

An Operating System (OS) is system software that manages computer hardware and provides an environment in which applications can run.

It acts as an interface between applications and the underlying hardware. Instead of managing the CPU, memory, storage and network devices directly, applications request services from the operating system.

![How an operating system works](images/03-operating-system-architecture.png)

**Real-world example:** When you open a browser or run a web application, the operating system schedules its processes, allocates memory, and provides access to files and the network.

### Step-02: Responsibilities of an Operating System

![Four key responsibilities of an operating system](images/03-os-responsibilities.png)

| Responsibility | What it does | DevOps example |
|---|---|---|
| Process Management | Schedules CPU time and manages running processes | Run and monitor an Nginx process |
| Memory Management | Allocates and manages memory for programs | Investigate high memory usage |
| File Management | Organizes and controls access to files and directories | Read application logs and configuration files |
| Device Management | Provides access to hardware through drivers | Access storage and network interfaces |

The OS also enforces user permissions, provides networking services and helps isolate processes.

### Step-03: Examples of Operating Systems

| Operating System | Typical use cases |
|---|---|
| Linux (e.g., Ubuntu, RHEL, Amazon Linux) | Cloud servers, application hosting, containers and automation |
| Windows / Windows Server | Personal computers, enterprise applications and Windows-based server workloads |
| macOS | Personal computers and software development |
| Android | Mobile devices; built on the Linux kernel |

Linux technically refers to the kernel; a Linux distribution combines it with utilities, libraries and other software to provide a usable operating system.

### Step-04: Practical Demonstration - Identify Your Linux Operating System

Run these read-only commands once you have access to a Linux terminal. We will set up the practice environment in the upcoming lectures.

```bash
# Identify the Linux distribution and version
cat /etc/os-release

# Display the kernel name
uname -s

# Display the kernel release
uname -r

# Display memory information
free -h
```

On an Ubuntu system, `/etc/os-release` identifies the distribution as Ubuntu. The `uname -s` command typically returns `Linux`. Kernel release numbers and memory values depend on your environment.

### Step-05: Why Does an Operating System Matter to a DevOps Engineer?

Consider a web application running on a Linux server. When the application becomes slow or unavailable, a DevOps engineer may need to investigate:

- Whether the application process is running.
- Whether the server has enough CPU and memory.
- Whether application logs or other files are consuming disk space.
- Whether the network connection is working.

Understanding the operating system is the foundation for diagnosing these issues. We will learn the relevant Linux commands and troubleshooting techniques throughout this course.
