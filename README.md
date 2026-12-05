# samsung-galaxybook — Samsung Odyssey support

A fork of the in-kernel `samsung-galaxybook` driver adding **Samsung
Odyssey** (e.g. NP850XBD) **Beast Mode** support.

The Odyssey shares the SCAI ACPI device (`_HID SAM0426`) and most of its
protocol with the Galaxy Book — keyboard backlight, battery charge
threshold, firmware attributes and hotkeys are already covered by the
upstream driver. What the upstream driver does not know is the Odyssey's
performance mode: a simple on/off switch driven by its own GUID
(`cb923a9e-87e4-407a-a84e-94d993edaacc`). This fork detects which protocol
the firmware speaks and uses the correct one.

## What it adds

```
drivers/platform/x86/samsung-galaxybook.c (upstream v7.2)

 + struct samsung_galaxybook:       bool odyssey_beast
 + guid_t odyssey_beast_guid        (GAME protocol, FNCN 0x50)
 + odyssey_beast_acpi_get()/set()   SUBN 1 = on, 2 = off, 3 = read (IOB0)
 + galaxybook_platform_profile_init()   fallback to GAME when the Galaxy
                                    Book GUID does not answer
 + galaxybook_platform_profile_{get,set,probe}()   Odyssey branch
 + ACPI notify 0x56                Odyssey Beast Mode hotkey (Fn+F11):
                                    toggles the mode and notifies the
                                    platform-profile consumers
```

## GNOME integration

- **Power Mode** (Settings → Power): `Performance` = Beast Mode (power
  button LED turns blue, the firmware applies the aggressive fan curve).
  Requires AC power, as on Windows; the EC refuses on battery.
- **Keyboard backlight**: Quick Settings slider (LED class, upstream).
- **Battery charge limit**: Settings → Power
  (`charge_control_end_threshold`, upstream).
- **Firmware attributes**: USB charging, power-on-lid-open, block
  recording (upstream).
- **Fn+F11**: toggles Beast Mode (ACPI notify 0x56).

## Build and install

```sh
make KDIR=/usr/src/kernels/$(uname -r)
sudo insmod samsung-galaxybook.ko
```

Installed to `/usr/lib/modules/$(uname -r)/extra/`, the module replaces the
in-tree one of the same name (modprobe prefers `extra/`). The module is
autoloaded by its `acpi*:SAM0426:*` alias.

## Notes

- Enabling Beast Mode triggers an SMI (`GSSM 0xF5`) that also sends a
  platform request to the NVIDIA GPU. The proprietary NVIDIA driver logs
  `NVRM ... Invalid data` for it on some versions; the request itself is
  delivered.
- Fan RPM telemetry (`CFSP`) reads 0 on units whose fan tachometer is not
  wired to the EC.
- Beast Mode increases power draw; the EC ignores the command on battery.

## License

GPL-2.0-or-later (see [LICENSE](LICENSE)), inherited from the upstream
`samsung-galaxybook` driver this fork is derived from.
