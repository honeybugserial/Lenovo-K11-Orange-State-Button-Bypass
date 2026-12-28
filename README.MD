# Lenovo Tab K11 (TB330XU): remove the "press power button to continue" screen

After unlocking the bootloader and rooting, the tablet stopped at a warning on every boot and wouldn't start until the power button was pressed again. This patches the bootloader (LK) so it boots without the button press.

|                               |                                                         |
|-------------------------------|---------------------------------------------------------|
| **Model**                     | TB330XU (LTE)                                           |
| **`fastboot getvar product`** | `barley_row_lte`                                        |
| **Tool**                      | [lkpatcher](https://github.com/R0rt1z2/lkpatcher) 4.3.0 |
| **Firmware build**            | `TB330XU_ROW_OPEN_USER_V5_V_ZUI_17.0.125_ST_250613`     |
| **Result**                    | Working: boots without the button press                 |


> **Warning:** this writes to the bootloader. A bad image can stop the tablet from booting. Keep your original images, and make sure mtkclient can connect to the tablet before you start.

---

## TL;DR

**Only for a TB330XU on the exact firmware build in the table above**, with the bootloader already unlocked. On any other build, patch your own images (see [Steps](#steps)).

Open a terminal in the folder with these files. Check the firmware build, which must match the table:

```
adb shell getprop ro.build.display.id
```

Reboot into fastboot:

```
adb reboot bootloader
```

Check that it's the right tablet. This must say `barley_row_lte`, otherwise stop:

```
fastboot getvar product
```

Flash both patched images:

```
fastboot flash lk_a lk_a_patched.img
fastboot flash lk_b lk_b_patched.img
```

If both say `OKAY`, reboot:

```
fastboot reboot
```

**Won't boot?** Flash `lk_a.img` and `lk_b.img` back the same way. See [Undo and recovery](#undo-and-recovery).

---

## What's going on

There are two different warnings, and only one of them needs the button.

| Warning                                                                               | Why it appears                                                                                                | Needs a button press?                |
|---------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------|--------------------------------------|
| **Orange State** ("Your device has been unlocked and can't be trusted")               | The bootloader is unlocked                                                                                    | No, it continues after a few seconds |
| **dm-verity corruption** ("Your device is corrupt... Press power button to continue") | Android's integrity check found system data that doesn't match what it expects, which is common after rooting | **Yes**                              |


**dm-verity** is the Android feature that checks system partitions for changes. When it reports a problem, the bootloader shows the second warning and waits.

**Why it matters:** Android's guidelines say a device should power off if nobody responds to that screen within 30 seconds. That probably explains the unreliable starts after the battery ran flat.

**LK (Little Kernel)** is the MediaTek bootloader that draws these screens. The wait happens before Android loads, so an app or Android setting can't skip it. LK itself has to be patched.

**What the patch doesn't do:** it doesn't relock the bootloader, remove root or repair the modified data. The Orange State message may still appear briefly.

---

## Files

| File                                                               | What it is                                                                       |
|--------------------------------------------------------------------|----------------------------------------------------------------------------------|
| `lk_a.img`, `lk_b.img`                                             | **Original** LK images copied from the tablet. Keep these, they're the way back. |
| `lk_a_patched.img`, `lk_b_patched.img`                             | Patched images that get flashed                                                  |
| `lk_a_patched.patch_report.json`, `lk_b_patched.patch_report.json` | lkpatcher's reports of what it changed                                           |
| `usb_driver_r13-windows.zip`                                       | Google USB driver, so Windows can see the tablet in fastboot                     |

**Don't flash these images on a different model or firmware build.** LK is specific to both. Copy and patch your own instead.

---

## Requirements

- Unlocked bootloader and root
- Windows PC with `adb` and `fastboot` ([platform-tools](https://developer.android.com/tools/releases/platform-tools))
- Python 3.8 or newer, and Git
- [mtkclient](https://github.com/bkerler/mtkclient), already tested with the tablet, for recovery
- USB debugging turned on
- A well-charged battery and a backup of your data

---

## Steps

### 1. Copy the current LK images

```
adb shell
su
dd if=/dev/block/by-name/lk_a of=/sdcard/lk_a.img
dd if=/dev/block/by-name/lk_b of=/sdcard/lk_b.img
exit
exit
adb pull /sdcard/lk_a.img
adb pull /sdcard/lk_b.img
```

**Why:** the patch has to be made from the exact LK on the tablet, and these copies are also the backup.

**Why two:** the tablet has two system slots, A and B, each with its own LK. Updates can switch between them, so both get patched.

### 2. Patch both images

```
python -m pip install --upgrade git+https://github.com/R0rt1z2/lkpatcher
python -m lkpatcher lk_a.img --category dm_verity -o lk_a_patched.img
python -m lkpatcher lk_b.img --category dm_verity -o lk_b_patched.img
```

Both should report:

```
[INFO] Patching summary: 1/1 patches applied, 0 skipped
```

**If the patch was skipped, stop.** It didn't match that LK version, so flashing the file won't help.

**Why `--category dm_verity`:** lkpatcher has other patches too. This applies only the one that fixes the button press, so less of the bootloader is changed.

### 3. Check everything

```
dir lk_*.img
adb reboot bootloader
fastboot devices
fastboot getvar product
```

- All four images should be the same size (2,097,152 bytes here).
- `fastboot devices` should show a serial number.
- The product should be `barley_row_lte`.

<details>
<summary><b><code>fastboot devices</code> shows nothing?</b> Install the driver</summary>

1. Extract `usb_driver_r13-windows.zip`.
2. With the tablet in fastboot, open **Device Manager** and find it, probably under "Other devices".
3. Right-click > **Update driver** > **Browse my computer for drivers** > **Let me pick from a list**.
4. If asked for a device type, choose **Show All Devices**.
5. Click **Have Disk** and select `android_winusb.inf`.
6. Choose **Android Bootloader Interface** and accept the compatibility warning. It appears because Google's driver doesn't list Lenovo's device ID.

</details>

### 4. Flash

```
fastboot flash lk_a lk_a_patched.img
fastboot flash lk_b lk_b_patched.img
```

Only if both end in `OKAY`:

```
fastboot reboot
```

**If one fails, don't reboot.** Sort out the error or flash the originals back first.

---

## Undo and recovery

**Fastboot still works:**

```
fastboot flash lk_a lk_a.img
fastboot flash lk_b lk_b.img
fastboot reboot
```

**No fastboot, or nothing on screen:** connect with mtkclient and write the originals back:

```
python mtk.py w lk_a,lk_b lk_a.img,lk_b.img
```

Only write `lk_a` and `lk_b`. **Leave the preloader alone**, because damaging it makes recovery much harder.

---

## Keep in mind

- **Firmware updates replace LK**, so the button screen will probably come back. Repeat the process from step 1 with the new images, and don't reuse old ones.
- **A future LK version may not match the patch.** Check for `1/1 patches applied` every time.
- **Don't relock the bootloader** while the tablet is modified. It can stop it from booting.

---

## Credits

- [R0rt1z2/lkpatcher](https://github.com/R0rt1z2/lkpatcher): the patcher
- [bkerler/mtkclient](https://github.com/bkerler/mtkclient): MediaTek flashing and recovery
- [XDA: Tab M11 (TB-330XU) dm-verity corruption](https://xdaforums.com/t/lenovo-tab-m11-tb-330xu-dm-verity-corruption.4666236/): owner report of this fix on the same model
- [threadexio/tb330fu](https://github.com/threadexio/tb330fu): rooting notes for the Wi-Fi model
- [Android Verified Boot: boot flow](https://source.android.com/docs/security/features/verifiedboot/boot-flow): what the warning screens mean
