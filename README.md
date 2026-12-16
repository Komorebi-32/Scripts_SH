# Scripts_SH

## Description

Small Bash scripts that automate two daily tasks on my Ubuntu desktop (GNOME): connecting a Bluetooth headset, and switching the night light on or off. The messages are in French.

| Script | What it does |
|---|---|
| `casque.sh` | Turns Bluetooth on, scans for the headset for up to 30 seconds, pairs it if needed, then connects it |
| `casque_sans_scan.sh` | Same goal without the scan: opens the GNOME Bluetooth settings to detect the device, and continues when you close the window |
| `casque_open_param_BT.sh` | Same as above, but opens the settings in the background so the script continues by itself |
| `night-light-on.sh` | Turns the GNOME night light on |
| `night-light-off.sh` | Turns the GNOME night light off |

## Instructions

You need Linux with Bash. The headset scripts use `bluetoothctl` (BlueZ), and the others use `gsettings` (GNOME).

```bash
git clone https://github.com/Komorebi-32/Scripts_SH.git
cd Scripts_SH
chmod +x *.sh
./night-light-on.sh
```

Before using a headset script, replace the `MAC` variable at the top with the address of your own device. `bluetoothctl devices` lists the known addresses.

## Resources

- [Bash reference manual](https://www.gnu.org/software/bash/manual/bash.html)
- [BlueZ, the Linux Bluetooth stack](https://www.bluez.org/)

## License

[GPL-3.0](LICENSE)
