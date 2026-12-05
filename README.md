<div align="center">

# Filip Fagerström

### 💻 Self-taught developer · 🐧 Linux · 🤖 Claude Code · 📍 Stockholm, Sweden

**📚 Currently studying at Komvux (Swedish adult education)**<br>
**🐧 I daily-drive Fedora Linux**

[![Email](https://img.shields.io/badge/Email-filip.fagerstrom%40polarsystems.net-D14836?style=for-the-badge&logo=maildotru&logoColor=white)](mailto:filip.fagerstrom@polarsystems.net)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/filip-fagerstr%C3%B6m-41741b2a7/)
[![Discord](https://img.shields.io/badge/Discord-Message_me-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.com/users/1250010334744285190)

[![Website](https://img.shields.io/badge/Website-polarsystems.net-1B1A18?style=for-the-badge&logo=googlechrome&logoColor=white)](https://www.polarsystems.net)
[![Docs](https://img.shields.io/badge/Docs-docs.polarsystems.net-1B1A18?style=for-the-badge&logo=readthedocs&logoColor=white)](https://docs.polarsystems.net)
[![Community](https://img.shields.io/badge/Community-Join_the_Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/JUjhp4tD4j)

</div>

---

## 👋 Profile

I build [PolarSystems](https://github.com/fagerstromfilip/PolarSystems): a self-hosted, AGPL **Minecraft & Stormworks server manager** with a **Discord bot** ([www.polarsystems.net](https://www.polarsystems.net), [docs](https://docs.polarsystems.net)).

I am a self-taught developer who designs, builds and operates complete systems on my own hardware: from the database migration and the Kotlin service to the systemd unit, the nginx configuration and the CI pipeline. AI is an integral part of how I work, within a defined review process.

| 🎯 Focus | 🛠️ Main languages | 🌱 Learning |
|---|---|---|
| Backend, self-hosting and AI-assisted development | Kotlin, Java, Lua | Rust |

## 🧰 Tech stack

**💬 Languages**<br>
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Lua](https://img.shields.io/badge/Lua-2C2D72?style=flat-square&logo=lua&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-003B57?style=flat-square)
![Shell](https://img.shields.io/badge/Shell-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![HTML](https://img.shields.io/badge/HTML-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-663399?style=flat-square&logo=css&logoColor=white)

**🧩 Frameworks and data**<br>
![Ktor](https://img.shields.io/badge/Ktor-087CFA?style=flat-square&logo=ktor&logoColor=white)
![JDA](https://img.shields.io/badge/JDA-5865F2?style=flat-square&logo=discord&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)

**🐧 Infrastructure and tooling**<br>
![Linux](https://img.shields.io/badge/Linux-222222?style=flat-square&logo=linux&logoColor=white)
![Debian](https://img.shields.io/badge/Debian-A81D33?style=flat-square&logo=debian&logoColor=white)
![Fedora](https://img.shields.io/badge/Fedora-51A2DA?style=flat-square&logo=fedora&logoColor=white)
![systemd](https://img.shields.io/badge/systemd-222222?style=flat-square)
![nginx](https://img.shields.io/badge/nginx-009639?style=flat-square&logo=nginx&logoColor=white)
![Podman](https://img.shields.io/badge/Podman-892CA0?style=flat-square&logo=podman&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Gradle](https://img.shields.io/badge/Gradle-02303A?style=flat-square&logo=gradle&logoColor=white)

**🤖 AI**<br>
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=claude&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=claude&logoColor=white)

**🌱 Currently learning**<br>
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)

## 🤖 AI-assisted development

I use AI daily, mainly Claude Code, for planning, implementation, testing and review.

- **Structured agent workflow:** a coordinating model plans and splits the work, smaller models implement it and a stronger model advises and reviews
- **Written review policy:** security-relevant changes are reviewed before they are committed ([review policy](https://github.com/fagerstromfilip/PolarSystems-Backend/blob/main/docs/review-policy.md))
- **Verification before trust:** changes go through automated builds, tests and secret scanning ([CI](https://github.com/fagerstromfilip/PolarSystems/blob/rawhide/.github/workflows/ci.yml))
- **Certified:** Azure AI Fundamentals and four Claude Academy courses ([see certificates](#-certificates))

## 💡 Competencies

*Expand a section for details and links to the source code.*

<details>
<summary><b>⚙️ Backend development</b> · Kotlin, Java, SQL</summary>
<br>

- Web services and WebSocket communication with Ktor
- Multi-module Gradle project with shared libraries ([source](https://github.com/fagerstromfilip/PolarSystems/tree/rawhide/kt))
- Discord bot with a local scam and spam scanner ([PolarBot](https://github.com/fagerstromfilip/PolarSystems/tree/rawhide/kt/polarbot))
- Scanner engine as a separate library with no Discord dependency ([polar-scan](https://github.com/fagerstromfilip/PolarSystems/tree/rawhide/kt/polar-scan))
- Versioned SQL migrations ([migrations](https://github.com/fagerstromfilip/PolarSystems/tree/rawhide/kt/polarbot/migrations))
- Accounts and web dashboard ([polarweb](https://github.com/fagerstromfilip/PolarSystems/tree/rawhide/kt/polarweb), [account design](https://github.com/fagerstromfilip/PolarSystems-Backend/blob/main/docs/accounts-design.md))

</details>

<details>
<summary><b>🐧 Linux & operations</b> · systemd, nginx, shell</summary>
<br>

- systemd services, install and deploy scripts ([deploy](https://github.com/fagerstromfilip/PolarSystems/tree/rawhide/deploy))
- nginx configuration with security headers ([nginx](https://github.com/fagerstromfilip/PolarSystems/tree/rawhide/deploy/nginx))
- Backup tooling ([backup.sh](https://github.com/fagerstromfilip/PolarSystems/blob/rawhide/deploy/linux/backup.sh))
- Installers for Linux, Windows and macOS ([install](https://github.com/fagerstromfilip/PolarSystems/tree/rawhide/install))
- A self-hosted Debian server at home, backed up with snapshots

</details>

<details>
<summary><b>✅ Testing, CI & security</b> · GitHub Actions</summary>
<br>

- CI that builds and tests every module and lints shell scripts ([ci.yml](https://github.com/fagerstromfilip/PolarSystems/blob/rawhide/.github/workflows/ci.yml))
- Automated releases ([release.yml](https://github.com/fagerstromfilip/PolarSystems/blob/rawhide/.github/workflows/release.yml))
- Browser tests, including accessibility and no-JavaScript checks ([browser-tests](https://github.com/fagerstromfilip/PolarSystems/tree/rawhide/kt/browser-tests))
- Secret scanning with gitleaks, dependency updates with Dependabot ([security policy](https://github.com/fagerstromfilip/PolarSystems/blob/rawhide/SECURITY.md))

</details>

<details>
<summary><b>🎮 Lua & game integrations</b></summary>
<br>

- Stormworks server addon: vehicle limits, anti-lag, economy, moderation ([PolarScript](https://github.com/fagerstromfilip/PolarSystems/tree/rawhide/polarscript))
- Lua test suite driven from Rust ([polarscript-tests](https://github.com/fagerstromfilip/PolarSystems/tree/rawhide/crates/polarscript-tests))
- Connecting Minecraft servers to Discord ([PolarBridge](https://github.com/fagerstromfilip/PolarSystems/tree/rawhide/polarbridge))

</details>

<details>
<summary><b>🦀 Rust</b> · learning</summary>
<br>

- Terminal app for a support mailbox, with mouse and keyboard control ([polarsupport](https://github.com/fagerstromfilip/PolarSystems-Backend/tree/main/polarsupport))

</details>

<details>
<summary><b>📝 Documentation</b></summary>
<br>

- Public documentation site with install, update, rollback and troubleshooting guides ([docs.polarsystems.net](https://docs.polarsystems.net))
- [Contributing guide](https://github.com/fagerstromfilip/PolarSystems/blob/rawhide/CONTRIBUTING.md) and [changelog](https://github.com/fagerstromfilip/PolarSystems/blob/rawhide/CHANGELOG.md)

</details>

## 🎓 Certificates

| Certificate | Issuer |
|---|---|
| [**Microsoft Certified: Azure AI Fundamentals**](https://www.credly.com/badges/8c81126b-7aa1-448e-99a3-f2bc7c34861a) | Microsoft |
| [Claude Code 101](https://academy.claude.com/verify/e1b1ff3dc009d1499b9b284b189c874b) | Claude Academy |
| [Claude 101](https://academy.claude.com/verify/244105625d13100e0a7d89876dfa18d1) | Claude Academy |
| [Introduction to Claude Cowork](https://academy.claude.com/verify/e8b2660fa97c19413d3aa005bcc47430) | Claude Academy |
| [AI Capabilities and Limitations](https://academy.claude.com/verify/adffd110ba768e992bba30f7df91c704) | Claude Academy |

## 🔄 How I work

- 🤖 **I build with AI:** Claude Code is my main tool for planning, writing, testing and reviewing code
- 🐧 **Fedora Linux is my daily driver,** with KDE Plasma, and I am in the terminal nearly every day
- 🔍 **I learn how things actually work**, all the way down
- 🔨 **If no good solution exists, I build one**
- ✅ **I automate and verify:** tests, CI and repeatable deploys
- 🌍 **I value open source** and collaboration

## 🚀 Featured work

| Project | What it is | Stack |
|---|---|---|
| [**PolarSystems**](https://github.com/fagerstromfilip/PolarSystems) | Self-hosted Minecraft & Stormworks server manager and anti-scam Discord bot (AGPL) | Kotlin · Java · Lua · SQL |
| [**PolarSystems-Backend**](https://github.com/fagerstromfilip/PolarSystems-Backend) | Accounts service and support mail client | Kotlin · Rust |
| [**PolarSystems-Website**](https://github.com/fagerstromfilip/PolarSystems-Website) | Website, docs and go-live scripts | HTML · CSS · Python · Shell |

<details>
<summary><b>📖 Background</b></summary>
<br>

I started with Scratch in school at around 8, went to a Hello World! camp where I tried everything from code to 3D printing, and began writing real code around 13: Lua in Stormworks. My first program added two numbers. PolarSystems started as a Minecraft server for me and two friends, and grew from there.

</details>

---

<div align="center">

**📫 Want to talk code, Linux or game servers?** [Get in touch by email](mailto:filip.fagerstrom@polarsystems.net).

</div>
