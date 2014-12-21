#Growl for Windows

## Growl configuration

`Allow network notifications` must be enabled in `Security` panel of Growl configuration.  
A password can be set by activating `Require password for LAN apps` and creating a password in `Password Manager`.

![Growl network configuration](http://jeanchristophegay.com/images/notifier.growl.windows.configuration.PNG)

## send-notification configuration

In `$HOME/.send-notification`, use :

- `notifier.growl.host` = the targeted Growl instance, for example `192.168.1.24` (It is set to `localhost` by default).
- `notifier.growl.port` = listening port (`23053` by default).
- `notifier.growl.password` = the configured password (if any).

## Error messages

```
[ERROR] Growl Registration error: NOT_AUTHORIZED - Missing key hash

[ERROR] Growl Registration error: NOT_AUTHORIZED - Invalid key hash
```

Check that password is correctly set in `notifier.growl.password`, it is either absent or incorrect.
