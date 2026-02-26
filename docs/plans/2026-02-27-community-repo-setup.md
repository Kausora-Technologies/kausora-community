# Community Repo Setup — Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Set up the kausora-community repo with README, CODE_OF_CONDUCT, GitHub Discussion templates, and pinned discussion content files.

**Architecture:** All files are static content — no build steps, no dependencies. GitHub reads `.github/DISCUSSION_TEMPLATE/*.yml` automatically for discussion forms. `.github/DISCUSSION_CONTENT/*.md` files are pre-written copy for pinned posts that must be created manually in the GitHub UI.

**Tech Stack:** Markdown, GitHub Discussion template YAML (same schema as GitHub Issue Forms)

---

## Task 1: README.md

**Files:**
- Create: `README.md`

**Step 1: Create the file**

```markdown
# Kausora Technologies Community

Welcome to the official Kausora Technologies community — the place for customers,
developers, and partners to ask questions, share feedback, and stay up to date on our products.

## What this space is for

- Getting help with Kausora products
- Reporting bugs and tracking known issues
- Suggesting features and following our roadmap
- Sharing what you've built with Kausora technology

## Discussion Categories

| Category | Use it for |
|---|---|
| 📣 Announcements | Official updates from the Kausora team (read-only for community members) |
| 🐛 Bug Reports | Something isn't working as expected |
| 💡 Feature Requests | Ideas and improvements you'd like to see |
| ❓ Q&A | Questions about setup, usage, and integrations |
| 💬 General | Everything else |

## Ground Rules

> ⚠️ **No secrets. No confidential information. Everything posted here is public and permanent.**

- **No credentials** — Do not post API keys, tokens, passwords, or any secrets
- **No client information** — Do not share client names, project details, or anything covered by NDA
- **No internal Kausora information** — Do not share unreleased features, internal roadmap details, or proprietary IP
- **Security vulnerabilities** — Do not post security issues publicly. Contact us privately at [contact@kausora.com](mailto:contact@kausora.com)

## Need private support?

For account, billing, or sensitive issues: [contact@kausora.com](mailto:contact@kausora.com)
```

**Step 2: Verify**

Open `README.md`. Confirm:
- Categories table renders correctly
- Ground rules block is visually prominent
- Email link is `contact@kausora.com`

**Step 3: Commit**

```bash
git add README.md
git commit -m "docs: add README"
```

---

## Task 2: CODE_OF_CONDUCT.md

**Files:**
- Create: `CODE_OF_CONDUCT.md`

**Step 1: Create the file**

```markdown
# Code of Conduct

## Our Commitment

Kausora Technologies is committed to providing a welcoming and respectful community
for everyone. We expect all participants to uphold this standard.

## Expected Behaviour

- Be respectful and considerate in all interactions
- Provide constructive feedback
- Stay on topic and keep discussions relevant
- Accept differing viewpoints gracefully

## Unacceptable Behaviour

- Harassment, discrimination, or personal attacks of any kind
- Posting confidential information (credentials, client data, internal company information)
- Spam or self-promotion unrelated to community topics
- Any conduct that would be considered inappropriate in a professional setting

## Confidentiality

This is a public forum. Do not post:

- API keys, tokens, passwords, or any secrets
- Client names, project details, or NDA-covered information
- Internal Kausora information, unreleased features, or proprietary IP

## Enforcement

Violations may result in removal of content or banning from the community.
To report an issue, contact [contact@kausora.com](mailto:contact@kausora.com).

## Attribution

This Code of Conduct is adapted from the [Contributor Covenant](https://www.contributor-covenant.org/).
```

**Step 2: Verify**

Open `CODE_OF_CONDUCT.md`. Confirm confidentiality section is present and email is correct.

**Step 3: Commit**

```bash
git add CODE_OF_CONDUCT.md
git commit -m "docs: add CODE_OF_CONDUCT"
```

---

## Task 3: Discussion Templates

**Files:**
- Create: `.github/DISCUSSION_TEMPLATE/announcements.yml`
- Create: `.github/DISCUSSION_TEMPLATE/bug-reports.yml`
- Create: `.github/DISCUSSION_TEMPLATE/feature-requests.yml`
- Create: `.github/DISCUSSION_TEMPLATE/q-a.yml`
- Create: `.github/DISCUSSION_TEMPLATE/general.yml`

**Step 1: Create `.github/DISCUSSION_TEMPLATE/announcements.yml`**

```yaml
body:
  - type: markdown
    attributes:
      value: |
        ## 📣 Announcement

        This category is for official updates from the Kausora team.
        Community members can comment but cannot create new announcements.

        For questions or feedback about this announcement, use the **Q&A** or **General** categories.
```

**Step 2: Create `.github/DISCUSSION_TEMPLATE/bug-reports.yml`**

```yaml
title: "[Bug]: "
body:
  - type: markdown
    attributes:
      value: |
        ## Before you submit

        - Search existing bug reports to avoid duplicates
        - **Do not include** API keys, credentials, client data, or any confidential information
        - For security vulnerabilities, contact [contact@kausora.com](mailto:contact@kausora.com) privately — do not post here

  - type: dropdown
    id: product
    attributes:
      label: Product Area
      description: Which Kausora product is this bug related to?
      options:
        - ROS 2 / Robotics Tooling
        - SaaS Platform
        - Embedded / Hardware+Software
        - General
    validations:
      required: true

  - type: input
    id: version
    attributes:
      label: Version
      description: What version are you running?
      placeholder: "e.g. 1.2.3"
    validations:
      required: true

  - type: dropdown
    id: severity
    attributes:
      label: Severity
      options:
        - "Critical — system is unusable"
        - "High — major feature broken"
        - "Medium — feature partially broken, workaround exists"
        - "Low — minor issue"
    validations:
      required: true

  - type: textarea
    id: description
    attributes:
      label: Bug Description
      description: A clear and concise description of what the bug is.
    validations:
      required: true

  - type: textarea
    id: steps
    attributes:
      label: Steps to Reproduce
      description: Step-by-step instructions to reproduce the issue.
      placeholder: |
        1. Go to...
        2. Click on...
        3. See error...
    validations:
      required: true

  - type: textarea
    id: expected
    attributes:
      label: Expected Behaviour
      description: What did you expect to happen?
    validations:
      required: true

  - type: textarea
    id: actual
    attributes:
      label: Actual Behaviour
      description: What actually happened?
    validations:
      required: true

  - type: checkboxes
    id: confidentiality
    attributes:
      label: Confidentiality Acknowledgment
      options:
        - label: I confirm this report contains no API keys, credentials, client data, NDA-covered information, or internal Kausora IP.
          required: true
```

**Step 3: Create `.github/DISCUSSION_TEMPLATE/feature-requests.yml`**

```yaml
title: "[Feature Request]: "
body:
  - type: markdown
    attributes:
      value: |
        ## Suggest a feature

        The best feature requests describe the **problem** you're trying to solve, not just the solution.
        Search existing requests before submitting — if yours already exists, upvote it instead.

        **Do not include** any confidential information, client data, or internal Kausora IP.

  - type: dropdown
    id: product
    attributes:
      label: Product Area
      description: Which product area does this feature relate to?
      options:
        - ROS 2 / Robotics Tooling
        - SaaS Platform
        - Embedded / Hardware+Software
        - General
    validations:
      required: true

  - type: textarea
    id: problem
    attributes:
      label: Problem / Motivation
      description: What problem are you trying to solve? What is the current limitation?
    validations:
      required: true

  - type: textarea
    id: solution
    attributes:
      label: Proposed Solution
      description: How would you like to see this problem solved?
    validations:
      required: true

  - type: textarea
    id: alternatives
    attributes:
      label: Alternatives Considered
      description: Have you considered any alternative solutions or workarounds?
    validations:
      required: false

  - type: checkboxes
    id: confidentiality
    attributes:
      label: Confidentiality Acknowledgment
      options:
        - label: I confirm this request contains no API keys, credentials, client data, NDA-covered information, or internal Kausora IP.
          required: true
```

**Step 4: Create `.github/DISCUSSION_TEMPLATE/q-a.yml`**

```yaml
title: "[Q&A]: "
body:
  - type: markdown
    attributes:
      value: |
        ## Ask a question

        Search existing Q&A threads before posting — your question may already be answered.

        **Do not include** any confidential information, credentials, or client-specific details.

  - type: dropdown
    id: product
    attributes:
      label: Product Area
      description: Which product area does your question relate to?
      options:
        - ROS 2 / Robotics Tooling
        - SaaS Platform
        - Embedded / Hardware+Software
        - General
    validations:
      required: true

  - type: textarea
    id: trying
    attributes:
      label: What are you trying to do?
      description: Describe your goal or the task you are working on.
    validations:
      required: true

  - type: textarea
    id: tried
    attributes:
      label: What have you already tried?
      description: What steps have you taken? What did you find?
    validations:
      required: true

  - type: checkboxes
    id: confidentiality
    attributes:
      label: Confidentiality Acknowledgment
      options:
        - label: I confirm this question contains no API keys, credentials, client data, NDA-covered information, or internal Kausora IP.
          required: true
```

**Step 5: Create `.github/DISCUSSION_TEMPLATE/general.yml`**

```yaml
body:
  - type: markdown
    attributes:
      value: |
        ## General Discussion

        Use this category for topics that do not fit elsewhere.

        **Do not include** any confidential information, credentials, or client-specific details.

  - type: dropdown
    id: product
    attributes:
      label: Product Area
      description: Which product area does this relate to?
      options:
        - ROS 2 / Robotics Tooling
        - SaaS Platform
        - Embedded / Hardware+Software
        - General
    validations:
      required: true

  - type: textarea
    id: topic
    attributes:
      label: What would you like to discuss?
    validations:
      required: true

  - type: checkboxes
    id: confidentiality
    attributes:
      label: Confidentiality Acknowledgment
      options:
        - label: I confirm this post contains no API keys, credentials, client data, NDA-covered information, or internal Kausora IP.
          required: true
```

**Step 6: Verify**

Check that the `.github/DISCUSSION_TEMPLATE/` directory contains exactly 5 files:
```bash
ls .github/DISCUSSION_TEMPLATE/
# announcements.yml  bug-reports.yml  feature-requests.yml  general.yml  q-a.yml
```

**Step 7: Commit**

```bash
git add .github/DISCUSSION_TEMPLATE/
git commit -m "feat: add GitHub Discussion templates"
```

---

## Task 4: Pinned Discussion Content

**Files:**
- Create: `.github/DISCUSSION_CONTENT/start-here.md`
- Create: `.github/DISCUSSION_CONTENT/bug-reporting-guide.md`
- Create: `.github/DISCUSSION_CONTENT/roadmap-feature-requests.md`
- Create: `.github/DISCUSSION_CONTENT/known-issues.md`

> **Note:** These files are NOT read by GitHub automatically. They are pre-written content to copy-paste into the GitHub Discussions UI when creating pinned posts. The `DISCUSSION_CONTENT/` folder is just a holding place.

**Step 1: Create `.github/DISCUSSION_CONTENT/start-here.md`**

```markdown
# 👋 Welcome to the Kausora Community

Welcome! This is the official community space for Kausora Technologies customers,
developers, and partners.

## What this space is for

- Getting help with Kausora products
- Reporting bugs and tracking known issues
- Suggesting features and following our roadmap
- Sharing what you've built with Kausora technology

## Discussion Categories

| Category | Use it for |
|---|---|
| 📣 **Announcements** | Official updates from the Kausora team |
| 🐛 **Bug Reports** | Something isn't working as expected |
| 💡 **Feature Requests** | Ideas and improvements you'd like to see |
| ❓ **Q&A** | Questions about setup, usage, and integrations |
| 💬 **General** | Everything else |

## Ground Rules

> ⚠️ **Everything posted here is public and permanent.**

- **No credentials** — No API keys, tokens, passwords, or secrets
- **No client information** — No client names, project details, or NDA-covered content
- **No internal Kausora information** — No unreleased features, internal roadmap details, or proprietary IP
- **No security vulnerabilities** — Report these privately at contact@kausora.com

## How to get the most out of this community

1. **Search before posting** — your question may already be answered
2. **Use the right category** — it helps us respond faster
3. **Be specific** — the more detail you provide, the better the help you'll get
4. **Be respectful** — we're all here to help each other

## Need private support?

Contact us at [contact@kausora.com](mailto:contact@kausora.com) for account, billing,
security, or sensitive issues.

---

*This discussion is pinned. See also: [Code of Conduct](../../CODE_OF_CONDUCT.md)*
```

**Step 2: Create `.github/DISCUSSION_CONTENT/bug-reporting-guide.md`**

```markdown
# 🐛 How to Report Bugs Effectively

A well-written bug report gets resolved faster. Here's what to include — and what to leave out.

## What to include

- **Product and version** — which Kausora product, which version number
- **Steps to reproduce** — exact steps, from a clean state if possible
- **Expected behaviour** — what should have happened
- **Actual behaviour** — what actually happened
- **Environment** — OS, hardware, relevant configuration (sanitised — see below)
- **Error messages or logs** — paste the relevant output with sensitive values removed

## What NOT to include

> ⚠️ **This is a public forum. Everything you post is visible to everyone.**

- **No API keys or tokens** — remove all credentials before pasting config or logs
- **No client names or project details** — describe your use case generically
- **No NDA-covered information** — if you're unsure, don't post it
- **No internal Kausora information** — internal configs, unreleased feature references, etc.

When pasting logs or config, replace sensitive values with placeholders:

```
API_KEY=<redacted>
CLIENT_ID=<your-client-id>
```

## Security vulnerabilities

**Do not post security vulnerabilities publicly.**

If you've found a security issue, contact us privately at
[contact@kausora.com](mailto:contact@kausora.com) with a description and we'll respond promptly.

## Before you post

1. Search existing bug reports — it may already be reported or fixed
2. Check the [Known Issues](#) pinned discussion
3. Make sure you're on the latest version

## After you post

The Kausora team will triage your report and respond. We may ask follow-up questions
or request additional information. Keep notifications on so you don't miss a reply.
```

**Step 3: Create `.github/DISCUSSION_CONTENT/roadmap-feature-requests.md`**

```markdown
# 💡 Roadmap & Feature Requests

Use this space to suggest features, share use cases, and follow what's coming to Kausora products.

## How to submit a feature request

1. **Search first** — if your request already exists, upvote it (👍) rather than creating a duplicate
2. **Describe the problem, not just the solution** — "I need X" is less useful than "I can't do Y because Z"
3. **Use the Feature Requests category** with the provided template
4. **Be specific about your product area** — ROS 2 / Robotics Tooling, SaaS Platform, or Embedded / Hardware+Software

## How we handle requests

The Kausora team reviews feature requests regularly. We respond with one of these statuses:

| Status | Meaning |
|---|---|
| 👀 **Under Review** | We've seen it and are evaluating it |
| ✅ **Planned** | Confirmed for a future release |
| 🔄 **In Progress** | Actively being built |
| ✔️ **Shipped** | Released — we'll link to the release notes |
| 💭 **Under Consideration** | Interesting but not yet prioritised |
| ❌ **Not Planned** | Won't be built — we'll explain why |

Upvotes help us understand demand. High-upvote requests get prioritised.

## What we can't promise

- Specific timelines — we don't commit to dates publicly
- All requests will be implemented — some won't be the right fit
- Feature requests shared here are visible to everyone

## Keep confidentiality in mind

> ⚠️ Do not share client names, project details, NDA-covered information, or internal Kausora IP.

Describe your use case generically: "we're building a system that does X"
rather than "our client [name] needs Y".
```

**Step 4: Create `.github/DISCUSSION_CONTENT/known-issues.md`**

```markdown
# ⚠️ Known Issues

This discussion is maintained by the Kausora team. It lists active known issues across
all products with available workarounds and status updates.

**Last updated:** <!-- Kausora team: update this date when making changes -->

---

## Active Known Issues

| # | Issue | Product | Workaround | Status |
|---|---|---|---|---|
| — | *No active known issues at this time* | — | — | — |

<!--
Kausora team: use the row format below when adding issues.

| KI-001 | Brief description of the issue | ROS 2 / Robotics Tooling | Workaround steps or "None" | Investigating / Fix in progress / Fixed in vX.Y.Z |
-->

---

## Recently Resolved

| # | Issue | Product | Fixed In |
|---|---|---|---|
| — | *None yet* | — | — |

---

*Found a bug not listed here? Post in [Bug Reports](../../discussions/new?category=bug-reports).*
*For urgent issues, contact [contact@kausora.com](mailto:contact@kausora.com).*
```

**Step 5: Verify**

Check that `.github/DISCUSSION_CONTENT/` contains exactly 4 files:
```bash
ls .github/DISCUSSION_CONTENT/
# bug-reporting-guide.md  known-issues.md  roadmap-feature-requests.md  start-here.md
```

**Step 6: Commit**

```bash
git add .github/DISCUSSION_CONTENT/
git commit -m "feat: add pinned discussion content"
```

---

## Task 5: Final Check and Push

**Step 1: Verify full file tree**

```bash
find . -not -path './.git/*' -not -path './docs/*' | sort
```

Expected output:
```
.
./CODE_OF_CONDUCT.md
./README.md
./.github
./.github/DISCUSSION_CONTENT
./.github/DISCUSSION_CONTENT/bug-reporting-guide.md
./.github/DISCUSSION_CONTENT/known-issues.md
./.github/DISCUSSION_CONTENT/roadmap-feature-requests.md
./.github/DISCUSSION_CONTENT/start-here.md
./.github/DISCUSSION_TEMPLATE
./.github/DISCUSSION_TEMPLATE/announcements.yml
./.github/DISCUSSION_TEMPLATE/bug-reports.yml
./.github/DISCUSSION_TEMPLATE/feature-requests.yml
./.github/DISCUSSION_TEMPLATE/general.yml
./.github/DISCUSSION_TEMPLATE/q-a.yml
```

**Step 2: Review git log**

```bash
git log --oneline
```

Expected: 5 commits — design doc, README, CODE_OF_CONDUCT, discussion templates, discussion content.

**Step 3: Push**

```bash
git push origin main
```

---

## Post-Push: GitHub UI Steps (Manual)

These steps must be done in the GitHub web UI — they cannot be automated via files:

1. **Enable GitHub Discussions** on the repo: Settings → Features → Discussions ✓
2. **Create Discussion categories** (must match template slugs exactly):
   - `Announcements` (slug: `announcements`)
   - `Bug Reports` (slug: `bug-reports`)
   - `Feature Requests` (slug: `feature-requests`)
   - `Q&A` (slug: `q-a`)
   - `General` (slug: `general`)
3. **Set Announcements to admin-only** (prevents community from posting there)
4. **Create pinned discussions** — copy content from `.github/DISCUSSION_CONTENT/`:
   - `start-here.md` → pin in General
   - `bug-reporting-guide.md` → pin in Bug Reports
   - `roadmap-feature-requests.md` → pin in Feature Requests
   - `known-issues.md` → pin in Bug Reports or Announcements
