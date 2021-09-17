
### Using grep to grab Hostname and IP from a txt 
```bash
cat zt.txt | grep -E "([0-9]{1,3}[\.]){3}[0-9]{1,3}" | awk {'print $1","$5'} | grep -v ";"   
```