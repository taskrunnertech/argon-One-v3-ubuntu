To cativate Fan and power button of Argon one v3 you need to run some scripts from Argon but the scripts are available for only Pi os :
```
https://download.argon40.com/argon-eeprom.sh | bash
https://download.argon40.com/argon1.sh
```

I changed these 2 files for using them on ubuntu server

1: Configure the EEPROM setting to optimize power and boot from NVMe
```
cd /tmp/
https://raw.githubusercontent.com/taskrunnertech/argon-One-v3-ubuntu/refs/heads/main/argon-eeprom.sh
chmod a+x argon-eeprom.sh
sudo ./argon-eeprom.sh
```
2: reboot
```
sudo reboot
```
3: Install the Argon Control Script and config.txt Setting
```
cd /tmp/
wget https://raw.githubusercontent.com/taskrunnertech/argon-One-v3-ubuntu/refs/heads/main/argon1.sh
chmod a+x argon1.sh
sudo ./argon1.sh
```
4: reboot
```
sudo reboot
```

The fan will start working but now you can change the config by `argon-config` command.

---

To uninstall
```
argonone-uninstall
```
