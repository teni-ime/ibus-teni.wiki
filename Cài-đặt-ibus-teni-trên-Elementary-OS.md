Phiên bản Elementary OS hiện tại không hoạt động tốt với IBus, icon ibus không hiện trên system tray.

1. Enable PPA in elementary OS Loki
```
sudo apt install software-properties-common
```

2. Install from PPA
```
sudo add-apt-repository ppa:teni-ime/ibus-teni
sudo apt-get update
sudo apt-get install ibus-teni
```

3. Deactive Gnome keyboard plugin
```
gsettings set org.gnome.settings-daemon.plugins.keyboard active false
```

4. Config IM to ibus
```
im-config
```

5. Add ibus input engine
```
ibus-setup
```

6. Enable teni engine
```
ibus engine teni
```
* Start ibus service
```
ibus-daemon -drx
```

