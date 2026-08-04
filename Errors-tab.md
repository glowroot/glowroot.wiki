The **Errors** tab lists exceptions and error events associated with Glowroot **traced transactions**, not a tail of your application log file.

## Not catalina.out

Glowroot does **not** replace `catalina.out`, Logback files, or centralized log search. If you need every stack trace regardless of tracing, use your logging platform. The Errors tab only shows what the agent attached to a transaction trace or error pipeline.

## Tied to traced transactions

An error appears when:

- An exception propagates through an instrumented transaction boundary, or
- The logging/error [[Plugins]] record an error event linked to the active trace context.

Requests that finish quickly **below the slow threshold** may never produce a stored trace — and their errors may be missing here even if they appear in logs. Adjust [[Transaction configuration]] if you need more error visibility via tracing.

## Logger plugins

Many errors arrive through **Logger** [[Plugins]] (Logback, Log4j, JUL, etc.) that map log ERROR/WARN lines with throwables into the error store. Plugin enablement and log level still matter: disabled logger instrumentation or filtered log levels reduce Errors tab volume.

## No global "disable Errors"

There is **no single switch** to turn off the Errors tab globally. Control exposure via:

- **Roles** — restrict who sees errors in the UI
- **Logger** plugin settings — reduce captured log-derived errors

Disabling all Logger plugins stops most log-sourced errors but does not remove exception capture from servlet/Spring transaction boundaries where plugins still report failures.

## See also

- [[Plugins]] — Logger and framework error capture
- [[Transaction configuration]] — slow threshold vs error visibility
- [[What Glowroot does not do]] — not a log aggregator or full stderr mirror
