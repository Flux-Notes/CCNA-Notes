# 🌐 CCNA Notes

> *"The network is the computer."*
> — **John Gage, Sun Microsystems**

A structured, exam-ready documentation for the **Cisco Certified Network Associate (CCNA 200-301)** certification — built with [MkDocs Material](https://squidfunk.github.io/mkdocs-material/) and hosted on GitHub Pages.

![MkDocs](https://img.shields.io/badge/MkDocs-Material-blue?logo=materialformkdocs)
![GitHub Pages](https://img.shields.io/badge/Hosted-GitHub%20Pages-222?logo=github)
![License](https://img.shields.io/badge/License-MIT-green)
![Contributions Welcome](https://img.shields.io/badge/Contributions-Welcome-orange)
![CCNA](https://img.shields.io/badge/Cisco-CCNA%20200--301-1BA0D7?logo=cisco&logoColor=white)

---

## 📚 Topics Covered

<details>
<summary>🌐 Network Fundamentals</summary>

- Network Devices
- Interfaces and Cables
- OSI Model & TCP/IP Suite
- Ethernet LAN Switching
- IPv4 Addressing & Subnetting
- The IPv4 Header
- TCP and UDP
- IPv6
- LAN & WAN Architectures
- Virtualization & Cloud
- Client OS IP Verification

</details>

<details>
<summary>🔌 Network Access</summary>

- Switch Interfaces
- VLANs
- DTP & VTP
- Spanning Tree Protocol (STP)
- Rapid Spanning Tree Protocol (RSTP)
- EtherChannel
- CDP and LLDP
- QoS — Voice LAN
- Wireless Fundamentals, Architectures, Security & Configuration

</details>

<details>
<summary>🛣️ IP Connectivity</summary>

- Routing Fundamentals
- Static Routing
- Dynamic Routing
- RIP and EIGRP
- OSPF (Parts 1–3)
- First Hop Redundancy Protocols
- Life of a Packet

</details>

<details>
<summary>⚙️ IP Services</summary>

- DNS
- DHCP
- NAT (Static & Dynamic)
- NTP
- SNMP
- SYSLOG
- FTP and TFTP
- SSH
- QoS — Quality of Service

</details>

<details>
<summary>🔒 Security Fundamentals</summary>

- Security Fundamentals
- Standard & Extended ACLs
- AAA, TACACS & RADIUS
- Port Security
- DHCP Snooping
- Dynamic ARP Inspection
- IPsec VPNs

</details>

<details>
<summary>🤖 Automation & Programmability</summary>

- Introduction to Network Automation
- REST APIs
- JSON, XML & YAML
- Ansible, Puppet & Chef
- Software Defined Networking (SDN)
- AI/ML in Networking

</details>

---

## 🛠️ Built With

| Tool | Purpose |
|------|---------|
| [MkDocs](https://www.mkdocs.org/) | Static site generator |
| [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/) | Theme |
| [GitHub Pages](https://pages.github.com/) | Hosting |
| Markdown | Content writing |

---

## 🚀 Run Locally

Follow these steps to run the project on your machine:

### 1. Clone the repo
```bash
git clone https://github.com/Flux-Notes/CCNA-Notes.git
cd CCNA-Notes
```

### 2. Create & activate virtual environment
```bash
python -m venv venv

# Mac/Linux
source venv/bin/activate

# Windows
venv\Scripts\activate
```

### 3. Install dependencies
```bash
pip install mkdocs mkdocs-material
```

### 4. Preview locally
```bash
mkdocs serve
```
Open [http://127.0.0.1:8000](http://127.0.0.1:8000) in your browser.

### 5. Deploy to GitHub Pages
```bash
mkdocs gh-deploy
```

---

## 📁 Project Structure

```
CCNA-Notes/
├── docs/
│   ├── index.md
│   ├── NETWORK FUNDAMENTALS/
│   │   ├── Network_Devices.md
│   │   ├── Interfaces_and_Cables.md
│   │   └── ...
│   ├── NETWORK ACCESS/
│   │   ├── VLAN_Part1.md
│   │   └── ...
│   ├── IP CONNECTIVITY/
│   │   ├── OSPF_Part1.md
│   │   └── ...
│   ├── IP SERVICES/
│   │   ├── DHCP.md
│   │   └── ...
│   ├── SECURITY FUNDAMENTALS/
│   │   ├── Standard_Access_Control_Lists.md
│   │   └── ...
│   ├── AUTOMATION & PROGRAMMABILITY/
│   │   ├── REST_APIs.md
│   │   └── ...
│   └── SUPPLEMENTARY/
│       ├── Intro_to_CLI.md
│       └── Life_of_a_Packet.md
├── mkdocs.yml
├── .gitignore
└── README.md
```

---

## 🤝 Contributing

Contributions are welcome and appreciated! Whether it's fixing a typo, improving an explanation, or adding new examples — every bit helps. 🙌

### ✅ What You Can Contribute

- Fix typos or grammar mistakes
- Improve or simplify existing explanations
- Add better code examples, diagrams, or topology images
- Add missing topics or subtopics
- Fix broken links or formatting issues

---

### 📋 Contribution Steps

**1. Fork the repository**

Click the **Fork** button at the top right of this page.

**2. Clone your fork**
```bash
git clone https://github.com/your-username/CCNA-Notes.git
cd CCNA-Notes
```

**3. Create a new branch**
```bash
git checkout -b your-branch-name
# Example: git checkout -b fix/ospf-typo
# Example: git checkout -b add/eigrp-examples
```

**4. Set up the project locally**
```bash
python -m venv venv
source venv/bin/activate     # Mac/Linux
venv\Scripts\activate        # Windows

pip install mkdocs mkdocs-material
```

**5. Make your changes**

Edit the relevant `.md` file inside the `docs/` folder.

**6. Preview your changes**
```bash
mkdocs serve
```
Open [http://127.0.0.1:8000](http://127.0.0.1:8000) and verify everything looks correct.

**7. Commit your changes**
```bash
git add .
git commit -m "fix: corrected OSPF metric calculation in OSPF_Part2.md"
```

**8. Push to your fork**
```bash
git push origin your-branch-name
```

**9. Open a Pull Request**

Go to the original repo on GitHub and click **"New Pull Request"**. Describe what you changed and why.

---

### 📝 Commit Message Format

Please follow this format for commit messages:

| Prefix | When to use |
|--------|-------------|
| `fix:` | Bug fix, typo correction |
| `add:` | New content or topic added |
| `update:` | Improving existing content |
| `remove:` | Removing outdated content |
| `style:` | Formatting changes only |

**Examples:**
```
fix: corrected subnet mask example in IPv4_Addressing_Part1.md
add: added wildcard mask examples in Extended_Access_Control_Lists.md
update: improved OSPF DR/BDR explanation in OSPF_Part2.md
style: fixed code block formatting in Static_Routing_Part2.md
```

---

### 🗂️ Writing Style Guide

To keep the docs consistent, please follow these guidelines when writing content:

- Use **simple, clear language** — assume the reader is new to networking
- Always include a **config example** or diagram where applicable
- Add **expected output** after every command block
- Use admonitions for tips, warnings, and notes:
  ```
  !!! tip "Title"
      Your tip here.

  !!! warning "Title"
      Your warning here.

  !!! info "Title"
      Your info here.
  ```
- Use **tables** for comparisons (e.g., OSPF vs EIGRP)
- Keep examples **short and focused**

---

### 🐛 Reporting Issues

Found a mistake or something that can be improved?

1. Go to the [Issues](https://github.com/Flux-Notes/CCNA-Notes/issues) tab
2. Click **"New Issue"**
3. Describe the problem clearly with the file name and what needs to be fixed

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

⭐ If you find this helpful, give it a star — it keeps the motivation going!