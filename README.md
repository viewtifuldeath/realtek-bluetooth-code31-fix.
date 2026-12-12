# Realtek USB Bluetooth Adapter — Windows Code 31 Fix

**Hardware ID:** `USB\VID_0BDA&PID_A728`

**Attribution:** VD

**License:** [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/)

## What worked in one Windows 11 case

Windows detected the adapter but initialization failed with Code 31 using both Realtek and Microsoft generic drivers. Disabling the built-in Intel Wireless Bluetooth radio and restarting the external adapter allowed the Microsoft generic adapter to initialize. Re-enabling Intel Bluetooth reproduced Code 31. This is a reported workaround, not a universal fix; the underlying mechanism was not proven.

## Safe troubleshooting steps

1. Have a wired keyboard and mouse or independent USB receiver ready. Disabling Bluetooth can disconnect peripherals.
2. Open Device Manager (Win + X → Device Manager).
3. Under Bluetooth, confirm both Intel Wireless Bluetooth and the external Realtek/Generic Bluetooth Adapter are present.
4. Right-click Intel Wireless Bluetooth and choose Disable device. Do not uninstall it or disable unrelated hardware.
5. Unplug and reconnect the external adapter, or disable and re-enable only that adapter in Device Manager.
6. Open the external adapter Properties → General and verify that Windows reports the device is working properly.
7. Test discovery and pairing in Settings → Bluetooth & devices.

**Rollback:** Unplug the external adapter and re-enable Intel Wireless Bluetooth if the workaround does not help.

## Limitations

Adapter initialization and recurrence of Code 31 were observed. Controller input and persistence after reboot were not verified. No firmware flashing, registry editing or disabling Windows security protections is required.

## Sharing

Free to copy, adapt and redistribute under CC0 1.0 Universal. Provided as-is, without warranty.

— **VD**
