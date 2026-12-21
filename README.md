# Unlock Bootloader Guide

Simple safe guide to unlock bootloader. For Tecno / Infinix / MediaTek phones only.

**Not for Redmi / Poco / Xiaomi.** Those need Mi Unlock tool and waiting time. This guide will not work on them.

Made by Tony.

## Warning first

- Unlocking wipes whole phone. Backup first.
- Warranty can void.
- Banking apps and Play Integrity can break after unlock/root.
- Wrong steps can brick phone. Keep stock ROM ready.
- Some brands need waiting time or permission app (Xiaomi, Realme, Oppo). Tecno/Infinix usually direct fastboot unlock.

## Before unlock

1. Backup photos, files, chats.
2. Battery above 60%.
3. Download Platform-Tools and USB driver.
4. Download stock ROM for your exact model. Keep ready.
5. Write down IMEI numbers on paper. Never share them online.

## Steps

1. Settings → About phone → tap Build number 7 times. Developer Options ON.
2. Developer Options → OEM unlocking ON. USB debugging ON.
3. Connect phone to PC. Copy-paste entire Platform-Tools contents in a folder, open CMD there.
4. Check phone: `adb devices`
5. Reboot to bootloader: `adb reboot bootloader`
6. Check again: `fastboot devices`
7. Unlock:
   - New phones: `fastboot flashing unlock`
   - Old phones: `fastboot oem unlock`
8. Phone screen will ask confirm. Use volume keys to select Unlock, power key to confirm.
9. Phone wipes and reboots. First boot takes time.
10. Check unlock: `fastboot getvar unlocked` should say yes.

## After unlock

- Phone will show orange state / unlocked warning at boot. Normal.
- Set up phone again.
- Now you can flash GSI, root, custom recovery — only files made for your exact model.
- Check slot before flashing: https://github.com/tony62iwn-cmyk/check-my-phone

## Relock warning

Relock only when phone is 100% stock, same firmware, no root, no GSI, no mixed partitions.

Relock with modified partitions can brick phone hard. If not sure, do not relock.

## If unlock fails

- OEM unlocking greyed out → connect internet, wait, try again. Some phones need SIM + few days.
- fastboot shows nothing → driver problem. Fix driver first.
- Command not allowed → your brand needs official unlock tool/waiting time. Do not use random unlock tools from Telegram.

## Tested devices

Tecno Pova 6 Pro and similar Tecno / Infinix MediaTek phones.

Not tested on Redmi, Poco, Xiaomi, Samsung, Realme, Oppo. Those brands have different unlock systems.
