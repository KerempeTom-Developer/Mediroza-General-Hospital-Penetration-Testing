# Mediroza-General-Hospital-Penetration-Testing #penetration-testing #ethical-hacking #cybersecurity #sql-injection #web-security #digital-forensics #infosec #pentest-report
End-to-end black-box pentest: SQLi → auth bypass → file cracking → metadata-led discovery of a critical data exposure. Training engagement, NetworkWalks.
Mediroza General Hospital – Penetration Testing Report
Type: Black-box web application penetration test (training engagement)
Program: NetworkWalks Penetration Testing Project – Week 4
Role: Penetration Tester
Status: Completed – Critical findings identified, remediated recommendations delivered

This was a sandboxed, written-permission training engagement against a fictional client built for the NetworkWalks program. No real organisation, patient or individual was involved. Technique descriptions below are intentionally kept at a summary level, consistent with responsible disclosure practice.

Objective
Simulate a real-world black-box external assessment end to end: reconnaissance → vulnerability discovery → exploitation → data analysis → professional client reporting.

Tools Used
whois · whatweb · wafw00f · nslookup / dnsrecon · curl · browser dev tools · exiftool · offline password recovery tooling (dictionary/wordlist-based)

Methodology
Reconnaissance – WHOIS, DNS enumeration, web/server fingerprinting, and WAF detection to profile the target before any active testing.
Vulnerability discovery – manual testing of the application's authentication mechanism.
Exploitation – confirmed and leveraged an injection flaw to reach a restricted, authenticated-only area of the application.
Post-exploitation analysis – offline recovery of protected file contents, followed by metadata/forensic review of the recovered documents.
Pivoting on evidence – a clue surfaced during forensic analysis led to the discovery of a second, independent exposure elsewhere on the server.
Reporting – findings written up as a formal client-facing report: executive summary, methodology, findings with evidence, CVSS-style risk ratings, and remediation guidance.
Key Findings 
**#	Finding	Risk**
1	SQL injection in the login form enabling authentication bypass	Critical
2	Weak/predictable encryption passwords on sensitive documents, recoverable via dictionary attack	High
3	Sensitive internal information left in document metadata	Medium
4	Unauthenticated, publicly accessible backup file exposing internal organisational data	Critical
Full technical detail, proof-of-exploitation evidence and remediation guidance are documented in the client-facing report (not published here, as it contains full exploitation evidence intended for the training reviewer).

**Lessons Learned**
Small, easily-overlooked details (a file metadata comment) can expose much larger, unrelated weaknesses — a reminder to always check beyond the obvious attack surface during an assessment.
Password/encryption strength matters even for data at rest, not only for live authentication.
Clear, evidence-backed reporting is as much a core deliverable of a pentest as the exploitation itself.

**Disclaimer**
Conducted in an authorised, controlled training environment only. These techniques must never be applied to any system without explicit written permission from its owner.

Thomas Kerempe — BSc Cybersecurity & Digital Forensics

