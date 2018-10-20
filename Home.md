# Async friendly logging classes for Python 3

**Features:**
* logging classes using `async/await` for logs
* handling of six logging levels, like in built-in logging module
* built-in support for flushing of log records (e.g. making a web request, or writing to a database, every __n__ records)
* flushing supports max retries, configurable delays, number of attempts, and fallback target in case of failure
* support for several targets per logger
* can be used to asynchronously log to different destinations (for example, web api integration, DBMS, etc.)
* logged records support any kind of desired arguments and data structures
* completely abstracted from __destination__ of log entries
* can be used with built-in `logging` module, for sync logging and to [use built-in logging classes](https://docs.python.org/3/library/logging.handlers.html#module-logging.handlers)
* integrated with [rodi dependency injection library](https://pypi.org/project/rodi/), to support injection of loggers by activated class name

## Installation

```bash
pip install rolog
```

## Pages
* [Classes and log levels](https://github.com/RobertoPrevato/rolog/wiki/Classes-and-log-levels)
* [Integrating with built-in logging module](https://github.com/RobertoPrevato/rolog/wiki/Integrating-with-built-in-logging-module)
* [Dependency injection with _rodi_](https://github.com/RobertoPrevato/rolog/wiki/Dependency-injection-with-rodi)