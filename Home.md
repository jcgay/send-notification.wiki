#send-notification

A toolbox in `Java` to send notifications.

## Configuration

Notifiers can be configured by creating the file `$HOME/.send-notification`.  
This file should contains properties in the form: `key` = `value`.

- `notifier.implementation` = which implementation to use. (`growl`, `notificationcenter`, `notifysend`, `systemtray`, `snarl`, `pushbullet`, `kdialog`, `notifu`, `anybar`).

#Notifiers Configuration

- [Growl (Windows)](https://github.com/jcgay/send-notification/wiki/Growl-\(Windows\))
- [Growl (OS X)](https://github.com/jcgay/send-notification/wiki/Growl-\(OS-X\))
- [Snarl](https://github.com/jcgay/send-notification/wiki/Snarl)
- [Pushbullet](https://github.com/jcgay/send-notification/wiki/Pushbullet)
- [notify-send](https://github.com/jcgay/send-notification/wiki/notify-send)
- [Notification Center](https://github.com/jcgay/send-notification/wiki/terminal-notifier)
- [System Tray](https://github.com/jcgay/send-notification/wiki/System-tray)
- [notifu](https://github.com/jcgay/send-notification/wiki/notifu)
- [Kdialog](https://github.com/jcgay/send-notification/wiki/kdialog)
- [AnyBar](https://github.com/jcgay/send-notification/wiki/anybar)