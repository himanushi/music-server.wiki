### cron
```console
> crontab -e

00 3 * * * dokku run music-server rails runner Artist.all_create_albums > /var/log/cron1.log
00 4 * * * dokku run music-server rails runner Album.create_by_new_releases > /var/log/cron2.log
00 5 * * * dokku run music-server rails runner Ggl::Analytics.reset_all > /var/log/cron3.log
30 5 * * * dokku run music-server rails runner Popularity.tally > /var/log/cron4.log
```
