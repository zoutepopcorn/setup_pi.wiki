
```
sudo nano /boot/config.txt

rotate=270
```

```
sudo nano /etc/X11/xorg.conf.d/99-calibration.conf 

Section "InputClass"
        Identifier      "calibration"
        MatchProduct    "ADS7846 Touchscreen"
#       Option  "Calibration"   "3936 227 268 3880"
        Option  "Calibration"   "227 3936 3880 268"
        Option  "SwapAxes"      "1"
EndSection
```