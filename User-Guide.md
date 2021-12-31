The Bard-StackOverflow Kit is composed of a RaspberryPi 4, a power cord/charger and a 128GB microSD card.

The Kit provides *offline* web access to a special StackOverflow snapshot over the LAN. In addition, a content-filtering software is available to mark pages from that StackOverflow snapshot as *blocked*, making them unavailable.

# Initial setup

The kit is directly usable but you may want to customize a couple of settings to fit your needs better.

1. Insert Card into your computer to change Password (see below)
2. Plug Ethernet cord.
3. Plug Power cord.

## Networking

While The Pi4 hardware has an embedded **WiFi device, it is completely disabled**. There is no hidden WiFi network. The Pi is only reachable via Ethernet.

By default, the device will retrieve its IP address using **DHCP** and fallback to a static one in case DHCP failed (no DHCP offering or you didn't plug the cord before start-up).

```
IP address: 192.168.1.2/24
Gateway: 192.168.1.1
DNS: 192.168.1.1
```

If you want to test the Kit without plugging it to an actual network, you can use an RJ45 cord and connect the device and your computer directly. After configuring your computer to use a static address within the same network (say `192.168.1.3`), you'll be able to reach it using http://192.168.1.2/.


If DHCP is fine for you, then you don't need to configure networking. Note that **you need to know the device's IP to connect to it**. If you set the device's IP using a DHCP reservation on your own DHCP server (not provided), then you already know the adress. If you don't, you can plug the device (before booting it) onto a monitor. Once the Pi has started, it's IP will be displayed on screen.

### Configuring Static

Network configuration is done on device boot, obeying instructions from a file called `device.conf` in the *Boot* partition of the microSD card.

To set a static IP on your device, you must remove the card from the device and insert it into your computer (possibly requiring a microSD card reader). Upon insertion, two volumes should now be available: *boot* and *DATA*. Inside the *boot* one, find the file named `device.conf` and open it **with a text editor**.

It should look like this:

```ini
[network]
# type is either `dhcp` or `static`
type = dhcp

# uncomment following only if you chose static type
# in this case, all are mandatory

# static address to use.
# FYI subnet is /24
address = 192.168.0.10

# router/gateway to use. Can be several, space separated.
# use any other address in subnet if there's none
routers = 192.168.0.1

# domain name servers to use. Can be several, space separated
# use any other address in subnet if there's none
dns = 192.168.0.1

[admin]
# password to restrict access to content-filter (user is `admin`)
password = default
```

On line 3, you would change `dhcp` for `static` and on line 10, you would enter the desired IP adress. Then, adjust values for `router` (line 14) and `dns` (line 18).

If this is an offline, not routed LAN without any gateway, simply choose another IP within the same network for those last two values.

Once you've made your changes, **save the file** and **eject the volumes properly**, **before removing the card**. You may need to separately eject both volumes, even if you only used one.

Place the card back into the device and boot it. It will use your new configuration. You can change it the same way at any time.

## Admin Password

The Content-filter feature restricts access using a password that you can modify.

To change the content-filter password (username remains `admin`) on your device, you must remove the card from the device and insert it into your computer (possibly requiring a microSD card reader). Upon insertion, two volumes should now be available: *boot* and *DATA*. Inside the *boot* one, find the file named `device.conf` and open it **with a text editor**.

It should look like this:

```ini
[network]
# type is either `dhcp` or `static`
type = dhcp

# uncomment following only if you chose static type
# in this case, all are mandatory

# static address to use.
# FYI subnet is /24
address = 192.168.0.10

# router/gateway to use. Can be several, space separated.
# use any other address in subnet if there's none
routers = 192.168.0.1

# domain name servers to use. Can be several, space separated
# use any other address in subnet if there's none
dns = 192.168.0.1

[admin]
# password to restrict access to content-filter (user is `admin`)
password = default
```

You would change the value of the last line to replace `default` (the current password) with whatever you want the password to be.

Once you've made your changes, **save the file** and **eject the volumes properly**, **before removing the card**. You may need to separately eject both volumes, even if you only used one.

Place the card back into the device and boot it. It will use your new password. You can change it the same way at any time.


# Usage

Once properly setup, the Kit is accessed using a Web browser, at `http://<ip-address>/` where `<ip-address>` is the device's IP address. If you don't know it, read the *Networking* section of the Setup.

Your browser will be redirected to `/kiwix/stackoverflow.com_en_bard_2021-11/C/questions` which is the home page of the Bard-specific StackOverflow ZIM.

Usage of the ZIM is straight-forward ; it's a regular website with links. The *About* page informs about the specifics of this version.

## Content-filter

The Kit includes a *Content Filter* software that allows you (the admin), to mark URLs (pages) as to be blocked from accessing.

The *Content-filter* is used by manually accessing the `/content-filter/` path on the same device. Something like http://192.168.1.2/content-filter/ (should the device IP be `192.168.1.2`).

The content-filter is usable by anyone who can access the device (ie. the content), which is why it is password-protected.

When accessing the content-filter, your browser displays a popup requesting credentials. The username is `admin`. The password is `default` unless you changed it (see *Setup* in this guide).

You add URLs to the to-block list by entering it in the field on top of the page. It is then listed below.

Once added, the page is instantly blocked for for every user of the Kit. Users who visited it might still access it until their browser window is closed (as it would be cached and thus not query the device). It's possible to trigger it immediately by using the *Refresh* button of said browser.

You can remove an URL from the list at any time. Page is instantly available to users. It's also possible to edit an URL.

The **easiest way** to add an entry is to visit the page, copy the URL from the browser bar and paste it into the content-filter. It's also safer as it prevents typos.

### Import/Export

Under the *Settings* page, you have the ability to export your list into a JSON file that you can save as a backup or to use it in another Kit.

That same page allows importing an existing file. When importing, it doesn't replace your exisiting list but appends entries from the file into your list.

### Important note

Once logged-into the content-filter, you will stay *authenticated* until you quit your browser. That's fine if you (the admin) uses your own computer to access it but if you are using a computer that is also used for accessing content, you should manually disconnect using the *Log-out* button on the top-right of the screen.

When clicking this button, **you are immediately logged-out**. The authentication popup is displayed again but you should discard it (Using escape or clicking cancel): your browser is currently pointed at `/content-filter/logout` and entering valid credentials would only allow you to log-out immediately, leading you to doubt your credentials.

# Maintenance

The Kit is maintenance-free. You should not care about maintenance.

You can change configuration (content-filter password and networking) at any time, following instructions of the guide.

You can also backup your content-filter list, for safety reasons or to import them into another Kit.

## Troubleshooting

Please, **allow 2-3mn for the device to boot** when you plug it to power.

Until it's ready, trying to access it may result in either an *Unable to connect* message from your browser or a simple `HTTP 502 Error: Bad Gateway` or `HTTP 504: Gateway Timeout` message. Those last two message indicate that the device has booted and is reachable but is still preparing content.

If you always get *The connection has timed out* or similar error from your browser, it's most likely you are not able to reach the device. Please make sure you are using the correct local IP to access it and that your computer is within the same network.