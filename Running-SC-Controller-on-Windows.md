# Below is mostly-original Wiki page from the forked repo, that info only pertains to the scrapped rewrite of SCC in C, see https://github.com/C0rn3j/sc-controller/issues/44, Windows is not supported

---

SC Controller on Windows is work-in-progress, so don't expect to have all (or even most) of the features.

What works:
- Wired and wireless (is both BT+Dongle supposed to work? TODO) Steam Controller (without Steam)
- Mouse and keyboard emulation
- Gamepad emulation - on Windows 10, all windows application can see Steam controller as xinput-compatible gamepad.<br>
  On Windows 7, DS4 gamepad is emulated instead.
- GUI (same as Linux version uses) with most of its features.
- Basic on-screen menu to switch between profiles.

#### Install ViGEM

Install [latest release of ViGEMBus](https://github.com/ViGEm/ViGEmBus/releases/latest) before running SC Controller. If you are using GloSC, you most likely already have ViGEM installed. This is not strictly necessary, but gamepad emulation depends on it. Without ViGEM, you can use SC Controller as keyboard and mouse emulator.

#### How to run

- Grab zip from [latest pre-release](https://github.com/C0rn3j/sc-controller/releases) and extract it somewhere.
- Navigate to extracted directory and run `sc-controller.exe`
- After few seconds, menu icon (![menu_icon](https://user-images.githubusercontent.com/1282500/56468897-c6534880-6432-11e9-8978-036b6d581e55.png)) in top-left corner should turn green to signalize that emulation is now enabled.
- Try pressing some buttons or moving mouse with right touchpad.

#### Running without GUI

There are two big parts of SC Controller - daemon and GUI. Daemon is what does actual work, and GUI runs it on background, while giving you interface to click on. When something goes wrong, you may want to run daemon directly and see errors and messages it prints to console.

- Make sure daemon is not already running - check for process named `scc-daemon.exe` in task manager. If it's there, end it.
- Navigate to directory where SC Controller is extracted and double-click `scc-daemon.exe`
- Console window should popup, displaying all logs and error messages.
