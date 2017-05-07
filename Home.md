# send-notification

A toolbox in `Java` to send notifications.

## Configuration

Notifiers can be configured by creating the file `$HOME/.send-notification`.  
This file should contains properties in the form: `key` = `value`.

- `notifier.implementation` = which implementation to use. (`growl`, `notificationcenter`, `simplenc` `notifysend`, `systemtray`, `snarl`, `pushbullet`, `kdialog`, `notifu`, `anybar`, `toaster`, `notify`, `burnttoast`, `slack`).

## Default notifiers

send-notification will try to find an available notifier on running os.

OS X:

- Growl,
- Notification Center (with terminal-notifier)
- System Tray

Linux:

- Kdialog,
- notify-send
- System Tray

Windows:

- Snarl
- Growl
- Toaster
- BurntToast
- System Tray

# Use multiple notifiers

You can choose to send notification to multiple notifiers at once using:

    notifier.implementation=growl,pushbullet

In this case, `growl` will always be used and `pushbullet` can be activated when passing property `notifyAll` to the JVM.  
It is handy when you launch a long process and know that you may not be in front your computer anymore when the process should ends.

# Notifiers Configuration

- [Growl (Windows)](https://github.com/jcgay/send-notification/wiki/Growl-\(Windows\))
- [Growl (OS X)](https://github.com/jcgay/send-notification/wiki/Growl-\(OS-X\))
- [Snarl](https://github.com/jcgay/send-notification/wiki/Snarl)
- [Pushbullet](https://github.com/jcgay/send-notification/wiki/Pushbullet)
- [notify-send](https://github.com/jcgay/send-notification/wiki/notify-send)
- [Notification Center with terminal-notifier](https://github.com/jcgay/send-notification/wiki/terminal-notifier)
- [Notification Center with AppleScript](https://github.com/jcgay/send-notification/wiki/notification-center)
- [System Tray](https://github.com/jcgay/send-notification/wiki/System-tray)
- [notifu](https://github.com/jcgay/send-notification/wiki/notifu)
- [Kdialog](https://github.com/jcgay/send-notification/wiki/kdialog)
- [AnyBar](https://github.com/jcgay/send-notification/wiki/anybar)
- [Toaster](https://github.com/jcgay/send-notification/wiki/toaster)
- [Notify](https://github.com/jcgay/send-notification/wiki/notify)
- [BurntToast](https://github.com/jcgay/send-notification/wiki/burnttoast)
- [Slack](https://github.com/jcgay/send-notification/wiki/slack)