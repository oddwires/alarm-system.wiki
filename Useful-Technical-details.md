# Connecting Chrome debug tools to Node session running on the Raspberry Pi:
On the Raspberry Pi...
### Kill the existing node session...
     sudo service homebridge stop<br>
     sudo killall nodejs

### Start a debug node session...
     cd /Downloads/HAP-NodeJS
     sudo node --inspect=0.0.0.0:9229 BridgedCore.js

### On the remote ( Chrome ) device...
     Open chrome session<br>
     Browse to chrome://inspect/
     Click on 'open dedicated dev tools for node'
     Add <IP address of the Raspberry Pi>:<Port 9229> e.g. 192.168.1.100:9229

After a few seconds, the Raspberry Pi node session should appear under 'Remote Target'

# Running the Alarm service as a console app...
tbd

# Running the HomeBridge service as a console app...
tbd

# Partitioning the SD card...
Copy new image on SD card.
Boot on Raspberry Pi - image now fills entire disk
Shutdown Raspberry Pi

On laptop...
Map SD card to VM Debian device ( Use Gnome Desktop, Power off, configure SD card as IDE disk )
Start Debian VM
Run GPARTED
Select SD card
Resize (shrink) partition to 4096 MB
Check partition ( required to set START and END points correctly )

Create new Extended partition
Create new Logical partition - ext4

Move back to Rasp Pi

sudo mkdir -p /mnt/media
sudo mount -o defaults /dev/mmcblk0p5 /mnt/media ( temp mount )

Permanent mount...
sudo blkid - then record the PARTUUID info

sudo nano /etc/fstab

PARTUUID=a92c34c6-05 /mnt/media ext4 defaults 0 2

Reboot
df -h ( Check if disk available )

Edit /etc/samba/smb.conf to create new data share


