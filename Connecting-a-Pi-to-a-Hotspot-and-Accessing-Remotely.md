1. Host a hotspot from your phone
2. Connect the Pi to the hotspot.
    1. Option 1
        1. Connect your laptop to the Pi’s access point and access the Pi remotely via SSH.
        2. Connect the Pi to the hotspot via raspi-config.
            1. Run `sudo raspi-config`
            2. Navigate to System Options then Wireless LAN and then connect
    2. Option 2
        1. Remove the Pi's SD card and place it in your computer.
        2. Create a new file on the boot partition on the SD card titled wpa_supplicant.conf and copy the contents of [this gist](https://gist.github.com/js0mmer/6b2e9380423d469993ca33ce5582b1aa).
        3. Fill in the name and password of your hotspot in the file under ssid and psk
        4. Save and put the SD card back into the Pi. Upon boot it should connect to the hotspot. Verify by checking how many devices are connected on your phone.
3. Connect your computer to your phone's hotspot.
4. Obtain the Pi's hostname or IP address. If you are able to find the IP address of the Pi on your phone, do that, otherwise:
    1. Option 1
        1. Your hostname should be configured to follow the format of hydrosys4-###. If you are using your own pi, by default the hostname is raspberrypi.
        2. Access your pi remotely by connecting to *hostname*.local
            1. i.e. `hydrosys4-172.local`, `raspberrypi.local`
        3. If your laptop won't connect to the Pi (some won't resolve these hostnames), use the other option
    2. Option 2
        1. Phone hotspots will typically not support the static IP address you've assigned to the Pi. Connect the Pi to a monitor and keyboard and find the IP address it's been given with `ifconfig`

Alternatively you could also host a hotspot from your computer if it has that feature (I know windows 10 does) and follow similar procedures. Windows 10 will also show you the IP addresses of devices connected to its hotspot which makes it easy.

Another thing to note is what band your hotspot is on (2.4GHz or 5GHz) and whether or not your Pi supports 5GHz. That may be a setting you'll have to change for your phone's hotspot