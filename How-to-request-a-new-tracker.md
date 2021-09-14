If you want to request a new tracker, here is the steps to follow :
##### 1. Create an issue
Please create a new issue [here](https://github.com/Jackett/Jackett/issues/new?template=indexer-request.yml) and prefix it with **[REQ]**    
for example: [REQ] ThePirateBay 

##### 2. Address to site
In the body of the ticket provide the full address to the site, eg `https://thepiratebay.org`

##### 3. Specify site type
identify if the site is:     
- _public_ : downloads are available without a registered account     
- _semi-private_ : search is available without registration but downloading requires a registered account     
- _private_ : a registered account is required to access site.     

##### 4. Invite an user
If subscriptions are closed on your tracker, we will need an invite to be able to work.    
So please, get an invite and be ready to invite the staff member who will implement it.     

##### Additional notes
- The site must provide .torrent or magnet or both. Sites that only provide direct downloads, or redirection links to file storage sites are not suitable for use with Jackett.
- If the site has one title for each torrent/magnet then we can code an indexer using the Cardigann processor.
- If the site has multiple torrents/magnets under one title, then the indexer will need to be coded in C#
