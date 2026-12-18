# Unifi-controller [legacy]

For Unifi to adopt other devices, e.g. an Access Point, it is required to change the inform IP address. Because Unifi runs inside Docker by default it uses an IP address not accessible by other devices. To change this go to Settings > System Settings > Controller Configuration and set the Controller Hostname/IP to a hostname or IP address accessible by your devices. Additionally the checkbox "Override inform host with controller hostname/IP" has to be checked, so that devices can connect to the controller during adoption (devices use the inform-endpoint during adoption).

Website: https://ui.com

Source: https://github.com/linuxserver/docker-unifi-controller


> CasaOS App Store-dan `casaos2runtipi.py` skripti ilə avtomatik çevrilib.