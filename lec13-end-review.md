# Lectures 19 to 24 Summary

## Lectures 19 & 20

### MCP recap

- The **LLM provider** supplies the reasoning and language ability.
- The **MCP server** provides controlled access to external capabilities and data.
- The **agent harness** connects the two and manages repeated tool calling.
- MCP is useful because it gives AI applications a **standardized way to discover and use external capabilities**. The same architecture works for databases, APIs, files, administrative systems, development tools and more.

### Free Software

- **History:** In the 1980s, hackers commonly shared code, because software was considered less valuable than the machines it ran on. As software increasingly shipped as **binary code**, people could no longer modify it.
- **Richard Stallman** (programmer at MIT's AI Lab) promoted the hacker ethic of sharing:
  - **1983:** started the **GNU project** to create a free Unix-like OS
  - **1985:** founded the **Free Software Foundation (FSF)**
  - Pioneered **"copyleft"** (a play on "copyright") for licensing
  - Original developer of **Emacs** and the **GNU compiler**
- "Free" means free as in **freedom**, not price. The **four freedoms**:
  - **0:** run the program for any purpose
  - **1:** study how it works and change it (source code access is a precondition)
  - **2:** distribute copies to help others
  - **3:** distribute copies of your modified versions so the community benefits
- Over 100,000 free software projects exist, the most notable being the **Linux kernel**.
- Companies value free software because it saves them from building something that already exists and works.

---

## Lecture 21: Linux Permissions

- Linux is a **multiuser** system built around strict permissions. **Everything is a file** (hard drives, mice, USB devices), and each file has **read, write and execute** permissions for given users.
- Every file has an **owner** and a **group**. Use `ls -alh` to list files with details.

### First character of the listing (file type)

| Symbol | Meaning |
|---|---|
| `-` | Regular file |
| `d` | Directory |
| `l` | Symbolic link |
| `c` | Character device (data one byte at a time: keyboard, serial, modem) |
| `b` | Block device (data in blocks: hard drives, CD/DVD, memory) |
| `s` | Socket (endpoint of a connection, such as SMTP/LMTP sockets) |
| `p` | Pipe (communication between two processes) |

### Permissions

- Three sets of three: **owner, group, everyone else**. Symbols are `r`, `w`, `x`, and `-` (not granted).
- Example: `drwxrwxrwx` means a directory where owner, group and others all have rwx.
- Each permission is a **bit**, read as binary with the left as the most significant bit: **r = 4, w = 2, x = 1**.
- **Commands:**
  - `chmod 750 myfile` gives `rwx r-x ---`
  - `chgrp groupname filename`
  - `chown newowner filename`
- In a listing, the link count for a directory reflects `.` (itself), `..` (parent) and its subdirectories.

### Filesystem Hierarchy Standard (FHS)

- Established in **1994**, current version **3.0**, based on the traditional **BSD** hierarchy.

| Directory | Purpose |
|---|---|
| `/afs` | Andrew filesystem (replaces NFS, global access) |
| `/bin` | Essential binaries (`ls`, `ping`) |
| `/boot` | Boot files (GRUB) |
| `/dev` | Device files (`/dev/sda` is the hard drive) |
| `/etc` | Configuration files for programs |
| `/home` | Users' personal files |
| `/lib` | System libraries supporting the binaries |
| `/media` | Mount point for removable media (CDs, DVDs) |
| `/mnt` | Temporary mounts by admins (for example a Windows filesystem) |
| `/opt` | Optional software that doesn't follow the usual hierarchy |
| `/proc` | System information and processes |
| `/root` | Root's home directory |
| `/run` | Runtime data since last boot |
| `/sbin` | System admin binaries (`ip`, `fdisk`, `iptraf`) |
| `/srv` | Data for services the system provides |
| `/sys` | Per-device directories showing allocated resources |
| `/tmp` | Temporary files |
| `/usr` | Applications and files used by users |
| `/var` | Variable data that grows (logs, databases) |

---

## Lecture 22: Attackers and the Cloud

### Attackers and you

- Any machine on a public IP is **constantly scanned for vulnerabilities**.
- **Early 2000s studies:** an unpatched Windows XP (SP1) was compromised in about **4 minutes** online, and Windows Server 2003 in about **8 hours**. ISPs then began providing **NAT routers**, mainly to protect their own networks.
- **Zombie machines:** compromised machines used for attacks such as **DDoS** (distributed denial of service). Many zombies repeatedly connect to a target until it becomes unusable or shuts down.
- **Smurf attack** (the original amplification attack): a ping with a spoofed source address was sent to a subnet's broadcast address, so every host replied to the victim. It no longer works because routers block pings to broadcast addresses.
- **Modern amplification** uses **zombies plus reflectors** (public services). This:
  - **Shields the zombies** from discovery
  - **Amplifies** the attack with more machines generating traffic
- **DNS amplification:**
  - Zombies send DNS queries with the **victim's IP forged as the return address** to many **open DNS resolvers**.
  - A **40-byte query** can produce a **3.2 KB response**, about **80x amplification**.
  - Most DNS servers are open by default, so admins must configure them. **Recursion** (resolving names for domains the server isn't responsible for) should be limited or off. A server should only answer queries for its own domain.

### What is "the cloud"?

- The term is vague. Wikipedia's definition was roughly *computing resources (hardware and software) delivered as a service over a network*. Under that definition, your own web and domain servers count.

---

## Lectures 23 & 24: Cloud Computing

- "Cloud" means different things to different people, so **define it first**.
- **Non-technical people:** distributed storage (Dropbox, iCloud, Google Drive, OneDrive).
- **Technical people:** usually **IaaS, PaaS or SaaS**.

### IaaS (Infrastructure as a Service)

- The **lowest abstraction level**: you outsource hardware and networking.
- You rent a **virtual machine** on hardware in a server farm instead of buying a server, installing an OS, arranging a public IP and maintaining everything.
- Example: Amazon's cloud in **2014** had about **1.4 million physical servers** running a customized Red Hat Linux variant with the **Xen hypervisor**, hosting Linux, Solaris, Windows and BSD VMs on demand.
- Your server is **decoupled from physical hardware** and can live anywhere.
- **Benefits:** pay only for what you use, high reliability (Amazon guaranteed **99.95% uptime**), disaster recovery, **snapshots**, redundancy.
- Virtual machines aren't new. The twist is paying per use and managing resources through a web application.

### PaaS (Platform as a Service)

- Abstracts away hardware and infrastructure: you **deploy your application** and the provider handles the lower-level server management.
- Providers: Microsoft Azure, Google App Engine, AWS, OpenShift.
- **Sub-categories:**
  - **BaaS (Backend as a Service):** REST APIs for analytics, push notifications, authentication and so on, so developers do **only frontend work**.
  - **Serverless / Functions as a Service:** functions are triggered by events and you are **charged per event**.
- **Biggest problem: vendor lock-in.** SDKs and services are provider-specific, so your app only runs in that provider's framework.

### SaaS (Software as a Service)

- Delivering applications over the internet. It isn't a new concept.
- John Gage of Sun Microsystems said in **1984**: *"the network is the computer."*

### The stack

| Level | Layers |
|---|---|
| SaaS | Applications, data |
| PaaS | Runtime, middleware, OS |
| IaaS | Virtualization, servers, storage, networking |

### Is the cloud a good thing?

- **Pros:** convenience, ease of development.
- **Cons:**
  - It pushes the internet further toward a strict **client-server** model when it was meant to be **peer-to-peer**.
  - **Centralization** can erode freedom, liberty and privacy, and make political dissent easy to suppress.
  - Key questions: **who owns and controls your data, and who can look at it?**
  - Huge centralized repositories have consequences (aggregation) that the average person doesn't understand.
- **Primary ethical obligation:** *"hold paramount the safety, health and welfare of the public."*

---

## Practice Questions

### 🟢 Easy

1. Who started the GNU project, and in what year?
2. What does "free" mean in "free software"?
3. What does the first character `d` mean in an `ls -l` listing? What about `l`?
4. Which directory holds configuration files?
5. What does DDoS stand for?
6. Name the three technical meanings of "cloud" computing.
7. Which cloud model is the lowest level of abstraction?

### 🟡 Medium

8. List the four freedoms of free software.
9. What is copyleft, and who pioneered it?
10. What numeric value does `chmod 750` set, and what does it mean for owner, group and others?
11. Explain the difference between a character device and a block device, with an example of each.
12. What is the difference between `/bin` and `/sbin`? And between `/etc` and `/var`?
13. What is a zombie machine, and how is it used in an attack?
14. Why did ISPs start providing NAT routers?
15. Name three benefits of IaaS.
16. What is BaaS? What is serverless computing?

### 🔴 Hard

17. Convert `rwxr-x---` to its numeric (octal) form, and write the `chmod` command to apply it to `report.txt`.
18. Explain why a user with permissions `r--` on a script cannot run it, and what you would change.
19. Explain how a DNS amplification attack works, including the roles of the zombies, the reflectors and the forged IP. Calculate the amplification factor for a 40-byte query that produces a 3.2 KB response.
20. Why are open DNS resolvers a problem, and what configuration change from your lab servers prevents abuse?
21. Compare the smurf attack with modern reflector-based attacks. Why does the smurf attack no longer work?
22. A startup wants to run a custom Linux server with full OS control. Another just wants to upload a web app and not manage servers. Which cloud models fit each, and why?
23. What is vendor lock-in in PaaS, and why does it happen?
24. Using the stack, explain what you manage and what the provider manages under IaaS, PaaS and SaaS.
25. Argue why the shift to cloud computing may harm privacy and freedom. Include the idea of the internet's original peer-to-peer design.
26. Why does the lecture say that, by the Wikipedia definition, students running their own web and domain servers are already "cloud computing experts"? Is that definition useful?

---

## Answer Key

1. Richard Stallman, 1983.
2. Free as in **freedom**, not price.
3. `d` is a directory; `l` is a symbolic link.
4. `/etc`.
5. Distributed denial of service.
6. IaaS, PaaS and SaaS.
7. IaaS.
8. (0) Run the program for any purpose. (1) Study and change it (needs source code). (2) Distribute copies. (3) Distribute your modified versions.
9. A licensing approach that uses copyright law to keep software free, a play on "copyright". Stallman pioneered it.
10. `rwx r-x ---`: owner can read, write and execute (7), group can read and execute (5), others have no access (0).
11. A character device transfers data one character/byte at a time (keyboard, serial port, modem). A block device transfers data in blocks (hard drives, CD/DVD, memory).
12. `/bin` holds essential commands for all users (`ls`, `ping`); `/sbin` holds system administration tools (`ip`, `fdisk`). `/etc` holds configuration files; `/var` holds data that grows during execution (logs, databases).
13. A compromised machine under an attacker's control. Large numbers of them repeatedly connect to a target to flood it with traffic (DDoS).
14. To protect their own networks, not mainly to improve service. NAT also shielded customers' local PCs.
15. Any three: pay only for resources used, high reliability (99.95% uptime), disaster recovery, snapshots, redundancy.
16. BaaS: provider supplies backend functionality (REST APIs for analytics, push notifications, authentication), so developers only build the frontend. Serverless/FaaS: functions run on events, and you are charged per event.
17. r=4, w=2, x=1 gives owner 7, group 5, others 0, so **750**. Command: `chmod 750 report.txt`.
18. Running a script requires the execute (`x`) permission. Add it, for example with `chmod u+x` or a numeric mode that includes `x`.
19. Zombies send DNS queries with the **victim's IP forged as the source** to many **open resolvers** (the reflectors). The resolvers send their large responses to the victim. This hides the zombies and multiplies traffic. 3.2 KB / 40 bytes = 3200 / 40 = **80x**.
20. Most DNS servers are open by default, so attackers can use them as reflectors. Limit or turn off **recursion** so the server only answers queries for its own domain.
21. Smurf: a ping with a forged source was sent to a broadcast address so every host on the subnet replied to the victim. Routers no longer forward pings to broadcast addresses. Modern attacks use zombies plus reflectors (public services) for amplification and to hide the attackers.
22. The first needs **IaaS** (a rented VM with full OS control). The second fits **PaaS** (deploy the app and let the provider manage the servers).
23. Your app is built with a specific provider's SDKs and services, so it only runs in that provider's framework and is hard to move.
24. IaaS: provider manages virtualization, servers, storage and networking; you manage the OS, runtime and up. PaaS: provider also manages runtime, middleware and the OS; you manage the application and data. SaaS: provider manages everything, including the application.
25. The internet was meant to be peer-to-peer, but cloud services centralize everything into client-server systems. That erodes freedom, liberty and privacy, makes dissent easier to suppress, raises questions of who owns and can view your data, and creates huge aggregated repositories whose consequences the average person doesn't understand.
26. The definition (resources delivered as a service over a network) is so broad that any server delivering web pages or DNS qualifies. It shows why the term is vague and must be defined before discussing it.

---

## Things to Double-Check in Your Notes

- **Symbolic link symbol:** your notes use `|`, but it is `l`. The regular file symbol is `-`, not `_`.
- **Block size:** "512 bytes = 32 KB" is incorrect. 512 bytes is 0.5 KB. Check what your instructor means.
- **Example listing:** `_rwx -xr ---` should be written `-rwx r-x ---`.
- **Link count:** a directory's link count is normally 2 plus its number of subdirectories. Your notes list `.` as 1 and `..` as 2, which is a bit garbled.
- **"PASS"** should be **PaaS**, and "M&Azune" is **Azure**.
- **Stack labels:** the usual diagram shows who manages what. Your notes label the layers by service type, so I kept your wording.
