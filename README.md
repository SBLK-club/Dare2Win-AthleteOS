# SBLK.club Dare2Win AthleteOS
AI-native operating system for professional athlete development, powered by Hermes Agent and Buzz. Eight specialist AI agents, athlete-owned intelligence and multidisciplinary coaching – guided by SBLK's DARE2WIN, DARE2OWN and DARE2LAST philosophy.
# **Dare2Win AthleteOS – The AI-Native Operating System for Professional Athlete Development**

*Develop the athlete. Empower the athlete. Sustain the career.*

Powered by [Hermes Agent](https://github.com/NousResearch/hermes-agent) + [Buzz from Block](https://github.com/block/buzz).

**DARE2WIN. DARE2OWN. DARE2LAST.**

![Version](https://img.shields.io/badge/version-0.2-blue) ![Status](https://img.shields.io/badge/status-synthetic%20data%20pilot-orange) ![Platform](https://img.shields.io/badge/platform-Ubuntu%2024.04-E95420) ![Human-led](https://img.shields.io/badge/governance-human--led-green)

An initiative of [SBLK.club](https://sblk.club/) and [SBLK DARE2WIN](https://sblk.club/dare2win/).

---

## Vision

Professional athletes are expected to operate like high-performance enterprises, yet their support infrastructure is frequently fragmented across coaches, physiotherapists, sports scientists, nutritionists, mental performance specialists, agents, wearable devices and disconnected software platforms.

AthleteOS is designed to bring these disciplines together in a continuous, athlete-centric intelligence environment. It combines specialist AI agents, human expertise, persistent context and structured development workflows to support the athlete throughout an entire professional career — from emerging talent to elite competition and ultimately the transition beyond professional sport.

The initial implementation focuses on professional tennis, including the transition from junior and collegiate tennis to the ITF, ATP and WTA tours. The longer-term vision is a reusable operating system for individual athletes, multidisciplinary performance teams, academies, professional clubs and sports leagues.

AthleteOS is not intended to replace coaches or healthcare professionals. It is intended to augment their capabilities, improve coordination and help athletes make better-informed decisions while retaining control of their careers.

## The SBLK philosophy

| Principle | Purpose |
|---|---|
| **DARE2WIN** | Develop the sporting, technical, physical, mental and collaborative capabilities required to realise individual potential. |
| **DARE2OWN** | Empower athletes to control their information, career decisions and economic future. |
| **DARE2LAST** | Build sustainable, fulfilling professional careers rather than pursue short-term success at the expense of long-term health and development. |

### DARE2WIN — the development methodology

Inspired by the SBLK DARE2WIN coaching programme, AthleteOS translates multidisciplinary athlete development into executable AI-supported workflows. The five dimensions provide the sporting framework:

- **Dare2Believe:** confidence, mental strength and resilience.
- **Dare2Master:** technical mastery, tactical awareness and deliberate practice.
- **Dare2Endure:** physical development, conditioning and recovery.
- **Dare2Compete:** competition preparation, execution and reflection.
- **Dare2Trust:** collaboration, communication and trust across the performance team.

### DARE2OWN — athlete sovereignty

Athletes should be active participants in the value they create, not merely sources of data or recipients of financial support. AthleteOS is designed around informed consent, role-based access, portability of longitudinal information and athlete participation in career decisions. Future commercial modules may support sponsorship management, career budgets and transparent equity participation where appropriate and legally permissible.

### DARE2LAST — career longevity

The shared coaching philosophy in [ROGER.md](ROGER.md) is an independent SBLK synthesis inspired by Roger Federer's publicly reported advice to João Fonseca in December 2026: allow individual development to unfold, work consistently, manage expectations and build physical capacity without rushing the process.

These principles are embedded in the eight `SOUL.md` identities and dedicated `dare2last/SKILL.md` files. `ROGER.md` is an application reference, not a native Hermes auto-loaded configuration file.

The DARE2LAST decision gate asks:

1. What long-term development objective does this decision serve?
2. What evidence supports readiness, and what is unknown?
3. What are the recovery and development opportunity costs?
4. Is there a more sustainable alternative?
5. Who must approve the decision?

Uncertain readiness is escalated for qualified human assessment. Commercial pressure never overrides athlete consent or health. This is an SBLK operational interpretation of public advice, not an official Federer methodology. No endorsement, partnership or impersonation is implied.

Source reference: [Olympics.com — Federer’s advice to João Fonseca](https://www.olympics.com/en/news/roger-federer-joao-fonseca-tennis-longevity-advice). See `ROGER.md` for corroborating sources and the original retrieval limitation.

## Eight specialist AI agents

| Agent | Hermes profile | Responsibility |
|---|---|---|
| Head Coach | `td-head-coach` | Coordinate assessments, consolidate recommendations and prepare team reviews. |
| Technical Coach | `td-technical-coach` | Technical development, tactical analysis and practice objectives. |
| Physical Performance | `td-physical-performance` | Training load, conditioning and progressive development. |
| Mental Performance | `td-mental-performance` | Performance routines, confidence, reflection and resilience; not psychotherapy. |
| Nutrition | `td-nutrition` | General nutrition, hydration and sustainable energy availability. |
| Recovery | `td-recovery` | Recovery observations, risk escalation and coordination with qualified clinicians. |
| Competition | `td-competition` | Tournament preparation, scheduling, opponent analysis and match debriefs. |
| Career Management | `td-career-management` | Career planning, budgets, sponsorship preparation and commercial opportunities. |

Each profile contains a separate agent identity, a specialist DARE2WIN skill and a shared DARE2LAST skill. Hermes provides the underlying profile-specific context, configuration and memory capabilities. The initial workflow is human-coordinated; autonomous inter-agent orchestration is not yet implemented.

## Architecture

AthleteOS builds on existing open-source infrastructure instead of reinventing the agent runtime or collaboration platform.

```mermaid
flowchart TD
    H[Human athlete and performance team] <-->|Conversations and human decisions| B[Buzz: private community and channels]
    B <-->|Native messaging gateway| E[Hermes Agent: dedicated profiles]
    E --> S[Eight specialist DARE2WIN agents]
    P[DARE2WIN / DARE2LAST skills and SOUL identities] --> S
    S -.->|Planned controlled access| C[Athlete Capsule and governance service]
    C -.-> D[Wearables, match data, video and training records]
    S --> R[Human-reviewed development recommendations]
```

- **Buzz:** human–AI collaboration interface, community membership, channel-based conversations and individual identities.
- **Hermes Agent:** agent runtime, profile management, skills, model access, context and supported messaging/automation capabilities.
- **DARE2WIN:** domain-specific coaching knowledge, workflows, agent identities and reporting conventions.
- **Athlete Capsule:** initial structured data specification; a live athlete-controlled storage and authorisation service is planned.
- **AthleteOS Control Plane:** planned provisioning, permissions, monitoring, auditing and multi-tenant administration.

The pilot runs Hermes centrally on a Linux VPS, using a separately configured private Buzz relay and an external supported AI model provider. Team members use a supported Buzz client rather than installing Hermes individually. Buzz identity and Hermes profile separation do not by themselves guarantee data confidentiality or tenant isolation.

## The Athlete Capsule

The Athlete Capsule is the proposed longitudinal, portable information object for an athlete's development journey. Its intended scope includes training observations, match results, technical assessments, recovery indicators, development objectives, decisions and their provenance, and authorised career information.

The architectural objective is to let athletes retain continuity when changing coaches, teams or organisations. Access should be based on explicit purpose and consent rather than unrestricted access by clubs, sponsors or investors.

Version 0.2 includes a preliminary JSON Schema and synthetic example in [`capsule/`](capsule/). It does not include a live database, data ingestion API, wearable integration, consent ledger or enforced access-control service. The broader Capsule vision is therefore a roadmap, not a representation of existing functionality.

## Human–AI team workflows

A proposed daily and weekly operating rhythm:

| Cadence | Activity |
|---|---|
| Morning | Athlete check-in and review of available recovery observations. |
| Before training | Technical and physical priorities prepared for coach approval. |
| After training | Record observations, effort, learning and unresolved questions. |
| Before competition | Review opponents, preparation, travel and recovery considerations. |
| After competition | Reflect on execution, tactics and development lessons. |
| Weekly | Multidisciplinary team review, specialist assessments and agreed next steps. |
| Monthly / quarterly | Review longer-term development, career plans and authorised programme reporting. |

See [workflows](docs/workflows.md) and the [team charter](docs/team-charter.md). Scheduling and automated delivery require additional configuration and validation; the package does not enable autonomous routines by default.

### Example conversation (fictional)

**Athlete:** I want to add two tournaments next month to improve my ranking.

**Competition Agent:** Let's compare the potential competitive benefits with the value of a dedicated training block.

**Physical Performance Agent:** We need recent workload and recovery evidence before proposing an increase.

**Mental Performance Agent:** Is this aligned with your development plan or a response to outside expectations?

**Head Coach Agent:** Applying DARE2LAST, I propose comparing the current schedule, one additional tournament and a development block. The athlete and human coaching team decide, with clinical input if necessary.

## Product editions and ecosystem

| Edition | Intended audience | Status |
|---|---|---|
| Personal | Individual professional athlete | Planned |
| Team | Athlete and multidisciplinary support team | Initial configuration package |
| Academy | Multiple athletes and coaching staff | Planned |
| Franchise | Professional team-tennis clubs | Proposed |
| League | Multi-franchise sports organisations | Proposed |

The first reference implementation is conceived as Team Dylan, with subsequent athlete teams and academy deployments subject to agreement and testing. No participation by named athletes or coaches is implied by the repository alone.

### SBLK Pro Athlete Development Fund

A separately governed, proposed financing vehicle could support coaching, travel, competition preparation and sustainable professional development. AthleteOS could support agreed programme reporting and career-budget planning without exposing confidential health or psychological information to capital providers.

Future commercial capabilities could include an athlete-authorised SponsorDesk, supporter campaigns, sponsorship obligations and equity dashboards. These are not implemented investment, payment or ownership services. Any financial participation requires separate legal agreements, appropriate regulatory assessment and protection of athlete interests.

### World Team Tennis (WTT)

The long-term SBLK vision includes exploring a potential Swiss professional team-tennis franchise and a technology/development partnership with [World Team Tennis](https://www.wtt.com/how-wtt-works). AthleteOS could become a year-round performance collaboration environment for professional teams while retaining athlete-specific privacy boundaries.

A potential SBLK Zürich Racquet Club would be a reference implementation for franchise and league editions. No WTT affiliation, franchise rights, commercial partnership or player equity arrangement is currently claimed. AthleteOS retains its independent value even if such a collaboration does not materialise.

## Repository structure

The following assumes the contents of `AthleteOS-Hostinger-OneClick/` are uploaded to the GitHub repository root (not the ZIP alone).

```text
Dare2Win-AthleteOS/
├── README.md
├── START-HERE.md
├── ROGER.md
├── install.sh
├── setup-team.sh
├── agents/
│   ├── head-coach/
│   │   ├── SOUL.md
│   │   └── skills/
│   │       ├── dare2win-head-coach/SKILL.md
│   │       └── dare2last/SKILL.md
│   ├── technical-coach/
│   ├── physical-performance/
│   ├── mental-performance/
│   ├── nutrition/
│   ├── recovery/
│   ├── competition/
│   └── career-management/
├── capsule/
│   ├── schema.json
│   └── example.json
├── config/
│   └── agents.json
├── scripts/
│   ├── bootstrap-user.sh
│   ├── provision.py
│   └── check-local.sh
└── docs/
    ├── team-charter.md
    ├── workflows.md
    ├── acceptance.md
    ├── build-verification.md
    └── legacy-0.1-readme.md
```

## Getting started — Hostinger OneClick Edition 0.2

> **Pilot only:** this is an interactive bootstrap package for synthetic data. It is not a production-ready or unattended installer. The package has passed static checks, but has not been deployed or end-to-end tested on a live VPS.

### Prerequisites

- Fresh x86-64 Ubuntu 24.04 LTS VPS; Hostinger KVM 2 / 8 GB RAM is a suggested starting configuration, not a benchmarked requirement.
- Administrator access and a pre-installation snapshot.
- Internet connectivity to install upstream software and use the chosen AI provider.
- Supported AI provider credentials and billing arrangements.
- A separately created private Buzz community, distinct agent identities and explicitly authorised human users.
- Sufficient technical support to review tool permissions and validate security before activation.

### Step 1 — Upload and install

Upload `AthleteOS-Hostinger-OneClick-Edition.zip` via SFTP to `/root/` on a fresh VPS. Verify the server host key before transferring files. Open the server terminal as root and run:

```bash
cd /root
apt-get update && apt-get install -y unzip
unzip AthleteOS-Hostinger-OneClick-Edition.zip
cd AthleteOS-Hostinger-OneClick
bash install.sh
```

Type `INSTALL` when prompted. The script installs dependencies, creates a dedicated unprivileged `athleteos` account, invokes the official Hermes installer, builds the upstream Buzz CLI, provisions the eight profiles and runs local checks. Review the scripts before executing them. Upstream versions are not pinned; record the installed versions for reproducibility. Decline automatic service startup if offered by upstream tooling.

### Step 2 — Configure the first agent

```bash
su - athleteos
bash ~/AthleteOS-Hostinger-OneClick/setup-team.sh
```

Choose the Head Coach profile. Configure a supported AI model provider and the native Hermes Buzz gateway. Create/admit distinct agent identities and set explicit human allowlists, channel scope and mention gating using the upstream Buzz and Hermes procedures. Restrict terminal execution, arbitrary code, unrestricted filesystem/network access, delegation and scheduled jobs for the pilot. The menu assists configuration but does not enforce these policies.

### Step 3 — Verify and activate

Only after reviewing the effective settings, test local chat using fictional inputs:

```bash
td-head-coach chat
```

If the installed version requires a gateway service, install it, then start and inspect it:

```bash
td-head-coach gateway install
td-head-coach gateway start
td-head-coach gateway status
```

Follow [acceptance tests](docs/acceptance.md) before repeating setup for the remaining agents. To stop the first gateway:

```bash
td-head-coach gateway stop
```

For persistent systemd user services, the administrator may run `loginctl enable-linger athleteos` after reviewing service configuration. Confirm restart behavior after logout and reboot. See [START-HERE.md](START-HERE.md) for detailed setup and troubleshooting. Do not activate a gateway if access restrictions cannot be verified.

## Security, privacy and governance

AthleteOS follows an athlete-centric, human-led design. Written agent instructions are behavioral guidance, not a security boundary. Profile separation is not production tenant isolation.

- Use synthetic data exclusively in version 0.2. Do not upload athlete medical records, private psychological information, personal identifiers or confidential contracts.
- Never commit API keys, Nostr private keys, `.env` files, session histories, real athlete data or backups to GitHub.
- Apply least-privilege tool access, explicit user allowlists and independently verified channel permissions. Signing alone does not establish confidentiality.
- Test unauthorised access, cross-profile leakage, credential handling, prompt injection, agent routing and service restart behavior before expanding access.
- Implement separate OS accounts or containers, scoped credentials, audited data-layer authorisation and retention controls before multi-athlete production use.
- Assess Swiss data protection law, GDPR where applicable, cross-border processing and model-provider terms before using real athlete data.
- AI outputs are advisory. Clinical diagnosis, treatment, return-to-play clearance, mental healthcare and financial/legal decisions remain with appropriately qualified humans. No agent may autonomously make high-stakes decisions or override athlete consent.

Report suspected vulnerabilities privately to the repository maintainers; do not include credentials or personal data in public issues.

## Verification and current status

| Component | Version 0.2 status |
|---|---|
| Eight SOUL identities | Included |
| Eight specialist DARE2WIN skills | Included |
| Eight DARE2LAST skills and ROGER.md | Included |
| Hostinger bootstrap and interactive setup | Included; statically checked |
| Capsule JSON Schema and synthetic example | Included; schema validation passed |
| Live Hermes profile provisioning | Not integration-tested |
| Live Buzz connection, relay and invitations | Manual setup; not integration-tested |
| Automated multi-agent MDT and scheduled routines | Not implemented/configured |
| Live Athlete Capsule database/API and wearables | Planned |
| Enforced multi-tenant governance and production security | Pending |

See [build verification](docs/build-verification.md) for test scope. No live server deployment or commercial readiness is claimed.

## Roadmap

| Version / phase | Objective |
|---|---|
| 0.2 — current | Hostinger bootstrap, eight agent profiles and DARE2LAST philosophy |
| 0.3 | Live synthetic-data team pilot, pinned upstream versions and reproducible integration tests |
| 0.4 | Structured Capsule service, consent and access policies |
| 0.5 | Validated data connectors, scheduled routines and controlled multidisciplinary synthesis |
| 1.0 | Security-reviewed, multi-athlete Team Edition and administration interface |
| 2.0 | Academy and professional franchise editions; optional sponsorship/career modules |
| 3.0 | Potential multi-franchise league deployment, with strict organisational isolation |

These are proposed milestones, not delivery commitments. Advancement depends on testing, athlete and coach feedback, governance approval and available resources.

## Contributing and intellectual property

Contributions should prioritise reproducibility, athlete safety, transparent provenance and human oversight. Submit changes with documentation, synthetic examples, acceptance criteria and relevant tests. Changes to agent identities or coaching decision rules should receive domain review before deployment.

Hermes Agent and Buzz are independent upstream projects governed by their respective licenses. Their use does not imply endorsement by Nous Research or Block. SBLK-specific agent identities, skills, coaching workflows, branding and application materials are subject to the rights of their respective owners. No new open-source license or permission to redistribute proprietary SBLK materials is granted by this README. Repository maintainers should confirm and publish the applicable project license and third-party notices before public distribution.

## Resources

- [SBLK.club](https://sblk.club/)
- [SBLK DARE2WIN](https://sblk.club/dare2win/)
- [Hermes Agent](https://github.com/NousResearch/hermes-agent)
- [Hermes–Buzz integration](https://hermes-agent.nousresearch.com/docs/integrations/buzz)
- [Buzz from Block](https://github.com/block/buzz)
- [Buzz client releases](https://github.com/block/buzz-app/releases)
- [Hostinger VPS](https://www.hostinger.com/vps-hosting)
- [World Team Tennis](https://www.wtt.com/)

---

## The future of athlete development

**DARE2WIN** — Realise your sporting potential.

**DARE2OWN** — Own your intelligence, career and economic future.

**© COPYRIGHT** SBLK.club 2026 c/o Automony GmbH, CH-8802 Kilchberg Zurich, Switzerland. All rights reserved.


**DARE2LAST** — Build a sustainable, fulfilling professional career.

*One athlete. One team. Continuous intelligence. Human-led decisions.*

**SBLK AthleteOS — Develop the athlete. Empower the athlete. Sustain the career.**
