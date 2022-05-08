If you want to request a new Indexer for a web site just use the indexer-request issue template [here](https://github.com/Jackett/Jackett/issues/new?template=indexer-request.yml) and fill in the requested details on the form.

Notes:      
- If the site is private and subscriptions are closed, we will need an invite to be able to work.
So please, get an invite and be ready to invite the staff member who will implement it.
- If the Private site has open registration then include this info in the ticket.
- The site must provide either .torrent and/or magnet.

#### What makes a Site suitable (or not suitable) for Indexing:
- Sites that only provide direct downloads to browser, or direct play/view, or redirection links to file storage sites or paywall services, are not suitable for use with a Jackett indexer.
- If the site has one title for each torrent/magnet on the search results page, then we can usually code an indexer in yaml using the Cardigann processor.
- If the site has multiple torrents/magnets under one title on the search results page, then the indexer can usually be coded in C#.
- However, if the search page only holds a list of titles (or posters), and the multiple torrent/magnets are on a corresponding details page, then these sites are not suitable for indexing. This is because to complete the torrent search results, Jackett would need to potentially make up to 100 additional http GET requests to the site, one for every title in the search results page, and no site is going to want that kind of bulk traffic, a quick way to get your IP banned for bot activity if also teamed with automation software like Sonarr or Radarr.
- If the site uses an API that returns JSON or XML then in most cases we can write the indexer in yaml.
- If the site supports an API then this is preferred over the other method, HTML scraping.
- If an API is not available, then as long as the results page is all HTML then yaml can be used.
- However, if the search page comprises results that are dynamically generated via calls to JavaScript functions, then C# will be needed. 
- And if the JSON/XML API returns very complex results that cannot be process with yaml, then we will need to resort to C#.
- Yaml indexers are simple to write and maintain, and usually the turn around from request to implementation is fairly short.
- C# indexers do not have a quick turn around from request to implementation, due to the fact that C# developers are scarce and/or busy on other projects.
