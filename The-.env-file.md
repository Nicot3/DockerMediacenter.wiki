The **.env** file is the base for a easy configuration on the deployment. Every customizable option in the deployment will be setted here.

***

These are the current variables and his explanation:

| Variable name | Description                                                                         |
| :-----------: | ----------------------------------------------------------------------------------- |
|      **UID**      | The user id (normally 1000) who will have permissions on the files and directories  |
|      **GID**      | The group id (normally 1000) who will have permissions on the files and directories |
| **TZ** | The timezone of the server. [See this page for choosing your Timezone](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones)|
| **MOVIES_DIR** | The directory on the system where the Movies are saved |
| **TV_DIR** | The directory on the system where the TV Shows are saved |
| **MUSIC_DIR** | The directory on the system where the Music are saved |
| **DOWNLOAD_DIR** | The directory on the system where the torrent downloads are saved |
| **CONFIG_DIR** | The directory on the system where the configuration is saved |
| **SMBUSER** | User of the SAMBA service |
| **SMBPASSWORD** | Password of the SAMBA service required for access Movies, TV and Music dirs |