# Community Repo Design

**Date:** 2026-02-27
**Repo:** Kausora-Technologies/kausora-community
**Status:** Approved

## Purpose

Public community and customer-facing GitHub Discussions hub for Kausora Technologies.
Covers three product lines: ROS 2 / Robotics Tooling, SaaS Platform, and Embedded / Hardware+Software.

## Approach

Option B — Community-complete. Delivers README, CODE_OF_CONDUCT, GitHub Discussion templates,
and pre-written pinned discussion content. No governance overhead beyond what's needed.

## File Structure

```
kausora-community/
├── README.md
├── CODE_OF_CONDUCT.md
├── docs/
│   └── plans/
│       └── 2026-02-27-community-repo-design.md
└── .github/
    ├── DISCUSSION_TEMPLATE/
    │   ├── announcements.yml
    │   ├── bug-reports.yml
    │   ├── feature-requests.yml
    │   ├── q-a.yml
    │   └── general.yml
    └── DISCUSSION_CONTENT/
        ├── start-here.md
        ├── bug-reporting-guide.md
        ├── roadmap-feature-requests.md
        └── known-issues.md
```

## README.md

- Header + brief description of what this space is for
- Discussion categories table (Announcements, Bug Reports, Feature Requests, Q&A, General)
- Ground rules section: prominently warns no secrets, no credentials, no client data, no NDA-covered info
- Security vulnerabilities: direct to contact@kausora.com privately
- Private support contact: contact@kausora.com

## CODE_OF_CONDUCT.md

Short and clear. Key rules: be respectful, no confidential information, no spam.
Based on Contributor Covenant, simplified for a customer community context.

## Discussion Templates

All templates share:
- Product dropdown with 4 options: `ROS 2 / Robotics Tooling`, `SaaS Platform`, `Embedded / Hardware+Software`, `General`
- Confidentiality acknowledgment checkbox: user confirms no secrets, credentials, client data, or NDA-covered info

### announcements.yml
Minimal. Markdown notice only — no user-fillable fields. Admin/Kausora team only.

### bug-reports.yml
Fields: product dropdown, version (text), severity dropdown (Critical/High/Medium/Low),
bug description, steps to reproduce, expected behavior, actual behavior, confidentiality checkbox.

### feature-requests.yml
Fields: product dropdown, problem/motivation, proposed solution, alternatives considered,
confidentiality checkbox.

### q-a.yml
Fields: product dropdown, what are you trying to do, what have you already tried,
confidentiality checkbox.

### general.yml
Fields: product dropdown, topic, confidentiality checkbox.

## DISCUSSION_CONTENT (Pinned Posts)

Files are pre-written markdown ready to copy-paste into GitHub Discussions UI when creating pinned posts.

### start-here.md
Welcome post. Covers: community purpose, category guide, confidentiality rules, contact link.

### bug-reporting-guide.md
Effective bug report guide. Covers: what to include, what NOT to include (credentials, client data,
internal configs), how to handle security issues (contact@kausora.com privately).

### roadmap-feature-requests.md
How feature requests are handled: reviewed by team, upvotes signal priority, responses with
planned/under consideration/not planned status. Encourages problem descriptions over solution prescriptions.

### known-issues.md
Living document maintained by Kausora team. Ships with a table template:
| Issue | Products Affected | Workaround | Status |
Last updated date field included.

## Tone

Friendly but professional. Approachable for developers and community members,
clear and serious about confidentiality boundaries.

## Contact

All contact references point to: contact@kausora.com
