Logging Best Practices
======================

This guide collects production-oriented patterns for using Rich with Python's
:mod:`logging` module. It builds on the :doc:`logging` page and the
:class:`~rich.logging.RichHandler` reference, and focuses on four things you will
need in a real service: structured output, per-level colors, beautiful
exception tracebacks (including frame locals), and writing the same logs to both
the terminal *and* a file.

Every code block below is self-contained and can be run as-is.


Structured log output
----------------------

Rich renders the *time*, *level*, *path* and *message* as separate columns, so
your format string only needs to supply the message itself. Let
:class:`~rich.logging.RichHandler` own the layout and keep ``format`` as
``"%(message)s"``::

    import logging
    from rich.logging import RichHandler

    logging.basicConfig(
        level=logging.INFO,
        format="%(message)s",
        datefmt="[%X]",
        handlers=[RichHandler()],
    )

    log = logging.getLogger("app")
    log.info("Service started")
    log.info("Listening on http://127.0.0.1:8080")

Wrap the configuration in a single function so every entry point shares the same
setup. Attaching structured fields with the standard ``extra`` argument keeps
the call sites readable while still surfacing context in the message::

    import logging
    from rich.logging import RichHandler


    def configure_logging(level: int = logging.INFO) -> logging.Logger:
        logging.basicConfig(
            level=level,
            format="%(message)s",
            datefmt="[%X]",
            handlers=[RichHandler(rich_tracebacks=True)],
        )
        return logging.getLogger("app")


    log = configure_logging()
    log.info("user %s logged in from %s", "alice", "10.0.0.5")
    log.info("GET /api/orders 200 1298")

.. note::
    The words in :attr:`RichHandler.KEYWORDS` (HTTP verbs such as ``GET`` and
    ``POST``) are highlighted automatically. Pass ``keywords=[...]`` to the
    handler to use your own list.


Color-coding log levels
-----------------------

Each level is styled with a theme key named ``logging.level.<name>``. The
built-in :class:`~rich.theme.Theme` ships with these defaults:

==================  ============================
Level               Default style
==================  ============================
``NOTSET``          dim
``DEBUG``           green
``INFO``            blue
``WARNING``         yellow
``ERROR``           bold red
``CRITICAL``        bold reverse red
==================  ============================

To change them, build a :class:`~rich.theme.Theme`, attach it to a
:class:`~rich.console.Console`, and hand that console to the handler::

    import logging
    from rich.console import Console
    from rich.logging import RichHandler
    from rich.theme import Theme

    theme = Theme(
        {
            "logging.level.debug": "dim cyan",
            "logging.level.info": "bold green",
            "logging.level.warning": "bold yellow",
            "logging.level.error": "bold red",
            "logging.level.critical": "bold white on red",
        }
    )
    console = Console(theme=theme)

    logging.basicConfig(
        level=logging.DEBUG,
        format="%(message)s",
        datefmt="[%X]",
        handlers=[RichHandler(console=console)],
    )

    log = logging.getLogger("app")
    log.debug("cache miss for key=session:42")
    log.info("request handled in 12ms")
    log.warning("retrying upstream call (attempt 2/3)")
    log.error("payment gateway returned 502")
    log.critical("event loop stalled — shutting down")

Because the same theme keys are used everywhere, your custom colors also apply to
the level shown on rich tracebacks.


Beautiful exception tracebacks
------------------------------

Set ``rich_tracebacks=True`` to render exceptions with syntax highlighting and
surrounding source lines. Calling :meth:`logging.Logger.exception` (or passing
``exc_info=True``) inside an ``except`` block attaches the active exception to
the record::

    import logging
    from rich.logging import RichHandler

    logging.basicConfig(
        level=logging.INFO,
        format="%(message)s",
        datefmt="[%X]",
        handlers=[RichHandler(rich_tracebacks=True)],
    )

    log = logging.getLogger("app")

    try:
        1 / 0
    except Exception:
        log.exception("failed to compute ratio")


Showing frame locals
^^^^^^^^^^^^^^^^^^^^^

The single most useful debugging option is ``tracebacks_show_locals=True``: it
prints the value of every local variable in each frame, so you can see the state
that produced the error without adding ``print`` statements. The companion
``locals_max_length`` and ``locals_max_string`` options keep large containers and
long strings from flooding the log::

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
                locals_max_length=10,    # abbreviate containers past 10 items
                locals_max_string=80,    # truncate strings past 80 chars
            )
        ],
    )

    log = logging.getLogger("app")


    def charge(order_id: int, amount: float) -> None:
        currency = "USD"
        line_items = ["sku-1", "sku-2", "sku-3"]
        divisor = 0
        log.debug("charging order %s", order_id)
        amount / divisor  # raises ZeroDivisionError


    try:
        charge(order_id=1001, amount=49.99)
    except Exception:
        log.exception("charge failed")

When you install Rich as the global traceback handler (for *uncaught*
exceptions) you have finer control over which locals are shown.
``locals_hide_dunder`` (on by default) hides ``__dunder__`` names, and
``locals_hide_sunder`` hides ``_single`` underscore names::

    from rich.traceback import install

    install(
        show_locals=True,
        locals_hide_dunder=True,
        locals_hide_sunder=True,
        locals_max_length=10,
    )

See :class:`~rich.traceback.Traceback` for the full set of ``locals_*`` options,
all of which are also accepted by :func:`~rich.traceback.install`.


Suppressing framework frames
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

In an application built on a framework you usually only care about your own
frames. Pass the framework modules to ``tracebacks_suppress`` to collapse their
frames to a single line with no source::

    import logging

    import click

    from rich.logging import RichHandler

    logging.basicConfig(
        level=logging.INFO,
        format="%(message)s",
        datefmt="[%X]",
        handlers=[
            RichHandler(rich_tracebacks=True, tracebacks_suppress=[click])
        ],
    )


Terminal and file output together
---------------------------------

Production services want human-friendly, colored output in the terminal *and* a
plain, greppable record on disk. Use two handlers, each with its own formatter.

A subtle but important point: ``logging.basicConfig(format=...)`` applies the
*same* format to every handler. To give the console and the file different
layouts, set the formatter on each handler explicitly and pass only the
``handlers`` list::

    import logging
    from logging.handlers import RotatingFileHandler

    from rich.console import Console
    from rich.logging import RichHandler
    from rich.theme import Theme

    # 1. Console handler: colored, rich tracebacks, Rich owns the columns.
    console = Console(
        theme=Theme(
            {
                "logging.level.warning": "bold yellow",
                "logging.level.error": "bold red",
                "logging.level.critical": "bold white on red",
            }
        )
    )
    console_handler = RichHandler(
        console=console,
        rich_tracebacks=True,
        tracebacks_show_locals=True,
    )
    console_handler.setFormatter(logging.Formatter("%(message)s", datefmt="[%X]"))

    # 2. File handler: plain text, rotated, full metadata for later analysis.
    file_handler = RotatingFileHandler(
        "app.log",
        maxBytes=10 * 1024 * 1024,  # 10 MB per file
        backupCount=5,              # keep app.log.1 .. app.log.5
        encoding="utf-8",
    )
    file_handler.setFormatter(
        logging.Formatter(
            "%(asctime)s | %(levelname)-8s | %(name)s:%(lineno)d | %(message)s"
        )
    )

    logging.basicConfig(level=logging.DEBUG, handlers=[console_handler, file_handler])

    log = logging.getLogger("app")
    log.info("service ready")
    log.warning("disk usage at 82%%")

    try:
        {}["missing"]
    except Exception:
        log.exception("lookup failed")

The terminal shows colored, syntax-highlighted output while ``app.log`` receives
a clean line-per-record stream that tools like ``grep`` and log shippers can
parse. The tracebacks are written to the file by the standard library formatter,
so they remain plain text on disk.

Rich-rendered log files
^^^^^^^^^^^^^^^^^^^^^^^^

If you would rather keep Rich's column layout in the file as well, point a second
:class:`~rich.logging.RichHandler` at a :class:`~rich.console.Console` whose
``file`` is opened on disk. Because the destination is not a terminal, Rich
disables ANSI color automatically, leaving readable text::

    import logging

    from rich.console import Console
    from rich.logging import RichHandler

    log_file = open("app.log", "wt", encoding="utf-8")
    file_console = Console(file=log_file, width=120)

    logging.basicConfig(
        level=logging.DEBUG,
        format="%(message)s",
        datefmt="[%X]",
        handlers=[
            RichHandler(),                          # stdout, colored
            RichHandler(console=file_console),      # app.log, plain text
        ],
    )

    log = logging.getLogger("app")
    log.info("written to both the terminal and app.log")

.. note::
    Send operational logs to ``stderr`` (``Console(stderr=True)``) when ``stdout``
    is reserved for program output, such as in a CLI that emits machine-readable
    results.


Putting it together
-------------------

A drop-in ``logging_config.py`` that combines everything above — custom level
colors, rich tracebacks with locals, and dual terminal/file output — looks like
this::

    import logging
    from logging.handlers import RotatingFileHandler

    from rich.console import Console
    from rich.logging import RichHandler
    from rich.theme import Theme

    LEVEL_THEME = Theme(
        {
            "logging.level.debug": "dim cyan",
            "logging.level.info": "green",
            "logging.level.warning": "bold yellow",
            "logging.level.error": "bold red",
            "logging.level.critical": "bold white on red",
        }
    )


    def setup_logging(
        name: str = "app",
        level: int = logging.DEBUG,
        logfile: str = "app.log",
    ) -> logging.Logger:
        """Configure Rich console logging plus a rotating plain-text file log."""
        console_handler = RichHandler(
            console=Console(theme=LEVEL_THEME),
            rich_tracebacks=True,
            tracebacks_show_locals=True,
            locals_max_length=10,
            locals_max_string=80,
            markup=True,
        )
        console_handler.setFormatter(logging.Formatter("%(message)s", datefmt="[%X]"))

        file_handler = RotatingFileHandler(
            logfile, maxBytes=10 * 1024 * 1024, backupCount=5, encoding="utf-8"
        )
        file_handler.setFormatter(
            logging.Formatter(
                "%(asctime)s | %(levelname)-8s | %(name)s:%(lineno)d | %(message)s"
            )
        )

        logging.basicConfig(level=level, handlers=[console_handler, file_handler])
        return logging.getLogger(name)


    if __name__ == "__main__":
        log = setup_logging()
        log.debug("configuration loaded")
        log.info("worker pool size = 8")
        log.warning("[bold]degraded mode[/]", extra={"markup": True})

        try:
            raise RuntimeError("upstream timeout")
        except Exception:
            log.exception("request aborted")

.. warning::
    ``markup=True`` lets you embed :ref:`console_markup` in log messages, but any
    library that logs literal square brackets may then render unexpectedly.
    Prefer enabling markup per message via ``extra={"markup": True}`` when you do
    not control every logger.
