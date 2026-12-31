# Exercise user updates and database readiness

## Separate liveness from readiness

On a disposable stack compare GET / with GET /health while PostgreSQL is reachable.

The root identifies the service. Health also queries the database and should report connected.

## Check unavailable database behavior

Start a separate local test stack with a deliberately unavailable database address and request /health.

Expect 503. Capture the status and generic message without logging connection strings.

## Reject an empty edit

Send an empty JSON object to PUT /users/{user_id} for an existing test record.

Expect 422. Read the record again to confirm no fields changed.

## Protect an existing email

Create two disposable records and try updating the second to the first email.

Expect 409 and verify both original addresses remain readable.

## Check deletion lifecycle

Delete only a synthetic user in a disposable database, then fetch that ID again.

Expect an empty 204 response followed by 404 on retrieval.
