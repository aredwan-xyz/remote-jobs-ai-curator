<div align="center">

# 💻 Remote Tech Jobs Curator

### Every remote tech role on the internet — automatically tracked, curated & committed daily.

[![GitHub stars](https://img.shields.io/github/stars/aredwan-xyz/remote-jobs-ai-curator?style=social)](https://github.com/aredwan-xyz/remote-jobs-ai-curator/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/aredwan-xyz/remote-jobs-ai-curator?style=social)](https://github.com/aredwan-xyz/remote-jobs-ai-curator/network/members)
[![GitHub last commit](https://img.shields.io/github/last-commit/aredwan-xyz/remote-jobs-ai-curator?style=flat-square&color=green&label=last%20update)](https://github.com/aredwan-xyz/remote-jobs-ai-curator/commits/main)
[![Automated](https://img.shields.io/badge/🤖%20automated-daily%207am%20UTC-blue?style=flat-square)](https://github.com/aredwan-xyz/remote-jobs-ai-curator/actions)
[![Sources](https://img.shields.io/badge/sources-4%20job%20boards-orange?style=flat-square)](#sources)
[![Roles](https://img.shields.io/badge/role%20categories-11-6f7fb0?style=flat-square)](#role-categories)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)

### **[🌐 Live Site →](https://aredwan-xyz.github.io/remote-jobs-ai-curator/)**

**[💼 Today's Listings](#latest-listings) · [📚 Full Archive](ARCHIVE.md) · [⭐ Star this repo](https://github.com/aredwan-xyz/remote-jobs-ai-curator)**

</div>

---

## 💡 What is this?

**Remote Tech Jobs Curator** automatically scrapes **4 major remote job boards** every morning, classifies every listing into a **role category by its title**, and commits a clean markdown + JSON snapshot — so you can filter to exactly the kind of role you want.

- ✅ **Zero manual effort** — GitHub Actions does everything
- ✅ **Filterable by role** — Engineering, AI/ML, Data, DevOps/Infra, Frontend, Backend, Full-Stack, Mobile, Security, QA/Testing, Product & Design
- ✅ **Title-only classification** — no false positives from company "about us" boilerplate mentioning AI/tech buzzwords for unrelated roles
- ✅ **Salary info** included where available
- ✅ **Full archive** — track market trends over time
- ✅ **Free forever** — no API keys, no subscriptions
- ✅ **Forkable** — customize for any role category in minutes

---

## 🔴 Latest Listings

<!-- LATEST-START -->
<!-- auto-updated: 2026-12-20 -->
**Latest listings: [Sunday, 2026-12-20](jobs/2026-12-20.md)** - 484 remote tech jobs

| Role | Company | Category | Source |
|------|---------|----------|--------|
| [Azure Cloud Engineer I](https://remoteOK.com/remote-jobs/remote-azure-cloud-engineer-i-rackspace-1139280) | Rackspace | DevOps / Infra | RemoteOK |
| [Principal Security Engineer â Threat Detection & Resp…](https://remoteOK.com/remote-jobs/remote-principal-security-engineer-threat-detection-response-cdw-1139278) | CDW | Security | RemoteOK |
| [Software Engineer III - AI SDLC Engineer (Remote)](https://remoteOK.com/remote-jobs/remote-software-engineer-iii-ai-sdlc-engineer-remote-crowdstrike-1139276) | CrowdStrike | AI / ML | RemoteOK |
| [AI Solutions Specialist Editor](https://remoteOK.com/remote-jobs/remote-ai-solutions-specialist-editor-thomson-reuters-1139269) | Thomson Reuters | AI / ML | RemoteOK |
| [Product Manager](https://remoteOK.com/remote-jobs/remote-product-manager-super-dispatch-1139266) | Super Dispatch | Product & Design | RemoteOK |
| [Full Stack Engineer III - Infrastructure team (Remote)](https://remoteOK.com/remote-jobs/remote-full-stack-engineer-iii-infrastructure-team-remote-crowdstrike-1139237) | CrowdStrike | Full-Stack | RemoteOK |
| [Senior Full Stack Software Engineer (C#/.NET and Angula…](https://remoteOK.com/remote-jobs/remote-senior-full-stack-software-engineer-c-net-and-angular-motorola-solutions-1139236) | Motorola Solutions | Full-Stack | RemoteOK |
| [Director of AI Operations](https://remoteOK.com/remote-jobs/remote-director-of-ai-operations-appgate-cybersecurity-inc-1139215) | AppGate Cybersecurity, Inc. | AI / ML | RemoteOK |
| [Senior Manager, AI-Enabled Operations](https://remoteOK.com/remote-jobs/remote-senior-manager-ai-enabled-operations-tilt-1139157) | Tilt | AI / ML | RemoteOK |
| [Senior Backend Engineer (Python), AI Platform: AI Model…](https://remoteOK.com/remote-jobs/remote-senior-backend-engineer-python-ai-platform-ai-model-services-gitlab-1139129) | GitLab | AI / ML | RemoteOK |

_🔄 Updated daily · [View all 484 jobs →](jobs/2026-12-20.md)_
<!-- LATEST-END -->

---

## 📡 Sources

| Job Board | Query strategy |
|-----------|-------|
| 🌍 **RemoteOK** | General feed + 11 category tags, classified by title |
| 💼 **Remotive** | 7 categories (software-dev, data, devops, design, product, qa, all-others) |
| 🏠 **WeWorkRemotely** | 8 RSS feeds (programming, data science, design, devops, product, full-stack, backend, frontend) |
| 🤖 **Jobicy** | General feed (200 most recent), classified by title |

Every source is queried broadly, then every listing is independently classified by **its own title** — the source's own tags/categories are never trusted as a filter signal (they're too permissive; see [`fetch_jobs.py`](fetch_jobs.py) for the false-positive cases that drove this).

---

## 🎯 Role Categories

`AI / ML` · `Engineering` · `Frontend` · `Backend` · `Full-Stack` · `Mobile` · `DevOps / Infra` · `Data` · `Security` · `QA / Testing` · `Product & Design`

Browse and filter by any of these live on the **[site](https://aredwan-xyz.github.io/remote-jobs-ai-curator/)**.

---

## ⚙️ How It Works

```
Every day at 7:00 AM UTC
         │
         ▼
  GitHub Actions triggers
         │
         ▼
  fetch_jobs.py runs
         │
         ├── 🌍 scrapes RemoteOK (general + 11 category tags)
         ├── 💼 scrapes Remotive (7 categories)
         ├── 🏠 scrapes WeWorkRemotely (8 RSS feeds)
         ├── 🤖 scrapes Jobicy (general feed)
         ├── 🏷️  classifies every listing by title into a role category
         ├── 🧹 deduplicates all listings
         ├── 📝 writes jobs/YYYY-MM-DD.md
         ├── 🔄 updates README + docs/jobs.json with latest listings
         ├── 📚 updates ARCHIVE.md index
         └── ✅ git commit + push
```

---

## 🍴 Fork & Run Your Own

```bash
# 1. Fork this repo on GitHub

# 2. Clone your fork
git clone https://github.com/YOUR_USERNAME/remote-jobs-ai-curator.git

# 3. That's it - GitHub Actions runs automatically every morning!
# Trigger manually: Actions → Daily Remote Tech Jobs → Run workflow
```

> **Customize it:** Edit `ROLE_CATEGORIES` in `fetch_jobs.py` to add, remove, or retune role categories. Add new job boards as `fetch_*()` functions.

---

## 📚 Archive

All past snapshots are indexed in **[ARCHIVE.md](ARCHIVE.md)** and stored in the [`jobs/`](./jobs/) folder. Use the archive to track hiring trends over time.

---

## 🤝 Contributing

Know a job board we're missing? Open a PR!

1. Fork the repo
2. Add a new `fetch_*()` function in `fetch_jobs.py`
3. Add it to `main()`
4. Open a pull request

See [CONTRIBUTING.md](CONTRIBUTING.md) for details.

---

## 📄 License

MIT © [Abid Redwan](https://aredwan.com) · [CodeBeez](https://codebeez.xyz)

---

<div align="center">

**Looking for your next remote role? ⭐ Star this repo and watch it for daily updates!**

Made with ☕ by **[Abid Redwan](https://aredwan.com)** · A **[CodeBeez](https://codebeez.xyz)** Project

</div>
