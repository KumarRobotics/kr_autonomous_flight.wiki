The network topology from the Robot NUC to Groundstation laptop is:

`Robot NUC <- 1 -> Robot Picostation <- 2 -> Groundstation Bullet <- 3 -> Groundstation Laptop`

We first setup the connection for 1 and 3 over wired connections (the steps are similar). We then setup connection 2 by configuring the Drone Picostation and the Groundstation Bullet to connect to each via AirMax.

### Setup connections 1 and 3

Determine the PicoStation IPv4 address. If the full IPv4 address is not known, but you know the subnet (i.e. 192.168.1.###) you can use nmap:

    nmap -sP 192.168.1.0/24

If the subnet is unknown, reset the PicoStation to factory settings [(Reset Ubiquiti PicoStation)](https://help.ui.com/hc/en-us/articles/205143490-UniFi) and the default IP address is `192.168.1.20`.

### Approach 1: Via GUI

Create a Pico connection profile and choose an IPv4 address for the robot that is unique, but on the same subnet as both Picostations.

![Setting up the Pico Network](https://github.com/chenste/autonomy_stack/blob/master/wiki_content/images/PicoNetwork.png)

### Approach 2: Via Terminal
When a display is not available, or to ensure that the robot automatically connects to the Picostation, you can use `wpa_supplicant`.

Add `wpa_supplicant.conf` to `/etc/wpa_supplicant/`:

    sudo vim /etc/wpa_supplicant/wpa_supplicant.conf

Copy the following text in to `wpa_supplicant.conf`, changing [NETWORK_NAME] to the network name, and [PASSWORD] to the network password. If there is no password, delete the `psk="[PASSWORD]"` line:

    ctrl_interface=/var/run/wpa_supplicant
    ctrl_interface_group=0
    ap_scan=1
    fast_reauth=1
     
    network={
        ssid="[NETWORK_NAME]"
        scan_ssid=1
        key_mgmt=NONE
        psk="[PASSWORD]"
    }

Determine the [NETWORK_INTERFACE_NAME], [ABC], and [XYZ]  on the NUC or laptop using

    ifconfig

The [NETWORK_INTERFACE_NAME] typically looks like `wlan0`, `wlp0s20f3`, `enx70886b86eb9c` depending on the connection type, and the [ABC],[XYZ] make up `192.168.[ABC].[XYZ]`.

Open `/etc/network/interfaces`:

    sudo vim interfaces

and copy the following text: 

    auto lo
    iface lo inet loopback
 
    # auto start [NETWORK_INTERFACE_NAME] interface
    auto [NETWORK_INTERFACE_NAME]
    # use static ip for [NETWORK_INTERFACE_NAME]
    iface [NETWORK_INTERFACE_NAME] inet static
    # your desired ip
    address 192.168.[ABC].[XYZ]
    gateway 192.168.1.1
    netmask 255.255.255.0
    wpa-conf /etc/wpa_supplicant/wpa_supplicant.conf

The next time you power on the robot, it will automatically connect via the network you specified.

### Setup connection 2

Test both connections 1 and 3 by typing in the corresponding IPv4 addresses of the PicoStation in a web browser on the corresponding NUC/laptop to access the PicoStation Login Page. Note that the IPv4 addresses of both PicoStation devices must be unique, so if they are both at factory settings you must change the IPv4 address of one of them. 

You can configure all of these settings through the PicoStation Login Page.  

![Pico Login Page](https://github.com/chenste/autonomy_stack/blob/master/wiki_content/images/PicoLoginPage.png)  

The default login is

    User Name: ubnt
    Password: ubnt

Some PicoStations may have been modified:

    User Name: ubnt
    Password: vijay

If the password is unknown, reset the PicoStation to factory default settings.

Detailed instructions to setup the PicoStations are located at [Ubiquiti PicoStation Setup](https://kumar-robotics-github-documentation.readthedocs.io/en/master/references/hardware/network/network_setup.html#outdoor-network-setup).

The high level steps are:
1. Enable AirMax (only for communication between 2 PicoStation devices)
2. Set the IP Address of the Robot and Groundstation PicoStation devices (one left as default is fine)
3. Add the WLAN0 MAC address of the Drone PicoStation to the Groundstation PicoStation to enable both PicoStations to connect to each other.
4. Set the Wifi Network (SSID) that the Groundstation PicoStation broadcasts.
5. Connect the Drone PicoStation to the Wifi Network (SSID) that the Groundstation PicoStation broadcasts.
6. Check that the PicoStation devices are communicating via AirMax. 

### Alternative Network Setup

An alternative network setup is to remove the Robot PicoStation. Instead the Robot connects to the Groundstation using the on-board NUC WiFi antenna. This setup results in potential weight savings and cleaner hardware design at the expense of lower range and reliability for the network connection since AirMax cannot be used. This setup requires installing the stock NUC WiFi antennas. The network topology is:

`Robot NUC <- 2 -> Groundstation Bullet <- 3 -> Groundstation Laptop`

Connection 3 is setup similarly as described in [Setup connections 1 and 3](#setup-connections-1-and-3). 

Connection 2 is setup similarly as described in [Setup connection 2](#setup-connection-2), except:

1. Disable AirMax
2. Set the IP Address of the Groundstation PicoStation device (default is fine)
3. Add the MAC address of the NUC Wifi Network Interface to the Groundstation PicoStation to enable the Wifi can connect to the Groundstation. The MAC address can be found via `ifconfig`.
4. Set the Wifi Network (SSID) that the Groundstation PicoStation broadcasts.
5. Connect the Drone NUC to the Wifi Network (SSID) that the Groundstation PicoStation broadcasts.
6. Check that the Drone NUC and Groundstation Picostation are communicating. 