Here you'll find details on the yaml indexer definition format. It's very incomplete at this time (work in progress).

# Format #

## Header ##
Each definition must start with a header like this:
```yaml
---
  site: thepiratebay # Internal name of the indexer (all lower case, typically the
                     # display name without any special characters, same as filename)
  name: The Pirate Bay # Display name (The full name of the tracker)
  language: en-us # Langauge code of the main language used on the tracker
                  # See http://www.lingoes.net/en/translator/langcode.htm for possible
                  # options
  type: public # Indexer type, possible options:
               #   public: no registration required
               #   semi-private: registration required, but always open
               #   private: registration required (invite/application needed)
  encoding: UTF-8 # Website encoding used by the tracker
  links: # List of known domains (the first one is the default, should end with /)
    - https://thepiratebay.org/
    - https://thepiratesbay.pw/
    - https://tproxy.pro/
  certificates: # If the tracker uses untrusted HTTPS certifiates (self signed, expired,
                # ...) you can specify a list of
                # hashes which should be accepted as valid anyway.
                # This shouldn't be needed in most cases.
    - D40789207A75EA36B02E255BF7162C8DF9637751
```


## Caps ##

Next you've to specify the capabilities of the indexer.

```yaml
  caps: # Capabilities of the indexer
    categorymappings: # Mapping between the tracker categories and the
                      # Newznab categories.
                      # Not supported by Cardigann.
                      # - id:   The tracker specific category ID.
                      #         Can be a string too.
                      # - cat:  The corresponding newznab predefined category.
                      #         See this list for valid options:
                      #         https://github.com/nZEDb/nZEDb/blob/dev/docs/newznab_api_specification.txt#L608-L695
                      # - desc: The tracker category name.
                      #         Optional.
                      #         If provided it will be used for a 1:1 mapping between
                      #         tracker and newznab categories.
      - {id: 101, cat: Audio, desc: "Music"}
      - {id: 201, cat: Movies, desc: "Movies"}
      - {id: 299, cat: Movies/Other, desc: "Video Other"}
      - {id: 302, cat: PC/Mac, desc: "Mac"}
   
    modes: # Specify which torznab search modes and attributes are supported by the
           # indexers.
           # Implementation note: Jackett doesn't care very much about this but you
           # still should specify the correct modes.
           # Especially don't include imdbid if the tracker doesn't support
           # searching by imdbid.
      search: [q, imdbid]
      tv-search: [q, season, ep, imdbid]
      movie-search: [q, imdbid]
```

## Settings ##

Optionally you can specify which config options should be available for the indexer. If the settings block is not specified, the defaults are used (username and password).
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

If it's a public tracker and no config is needed set `settings: []` to disable all options.

## Login ## 

If the tracker requires a login you've to include a login block. First you've to pick one of the following login methods:
- post: The input values are transmitted as a HTTP POST request. This will work for many trackers which require only static login information (username, password, ...).
- get: Same as post but HTTP get is used
- form: The input values are transmitted as a HTTP POST request. But instead of sending them directly the specified path is retrieved first and the corresponding HTML form is extracted. This allows login to most trackers which require dynamic login information (e.g. CAPTCHAS or CSRF tokens). For google ReCaptchas no special configuration is required, they're detected automatically. In case the the tracker is using "simplecaptcha" (Messages like "click on the Bug" and "Click on the "X") it's automatically solved.
- cookie: the cookies provided via the `cookie` setting will be used.

After sending the actual login request the resulting HTML document is checked for error messages (`error` section). If one of the specified selectors matches the login is considered as failed and the matching text is returned as error message.

After checking for error messages a login test is performed (`test` section). The specified path will be requested. If a redirect is returned the login is considered as failed. Optionally it's possible to specify an selector which must match for a successful login. Typically the `path` is set to the same path as the torrent search path. Most trackers will redirect users to the login page if a login is required. If a tracker will just show the login form (no redirect) you'll have to specify a selector too.

Example for a simple POST login:
```yaml
    method: post # use simple post login
    path: takelogin.php # target of the POST request
    inputs: # list of POST parameters
      username: "{{ .Config.username }}" # use configured username from the settings
      password: "{{ .Config.password }}" # use configured username from the settings
      keeplogged: 1 # fixed parameter
    error: # optional error message handling
      - selector: #errormessage > span.warning
    test:
      path: browse.php # use simple redirect based login detection
```

Example for a very complex form based login (Real world form logins won't need most of the options):
```yaml 
  login:
    method: form # Use form based login
    path: login.php # Location of the document containing the form
    submitpath: takelogin.php # location of the following POST request.
                              # Only needed of it's not the same as the
                              # action specified in the form element.
    form: form[action="takelogin.php"] # Selector for the HTML form element (default: form)
    captcha:
      type: image # image based captcha
      image: img[alt="Security code"] # selector for the captcha img HTML element
      input: code # name of the target form element (captcha value)
    inputs: 
      username: "{{ .Config.username }}" # use configured username from the settings
      password: "{{ .Config.password }}" # use configured username from the settings
      keeplogged: 1 # fixed parameter
    selectors: false # Only needed in case of dynamic input element names (very rare)
                     # If it's set to true the keys/names from the 'input' section will be
                     # interpreted as CSS selectors
    selectorinputs: # Only needed in very limited cases.
                    # Can be used to include values based on a result of a selector.
                    # e.g. if a CSRF token is hidden in JavaScript). 
      securitytoken: # name of the argument
        selector: "script:contains(\"stKey: \")" # selector for the value
        filters: # further filters for the value
          - name: regexp
            args: "stKey: \"(.+?)\","
    getselectorinputs: # additional arguments for the URL
                       # Send as part of the query string, not in the POST body
      c:
        selector: "script:contains(\"login.php\")"
        filters:
          - name: regexp
            args: "login.php\\?c=(.*?)&rhash="
      rhash:
        text: "123"
    error: # multiple selectors for errors
      - selector: tbody:has(td.colhead > span:contains("Error"))
      - selector: tbody:has(td.colhead > span:contains("failed"))
      # example of a complex error message handler
      # e.g. to deal with javascript based error messages
      - selector: body[onLoad^="makeAlert('"] # if this selector matches => login failed
        message: # Optional selector to change the error message which will be displayed.
          selector: body[onLoad^="makeAlert('"]
          attribute: onLoad
          filters:
            - name: replace
              args: ["makeAlert('Error' , '", ""]
            - name: replace
              args: ["');", ""]
    test:
      path: /browse.php
      selector: a#logout # check this selector (must match)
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

## Download ## 

The download block is needed in hte following cases:
* The torrent download link can't be extracted from the search results (E.g. if it's only available from the details page of the torrent)
* The download request must be done via HTTP POST instead of GET
* You've to access another page first before downloading the file (e.g. you've to click on the "Thank you" button first).

Note: Some trackers just omit the download link from the search results but it still can be easily generated from the available information (e.g. use the details link and replace "details.php" with "download.php"). In this case the download block isn't needed.

```yaml
download:
  method: post # use HTTP POST instead of GET to download the torrent file
  before: # HTTP request which needs to be done before downloading the file
    path: "thanks.php" # request target
    method: "post" # send via HTTP POST
    inputs: # list of HTTP arguments which will be included
      infohash: "{{ .DownloadUri.Query.id }}" # extract the "id" parameter from the search
                                              # result download URL query string
                                              # TODO: document other available variables
                                              # in this context from
                                              # AddTemplateVariablesFromUri()
      thanks: "1"
  selector: a[href^="download.php?id="] # If an selector is specified the search result
                                        # download URL will be retrieved and parsed as
                                        # HTML.
                                        # The selector is then applied to get the
                                        # actual download URL.
                                        # It must be an a element with href attribute.
```