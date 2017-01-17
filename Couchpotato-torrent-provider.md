# TorrentPotato
A JSON based torrent provider for CouchPotato

Herein follows documentation on how to setup your provider/host to interact with CouchPotato 

The workflow is quite simple, we send a GET with username, auth/passkey and imdbid (or search string). In return we get a JSON output which we parse and utilize within CouchPotato. Benefits of using JSON are low bandwidth (typical request are between 1 > 10 kB)/CPU usage (as to scrape your entire site, 100 > 500 kB each request) and faster search results

## Questions and answers
* **Does CouchPotato store my username and/or passkey?**
Yes, we store it locally to access the provider when needed

* **Does CouchPotato in any way transmit my credentials to an external source?**
No, Couch Potato only uses the credentials to interface with associated provider

* **Why not use RSS feeds?**
Because it's not possible to do a backlog search using feeds. They're static (and honestly quite outdated in terms of innovation) and we're dynamic :-)

* **How many hits can we expect from a CouchPotato client?**
It depends on the user (as they got the option to change intervals), but the default setting is set to 1  search per day. Limiting the requests to 1 per second, to not fully DDOS your server when looking for new movies ;)


If you got other issue's/questions send us an issue over [here](https://github.com/RuudBurger/CouchPotatoServer/issues) and we'll answer when we can!

## Parameters
* **user**: username
* **passkey**: verylongalphanumerichash
* **imdbid**: tt0123938 (as seen in the url bar when viewing an movie/show on imdb.com)
* **search**: movie%20name%202008 - url encoded text search 

Provider NEEDS to include both imdbid and search string options (for future development reasons)

Example:
* https://yourhost.com/couchpotato.php?user=yourname&passkey=verylongalphanumerichash&imdbid=tt0123938

or
* https://yourhost.com/couchpotato.php?user=yourname&passkey=verylongalphanumerichash&search=movie%20name

## Search results

``` json
{
    "results": [
        {
            "release_name": "Movie.Name.2008.1080p.AC-3.BluRay-ReleaseGroup",
            "torrent_id": "123",
            "details_url": "http://yourhost.com/torrents.php?id=123",
            "download_url": "https://yourhost.com/download.php?ìd=123",
            "imdb_id": "tt0123938",
            "freeleech": true,
            "type": "movie",
            "size": 4088,
            "leechers": 0,
            "seeders": 0,
            "publish_date": "2017-01-17T07:22:00Z"
        },
        ...
    ],
    "total_results": 4
}

```

* **release_name**: string
* **torrent_id**: string / int
* **details_url**: full url to detail page
* **download_url**: full url to download torrent without login so be sure to include the passkey if needed
* **imdb_id**: string id of imdb url starting with "tt" (mandatory for Movies, optional for TV series)
* **type**: string containing media type (currently accepting movie/show, show being a synonym for TV series)
* **freeleech**: boolean true/false
* **size**: integer in MB
* **leechers**: integer
* **seeders**: integer
* **publish_date**: UTC ISO 8601 date time format


## Error results

We expect all errors to be returned with key "error", all other messages will be ignored by default
``` json
{
    "error": "Reason for the error"
}

```

## Sample PHP script

Here is an PHP sample of what you're provider should look like, keep in mind **search results** section from above.

* https://github.com/AtheistP3ace/CouchTaterInterface (based on Gazelle, torrent tracker created by/for what.cd)
* https://github.com/swetorrentking/rartracker/blob/master/couchpotato.php (rarat.org source code)

PS; we need more samples ;)

## Usage in CouchPotato

Simply enter the full path to the .php file including http:// or https:// (torrent provider needs to provide this information), username and auth/passkey. Optionally set ratio and seed hours for each individual provider

Example;

![TorrentPotato](http://i.imgur.com/4BZTZ7D.png)

## List of working providers
* pixel.hd
* rarat.org