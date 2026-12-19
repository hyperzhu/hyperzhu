<picture>
  <source media="(max-width: 575px)" srcset="./assets/terminal-compact.svg">
  <img src="./assets/terminal.svg" width="100%" alt="hyperzhu — Linux kernel, filesystems and flash storage">
</picture>

I'm **Hyper Zhu**. I work on Linux storage drivers and filesystems. I study how FAT and exFAT lay out data on flash and what survives when power fails mid-write.

### `EXFAT_IOC_COMBINE`

When an action camera stops recording, the video and gyro samples are already on the SD card. Why write the samples twice? My proposed exFAT ioctl moves the sensor file’s clusters to the end of the video and leaves the source empty.

[**Kernel patch v14**](https://lists.openwall.net/linux-kernel/2026/12/01/3334) &nbsp; / &nbsp; [**exfatcombine CLI**](https://github.com/exfatprogs/exfatprogs/pull/412) &nbsp; / &nbsp; [**Camera diagram**](https://github.com/exfatprogs/exfatprogs/pull/412#issuecomment-7870921673)

I wrote the `exfat/002` case for fstests and [benchmarked the camera workflow](https://github.com/exfatprogs/exfatprogs/pull/412#issuecomment-7870916582) in an arm64 VM. For a 16 MiB trailer, median append and cleanup time fell from **553 ms** to **19 ms**. At 152 KiB, copying was faster.

---

[`shaopei_1012@163.com`](mailto:shaopei_1012@163.com) &nbsp; · &nbsp; [Linux mailing list threads](https://lore.kernel.org/all/?q=shaopei_1012@163.com)
