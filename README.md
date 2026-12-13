# Phishing Analysis Lab (Self-Directed)

Hands-on email investigation lab covering header analysis, SPF/DKIM/DMARC alignment, URL and attachment triage, scoping, and incident reporting. I investigated four reported emails, including a business email compromise (BEC) case and a false positive, and wrote an analyst report for each one mapped to MITRE ATT&CK.

All samples are synthetic and harmless: domains use the reserved `.example` TLD and IP addresses are documentation ranges (RFC 5737), so nothing resolves or executes.

## Skills demonstrated
- Email header analysis (From, Reply-To, Return-Path, Received chain, X-Mailer)
- SPF, DKIM, and DMARC evaluation, including domain alignment
- Lookalike domain and display-name impersonation detection
- URL analysis (displayed link text vs. real destination)
- Attachment triage (double extensions, embedded URLs, SHA-256 hashing)
- Verdicts with confidence levels, including false positive handling
- Scoping and containment planning; KQL hunting queries for Microsoft Defender XDR / Sentinel
- IOC defanging and MITRE ATT&CK mapping

## Repository contents
| Path | Description |
|---|---|
| `samples/` | Four synthetic reported emails (.eml) |
| `reports/Phishing_Lab_Findings.md` | My investigation findings for all four cases |
| `hunting_queries.kql` | KQL queries to scope a phishing campaign: recipients, URL clicks, attachment hash, post-click sign-ins, inbox rules |
| `report_template.md` | Investigation report template |

## Method
1. Read the email as the user would; note pressure, urgency, secrecy, money, or credential requests
2. Check sender identity: display name, From, Reply-To, Return-Path
3. Evaluate SPF, DKIM, DMARC, and whether the passing domain aligns with the visible From domain
4. Trace the Received headers to the origin IP
5. Compare each link's displayed text with its real destination
6. Triage attachments: name, type, SHA-256, hidden content
7. Decide a verdict with a confidence level
8. Scope (other recipients, clicks, replies) and plan containment
9. Document findings with defanged IOCs

I analyzed each email manually by reading the raw headers and body.

## Findings summary
| Case | Verdict | Key indicators | MITRE ATT&CK |
|---|---|---|---|
| 1. Password expiry | Malicious, credential harvesting (high) | Lookalike domain (1 for l), SPF/DMARC fail, link text points to a different domain, PHPMailer bulk sender | T1566.002 |
| 2. Overdue invoice | Malicious (high) | SPF/DKIM pass for a relay domain that doesn't align with From, so DMARC fails; `.pdf.html` attachment with hidden URL; "banking details have changed" invoice fraud | T1566.001, T1036.007 |
| 3. Benefits reminder | Benign, false positive (high) | All authentication passes and aligns to the company domain; link matches internal HR domain; expected business process | N/A |
| 4. CEO request | Malicious, BEC (high) | Authentication passes for a free email domain; CEO display name on an external address; different Reply-To; gift card request with secrecy and urgency | T1684.001, T1566 |

Full details: [reports/Phishing_Lab_Findings.md](reports/Phishing_Lab_Findings.md)

## Key takeaways
- **Authentication proves the domain, not the intent.** Case 4 passed SPF, DKIM, and DMARC because a free email provider really sent it.
- **Alignment matters.** In Case 2, SPF and DKIM both passed, but for a relay domain that didn't match the From address, so DMARC failed.
- **Check where links really go.** The most important finding in Case 1 was a link whose displayed text didn't match its destination.
- **Closing false positives well matters too.** Thanking reporters keeps them reporting.
- **Defang every IOC** in reports and tickets so nothing becomes clickable.

## Notes
- The KQL queries require Microsoft Defender for Office 365 email data; the sign-in query can run against Entra ID sign-in logs in a Sentinel lab.

## Next steps
- Analyze real phishing samples inside an isolated VM
- Add punycode and newly registered domain checks to my triage process
- Write a detection rule for executive display-name impersonation from external senders
