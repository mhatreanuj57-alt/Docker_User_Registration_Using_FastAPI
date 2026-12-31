# Exercise user updates and database readiness

## Separate liveness from readiness

On a disposable stack compare GET / with GET /health while PostgreSQL is reachable.

The root identifies the service. Health also queries the database and should report connected.

## Check unavailable database behavior

Start a separate local test stack with a deliberately unavailable database address and request /health.

Expect 503. Capture the status and generic message without logging connection strings.
