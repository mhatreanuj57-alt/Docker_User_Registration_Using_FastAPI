# Verify registration and list API boundaries

## Create a disposable user

Use the local /docs form for POST /users/register with a synthetic full name, example.com email, test phone and disposable password.

Expect 201 and a numeric ID. Keep the ID for later checks. The response should exclude password fields.

## Check case-insensitive duplicates

Repeat the local registration with a different case for the same email.

Expect 409. Confirm the user list contains one record for that address.
