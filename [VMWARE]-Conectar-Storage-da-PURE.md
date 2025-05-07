[root@localhost:~] esxcfg-volume -l

Scanning for VMFS-6 host activity (4096 bytes/HB, 1024 HBs).
VMFS UUID/label: 66a7e1a4-b64f3892-c044-f40343ab44d0/VOL-PURE-08-DR
Can mount: Yes
Can resignature: Yes
Extent name: naa.624a93709d598f2811c46f5a0843e7b0:1     range: 0 - 31457023 (MB)

[root@localhost:~] esxcfg-volume -M 66a7e1a4-b64f3892-c044-f40343ab44d0

Persistently mounting volume 66a7e1a4-b64f3892-c044-f40343ab44d0

[root@localhost:~]