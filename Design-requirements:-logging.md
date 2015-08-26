ESAPI has built in logging functionality. The features of the logging system are:

- Configurable from PHP and YAML
- Structured (named and hierarchical) loggers that can be turned on and off independently 
- Each logger can have several appenders, loggers can share appenders
- Loglevels with a treshold which can be set on a per logger basis
- Configuration of loggers must be protected from changes by unauthorized code 
- logger configuration can be frozen so a user of the logger cannot change it