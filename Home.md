Welcome to the # Plex Local Metadata Files plugin wiki.

# Installation

A recent version of plugin could be found in the
[release](https://github.com/mrzhenya/plex-plugins/tree/master/localmetadata/release)
folder or could be assembled by running the `dist` ant target in the projects
development folder.

1. First, copy the plugin bundle `PlexLocalMetadata.bundle` into the Plex Media Server
   plug-ins directory:
   * on Windows, it's `%LOCALAPPDATA%/Plex Media Server/Plug-ins`
   * on Mac, it's `/Users/USER/Library/Application Support/Plex Media Server/Plug-ins`

2. Restart or start the Plex Media Server.


3. Configure agents priority for `Personal Media Shows` in `Shows` and `Personal Media` 
   in `Movies`:
    * `Local Media Assets` should be first (the very top one);
    * `Local Metadata Info Files` (our plugin) should be next (the second from the top);
    * and make sure the plugins are enabled (the plugin checkbox is checked);
    * see below for an example.

![PMS_agent_configuration](https://github.com/mrzhenya/plex-plugins/assets/9154225/8e002ba6-6f0f-475f-a390-0dc14515cf67)

4. Configure a new library in the Plex Media Server:
   * for `TV Shows` choose `Personal Media Shows` as the Agent and
     the `Plex Series Scanner` as the Scanner;
   * for `Movies` choose `Personal Media` as the Agent and
     the `Plex Movies Scanner` as the Scanner;
   * other settings should be set to defaults;
   * these settings could be found on the `Advanced` tab of the Add/Edit dialog (see below). 

![PMS_edit_library_dialog](https://github.com/mrzhenya/plex-plugins/assets/9154225/6dd4fa4d-3f30-409a-9158-a424f69f02f5)
