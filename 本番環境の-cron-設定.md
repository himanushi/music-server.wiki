### cron
3時30分に全アーティストのクロールを開始
```console
> crontab -e
30 18 * * * dokku run music-server rails runner Artist.all_create_albums > /var/log/cron.log
```