# Hi, I'm Om 👋

**Computer Science student at the University of Manitoba** · Winnipeg, Canada 🇨🇦

I build practical software with Python and the web, and I'm growing into cloud engineering, AI and backend systems.
Currently looking for **software or cloud engineering co-op / internship** opportunities.

- 🎓 B.Sc. Computer Science (in progress), University of Manitoba
- 🚀 Built so far: 18 of my 21 [Azure cloud projects](#%EF%B8%8F-azure-cloud-projects-202627), each in Terraform with tests, CI and a drill that measures the result. Public now: [Guardrails](https://github.com/omdkpatel810-ops/azure-guardrails), a governed landing zone, [OneView](https://github.com/omdkpatel810-ops/azure-oneview), Azure Arc patching and compliance, and [LoanLens](https://github.com/omdkpatel810-ops/azure-loanlens), AI mortgage document intake. The other fifteen go public as each one ships
- 📦 Before that: [PDF Q&A](https://github.com/omdkpatel810-ops/pdf-qa-rag), which answers questions from your PDFs with page citations using a local AI model, [Afterimage](https://github.com/omdkpatel810-ops/afterimage), which finds the photos an iPhone backup still remembers, and [Mini BERT](https://github.com/omdkpatel810-ops/mini-bert), a BERT built from scratch in PyTorch
- 🔭 Next: BookStack, a multi-tenant booking platform for small businesses, then the last two Azure projects by May 2027 and deploying all 21 to a real Azure subscription. After that, an AI engineering plan: eight projects from cleaning messy data to a production ML service
- 🌱 Learning: Azure, Terraform, data structures & algorithms, SQL, LLM and RAG apps
- 🗣️ Bilingual: English & French
- 💼 Before CS: led teams as a retail shift supervisor and worked in a French-language mortgage department, so I bring ownership, clear communication and customer focus to engineering teams

## 🛠️ Tech

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=sqlite&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)

**Tools**

![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)
![VS Code](https://img.shields.io/badge/VS%20Code-007ACC?style=flat-square&logo=visualstudiocode&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

**Learning next:** Azure · Terraform · GitHub Actions · Docker · Kubernetes

## 🚀 Build roadmap 2026–27

Built one at a time, each going public when it ships.

| Project | What it shows | Status |
|---|---|---|
| [Expense Tracker](https://github.com/omdkpatel810-ops/expense-tracker) | Python, SQLite migrations, budget alerts, charts · 143 tests, 99.8% coverage | ✅ Shipped |
| Flex Booking System | Full-stack app for a real local business: API, customer website and owner dashboard built | 🟡 Going live next (waits on hosting and the domain) |
| [PDF Q&A (RAG)](https://github.com/omdkpatel810-ops/pdf-qa-rag) | Answers questions from PDFs with page citations, using a local AI model on ONNX Runtime and hybrid search · 22 of 25 right on a 30-question test, all 5 unanswerable questions declined | ✅ Shipped |
| [Afterimage](https://github.com/omdkpatel810-ops/afterimage) (bonus) | Reads Apple's backup format and Photos database, decrypts encrypted backups, writes Exif · 189 tests, 100% coverage, CI on Linux, macOS and Windows | ✅ Shipped |
| [Mini BERT](https://github.com/omdkpatel810-ops/mini-bert) (bonus) | Transformer pre-trained from scratch · 52.1% on hidden words vs Google's BERT-Mini 51.4%; 85.5% on SST-2 sentiment | ✅ Shipped |

## ☁️ Azure cloud projects 2026–27

Twenty-one cloud engineering projects, one for each Azure product category, built in this order. Each is built with Terraform and GitHub Actions, and ships with security, monitoring, cost controls and a tested recovery plan. "Tested offline" means every test and drill runs against local stand-ins for Azure, in CI on every push; deploying to a real subscription comes after the last one is built. 🔒 means the repo stays private until the project ships.

| # | Project | What it builds | Status |
|---|---|---|---|
| 1 | [Guardrails](https://github.com/omdkpatel810-ops/azure-guardrails) | Governed landing zone: policy as code, environment vending, FinOps dashboard | ✅ Built, tested offline |
| 2 | [OneView](https://github.com/omdkpatel810-ops/azure-oneview) | Azure Arc patching and compliance for branch servers and a second cloud | ✅ Built, tested offline |
| 3 | [LoanLens](https://github.com/omdkpatel810-ops/azure-loanlens) | AI mortgage document intake: Document Intelligence, event-driven, Canada-only data | ✅ Built, tested offline |
| 4 | SafeShip | Canary releases with automatic rollback and DORA metrics · 20 releases: all 15 good ones promoted, all 5 broken ones rolled back | 🔒 Built, tested offline |
| 5 | Paved Road | Self-service developer platform on AKS with GitOps · 0 of 6,853 requests failed through a node upgrade | 🔒 Built, tested offline |
| 6 | SOC in a Box | Sentinel detection and automated response, fed by a honeypot · all 8 scripted attacks caught | 🔒 Built, tested offline |
| 7 | BranchNet | Hub-and-spoke network with VPNs and firewall segmentation for branch offices · 86 of 86 segmentation probes as intended | 🔒 Built, tested offline |
| 8 | AccessFlow | Automatic joiner, mover and leaver accounts with Entra ID and Graph · 74 of 74 leavers' access gone within 15 minutes | 🔒 Built, tested offline |
| 9 | VaultLine | Ransomware-resilient file shares and immutable backups · ransomware caught in 16 s with canary files, every touched file restored | 🔒 Built, tested offline |
| 10 | LiftOff | Moving a Windows Server 2016 app to Azure with near-zero downtime · under 5 s without new orders at cutover, none lost | 🔒 Built, tested offline |
| 11 | OnSale | Ticketing backend that survives on-sale spikes without overselling · 20,000 fans for 4,000 seats, 0 sold twice | 🔒 Built, tested offline |
| 12 | OrderLink | Event-driven integration between a store, accounting and a warehouse · Black Friday's 9,000 orders under faults, none lost or doubled | 🔒 Built, tested offline |
| 13 | ShiftDesk | Azure Virtual Desktop for seasonal call-centre agents · the 8 a.m. rush: 95% of agents at a desktop within 31 s, 7.5¢ an agent-hour | 🔒 Built, tested offline |
| 14 | PR Preview | A full, self-deleting environment for every pull request · four modelled weeks: every pull request that wanted a preview got one, about 49¢ each; a slow change failed its load test | 🔒 Built, tested offline |
| 15 | ShiftSight | Streaming sales analytics and staffing forecasts for a retail chain · Boxing Day replayed: forecast 12% off, and with pop-up tills nobody walked away | 🔒 Built, tested offline |
| 16 | SpotForge | Overnight text recognition of scanned records on Spot VMs · 5 evictions in the lab, 0 pages lost or saved twice; 1.7¢ per 1,000 pages on Spot | 🔒 Built, tested offline |
| 17 | ColdChain Watch | IoT temperature monitoring for food and medicine in transit · 500 trailers through dead zones: 0 readings lost, every excursion texted with where and how late; a shipment's audit in 0.09 s | 🔒 Built, tested offline |
| 18 | ClipFind | Searchable, captioned lecture library through a CDN, in English and French · captions within 250 ms of the speech; 42 of 43 searches land on the right moment; 89% cache hits | 🔒 Built, tested offline |
| 19 | BookStack | Multi-tenant booking platform for small service businesses | ⚪ Planned |
| 20 | CrewRun | Dispatch and route optimization for field service crews | ⚪ Planned |
| 21 | TwinFloor | Live digital twin of a campus building, with a 3D and AR view | ⚪ Planned |

## 📘 Featured

**[Devopath](https://github.com/omdkpatel810-ops/devopath.github.io)**: a beginner-friendly guide to learning Python and Java from scratch.

## 📊 GitHub stats

![Om's GitHub stats](https://github-readme-stats.shion.dev/api?username=omdkpatel810-ops&theme=dark&hide_border=true&include_all_commits=true&count_private=true)
![Om's streak](https://streak-stats.demolab.com/?user=omdkpatel810-ops&theme=dark&hide_border=true)
