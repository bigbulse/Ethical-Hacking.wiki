## SSH Single Port Forwarding
### Start the connection
* Forward a port from one remote system to another
```
ssh -N -L 127.0.0.1:8888:10.0.x.x:22 user@10.0.5.x.y
```
* Notw: after entering the password the terminal will be blank. This is successful, not a failure.
### Establish the Tunnel
```
ssh user@127.0.0.1 -p 8888
```

## SOCKS5 proxy configuration
* Configure aws server
* Install FoxyProxy on the home machine
  * add a new connection 
  * Proxy Type: SOCKS5
  * Proxy IP: 127.0.0.1
  * Port: 12345
* Open a tab for `api.ipify.org` and start the FoxyProxy session
* Start the SSH -D session to remote into the server
```kali
ssh -D 12345 -i aws/KEY.pem ubutnu@publicip.amazonaws.com
```
* api.ipify.org IP should match the displayed address matches of the aws host
