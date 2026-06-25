# BOLA / IDOR Notes

## Definition
Broken Object Level Authorization happens when an API does not verify whether the authenticated user is allowed to access the requested object.

## Example
A user changes /users/1001 to /users/1002 and accesses another user's data.

## Fix
Enforce server-side object ownership checks on every request.
