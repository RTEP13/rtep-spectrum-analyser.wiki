## Transferring files from a USB drive onto the pi

### Make a directory to mount the drive into (unless one already exists)
`cd /media`
`ls`
if this is empty or has folder which are not used titled "usb" or something similar then create a directory
`cd`
`sudo mkdir /media/usbstick`
Can call usbstick anything you like. This is the new folder you can now mount your usb drive into

### Mount the Drive
`sudo mount -t vfat -o uid=pi,gid=pi /dev/sda1 /media/usbstick`
Note sda1 is where the pi initially finds the usbdrive and we mount this into usbstick. If this doesn't work then you may need to replace "pi" with the name of your device or double check the usb drive is in sda1. Once mounted you can simply view the contents of /media/usbstick using `ls` and check it matches what you expect

### Copy the files
`cp -a /path/from path/to` 
The above is the format which the "cp" command operates. Below is an example of how you would use this to takefiles from the usb drive location we just mounted to and copy them into the home directory
`cp -a /media/usbstick ~/`
