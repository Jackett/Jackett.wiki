Here is a list of common error messages that Jackett can generate when Indexers fail, and how to solve them.

# Index
[[401 Unauthorized, check your credentials|https://github.com/Jackett/Jackett/wiki/TroubleShooting#401-unauthorized-check-your-credentials]]    
[[Exception (indexer-name): Clearance failed after 30 attempt(s).|https://github.com/Jackett/Jackett/wiki/TroubleShooting#exception-indexer-name-clearance-failed-after-30-attempts]]    
[[Exception (indexer-name): Login failed: No form found on url.|https://github.com/Jackett/Jackett/wiki/TroubleShooting#exception-indexer-name-login-failed-no-form-found-on-url]]    
[[Exception (indexer-name): Request to url failed (Error 522) - The tracker seems to be down.|https://github.com/Jackett/Jackett/wiki/TroubleShooting/#exception-indexer-name-request-to-url-failed-error-522---the-tracker-seems-to-be-down]]     
***
## 401 Unauthorized, check your credentials
Use your browser to logon to the Web site directly and check that your account credentials a correct, and that you have not been suspended and that you have a good ratio.    

If you cannot find issues with your account at the Web site, then provide an enhanced log in the ticket you have raised to that the Jackett team can investigate.    
See  [[How to turn on Enhanced logging|https://github.com/Jackett/Jackett/wiki/TroubleShooting#how-to-turn-on-enhanced-logging]]

[[Return to Index|https://github.com/Jackett/Jackett/wiki/TroubleShooting#index]]
***
## Exception (indexer-name): Clearance failed after 30 attempt(s).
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
## Exception (indexer-name): Login failed: No form found on url.
This is usually caused by the Web Site preventing access to the torrent browser page.    
Access the site with your browser and check that:    
- your credentials are correct (proven if you were able to login to the site)
- that you have a good ratio
- that there are no outstanding alerts, notices or unread PM
- if you have changed your password recently, make sure to logout of the Site. Some sites do not save the password until logout.
If you cannot find issues with your account at the Web site, then provide an enhanced log in the ticket you have raised to that the Jackett team can investigate.    
See  [[How to turn on Enhanced logging|https://github.com/Jackett/Jackett/wiki/TroubleShooting#how-to-turn-on-enhanced-logging]]

[[Return to Index|https://github.com/Jackett/Jackett/wiki/TroubleShooting#index]]
***
## Exception (indexer-name): Request to url failed (Error 522) - The tracker seems to be down.
This is a genuine error at the Web site. They are having issues with their server and it is not responding to requests.     
There is nothing that Jackett can do about it. Try again later.    

[[Return to Index|https://github.com/Jackett/Jackett/wiki/TroubleShooting#index]]
***
## How to turn on Enhanced logging
     
1. scroll down to the bottom of the Jackett Dashboard and *tick* the *enhanced Logging* checkbox
2. scroll up a bit and *click* on the *apply server settings* button
3. repeat the test
4. find the *log.txt* file (linux `~/.config/Jackett/`, windows `%ProgramData%\Jackett`)
5. edit it with a plain text editor, redacting any personal details, usernames, passwords, passkeys, hashes etc.
6. save, then drag-drop the text file into the body of the ticket for us to take a look at.

(Note: When you restart Jackett the enhanced-log switch will be turned off. This prevents performance hits during normal operations).     

[[Return to Index|https://github.com/Jackett/Jackett/wiki/TroubleShooting#index]]
***