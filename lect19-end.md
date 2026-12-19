<h2> lecture 19 and 20 </h2>

- the main things to remember are the LLM providers reasoning and language capabilities. the MCP server provides controlled access to external capabilities and data. the agent harness connects the two and manages repeated tool calling. MCP is useful because it gives AI applications a standradized way to discover and use external capabilities. the same general architecure can be used for databases, API, files, administraive syetms development tools and many other services.

**Topic: Free Software**
- in order to understand where it all began we have to look back to the 1980s where before it was common for hackers to share code and software because software itself was not considered valuable as the machines it executed on. it was Richard Stallman which was a programmer at MIT's AI lab who relized that there was a need to begin to promote the hacker ethics of sharing. because software was becoming more and more often distributed as binary code , which didnt allow hackers to make any changes to use the software differently. in 1983, he started the GNU project to create a free unix like OS and in 1985 he started the free software foundation. he also pioneered the concpet of "copy left" (joke about "copy right") for licensing software. he is also recognized as one of the orgional developers of emacs and GNU compiler
- free software means free as in ** freedom ** it provides user with the following 4 freedoms:
    0. freedom to run the program for any purpose
    1. freedom to study how the program works and change it so it does your computing as u wish (access to source code is a precondition for this)
    2. the freedom to distribute copies so you can help your neighbor 
    3. the freedom to distribute copies of your modified versions to others. by doing this you can give the whole communitya chnace to benifit from your chnages 
- wether you subscribe to this ideology not no one can deny the significant impact of his philosophy on computing. there are reportedly over 100,000 free software projects, the most notible being the Linux kernel
- because companies are smart enough to recognize the inherent value of free software and the contributions free software makes to their own revenue -> because they think why craete something new if we have something thats already there and working

<h2> lecture 21 </h1>

**Topic: Linux Permissions**
- linux/unix is a multiuser system built from teh ground up to manage strict user permissions for all files. in fact, in linux everything is a file. your harddrive is a file, mouse is a file, usb devices are files ect ect-> everything treated as a file and these files have access permissions associated with them like read, write, execute, for given users.
- the file abstraction is universal to everything in linux and allows for functional control over user acess (for both software and hardware). in addition every file has ownership and group permissions which enables users and groups of users read, write and execute access to every indivisual file or file abstraction. when you login you have an id (your username) which has specific access rights to files. when you lisy files in a directory with:
    - ls -alh
- lets start with every first character of the logn list. it indicates the type of file it is:
    - "_" : means it is a regular file, 0 bytes 
    - "d" : means directory
    - "|" : means its an asymbolic link
    - "c" : character device-> which are the devices when the system transmits data one character or one byte at a time (keyboard, serial connections, modems..)
    - "b" : blocks device (the devices where the system transmits data one block at a time, and a block is 512 bytes= 32kb, hardrives, cd/dvd, memory  ect)
    - "s": socket which is an endpoint of a connection, typically on a communication link (smtp, lmtp sockets)
    - "p" : pipe allows for communication between two processes
- the sets of 3 sets of permissions
    - "r": read
    - "w": write
    - "x": execute
    - "-": access not included
    - example: "drwx rwx rwx" the first one: drwx: the owner permissions, "rwx": the group permissions, "rwx" is everyone else's permissions
- how to calculate the weight of each permission type" its 3 lettes and each is a bit -> convert to binary with right side being lsb and left side being msb
- permissions can be chnages via command like "chmod"
    - for example "chmod 750 myfile"
        - which changes permissions to: rwx r-x --- myfile"
    - the command syntax: "chgrp groupname filename", "chown newowner filename
    - for example:
        - " _rwx -xr --- . 1 bushra apache 50k jun 23 19:44 filename
            - in case of directory:
                - (.): directory it self and count is 1
                - (..): parent directory and count is 2
                - + number subdirectories inside
- the linux directory structure: the linux directory structure standard is called the "Filesystem Hierarchy Standard" (FHS). this was established in 1994 and its current version is 3.0 and its based on the traditional BSD (berkely software distributions) filesystem hierarchy, on the top of the hierarchy:
    1. "/":
        1. "/afs": andrew filesystem and it replaces nfs, global access
        2. "/bin": essential binaries (programs) such as ping, ls, all typical commands
        3. "/boot": files to boot the system like grub
        4. "/dev": where the files that represent devices are, ex: /dev/sda which is the hardrive
        5. "/etc": configuration files for all programs
        6. "/home": home directory for users to store personal files
        7. "/lib": system libraries contains files that support binaries installed
        8. "/media": where removable media devices like CD-Roms, DVDs, floppy disk drives normally get mounted
        9. "/mnt": a directory where system admins can mount temporary directories, ex: mounting a windows files system
        10. "/opt": a directory for optional software packages that dont conform to the traditional hierarchy
        11. "/proc": files that represent system information and processes
        12. "/root": root's home directory
        13. "/run": runtime variable data since last boot
        14. "/sbin": system binaries that are used for system administrators like IP, Fdisk, IpTraf ect
        15. "/srv": data files for services provided by the system
        16. "/sys": relatively new, each device has its own directory with files showing resources allocated to them
        17. "/tmp": temporary files created by the system and users
        18. "/usr": applications and files used by users
        19. "/var": stands for variable file, files that are expected to grow in size, for example: log files, database files, ect, so anything written during execution

<h2>Lecture 22</h2>

**topic: attackers and you**
- given that machines connected to a public IP has the potential for mallicious stuff that happens to them you can guarantee : all amchines including our server is being scanned for vulnerablities constantly.
- some of the bad rumers windows gets for their security is vulnerabilities is because of studies in the early 2000s where a windowsxp machine running service pack 1 only took 4 minutes to be compromised when exposes to the ineternet windows server 2003 only took 8 hrs to be compromised.as time went on internet service providers (ISPS) started providing NAT routers as part of their service offering so that local PCswere sheilded from attackers. the ISPs did this not to provide bettwe service but because they needed to protect their networks
- if you have a mchine on a public IP it can be used by hackers for any number of things. one potential and common use is to use it as a zombie machine. for example, a mchine useed as part of a DDOS attack (distributed denial of service). th idea behind DDOS attack is simple: use the compromised machines you control as a zombie attack force to make repeated connections to a specific website/service to increase the network traffic so much that the victim's website or service unusable or completely shuts down.
- this type of attack is extremely effective if you have hundreds of thousands of machines under your control. however, there are other ways to amplify an attck. the origional "aplification attack" was known as a "smurf" attack. by modifying the header of a ping request such that the ping appears to be coming form the subnet's directed towards the victim. this doesnt happen anymore because network routers no longer allow pings to broadcast addresses. but the idea of amplification still exists. a typical amplification attack nowadaays includes a zombie atatck force, but also the use of reflectors. reflectors attack the victim as well as increase traffic reflector is some kind of public service.
- this acomplishes 2 things for the hacker:
    - sheilds the zombies from being discovered
    - amplify the attack because more machines are generating traffic
- an example for this is DDOS DNS amplification attack where open dns servers are used as reflectors for an attack. DNS requests packets from zombie machines are modifies with the victim's return IP address and sent to multiple open dns resolvers. in this case, not only the potential number of machines is amplified but also the amount of network traffic sent to vicitim is amplified. for example, for a 40 byte query to a dns server the response might be 3.2 kb meaning i can generate an 80x amplification above the number of bytes required to innitiate the attack. to this day, there are many open DNS resolvers out there waiting to be used in this fashion. in fact, most DNS servers are open by default and require system admins to configure them properly. this is some similar to how we configured our lab servers, where recursion is either limited or turned off. recurssion means in this case: resolving addresses for domains other than the domian the DNS server is resposible for other than a local subnet one should only be providing DNS inqueries for the domain the server is responsible for. 
** topic: the cloud**
- the term the "cloud" computing is extremely vague wikipedia used to say "the use of computing resources : hardware and software that are delivered as a service over a network" well that means a massively large number of things. u currently have a server that can deliver web pages and a domain service so by this definition you are cloud computing experts.

<h2> lecture 23 & 24 </h2>

- the reason cloud is so unique becuse it means differnt things to diff people. it also genrally means something specific depending on who ur talking to. youve got the icloud, micorsoft cloud, the amazon cloud and then you have terms like Iaas, Paas, Saas ect and they all mean differnt things but are all refered to as the cloud
- so when we discuss "cloud computing" we first have to define what we are talking about then and only then we can have a meaningful conversation. 
when the average person (non technical) talks about the cloud they usually mean some sort of distributed storage provided to them by some application or device (dropbox, icloud, google drive, onedrive ect). however when a technical person talks about the cloud they usually mean one of three things (and sometimes more which well look at)
    - SAAS (software as a service)
    - PASS (platform as a service)
    - IAAS (infastructure as a service)
- IAAS: its the lowest abstraction level cloud service. it bascially means outsourcing your hardware and network needs to someone else, so instead of you buying a server machine installing rocky, finding a network connection with a public IP, hooking everything up and maintaining the hardware.. you simply pay for a service whereby someone else (example AWS) worries about that for you. typically this means renting those sources from some provider. the renting of these resources for IAAS is typically in the form of renting a virtual machine on some hardware located at a server farm somewhere. for example, Amazon's cloud (in 2014) estimated 1.4 million physical servers executing a customaized Redhat Linux varient that used xen hypervisor to host a variety of virtual machines including many distributions of linux, solaris, windows and BSD operating systems on demand.
- the important thing is to understand with respect to IAAS is that you are using a virtual instance of a machine hosted by a provider and you are leaving the hardware and network maintenance to the provider. 
- the cloud in this case means we have disconnected completely our server from the underlying hardware where our server can now be hosted anywhere. on differnt hardware and or at differnt locations. it is no longer tightly coupled to a peice of hardware but rather "free" of its physical existence and can potentially exist anywhere.
- some of the fundemental benefits are:
    - you only pay for the resources you need
    - extremely reliable
    - amazon guarantees 99.95% up time per year
    - disaster recovery
    - snapshots of servers
    - redundency
- so in IAAS is an conecpt (virtual machines) with a slightly new twist being that you pay for the resources you use and manage those resources via a web application
- PAAS: the intention of paas as oppoed to iaas is to abstract away from the developer any concerns about the underlying hardware and infastructure. instead of creating deploying and managing the enviroment your application executes on, all you potentially have to do is deploy your application to a service provider. the service providers then handles all the lower level server management stuff for you. PAAS maybe considered one of teh newer paradigms with respect to cloud computing that say distributed computing hadnt already been doing previously. 
- they are a number pf PAAS providers including M&Azune, Google App Engine, AWS, Openshift
- there are some web sub catagories of PAAS that probably should be mentioned
    - BAAS (mobile) backend as a service
        - where developers use even more functionality abstracted away from them like:
            - Rest APIs for analytics, push notifications, user authentications ect
            - just frontend development leaving everything else to the provider
- another sub category of PAAS is called server less computing and sometimes called "functions as a service"
    - functions are often driven via the service provider and you are charged a fee for each event
- the highest level of abstraction is software as a service, the pyramid goes as follows:
    - applications, data: SAAS
        - runtime, middle ware, os: PAAS
            - virtualization, servers,storage, networking: IAAS
- the biggest problem with PAAS is essentially it locks you into a specific service provider. The SDKs or services utilized by a developer for a given provider are specific to that provider. you end up developing your application such that it is meant and will only execute within that specific provider's framework
- the last thing that tech folks talk about is software as a service. SAAS is not a new concept. it simply means delivering applications from the internet. John Gage was the cheife researcher for Sun Micro Systems and he said many years ago (back in 1984): "the network is the computer" and SAAS is simply the modern relization of that. SAAS is basically any application delivered over the internet.
- the question becomes: is cloud computing a good thing?
    - yes in a lot of ways it is good, because of things like conveience, ease of development ect ect. however where cloud computing has taken us is further down the road of the internet as strictly a client-server architecture, when it was meant to be a peer-to-peer architecture. so the problem with turing everything into a client server is that we are centralizing everything..this is a bad thing.becasue it can erode freedom, librity and privacy particularly when political dissent is easily squashed.so the question becomes who owns and controls your data? who is allowed to look at it? another big problem is that we are creating massive repositories of hierarchially centralized and organized data that the average person doesnt understand the agragatability or consequences of. 
- our primary ethical obligation: "hold paramount the safety, health and wellfare of the public"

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
