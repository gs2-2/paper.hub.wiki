## Installation
On Ubuntu Trusty (14.04) the installation is handled via the bundled install script. Just run

    sudo ./install_ubuntu-trusty.sh

in the projects root folder, and wait a while.

For other platforms you are very welcome to port this installation script. ;)

## Starting the server
The current working directory beeing the projects root folder, simply run `npm start`.

If your installation is in a folder where your current user has no write access, run it with `sudo`.

## Starting the server as a service
Alternatively `pm2` may be used to start the nodejs server as a service.
This allows running in the background, starting on startup, and restarting node when files have changed.
To install, run 

    sudo npm install -g pm2

Then, you can start the server with `pm2 start -n paper.hub <pathToInstallation>/index.js`.
Stopping the server is equally simple: `pm2 stop paper.hub`.

## Launching paper.hub at startup
If pm2 was installed, execute the following commands:

    sudo -E pm2 start <pathToInstallation>/index.js \
        --name paper.hub \
        --log <pathToInstallation>/paperhub.log
    sudo -E pm2 startup
    sudo -E pm2 save