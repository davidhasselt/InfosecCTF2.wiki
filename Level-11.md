http://ctf.infosecinstitute.com/ctf2/exercises/ex11.php

## Blacklisted

1. Open Burpe Suite from you Kali Distro
2. Open Firefox and set the Proxy Server to localhost 127.0.0.1 port 8080 to route all the traffic to Burp Suite
3. Activate Interception in Burp Suite Proxy->Intercept click "Intercept off"-button
4. Navigate to the CTF website, there will be the HTTP GET request displayed in the Burp suite, at the bottom you will have a line like following:
>Cookie: welcome=no; PHPSESSID=ji53sbj6upffjovve68aqmjbt4

Simply change up the value of the parameter welcome form no to a yes and forward the changed GET request

>Cookie: welcome=yes; PHPSESSID=ji53sbj6upffjovve68aqmjbt4

***

![welcome=yes](https://github.com/davidhasselt/InfosecCTF2/blob/master/CTF2_Lvl11_1.png)

***
5. the Website blacklisted us again...

***

![cookies](https://github.com/davidhasselt/InfosecCTF2/blob/master/CTF2_Lvl11_2.png)

***
6. The next request is a HTTP POST request to the score.php 
> POST /ctf2/data/scores.php HTTP/1.1
> action=add&level=11
Which redirects us to the next level