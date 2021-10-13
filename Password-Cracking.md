## Notes on /etc/shadow
* You can dump entries on shadow with: `cat /etc/shadow | tail -n #`
  * The # specifies how many entries you want
  * Put this into a file named `3shadowuser` where 3 is the # of shadows
* If the hash starts with `$6$` then the hashing algorithm is SHA-512
* The Salt will be the first string of characters after `$6$` until the next `$`
* The salt+hash ends at the `:` at the end of the string

## Python reverse engineer /etc/shadow
`python -c 'import crypt; print crypt.crypt("password", "$6$salt")'
`

## Hashcat 
* If you have a /etc/shadow file

`hashcat -m 1800 -a 0 -o cracked.txt 3usershadow.txt /usr/share/worldlists/rockyou.txt`

* -m stands for method 

## John the Ripper
* Example use of John to crack a shadow file

`john 3usershadow.txt`

You can specify a word list with `--wordlist=word_list.lst`

Note: John can take a considerable amount of time before it cracks the password. If it taking more than 30 minutes then consider making a password list. If time is not a concern, then have it. Sometimes it just takes a long time.

