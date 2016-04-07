Welcome to the gateway_watchdog wiki!



- boot
- change password de root a: root_Gateway_IoT#
- sudo apt-get update
- sudo apt-get upgrade
- sudo apt-get install vim
- sudo apt-get install screen rsync
- sudo apt-get install python python-setuptools
- install git in the setup
- Locales

    - dpkg-reconfigure locales
    - choose uk and us, both UTF-8
- create user energy
    - useradd energy
    - passwd energy
    - —> energyGatewayG&E
    - mkdir /home/energy
    - chown -R energy:energy /home/energy
- Install Node
    - wget http://node-arm.herokuapp.com/node_latest_armhf.deb
    - sudo dpkg -i node_latest_armhf.deb
- Install Mongo

    - sudo apt-get install mongodb
    - cambiar los permisos de var/log/mongo
    - añadir esta linea  a bajo [Unit]
    -
/lib/systemd/system/mongodb.service



    - After=dietpi-service.service

- Install additional node packages
    - sudo npm install forever -g
    - sudo npm install forever-service -g
    - sudo npm install gulp -g
- install python packages

    - easy_install pip
    - sudo pip install git+https://github.com/dgrtwo/ParsePy.git
    - sudo pip install minimalmodbus
    - sudo pip install pymongo
- sudo dpkg-reconfigure tzdata
- put services in place

    - api

        - change to api directory
        - ln -s /usr/local/bin/gulp ./
        - sudo forever-service install EnergyAPI /home/energy/productive/api/gulp
    - parseSync

        - sudo forever-service install  ParseSync /home/energy/productive/ mongo2parsesync/app.js
    - ipLogger

        - add to crontab:
        - 0 * * * * python /home/energy/productive/ipLogger/ipLogger.py > /dev/null

- static IP:

    - from http://elinux.org/RPi_Setting_up_a_static_IP_in_Debian

- Repositories

    - General

        - ssh-keygen
        - update key in bitbucket
        - in HOME:   mkdir sandbox
        - cd sandbox
    - EnergyMonitor in general
        - git clone git@bitbucket.org:tmezger/energymonitor.git
    - API
        - cd energymonitor/API
        - npm install
        - sudo npm install forever -g
        - sudo npm install -g forever-service
    - Powermeter

- SET UP
    - mongo
        - it just should work
    - API
        - https://github.com/zapty/forever-service
        - ~/sandbox/energymonitor/API $ sudo forever-service install EnergyAPI -s app.js
        - sudo service EnergyAPI start
    - TEST api

        - restart the rpi
        - curl -X POST --data '{"value":100,"sensorID":"123"}' http://localhost:3000/api/datapoint --header "Content-Type:application/json"
        - should get an OK in the console
        - mongo sensors
        - db.datapoints.find()
        - db.datapoints.remove()

——————> made backup image of the disk.

- Set up

    - incluhir en ~/.bashrc:

        - export LC_ALL=C
        - export NODE_ENV="production"