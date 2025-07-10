Mirabox devices are often rebranded and sold with different names.

If you have device with the same layout, consider contributing support for it. If you have another device, you can fork this plugin following [this guide](https://github.com/4ndv/mirajazz/wiki/Checklist-for-forking-my-existing-plugins).

Here's the quick guide on how to do so:

1. Figure out the USB Vendor and Product ID using `lsusb` e.g.: `Bus 003 Device 014: ID 1500:3001 Ellisys HOTSPOTEKUSB HID DEMO`
2. Add your device to `40-opendeck-akp03.rules` (you need to add a total of four new entries)
3. Adjust `mapping.rs` for the new hardware
    1. Add new entry to the `Kind` enum
    2. Add the `VID` (Vendor ID, if not exists) and `PID` (Product ID) constants
    3. Add a new `QUERY` for your device and append it to the `QUERIES` array
    4. Add a new match arm in `Kind#from_vid_pid`
    5. Add a human readable name for your device in `Kind#human_name`
    6. Assign correct `image_format` match arm. Try one and see if it needs rotating.
    7. Newer devices also would require `Kind#supports_both_states` entry
5. Build the plugin as described in `README.md`
6. Test if everything works and open a pull request