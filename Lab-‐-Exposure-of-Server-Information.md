
***
Lab: Exposure of Server Information
In this lab, we learned about the importance of not exposing Server Information, as this info can be used to learn about vulnerabilities with the server leading to potential exploits/hacking.

***
### Helpful Steps / Info:
## Config:
* Start XAMPP, Apache, MySQL
* Start BURP Browser
* Login to DVWA Server and check the response to find Apache version and PHP version. 
* Understand why exposure of information is important
## Disable Information Exposure:
* Navigate to php.ini and disable PHP exposure info
* Navigate to httpd-default.conf in order to disable ServerToken and Server Signature
* Once disabled the server information will no longer be displayed in the response packets
* Test by logging in and checking the response packet
## Progress:
Overall the lab went decently smoothly, for a bit of time I had trouble with Apache server being stuck on loading, this was due to intercept being enabled still. After this, everything worked properly. 