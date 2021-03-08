All of the state is in `/var/lib/private/tt-rss/`, all of the application is in a single file `/var/lib/portables/tt-rss_*.raw`. If you remove those, and the config file, the system is cleaned-up.

Step by step:
```
sudo systemctl stop tt-rss*
sudo systemctl clean --what=state tt-rss
sudo portablectl detach tt-rss
sudo portablectl remove tt-rss
sudo rm /etc/tt-rss/config.env
```

Removing the nginx config is left for the reader.