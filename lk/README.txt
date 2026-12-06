emmc_appsboot.mbn: LK (lk1st) for the Lumia 950 (MSM8992, talkman), not the 950 XL.

Built from lk2nd, branch cityman of https://github.com/giannoccarol/lk2nd-cityman
(commit 3394d965), target lk1st-msm8992, LK2ND_BUNDLE_DTB=msm8992-msft-talkman.dtb
(model "Microsoft Lumia 950", compatible microsoft,talkman),
LK2ND_DISPLAY=duke_wqhd_dualdsi_cmd, ABOOT_STANDALONE=0.

The Duke panel driver powers the 950 AMOLED (same rails and TE pin as the kernel)
and shows the lk2nd menu: Reboot, Continue, Recovery, Bootloader, EDL, Shutdown.
Volume keys move, power selects. The XL build (lk1st-msm8994, Sergej panel) drives
the XL panel and leaves the 950 screen black, so it is not used here.

SHA-256 in ../checksums.sha256 (lk/emmc_appsboot.mbn).

The full install writes it to EFIESP (partition.sh moves it to aboot); Clean and
Update replace the LK in aboot when it differs (-KeepLk leaves it alone).
