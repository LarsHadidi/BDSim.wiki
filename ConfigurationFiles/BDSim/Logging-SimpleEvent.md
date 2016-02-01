|Parameter|Format|Description|
|---------|------|-----------|
|Format|Format string|Log record formatter to be used by the sink. If not specified, the default formatter is used.|
|LogName|A string|Log name to write events into. If not specified, the default log name will be used.|
|LogSource|A string|Log source to write events from. If not specified, the default source will be used.|
|Registration|"Never", "OnDemand" or "Forced"|Mode of log source registration in Windows registry. If not specified, on-demand registration will be performed.|
