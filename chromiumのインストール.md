`sudo apt-get install chromium-browser`

Cloud Printingをサービス起動



起動時に自動でサービス起動

/etc/init.d/chromium.sh

`/usr/bin/chromium --type=service --enable-cloud-print-proxy --no-service-autorun --noerrdialogs`


`sudo update-rc.d chromium.sh defaults`