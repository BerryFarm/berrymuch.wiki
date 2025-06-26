
# PPS Filesystem Hacking

---

## Persistent Publish/Subscribe (PPS) Overview

The QNX Persistent Publish/Subscribe (PPS) service is a lightweight, extensible service providing persistence across reboots, designed for embedded systems. It enables asynchronous communication between loosely connected processes via publish/subscribe objects, which are accessible as files in a special filesystem.

- **Publishers:** Open a PPS object and write data.
- **Subscribers:** Open the same PPS object and read updates.
- **Persistence:** Objects are stored in memory and saved to persistent storage (default: `/var/pps`), making data available after reboots.

---

## Example: Accessing PPS Files

### Battery Status Example

```
cat /pps/system/BattMgr/status

battery_level::78
charging::yes
```

### Set Vibrator Strength

To set the vibrator strength, use the following command:

```bash
echo "command::vibrate\nintensity::40" >> /pps/services/vibrator
```

This will send a vibration command with intensity 40.

### Send a Vibration

To send a vibration with specific duration and intensity, use:

```bash
echo "command::vibrate\nduration:n:5000\nintensity:n:75" >> /pps/services/vibrator
```

This will send a vibration command with a duration of 5000 milliseconds and intensity 75.


## Exploring PPS Permissions

### Find all PPS files and check permissions
```
find /pps -type f 2> /dev/null | tee /var/tmp/pps | wc -l
```
---
### Check writable files
```
for f in $(cat /var/tmp/pps); do
touch $f 2> /dev/null && echo $f;
done | tee /var/tmp/pps-rw | wc -l
```
---
### Check readable files
```
for f in $(cat /var/tmp/pps); do
cat $f > /dev/null 2>&1 && echo $f;
done | tee /var/tmp/pps-ro | wc -l
```

---

## PPS Persistence and Filesystem Details

- **Default persistence directory:** `/var/pps`
- **PPS object `/pps/foo/bar` is stored as `/var/pps/foo/bar`**
- **Persistence is limited by the underlying filesystem’s path and filename length, and nesting limits (e.g., NFS max nesting: 15 levels)**
- **Objects are loaded on first access (open/readdir)**
- **Force save with `fsync()` on the object file descriptor**

---

## Practical Use Cases

- **Backlight and Screen Controls:**  
  Use PPS to control hardware features, if exposed by the system.
- **Custom Hardware Interfaces:**  
  Expose custom hardware status or control points via PPS.

---

## Additional Resources

- **PPS Objects Reference:**  
  [PPS Objects Reference PDF](http://support7.qnx.com/download/download/26319/PPS_Objects_Reference.pdf)
- **QNX PPS Developer's Guide:**  
  [QNX PPS Developer's Guide](http://www.qnx.com/developers/docs/6.5.0/index.jsp?topic=%2Fcom.qnx.doc.neutrino_pps%2Fpps.html)


**Last updated:**  
*sw7ft* and contributors, 2023 (BerryFarm/berrymuch)[issues #74, #75].  
Page based on I. Rubel, 2019-12-21, and QNX documentation.