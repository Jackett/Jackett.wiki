Here is a list of common error messages that Jackett can generate when Indexers fail, and how to solve them.

# Index
[[401 Unauthorized, check your credentials|https://github.com/Jackett/Jackett/wiki/TroubleShooting#401-unauthorized-check-your-credentials]]    
[[Exception (indexer-name): Clearance failed after 30 attempt(s).|https://github.com/Jackett/Jackett/wiki/TroubleShooting#exception-indexer-name-clearance-failed-after-30-attempts]]    
[[Exception (indexer-name): Request to url failed (Error 522) - The tracker seems to be down.|https://github.com/Jackett/Jackett/wiki/TroubleShooting/#exception-indexer-name-request-to-url-failed-error-522---the-tracker-seems-to-be-down]]     
***
## 401 Unauthorized, check your credentials
Use your browser to logon to the Web site directly and check that your account credentials a correct, and that you have not been suspended and that you have a good ratio.    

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
## Exception (indexer-name): Request to url failed (Error 522) - The tracker seems to be down.
This is a genuine error at the Web site. They are having issues with their server and it is not responding to requests.     
There is nothing that Jackett can do about it. Try again later.    

[[Return to Index|https://github.com/Jackett/Jackett/wiki/TroubleShooting#index]]
***