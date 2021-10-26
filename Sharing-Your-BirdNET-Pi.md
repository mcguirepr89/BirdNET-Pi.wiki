# Not complete, but might be helpful

Anyone interested in sharing their BirdNET-Pi installation with friends, colleagues, and the whole rest of the world can use this as a reference for setting up their own previously-purchased custom domain name OR a new, totally free _host_name from [NoIP.com](https://noip.com) to do just that!

This guide has two sections: one for if you have a static public IP address, and one for the rest of us (you have a dynamic public IP address). Read the bullets below and then use the section that applies to you.

### A few things you will need to know in order to be successful: 
- Your public IP address, and whether it is static (always stays the same) or dynamic (it does not stay the same)
  - If you are unsure whether your public IP address is static or dynamic, it is probably dynamic. You usually have to request (and pay extra for) a static IP address from your ISP.
  - To find out the BirdNET-Pi's public IP address at any given time, issue `curl -4 ifconfig.co` from the BirdNET-Pi's terminal or SSH connection.
- If you own your own domain name, how to setup an "A" record and a "CNAME" record with your domain name provider

I have a static public IP address
-
This will be easy for you. There are basically 2 steps you will follow.

#### Step 1 Establish the "A" and "CNAME" DNS records
- If you don't already know what your static IP address is, run `curl -4 ifconfig.co` from the BirdNET-Pi.
- Set an "A" record for your domain named "@" that points to your static public IP address.
- Create 2 "CNAME" records: 1 for the BirdNET-Lite logging page, and 1 for the Audio Extraction logging page.
  - These CNAMEs should point to your domain. For example, birdnetlog.yourdomain.com would be a CNAME named "birdnetlog" that points to "yourdomain.com"
- Use a DNS lookup tool, ([this one is good enough](https://dnschecker.org/all-dns-records-of-domain.php)), to be sure that your domain resolves to your IP address and that the CNAME records have populated **BEFORE** you move onto Step 2, else Step 2 will not work.
#### Step 2 Adjust your birdnet.conf file and update
- Edit the birdnet.conf file in the BirdNET-Pi directory. There is a tool for this on the "Tools" page of http://birdnetpi.local. ***Note:** After you have completed these steps to make your BirdNET-Pi public, you will not be able to use this feature.
  - In the "Web-hosting/Caddy File-server" section of birdnet.conf, input the URLs that correspond to the DNS records from Step 1 for the BIRDNETPI_URL, EXTRACTIONLOG_URL, and BIRDNETLOG_URL variables. Be sure to include "https://". Don't forget to save!
- After editing birdnet.conf, go to http://birdnetpi.local/scripts and click "Update BirdNET-Pi" and confirm the update.
- After a few minutes, go to your domain to see it work! (Some ISPs/Routers/Modems don't handle internal request well and may redirect you to another page or just ignore the request altogether. Don't worry, though, this isn't what others will see. Use your phone's LTE connection to test.)


I have a dynamic public IP address
-
If your Internet Service Provider or LTE Carrier issues your network a _dynamic_ public IP address, hosting public web services becomes very difficult to manage. What is available one day is suddenly not reachable the next and you would have to reconfigure all of your DNS records each time to fix things again.

The most elegant solution to that problem that I have discovered so far is [NoIP.com](https://noip.com), which uses a small piece of client software to update the DNS records anytime the ISP issues the BirdNET-Pi's network a new public IP address.

The diagram below illustrates this concept: *Note: this diagram is not intended to illustrate network traffic
```
IP=Public IP Address (find with `curl -4 ifconfig.co`)
DDNS=Dynamic Domain Name Server (https://noip.com)
DUC=Dynamic Update Client (on the BirdNET-Pi)

+-----------------------------------+
|                                   | 
|    Dynamic Domain Name Server     |  
|      No-IP hostname entry for     |
|        birdnetpi.ddns.net:        |
|"A" record target ->172.73.170.186 |      
|                                   |       +---------------+
+-----------------------------------+<----->|    Internet   |
                 ^|                         |ISP/LTE Carrier|
                 || DDNS directs all        +---------------+
DUC updates DDNS || requests to                     |
when IP changes  || birdnetpi.ddns.net              | ISP or LTE carrier
                 || to 172.73.170.186               | issues DHCP IP to
                 |v                                 | modem or router
+-----------------------------------+               v
|                                   |       +----------------+
|            BirdNET-Pi             |       |  Router/Modem  |      
|      Public IP=172.73.170.186     |<----->|Passes its IP to|
| [ Running DUC ] checks every Nmin |       |the rest of the |
|    Hostname=birdnetpi.ddns.net    |       |     network    |
|                                   |       +----------------+
+-----------------------------------+
```
1. When the ISP/LTE Carrier issues a new public IP address to the Modem/Router, 
1. the DUC running on the BirdNET-Pi sends an update to the DDNS that it has a new IP address. 
1. Then the DDNS updates its A record so that requests to "http://birdnetpi.ddns.net" resolve to the newly updated IP address.