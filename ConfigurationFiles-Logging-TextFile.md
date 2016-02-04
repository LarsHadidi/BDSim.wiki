|Parameter|Format|Description|
|---------|------|-----------|
|FileName|File name pattern|The file name pattern for the sink backend. This parameter is mandatory.|
|Format|Format string|Log record formatter to be used by the sink. If not specified, the default formatter is used.|
|AutoFlush|"true" or "false"|Enables or disables the auto-flush feature of the backend. If not specified, the default value "false" is assumed.|
|RotationSize|Unsigned integer|File size, in bytes, upon which file rotation will be performed. If not specified, no size-based rotation will be made.|
|RotationInterval|Unsigned integer|Time interval, in seconds, upon which file rotation will be performed.|
|RotationTimePoint|Time point format string|Time point or a predicate that detects at what moment of time to perform log file rotation. See also the RotationInterval parameter and the note below.|
|Target|File system path to a directory|Target directory name, in which the rotated files will be stored. If this parameter is specified, rotated file collection is enabled. Otherwise the feature is not enabled, and all corresponding parameters are ignored.|
|MaxSize|Unsigned integer|Total size of files in the target directory, in bytes, upon which the oldest file will be deleted. If not specified, no size-based file cleanup will be performed.|
|MinFreeSpace|Unsigned integer|Minimum free space in the target directory, in bytes, upon which the oldest file will be deleted. If not specified, no space-based file cleanup will be performed.|
|ScanForFiles|"All" or "Matching"|Mode of scanning for old files in the target directory. If not specified, no scanning will be performed.|
