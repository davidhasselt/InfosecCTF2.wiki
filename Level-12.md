http://ctf.infosecinstitute.com/ctf2/exercises/ex12.php

## Bruteforce

1.In the Burp Proxy tab, ensure "Intercept is off" and visit the login page of the application you are testing in your browser.

2.In the Proxy "Intercept" tab, ensure "Intercept is on".

3.In your browser enter some arbitrary data into to the login page and submit the request.

4.The captured request can be viewed in the Proxy "Intercept" tab.
Right click on the request to bring up the context menu.
Then click "Send to Intruder".
Note: You can also send requests to the Intruder via the context menu in any location where HTTP requests are shown, such as the sitemap or Proxy history.

***
![Bruteforce overview](https://github.com/davidhasselt/InfosecCTF2/blob/master/CTF2_Lvl12_00.PNG)
***

5.Go to the Intruder "Positions" tab.
Clear the pre-set payload positions by using the "Clear" button on the right of the request editor.
Add the "username" and "password" parameter values as positions by highlighting them and using the "Add" button.
Change the attack to "Cluster bomb" using the "Attack type" drop-down menu.

***
![Bruteforce overview](https://github.com/davidhasselt/InfosecCTF2/blob/master/CTF2_Lvl12_01.PNG)
***

6.Go to the "Payloads" tab.
In the "Payload sets" settings, ensure "Payload set" is "1" and "Payload type" is set to "Simple list".
In the "Payload options" settings enter some possible usernames. You can do this manually or use a custom or pre-set payload list.


***
![Bruteforce overview](https://github.com/davidhasselt/InfosecCTF2/blob/master/CTF2_Lvl12_02.PNG)
***

7.Next, in the "Payload Sets" options, change "Payload" set to "2".
In the "Payload options" settings enter some possible passwords. You can do this manually or use a custom or pre-set list.
Click the "Start attack" button.

***
![Bruteforce overview](https://github.com/davidhasselt/InfosecCTF2/blob/master/CTF2_Lvl12_04.PNG)
***

8.In the "Intruder attack" window you can sort the results using the column headers. In this example sort by "Length" and by "Status".

9.The table now provides us with some interesting results for further investigation. By viewing the response in the attack window we can see that request 93 is logged in as "admin".

***
![Bruteforce overview](https://github.com/davidhasselt/InfosecCTF2/blob/master/CTF2_Lvl12_05.PNG)
***

10.Try to log in with the credentials found by Burp
Final Credentials
> username:admin password:princess

***
![Successfull Login](https://github.com/davidhasselt/InfosecCTF2/blob/master/CTF2_Lvl12_06.PNG)
***
credits for this great How-to to Portswigger
https://support.portswigger.net/customer/portal/articles/1964020-using-burp-to-brute-force-a-login-page