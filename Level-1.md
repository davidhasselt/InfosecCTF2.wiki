http://ctf.infosecinstitute.com/ctf2/exercises/ex1.php
## Cross-site scripting (XSS)

Precondition: Tested with Chrome (66) and Chromium Browser (64)

1. Web page with String field, URL field, and Button
Only String, string://anything is allowed 
Example Test website, test://123456abcd 

2. Client-side validation of field entries can be deactivated by adding 
`<form ..... novalidate="">` in the HTML form. To do so you have to open the Developer Console by pressing F12.
Remove max size and pattern variable for one of the two input fields, which every you would like to use for the XSS-Attack.
***
![HTML novalidate](https://github.com/davidhasselt/InfosecCTF2/blob/master/CTF2_Lvl1_0.PNG)

***

3. Now everything can be entered, but the function in .js removes the characters that would lead to an XSS-Attack. To get around this security measurement you will have to edit the ex1.js file.
`var siteURL = $(".ex1 input[type='url']").val().trim().replace(/</g, "&lt;").replace(/>/g, "&gt;");`
Remove .replace() from variable you want to use, for example: 
`var siteURL = $(".ex1 input[type='url']").val().trim();`

***

![Java Script .remove()](https://github.com/davidhasselt/InfosecCTF2/blob/master/CTF2_Lvl1_1.PNG)

***

### XSS Code:
`<IMG SRC=/ onerror="alert(String.fromCharCode(69,120,49))"></img>`
The decimal numbers are the letters E, x, and number 1.

***

![Error message on website](https://github.com/davidhasselt/InfosecCTF2/blob/master/CTF2_Lvl1_2.PNG)

***
