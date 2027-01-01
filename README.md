<a href="https://cyberdat.eu">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/hero-still.webp">
    <img src="assets/hero.webp" width="100%" alt="CyberDat. Understand the threat. Stay ahead of it.">
  </picture>
</a>

<h3 align="center">Cybersecurity and AI security, explained from the official source to the fix.</h3>

<p align="center">
  <a href="https://cyberdat.eu"><b>cyberdat.eu</b></a> · opening in early 2027
</p>

---

## What is CyberDat?

CyberDat is an independent English-language platform for people who have to understand a security problem and act on it: SOC analysts, penetration testers, administrators, developers and students.

Every story answers three questions:

1. **What happened?** In plain words first, the technical depth after that.
2. **Am I affected?** Products and versions, taken from the vendor's own data.
3. **What should I do now?** The fixed release, and what to check until it is installed.

What nobody knows yet gets its own section instead of a guess.

## Inside

<table>
  <tr>
    <td width="50%" valign="top">
      <picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/news-still.webp"><img src="assets/news.webp" width="100%" alt="A shield of hexagons in front of servers, one attack breaks through and the hole is closed"></picture>
      <p>Vulnerabilities and attacks step by step. Actively exploited ones come first, with the versions that fix them.</p>
    </td>
    <td width="50%" valign="top">
      <picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/ai-still.webp"><img src="assets/ai.webp" width="100%" alt="A processor with the layers of a model working above it"></picture>
      <p>Models, tools, hardware and the rules for them. Facts from the makers, without the advertising.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/tools-still.webp"><img src="assets/tools.webp" width="100%" alt="A shield with a lock, twelve tools turn around it"></picture>
      <p>Twelve tools for analysts and for teams that build with AI. They work in your browser.</p>
    </td>
    <td width="50%" valign="top">
      <picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/threats-still.webp"><img src="assets/threats.webp" width="100%" alt="A globe of dots with beacons on the most attacked countries"></picture>
      <p>A threat map with DDoS targets, ransomware victims and botnet servers by country, and CVE data from NVD and CISA KEV.</p>
    </td>
  </tr>
</table>

## Twelve free tools

| Tool | What it answers |
| :--- | :--- |
| **Email Header Analyzer** | Where did this email really come from? |
| **CVSS Calculator** | How severe is this vulnerability, and why? CVSS 3.1 and 4.0 |
| **Log Anonymizer** | Can I share this log without leaking customer data? |
| **LotL / LOLBAS Command Analyzer** | Is this Windows command an abuse of a built-in program? |
| **YARA / Sigma Validator & Converter** | Is my rule correct, and how does it look in Splunk, KQL or Elastic? |
| **Docker & Kubernetes Hardening Audit** | What is missing in my Dockerfile, Compose file or manifest? |
| **Prompt Injection Detector** | Does this text hide instructions for my AI agent? |
| **Prompt Injection Test Bench** | Does my own LLM application fall for harmless test injections? |
| **Agent Leak Inspector** | Does my system prompt give away secrets or internal details? |
| **MCP Security & Policy Checker** | Which risks are in my MCP configuration? |
| **MITRE ATLAS Mapper** | Which attack techniques fit my AI system? |
| **AI Model Bill of Materials** | What is my model made of, and what is undocumented? |

What you paste is analysed on your own device. One exception: if you look up a CVE in the CVSS Calculator, its number goes to our server.

## How a story is made

```mermaid
flowchart LR
    A["Official sources<br/>NVD · CISA KEV · vendor advisories"] --> B["First draft<br/>by a local AI model"]
    B --> C["Automatic checks<br/>numbers · versions · dates · names"]
    C --> D{"Approved<br/>by a human?"}
    D -- yes --> E["Published<br/>with its sources"]
    D -- no --> F["Rejected<br/>or rewritten"]
    E ~~~ S["&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"]:::space
    F ~~~ S
    classDef space fill:transparent,stroke:transparent,color:transparent
```

AI helps with the work and does not decide. The model runs on our own hardware, every story links to its sources, and nothing goes live without a person who approves it.

## Principles

- **Official sources first.** Vendor advisories, NVD and CISA before anyone's retelling.
- **No invented certainty.** If the sources do not say who is behind an attack, neither do we.
- **No attack theatre.** The threat map shows totals by country and draws no lines between countries.
- **Open about AI.** We say where it is used.

## Built with

WordPress with a theme written from scratch in PHP and plain JavaScript, Python for the background work, and an open-weight language model running locally. The moving pictures above are drawn by code, the same code that draws them on the site.

## Who is behind it

CyberDat is built by **Artem**, a penetration tester.

- **Certified:** Jr Penetration Tester (PT1), TryHackMe, and eight Cisco badges, among them Cybersecurity Essentials, Endpoint Security, and Network Support and Security. [See them on Credly](https://www.credly.com/users/artem-chuntu/badges)
- **Studying:** MSc Cyber Security at Woolf, and Cybersecurity Leadership at Saïd Business School, University of Oxford

## Contact

[info@cyberdat.eu](mailto:info@cyberdat.eu) · [LinkedIn](https://www.linkedin.com/in/artem-c-ab0249248/) · [TryHackMe](https://tryhackme.com/p/CyberDat) · [Offensive Security Journal](https://github.com/CyberDat/offensive-security-journal)

---

<p align="center"><sub>CyberDat publishes for defence and education. Test only systems you own or are allowed to test.</sub></p>
