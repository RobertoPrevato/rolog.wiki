[`rodi`](https://github.com/RobertoPrevato/rodi) is an implementation of dependency injection for Python. `rolog` can be integrated with `rodi`, to inject instances of `Logger` with name/category matching the full qualified name of the activated class name. This is convenient to obtain loggers with appropriate categories, having them injected automatically when needed inside constructors.

Example:
```python
from rodi import ServiceCollection
from rolog import LoggerFactory, Logger
from rolog.rodi import use_logging


# example classes using logging:
class One:
    def __init__(self, logger: Logger):
        self.logger = logger


class Two:
    def __init__(self, logger: Logger):
        self.logger = logger


def test_get_logger_by_name_of_activated_class():
    services = ServiceCollection()
    factory = LoggerFactory()

    use_logging(services, factory)

    services.add_exact_transient(One)
    services.add_exact_transient(Two)

    provider = services.build_provider()

    one = provider.get(One)
    two = provider.get(Two)

    assert one is not None
    assert two is not None

    assert one.logger is not None
    assert two.logger is not None

    base_namespace = One.__module__ + '.'

    assert base_namespace + 'One' == one.logger.name
    assert base_namespace + 'Two' == two.logger.name
```