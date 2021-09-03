                                Welcome to the Ethical Hacking wiki! Use the sidebar for easy navigation --->

![Picture go here](https://www.simplilearn.com/ice9/free_resources_article_thumb/Career_benefits_of_learning_ethical_hacking.jpg)

# Week 1 - 9/3/2021
## Terminology 
Pen Testing terms:
* Pen testing
* PT
* Hacking
* Ethical Hacking
* Red Teaming

Black-box and White-Box testing
* Black-Box
  * Testers have no inside knowledge of the target system(s)
  * The goal is to simulate an external hacking/attack
* White-Box
  * Total transparency
  * Work in conjunction with sys admins
  * These have pro/cons but ideally use a hybrid of both

Vulnerability assessment:
* Identifies potential vulnerabilities
* Identify/fix vulnerabilities
Penetration Test:
* Identifies potential vulnerabilities and exploits them
* Proves the vulnerability

What could go wrong?
* Taking down a system/target list is off scope

Cyber-Attack method:
1. Recon - Find targets
  * Automated network scans
  * Browse directories
2. Probe - Find the vulnerabilities
  * Improper security settings
  * Missing system patches
  * Bad passwords
  * Social Engineering
  * Nessus Vulnerability Scanner
3. Exploit - Take advantage of the vulnerabilities

Phases of a Pen Test:
* Recon
* Scanning
* Exploit
* Post exploitation and maintaining access

## Recon
Goals of Recon:
* Network info
  * IP Addresses, Ranges
  * Domain info
* Systems
  * Server names/IPs
* Applications
  * What are they running
* Security Tools
  * Firewall
  * IPS
  * Endpoint Protection
* People
  * Admins, Engineers
  * Developers
  * Others?

Active Recon vs Passive Recon
* Active Recon:
  * Direct interaction with the target
  * Requires permission beyond public access

* Passive Recon:
  * Making use of information on the web
  * Target has no way of knowing about it
  * whois
  * Google Hacking 
    * https://www.exploit-db.com/google-hacking-database/
  * TheH/harvester
    * Command line tool to query multiple search engines
    * included in Kali
  * Netcraft
    * Website that provides tech reports on other websites
  * Metagoofil
    * Kali utility that does metadata analysis
  * nslookup or Dig
  * Dnsrecon (included in kali)

