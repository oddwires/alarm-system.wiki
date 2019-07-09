# Connecting Chrome debug tools to Node session running on the Raspberry Pi:
On the Raspberry Pi...
### Kill the existing node session...<br>
     sudo service homebridge stop<br>
     sudo killall nodejs

### Start a debug node session...
     cd /Downloads/HAP-NodeJS<br>
     sudo node --inspect=0.0.0.0:9229 BridgedCore.js

### On the remote ( Chrome ) device...
     Open chrome session<br>
     Browse to [chrome://inspect/]('https://chrome://inspect/')

<a href="chrome://inspect/" target="_blank">chrome://inspect/</a>

[chrome://inspect/](chrome://inspect/#devices "chrome:inspect")