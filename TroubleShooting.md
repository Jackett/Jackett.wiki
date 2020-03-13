Here is a list of common error messages that Jackett can generate when Indexers fail, and how to solve them.

# Index
[[401 Unauthorized, check your credentials.|https://github.com/Jackett/Jackett/wiki/TroubleShooting#401-unauthorized-check-your-credentials]]    
[[Clearance failed after 30 attempt(s).|https://github.com/Jackett/Jackett/wiki/TroubleShooting#clearance-failed-after-30-attempts]]    
[[Login failed: No form found on url.|https://github.com/Jackett/Jackett/wiki/TroubleShooting#login-failed-no-form-found-on-url]]    
[[Request to url failed (Error 522) - The tracker seems to be down.|https://github.com/Jackett/Jackett/wiki/TroubleShooting/#request-to-url-failed-error-522---the-tracker-seems-to-be-down]]   
[[Your cookie did not work: Your cookie did not work.|https://github.com/Jackett/Jackett/wiki/TroubleShooting#your-cookie-did-not-work-your-cookie-did-not-work]]   
***
## 401 Unauthorized, check your credentials.
Use your browser to logon to the Web site directly and check:
- that your account credentials a correct (proven if you were able to login to the site)
- that you have not been suspended
- that you have a good ratio.    

If you cannot find issues with your account at the Web site, then provide an enhanced log in the ticket you have raised so that the Jackett team can investigate.    
See  [[How to turn on Enhanced logging|https://github.com/Jackett/Jackett/wiki/TroubleShooting#how-to-turn-on-enhanced-logging]]

[[Return to Index|https://github.com/Jackett/Jackett/wiki/TroubleShooting#index]]
***
## Clearance failed after 30 attempt(s).
The Web site that the Indexer is trying to access is using Cloudflare as its server provider.     
It in turn is filtering for DDoS robots and has determined that your IP address falls within a block of IP addresses that have been blacklisted for having previously generated an attack.    
Hence Cloudflare issues the ReCaptcha challenge to prove you are human.     
Jackett cannot currently solve this challenge.

Until Cloudflare lift the blacklist, you will : 
- have to use your browser to access the site, or 
- use a proxy/vpn to get a different IP address that is not blacklisted or
- wait for the blacklist to be revoked

[[Return to Index|https://github.com/Jackett/Jackett/wiki/TroubleShooting#index]]
***
## Login failed: No form found on url.
This is usually caused by the Web Site preventing access to the torrent browser page.    
Access the site with your browser and check that:    
- your credentials are correct (proven if you were able to login to the site)
- that you have a good ratio
- that there are no outstanding alerts, notices or unread PM
- if you have changed your password recently, make sure to logout of the Site. Some sites do not save the password until logout.

If you cannot find issues with your account at the Web site, then provide an enhanced log in the ticket you have raised so that the Jackett team can investigate.    
See  [[How to turn on Enhanced logging|https://github.com/Jackett/Jackett/wiki/TroubleShooting#how-to-turn-on-enhanced-logging]]

[[Return to Index|https://github.com/Jackett/Jackett/wiki/TroubleShooting#index]]
***
## Request to url failed (Error 522) - The tracker seems to be down.
This is a genuine error at the Web site. They are having issues with their server and it is not responding to requests.     
There is nothing that Jackett can do about it. Try again later.    

[[Return to Index|https://github.com/Jackett/Jackett/wiki/TroubleShooting#index]]
***
## Your cookie did not work: Your cookie did not work.
Try following these instructions for getting the cookie, just to be sure you are fetching the correct string.
1. Login to the Web Site with your browser using the **Site Link** address you have chosen to use from the Jackett indexer config
2. Open the **DevTools** panel by pressing **F12**
3. Select the **Network** tab
4. Click on the **Doc** button
5. Refresh the page by pressing **F5**
6. Select the **Headers** tab
7. Find 'cookie:' in the **Request Headers** section
8. Select and Copy the whole cookie string (everything after the `cookie: `)
9. In the Jackett indexer config cookie box Delete anything already there
10. Paste your copied cookie string from (8)
11. click **OKAY**

Note: Be sure to use a Browser that is running on the same machine that is also running Jackett.    

[[Return to Index|https://github.com/Jackett/Jackett/wiki/TroubleShooting#index]]
***
## How to turn on Enhanced logging
     
1. scroll down to the bottom of the Jackett Dashboard and *tick* the *enhanced Logging* checkbox
2. scroll up a bit and *click* on the *apply server settings* button
3. repeat the test
4. find the *log.txt* file (linux `~/.config/Jackett/`, windows `%ProgramData%\Jackett`)
5. edit it with a plain text editor, redacting any personal details, usernames, passwords, passkeys, hashes etc.
6. save, then drag-drop the text file into the body of the ticket for us to take a look at.

Note: When you restart Jackett the enhanced-log switch will be turned off. This prevents performance hits during normal operations.     

[[Return to Index|https://github.com/Jackett/Jackett/wiki/TroubleShooting#index]]
***