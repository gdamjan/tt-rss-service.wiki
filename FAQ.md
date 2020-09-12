### How to run the database schema update script

```
systemd-run \
  --pty -M .host \
  --uid=tt-rss \
  --property=DynamicUser=yes \
  --property=RootImage=/var/lib/portables/tt-rss.raw \
  --property=EnvironmentFile=/etc/tt-rss/config.env \
  --property=StateDirectory=tt-rss \
  /usr/bin/php /srv/tt-rss/update.php --update-schema
```