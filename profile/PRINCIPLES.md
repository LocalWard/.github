# LocalWard Principles

LocalWard is **local-first and privacy-first** — not local-only.

Local storage is the default for every tool we ship. Server components exist where they add genuine value, and every one of them is open source, self-hostable, and opt-in. Trust comes from transparency, not from a blanket no-network promise.

---

## The Trust Hierarchy

When a feature needs to reach beyond the user's machine, it follows a defined ladder:

1. **Local** — data lives on your device. This is the default for all LocalWard tools.
2. **Self-hosted** — you run the open-source server on your own hardware or VPS. Same code, no middleman.
3. **Third-party opt-in** — you provide your own credentials (API key, storage bucket). LocalWard doesn't proxy your data.
4. **LocalWard-hosted** — a convenience tier for users who don't want to self-host. Open-source server code, client-side encryption where feasible, zero-knowledge where possible. Never required.

---

## Non-Negotiables

These apply to every tool and every tier.

**Server components are open source.**
No closed binaries. No "trust us, the server is fine." If we can't open-source it, we don't ship it.

**Remote data is encrypted client-side when the data model allows.**
Some operations — like server-side search over embeddings — fundamentally can't work on ciphertext. When that's the case, the tradeoff is disclosed plainly before the user opts in. Never silently.

**Export is a first-class feature.**
Users can pull all their data out of any LocalWard tool at any time, in a portable format, without our involvement. Local export is never an afterthought.

**No telemetry. No analytics. No crash reporters without opt-in.**
We don't know what you're doing with our tools, and that's intentional.

**Stable ownership.**
Extensions are not sold or transferred. The tools you install remain under the same mission.

---

## Data Flow Transparency

Every LocalWard extension or plugin documents its data flow plainly in its README:

- What data is collected or stored
- Where it lives (device, self-hosted server, third-party, LocalWard-hosted)
- What leaves the device, under what conditions
- Which features require network access and whether they're on or off by default

This is a contract with the user, not marketing copy.

---

## What "Local-First" Means in Practice

- Extensions work fully offline. Network features are additive, never required.
- Data lives on your machine until you explicitly opt into something else.
- When an extension syncs to a server, it tells you — in the README, in the settings UI, and in the manifest permissions.
- The self-host path always exists. If LocalWard ever shuts down a hosted service, users are not stranded.

---

## What This Doesn't Mean

It does not mean LocalWard will never run servers. It means every server LocalWard runs is open source, every feature that uses it is opt-in, and the user is never forced to trust a closed system.

It does not mean "trust us." It means "verify us — here's the code, here's the data flow, here's the encryption."
