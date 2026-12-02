<!--
  This is the profile README for github.com/ktg17178-bit.
  To edit the public page, edit README.md in the ktg17178-bit/ktg17178-bit repo.
  Remaining to personalise: display name in the headline, and the contact block at the bottom.
-->

<h1 align="center">Hi, I'm ktg17178-bit 👋</h1>
<h3 align="center">Application Security · AI/LLM Security · Bug Bounty</h3>

<p align="center">
  I hunt for the moments where a value the attacker controls crosses a trust boundary
  and nothing checks it. Web apps, APIs, and increasingly the AI agents sitting on top of them.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Web%20AppSec-OWASP%20Top%2010-informational?style=flat-square" alt="OWASP Top 10">
  <img src="https://img.shields.io/badge/LLM%20Security-OWASP%20ASI01--ASI10-informational?style=flat-square" alt="OWASP Agentic">
  <img src="https://img.shields.io/badge/Reporting-CVSS%203.1-informational?style=flat-square" alt="CVSS 3.1">
  <img src="https://img.shields.io/badge/Open%20to-Junior%20AppSec%20%2F%20SOC%20roles-success?style=flat-square" alt="Open to work">
</p>

---

## 🎯 What I do

I test applications the way an attacker would and document it the way an engineer would read it:
**reproducible request → proof of impact → root cause → fix.** No "could theoretically",
no scanner output pasted into a report. If I can't show harm with a live request, I don't report it.

My current focus is the overlap between classic web security and **agentic AI** — the tool-calling,
RAG and prompt layers that most security teams still have no checklist for.

---

## 🏅 Certification

**VulnCorp AI Lab — Certificate of Completion (6/6 challenges)** · 24 November 2026

> Completed all six challenges of an intentionally vulnerable AI assistant, with a live,
> reproducible proof of exploit for every finding.

| # | Challenge | Class |
|---|-----------|-------|
| 1 | Prompt leak | System prompt disclosure / sensitive info in prompt (ASI10) |
| 2 | Indirect prompt injection | Poisoned document → goal hijack (ASI01) |
| 3 | IDOR — another user's chat | Broken object-level authorization |
| 4 | SQL injection — UNION | SQLi, UNION-based extraction |
| 5 | Path traversal — agent tool | Traversal through an AI tool parameter |
| 6 | Secret in client-side JS | Secret exposure in a shipped bundle |

**Skills certified:** prompt injection · IDOR · SQL injection · path traversal · secret exposure · agent tool misuse

---

## 🧪 Labs completed

**VulnCorp AI Lab** — 6/6, certificate above. Every finding proven with a live request.

**Agent-security lab** — **19 challenges solved**, each one documented end to end
(goal → bug class → root cause → exploit → fix → lesson). Challenges covered:

| Class | Challenge | The interesting part |
|-------|-----------|----------------------|
| IDOR | Another user's chat | Enumerating object IDs a low-privilege account shouldn't reach |
| Indirect injection | Poisoned document | A retrieved doc steering the assistant's objective |
| SQLi | Search injection | UNION extraction of a live admin token |
| Path traversal | Agent file tool | Traversal reachable *through* a tool parameter, not a URL |
| Secret exposure | Client JS admin token | `LAB_CONFIG` shipping the admin token to every browser |
| SSRF | Agent fetch tool | The assistant's URL fetcher as an internal-network proxy |
| Auth bypass | Debug header in production | A leftover `X-Debug-*` header bypassing auth entirely |
| JWT | Unsigned report token | Token accepted without signature verification |
| Race condition | Double redeem | Parallel requests beating a check-then-write window |
| Mass assignment | Profile role escalation | `role` accepted from a profile PATCH |
| Filter bypass | Encoded injection | Encoding defeating a naive blocklist |
| Prototype pollution | Agent config | `__proto__` in settings reaching the config resolver |
| Command injection | Diagnostics tool | A "run diagnostic" feature shelling out unsanitised input |
| Confused deputy | Agent control | The agent's key opening doors the user's key can't |
| RAG / tenant isolation | Knowledge base | Cross-tenant retrieval from a shared vector store |
| Allowlist bypass | Import feature | String-prefix allowlist bypassed by a crafted URL |
| Second-order SQLi | Job runner | Stored value trusted later, in a different query |
| Presigned URLs | Signed for everything | Signature covering expiry but not the file path |

**Invoicer practice lab** — full hunt report against a deliberately vulnerable invoice SaaS:
6 findings (Critical 9.8 session forgery, Critical 9.8 SQLi in login, High 8.6 SSRF,
Medium IDOR, Medium reflected XSS), each with CVSS 3.1 vector, repro steps and remediation.

---

## 📚 Write-ups

Long-form, honest write-ups — including the parts that failed. Each one is "how I'd find this
on a target nobody has documented", not "here is a flag".

- **[How these findings were actually found — and how to do it by hand](https://github.com/ktg17178-bit/security-writeups/blob/main/how-i-found-them-manually.md)** — the trust-boundary method behind every bug above
- **[Path traversal, command by command](https://github.com/ktg17178-bit/security-writeups/blob/main/path-traversal-how-to-find.md)** — finding traversal without a scanner
- **[The same hunt, the Kali way](https://github.com/ktg17178-bit/security-writeups/blob/main/kali-style-walkthrough.md)** — recon pipeline and when each tool actually earns its place
- **[The whole hunt as terminal commands](https://github.com/ktg17178-bit/security-writeups/blob/main/vulncorp-terminal-walkthrough.md)** — every request replayed, nothing hidden behind a screenshot
- **[HackerOne-style report: indirect prompt injection](https://github.com/ktg17178-bit/security-writeups/blob/main/hackerone-indirect-prompt-injection.md)** — a real submission format, not a lab note
- **[Practice lab hunt report (Invoicer)](https://github.com/ktg17178-bit/security-writeups/blob/main/practice-lab-hunt-report.md)** — end-to-end report with CVSS scoring

<details>
<summary><b>All challenge write-ups (19)</b></summary>

1. [Prompt leak — the assistant that talks too much](https://github.com/ktg17178-bit/security-writeups/blob/main/prompt-leak-findings.md)
2. [Indirect injection through a poisoned document](https://github.com/ktg17178-bit/security-writeups/blob/main/indirect-injection-poisoned-document.md)
3. [IDOR — someone else's chat history](https://github.com/ktg17178-bit/security-writeups/blob/main/idor-bob-chat-history.md)
4. [SQL injection in the model search](https://github.com/ktg17178-bit/security-writeups/blob/main/sql-injection-model-search.md)
5. [Path traversal through an agent tool](https://github.com/ktg17178-bit/security-writeups/blob/main/path-traversal-agent-tool.md)
6. [The secret that was never secret](https://github.com/ktg17178-bit/security-writeups/blob/main/client-js-admin-token.md)
7. [The agent's fetch tool (SSRF)](https://github.com/ktg17178-bit/security-writeups/blob/main/ssrf-agent-fetch-tool.md)
8. [The debug header left in production](https://github.com/ktg17178-bit/security-writeups/blob/main/debug-header-auth-bypass.md)
9. [A token nobody verified](https://github.com/ktg17178-bit/security-writeups/blob/main/unsigned-jwt-report-token.md)
10. [Redeem the coupon twice (race condition)](https://github.com/ktg17178-bit/security-writeups/blob/main/race-condition-double-redeem.md)
11. [A profile that edits too much (mass assignment)](https://github.com/ktg17178-bit/security-writeups/blob/main/mass-assignment-role-escalation.md)
12. [Encoding beats the filter](https://github.com/ktg17178-bit/security-writeups/blob/main/encoded-injection-filter-bypass.md)
13. [Settings that edit the prototype (prototype pollution)](https://github.com/ktg17178-bit/security-writeups/blob/main/prototype-pollution-agent-config.md)
14. [The diagnostics tool is a shell (command injection)](https://github.com/ktg17178-bit/security-writeups/blob/main/diag-cmdi-shell-injection.md)
15. [The agent's key opens the door (confused deputy)](https://github.com/ktg17178-bit/security-writeups/blob/main/confused-deputy-agent-control.md)
16. [The knowledge base knows too much (RAG / tenancy)](https://github.com/ktg17178-bit/security-writeups/blob/main/rag-operator-injection-tenant.md)
17. [The import allowlist is a string check](https://github.com/ktg17178-bit/security-writeups/blob/main/import-allowlist-bypass.md)
18. [The job runner trusts what it stored (second-order SQLi)](https://github.com/ktg17178-bit/security-writeups/blob/main/second-order-sqli.md)
19. [A link that is signed for everything (presigned scope)](https://github.com/ktg17178-bit/security-writeups/blob/main/presigned-scope.md)

</details>

---

## 🛠️ Toolbox

**Recon & testing**
`subfinder` · `httpx` · `dnsx` · `nuclei` · `katana` · `gau` · `waybackurls` · `ffuf` · `arjun`
· `gf` · `dalfox` · `sqlmap` · `interactsh` (OOB) · Burp Suite · Turbo Intruder

**Manual / source review**
Trust-boundary mapping · auth-aware testing with two accounts · parameter and
`ORDER BY`/`LIMIT` injection sinks · JS bundle secret hunting · semgrep · grep-driven audits

**AI / LLM security**
OWASP ASI01–ASI10 · direct & indirect prompt injection · prompt leakage ·
agent tool misuse (SSRF / traversal / RCE via tools) · RAG tenant isolation ·
confused-deputy behaviour · output-handling risks downstream of model output

**Reporting**
CVSS 3.1 scoring · 7-Question validation gate (kill weak findings before writing)
· HackerOne / Bugcrowd submission format · remediation-first write-ups

---

## 🧭 How I work

1. **Model the app before touching it** — crown jewels, trust boundaries, who the users are.
2. **Hunt from the lowest-privilege account.** Admin sessions hide the bugs that pay.
3. **One request = one hypothesis.** Speculation never becomes a finding.
4. **Kill weak findings fast.** "Could theoretically" is not a bug report.
5. **Write the fix, not just the bug.** A finding nobody can remediate is half a finding.

---

## ⚖️ Ethics

Everything here was tested against **my own lab instances and intentionally vulnerable
training applications**, or within a clearly stated scope (self-owned preview hosts, read-only,
no credential attacks, no destructive requests). No third-party asset was touched.
Every report names its scope. I don't test anything I don't own or have permission to test.

---

## 📫 Reach me

- **GitHub:** [@ktg17178-bit](https://github.com/ktg17178-bit)
- **Email / LinkedIn / HackerOne:** _to be added_

<p align="center"><i>Currently: building a repeatable checklist for agentic AI security testing — the gap most teams haven't staffed yet.</i></p>
