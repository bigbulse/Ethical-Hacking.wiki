### NMAP Flags
* p 
  * Port
* sV
  * Service/Version detection 
* A
  * OS Detection, version detection, Traceroute, and Script Scanning 
### Examples
Scanning for a specific port
```bash
sudo nmap 10.0.x.x -p x
```
Scanning for multiple specific ports
```bash
sudo nmap 10.0.x.x -p x,y,z
```

Scanning for a port range
```bash
sudo nmap 10.0.x.x -p x-y
```

Scanning for Version
```bash
sudo nmap 10.0.x.x -p x -sV
```

Derive more information in the scan
```bash
sudo nmap 10.0.x.x -p x -A
```

Scanning for OS Detection, Version Detection, Script Scanning and traceroute
```bash
sudo nmap 10.0.x.x -p x -A -sV
```

