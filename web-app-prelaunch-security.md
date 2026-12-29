# Web App Pre-Launch Security Checklist

For founders and developers about to ship a web app or API. Test only systems you own or have written permission to test.

## 1. Access control

☐ Check on the server, for every request, that this user may access this record

☐ Try reading and changing another account's data by swapping IDs (IDOR)

☐ Confirm normal users cannot reach admin pages or admin API routes

## 2. Login and sessions

☐ Hash passwords with Argon2id, bcrypt or scrypt

☐ Rate limit login, signup, password reset and one-time codes

☐ Make reset links single use and short lived

☐ Set session cookies to Secure, HttpOnly and SameSite

☐ Offer two-factor login, and require it for administrators

## 3. Input and output

☐ Use parameterised queries for every database call

☐ Encode output to prevent cross-site scripting and add a Content Security Policy

☐ Protect state-changing requests against CSRF

☐ Restrict file uploads by type and size, and store them outside the web root

☐ Block server-side requests to internal addresses (SSRF)

## 4. Secrets and configuration

☐ Keep keys and passwords out of the source code and the browser bundle

☐ Make sure .env, .git and backup files are not publicly reachable

☐ Turn off debug mode and detailed error messages in production

☐ Force HTTPS and set HSTS

☐ Allow only the origins you need in CORS

## 5. Dependencies, logging and recovery

☐ Scan dependencies and update the vulnerable ones

☐ Log logins, permission failures and admin actions, without logging secrets

☐ Test that backups restore

☐ Decide who responds to an incident and how keys get rotated

A checklist does not replace manual testing: business logic flaws need a person to look.

Need help? https://bugpentest.com | https://www.fiverr.com/adhikary2019 | https://www.upwork.com/freelancers/~01fa1215fafe8fd56b
