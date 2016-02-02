# Logging.ini
The logging is delivered by using the [Boost Log Framework](http://www.boost.org/doc/libs/1_58_0/libs/log/doc/html/index.html). It supports many back-ends to log data in various formats. Back-ends are accessed through front-ends that bundle services and forward log entries in different ways and define how log entries are formatted. Front-ends can also use filters to ignore certain log entries.

Back-end and front-end compose a *sink*. In order to configure the sinks as well as the general settings, the *logging.ini* is read and used to set up the system.

This is an example on how the may file look like:
```
[Core]
DisableLogging=false

[Sinks.FileSink]
Format="[%Timeline%] [%Severity%]	%Message%"
Destination=TextFile
Asynchronous=false
AutoFlush=true
FileName="log/logfile-%Y-%m-%d_%H-%M-%S"

[Sinks.ConsoleSink]
Destination=Console
Format="[%Timeline%] [%Severity%]	%Message%"
Asynchronous=false
```

A comment line begins with the '#' character and spans until the end of the line.
The logging core section may be omitted if no parameters specified within it. A filter may look like this
```
[Core]
DisableLogging=false
Filter="%Severity% > 3"
```

A sink section is defined like `[Sinks.MySink]` where `MySink` is a custom name for the sink.
The sink destination type can be one of the available types listes [below](##Parameters).

## Parameters

There are different sets of supported parameters for (taken from the [Boost Documentation](http://www.boost.org/doc/libs/1_58_0/libs/log/doc/html/log/detailed/utilities.html#log.detailed.utilities.setup.settings)):

- [Core Section](ConfigurationFiles-BDSim-Logging-Core)
- [Sinks Section](ConfigurationFiles-BDSim-Logging-Sinks)
- - [Console Sink](ConfigurationFiles-BDSim-Logging-Console)
- - [TextFile Sink](ConfigurationFiles-BDSim-Logging-TextFile)
- - [Syslog Sink](ConfigurationFiles-BDSim-Logging-Syslog)
- - [SimpleEventLog Sink](ConfigurationFiles-BDSim-Logging-SimpleEvent)



## Format Strings

 Filters and formatters can be constructed from a descriptive string following a certain [grammar](ConfigurationFiles-BDSim-Logging-FormatString-Grammar).

 The available attributes are

- **LineID** logging records counter
- **TimeStamp** local time generator
- **ProcessID** current process identifier
- **ThreadID** in multithreaded builds, current thread identifier
- **Severy** severety level of the message
- **Message** the log message