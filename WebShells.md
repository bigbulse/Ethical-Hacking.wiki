### What are they?
Webshells are what allow you to execute commands against a webserver remotely

### How do they work? 
You upload them to where the webserver is hosted, then navigate to them like you would a web directory and execute commands. They're essentially just a backdoor. 

### How do you use them?
This depends on the type.

For webshells that have a gui like the this one by [White Winter Wolf](https://github.com/WhiteWinterWolf/wwwolf-php-webshell/blob/master/webshell.php) you would just navigate  to a webpage, Then its as simple as typing in  a command and hitting execute

For more basic webshells like simple-backdoor.php you have two options:

**Browser**

`url/simple-backdoor.php?cmd=command_goes_here`

**Curl**

`curl url/simple-backdoor.php?cmd=command_goes_here`

For Curl, sometimes you need to use an encoder to get it to work right
