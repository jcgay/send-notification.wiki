#Growl for OSX

![Growl success](http://jeanchristophegay.com/images/notifier.growl_.success.png)  ![Growl fail](http://jeanchristophegay.com/images/notifier.growl_.fail_.png)

## Growl configuration

`Listen for incoming notifications` must be enabled in `Networks` panel of Growl `Settings`.  
A password can be set in `Server Password`.

![Growl network configuration](http://jeanchristophegay.com/images/notifier.growl.osx.configuration.png)

## send-notification configuration

In `$HOME/.send-notification`, use :

- `notifier.growl.host` = the targeted Growl instance, for example `192.168.1.24` (It is set to `localhost` by default).
- `notifier.growl.port` = listening port (`23053` by default).
- `notifier.growl.password` = the configured password (if any).

## Error messages

```
[ERROR] Growl Registration error: NOT_AUTHORIZED - Missing key hash

[ERROR] Growl Registration error: NOT_AUTHORIZED - Invalid key hash
```

Check that password is correctly set in `notifier.growl.password`, it is either absent or incorrect.
