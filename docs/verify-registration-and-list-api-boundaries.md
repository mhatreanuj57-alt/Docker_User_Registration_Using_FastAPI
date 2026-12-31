# Verify registration and list API boundaries

## Create a disposable user

Use the local /docs form for POST /users/register with a synthetic full name, example.com email, test phone and disposable password.

Expect 201 and a numeric ID. Keep the ID for later checks. The response should exclude password fields.

## Check case-insensitive duplicates

Repeat the local registration with a different case for the same email.

Expect 409. Confirm the user list contains one record for that address.

## Check whitespace-only names

Send a fresh registration with three spaces as full_name and otherwise valid fields.

Expect 422 because trimming leaves fewer than two characters.

## Check phone length after trimming

Try six digits surrounded by spaces and then seven digits with the same surrounding whitespace.

The shorter phone should fail validation. The accepted record should expose the trimmed value.

## Validate pagination bounds

Call GET /users with skip=-1, limit=0 and limit=101 in separate requests.

Each invalid parameter should produce 422. Verify limit=100 is accepted.
