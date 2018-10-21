## Defining a LogTarget
A log target must implement a single method _async def log(self, record: LogRecord):_, responsible of delivering to a desired destination a log record. In this example, it's shown the definition of the test target used in unit tests inside `rolog` source code:

```python
from rolog import LogTarget


class InMemoryTarget(LogTarget):

    def __init__(self):
        self.records = []

    async def log(self, record):
        self.records.append(record)
```

## Registering multiple targets
This example shows how to register multiple targets in a `LoggerFactory`, with different minimum log level.

```python
import pytest
from rolog import LogLevel, LoggerFactory, LogRecord
from rolog.targets import BuiltInLoggingTarget, DynamicBuiltInLoggingTarget
from rolog.tests import InMemoryTarget


@pytest.mark.asyncio
async def test_logger_factory_minimum_level():
    factory = LoggerFactory()
    test_target_1 = InMemoryTarget()
    test_target_2 = InMemoryTarget()

    factory\
        .add_target(test_target_1, LogLevel.INFORMATION) \
        .add_target(test_target_2, LogLevel.ERROR)

    logger = factory.get_logger(__name__)
    assert logger is not None
    await logger.info('Hello, World')

    assert 'Hello, World' == test_target_1.records[0].message
    assert not test_target_2.records

    await logger.error('Oh, no!')

    assert 'Oh, no!' == test_target_1.records[1].message
    assert 'Oh, no!' == test_target_2.records[0].message
```

## Including extra arguments in log records
```python
@pytest.mark.asyncio
async def test_records_support_extra_arguments():
    factory = LoggerFactory()
    test_target = InMemoryTarget()
    factory.add_target(test_target)
    logger = factory.get_logger(__name__)

    assert logger is not None

    await logger.info('Hello, World', 'One', 'Two', 'Three')

    record = test_target.records[0]  # type: LogRecord
    assert ('One', 'Two', 'Three') == record.args
```

## Including extra data in log records
```python
@pytest.mark.asyncio
async def test_records_support_extra_data():
    factory = LoggerFactory()
    test_target = InMemoryTarget()
    factory.add_target(test_target)
    logger = factory.get_logger(__name__)

    assert logger is not None

    await logger.info('Hello, World', id=2016, name='Tyberiusz')

    record = test_target.records[0]  # type: LogRecord
    assert {
        'id': 2016,
        'name': 'Tyberiusz'
    } == record.data
```