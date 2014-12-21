#System Tray

Between init and close the application icon is displayed in the System Tray. When a notification is sent the icon changed and a popup is displayed.  
![System Tray success](http://jeanchristophegay.com/images/notifier.system.tray_.success.png)  ![System Tray fail](http://jeanchristophegay.com/images/notifier.system.tray_.fail_.png)

## send-notification configuration

In `$HOME/.send-notification`, use :

- `notifier.system-tray.wait` = Java SystemTray notification display time in second. (default: `2s`)

