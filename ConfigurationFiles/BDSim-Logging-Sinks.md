|Parameter|Format|Description|
|------|-----------|-----------|
|Destination|Sink target|Sink backend type. Mandatory parameter. May have one of these values: Console, TextFile, Syslog. On Windows the following values are additionally supported: SimpleEventLog, Debugger. Also, user-defined sink names may also be supported if registered by calling register_sink_factory.|
|Filter|Filter string|Sink-specific filter. If not specified, the filter is not set.|
|Asynchronous|"true" or "false"|If true, the asynchronous sink frontend will be used. Otherwise the synchronous sink frontend will be used. By default, value "false" is assumed. In single-threaded builds this parameter is not used, as unlocked sink frontend is always used.|
