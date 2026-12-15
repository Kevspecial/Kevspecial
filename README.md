<h1 align="center">Hi, I’m Kelvin Arinze Nwokike 👋</h1>

<p align="center">
  <strong>Full-stack engineer in Berlin shipping secure web apps and safe AI agents into real products.</strong>
</p>

<p align="center">
  <a href="https://www.kancodes.de"><img src="https://img.shields.io/badge/Portfolio-CC342D?style=for-the-badge&logo=rubyonrails&logoColor=white" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/kelvin-nwokike/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn"></a>
  <a href="mailto:knwokike@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
</p>

<img align="right" width="350" src="https://github.com/Kevspecial/Kevspecial/blob/main/binaryog.gif.gif" alt="">

**Rails apps that hold up in production**<br>
Payments, background jobs, concurrency, and security scans in CI.

**Guardrails for AI agents**<br>
Policy engines, human approval, audit logs and GDPR-aware data handling, so LLM agents can act on real apps without breaking things.

**Right now**<br>
Turning my agent-governance work into an open-source Ruby gem, so any Rails app can put a human-in-the-loop gate in front of AI actions.

**Find me on**<br>
[X](https://x.com/realbigkaks) · [dev.to](https://dev.to/kelvin_nwokike) · [Medium](https://medium.com/@knwokike) · [Stack Overflow](https://stackoverflow.com/users/9402269) · [LeetCode](https://www.leetcode.com/knwokike) · [Reddit](https://www.reddit.com/user/binary_og/) · [Instagram](https://instagram.com/binary_ai.hubs)

<br clear="right">

# 🧑‍💻 Projects

### 🎟️ [Events Berlin](https://github.com/Kevspecial/Events_berlin)
**Event ticketing with Stripe payments that can't oversell a show.**

```text
checkout → stock locked → Stripe webhook → QR ticket → scanned once at door
```

- **Safe under concurrent buyers:** row-locked stock, idempotent webhooks, and unpaid holds released after 15 minutes
- **Real door tickets:** a unique code and QR-coded PDF for each ticket, locked at check-in so it can't be scanned twice
- **Tested:** 200+ Rails tests and 100+ Jest tests, plus Brakeman and bundler-audit scans

`Rails 7.1` `Next.js 15` `TypeScript` `PostgreSQL` `Redis` `Sidekiq` `Stripe` `Fly.io`

<details>
<summary>More about Events Berlin</summary>
<br>

- Rails JSON API with a Next.js / React 19 front end and an ActiveAdmin back office
- Attendee, organizer and admin roles enforced by Pundit
- JWT auth with token revocation, Rack::Attack rate limiting and Sentry monitoring
- A Sidekiq cron job releases expired holds; ticket PDFs are emailed by a background job
- **Also uses:** TailwindCSS, Devise JWT, Prawn, Docker, GitHub Actions

</details>

### 🤖 [NovaMart](https://github.com/Kevspecial/Multi-agent-e-commerce-customer-support-system)
**Multi-agent customer support where the model alone can't approve a refund.**

```text
message → orchestrator → specialist → eligibility check in code → database
```

- **Five agents:** Claude Haiku routes each request to inventory, policy, refund and communication specialists on Claude Sonnet
- **Parallel RAG:** returns, shipping and warranty knowledge bases are queried at once and merged into one grounded answer
- **Guarded:** Bedrock Guardrails on every model call, with all 120 automated checks passing

`Python` `Amazon Bedrock` `AgentCore` `Strands Agents` `S3 Vectors` `DynamoDB` `AWS CDK`

<details>
<summary>More about NovaMart</summary>
<br>

- Refund windows are 30 or 60 days, depending on customer tier
- Agents share state in DynamoDB with optimistic locking
- Guardrails cover content filters, PII blocking and masking, and denied topics
- Deployed to AgentCore Runtime with AgentCore Memory, end-to-end X-Ray tracing and CloudWatch logs

</details>

### 🎓 [AI YouTube Learning Platform](https://github.com/Kevspecial/ai-supported-youtube-learning-platform)
**Paste a YouTube link, get a course with modules and quizzes.**

```text
YouTube link → audio → transcript → ~10-minute modules → quizzes
```

- **A model for each job:** Whisper transcribes, Llama 3.3 70B titles the modules, DeepSeek-V3 writes the quizzes
- **Pays for AI once:** transcripts, modules and quizzes are cached by video ID, so slow, paid work never repeats
- **Tested:** 42 unit, integration and end-to-end tests with external services mocked

`Python` `Flask` `OpenAI Whisper` `Llama 3.3` `DeepSeek` `SQLite` `Docker`

<details>
<summary>More about the learning platform</summary>
<br>

- Multiple-choice quizzes in easy, medium and hard, with explanations
- Both LLMs run through one OpenAI-compatible API, with fallbacks when model output can't be parsed
- JavaScript front end with an embedded player that jumps to each module's timestamp
- **Also uses:** yt-dlp, ffmpeg, gunicorn, unittest

</details>

### 🏠 [ExploreCalifornia DevOps](https://github.com/Kevspecial/ExploreCalifornia-DevOps)
**A self-hosted site run entirely by Terraform, with no click-ops.**

```text
content change → new hash → Terraform rebuild → nginx → Traefik → two domains
```

- **Rebuilds only when needed:** triggers hash the Dockerfile, nginx config and site content directly
- **One container, two domains:** Traefik v3 serves an internal hostname and a public domain without duplicate deployments
- **Tested:** RSpec unit and integration tests validate the rendered site

`Terraform` `Docker` `Traefik` `nginx` `Prometheus` `Grafana` `RSpec`

<details>
<summary>More about ExploreCalifornia DevOps</summary>
<br>

- The internal `.binary` hostname works over LAN and Tailscale, resolved by a self-hosted AdGuard Home DNS rewrite
- Runs on `nginx:alpine`, with SSH-based remote provisioning

</details>

# 💼 Open To

**Rails, full-stack and AI product engineering roles, plus freelance builds.**

| Topic | Details |
| :--- | :--- |
| **Roles** | Rails Engineer · Full-Stack Engineer · AI Product Engineer |
| **Freelance** | Builds for teams adding AI features to Rails apps |
| **Location** | Berlin, Germany, and open to relocation |
| **Work authorization** | EU work visa |
| **Languages** | English (fluent) · German (A2) |

**[Email me](mailto:knwokike@gmail.com)** or **[message me on LinkedIn](https://www.linkedin.com/in/kelvin-nwokike/)**.

# 💻 Tech Stack

| Category | Tools |
| :--- | :--- |
| **Languages** | ![TypeScript](https://img.shields.io/badge/typescript-%23007ACC.svg?style=plastic&logo=typescript&logoColor=white) ![Ruby](https://img.shields.io/badge/ruby-%23CC342D.svg?style=plastic&logo=ruby&logoColor=white) ![PHP](https://img.shields.io/badge/php-%23777BB4.svg?style=plastic&logo=php&logoColor=white) ![Python](https://img.shields.io/badge/python-3670A0?style=plastic&logo=python&logoColor=ffdd54) |
| **Databases** | ![MySQL](https://img.shields.io/badge/mysql-4479A1.svg?style=plastic&logo=mysql&logoColor=white) ![Postgres](https://img.shields.io/badge/postgres-%23316192.svg?style=plastic&logo=postgresql&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=plastic&logo=supabase&logoColor=white) ![Redis](https://img.shields.io/badge/redis-%23DD0031.svg?style=plastic&logo=redis&logoColor=white) |
| **Frameworks** | ![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=plastic&logo=fastapi) ![Drupal](https://img.shields.io/badge/drupal-%230678BE.svg?style=plastic&logo=drupal&logoColor=white) ![Next JS](https://img.shields.io/badge/Next-black?style=plastic&logo=next.js&logoColor=white) ![Rails](https://img.shields.io/badge/rails-%23CC0000.svg?style=plastic&logo=ruby-on-rails&logoColor=white) ![NodeJS](https://img.shields.io/badge/node.js-6DA55F?style=plastic&logo=node.js&logoColor=white) [![Vue.js](https://img.shields.io/badge/Vue.js-4FC08D?style=plastic&logo=vuedotjs&logoColor=white)](https://vuejs.org/) [![Django](https://img.shields.io/badge/Django-092E20?style=plastic&logo=django&logoColor=white)](https://www.djangoproject.com/) [![React](https://img.shields.io/badge/React-087EA4?style=plastic&logo=react&logoColor=white)](https://reactjs.org/) |
| **Infrastructure & Security** | ![Ansible](https://img.shields.io/badge/ansible-%231A1918.svg?style=plastic&logo=ansible&logoColor=white) ![Grafana](https://img.shields.io/badge/grafana-%23F46800.svg?style=plastic&logo=grafana&logoColor=white) ![GitLab CI](https://img.shields.io/badge/gitlab%20CI-%23181717.svg?style=plastic&logo=gitlab&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/github%20actions-%232671E5.svg?style=plastic&logo=githubactions&logoColor=white) [![Docker](https://img.shields.io/badge/Docker-2496ED?style=plastic&logo=docker&logoColor=white)](https://www.docker.com/) [![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=plastic&logo=kubernetes&logoColor=white)](https://kubernetes.io) |

# ✍️ Blog Posts

**My latest posts from [Medium](https://medium.com/@knwokike) and [dev.to](https://dev.to/kelvin_nwokike).**

<!-- BLOG-POST-LIST:START -->
- [Scaling Ruby on Rails: A Guide to Building High-Performance Backend Systems](https://medium.com/@knwokike/scaling-ruby-on-rails-a-guide-to-building-high-performance-backend-systems-e790acfadae8?source=rss-fe0a393ea8c3------2)
- [Why you should use Ruby on Rails in 2024](https://medium.com/@knwokike/why-you-should-use-ruby-on-rails-in-2024-5576f8b0bc6f?source=rss-fe0a393ea8c3------2)
<!-- BLOG-POST-LIST:END -->

# 💰 Support Me

**If my projects or posts have helped you, you can support my work here.**

[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-ffdd00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/binary.og) [![PayPal](https://img.shields.io/badge/PayPal-00457C?style=for-the-badge&logo=paypal&logoColor=white)](https://paypal.me/binaryhubs?country.x=DE&locale.x=en_US)

<!---
Kevspecial/Kevspecial is a ✨ special ✨ repository because its `README.md` (this file) appears on your GitHub profile.
You can click the Preview link to take a look at your changes.
--->
