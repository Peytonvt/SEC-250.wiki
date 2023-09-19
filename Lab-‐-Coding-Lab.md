
***
Lab: Coding Lab
The purpose of this lab was to explore using XAMPP and creating web pages that had scripts imbedded in them. The scripts could perform redirects or make a pop-up message appear.

***
### Helpful Steps / Info:
## Config:
* Create a html containg a basic format that asks user for favorite color
* Create PHP file to store input / response
* Form Runs
## Modifying:
* Add script `<script>alert("My First JavaScript");</script>`
* Script runs at first however we can block it by blacklisting that input
* `if(strpos($favoritecolor, '<script>') !== false)`
* Now it no longer works
* Redirect using `<script> window.location.href ="https://champlain.edu"; </script>`
* Pop-ups still work `<img src=0 onerror=alert('Youarehacked')>`

## Progress / Errors:
Overall the lab went very smoothly, everything worked as intended. Looking forwards to the next lab