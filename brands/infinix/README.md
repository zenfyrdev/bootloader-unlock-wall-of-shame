# Infinix

- Verdict: **⛔ Avoid at all costs!** (newer MediaTek models)
- Verdict: **⚠️ Proceed with caution!** (older MediaTek models)
- Verdict: **🍅 Terrible!** (Unisoc/Spreadtrum)

Infinix does allow you to unlock your bootloader, but similarly to Motorola, [you must wait two weeks][Infinix unlock] before you can unlock the bootloader. For models with a Unisoc SoC, you will have to follow the [Hovatek guide][Unisoc Unlock] to unlock your bootloader. Unisoc devices cannot be unlocked, this is *not* Infinix's fault, Unisoc does not allow unlocking.

## Newer MediaTek models: unlock needs a token from Transsion
On newer models, enabling OEM unlocking and running `fastboot flashing unlock` is no longer enough. The bootloader (LK) asks for a per-device token that only Transsion can make.

Firmware analysis of the Note Edge 5G (X6887, MT6858, `16.3.0.160SP11`) shows:

- After the "Unlock bootloader?" prompt, LK runs a vendor check (`[UNLOCK_VFY]`). It reads a blob from the `proinfo` partition, decrypts it with an RSA public key built into LK, and compares the result with the chip ID. If it doesn't match, the unlock fails with `Unlock auth failed!`. There is no fallback.
- Only Transsion holds the private key, so you can't make this token yourself.
- While locked, fastboot can't write `proinfo`. Flashing is limited to Transsion's own `tkv` and `tranfs` partitions. `oem get_key` and `oem set_enckey` do nothing.
- `proinfo` is also protected in the flash tool's scatter file. The only writer found in the firmware is the factory META mode, and it rejects writes until the PC tool passes a challenge-response signed by Transsion.

In practice, the bootloader can only be unlocked by a Transsion service tool, or with an exploit.
***
Authored by [Ivy / Lost-Entrepreneur439](https://github.com/Lost-Entrepreneur439).<br/>

[Unisoc Unlock]:https://www.hovatek.com/forum/thread-32287.html
[Infinix unlock]:https://www.reddit.com/r/AndroidRoms/comments/1dhvgv8/unlock_oem_for_infinix_smart_8/
