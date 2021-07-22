### cron
3時30分に全アーティストのクロールを開始
```console
> crontab -e

00 3 * * * dokku run music-server rails runner Album.create_by_new_releases > /var/log/cron.log
30 3 * * * dokku run music-server rails runner Artist.all_create_albums > /var/log/cron2.log
```