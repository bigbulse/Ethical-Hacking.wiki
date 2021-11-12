### Effective User
File link [here](https://github.com/bigbulse/Ethical-Hacking/blob/main/effective_user.c)
```c
#include <stdlib.h>
#include <pwd.h>
#include <stdio.h>
#include <unistd.h>

/*
SEC335 Illustrate SUID Programs
* based on: https://stackoverflow.com/questions/8953424/how-to-get-the-username-in-c-c-in-linux
* Make sure run the following
* sudo chown root:root nameofprogram
* sudo chmod u+s nameofprogram
*/

int main(int argc, char *argv[])
{
  struct passwd *pw;
  uid_t uid;
 
  uid = geteuid ();
  pw = getpwuid (uid);
  if (pw)
    {
      puts (pw->pw_name);
      exit (EXIT_SUCCESS);
    }
  else
  {
     puts ("Error");
     exit (EXIT_FAILURE);
  }
}
```
Example uses:
* `gcc effective_user.c -o effective_user`
  * `./effective_user` this prints current user
  * `sudo ./effective_user` this prints root
  * `ls -l effective_user` prints the perms

### Search for suid programs across kali system
* `find / -perm -u=s -type f 2>/dev/null`

### Search for world writable file
* `find / -em -o=w -type f 2>/dev/null`