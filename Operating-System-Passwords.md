## MultiPlug Edge Computing Platform Access

* Your Multiplug username and password will be that you set when you first powered up the Adaptor.

## Operating System 'Root' Access

If you require Operating System level access, for example for **SSH**, the default values are below:

* Username: pi

* Password: Characters 13 to 21 (9 Characters) as lowercase of your Serial Number printed on the side of the Adaptor's case.

XXXXXXXX-XXXX-**1234-4567-8**XXXXXXXXXXX

## FAQ: I have forgotten the MultiPlug Superuser Username or Password
1. SSH into the Adaptor, using a client eg [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/)
2. Then `sudo nano /etc/multiplug/MultiPlug.Authentication.json`
3. You can then set the Username and/or Password within this file to blank `""`
4. Next time you go to the browser login you will see the Setup page again to set a new Username and/or Password.