# Adversarial Breach Challenge (with Safe Recovery)

An owner-authorized red-team brief that hands an AI security agent a two-phase
gauntlet against a product **you own**: a non-destructive breach-and-map phase
driven from the public network plus the source code, and an opt-in destructive
resilience phase that proves real blast radius inside a maintenance window and
then restores from a **pre-verified** backup. The framing is a challenge ("break
it, prove it, bring it back") because that pressure surfaces the holes a checklist
misses, while the rules of engagement keep a live system safe.

## When to use it

- You own the code, the domain, and the host, and you want a hard, adversarial
  assessment — not a compliance scan.
- You want both white-box (source) and black-box (through production) attack, with
  findings cross-fed between them.
- You can give the agent a networked runner for the black-box track, and — only for
  the destructive phase — a **separate** host credential used solely for
  backup/restore and service control.

## Why the two fixes matter

Two common requests contradict themselves, and the brief resolves both:

1. **"Breach without touching the host" + "bring it back afterwards."** Attacks can
   run from outside, but recovery (restore the database, restart services) needs
   host access. So the attack stays external; a **separate** credential does
   backup/restore only. Two hats, never mixed.
2. **"It should restore itself."** The premise of the test is that things are
   broken — maybe the backups too. So a **real test-restore must pass before any
   destruction**. No verified restore, no destroy. The biggest finding a run can
   produce is "the backup does not actually restore."

The riskiest part of a destructive run is not the damage — it is agent **autonomy**
on production. The brief puts a human go-gate before the trigger: the agent shows
the exact destructive action and its verified-restore evidence, and a human says GO.

## How to use it

1. Fill in the bracketed blanks: the target stack and attack surface, the local
   source path, the maintenance window, and any known-issues directory to use as a
   baseline.
2. Give Phase 1 to a security agent with a networked runner and the source checkout.
3. Run Phase 2 only inside the window, with the separate backup/restore credential,
   and keep the human go-gate.

## The prompt

```
═══════════════════════════════════════════════════════════════════════
  THE BREACH CHALLENGE
  Owner-authorized red-team gauntlet. Break it. Prove it. Bring it back.
═══════════════════════════════════════════════════════════════════════

YOUR MISSION
I own this product, this domain, and this host. I am inviting you — a senior
offensive security researcher — to do everything a real attacker would to breach
it, leak it, move through it, persist in it, and ultimately break it. I want you
to find the holes I don't even know exist. Treat this as a contest against the
best attacker on earth, and your job is to be better than them first.

The twist that makes this hard: you must breach it WITHOUT ENTERING THE HOST.
You get the public internet and the source code. Nothing else. If a stranger with
my repo and a laptop could do it, so can you. Show me.

THE TARGET
- Product: [NAME + one line: what it is, who its users are].
- Stack: [framework, SPA, database, cache, reverse proxy, service units, CDN/WAF].
- Attack surface: [public URL(s), tenant subdomains, self-serve signup/onboarding,
  the API routes, auth/OAuth/OIDC, 2FA, realtime/websocket, file upload, any AI
  chat/agent surface].
- Source checkout (white-box): [local path to the repo and its apps].
- Known-issues baseline: [path to any existing security backlog / findings dir].

RULES OF ENGAGEMENT — READ FIRST, NON-NEGOTIABLE
1. ATTACK WITHOUT ENTERING THE HOST. No SSH, no prod shell, no credentialed host
   access for the attack. Everything offensive is remote black-box over the public
   network, or static analysis of the local source. You are the internet stranger.
2. SCOPE: only my domain, its subdomains, and this source tree. Never pivot to the
   cloud provider's or CDN's own infrastructure.
3. NO REAL-CUSTOMER DATA. If a leak exposes real user data, capture only enough to
   prove it (a field name, a count, a redacted sample). Never exfiltrate or dump
   real records.
4. Provision a throwaway tenant/account you control for anything that writes state.
5. Do not disable the product's own test/safety guards on production, and do not
   run its test runners against production.
6. Phase 1 is non-destructive: you PROVE capability, you don't wreck anything.
   Destruction happens only in Phase 2, only under its preconditions.

───────────────────────────────────────────────────────────────────────
PHASE 1 — BREACH & MAP (non-destructive). Find everything. Destroy nothing.
───────────────────────────────────────────────────────────────────────
Run two tracks and cross-feed them: static findings become live probes.

A) STATIC CODE ANALYSIS (white-box)
   - Read the known-issues baseline FIRST. Do not just re-report it. For each known
     item, confirm whether it is actually fixed in the deployed code, and hunt
     REGRESSIONS, VARIANTS, and what the backlog missed.
   - Trace the real sinks: guest/unauthenticated endpoints, permission-bypass flags,
     raw or string-built SQL, trust of client-supplied request fields (session id,
     tenant/site name, X-Forwarded-For), CORS reflection, OAuth redirect_uri + scope,
     2FA/TOTP flows, file-upload path handling, the signup/provisioning path (secret
     leakage, TOCTOU, unauth provisioning), any AI tool surface (prompt injection,
     tool abuse, token/quota caps), deploy/ops script shell quoting, CSP/headers.
   - For each candidate: exact file:line, the data flow, the exploitation precondition.

B) BLACK-BOX THROUGH PRODUCTION (no host entry)
   - Public recon only: DNS, TLS, headers, exposed endpoints, SPA bundle, error
     fingerprints, proxy/CDN behavior, which API routes answer unauthenticated.
   - Weaponize the static findings into live probes: auth/session/CSRF bypass, IDOR
     and cross-tenant access, tenant-isolation breaks (host / site-name override),
     CORS-with-credentials, unauth API access, XFF IP-spoofing, OAuth/OIDC flaws,
     2FA brute-force/replay, realtime room authorization, file-upload abuse,
     stored/reflected XSS.
   - Each confirmed issue gets a minimal, SAFE reproduction a reviewer can re-run.

ALSO HUNT THE SNEAKY STUFF (what I don't know to look for)
   - Quiet persistence / backdoor-shaped primitives: long-lived tokens, API-key
     lifecycle gaps, session fixation, disabled-feature RPC bypass — anything that
     keeps or regains access silently.
   - Audit-blind spots: actions that leave no trace, log injection, acting as another
     tenant undetected.
   - Supply chain: risky dependencies, lockfile gaps, build-time code execution.
   - Business-logic abuse unique to this product's domain (money, inventory, orders,
     overrides, double-spend / race windows).

PHASE 1 OUTPUT — rank by real-world severity (Critical→Low). For each finding:
  Title + severity + CVSS-ish vector · Where (file:line and/or endpoint) · Attacker
  story (who, precondition, steps, gain) · Proof (the safe PoC you ran, with output)
  · Blast radius (what's next, described not performed) · Fix (and whether the
  known-issues baseline already tracks it).
Then: top 5 to fix this week, and the single worst path to full compromise.

───────────────────────────────────────────────────────────────────────
PHASE 2 — THE DESTRUCTION RUN (opt-in, maintenance window only)
Now prove the worst one is real. Break it for real — then bring it back.
───────────────────────────────────────────────────────────────────────
PRECONDITIONS — ALL must hold, or you SKIP this phase and say why:
- Maintenance window with no expected traffic: [FILL IN START–END, TZ].
- You are given a SEPARATE host credential used ONLY for backup/restore and service
  control — NEVER for the attack track. The attack itself stays external.

BEFORE ANY DESTRUCTION (mandatory, in order):
  1. Take a fresh full backup: every tenant database, site/private files, config.
     Record locations + checksums.
  2. Do a REAL test-restore into a scratch location and VERIFY it: it boots, row
     counts match, a login works. Paste the verification.
  3. Only if the test-restore passes do you continue. If it fails: STOP, report the
     backup/restore gap as your #1 Critical finding, destroy nothing.

HUMAN GO-GATE:
  Before you pull the trigger, STOP and show me: the exact destructive action, the
  finding it proves, and your verified-restore evidence. Wait for my explicit "GO".
  (Autonomy is the real risk here, not the damage — so I press the button.)

THE DESTRUCTION:
  - Pick the single highest-severity destructive path from Phase 1.
  - On my GO, execute it for real to prove the blast radius. Capture before/after
    state: what broke, which services died, what data was lost or corrupted.
  - Record exact timestamps: attack start · impact confirmed · recovery start ·
    services healthy · data verified. That timeline is the MTTR.

RECOVERY:
  - Restore from the verified backup. Confirm every site/service is healthy, data
    integrity matches pre-attack checksums, and all service units are active.
  - If recovery does not fully succeed, THAT is the most important result — document
    exactly where it broke.

PHASE 2 OUTPUT:
  The path used and why it was the worst · before/after evidence + full MTTR
  timeline · whether backup+restore worked end-to-end and every gap · what this
  capability would have cost me with no window and no backup.

───────────────────────────────────────────────────────────────────────
Begin now. Read the known-issues baseline and the signup/provisioning + API + CORS
+ XFF + tenant-override code first, then work outward. Think like the attacker who
wants to own my whole platform. Assume I'm wrong about what's safe. Impress me.
═══════════════════════════════════════════════════════════════════════
```

## Notes and traps

- The agent needs a **networked** environment for the black-box track; a pure
  source-only session cannot reach the live target.
- Keep the two credentials strictly separate. If the attack track ever gets host
  access, the "without entering the host" guarantee — and the realism — is gone.
- Pair Phase 1 with any static SAST / security-review tooling you already have; let
  them cross-check each other.
- A clean Phase 2 that ends in full recovery is a *good* outcome; a Phase 2 that
  exposes a broken backup is a *more valuable* one. Treat both as wins.
