# LineageOS 23.2 (Android 16) for the Lumia 950 (talkman), build 2026-12-06

Unofficial, experimental. Install it with `installer.bat` (see the README of this repository).

## Files

| File | SHA-256 |
|---|---|
| `lineage-23.2-20261206-UNOFFICIAL-talkman.zip` (1055085460 bytes) | `bc5ab36ed20912d0f7929304f5a8ea0d373a89c690b7ed5d0e3bb55878b6957b` |
| `twrp-cityman-a16.img` (Android 16 TWRP, 18530304 bytes) | `35f4cd822caec6b5cd8b981b86f6e78169c318bca470d2e1b6bb4c5b319d8233` |
| `emmc_appsboot.mbn` (LK, lk1st-msm8994, 489200 bytes) | `31100f058bb82234fea846177ee8a95bdfb370d11cd45e27b91c2d530f16ce12` |

`SHA256SUMS` holds the ROM line. Put it next to the zip in `rom\`. The installer refuses a zip that
does not match it.

## Tested on a Lumia 950

Works: boot, touch, sound, Wi-Fi, rear and front camera (stock camera, Open Camera, Arco),
flashlight, modem start and IMEI.

Not working: iris unlock (the iris camera is probed but delivers no frames). Not tested: SIM,
calls, mobile data, VoLTE, NFC.

## Notes

- The LK is the same file as the Lumia 950 XL installer's. The screen stays black in fastboot; USB
  and fastboot work. The `lk1st-msm8992` LK builds hang on the 950 and are not used.
- Clean install or format data when coming from another ROM (different signing keys).
- Sources: PrzemekWolw `android_device_msft_talkman`, `android_vendor_msft_talkman`,
  `android_kernel_mmo_msm8994` (branch `lineage-23.2-talkman`), `talkman-manifests`.
