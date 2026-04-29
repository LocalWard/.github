# LocalWard

## Mission

LocalWard exists to rebuild trust in browser software.

We create a network of small, focused tools that users can rely on without second-guessing what they do, who controls them, or how they evolve over time.

Our commitment is simple:

* Tools do exactly what they claim, nothing more
* Behavior does not change unexpectedly after install
* User data is never treated as a product
* Software is maintained for the long term, not abandoned or sold

LocalWard is not trying to build everything. It is building the tools people depend on most, and making sure they remain safe, stable, and predictable.

---

## What This Repository Is

This repository contains the foundation for the LocalWard platform and its network of browser extensions.

The goal is not to create a single all-in-one extension, but a collection of independent, purpose-built tools that share a common standard for:

* Security
* Privacy
* Transparency
* Stability

Each extension stands on its own. The platform ensures they all meet the same bar.

---

## Core Principles

### 1. Single Purpose

Every extension does one thing well. No feature creep, no hidden functionality.

### 2. Stable Ownership

Extensions are not sold or transferred. What you install is what you continue to use.

### 3. Transparent Behavior

No hidden data collection, no unclear permissions, no silent changes in functionality. Every tool documents its data flow plainly.

### 4. Local-First, Privacy-First

Local is the default. Data stays on your machine unless you explicitly opt into a server feature. When server components exist, they are open source, self-hostable, and the user owns the decision.

### 5. Long-Term Maintenance

A sustainable model ensures tools remain updated, secure, and compatible.

---

## Trust Model

LocalWard is **local-first and privacy-first — not local-only**.

When a feature needs to reach beyond the user's machine, it follows a defined ladder:

1. **Local** — data lives on your device. The default.
2. **Self-hosted** — you run the open-source server on your own hardware.
3. **Third-party opt-in** — you provide your own credentials. We don't proxy.
4. **LocalWard-hosted** — a convenience tier; open-source code, encrypted where possible, never required.

Non-negotiables across all tiers: server components are open source, remote data is encrypted client-side where the data model allows, users can always export everything and walk away, and no telemetry without explicit opt-in.

See [PRINCIPLES.md](./PRINCIPLES.md) for the full document.

---

## Architecture Overview

LocalWard follows a modular approach:

* Independent extensions per feature
* Shared internal libraries and patterns
* Consistent permission and security review process
* Unified design and UX conventions

This allows each tool to remain simple and auditable, while still benefiting from a shared foundation.

---

## Initial Focus Areas

LocalWard prioritizes tools where trust matters most:

* Security and authentication helpers
* Privacy and tracking controls
* Focus and productivity tools
* Lightweight, high-utility browser features

Each tool must justify its existence and remain maintainable over time.

---

## Development Philosophy

* Minimize permissions by default
* Local-first; remote is opt-in, disclosed, and self-hostable
* Make behavior easy to inspect and understand
* Avoid dependencies that introduce risk
* Ship only when behavior is predictable and stable

---

## Long-Term Vision

LocalWard aims to become a trusted layer for browser tools.

A place where users can install software without worrying about:

* Ownership changes
* Hidden monetization
* Feature drift
* Abandonment

Trust is not a feature. It is the product.

---

## Naming

LocalWard is the parent organization.

Individual tools are released under a consistent naming system:

* LocalWard BrowseLog
* LocalWard SaveChats
* LocalWard Webhooks for Obsidian

Each tool is independent, but part of the same trusted network.

---

## Status

Active development. See individual repos for current status.

---

## Contributing

Guidelines and contribution standards will be defined as the platform stabilizes.

The bar for inclusion is high. Every addition must align with the core principles and long-term mission.

---

## License

MIT
