980 Pro/990 Pro有重大固件缺陷，会在远短于正常周期内出现大量坏快，导致数据无法读取。
受影响的固件版本分别为3B2QGXA7/0B2QJXD7。

此类坏快失效快，可静默出现，观测到有明显space locality，但不确定是否源于time locality。
有时表现为无法稳定读取，patrol read可提早坏快发现时机，但未观察到固件能自动在URE前及时迁移数据。
坏快TRIM之后大部分能被及时回收替换，表现为spare space(健康度)下降，少量不稳定坏快可能残留。

在Linux下可用`sudo smartctl -i /dev/nvme0 | grep -i Firmware`检查固件版本。
如需更新，可在Win上用普通版Samsung Magician或独立引导盘进行，Magician的Linux版（DC）不支持消费级SKU。

- Post:
    - https://www.pugetsystems.com/support/guides/critical-samsung-ssd-firmware-update/
    - https://www.pugetsystems.com/blog/2023/03/14/samsung-990-pro-critical-firmware-update/

- Firmware:
    - [Firmware_Update_Utility_UserManual.pdf](https://semiconductor.samsung.com/resources/user-manual/Firmware_Update_Utility_UserManual.pdf)
    - [Samsung_SSD_990_PRO_1B2QJXD7.iso](https://download.semiconductor.samsung.com/resources/software-resources/Samsung_SSD_990_PRO_1B2QJXD7.iso)
    - [Samsung_SSD_980_PRO_5B2QGXA7.iso](https://semiconductor.samsung.com/resources/software-resources/Samsung_SSD_980_PRO_5B2QGXA7.iso)

以上ISO均可直接dd成引导盘，用`lsblk`确认U盘设备名后，`sudo dd if=<iso> of=/dev/<usb_drive> bs=1048576 status=progress`。
引导盘大概率不支持UEFI，需用Legacy BIOS启动。
不支持CPU的Extended APIC (x2APIC)，会在引导初期卡死或kernel panic，需在BIOS里关闭。