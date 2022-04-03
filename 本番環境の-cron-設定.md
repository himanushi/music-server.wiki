### cron
```console
> crontab -e

00 4 * * * dokku run music-server rails runner Cron.execute > /var/log/cron.log
```
