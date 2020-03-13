Here is a list of common error messages that Jackett can generate when Indexers fail, and how to solve them.

# Index
[[Exception (indexer-name): Clearance failed after 30 attempt(s).|https://github.com/Jackett/Jackett/wiki/Common-Jackett-error-messages,-what-they-mean,-and-how-to-solve-them#exception-indexer-name-clearance-failed-after-30-attempts]]    
***
## Exception (indexer-name): Clearance failed after 30 attempt(s).
The Web site that the Indexer is try to access is using Cloudflare as its server provider.
It in turn is filtering for DDoS robots and has determined that your IP address falls within a block of IP addresses that have been blacklisted for having previously generated an attack.
Hence Cloudflare issues the ReCaptcha challenge to prove you are human.
Jackett cannot currently solve this challenge.

Until Cloudflare lift the blacklist, you will : 
- have to use your browser to access the site, or 
- use a proxy/vpn to get a different IP address that is not blacklisted or
- wait for the blacklist to be revoked

[[Return to Index|https://github.com/Jackett/Jackett/wiki/Common-Jackett-error-messages,-what-they-mean,-and-how-to-solve-them#index]]
***