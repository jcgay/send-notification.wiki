# Snarl

![Snarl](http://jeanchristophegay.com/images/notifier.snarl.success.png)  ![Snarl fail](http://jeanchristophegay.com/images/notifier.snarl.failure.png)

## Snarl configuration

Go into `Snarl Preferences`, `Options`, `Network`.  
`Listen for incoming Growl or Snarl notifications` must be switched to `Yes`.

![Snarl network configuration](http://jeanchristophegay.com/images/notifier.snarl.configuration.network.PNG)

It is also recommended to activate `Applications must register before creating notifications?` and `Only allow password-protected applications?` (if `notifier.snarl.appPassword` is set) in the `Security` panel.

![Snarl security configuration](http://jeanchristophegay.com/images/notifier.snarl.configuration.security.PNG)

## send-notification configuration

In your configuration file, use:

- `notifier.snarl.host` = the targeted Snarl instance, for example `192.168.1.24` (It is set to `localhost` by default).
- `notifier.snarl.port` = Snarl listening port (set to `9887` by default)
- `notifier.snarl.appPassword` = application password (optional, more information at [Snarl developer guide](https://sites.google.com/site/snarlapp/developers/developer-guide#TOC-Application-Passwords))