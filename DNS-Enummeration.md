### Bash Port Scanning for use with Target Host files
[portscanner.sh](https://github.com/bigbulse/Ethical-Hacking/blob/main/portscanner.sh)
```bash
#!/bin/bash

hostfile=$1
hostfile=$2
echo "host,port"
for host in $(cat $hostfile); do
  for port in $(cat $portfile); do
    timeout .1 bash -c "echo >/dev/tcp/$host/$port" 2>/dev/null &&
      echo "$host,$port"
  done
done
```

### Bash Port Scanning with Inputs
[portscanner2.sh](https://github.com/bigbulse/Ethical-Hacking/blob/main/portscanner2.sh)
```bash
#!/bin/bash

network_prefix=$1
port=$2
echo "ip,port"
for ip in $(seq 1 254); do
  ADDRESS="$network_prefix.$ip"
  timeout .1 bash -c "echo >/dev/tcp/$ADDRESS/$port" 2>/dev/null &&
    echo "$ADDRESS,$port"
done
```

### Bash DNS Resolver
[dns-resolver.sh](https://github.com/bigbulse/Ethical-Hacking/blob/main/dns-resolver.sh)
```bash
#!/bin/bash

prefix=$1
server=$2
echo "dns resolution for $server"
for ip in $(seq 1 254); do
  address="$prefix.$ip"
  nslookup "$address" "$server" >/dev/null
  if [ $? == 0 ]; then
     nslookup "$address" "$server"
  fi
done
```

### PowerShell DNS Resolver
```ps1
$network=$args[0]
$dnsserver=$args[1]
for (($i = 1); ($i -lt 256); ($i++)){
         $address=$network+"."+$i
         Resolve-DnsName -DnsOnly $address -Server $dnsserver -ErrorAction Ignore
}
```

### Using grep to grab Hostname and IP from a txt 
```bash
cat zt.txt | grep -E "([0-9]{1,3}[\.]){3}[0-9]{1,3}" | awk {'print $1","$5'} | grep -v ";"   
```