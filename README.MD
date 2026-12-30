# Lenovo Tab K11 (TB330XU): remove the boot warnings

After unlocking the bootloader and rooting, the tablet showed two warnings on every boot:

- **dm-verity corruption**, which wouldn't continue until the power button was pressed again
- **Orange State**, which sat on screen for a few seconds

This patches the bootloader (LK) to remove both, so the tablet goes straight to the logo and Android.

|                               |                                                         |
|-------------------------------|---------------------------------------------------------|
| **Model**                     | TB330XU (LTE)                                           |
| **`fastboot getvar product`** | `barley_row_lte`                                        |
| **Tool**                      | [lkpatcher](https://github.com/R0rt1z2/lkpatcher) 4.3.0 |
| **Firmware build**            | `TB330XU_ROW_OPEN_USER_V5_V_ZUI_17.0.125_ST_250613`     |
| **Result**                    | Working: no button press and no warnings                |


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

Flash both final images, which have both fixes:

```
fastboot flash lk_a lk_a_noorange.img
fastboot flash lk_b lk_b_noorange.img
```

If both say `OKAY`, reboot:

```
fastboot reboot
```

**Won't boot?** Flash `lk_a.img` and `lk_b.img` back the same way. See [Undo and recovery](#undo-and-recovery).

---

## What's going on

There are two different warnings, and each has its own patch.

| Warning | Why it appears | Needs a button press? | Patch |
|---|---|---|---|
| **dm-verity corruption** ("Your device is corrupt... Press power button to continue") | Android's integrity check found system data that doesn't match what it expects, which is common after rooting | **Yes** | `dm_verity` |
| **Orange State** ("Your device has been unlocked and can't be trusted") | The bootloader is unlocked | No, it continues after a few seconds | `orange_state` |


**dm-verity** is the Android feature that checks system partitions for changes. When it reports a problem, the bootloader shows the corruption warning and waits.

**Why it matters:** Android's guidelines say a device should power off if nobody responds to that screen within 30 seconds. That probably explains the unreliable starts after the battery ran flat.

**LK (Little Kernel)** is the MediaTek bootloader that draws these screens. They appear before Android loads, so an app or Android setting can't skip them. LK itself has to be patched.

**What the patches do:** each one makes an LK check always report "fine", so its warning never shows.

**What they don't do:** they don't relock the bootloader, remove root or repair the modified data. The tablet is still unlocked, it just stops saying so.

---

## Files

| File | What it is |
|---|---|
| `lk_a.img`, `lk_b.img` | **Original** LK images copied from the tablet. Keep these, they're the way back to stock. |
| `lk_a_patched.img`, `lk_b_patched.img` | Button fix only (`dm_verity`). Orange State still shows. |
| `lk_a_noorange.img`, `lk_b_noorange.img` | **Final images**: button fix and Orange State fix. These get flashed. |
| `*.patch_report.json` | lkpatcher's reports of what it changed |
| `usb_driver_r13-windows.zip` | Google USB driver, so Windows can see the tablet in fastboot |

**Don't flash these images on a different model or firmware build.** LK is specific to both. Copy and patch your own instead.

---

## Requirements

- Unlocked bootloader and root
- Windows PC with `adb` and `fastboot` ([platform-tools](https://developer.android.com/tools/releases/platform-tools))
- Python 3.10 or newer, and Git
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

**Why:** the patches have to be made from the exact LK on the tablet, and these copies are also the backup.

**Why two:** the tablet has two system slots, A and B, each with its own LK. Updates can switch between them, so both get patched.

### 2. Fix the button press

```
python -m pip install --upgrade git+https://github.com/R0rt1z2/lkpatcher
python -m lkpatcher lk_a.img --category dm_verity -o lk_a_patched.img
python -m lkpatcher lk_b.img --category dm_verity -o lk_b_patched.img
```

Both should report:

```
[INFO] Patching summary: 1/1 patches applied, 0 skipped
```

### 3. Remove the Orange State warning

Start from the images made in step 2, **not** the originals, or the button fix is lost:

```
python -m lkpatcher lk_a_patched.img --category orange_state -o lk_a_noorange.img
python -m lkpatcher lk_b_patched.img --category orange_state -o lk_b_noorange.img
```

Both should report `1/2 patches applied, 1 skipped`. **One skipped is normal here:** lkpatcher has two versions of this patch, and only one matches a given LK.

**If a patch reports 0 applied, stop.** It didn't match that LK version, so flashing the file won't help.

**Why use `--category`:** lkpatcher has other patches too. This applies only the two that are needed, so less of the bootloader is changed.

### 4. Check the files

In PowerShell, type `fc.exe` in full, because plain `fc` is a different command there:

```
dir lk_*.img
fc.exe /b lk_a_patched.img lk_a_noorange.img
fc.exe /b lk_b_patched.img lk_b_noorange.img
```

- All six images should be the same size (2,097,152 bytes here).
- Each comparison should list only these four bytes. The addresses on the left can differ on another build, and the third line may show `0A 70`:

```
00050B6C: 08 00
00050B6D: B5 20
00050B6E: 0E 70
00050B6F: 4B 47
```

**If it says there are no differences, or lists anything else, don't flash.**

### 5. Check the tablet

```
adb reboot bootloader
fastboot devices
fastboot getvar product
```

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

### 6. Flash

Do slot A first:

```
fastboot flash lk_a lk_a_noorange.img
```

Only if it ends in `OKAY`:

```
fastboot reboot
```

**If it fails, don't reboot.** Sort out the error or flash `lk_a_patched.img` or the original back first.

If the tablet starts normally with no warnings, do slot B:

```
adb reboot bootloader
fastboot flash lk_b lk_b_noorange.img
fastboot reboot
```

**Why one at a time:** if something is wrong with the patch, it shows up before both slots have been changed. This assumes the tablet is running from slot A. Check with `fastboot getvar current-slot`, and if it says `b`, do slot B first.

---

## Undo and recovery

Flashing the originals brings both warnings back. To undo only the Orange State fix, use `lk_a_patched.img` and `lk_b_patched.img` instead.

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

- **Firmware updates replace LK**, so both warnings will probably come back. Repeat the process from step 1 with the new images, and don't reuse old ones.
- **A future LK version may not match the patches.** Check for `1/1` on `dm_verity` and `1/2` on `orange_state` every time.
- **Don't relock the bootloader** while the tablet is modified. It can stop it from booting.

---

## Credits

- [R0rt1z2/lkpatcher](https://github.com/R0rt1z2/lkpatcher): the patcher
- [bkerler/mtkclient](https://github.com/bkerler/mtkclient): MediaTek flashing and recovery
- [XDA: Tab M11 (TB-330XU) dm-verity corruption](https://xdaforums.com/t/lenovo-tab-m11-tb-330xu-dm-verity-corruption.4666236/): owner report of this fix on the same model
- [threadexio/tb330fu](https://github.com/threadexio/tb330fu): rooting notes for the Wi-Fi model
- [Android Verified Boot: boot flow](https://source.android.com/docs/security/features/verifiedboot/boot-flow): what the warning screens mean
