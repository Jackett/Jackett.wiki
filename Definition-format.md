Here you'll find details on the yaml indexer definition format. It's very incomplete at this time (work in progress).

# Format #

## Header ##
Each definition must start with a header like this:
```yaml
---
  site: thepiratebay # Internal name of the indexer (all lower case, typically the display name without any special characters, same as filename)
  name: The Pirate Bay # Display name (The full name of the tracker)
  language: en-us # Langauge code of the main language used on the tracker
                  # See http://www.lingoes.net/en/translator/langcode.htm for possible options
  type: public # Indexer type, possible options:
               #   public: no registration required
               #   semi-private: registration required, but always open
               #   private: registration required (invite/application needed)
  encoding: UTF-8 # Website encoding used by the tracker
  links: # List of known domains (the first one is the default, should end with /)
    - https://thepiratebay.org/
    - https://thepiratesbay.pw/
    - https://tproxy.pro/
```

## Caps ##

Next you've to specify the capabilities of the indexer.

```yaml
  caps: # Capabilities of the indexer
    categorymappings: # Mapping between the tracker categories and the Newznab categories
      - {id: 101, cat: Audio, desc: "Music"}
      - {id: 201, cat: Movies, desc: "Movies"}
      - {id: 299, cat: Movies/Other, desc: "Video Other"}
      - {id: 302, cat: PC/Mac, desc: "Mac"}
   
    modes: # Specify which torznab search modes and attributes are supported by the indexers.
           # Implementation note: Jackett doesn't care very much about this but you still should specify the correct modes.
           # Especially don't include imdbid if the tracker doesn't support searching by imdbid.
      search: [q, imdbid]
      tv-search: [q, season, ep, imdbid]
      movie-search: [q, imdbid]
```

## Settings ##

Optionally you can specify which config options should be available for the indexer, if the settings the defaults are used (username and password).
Some examples:
```yaml
  settings:
    - name: username # internal variable
      type: text # input type
      label: Username # Display name
    - name: password
      type: password
      label: Password
    - name: pin
      type: text
      label: Pin
    - name: itorrents-links
      type: checkbox # Checkbox
      label: Add download links via itorrents.org
```

## Login ## 
```yaml 
  login:
    path: login.php
    method: form
    form: form[action="takelogin.php"]
    inputs:
      username: "{{ .Config.username }}"
      password: "{{ .Config.password }}"
      use_ssl: "1"
      perm_ssl: "1"
    error:
      - selector: tbody:has(td.colhead > span:contains("Error"))
      - selector: tbody:has(td.colhead > span:contains("failed"))
    test:
      path: /browse.php
```
```yaml 
  search:
    path: /browse.php
    inputs:
      $raw: "{{range .Categories}}c{{.}}=1&{{end}}"
      search: "{{ .Query.Keywords }}"
      searchin: "title"
      incldead: "1"
    rows:
      selector: table > tbody > tr.tt
    fields:
      title:
        selector: a[href^="details.php?id="]
      category:
        selector: a[href^="browse.php?cat="]
        attribute: href
        filters:
          - name: querystring
            args: cat
      details:
        selector: a[href^="details.php?id="]
        attribute: href    
      download:
        selector: a[href^="download.php?torrent="]
        attribute: href
      banner|optional:
        selector: a[href^="details.php?id="]
        attribute: onmouseover
        filters:
          - name: regexp
            args: src=\\'(.+?)\\'
          - name: replace
            args: ["./pic/noposter.jpg", ""]
      size:
        selector: td:nth-child(7)
      files:
        selector: td:nth-child(4)
      grabs:
        selector: td:nth-child(8)
        filters:
          - name: regexp
            args: ([\d\.]+)
      seeders:
        selector: td:nth-child(9)
      leechers:
        selector: td:nth-child(10)
      date:
        selector: td:nth-child(6)
      downloadvolumefactor:
        case:
          "a.info > b:contains(\"Free\")": "0"
          "*": "1"
      uploadvolumefactor:
        case:
          "*": "1"
```