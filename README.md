<div align="center">

<!-- HERO BANNER -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:050b08,50:063d24,100:0a2e1a&height=180&section=header&text=KRISHNA%20WALIA&fontSize=44&fontColor=39FF88&fontAlignY=35&desc=Cybersecurity%20Enthusiast%20%7C%20Full-Stack%20Developer%20%7C%20Open%20Source%20Learner&descAlignY=57&descSize=15&animation=fadeIn" width="100%" alt="Krishna Walia — Terminal Header" />

<!-- TYPING TERMINAL PROMPT -->
<a href="https://github.com/KrishnaWalia">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=18&duration=3200&pause=1200&color=39FF88&center=true&vCenter=true&width=720&height=42&lines=%3E_+Exploring+the+world+of+Cybersecurity.;%3E_+Building+secure+and+scalable+applications.;%3E_+Breaking+things+to+understand+how+they+work.;%3E_+Learning.+Building.+Contributing." alt="Typing Terminal Status" />
</a>

<br/>

<!-- TACTICAL STATUS BADGES -->
<p>
  <img src="https://img.shields.io/badge/STATUS-OPEN%20TO%20COLLAB%20%26%20GSOC-39FF88?style=for-the-badge&labelColor=050b08" alt="Status: Open to Collaboration and GSoC" />
  <img src="https://img.shields.io/badge/FOCUS-CYBERSECURITY%20%26%20FULL--STACK-063d24?style=for-the-badge&labelColor=050b08" alt="Focus: Cybersecurity and Full-Stack" />
  <img src="https://img.shields.io/badge/MINDSET-BREAK%20%E2%80%A2%20LEARN%20%E2%80%A2%20SECURE-063d24?style=for-the-badge&labelColor=050b08" alt="Mindset: Break Learn Secure" />
  <img src="https://img.shields.io/badge/ENV-LINUX%20%2F%2F%20KALI%20%2F%2F%20DOCKER-063d24?style=for-the-badge&labelColor=050b08" alt="Environment: Linux, Kali, Docker" />
</p>

</div>

---

## `krishna@soc:~$ whoami`

```yml
# krishna@soc:~$ whoami --verbose
identity:    "Krishna Walia — Computer Science Student"
interests:   ["Cybersecurity", "Ethical Hacking", "Web Application Security"]
engineering: ["Full-Stack Development", "Practical Security Tooling"]
environment: ["Linux", "Kali Linux", "Bash", "Networking Fundamentals"]
open_source: "Learning in public · Open-Source Contributor · GSoC Aspirant"
ethos:       "Break systems responsibly to understand them; engineer them cleanly to defend them."
```

---

## `krishna@soc:~$ tech_stack --list`

| Domain | Stack &amp; Tooling |
| :--- | :--- |
| `01 // Languages` | <img src="https://skillicons.dev/icons?i=c,py,js,ts,java,html,css&theme=dark" height="36" alt="C, Python, JavaScript, TypeScript, Java, HTML, CSS" /><br/><sub>C · Python · JavaScript · TypeScript · Java · HTML · CSS</sub> |
| `02 // Web Development` | <img src="https://skillicons.dev/icons?i=react,nextjs,nodejs,express,fastapi,tailwind&theme=dark" height="36" alt="React, Next.js, Node.js, Express, FastAPI, Tailwind CSS" /><br/><sub>React · Next.js · Node.js · Express · FastAPI · Tailwind CSS</sub> |
| `03 // Databases` | <img src="https://skillicons.dev/icons?i=postgres,mongodb,mysql,prisma&theme=dark" height="36" alt="PostgreSQL, MongoDB, MySQL, Prisma" /><br/><sub>PostgreSQL · MongoDB · MySQL · Prisma</sub> |
| `04 // Cybersecurity` | <img src="https://skillicons.dev/icons?i=linux,kali,bash&theme=dark" height="36" alt="Linux, Kali Linux, Bash" /> <img src="https://img.shields.io/badge/NET-Networking-063d24?style=flat-square&labelColor=050b08" height="26" alt="Networking" /> <img src="https://img.shields.io/badge/APPSEC-Web%20App%20Security-063d24?style=flat-square&labelColor=050b08" height="26" alt="Web Application Security" /><br/><sub>Linux · Kali Linux · Bash · Networking · Web Application Security</sub> |
| `05 // Developer Tools` | <img src="https://skillicons.dev/icons?i=git,github,vscode,docker&theme=dark" height="36" alt="Git, GitHub, VS Code, Docker" /><br/><sub>Git · GitHub · VS Code · Docker</sub> |

---

## `krishna@soc:~$ ./featured_projects`

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <strong>01 // <a href="https://github.com/KrishnaWalia/threatgate">ThreatGate</a></strong>
      <sub><code>WAF // JAVA</code></sub>
      <br/><br/>
      Pure Java CLI Web Application Firewall aligned 1-for-1 with a React + Vite + Tailwind frontend and shared SQL schema.
      <br/><br/>
      <strong>Problem:</strong> Inspects HTTP traffic to detect and block SQL injection, XSS, path traversal, and brute-force attacks with persistent telemetry and zero external DB setup.
      <br/>
      <strong>Highlight:</strong> 22 rules-as-data regex signatures with 3-round evasion decoding, multithreaded producer-consumer pipeline (<code>RequestBuffer</code> monitor + daemon <code>ExpirySweeperWorker</code>), sliding-window strikes, salted SHA-256 RBAC, embedded H2 JDBC storage, and a 61-assertion suite.
      <br/><br/>
      <strong>Stack:</strong> <code>Java</code> <code>H2 JDBC</code> <code>Stream API</code> <code>Multithreading</code> <code>React</code> <code>Tailwind CSS</code>
      <br/><br/>
      <a href="https://github.com/KrishnaWalia/threatgate">[Inspect Repository -&gt;]</a>
    </td>
    <td width="50%" valign="top">
      <strong>02 // <a href="https://github.com/KrishnaWalia/phishshield-x">PhishShield-X</a></strong>
      <sub><code>BROWSER SEC // AI</code></sub>
      <br/><br/>
      AI-assisted browser security companion (GRAVITON 2026) combining a Chrome Manifest V3 extension, FastAPI engine, Next.js dashboard, and Scam Arena.
      <br/><br/>
      <strong>Problem:</strong> Evaluates suspicious URLs and social-engineering messages with clear evidence while training users against fake KYC, UPI reward, and job scams.
      <br/>
      <strong>Highlight:</strong> Single-authority 3-layer scoring (heuristic rules, scikit-learn TF-IDF + Logistic Regression, optional Pydantic-validated Groq explanations capped by category), SSRF-safe (never fetches submitted URLs), privacy-first extension, and Neon PostgreSQL persistence.
      <br/><br/>
      <strong>Stack:</strong> <code>Python</code> <code>FastAPI</code> <code>Next.js</code> <code>TypeScript</code> <code>scikit-learn</code> <code>PostgreSQL</code> <code>Chrome MV3</code>
      <br/><br/>
      <a href="https://github.com/KrishnaWalia/phishshield-x">[Inspect Repository -&gt;]</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong>03 // <a href="https://github.com/KrishnaWalia/codepilot">CodePilot</a></strong>
      <sub><code>CLI AGENT // SECURE</code></sub>
      <br/><br/>
      Autonomous terminal AI coding agent (<code>v0.1.0</code>) powered remotely via Hugging Face Inference Providers with layered safety controls.
      <br/><br/>
      <strong>Problem:</strong> Enables interactive codebase inspection, planning, editing, and testing from the terminal while guarding against secret leaks and unsafe shell execution.
      <br/>
      <strong>Highlight:</strong> Explicit <code>safe</code> / <code>developer</code> / <code>custom</code> permission modes, symlink-resolved workspace confinement, <code>.env</code>/key blocking, secret redaction, mandatory confirmation for dangerous commands, optional Docker sandbox, Git-ref <code>/undo</code>, and 128 passing pytest unit tests.
      <br/><br/>
      <strong>Stack:</strong> <code>Python</code> <code>Hugging Face API</code> <code>Docker</code> <code>Git</code> <code>pytest</code>
      <br/><br/>
      <a href="https://github.com/KrishnaWalia/codepilot">[Inspect Repository -&gt;]</a>
    </td>
    <td width="50%" valign="top">
      <strong>04 // <a href="https://github.com/KrishnaWalia/KismatLab">KismatLab</a></strong>
      <sub><code>FULL-STACK // PERN</code></sub>
      <br/><br/>
      Compatibility-first local matchmaking and date-planning platform built on the PERN stack and Neon Serverless PostgreSQL.
      <br/><br/>
      <strong>Problem:</strong> Replaces swipe fatigue with 15-vector lifestyle compatibility scoring, hyper-local distance filtering, intuition-gated chat unlocks, and midpoint planning.
      <br/>
      <strong>Highlight:</strong> PostgreSQL <code>cube</code> + <code>earthdistance</code> GiST 30–40 km geospatial filtering paired with mean-centered cosine similarity ranking, real-time Socket.io chat, <code>scrypt</code> auth hashing, Drizzle ORM, and embedded <code>pglite</code> zero-config fallback.
      <br/><br/>
      <strong>Stack:</strong> <code>React</code> <code>Node.js</code> <code>Express</code> <code>PostgreSQL</code> <code>Drizzle ORM</code> <code>Socket.io</code> <code>Tailwind CSS</code>
      <br/><br/>
      <a href="https://github.com/KrishnaWalia/KismatLab">[Inspect Repository -&gt;]</a> · <a href="https://kismatlab.vercel.app">[Live Demo -&gt;]</a>
    </td>
  </tr>
</table>

> **Research Prototype — [Project Argus](https://github.com/KrishnaWalia/project-argus):** Early-stage passive-OSINT dark web threat-actor correlation scaffold (SIH26151, Team Shadow Knights) defining a multi-service Docker Compose topology across Neo4j, PostgreSQL, OpenSearch, FastAPI, and Vite.

---

## `krishna@soc:~$ tail -f security.log`

```text
+----------------------------------------------------------------------------------+
| SECURITY.LOG :: CONTINUOUS LEARNING & PRACTICE STREAM                            |
+----------------------------------------------------------------------------------+
| [LABS]        TryHackMe :: Hands-on labs, Linux privilege & security basics      |
| [SEASONAL]    Advent of Cyber :: Seasonal multi-domain security challenges       |
| [NETWORKING]  Fundamentals :: TCP/IP, DNS, HTTP/S & packet traffic inspection    |
| [SYSTEMS]     Linux & Bash :: Kali Linux workflows, shell scripting & CLI ops    |
| [APPSEC]      OWASP Top 10 :: Injection, broken auth, XSS & access control       |
| [DEFENSE]     Web App Security :: WAF rules, normalization & phishing defense    |
|               Applied in: ThreatGate (WAF) & PhishShield-X (Extension + API)     |
| [PRACTICE]    Ethical Hacking & CTFs :: Controlled enumeration & exploit labs    |
+----------------------------------------------------------------------------------+
```

---

## `krishna@soc:~$ cat current_mission`

<!-- UPDATE MISSION ITEMS BELOW AS PRIORITIES EVOLVE -->
```text
+----------------------------------------------------------------------------------+
| CURRENT_MISSION :: ACTIVE OBJECTIVES                                             |
+----------------------------------------------------------------------------------+
| [ACTIVE]    Hardening web application security skills via OWASP Top 10 & CTFs    |
| [BUILDING]  Practical security tooling & full-stack defensive applications       |
| [LEARNING]  Linux internals, network traffic analysis & secure backend patterns  |
| [TARGET]    Open-source security contributions & Google Summer of Code (GSoC)    |
+----------------------------------------------------------------------------------+
```

---

## `krishna@soc:~$ ./telemetry --github`

<div align="center">

<p>
  <img src="https://github-stats-extended.vercel.app/api?username=KrishnaWalia&show_icons=true&include_all_commits=true&count_private=true&hide_rank=true&bg_color=050b08&title_color=39FF88&icon_color=39FF88&text_color=c9d1d9&border_color=063d24&custom_title=GitHub%20Telemetry" height="175" alt="KrishnaWalia GitHub Telemetry" />
  <img src="https://github-stats-extended.vercel.app/api/top-langs/?username=KrishnaWalia&layout=compact&langs_count=6&bg_color=050b08&title_color=39FF88&text_color=c9d1d9&border_color=063d24&custom_title=Language%20Distribution" height="175" alt="KrishnaWalia Language Distribution" />
</p>

<p>
  <img src="https://streak-stats.demolab.com?user=KrishnaWalia&background=050B08&border=063D24&stroke=063D24&ring=39FF88&fire=39FF88&currStreakLabel=39FF88&sideLabels=C9D1D9&currStreakNum=FFFFFF&sideNums=FFFFFF&dates=8B949E" alt="KrishnaWalia Contribution Streak" />
</p>

<p>
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=KrishnaWalia&theme=merko" width="720" alt="KrishnaWalia Contribution Activity Graph" />
</p>

</div>

---

## `krishna@soc:~$ ./connect --channels`

<div align="center">

<p>
  <a href="https://github.com/KrishnaWalia">
    <img src="https://img.shields.io/badge/GITHUB-KrishnaWalia-39FF88?style=for-the-badge&logo=github&logoColor=39FF88&labelColor=050b08" alt="GitHub: KrishnaWalia" />
  </a>
  <!-- TODO: Replace YOUR-LINKEDIN-HANDLE with your verified LinkedIn URL -->
  <a href="https://www.linkedin.com/in/YOUR-LINKEDIN-HANDLE">
    <img src="https://img.shields.io/badge/LINKEDIN-ADD%20HANDLE%20(PLACEHOLDER)-063d24?style=for-the-badge&logo=linkedin&logoColor=39FF88&labelColor=050b08" alt="LinkedIn Placeholder" />
  </a>
  <!-- TODO: Add verified contact email or TryHackMe badge here once confirmed -->
</p>

<br/>

<p><em>"Security is not a product, but a process."</em> — <strong>Bruce Schneier</strong></p>

<br/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:050b08,50:063d24,100:0a2e1a&height=100&section=footer" width="100%" alt="Footer Wave" />

</div>
