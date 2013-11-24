## Parameters
passkey: 
user:
imdbid:

Example: 
https://yourhost.com/couchpotato.php?user=yourname&passkey=verylongalphanumerichash&imdbid=tt0123938

## Search results

```
{
    "results": [
        {
            "release_name": "Iron.Man.Theatrical.2008.1080p.AC-3.BluRay-PS3-TEAM",
            "torrent_id": "280",
            "details_url": "https://pixelhd.me/torrents.php?id=259",
            "download_url": "https://pixelhd.me/torrents.php?action=download&amp;authkey=&amp;torrent_pass=&amp;id=280",
            "imdb_id": "tt0371746",
            "size": 4088, (int MB)
            "leechers": 0, (int)
            "seeders": 0 (int)
        },
        ...
    ],
    "total_results": 4 (int)
}

```

## Error results

```
{
    "error": "Reason for the error"
}

```