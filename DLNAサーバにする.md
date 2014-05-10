`sudo apt-get install mediatomb`

文字化け対策

`vi /etc/mediatomb/config.xml`

`<import hidden-files="no">
<filesystem-charset>UTF-8</filesystem-charset>`

外部からのアクセスを許可する

`more /etc/default/mediatomb `

`INTERFACE="eth0"`