If you want to request a new Indexer for a web site just use the indexer-request issue template [here](https://github.com/Jackett/Jackett/issues/new?template=indexer-request.yml) and fill in the requested details on the form.     

Notes:      
- If the site is private and subscriptions are closed, we will need an invite to be able to work.    
So please, get an invite and be ready to invite the staff member who will implement it.     
If the site has open registration then include this info in the ticket.
- The site must provide .torrent or magnet or both. Sites that only provide direct downloads to browser, or direct play/view, or redirection links to file storage sites are not suitable for use with Jackett.
- If the site has one title for each torrent/magnet then we can usually code an indexer in yaml using the Cardigann processor.
- If the site uses an API that returns JSON or XML then in most cases we can also write the indexer in yaml.
- Yaml indexers are simple to write and maintain, and usually the turn around from request to implementation is fairly short.
- If the site has multiple torrents/magnets under one title, then the indexer will need to be coded in C#.
- And if the JSON/XML api returns very complex results that cannot be process with yaml, then we will need to resort to C#.
- C# indexers do not have a quick turn around from request to implementation, due to the fact that C# developers are scarce and/or busy on other projects.
