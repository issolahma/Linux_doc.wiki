### KEY

Live key print: `sudo showkey -k`
|KEY|NUM|
|--|--|
|_Mic key_|_248_|
|Mute key|113|
|Volume down key|114|
|Volume up key|115|

### HWINFO
```bash
  I: Bus=0000 Vendor=0000 Product=0000 Version=0000
  N: Name="HD-Audio Generic Mic"
  P: Phys=ALSA
  S: Sysfs=/devices/pci0000:00/0000:00:08.1/0000:05:00.6/sound/card1/input27
  U: Uniq=
  H: Handlers=event14 
  B: PROP=0
  B: EV=21
  B: SW=10
-----
  I: Bus=0010 Vendor=001f Product=0001 Version=0100
  N: Name="PC Speaker"
  P: Phys=isa0061/input0
  S: Sysfs=/devices/platform/pcspkr/input/input9
  U: Uniq=
  H: Handlers=kbd event8 
  B: PROP=0
  B: EV=40001
  B: SND=6
```

### PATH
```bash
ls -la /sys/devices/platform/thinkpad_acpi/leds/platform\:\:micmute/
total 0
drwxr-xr-x  3 root root    0 oct 14 15:00 .
drwxr-xr-x 10 root root    0 oct  8 17:56 ..
-rw-r--r--  1 root root 4096 oct 14 21:13 brightness
lrwxrwxrwx  1 root root    0 oct 14 21:13 device -> ../../../thinkpad_acpi
-r--r--r--  1 root root 4096 oct 14 21:13 max_brightness
drwxr-xr-x  2 root root    0 oct 14 21:13 power
lrwxrwxrwx  1 root root    0 oct 14 21:13 subsystem -> ../../../../../class/leds
-rw-r--r--  1 root root    0 oct 14 15:00 trigger
-rw-r--r--  1 root root 4096 oct 14 21:13 uevent
```