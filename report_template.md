# Phishing Investigation Report

**Ticket / Case #:**   **Analyst:** Edwin Nava   **Date:**
**Reported by:**   **Report time:**   **Sample file:**

## 1. Summary (2 to 3 sentences)
What it is, who it targeted, verdict, and what was done.

## 2. Verdict
Malicious / Suspicious / Benign (false positive)   **Confidence:** High / Medium / Low

## 3. Evidence
| Check | Finding | Why it matters |
|---|---|---|
| From / display name | | |
| Reply-To / Return-Path | | |
| SPF / DKIM / DMARC | | |
| Relay IPs | | |
| URLs (defanged) | | |
| Attachments (name, type, SHA-256) | | |
| Content / social engineering | | |

## 4. MITRE ATT&CK
- e.g. T1566.002 Phishing: Spearphishing Link

## 5. Scope
Other recipients, clicks, replies, sign-ins after click (queries used and results).

## 6. Containment and remediation
- Purge / soft-delete from all mailboxes
- Block sender, domain, URL, hash (as applicable)
- If clicked or credentials entered: reset password, revoke sessions, review MFA methods and inbox rules
- Notify reporter; awareness note if a campaign

## 7. Indicators of compromise (defanged)

## 8. Lessons learned / detection idea
