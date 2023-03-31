## Set Programme in auto start 

  `sudo nano /etc/rc.local`
  Add the code   `sudo python3 /home/pi/motion/app.py`
   https://www.dexterindustries.com/howto/run-a-program-on-your-raspberry-pi-at-startup/
  

## Hide the crusor 
1. Install Unclutter
Log in to your Raspberry Pi via SSH - or open terminal directly on the Pi. Then install Unclutter, like this:

`sudo apt-get install unclutter`

2. Edit LXDE Autostart Script
Next we need to edit the LXDE Autostart script - for us this means running:
`nano ~/.config/lxsession/LXDE-pi/autostart`

3. Turn the Cursor Off
Finally you need to add this line to the autostart script:
`@unclutter -idle 0`
Press ctrl+X and then hit Y to save your changes.

`sudo sed -i -- "s/#xserver-command=X/xserver-command=X -nocursor/" /etc/lightdm/lightdm.conf`
4. Reboot
Finally, reboot your Pi using:
`sudo reboot`
https://jackbarber.co.uk/blog/2017-02-16-hide-raspberry-pi-mouse-cursor-in-raspbian-kiosk

## Hide the status bar 
Edit the configuration file of the panel :
`sudo nano /home/pi/.config/lxpanel/LXDE-pi/panels/panel`

Change the 
 `height = 0 `
 `width = 0 ` 


