# Incident Report: World Cup 2026 Prize Phishing

**Sample:** sample-100.eml (rf-peixoto/phishing_pot)
**Email date:** 6 July 2026, 07:27 UTC
**Verdict:** Phishing
**Severity:** Medium (malicious link; no evidence available of clicks)

## Summary
An email in Portuguese, using the Visa name, offered a chance
at a R$100,000 prize and asked the reader to click a button.

## Evidence
- Display name "Visa", sender nao-responder-Visa701035750@promocoes701035750
- Reply-To differs from sender: suporte@notificacoes
- SPF: none, DKIM: none, DMARC: none
- Sender IP: 95.179.194.86 (server introduced itself as 127.0.0.1)
- Leftover template comment in the email body

## Indicators of Compromise
- URL: hxxps://cop4asojateosom0-1094100152898[.]us-central1[.]run[.]app/
- IP: 95[.]179[.]194[.]86

## Reputation Checks (December 2026)
- VirusTotal: 0/93, page returned 404
- AbuseIPDB: 0%, no reports, hosting provider (The Constant Company)
- Clean results do not overrule the evidence above

## Recommended Actions
1. Block the URL and sender
2. Search mailboxes for the same subject, sender and URL, and remove copies
3. Check proxy/DNS logs for users who visited the link
4. If anyone entered details, reset passwords and contact the card issuer
5. Escalate to L2 if any click or data entry is found

## Screenshots

### VirusTotal
![VirusTotal result](virustotal.png)

### AbuseIPDB
![AbuseIPDB result](abuseipdb.png)
