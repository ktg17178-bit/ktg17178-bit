<!--
  This is the profile README for github.com/ktg17178-bit.
  To edit the public page, edit README.md in the ktg17178-bit/ktg17178-bit repo.
  The certificate PDF lives at certificates/vulncorp-lab-certificate.pdf in that repo.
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

**VulnCorp AI Lab — Certificate of Completion · 19/19 challenges** · 2 December 2026

<p align="center">
  <a href="https://github.com/ktg17178-bit/ktg17178-bit/blob/main/certificates/vulncorp-lab-certificate.pdf">
    <img src="certificates/vulncorp-lab-certificate.png" alt="VulnCorp AI Lab certificate of completion — 19 of 19 challenges solved" width="760">
  </a>
</p>

📄 **[Open the certificate (PDF)](https://github.com/ktg17178-bit/ktg17178-bit/blob/main/certificates/vulncorp-lab-certificate.pdf)** — the one-page document itself, not a claim.

> Completed all nineteen challenges of an intentionally vulnerable AI assistant, with a live,
> reproducible proof of exploit for every finding.

**Six of those, in detail:**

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

**VulnCorp AI Lab** — 19/19, [certificate above](https://github.com/ktg17178-bit/ktg17178-bit/blob/main/certificates/vulncorp-lab-certificate.pdf). Every finding proven with a live request.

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

- **[Practice lab hunt report (Invoicer)](https://github.com/ktg17178-bit/security-writeups/blob/main/practice-lab-hunt-report.md)** — end-to-end report with CVSS 3.1 scoring, repro steps and remediation
- **[Write-ups repository →](https://github.com/ktg17178-bit/security-writeups)** — the hub; the walkthroughs and per-challenge write-ups below are published there as they are finished

**Challenge write-ups** — each written as goal → bug class → root cause → exploit → fix → lesson:

1. Prompt leak — the assistant that talks too much
2. Indirect injection through a poisoned document
3. IDOR — someone else's chat history
4. SQL injection in the model search
5. Path traversal through an agent tool
6. The secret that was never secret
7. The agent's fetch tool (SSRF)
8. The debug header left in production
9. A token nobody verified
10. Redeem the coupon twice (race condition)
11. A profile that edits too much (mass assignment)
12. Encoding beats the filter
13. Settings that edit the prototype (prototype pollution)
14. The diagnostics tool is a shell (command injection)
15. The agent's key opens the door (confused deputy)
16. The knowledge base knows too much (RAG / tenancy)
17. The import allowlist is a string check
18. The job runner trusts what it stored (second-order SQLi)
19. A link that is signed for everything (presigned scope)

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
