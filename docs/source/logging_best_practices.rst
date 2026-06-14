.. _logging_best_practices:

Logging Best Practices
======================

Rich's :class:`~rich.logging.RichHandler` and :class:`~rich.traceback.Traceback` can be combined with Python's :mod:`logging` module to build a production-grade logging pipeline. This guide walks through the patterns most useful in enterprise applications.


Structured Log Formatting
-------------------------

:class:`~rich.logging.RichHandler` replaces the default :class:`logging.StreamHandler` and renders each log record as a table with time, level, message, and caller path columns. You control which columns appear via the ``show_time``, ``show_level``, and ``show_path`` arguments.

Here is a minimal setup that enables all columns with Rich tracebacks::

    import logging
    from rich.logging import RichHandler

    logging.basicConfig(
        level=logging.DEBUG,
        format="%(message)s",
        datefmt="[%X]",
        handlers=[
            RichHandler(
                show_time=True,
                show_level=True,
                show_path=True,
                rich_tracebacks=True,
            )
        ],
    )

    log = logging.getLogger("myapp")
    log.info("Application started")
    log.warning("Disk usage above 80%")

.. note::
    The ``format`` string should be ``"%(message)s"`` in most cases. RichHandler handles the surrounding columns itself; adding ``%(levelname)s`` or ``%(asctime)s`` to the format string would duplicate them inside the message column.

Customising the Time Format
~~~~~~~~~~~~~~~~~~~~~~~~~~~

The ``log_time_format`` argument accepts an :func:`~time.strftime` string or a callable that receives a :class:`~datetime.datetime` and returns a :class:`~rich.text.Text` object. This is useful when you need millisecond precision or ISO-8601 timestamps::

    import logging
    from rich.logging import RichHandler

    handler = RichHandler(log_time_format="%Y-%m-%d %H:%M:%S")
    logging.basicConfig(
        level=logging.DEBUG,
        format="%(message)s",
        handlers=[handler],
    )

    log = logging.getLogger("myapp")
    log.info("Timestamp uses ISO-like format")

For full control you can pass a callable::

    from datetime import datetime
    from rich.text import Text
    from rich.logging import RichHandler

    def iso_time(dt: datetime) -> Text:
        return Text(dt.strftime("%Y-%m-%dT%H:%M:%S.%f")[:-3], style="bold cyan")

    handler = RichHandler(log_time_format=iso_time)


Hiding the Caller Path
~~~~~~~~~~~~~~~~~~~~~~

In a busy production log the file path column can be noisy. Disable it with ``show_path=False``::

    handler = RichHandler(show_path=False)

You can also suppress the time column (useful when a reverse proxy or log aggregator already adds timestamps)::

    handler = RichHandler(show_time=False)


Log Level Color Configuration
------------------------------

Rich assigns a default style to every log level. The built-in mapping is:

``NOTSET``
    dim

``DEBUG``
    green

``INFO``
    blue

``WARNING``
    yellow

``ERROR``
    bold red

``CRITICAL``
    bold red reverse (inverted)

These styles are applied automatically -- no extra configuration is needed for sensible color output.

Overriding Level Colors
~~~~~~~~~~~~~~~~~~~~~~~

You can customise the color of any log level by passing a :class:`~rich.theme.Theme` to the :class:`~rich.console.Console` that backs the handler. Create a dedicated console, pass it to ``RichHandler``, and the theme will apply to every log line::

    import logging
    from rich.console import Console
    from rich.theme import Theme
    from rich.logging import RichHandler

    custom_theme = Theme({
        "logging.level.debug": "magenta",
        "logging.level.info": "cyan",
        "logging.level.warning": "bold yellow",
        "logging.level.error": "bold white on red",
        "logging.level.critical": "bold white on red",
    })

    console = Console(theme=custom_theme)
    handler = RichHandler(console=console, show_level=True)

    logging.basicConfig(
        level=logging.DEBUG,
        format="%(message)s",
        datefmt="[%X]",
        handlers=[handler],
    )

    log = logging.getLogger("myapp")
    log.debug("Debug messages are now magenta")
    log.info("Info messages are now cyan")
    log.warning("Warnings stay yellow but bold")
    log.error("Errors get a red background")

.. note::
    The style names must match the ``logging.level.<name>`` pattern. Rich looks up ``logging.level.{level_name.lower()}`` when rendering each record.

You can also customise the surrounding log chrome::

    chrome_theme = Theme({
        "log.time": "bold green",
        "log.path": "dim blue",
        "log.message": "white",
    })


Exception Traceback Beautification
-----------------------------------

One of the biggest advantages of Rich logging is the ability to render exceptions with syntax-highlighted source code, context lines, and local variable values.


Enabling Rich Tracebacks
~~~~~~~~~~~~~~~~~~~~~~~~~

Set ``rich_tracebacks=True`` on the handler to replace the standard plain-text traceback with a formatted panel::

    import logging
    from rich.logging import RichHandler

    logging.basicConfig(
        level=logging.DEBUG,
        format="%(message)s",
        datefmt="[%X]",
        handlers=[RichHandler(rich_tracebacks=True)],
    )

    log = logging.getLogger("myapp")

    try:
        1 / 0
    except Exception:
        log.exception("Division failed")


Showing Local Variables
~~~~~~~~~~~~~~~~~~~~~~~

The most powerful debugging feature is ``tracebacks_show_locals=True``. When enabled, each frame in the traceback displays a panel of local variables alongside the source code::

    import logging
    from rich.logging import RichHandler

    logging.basicConfig(
        level=logging.DEBUG,
        format="%(message)s",
        datefmt="[%X]",
        handlers=[
            RichHandler(
                rich_tracebacks=True,
                tracebacks_show_locals=True,
            )
        ],
    )

    log = logging.getLogger("myapp")


    def process_order(item: str, quantity: int, price: float) -> float:
        total = quantity * price
        discount = 0.1
        result = total / (quantity - quantity)  # deliberate bug
        return result


    try:
        process_order("widget", 5, 9.99)
    except Exception:
        log.exception("Order processing failed")

When this runs, the traceback panel will show ``item``, ``quantity``, ``price``, ``total``, ``discount``, and ``result`` for the ``process_order`` frame -- making it immediately obvious that ``quantity - quantity`` is zero.

Controlling Local Variable Output
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Several parameters control how locals are displayed:

``locals_max_length``
    Maximum length of containers (lists, dicts, etc.) before they are abbreviated. Defaults to ``10``.

``locals_max_string``
    Maximum length of strings before they are truncated. Defaults to ``80``.

Here is an example that shows more data per variable::

    handler = RichHandler(
        rich_tracebacks=True,
        tracebacks_show_locals=True,
        locals_max_length=20,
        locals_max_string=200,
    )

For standalone traceback rendering outside of the logging module, you can use :meth:`~rich.console.Console.print_exception` directly::

    from rich.console import Console
    console = Console()

    try:
        do_something()
    except Exception:
        console.print_exception(show_locals=True, locals_max_length=20)


Suppressing Framework Frames
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

In applications built on frameworks like Django or Flask, tracebacks can be dominated by framework internals. Use ``tracebacks_suppress`` to hide those frames::

    import logging
    from rich.logging import RichHandler

    try:
        import django
    except ImportError:
        django = None

    suppress_list = [django] if django else []

    logging.basicConfig(
        level=logging.DEBUG,
        format="%(message)s",
        handlers=[
            RichHandler(
                rich_tracebacks=True,
                tracebacks_suppress=suppress_list,
            )
        ],
    )

Suppressed frames still show the file name and line number, but the source code and locals are hidden.


Dual Output: Terminal and File
-------------------------------

Enterprise applications typically need to display colorized logs in the terminal *and* write plain-text logs to a file for aggregation. The standard approach is to attach **two handlers** to the same logger: a :class:`~rich.logging.RichHandler` for the terminal, and a :class:`logging.FileHandler` for the file.


Basic Dual Output
~~~~~~~~~~~~~~~~~

::

    import logging
    from rich.logging import RichHandler

    log = logging.getLogger("myapp")
    log.setLevel(logging.DEBUG)

    # -- Terminal handler (colorized) --
    terminal_handler = RichHandler(
        show_time=True,
        show_level=True,
        show_path=True,
        rich_tracebacks=True,
    )
    terminal_handler.setLevel(logging.DEBUG)

    # -- File handler (plain text) --
    file_handler = logging.FileHandler("app.log", encoding="utf-8")
    file_handler.setLevel(logging.DEBUG)
    file_formatter = logging.Formatter(
        "%(asctime)s | %(levelname)-8s | %(name)s | %(message)s",
        datefmt="%Y-%m-%d %H:%M:%S",
    )
    file_handler.setFormatter(file_formatter)

    log.addHandler(terminal_handler)
    log.addHandler(file_handler)

    log.info("Application started")
    log.warning("Low disk space")

    try:
        1 / 0
    except Exception:
        log.exception("Unexpected error")

The terminal receives Rich-formatted output with colors and traceback panels. The file ``app.log`` receives plain-text lines suitable for ``grep``, ``tail``, or ingestion by log aggregators.


Different Levels per Destination
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

A common pattern is to log everything to the file but only warnings and above to the terminal::

    import logging
    from rich.logging import RichHandler

    log = logging.getLogger("myapp")
    log.setLevel(logging.DEBUG)

    # Terminal: WARNING and above only
    terminal_handler = RichHandler(rich_tracebacks=True)
    terminal_handler.setLevel(logging.WARNING)

    # File: capture everything
    file_handler = logging.FileHandler("app.log", encoding="utf-8")
    file_handler.setLevel(logging.DEBUG)
    file_handler.setFormatter(
        logging.Formatter("%(asctime)s | %(levelname)-8s | %(message)s")
    )

    log.addHandler(terminal_handler)
    log.addHandler(file_handler)

    log.debug("This goes to the file only")
    log.info("This also goes to the file only")
    log.warning("This appears in both terminal and file")
    log.error("This appears in both terminal and file")


Rotating File Handler
~~~~~~~~~~~~~~~~~~~~~

For long-running services, use :class:`logging.handlers.RotatingFileHandler` to avoid unbounded log growth::

    import logging
    from logging.handlers import RotatingFileHandler
    from rich.logging import RichHandler

    log = logging.getLogger("myapp")
    log.setLevel(logging.DEBUG)

    terminal_handler = RichHandler(rich_tracebacks=True, tracebacks_show_locals=True)
    terminal_handler.setLevel(logging.INFO)

    file_handler = RotatingFileHandler(
        "app.log",
        maxBytes=10 * 1024 * 1024,  # 10 MB
        backupCount=5,
        encoding="utf-8",
    )
    file_handler.setLevel(logging.DEBUG)
    file_handler.setFormatter(
        logging.Formatter("%(asctime)s | %(levelname)-8s | %(name)s | %(message)s")
    )

    log.addHandler(terminal_handler)
    log.addHandler(file_handler)


Complete Enterprise Example
----------------------------

The following script puts everything together: structured formatting, custom level colors, rich tracebacks with locals, and dual terminal/file output. Every line is runnable as-is::

    import logging
    from logging.handlers import RotatingFileHandler
    from rich.console import Console
    from rich.theme import Theme
    from rich.logging import RichHandler


    def setup_logging(
        level: int = logging.DEBUG,
        log_file: str = "app.log",
    ) -> logging.Logger:
        """Configure a logger with Rich terminal output and rotating file output."""

        logger = logging.getLogger("myapp")
        logger.setLevel(level)

        # -- Terminal: Rich-formatted with custom theme --
        theme = Theme({
            "logging.level.debug": "dim cyan",
            "logging.level.info": "bold green",
            "logging.level.warning": "bold yellow",
            "logging.level.error": "bold red",
            "logging.level.critical": "bold white on red",
        })
        console = Console(theme=theme)

        terminal_handler = RichHandler(
            console=console,
            show_time=True,
            show_level=True,
            show_path=True,
            rich_tracebacks=True,
            tracebacks_show_locals=True,
            tracebacks_extra_lines=5,
            locals_max_length=20,
            locals_max_string=200,
            log_time_format="%Y-%m-%d %H:%M:%S",
        )
        terminal_handler.setLevel(logging.INFO)

        # -- File: plain text with rotating log --
        file_handler = RotatingFileHandler(
            log_file,
            maxBytes=10 * 1024 * 1024,
            backupCount=5,
            encoding="utf-8",
        )
        file_handler.setLevel(logging.DEBUG)
        file_handler.setFormatter(
            logging.Formatter(
                "%(asctime)s | %(levelname)-8s | %(name)s | %(message)s",
                datefmt="%Y-%m-%d %H:%M:%S",
            )
        )

        logger.addHandler(terminal_handler)
        logger.addHandler(file_handler)

        return logger


    if __name__ == "__main__":
        log = setup_logging()

        log.debug("Connecting to database at localhost:5432")
        log.info("Server listening on port 8080")
        log.warning("Cache miss rate above threshold")

        def handle_request(user: str, items: list) -> dict:
            total = sum(items)
            tax_rate = 0.08
            result = {"user": user, "total": total, "tax": total * tax_rate}
            # Simulate a downstream error
            raise ValueError("Payment gateway timeout after 30s")

        try:
            handle_request("alice", [29.99, 49.99, 9.99])
        except Exception:
            log.exception("Request processing failed")

        log.critical("Shutting down due to unrecoverable error")

When you run this script:

- The **terminal** shows colorized, structured log lines. The exception traceback includes a syntax-highlighted panel with local variables (``user``, ``items``, ``total``, ``tax_rate``, ``result``).
- The **file** ``app.log`` receives plain-text lines at DEBUG level, suitable for log aggregation tools like ELK, Splunk, or ``journalctl``.
