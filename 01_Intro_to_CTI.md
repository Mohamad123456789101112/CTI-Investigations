# 🛡️ Cyber Threat Intelligence (CTI) Investigation & Core Briefing
**Analyst:** Mohamed Salah Kamal
**Platform / Room:** TryHackMe - Intro to Cyber Threat Intelligence  
**Date:** December 5, 2026  

## 1. Executive Summary
Completed foundational analysis on Cyber Threat Intelligence (CTI) methodologies, intelligence classifications, lifecycle stages, and industry frameworks. Successfully investigated a simulated phishing and malware incident using the Diamond Model to identify the adversary, victim, infrastructure, and malicious payload.

## 2. Core CTI Classifications & Lifecycle
* **Classifications:** Strategic, Technical (IOCs), Tactical (TTPs), and Operational Intelligence.
* **CTI Lifecycle:** Direction -> Collection -> Processing -> Analysis -> Dissemination -> Feedback.
* **Sharing Standards:** TAXII (Collection and Channel models) & STIX.

## 3. Incident Analysis (Diamond Model Application)
Analyzed system alerts to reconstruct an attack timeline:
* **Victim:** `John Doe`
* **Adversary:** `vipivillain@badbank[.]com`
* **Infrastructure (C2 IP):** `91.185.23[.]222`
* **Capability (Malware):** `flbpfuh.exe` (Modified Windows Registry and initiated outbound C2 traffic).

## 4. Defense Recommendations
1. Block outbound traffic to C2 IP `91.185.23[.]222` at the perimeter firewall.
2. Quarantine and block sender domain `badbank[.]com` on the email gateway.
3. Remediate modified registry keys and isolate `John Doe`'s workstation for full malware cleanup.
