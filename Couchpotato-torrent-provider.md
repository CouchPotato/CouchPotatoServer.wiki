## Parameters
passkey: 
user:
imdbid:

Example: 
https://yourhost.com/couchpotato.php?user=yourname&passkey=verylongalphanumerichash&imdbid=tt0123938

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
            "size": 4088,
            "leechers": 0,
            "seeders": 0
        },
        ...
    ],
    "total_results": 1
}

```

* **release_name**: string
* **torrent_id**: string / int
* **details_url**: full url to detail page
* **download_url**: full url to download torrent without login so be sure to include the passkey if needed
* **imdb_id**: string id of imdb url starting with "tt"
* **size**: integer in MB
* **leechers**: integer
* **seeders**: integer


## Error results

``` json
{
    "error": "Reason for the error"
}

```