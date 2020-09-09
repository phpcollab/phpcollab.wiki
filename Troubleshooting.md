Logging functionality was introduced in v2.8.0 utilizing [Monolog](https://seldaek.github.io/monolog/).

## Log Location
phpCollab root `logs/`

## Log Level
Default level is "error"

From Monolog's site:
> ERROR (400): Runtime errors that do not require immediate action but should typically be logged and monitored.

### Changing level
You can change the log level as needed by adding an additional parameter in the `includes/settings.php` file:
```
$logLevel = 100; // Debug level
```
> Refer to [Monolog's Log Levels](https://seldaek.github.io/monolog/doc/01-usage.html#log-levels) for a list if available options.

_**Note:** use the numeric values only_

