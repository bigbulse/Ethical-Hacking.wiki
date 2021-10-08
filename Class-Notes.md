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

# Week 2 - 9/10/21
## Terminology 
* Ping Sweep
  * Scanning method using ICMP to look for live hosts across an entire network
  * Simple and *can* be effective on the first pass
  * Noisy and obvious
  * Blocked by many network security devices
  * Not all windows os respond 
* TCP/UDP Scanning 
  * Attempt to connect to TCP/UDP to see if they respond
  * More reliable/less noisy'
  * Slow
  * Ex: NMAP

![options](https://github.com/bigbulse/Ethical-Hacking/blob/main/nmap%20options.PNG)

* NMAP Default Scan
  * NMAP Discovery
    * an ICMP echo request
    * a TCP SYN packet to port 443
    * a TCP ACK packet to port 80 
    * and ICMP timestamp request
  * Preforms a 1000 port scan
  * -sS Syn Scan
    * default nmap scan option
  * -T3 Normal Timing
  * Standard output 
  * Simple port mapping to a list of services
## Reflections on Host Discovery
* bash is the most complex way to go but it has the benefit of more flexibility

* fping is clean and easy to use

* nmap provides a lot of information, however, it's usage is more restrictive 

## Lab Reflection
* nmap has a lot of flags for narrowing searches
* some of these flags overlap to reduce command line length

  
