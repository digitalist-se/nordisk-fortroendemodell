# Security Policy

We take security issues in FormSurf and the Förtroendemodellen service
seriously. This document explains how to report a vulnerability and
what to expect afterwards.

## Supported versions

FormSurf is currently developed on a single track. Security fixes are
applied to the `main` branch of this repository; downstream deployments
are responsible for picking up updates. Tagged releases will be added as
the public release stabilises.

## Reporting a vulnerability

**Please do not file public GitHub issues for security vulnerabilities.**

Report suspected vulnerabilities privately through **GitHub Private
Vulnerability Reporting** on this repository: open the *Security* tab
and click *Report a vulnerability*. The form delivers your report to
all repository administrators, so reports are not gated on a single
person's inbox. Submissions are encrypted in transit and at rest by
GitHub.

When reporting, please include:

- A description of the issue and the potential impact
- Steps to reproduce, or a proof-of-concept
- The affected component (e.g. `formsurf/`, `livekit-service/`,
  knowledge ingestion, deployment configuration)
- Your name and affiliation, if you wish to be credited

## What to expect

- **Acknowledgement** within five working days of your report.
- **Initial assessment** within ten working days, including a triage
  decision and rough timeline.
- **Coordinated disclosure**: we will agree on a public disclosure date
  with the reporter before publishing any advisory. Default embargo is
  90 days, shorter if a fix is already deployed.
- **Credit**: reporters who wish to be credited will be acknowledged in
  the advisory and the release notes.

## Scope

In scope:

- The application code in `formsurf/` and `livekit-service/`
- Knowledge-ingestion scripts under `formsurf/scripts/`
- Deployment configuration in `.upsun/` and `docker-compose*.yml`
- Authentication, authorisation, rate limiting, and guardrails
- Prompt-injection issues that lead to data exfiltration, privilege
  escalation, or rendering of attacker-controlled content as if it
  were trusted

Out of scope:

- Vulnerabilities in third-party services (Mistral, OpenAI, LiveKit,
  ChromaDB, Valkey, Upsun) — please report those upstream
- Issues that require a compromised operator account or an already
  privileged attacker
- Findings from automated scanners without a demonstrated impact

## Operational security for the live service

The live Förtroendemodellen service is operated by Digg, Digdir, and
DVV. Vulnerabilities specific to the production deployment (rather than
to this codebase) should be reported through the operating agencies'
own channels — and, where the issue may also affect this codebase, to
the contact above.
