`sudo apt-get install chromium-browser`

Cloud Printingをサービス起動

https://support.google.com/a/answer/2906017?hl=en

起動時に自動でサービス起動

`start-stop-daemon -S /usr/bin/chromium --type=service --enable-cloud-print-proxy --no-service-autorun --noerrdialogs`


`sudo update-rc.d chromium.sh defaults`