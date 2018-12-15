Since version 0.4.6, it's possible to use RetroArch installed on phone as additional gamepad with SC Controller.

⚠️ Warning: There is no security in Remote RetroPad protocol. When enabled, anyone on same network as you can connect and control whatever is current profile allowing. That's why is this option is disabled by default.

### Enabling in SC Controller

To enable this option in SC Controller, go to Settings -> Controllers -> and check _Enable Remote RetroPad protocol support_.

![Settings Dialog](https://i.imgur.com/OEPrGys.png)


⚠️ You may want to disable _Enable Remote RetroPad protocol support_ when you are done playing, especially if you are often moving between public networks.

### Configuring RetroArch

- Start [RetroArch](https://play.google.com/store/apps/details?id=com.retroarch) normally
- From main menu enter _Load Core_ and choose _Start Remote RetroPad_ (this core should be pre-installed).
- Click RetroArch button on top
- Enter _Quick Menu_, scroll down to _Options_
- Enter IP address of machine you are connecting to. Leave default value (55400) for port
    - You can use `/sbin/ifconfig` in terminal to determine your IP address
- Leave menu and try pressing some buttons. You may need to exit RetroArch and start it again to apply configuration.

![Above text, in images](https://i.imgur.com/c6zIjZw.png)

To disconnect RetroPad, chose _Turn Off Controller_ from OSD or in SC Controller window.

RetroArch doesn't have Steam/Guide/C button, but you can emulate it by pressing start+select at once.