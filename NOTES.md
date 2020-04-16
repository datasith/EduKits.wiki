* Installing a pip package inside a Jupyter notebook
<!-- ... -->
    # Install a pip package in the current Jupyter kernel
    '''
    If running this outputs "ERROR: Could not find an activated virtualenv (required)", you'll need to edit your 
    ~/.bashrc file. The line below should be set to false:
    
    export PIP_REQUIRE_VIRTUALENV=false
    '''
    import sys
    !{sys.executable} -m pip install sht-sensor

* Connecting to your Wi-Fi from boot. Create the file `wpa_supplicant.conf` in the `/boot` partition, and include the following details:
<!-- ... -->
    ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
    update_config=1
    country=YOUR_COUNTRY_CODE

    network={
        scan_ssid=1
        ssid="YOUR_SSID"
        psk="YOUR_PASSWORD"
    }

Note that there might be issues with 5GHz networks.