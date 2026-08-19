# Logging

Package-wide logging for lanfear.

A single logger named `"lanfear"` is configured when the package is imported;
every module logs through a child of it (`logging.getLogger(__name__)`), so all
records flow to one handler. Control the verbosity from a calling script with
[`set_verbosity()`](#lanfear._logging.set_verbosity):

```default
import lanfear as lf

lf.set_verbosity("INFO")
```

The default level is `WARNING`. Messages are written to stderr and, because the
package logger does not propagate, do not interfere with the application’s root
logging configuration.

<a id="lanfear._logging.get_logger"></a>

### get_logger(name=None)

Return the package logger or a named child of it.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **name** | [*str*](https://docs.python.org/3/library/stdtypes.html#str) *,* *optional* | A dotted module name (typically `__name__`). If None or equal to the package name, the root package logger is returned. |

* **Returns:**
  **logger** – The requested logger; a child of the `"lanfear"` logger.
* **Return type:**
  [logging.Logger](https://docs.python.org/3/library/logging.html#logging.Logger)

<a id="lanfear._logging.configure"></a>

### configure(level=30)

Attach the default stderr handler to the package logger.

Called once when the package is imported. It is idempotent: calling it again
will not add a duplicate handler.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **level** | [*int*](https://docs.python.org/3/library/functions.html#int) *or* [*str*](https://docs.python.org/3/library/stdtypes.html#str) *,* *optional* | Initial verbosity level (default `logging.WARNING`). |

* **Returns:**
  **logger** – The configured package logger.
* **Return type:**
  [logging.Logger](https://docs.python.org/3/library/logging.html#logging.Logger)

<a id="lanfear._logging.set_verbosity"></a>

### set_verbosity(level)

Set the verbosity of the lanfear package logger.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **level** | [*int*](https://docs.python.org/3/library/functions.html#int) *or* [*str*](https://docs.python.org/3/library/stdtypes.html#str) | A logging level: an integer (e.g. `logging.INFO`) or a level name such as `"DEBUG"`, `"INFO"`, `"WARNING"`, `"ERROR"` or `"CRITICAL"`. |

* **Returns:**
  **level** – The numeric level that was set.
* **Return type:**
  [int](https://docs.python.org/3/library/functions.html#int)
