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
            "details_url": "http://yourhost.com/torrents.php?id=123", # (full url to detail page)
            "download_url": "https://yourhost.com", # (full url to download torrent without login)
            "imdb_id": "tt0371746",
            "size": 4088, # (int MB)
            "leechers": 0, # (int)
            "seeders": 0 # (int)
        },
        ...
    ],
    "total_results": 4 (int)
}

```

## Error results

``` json
{
    "error": "Reason for the error"
}

```