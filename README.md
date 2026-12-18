# Ezequiel Contesti

**Senior Technical Support & Implementation Engineer** - Vancouver, BC, Canada

[LinkedIn](https://www.linkedin.com/in/ezequielcontesti) · [Portfolio](https://ezequiel-contesti.github.io/) · [Extended CV](https://ezequiel-contesti.github.io/extended-cv.html) · [YouTube](https://www.youtube.com/@ezequielcontestidemos) · [Email](mailto:ezequielcontesti@hotmail.com)

---

Senior Technical Support & Implementation Engineer with 18+ years of experience on AI platforms and enterprise SaaS, currently doing support and implementations at MobSquad.

Most of my production work lives in private enterprise repositories. This profile is where I publish the code behind that work: sanitized tools, automation, and runbook patterns, released as public projects.

## Projects

### support-log-analyzer

A second pair of eyes for log files. A Python tool (standard library only) that scans a log while I review it by hand, then compares findings: severity breakdown, repeated-error clustering, errors per hour, HTTP 5xx, and a findings list for the RCA.

- Ships with a sample database-failover log and unit tests
- **Repo:** https://github.com/ezequiel-contesti/support-log-analyzer
- **Demo video:** https://youtu.be/qrbkv8_H1Jc

### api-health-checker

A small Python tool that checks the HTTP endpoints your work depends on, on a schedule: UP / DEGRADED / DOWN classification, expected status codes, retries, latency, and text, JSON, and Markdown reports. Standard library only, with a Docker setup and a demo API server.

- Ships with 10 passing unit tests and a demo API (fast 200, slow 200, 500, 404)
- **Repo:** https://github.com/ezequiel-contesti/api-health-checker
- **Demo video:** https://youtu.be/CPAxAWRG0aE

### saas-onboarding-automation

A Python tool (standard library only) that reads a customer onboarding plan and reports go-live readiness: milestone progress, blocked tasks with owners and reasons, overdue milestones, and a dashboard-style HTML report for CSMs and executives.

- Ships with a sample onboarding plan and 14 passing unit tests
- **Repo:** https://github.com/ezequiel-contesti/saas-onboarding-automation
- **Demo video:** https://youtu.be/oTeflhP-T4s

### home-telemetry-hub

A Python tool (standard library only) that pulls telemetry from smart-appliance APIs into one dashboard: Samsung SmartThings for the appliances, Open-Meteo for outdoor conditions, and a built-in simulator so it runs with no hardware. Every reading is normalized to a common format, kept in an append-only history, and checked for alerts a support engineer would look for: a fridge above food-safety temperature, a device that stopped reporting, a finished washer cycle.

- Ships with 24 hours of sample readings, a dashboard screenshot, and 16 passing unit tests
- **Repo:** https://github.com/ezequiel-contesti/home-telemetry-hub
- **Demo video:** https://youtu.be/YFkezVKCZiE

### Portfolio & Extended CV

My portfolio site and extended CV: full career history, case detail, and the complete CV behind the summary above.

- HTML / CSS, published on GitHub Pages
- **Repo:** https://github.com/ezequiel-contesti/ezequiel-contesti.github.io
- **Live site:** https://ezequiel-contesti.github.io/
- **Extended CV:** https://ezequiel-contesti.github.io/extended-cv.html

### In development

Public versions of tools and patterns I use in production support work:

- **LLM Ticket Classifier** — Support ticket categorization and suggested responses using LLM APIs.

## Selected results

- Cut enterprise onboarding lead time from **3 weeks to 3 days (85%)** by standardizing deployment automation across 4 AI Energy products (DERMS, DLR, DCM, MM).
- Maintained **99.9% uptime** across AI, edge, and cloud infrastructure with proactive monitoring and Python/Bash automation.
- Designed the **Tier 3 escalation framework** at EPIC iO, connecting Tier 1/2 Support with Development, AI/ML, and DevOps.

**Certifications:** ITIL 4 · AWS · Linux/Unix Administration · SQL & Relational Databases · Microsoft Dynamics 365
