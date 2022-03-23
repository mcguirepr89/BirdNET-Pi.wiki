# Out of date! For reference only! An updated "Advanced Configuration" page is coming soon(ish) -- March, 23rd, 2022


BirdNET-Pi has several configuration settings that can change how it operates. Those settings are organized below by which piece of BirdNET-Pi the setting affects.

# BirdNET-Pi Settings
## Custom URLs
The "Custom URL" section of `birdnet.conf` contains three variables for use. This will allow Caddy to handle all requests over HTTPS for you, including obtaining and updating SSL certificates (from LetsEncrypt). Otherwise, the Basic Auth username and password are sent in plain-text over HTTP. These settings can also allow multiple BirdNET-Pis on the same LAN by setting the system to respond to its local IP.

Using the `EXTRACTIONLOG_URL` and `BIRDNETLOG_URL` variables will add two additional site-blocks to `/etc/caddy/Caddyfile` that will reverse-proxy requests to those URLs back to the `gotty` web servers, allowing you to add SSL certificates for those small web-servers as well. It will also trigger parts of the installation/update scripts to fix those links in `homepage/menu.html` for you. This is explained in more detail below.

**\*Note:** It is assumed (and required for things to work) that you run an update after changing "Custom URL" settings. Do this either with `update_birdnet.sh` at the command line, or using "System Links"--->"Tools"--->"Update BirdNET-Pi" on the web-interface.

### With BirdNET-Pi's default settings
The default `birdnet.conf`:
```
...
BIRDNETPI_URL=
EXTRACTIONLOG_URL=
BIRDNETLOG_URL=
...
```
The `/etc/caddy/Caddyfile` that is created from the `birdnet.conf` above:
```
http://localhost http://birdnetpi.local  {
  root * /home/pi/BirdSongs/Extracted
  file_server browse
  basicauth /Processed* {
    birdnet HASHEDPASSWORD
  }
  basicauth /scripts* {
    birdnet HASHEDPASSWORD
  }
  basicauth /stream {
    birdnet HASHEDPASSWORD
  }
  basicauth /phpsysinfo* {
    birdnet HASHEDPASSWORD
  }
  reverse_proxy /stream localhost:8000
  php_fastcgi unix//run/php/php7.4-fpm.sock
}
```
With these defaults, the links that are found in `homepage/menu.html` for the "BirdNET-Lite Log" and "Extraction Log" are not altered, and therefore will simply be "http://birdnetpi.local:8080" and "http://birdnetpi.local:8888," respectively.

Ports 8080 and 8888 access independent `gotty` webservers, small terminal-emulators built in _Go_. 

So in a default installation, everthing is local only, so I just refer visitors directly to the `gotty` servers.

Things are a bit different when you utilize the "Custom URLs" in `birdnet.conf` . . . .

### Customizing the `BIRDNETPI_URL` only
`birdnet.conf` with a custom `BIRDNETPI_URL` so that BirdNET-Pi can be reached from its LAN IP address, "http://192.168.1.68"
```
BIRDNETPI_URL=http://192.168.1.68
EXTRACTIONLOG_URL=
BIRDNETLOG_URL=
```
The `/etc/caddy/Caddyfile` that is created from the above `birdnet.conf`:
```
http://localhost http://birdnetpi.local http://192.168.1.68  {
  root * /home/pi/BirdSongs/Extracted
  file_server browse
  basicauth /Processed* {
    birdnet HASHEDPASSWORD
  }
  basicauth /scripts* {
    birdnet HASHEDPASSWORD
  }
  basicauth /stream {
    birdnet HASHEDPASSWORD
  }
  basicauth /phpsysinfo* {
    birdnet HASHEDPASSWORD
  }
  reverse_proxy /stream localhost:8000
  php_fastcgi unix//run/php/php7.4-fpm.sock
}
```
With `BIRDNETPI_URL=http://192.168.1.68`, the links that are found in `homepage/menu.html` for the "BirdNET-Lite Log" and "Extraction Log" _are_ altered, changed to be "http://192.168.1.68:8080" and "http://192.168.1.68:8888," respectively.

Since this installation is still local only, I still refer visitors directly to the `gotty` servers, which, unlike `caddy`, _will_ respond to any request to it's open ports.

### Customizing all of the URLs, i.e., a publicly accessible installation
**Domain Records:**<br>
Type:`A`---Domain:`https://birdnetpi.pmcgui.xyz`--->Address:`BirdNET-Pi's Public IP Address`<br>
Type:`CNAME`---Domain:`https://birdnetlog.pmcgui.xyz`--->Cannonical Name:`birdnetpi.pmcgui.xyz`<br>
Type:`CNAME`---Domain:`https://extractionlog.pmcgui.xyz`--->Cannonical Name:`birdnetpi.pmcgui.xyz`<br>

`birdnet.conf` with a custom `BIRDNETPI_URL` so that BirdNET-Pi can be reached from a domain name, "https://birdnetpi.pmcgui.xyz," and custom `EXTRACTIONLOG_URL` and `BIRDNETLOG_URL` so that the terminal web-servers can be reached at port 443 instead of ports 8080 and 8888:
```
...
BIRDNETPI_URL=https://birdnetpi.pmcgui.xyz
EXTRACTIONLOG_URL=https://extractionlog.pmcgui.xyz
BIRDNETLOG_URL=https://birdnetlog.pmcgui.xyz
...
```
The `/etc/caddy/Caddyfile` that is created from the above `birdnet.conf`:
```
http://localhost http://birdnetpi.local https://birdnetpi.pmcgui.xyz {
  root * /home/pi/BirdSongs/Extracted
  file_server browse
  basicauth /Processed* {
    birdnet HASHEDPASSWORD
  }
  basicauth /scripts* {
    birdnet HASHEDPASSWORD
  }
  basicauth /stream {
    birdnet HASHEDPASSWORD
  }
  basicauth /phpsysinfo* {
    birdnet HASHEDPASSWORD
  }
  reverse_proxy /stream localhost:8000
  php_fastcgi unix//run/php/php7.4-fpm.sock
}

https://extractionlog.pmcgui.xyz {
  reverse_proxy localhost:8888
}

https://birdnetlog.pmcgui.xyz {
  reverse_proxy localhost:8080
}

```
With values in place for `BIRDNETLOG_URL` and `EXTRACTIONLOG_URL`, the links that are found in `homepage/menu.html` for the "BirdNET-Lite Log" and "Extraction Log" _are_ altered, this time changed to "https://birdnetlog.pmcgui.xyz" and "https://extractionlog.pmcgui.xyz," respectively.

Since this installation is public, you'll notice that two new site-blocks have been added which will handle reverse-proxying requests to the `gotty` webservers using the encrypted and already-opened port 443.

Utilizing any `https` URL in any of the Custom URLs will trigger `caddy` to reach out to Certificate Authorities, run the appropriate domain challenges, receive/retrieve SSL Certificates for the domains you own, will handle updating those certificates when they expire, AND will force all traffic to the domain to use encryption on port 443, even if the request was originally for the un-encrypted port 80.

## `RECORDING_LENGTH`
## `EXTRACTION_LENGTH`
## `REC_CARD`
## `CHANNELS`
## `crontabs`
# BirdNET-Lite Settings
## `CONFIDENCE`
## `OVERLAP`
## `SENSITIVITY`
# Integrations
## BirdWeather
## Pushed.co Mobile Notifications (iOS only)