# Recommended Platforms

The MIDI bridge will run under any recent Linux distribution on a
variety of architectures.  A desktop machine will serve well for
testing and coding, while a small single-board system is most
practical for live performance. Code is tested on Raspberry Pi (B) and
Beaglebone Green.  The USB subsystem on RPi appears to have some
latency issues, so the Beaglebone would be the recommended choice.

# Required Skills

At a minimum you must be able to:

  + Use an 'ssh' client to obtain a command line session on a remote
    machine

  + Use a text editor to make changes to a couple of configuration files.

  + Make use of Google to locate solutions for generic operating
    system problems that I may not cover in this document

This project is stable and functional, but may not be suitable for the non-technical
or complete Linux newbies.

# Singleboard Computer Setup

## Write System to SD Card

### Beaglebone:

Download:

https://debian.beagleboard.org/images/bone-debian-8.4-lxqt-4gb-armhf-2016-05-13-4gb.img.xz

Then follow directions here:

https://beagleboard.org/getting-started#update

The official instructions want you to boot the BBG by connecting as a
USB slave device to a PC. I don't know anything about this approach
and won't address it.  The only sane way I can make these instructions
generic is to treat the device as Just Another Linux Machine.

  + Plug an ethernet cable into the board

  + Insert the SD card

  + Hold down the 'reset' button while plugging a source of USB power
    into the small port (an old cell phone charger works fine).
    Release the reset button when you see the power LED (far side of
    the ethernet port from reset) light up.

  + Log in to your router and find the IP address for the Beaglebone
    (all home routers I'm aware of have the ability to show you IP
    addresses and names for DHCP clients like the BB).

  + From your PC or Mac, log in to the BB:
```
hirsch@z87:~$ ssh root@192.168.245.105
Debian GNU/Linux 8

BeagleBoard.org Debian Image 2016-05-13

Support/FAQ: http://elinux.org/Beagleboard:BeagleBoneBlack_Debian

default username:password is [debian:temppwd]

Last login: Thu Jun 23 15:47:53 2016 from 192.168.245.27
root@beaglebone:~# 
```

Take this opportunity to fix a couple of annoyances in the BB configuration.

  + Disable sshd reverse DNS to fix very slow login. Edit /etc/ssh/sshd_config
    and add these lines at the end.
```
UseDNS no
GSSAPIAuthentication no
```

  + Prevent logs from filling with error messages when running in a 
    commandline only environment.  Edit /etc/rsyslog.d and comment out
    these lines.
```
#daemon.*;mail.*;\
#       news.err;\
#       *.=debug;*.=info;\
#       *.=notice;*.=warn       |/dev/xconsole
```

  + Enable power-down on button push. The BB manual claims that you can safely
    power off by holding the on/off button on the computer.  This does seem to
    work, but it immediately powers up after you release the button.  Answer
    is to install acpid.  A single momentary press will shutdown the system.
```
$ apt-get install acpid
```

Note: There will still be a couple of LEDs on after the system shuts off, but 
once the flashing stops it's safet to remove the power.

### RaspberryPi

Go to this page and download Raspbian Jessie Lite:

https://www.raspberrypi.org/downloads/raspbian/

Then follow the instructions here to write to SD:

https://www.raspberrypi.org/documentation/installation/installing-images/README.md

  + Plug an ethernet cable into the board
  + Insert the SD card
  + Apply power to the board

  + Log in to your router and find the IP address (all home routers
    I'm aware of have the ability to show you IP addresses and names
    for DHCP clients like the BB).

  + From your PC or Mac, log in to the BB:
```
$ ssh pi@192.168.245.105
  passwd: raspberry
$ sudo su -
$ 
```

  + Force USB to "full" speed (aka USB 1.1).  Edit the file
  ```/boot/cmdline.txt``` and add the text underlined below.
```
(some entries omitted)... rootwait dwc_otg.speed=1
                                   ---------------
```

  + Reboot the computer and login in again as root:
```
$ reboot
...
```

## Initial Setup

  + Setup a non-privileged account for yourself. NEVER run routinely
  as the root user.  You will come to regret this sooner than later.

```
$ useradd -m -s /bin/bash steven
$ passwd steven
  new password: xxxxxx
  enter again: xxxxxx
```
  + Install some required packages:
```
$ apt-get update
$ apt-get install libasound2 
$ apt-get install librtmidi-dev 
$ apt-get install libusb-1.0-0-dev 
$ apt-get install git 
$ apt-get install g++ 
$ apt-get install at  

$ apt-get install libjack0 (Debian Precise)
# or
$ apt-get install libjackQ (Debian Jessie)

$ apt-get install python3 python3-dev
$ apt-get install python3-pip

# Now install Python USB and MIDI support using pip3:

$ pip3 install pyusb
$ pip3 install python-rtmidi
$ pip3 install mido
```
  + Log out as root and back in under your new account name:
```
$ ssh steven@192.168.245.105
```

### Clone and Install MIDI Bridge

  + While logged as your new account, download the MIDI
    bridge.

```
$ git clone https://github.com/snhirsch/katana-midi-bridge.git
```

You will need to customize two files for your environment.

  + Gather the id values for your controller by monitoring the
    system logs.
```
$ sudo tail -f /var/log/syslog
```
  + Plug your MIDI/USB adapter into one of the USB ports and watch the
    output.  Note down what you see for 'idVendor' and 'idProduct' (this
    example is for my MidiSport 1x1.  It will be different for other 
    controllers):

```
Jun 25 16:14:12 beaglebone kernel: [  597.073151] usb 1-1.2: New USB device found, idVendor=0763, idProduct=0160
                                                                                            ----            ----
Jun 25 16:14:12 beaglebone kernel: [  597.080272] usb 1-1.2: New USB device strings: Mfr=1, Product=2, SerialNumber=
Jun 25 16:14:12 beaglebone kernel: [  597.087828] usb 1-1.2: Product: USB MS1x1 MIDI Interface
Jun 25 16:14:12 beaglebone kernel: [  597.093299] usb 1-1.2: Manufacturer: M-Audio
```
  + Edit the file ```60-controller.rules``` and set these properties based
    on the id numbers in the log entry.  Do not change anything else
    in the file!
```
ACTION=="add|change", SUBSYSTEM=="usb", ATTRS{idVendor}=="0763", ATTRS{idProduct}=="0160" (more..)
                                                          ----                      ----
ACTION=="remove", ENV{ID_VENDOR_ID}=="0763", ENV{ID_MODEL_ID}=="0160" (more...)
                                      ----                      ----
```

  + Now, plug the Katana amplifier in and gather the same information
  (the product id will vary for the different models - if I can
  determine the values for all Katanas the need for this step will go
  away) 
```
Dec 26 11:09:07 beaglebone kernel: [171317.294175] usb 1-1.2: New USB device found, idVendor=0582, idProduct=01d8
                                                                                             ----            ----
Dec 26 11:09:07 beaglebone kernel: [171317.294216] usb 1-1.2: New USB device strings: Mfr=1, Product=2, SerialNumber=0
Dec 26 11:09:07 beaglebone kernel: [171317.294246] usb 1-1.2: Product: KATANA
Dec 26 11:09:07 beaglebone kernel: [171317.294275] usb 1-1.2: Manufacturer: BOSS
```
  + Edit the file ```50-katana.rules``` and set the properties in the
  same manner.  Again, do not change ANYTHING else in the file.

  + With both devices connected, gather information on the ALSA Sound
  MIDI interfaces. Use the utility supplied with the bridge:
```
$ ./show_interfaces 
Output Ports

KATANA:KATANA MIDI 1 20:0
------        ------                
KATANA:KATANA MIDI 2 20:1
KATANA:KATANA MIDI 3 20:2
Midi Through:Midi Through Port-0 14:0
USB MS1x1 MIDI Interface:USB MS1x1 MIDI Interface MIDI 1 16:0

Input Ports

KATANA:KATANA MIDI 1 20:0
KATANA:KATANA MIDI 2 20:1
KATANA:KATANA MIDI 3 20:2
Midi Through:Midi Through Port-0 14:0
USB MS1x1 MIDI Interface:USB MS1x1 MIDI Interface MIDI 1 16:0
    -----                                         ------
```
  + The exact names and numbering may be different, but the goal is to
  give the bridge enough information to reliably find the devices when
  they are connected.  The device numbers CAN AND WILL CHANGE, so they
  are not a robust way to identify the amp or interface. In general,
  you need a distinctive substring from the name before the first
  colon plus the last 'MIDI x' value on the line.

  + Edit the file ```katana_bridge_start``` as follows (do not change
    any other settings in the file).  You will find defaults in this
    file that are correct only for my environment. 
```
####### Start User Edits #########

# Controller USB parms
control_vid = 0x0763     <--- These are the same numbers you put in
control_pid = 0x0160          the 60-controller.rules file

# Controller MIDI device
control_midi_tokens = ( 'MS1x1', 'MIDI 1' ) <--- As discussed above

# MIDI listen channel
control_midi_channel = 2  <--- This is up to you

# Katana USB parms - NOTE: Leave the '0x0000' as is!
katana_vid = 0x0582       <--- Same numbers used above for amp
katana_pids = ( 0x01d8, 0x0000 )

katana_midi_tokens = ( 'KATANA', 'MIDI 1' ) <--- Id strings
katana_midi_channel = 1  <--- Default listen channel for amp

######## End User Edits ##########
```

  + Exit log monitoring with Ctrl-C. Leave the controller connected.


  + Install the application:
```
$ sudo install.sh
```

You now are ready to try running.

  + Connect your MIDI controller and the Katana amplifier to the
    single-board computer (you will have to use a USB hub if running
    on a Beaglebone Green).

  + If everything has gone well, you will see the katana-midi bridge
    process running:
```
$ ps ax | grep katana
18350 ?        SNl    0:06 /usr/bin/python3 /usr/local/bin/katana_bridge_app ....
...

```

  + You should now be able to control the amplifier by sending the
    appropriate messages from your controller.

If either device is disconnected, the bridge program will be
automatically shut down.  It restarts when both devices are detected
again. This should allow graceful recovery when a device disappears
due to loss of power or a yanked cable.

### Troubleshooting

At this early stage I have no hard and fast procedures for
troubleshooting.  Please open a GitHub issue on this project and I'll
try to assist as time permits.

