Jackett is an app that search a torrent in the selected websites.
This is required to send a list of available torrents to Radarr, Sonarr & Lidarr
***
To configure it, follow this steps:

1. Make sure the service is up running `docker-compose ps jackett`
2. Open `YOUR-IP:9117` in your browser
    > If you changed the port mapping on your docker-compose, change `9117` to your port
    ![]()
3. Press the **Add indexer**. A popup will display
   ![]()
4. Select a tracker from the list. If the tracker is **private** or **semi-private** press the configure button. If the traker is public, just click the **add button**.
5. Check if the torrent indexer was added.
   ![]()

Repeat this steps if you want to add more torrent websites. If you add more, the probability of getting the torrent you want is higher.