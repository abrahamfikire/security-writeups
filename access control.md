# Access Control — PortSwigger Web Security Academy

**Author:** Abreham Fikire | **Date:** December 2026

## Concept
Access control decides what a user is allowed to do. The rule: the server
must enforce it on every request, using the session — never trust a role,
ID, or permission sent by the browser.

- **Vertical:** a lower-privilege user reaches higher-privilege (admin) functions.
- **Horizontal:** a user reaches another user's data at the same level.

## Lab 1 — Unprotected admin functionality
- **Flaw:** the admin panel had no access check; it was only hidden (security by obscurity).
- **Found:** /robots.txt disclosed the admin path under Disallow.
- **Exploited:** browsed directly to the path and deleted the target user.
- **Fix:** enforce a server-side role check on every admin function.

## Lab 2 — Unprotected admin functionality with unpredictable URL
- **Flaw:** the admin panel had no access control; it was only protected by an unpredictable URL (security by obscurity).
- **Found:** the admin URL was disclosed in the page's JavaScript.
- **Exploited:** took the admin URL from the client-side code and deleted an account as admin.
- **Fix:** enforce server-side access control on every admin function; never rely on a secret URL.

## Lab 3 — User role controlled by request parameter
- **Flaw:** the user's role was stored in a client-side cookie the browser can edit, and the server trusted it.
- **Found:** the cookie held an Admin=true/false flag.
- **Exploited:** changed the flag from false to true to gain admin.
- **Fix:** the server must decide the role from its own data; never trust a value sent by the client.

## Lab 4 — User role can be modified in user profile (mass assignment)
- **Flaw:** the email-update request accepted a roleid field the server should never accept (mass assignment), allowing privilege escalation from user to admin.
- **Found:** the profile response leaked roleid, and the update request accepted it back.
- **Exploited:** set roleid to 2 in the request, became admin, and deleted users.
- **Fix:** the server must ignore any role field sent by the client; roles change only through a separate admin-only path.

## Lab 5 — User ID controlled by request parameter (IDOR)
- **Flaw:** horizontal privilege escalation — the account page chose which user to show from an id parameter the browser controls.
- **Found:** changing id from wiener to carlos returned carlos's account, including his API key.
- **Exploited:** read another user's data (and API key) while logged in as wiener.
- **Fix:** don't take the user ID from the request; serve data based on the logged-in session, and check the record belongs to that user.

## Real-world case
In December 2026, researcher Eaton Zveare disclosed that government immigration
and e-visa systems across several countries — Ethiopia's e-visa admin portal
among them — exposed applicants' passport and travel data, reportedly around
1.3 million records, and allowed visa decisions to be taken from the admin side.
Reported and since patched, it is broken access control at national scale — the
exact same class as these five labs. The admin functions were reachable, and the
server never properly asked "who are you, and are you allowed to do this?"

## Lessons
- Identity and permissions come from the **session**, enforced **server-side**, on **every request**.
- A hidden URL, a client cookie, or a request parameter is never a security control.
- Automated scanners rarely catch access-control bugs — they must be tested by hand.
