# API Access Control (IDOR) Testing Checklist

For developers and testers. Test only APIs you own or have written permission to test, preferably on a staging copy with made-up data.

## 1. Prepare

☐ Create at least two accounts in two different organisations, plus one account for each role

☐ List every endpoint, including old API versions, mobile-only and admin routes

☐ Note every identifier a client can send: path, query, body, headers, cookies and tokens

## 2. Object level access (IDOR)

☐ Signed in as user A, request user B's record by its ID

☐ Repeat for read, update, delete, export and download, not only GET

☐ Check nested IDs, for example your own project with another user's file

☐ Check bulk and list endpoints, search filters and IDs sent inside arrays

☐ Do not rely on random IDs: they can leak, so the server must still check ownership

## 3. Function and role level access

☐ Call admin routes with a normal user's token

☐ Try another HTTP method on the same route

☐ Call protected routes with no token, an expired token and a logged-out token

## 4. Field level access

☐ Add fields such as role, owner_id or price to create and update requests (mass assignment)

☐ Check responses for data the user should not see

## 5. Tenants and tokens

☐ Change the tenant or organisation ID in the request and confirm it is refused

☐ Verify token signature, expiry and audience on the server

☐ Check that exports, webhooks, file links and live connections enforce the same rules

## 6. Fix and keep it fixed

☐ Deny by default and check ownership in one shared place on the server

☐ Take the user and tenant from the session, never from the request body

☐ Add automated tests that fail when one account can reach another's data

Need help? https://bugpentest.com | https://www.fiverr.com/adhikary2019 | https://www.upwork.com/freelancers/~01fa1215fafe8fd56b
