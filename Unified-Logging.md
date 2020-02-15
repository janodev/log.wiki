# Unified logging

## Streaming events to the terminal

You can see logs, even those previously saved, with the `log` command. However, note the "simctl spawn booted" part. This will only work if you have a simulator running (aka booted).

```swift
xcrun simctl spawn booted log
```

When you don’t invoke correctly it displays help information. You can also pass help explicitly to the main command or to a sub-command.
```swift
xcrun simctl spawn booted log
xcrun simctl spawn booted log help
xcrun simctl spawn booted log stream help
xcrun simctl spawn booted log help predicates
```

## Filtering

You can stream all events to your terminal using commands like this:
```
xcrun simctl spawn booted log stream --debug --predicate 'category == "ui"'
xcrun simctl spawn booted log stream --debug --predicate 'subsystem == "com.teamwork.mobile.projects.ui"'
xcrun simctl spawn booted log stream --debug --predicate 'process == "Projects"' | grep 'com.teamwork.mobile'
xcrun simctl spawn booted log stream --debug --predicate 'process == "Projects"' --style | grep 'com.teamwork.mobile'
xcrun simctl spawn booted log stream --debug --predicate 'category == "ui"' --style compact | awk '{$5=""; print}'
```

To drop the first five columns from the output:
```
xcrun simctl spawn booted log stream --debug --predicate 'category == "ui"' --style compact | cut -d" " -f5- | grep 'com.teamwork.mobile'
```

## --source option

Note that the option `--source` produces mangled strings. For instance, this output:
```
<BoardApp`$s3Log11OSLogLoggerV3log5level7message8metadata4file8function4liney7Logging0C0V5LevelO_AM7MessageVSDySSAM13MetadataValueOGSgS2SSutF>
```
can be demangled like this:
```
xcrun swift-demangle '$s3Log11OSLogLoggerV3log5level7message8metadata4file8function4liney7Logging0C0V5LevelO_AM7MessageVSDySSAM13MetadataValueOGSgS2SSutF'
$s3Log11OSLogLoggerV3log5level7message8metadata4file8function4liney7Logging0C0V5LevelO_AM7MessageVSDySSAM13MetadataValueOGSgS2SSutF ---> Log.OSLogLogger.log(level: Logging.Logger.Level, message: Logging.Logger.Message, metadata: [Swift.String : Logging.Logger.MetadataValue]?, file: Swift.String, function: Swift.String, line: Swift.UInt) -> ()
```

Instead using `--source` I just added the message of OSLogLogger:67 to include that information in the message.

## Turning on/off

Changing the level for a given subsystem and category:
```
~$ xcrun simctl spawn booted log config --category data --subsystem com.teamwork.mobile.projects.data --mode level:off
~$ xcrun simctl spawn booted log config --category data --subsystem com.teamwork.mobile.projects.data --mode level:debug
```
This changes the log you see in the Xcode too. Ofc it would be easier with a custom bash script instead typing all that.