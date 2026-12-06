emmc_appsboot.mbn: LK (lk1st) used for the Lumia 950 (MSM8992, talkman).

Built from lk2nd, branch cityman of https://github.com/giannoccarol/lk2nd-cityman
(commit 3394d965), project lk1st-msm8994, LK2ND_BUNDLE_DTB=msm8994-msft-cityman.dtb,
LK2ND_DISPLAY=sergej_wqhd_dualdsi_cmd. It is the same file as the 950 XL installer's LK.

On the 950 it picks the talkman device tree from the ROM boot.img by chip id and starts
Android, and fastboot works over USB. The lk1st-msm8992 builds (Duke and Sergej panel)
hang on the 950 before USB comes up (black screen, no fastboot), so they are not used.

SHA-256 in ../checksums.sha256 (lk/emmc_appsboot.mbn).

The full install writes it to EFIESP (partition.sh moves it to aboot); Clean and
Update replace the LK in aboot when it differs (-KeepLk leaves it alone).
