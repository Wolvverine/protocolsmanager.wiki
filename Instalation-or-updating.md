## Downloading
Download lastest release from github: 
[Download](https://github.com/mateusznitka/protocolsmanager/releases)

Make sure you downloading asset, no source code.

## Installation

Go to download directory and next extract and copy tar.gz file to GLPI Plugins directory.
On Debian:

`tar -xzf protocolsmanager.tar.gz /var/www/html/glpi/plugins/`

Make sure to set proper path to GLPI.

After unzip, go to your browser and GLPI -> Setup -> Plugins. You should see Protocols Manager on the list. Click on 'install' button and next on 'activate'. 

![setup](https://raw.githubusercontent.com/mateusznitka/protocolsmanager/master/docs/img/setup.gif)

## Updating
You can make update in same way as installation. Unzip and replace files in plugin directory, and in browser, go to GLPI -> Setup -> Plugins. You should see 'to update' status on list. Click on 'update' and 'activate'.