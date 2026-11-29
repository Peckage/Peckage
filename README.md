<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" width="100%" alt="Martijn Miedema, software developer. Focus: platforms and infrastructure. Currently: PIA Service B.V. Based in: Joure, the Netherlands. Building: connlog.">
</picture>

I design and build business software end to end: the application, its sign-in and integrations, and the servers, network and CI it runs on.

I care about software that works for real people and real businesses. No fluff, no demos: production or nothing.

## Work

Software developer at **PIA Service B.V.** in Joure. I design the company’s platform, the services it is split into, and the infrastructure underneath.

### PIA Solutions platform

<sub>Next.js, React, TypeScript, Prisma, PostgreSQL, Zod</sub>

A multi-tenant business platform for digital ordering, case management and a portal for sales partners worldwide, split into separate services that share one sign-in.

- Designed the service architecture: a hub that gives each user their tools, an identity service for single sign-on that I’m developing into an OpenID Connect provider, and the tools themselves.
- Built a typed route factory for roughly 500 API routes. Each route declares its permissions and schemas, input is validated before the handler runs, and one error funnel turns service, validation and database errors into consistent HTTP responses.
- Moved 361 route files onto it in a single change: 287 try/catch blocks and 2,690 lines removed, about 1,500 lines of tests added.
- Designed the partner portal: case assignment to partner companies, activity history, configurable SLAs and templated notifications.
- Designed the Exact Online integration around its limit of 5,000 API calls per day: webhooks mark records as stale and a batched sync refreshes them.
- Releases go through canary and beta environments before production.

### On-premises infrastructure

<sub>Proxmox VE, LXC, pfSense, nginx, GitHub Actions, Debian</sub>

The environment the platform and the company’s internal services run on.

- Proxmox VE hosts running the platform, its PostgreSQL databases and internal services as containers and virtual machines, on a network segmented into separate VLANs for the reverse proxy, databases, CI and applications.
- Self-hosted GitHub Actions runners in LXC containers, each with its own PostgreSQL instance for integration tests.
- Moving file attachments to self-hosted, S3-compatible object storage (Garage).
- Planning the network’s extension to a second host through a managed core switch.
- Manage access to the company’s GitHub organisation with team-based permissions.

### Industrial automation

<sub>Z-LASER ZLP, Siemens LOGO!, Omron</sub>

- Building a lightweight API that talks to Z-LASER’s ZLP-Service directly, so a ZLP1 laser projector can project a selected component into a configured workspace.
- Converting a legacy Omron PLC program to a Siemens LOGO! controller with identical behaviour.

## Projects

### [connlog](https://connlog.com)

<sub>Live. Rust agent, open source (MIT)</sub>

Server monitoring without the learning curve, for Linux, Proxmox and OPNsense servers. A small agent installs with one command and reports heartbeats and system metrics. When a server stops responding, connlog alerts you, and its flight recorder shows whether the cause was a crash or power loss, a clean reboot or a network outage.

- More than 9 million heartbeats processed.
- Hosted in Germany, with a data processing agreement per workspace.
- Free for up to five servers.
- A mobile app for alerts is in development (React Native, Expo).

## Stack

| Area | Tools |
| :--- | :---- |
| Languages | TypeScript, Python, Rust, Shell |
| Web | Next.js (App Router), React, Tailwind CSS, Prisma, Zod, Vitest, Biome, React Native |
| Data | PostgreSQL, S3-compatible object storage |
| Infrastructure | Proxmox VE, LXC, Docker, pfSense, nginx, GitHub Actions, Cloudflare, Debian, Alpine Linux |
| Identity | Single sign-on, OpenID Connect, TOTP two-factor, Active Directory, Microsoft Entra ID |
| Integrations | Exact Online, Microsoft 365 |
| Industrial | Z-LASER ZLP, Siemens LOGO!, Omron PLC |

## Certification

<a href="https://www.credly.com/badges/a6bda67e-3f5f-4676-bd97-8fb430008759/public_url"><img src="assets/nis2-lead-implementor.png" alt="NIS2 Lead Implementor" width="100"></a>

## How I work

- **Correctness and security first.** Then maintainability, then speed.
- **Finish migrations.** When a pattern changes, every instance moves with it. A half-migrated codebase is worse than either version.
- **Fix the cause, not the symptom.** Trace the real execution path, test the hypothesis, verify the fix.
- **Measure before optimising.** Boring, production-ready code beats clever code.
