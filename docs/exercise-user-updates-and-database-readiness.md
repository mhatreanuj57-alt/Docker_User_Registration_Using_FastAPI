# Exercise user updates and database readiness

## Separate liveness from readiness

On a disposable stack compare GET / with GET /health while PostgreSQL is reachable.

The root identifies the service. Health also queries the database and should report connected.
