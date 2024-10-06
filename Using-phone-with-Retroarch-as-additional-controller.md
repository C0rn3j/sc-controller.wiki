Since version 0.4.6, it is possible to use RetroArch installed on phone as an additional gamepad in SC Controller.

⚠️ Warning: There is no security in the Remote RetroPad protocol. When enabled, anyone on the same network as you can connect and control whatever the current profile allows. That is why is this option is disabled by default.

### Enabling in SC Controller

To enable this option in SC Controller, go to Settings -> Controllers -> and check _Enable Remote RetroPad protocol support_.

![Settings Dialog](https://i.imgur.com/OEPrGys.png)


⚠️ You may want to disable _Enable Remote RetroPad protocol support_ when you are done playing, especially if you are often moving between public networks.

### Configuring RetroArch

- Start [RetroArch](https://play.google.com/store/apps/details?id=com.retroarch) normally
- From the main menu, enter _Load Core_ and choose _Start Remote RetroPad_ - this core should be pre-installed
- Click RetroArch button on top
- Enter _Quick Menu_, scroll down to _Options_
- Enter the IP address of the machine you are connecting to. Leave the default value (55400) for the port<br>
  You can use `/sbin/ip a` in a terminal to determine your IP address
- Leave the menu and try pressing some buttons.<br>
  You may need to exit RetroArch and start it again to apply the configuration

![Above text, in images](https://i.imgur.com/c6zIjZw.png)

To disconnect RetroPad, choose _Turn Off Controller_ from OSD or in SC Controller window.

RetroArch doesn't have Steam/Guide/C button, but you can emulate it by pressing START+SELECT at the same time.
