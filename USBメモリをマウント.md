USBメモリの認識を確認

`dmesg`

デバイスのUUIDを確認

`ls -l /dev/disk/by-uuid/`

自動マウントの設定（nobodyユーザーでマウント）

`vi /etc/fstab`

`UUID=23F116285EA8D5A6 /mnt/share ntfs default,gid=65534,uid=65534 0 0`