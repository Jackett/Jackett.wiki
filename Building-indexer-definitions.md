Field | Additional information
------|-----------------------------
download| Path to the download link. This can be either a magnet or torrent link path.
details| Path to the details for the torrent. 
comments| Path to the comments for the search result.
title| Title of the torrent
description| Description of the torrent
category| Category of the torrent. Use the caps/categories in the header to translate between site the site category name and that of the [nZEDb](https://github.com/nZEDb/nZEDb/blob/dev/docs/newznab_api_specification.txt) categories.
size| Size of the torrent
leechers| Number of leechers on the torrent
seeders| Number of seeders on the torrent
date| Date the torrent was uploaded. Be wary of different formats for different dates. Thepiratebay, for example, uses three different formats depending on the age of the torrent which can cause issues with fuzzytime, which is a utility that jackett uses to turn different representations of date-time into a usable format.
files| Path to the files information. Lists all the files that are within the torrent.
grabs| Number of grabs or snatches of the torrent.
downloadvolumefactor| Counts how much the torrent counts towards your download ratio. Public trackers for example would be 0. As would freeleech on private trackers. 1 for upload which is measured.
uploadvolumefactor| Counts how much the torrent counts towards your upload ratio. Public trackers for example would be 0. As would neutral leech on private trackers. 1 for upload which is measured.
minimumratio| Ratio the torrent needs to be seeded to for it not to be considered a hit and run.
minimumseedtime| How long the torrent needs to be seeded for to not be considered a hit and run (in seconds).
imdb| Path to the imdb link
rageid| Path to the rageid link
tvdbid| Path to the tvdbid link
banner| Path to the banner