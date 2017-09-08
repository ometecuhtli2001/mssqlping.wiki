# mssqlping
## Purpose
The mssqlping utility is in a way like Oracle's tnsping; essentially mssqlping is intended to verify a SQL Server instance is awake and taking connection requests, and to get some information.  In this case, it gets version information and outputs it to standard output.


## Notes
* This is a command line utility.
* When you run this, the utility takes your user context and passes that to the specified SQL Server instance for authentication.  As a result, _this utility does not support SQL authentication_ - only Windows authentication.  I'm considering adding SQL authentication support but supplying passwords on a command line can be a security risk.  Personally I think having a prompt for a password after one presses Enter to run a command is irritating; I may use this method until I find something better.