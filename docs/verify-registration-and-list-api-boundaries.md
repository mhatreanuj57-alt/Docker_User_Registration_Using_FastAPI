# Verify registration and list API boundaries

## Create a disposable user

Use the local /docs form for POST /users/register with a synthetic full name, example.com email, test phone and disposable password.

Expect 201 and a numeric ID. Keep the ID for later checks. The response should exclude password fields.
