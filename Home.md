
This script was created to enable the sharing of a VPN connection in order to test the behavior of deployment workflows "on campus" during the beginning of the Covid-19 pandemic while working from home.  Due to my employer using Cisco AnyConnect for VPN with MFA enabled, the built in macOS VPN was not compatible.  

I tip my proverbial hat to the many folks who work on homebrew, as well as the folks who wrote the other blog posts I pulled stuff from to get this working. 

I used openconnect rather than the Cisco AnyConnect VPN app for connection because I couldn't get it to work (more on that later)

Step 1:  Picking the interfaces
ifconfig - While your computer is connected to VPN, type ifconfig in a Terminal window and take a look at your interfaces.  You’ll likely see a lot that aren’t in use.  On modern laptop macs en0 is likely your wifi.  If you have a desktop with an ethernet port, en0 is likely that.  You will need to determine what connection you want to share and where you want to share it to.  For me, it’s my VPN connection (utun1) to my Thunderbolt  Ethernet connection (en3)  Note that if I disconnect my VPN, my downstream computer will cease to work.

Step 2: DHCP

Warning:  If you are new to networking, keep in mind that you should be really careful while you are testing this.  If you accidentally turn on DHCP for your active network connection, other people in your household trying to use the internet will be sad.  Don’t make them sad.


In order to have test computers autoconfig, they need DHCP.  For this I referenced the 2nd and 3rd links listed in the references.

First I made a backup of my /etc/bootpd.plist file

`sudo cp /etc/bootpd.plist /etc/bootpd.plist.bak`

Then I had to make some changes to it to turn DHCP on and select the settings that would work for my environment.  The krypted article has a longer list of keys that you can use.  I want to get DNS from upstream so I only want to have DHCP distribute IP addresses, set a subnet mask, and set the router.  Mine is below, changes I made are in blue.  If you want to have your downstream machines use DNS servers other than what your host connection is using, you can add those keys.

en3 is my thunderbolt ethernet adapter, which I configured manually with the below settings.

If you are someone who has RJ45 jacks in your house, you really don’t want to plug this into them at this point, nor do you want to plug it in at work once you go back.  See above note about people being sad.  Once back at work, it may be your network admins.


<img width="780" alt="image1" src="https://user-images.githubusercontent.com/5026676/173693342-9af93d15-ed8e-4461-87c5-637af310aada.png">

192.168.33.1 what we want the clients to use as their router value, and it is set with the `<dhcp_router>` key

***

    <?xml version="1.0" encoding="UTF-8"?>
    <!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
    <plist version="1.0">
    <dict>
        <key>bootp_enabled</key>
            <false/>
        <key>detect_other_dhcp_server</key>
            <integer>1</integer>
        <key>dhcp_enabled</key>
            <array>
                <string>en3</string>
            </array>
        <key>reply_threshold_seconds</key>
            <integer>0</integer>
        <key>Subnets</key>
            <array>
            <dict>
                <key>allocate</key>
                    <true/>
                <key>dhcp_router</key>
                    <string>192.168.33.1</string>
                <key>lease_max</key>
                    <integer>86400</integer>
                <key>lease_min</key>
                    <integer>86400</integer>
                <key>name</key>
                    <string>192.168.33</string>
                <key>net_address</key>
                    <string>192.168.33.0</string>
                <key>net_mask</key>
                    <string>255.255.255.0</string>
                <key>net_range</key>
                <array>
                    <string>192.168.33.2</string>
                    <string>192.168.33.254</string>
                </array>
            </dict>
            </array>
            <key>dhcp_ignore_client_identifier</key>
                <true/>
            <key>use_server_config_for_dhcp_options</key>
                <false/>
    </dict>
    </plist>


You can really pick whatever you want for your IPs so long as they are on the list of private IPs:

`10.0.0.0/8 IP addresses: 10.0.0.0 – 10.255.255.255`

`172.16.0.0/12 IP addresses: 172.16.0.0 – 172.31.255.255`

`192.168.0.0/16 IP addresses: 192.168.0.0 – 192.168.255.255`

I would recommend picking a set completely different from whatever your home network is to avoid confusion.  (My home network uses a 10.0.0.0/8 address)  I’m only going to connect one at a time, so I really could tell it to assign .2 to .3 and that would probably be fine too.

Once you’ve saved your modified bootpd.plist (use your preferred graphical or commandline editor) it’s time to turn it on (it won’t actually get you anywhere yet, but at least you can see if you are assigning addresses).

`sudo /bin/launchctl load -w /System/Library/LaunchDaemons/bootps.plist`

To turn off dhcp, you can issue the following command: (we’ll make this easier later)

`sudo /bin/launchctl unload -w /System/Library/LaunchDaemons/bootps.plist`

Step 3: Port Forwarding

This will go away after a restart for now, (I plan to script this for a more streamlined setup, but honestly I don’t want this running by default, I hope I won’t have to use this setup for long)

`sudo sysctl -w net.inet.ip.forwarding=1`

For this we need to edit another file (/etc/pf.conf) and start another service (using pfctl)

`nat on utun1 from en3:network to any -> (utun1)`

Is what I added to my pf.conf.  I ended up commenting out the default stuff in there as I got an error about the rules being in the wrong order when enabling, and I didn’t seem to run into any adverse effects by not having them in there.  Less is more. 

To turn this on execute this command:

`sudo pfctl -e -f /etc/pf.conf`

To disable use this one:

`sudo pfctl -d`

Step 4:

Let’s try it!  

Turn on DHCP, and then Turn on Port forwarding.  Connect up your test mac, see if it gets an address, and see if you can access internal resources and external resources.

If so, great!  Skip to step 5.  If not, Let’s move on to step 4, troubleshooting.

Step 4: Well why didn’t that work?

When I first turned this on, I was getting an IP and DNS was pulling internal DNS servers, but I couldn’t even do an nslookup or a traceroute to get to any pages.  (I had forgotten to configure the dhcp_router key and realized that I was getting an IP address but it wasn’t going anywhere, whoops) OK, I already solved that problem, but I still wasn’t able to load a webpage or access any internal resources.  Pinging was timing out and I wasn’t getting anywhere past my main laptop.

I turned off DHCP and pf, replaced utun1 with en0 in pf.conf and disconnected from VPN.  I then relaunched those services and tried again.  Everything worked!  Great.  So it’s the VPN.  

After initially giving cisco the side eye I poked around a bit and found the openconnect project

Hooray, there’s a homebrew installer.  

`brew install openconnect`

That was easy, but will it work.

It does… with a bit of goofiness.  I will play around more with these settings, but it can handle the two factor, it just fails the first time and then prompts for a password, and then another password and if you put them in in the right order it does connect!  Neato.  I was adding my username, but since it was failing the first time anyway I just didn’t bother

`sudo openconnect --passwd-on-stdin <vpnaddress.org.tld>`

There are a lot of options and this will vary with your VPN settings

I connected, verified I could access onsite resources and turned DHCP and PF back on and victory!

Note: openconnect will disconnect cleanly with ctrl+c, Initially I just sacrificed a terminal window to it, it has a background flag, and I will probably explore that later

Step 5:  Let’s make this a bit less clunky shall we?

So we want to have a good way to quickly and easily turn on internet sharing and turn it off.  Depending on your intended use you may want to handle this differently, but I want a reboot to result in “let’s pretend this never happened”.

So to sum up, to turn this on we need to:
Turn on port forwarding
Manually configure the interface intended for sharing with the intended settings
Turn on DHCP
Turn on the packet filter and connect the intended interface to the intended connection

To turn it off we need to:
Turn off the packet filter
Turn off DHCP
Turn the sharing interface back to DHCP
Turn off port forwarding.

We could also include connecting and disconnecting the VPN with those steps, but I’m content to do that separately.  

Time for a script!

After getting everything into github I was unable to run the script with:

`./toggleSharing.bash`
`unable to execute ./toggleSharing.bash: Operation not permitted`

Turns out it had gotten a quarantine flag (thanks macOS)

`xattr -d com.apple.quarantine toggleSharing.bash`

And now it runs again!


Resources:

https://brew.sh/

https://www.swissns.ch/site/2014/05/running-mac-os-xs-built-in-dhcp-server/

https://krypted.com/mac-os-x/replace-macos-server-dhcp-service-built-macos-dhcp-service/

https://www.xarg.org/2017/07/set-up-internet-sharing-on-mac-osx-using-command-line-tools/

https://murusfirewall.com/Documentation/OS%20X%20PF%20Manual.pdf

https://github.com/openconnect

https://gist.github.com/alirezaomidi/9eeea3aa0a0a5a3404ea82f12741a475