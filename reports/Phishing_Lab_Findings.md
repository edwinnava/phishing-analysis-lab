# Phishing Analysis Lab: Findings

## First Sample: Password Expiry
**Verdict:** Malicious, credential harvesting (high confidence). MITRE T1566.002  
**Sender:** "IT Service Desk" \<it-support@kestre1semi[.]example\>, a lookalike domain (1 for l). Reply-To helpdesk.verify@mailbox-secure[.]example; Return-Path bounce-7731@mailer.bulk-notify[.]example  
**Auth:** SPF fail (203.0.113.45), DKIM none, DMARC fail for kestre1semi[.]example  
**Link:** shows portal.kestrelsemi[.]example, real link is hxxp://kestrelsemi-portal[.]login-verify[.]example/auth/sso with the user's email filled in  
**Other:** PHPMailer bulk sender; 24-hour urgency and threat to suspend the account  
**Scope:** other recipients and clicks  
**Actions:** purge from mailboxes; block the 3 domains and the URL; for anyone who clicked, reset password, revoke sessions, review MFA and inbox rules  

## Second Sample: Overdue Invoice
**Verdict:** Malicious (high confidence). Double file extension T1036.007, Spearphishing attachment T1566.001  
**Sender:** "Lumen Packaging Accounts" \<accounts@lumenpackaging[.]example\>; Return-Path: ap-notices@bulkmail-relay[.]example  
**Auth:** spf=pass (sender IP 192.0.2.77), dkim=pass header.d=bulkmail-relay[.]example, dmarc=fail header.from=lumenpackaging[.]example  
**DMARC:** SPF and DKIM passed for bulkmail-relay[.]example, which doesn't match the From domain lumenpackaging[.]example, so DMARC failed.  
**Attachment:** Invoice_88231.pdf.html | SHA-256 5dd2b7eb9c8c2aa2c652ae3194768b0c117ad1be0dc56955acfdc870d2fb6787  
**Link:** Hidden link within the attachment: hxxps://docs-view[.]lumen-packaging-billing[.]example/viewer?id=88231  
**Other:** The attachment is an invoice with both pdf and html extensions. "Banking details have changed": they want AP to send money to the attacker's bank account. "Final Notice" plus 30 days past due adds urgency and pressure.  
**Scope:** Search mailboxes for the same sender, subject, and attachment hash. Check whether anyone in ap-team opened the attachment or changed payment details.  
**Actions:** Remove from mailboxes; block the hidden URL domain and the attachment hash; for anyone who clicked, verify what actions were taken and review payments and MFA. Confirm any banking change by calling the vendor at the phone number on file, and flag the vendor domain for review rather than blocking it outright.  

## Third Sample: Benefits Reminder
**Verdict:** Benign (false positive), high confidence  
**Sender:** "Kestrel People Team" \<people@kestrelsemi[.]example\>; Reply-To matches From; Return-Path bounces+48120@em.kestrelsemi[.]example (company's own email subdomain)  
**Auth:** SPF pass (198.51.100.200), DKIM pass for kestrelsemi[.]example, DMARC pass for kestrelsemi[.]example. All three match the From domain.  
**Attachment:** None  
**Link:** Text and real link match: hxxps://hr[.]kestrelsemi[.]example/benefits/enroll (internal HR domain)  
**Other:** No urgency or threats beyond a normal enrollment deadline; expected yearly HR process  
**Scope:** No further scoping needed  
**Actions:** Confirm with HR that they sent the reminder; close the ticket with a note; thank the reporter so they keep reporting suspicious emails  

## Fourth Sample: CEO Request
**Verdict:** Malicious (High-Confidence) Social Engineering: Impersonation T1684.001, BEC (Phishing T1566)  
**Sender:** "Dana Whitfield (CEO)" \<ceo.office.kestrel@freemail[.]example\>; Reply-To: dana.whitfield.private@freemail[.]example; Return: \<ceo.office.kestrel@freemail[.]example\>  
**Auth:** spf=pass (sender IP is 192.0.2.140), dkim=pass header.d=freemail[.]example, dmarc=pass action=none header.from=freemail[.]example  
Here, even though authentication passes, they are passing because the headers match on the freemail[.]example. This isn't a domain from inside the company.  
**Attachment:** None  
**Link:** None  
**Other:** 'Send me photos of the codes by 11 am' Sense of urgency with a timeline. The sender is pretending to be the CEO, as some sort of intimidation, authority pressure.  
**Scope:** Search if the same message with the same subject line and sender was received in other mailboxes.  
**Actions:** Tell the recipient not to buy or send anything and to verify with the CEO by phone or Teams. Purge email from mailbox; verify whether anyone replied with purchased codes.  
