### Bash script
```bash
#!/bin/bash 
for ip in $(seq 2 50); do 
    ADDRESS="10.0.5.$ip"
    ping -c 1 "$ADDRESS" ; RESULT=$?
    if [ $RESULT == 0 ]; then
      echo "$ADDRESS" >> sweep.txt
    fi
done
```
### fping
```bash
fping -a -q -g 10.0.5.1 10.0.5.254 > sweep.txt
```

### nmap
```bash
sudo nmap -sn 10.0.5.2-50 -oG - | awk '/Up$/{print $2}' > sweep.txt
```