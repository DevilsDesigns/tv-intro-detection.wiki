## Enviroment Variables
|| Parameter  | Function |
| ---                                        | ---                                        | ---       |
| Required | ```-e JELLYFIN_URL=http://Jellyfin:port``` | Jellyfin URL         |
| Required | ```-e JELLYFIN_USERNAME=username```        | Jellyfin User Username        |
| Required | ```-e JELLYFIN_PASSWORD='password'```      | Jellyfin User Password         |
| Required | ```-v /path/to/config:/app/config```      | Location of config/data on disk. Must use the same locations for Jellyfin-Intro-Scanner & Jellyfin-Intro-Skipper containers to work correctly together.       |
| Required | ```-v /path/to/media/on/host:/path/to/media/on/Jellyfin/container```      |  Location of media library on disk. If you use the same volume path for your Jellyfin container, you don't have to edit ```path_map.txt``` in your config folder. (If you need to change it you must first create a ```path_map.txt``` in your config folder. ***Not in the data subfolder***).        |
| Optional | ```-e PATH_MAP="/srv/mount1/tv:/data/tv1,/srv/mount2/tv:/data/tv2"```      |  Specify host:container path mapping. Mappings specified here are added to those specified in ```path_map.txt```          |
| Optional | ```-e CONFIG_DIR=/config```      |  Use a different directory to store config files. The directory specified should be reflected in the ```/app/config``` path mapping.          |
| Optional | ```-e DATA_DIR=/config/data```      | Use a different directory to store cached data. Modifying this will likely require a new path mapping such as ```-v /path/to/data:/data```         |