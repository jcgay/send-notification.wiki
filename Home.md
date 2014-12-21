#send-notification

A toolbox in `Java` to send notifications.

## Configuration

Notifiers can be configured by creating the file `$HOME/.send-notification`.  
This file should contains properties in the form: `key` = `value`.

- `notifier.implementation` = which implementation to use. (`growl`, `Notification Center`, `notify send`, `system tray`, `snarl`, `pushbullet`).