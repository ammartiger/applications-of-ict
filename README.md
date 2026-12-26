# Applications of ICT (CS-117)

Open course material for **Applications of ICT**, a first-year undergraduate course taught at the Military College of Signals (MCS), National University of Sciences and Technology (NUST), Pakistan.

The course starts inside the machine (hardware, data, operating systems) and works outward to networks, the web, the cloud and modern AI tools. Every topic is also looked at through a **security lens**: how it works, how it gets attacked, and how it is defended.

| | |
|---|---|
| **Course code** | CS-117 |
| **Credit hours** | 2 + 1 (theory + lab) |
| **Programme** | Bachelor of Engineering in Information Security (BEIS) |
| **Semester** | Fall 2026 |
| **Prerequisite** | None |
| **Instructor** | Ammar Hassan |
| **Format** | PDF |

## Contents

- [What is in this repository](#what-is-in-this-repository)
- [Learning outcomes](#learning-outcomes)
- [Lectures](#lectures)
- [Labs](#labs)
- [Assignments](#assignments)
- [Quizzes](#quizzes)
- [Suggested study path](#suggested-study-path)
- [Tools you will need](#tools-you-will-need)
- [Books and resources](#books-and-resources)
- [Responsible use](#responsible-use)
- [What is not included](#what-is-not-included)
- [Licence and third-party material](#licence-and-third-party-material)
- [Contact](#contact)

## What is in this repository

```text
applications-of-ict/
├── course-handout.pdf    Course description, outcomes, weekly plan, grading policy
├── lectures/             9 slide decks
├── labs/                 Lab manuals and worksheets
│   └── files/            Practice files for Labs 3, 4 and 8
├── assignments/          3 assignments
├── quizzes/              3 quizzes (Quiz 2 has two versions)
├── LICENSE               CC BY-NC 4.0
└── README.md
```

Start with the [course handout](course-handout.pdf). It has the full 18-week plan, the lab list, the assessment weightages and the reading list. It describes the course as planned, so the order and titles of the lectures and labs below differ from it in places.

## Learning outcomes

By the end of the course, students should be able to:

| CLO | Outcome | Level |
|---|---|---|
| **CLO-1** | Explain the fundamental building blocks of computing systems, including hardware architecture, data representation, operating systems and computer networks, and how they integrate. | C2 (Understand) |
| **CLO-2** | Analyse emerging technologies, such as cybersecurity principles, artificial intelligence and modern AI tools, and their impacts across industries and society. | C4 (Analyse) |
| **CLO-3** | Construct and demonstrate secure, data-driven solutions for real-world problems by integrating appropriate modern ICT and AI software tools. | P4 (Apply) |

## Lectures

| # | Lecture | What it covers |
|---|---|---|
| 1 | [Welcome and the Digital World](lectures/lecture-01-welcome-and-the-digital-world.pdf) | What ICT is, the six parts of an ICT system, inside a computer, the von Neumann model, fetch–decode–execute, the memory hierarchy |
| 2 | [Data and Encoding](lectures/lecture-02-data-and-encoding.pdf) | Binary and hexadecimal, ASCII and Unicode, how images and sound become numbers, file signatures, Base64, hashing |
| 3 | [Operating Systems I: Boot, Storage and File Systems](lectures/lecture-03-os-1-boot-storage-and-file-systems.pdf) | HDD, optical and SSD storage, MBR and GPT, FAT32, NTFS and ext4, why deleted files come back, BIOS, UEFI and Secure Boot |
| 4 | [Operating Systems II: Users, Processes and Credentials](lectures/lecture-04-os-2-users-processes-and-credentials.pdf) | Accounts and privilege, processes and tokens, where Windows and Linux keep credentials, how they are attacked and defended |
| 5 | [From Blank Page to GitHub](lectures/lecture-05-from-blank-page-to-github.pdf) | Structured documents, IDEs and VS Code, version control with Git, publishing to GitHub, keeping secrets out of repositories |
| 6 | [Web Architecture](lectures/lecture-06-web-architecture.pdf) | Client and server, URLs and HTTP, frontend, backend, databases and SQL, technology stacks, CMS platforms, web security basics |
| 7 | [Your AI Toolbox](lectures/lecture-07-your-ai-toolbox.pdf) | How LLMs work, comparing AI assistants, AI for study, prompting, image and video generation, agents, connectors, MCP and skills |
| 8 | [A Packet's Journey: How the Internet Works](lectures/lecture-08-a-packets-journey.pdf) | Network hardware, packets, IP, NAT, DHCP and ARP, TCP and UDP, routing and BGP, DNS, Wireshark, attacks and defences by layer |
| 9 | [Cloud Computing](lectures/lecture-09-cloud-computing.pdf) | What the cloud is, IaaS, PaaS and SaaS, public, private and hybrid cloud, the shared-responsibility model |

## Labs

Most labs are designed for a three-hour session. Where there is a worksheet, students record their results, screenshots and answers in it.

| Lab | Material | What you do | Goes with |
|---|---|---|---|
| 1 | [Manual](labs/lab-01-setup-and-inside-the-machine.pdf) | Inspect your PC with Sysinternals, set up a Kali Linux VM, program the Little Man Computer, build an adder from logic gates | Lecture 1 |
| 2 | [Manual](labs/lab-02-data-and-encoding.pdf) | Use CyberChef for number systems, Base64, magic bytes, hashing, layered obfuscation and a small capture-the-flag | Lecture 2 |
| 3 | [Manual](labs/lab-03-disks-partitions-and-boot.pdf) · [Disk image](labs/files/aict_disk.img.gz) | Explore partitions, read a boot sector in a hex editor, recover a deleted file with Autopsy, check BIOS or UEFI boot | Lecture 3 |
| 4 | [Manual](labs/lab-04-credential-dumping-and-cracking.pdf) · [Hashes](labs/files/ntlm_hashes.txt) · [Zip](labs/files/secret.zip) | Crack weak Linux and Windows test hashes, then extract and crack local account hashes from the SAM on your own Windows VM | Lecture 4 |
| 5 | [Manual](labs/lab-05-from-blank-page-to-github.pdf) | Build a styled Word report, use VS Code, make commits, push to GitHub, merge a pull request, use `.gitignore` | Lecture 5 |
| 6 | [Handout](labs/lab-06-web-architecture-handout.pdf) · [Worksheet](labs/lab-06-web-architecture-worksheet.pdf) | Read HTTP in DevTools, edit the DOM, fingerprint a stack, write SQL, try SQL injection and XSS on a legal training site | Lecture 6 |
| 7 | [Handout](labs/lab-07-your-ai-toolbox-handout.pdf) · [Worksheet](labs/lab-07-your-ai-toolbox-worksheet.pdf) | Compare AI assistants, build a NotebookLM notebook, write strong prompts, generate media, spot fakes, connect an app safely | Lecture 7 |
| 8 | [Handout](labs/lab-08-a-packets-journey-handout.pdf) · [Worksheet](labs/lab-08-a-packets-journey-worksheet.pdf) · [Sample capture](labs/files/Lab8_sample_capture.pcapng) | Use `ipconfig`, `ping`, `tracert`, `nslookup` and `curl`, then capture DNS, TCP, HTTP, HTTPS, ARP and DHCP in Wireshark | Lecture 8 |
| 9 | [Workshop plan](labs/lab-09-packet-tracer-basics.pdf) | Install Cisco Packet Tracer, trace a ping through the OSI layers, then build star and partial-mesh networks and test link failures | Lecture 8 |
| Extra | [Handout](labs/lab-cms-wordpress-on-xampp-handout.pdf) · [Worksheet](labs/lab-cms-wordpress-on-xampp-worksheet.pdf) | Deploy WordPress on a local XAMPP stack and trace a request through all three tiers | Lecture 6 |

> **A note on numbering:** a few documents were written before the final order was settled, so the number printed inside can differ from the file name. For example, the Lab 6 handout is headed "Lab 05", and the Lab 5 manual says "Lab 4" on its cover. Follow the file names and the table above.
>
> The Lab 4 manual covers Tasks 1 to 3. Its learning outcomes and submission list also mention an LSASS task and a defence task (Tasks 4 and 5), which are not in this version.
>
> Lab 9 is written as a two-hour, teacher-led workshop. Its references to "Assessment 1" and to earlier pre-work are not part of this course.

The practice files are made up for teaching. The names, addresses, password hashes and credentials in them are fictional. `secret.zip` is password-protected on purpose, because cracking it is part of Lab 4.

## Assignments

| # | Assignment | Work | What you do |
|---|---|---|---|
| 1 | [Know Your Machine](assignments/assignment-1-know-your-machine.pdf) | Individual | Six evidence-and-explain tasks on your own computer, including memory and cache, processors, and CPU versus GPU |
| 2 | [Build It, Host It, Own It](assignments/assignment-2-build-it-host-it-own-it.pdf) | Individual and group | Publish a portfolio on GitHub Pages, run WordPress on an Azure Ubuntu VM, and manage a real domain with Cloudflare DNS |
| 3 | [Put a Business on the Map](assignments/assignment-3-put-a-business-on-the-map.pdf) | Individual | Create and verify a real Google Business Profile with the owner's permission, then analyse its data exposure and security |

## Quizzes

| # | Quiz | Type |
|---|---|---|
| 1 | [Cyber Month Poster](quizzes/quiz-1-cyber-month-poster.pdf) | Design a cybersecurity awareness poster and write a short rationale |
| 2 | Quiz on Assignment 1: [Section A](quizzes/quiz-2-assignment-1-section-a.pdf) · [Section B](quizzes/quiz-2-assignment-1-section-b.pdf) | 15-minute written quiz on the memory hierarchy (A) or CPU versus GPU (B) |
| 3 | [Advent of Cyber Walkthrough](quizzes/quiz-3-advent-of-cyber-walkthrough.pdf) | Complete a TryHackMe room, publish an analytical write-up and present it |

Due dates, marks and submission instructions in these documents belong to the Fall 2026 class. If you are studying on your own, ignore them.

## Suggested study path

1. **Read the lecture** for the topic.
2. **Do the matching lab** on your own computer or virtual machine. The labs are where most of the learning happens.
3. **Explain it back** in your own words. The "Understand" questions in Assignment 1 are good practice for this.
4. **Build something.** Assignment 2 brings Git, the web, the cloud and DNS together in one project.

| Stage | Lectures | Labs | Practice |
|---|---|---|---|
| The machine and its data | 1, 2, 3, 4 | 1, 2, 3, 4 | Assignment 1, Quiz 2 |
| Building and publishing | 5, 6 | 5, 6, Extra | Assignment 2 (portfolio) |
| Networks and the cloud | 8, 9 | 8, 9 | Assignment 2 (cloud and DNS), Assignment 3 |
| AI tools | 7 | 7 | Use the prompting and verification habits in every later task |

**For teachers:** each lecture and its lab can be used on their own. Lab manuals state their learning outcomes and tools at the start, so you can fit them into another course.

## Tools you will need

Everything is free, or has a free plan that covers the labs.

| Area | Tools |
|---|---|
| Virtual machines | VMware Workstation Pro, Kali Linux, a Windows VM (Lab 4) |
| Hardware and data | Sysinternals Suite, Little Man Computer, CircuitVerse, CyberChef |
| Disks and forensics | GNOME Disks, GParted, GHex, Autopsy |
| Credentials | John the Ripper, Hashcat, Impacket |
| Development | Microsoft Word, VS Code, Python, Git, a GitHub account |
| Web | Chrome or Edge DevTools, BuiltWith or Wappalyzer, a PortSwigger account, XAMPP, WordPress |
| Networking | Wireshark with Npcap, Cisco Packet Tracer, Windows command-line tools |
| AI | ChatGPT, Gemini, Claude, NotebookLM, Google Flow |

AI products, prices and free plans change quickly. Lecture 7 and Lab 7 describe them as they were in late 2026.

## Books and resources

**Textbooks**
- O'Leary, O'Leary and O'Leary, *Computing Essentials 2025*, McGraw-Hill
- Evans, Martin and Poatsy, *Technology in Action*, Global Edition, 18th ed., Pearson, 2024
- Vermaat et al., *Discovering Computers: Digital Technology, Data, and Devices*, 17th ed., Cengage, 2023

**Reference books**
- Arpaci-Dusseau, *Operating Systems: Three Easy Pieces* (free online)
- Kurose and Ross, *Computer Networking: A Top-Down Approach*, 8th ed., Pearson
- Nelson, Phillips and Steuart, *Guide to Computer Forensics and Investigations*, Cengage

**Online**
- CS50 (Harvard) and Elements of AI (Helsinki)
- Kurose and Ross video lectures
- [Model Context Protocol](https://modelcontextprotocol.io) documentation

## Responsible use

Some of this material, especially Lecture 4, Lab 4 and Lab 6, shows how attacks work so that you can defend against them.

- Practise **only** on your own machines and virtual machines, or on training platforms built for it.
- Never use these techniques on a network, account or website without written permission. Unauthorised access is a crime. In Pakistan it falls under the Prevention of Electronic Crimes Act (PECA) 2016.
- If you are taking this course for credit, follow your institution's rules on academic integrity and AI use. Submitting work that is not your own is plagiarism.

## What is not included

- Mid-semester, end-semester and open-ended lab papers
- Answer keys and instructor guides
- Student work, marks or any other student data
- The Windows virtual machine used in Lab 4. Use your own Windows test VM instead.

Some documents mention the LMS or Google Classroom. Those are only open to enrolled students. Where a lab tells you to download a practice file from the LMS, use the copy in [labs/files](labs/files) instead.

## Licence and third-party material

Unless noted otherwise, the original course material is © 2026 Ammar Hassan and licensed under [Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/). You may share and adapt it for non-commercial purposes if you give credit. The full text is in [LICENSE](LICENSE).

**Suggested credit:**

> Applications of ICT (CS-117) by Ammar Hassan, licensed under CC BY-NC 4.0. https://github.com/ammartiger/applications-of-ict

**This licence does not cover third-party material.** Some slides and documents include figures, screenshots, logos and quotations that belong to others and are used for teaching. They remain the property of their owners, and you need their permission to reuse them. In particular:

- Lecture 3, slides 10, 11, 16 and 17 come from teaching material based on *Guide to Computer Forensics and Investigations* (Nelson, Phillips and Steuart, Cengage)
- Some diagrams and terminal screenshots, including those on Lecture 4, slides 9, 16 and 21, come from external sources
- The NUST and MCS emblems, and all product names and logos, belong to their respective owners

If you own something used here and would like it credited differently or removed, please get in touch.

This repository is shared by the instructor. It is not an official publication of NUST or MCS.

## Contact

**Ammar Hassan**
- Website: [ammarhassan.me](https://ammarhassan.me)
- Email: [ammar.hassan@mcs.nust.edu.pk](mailto:ammar.hassan@mcs.nust.edu.pk)
- GitHub: [@ammartiger](https://github.com/ammartiger)

Found a mistake or a broken link? Please open an issue.
