More information to come...

## Logging
Since v2.8.0 phpCollab has implemented MonoLog.

The default logging level is 400.  You can change the level in settings.php by adjusting changing it in the settings file:
> **Default:** 400
```php
$logLevel = 400;
```
Refer to [Monolog's Log Levels](https://github.com/Seldaek/monolog/blob/master/doc/01-usage.md#log-levels) for an explanation.

## Developer Footer
To enable, set the `$footerDev` setting to `true` w/o the quotes. This will enable the Debug Bar at the bottom of phpCollab.  Some additional debugging information may be presented there.

> **Default:** false
```php
$footerDev = false;
```

