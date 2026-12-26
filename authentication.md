# Username Enumeration via Different Responses

A write-up of the PortSwigger Web Security Academy lab *Username enumeration via different responses*, with notes on root cause, detection, and remediation from a defender's point of view.

---

## Background

**Authentication** is the process of verifying the identity of a user or client.

There are three main types of authentication factor:

- **Knowledge** — something you know (a password, a PIN)
- **Possession** — something you have (a phone, a security token)
- **Inherence** — something you are or do (biometrics, a behaviour pattern)

Authentication is often confused with authorization, but they are separate:

- **Authentication** verifies that a user is who they claim to be.
- **Authorization** verifies whether a user is allowed to do something.

This lab targets the authentication step: the login form leaks which usernames exist, which is the first step an attacker needs before brute-forcing a password.

---

## The vulnerability

The login form returns a **different response for a valid username than for an invalid one**. By watching those differences, an attacker can build a list of real usernames without knowing any passwords. Once a valid username is confirmed, the same form can be brute-forced for its password.

The attack runs in two separate phases. Usernames and passwords are never varied together — each phase changes only one field.

### Phase 1 — Enumerate the username

1. Capture a login request in Burp and send it to Intruder.
2. Mark the **username** field as the payload position. Keep the **password fixed** to a single arbitrary value for every request.
3. Load the candidate username wordlist and run the attack.
4. Compare the responses. One username produces a different result from all the others — in this case the error message changed from *"Invalid username"* to *"Incorrect password"*, which also changed the response **length**. Sorting by the Length column in Intruder makes the outlier obvious.

That changed response confirms the username is valid: the application only reaches the "incorrect password" branch once the username matches a real account.

### Phase 2 — Brute-force the password

1. Send a fresh login request to Intruder.
2. Fix the **username** to the valid one found in phase 1. Mark the **password** field as the payload position.
3. Load the candidate password wordlist and run the attack.
4. Watch the status code. Every failed attempt returns `200`; the correct password returns `302`, a redirect to the account page. That `302` is the success signal.

Logging in with the discovered credentials completes the lab.

> Note: Burp Community throttles Intruder on purpose, so the attack is slow but works fine for a short wordlist. Turbo Intruder or `ffuf` do the same job far faster for real engagements.

---

## Root cause

The real flaw is **verbose, non-uniform responses**: the application distinguishes a valid username from an invalid one in what it sends back.

The change in response *length* is the symptom I used to detect it, not the cause. The length changed only because the error message changed ("Invalid username" vs "Incorrect password"). Any observable difference — message text, status code, or response time — leaks the same information. For example, even with identical messages, a valid username can be slightly slower because the server spends time hashing and checking the submitted password.

---

## Detection (defender's view)

This is where a login attack shows up in logs. The pattern to alert on:

- A high volume of login attempts from a single source in a short window.
- Attempts spread across **many different usernames** (enumeration) or many passwords against **one username** (brute-force).
- A run of failures (`200` / 401) followed by a sudden **success** (`302`).

That failure-then-success sequence is the critical signal: it means an attack worked. It should raise an immediate alert, and ideally trigger a step-up challenge, a session hold, or a notification to the affected account.

Access logs alone will show the attempts, but the value is in correlating them — rate, username spread, and the success that follows the failures — not just reading raw entries.

---

## Remediation

The two problems need two different fixes.

**To stop enumeration:**
- Return a single generic message for every failed login (e.g. *"Invalid username or password"*).
- Keep responses identical in content, length, and timing regardless of whether the username exists. Avoid short-circuiting the password check when the username is invalid, as that is what creates the timing difference.

**To stop brute-force:**
- Rate limit login attempts per source and per account.
- Add CAPTCHA or a progressive delay after a number of failures.
- Require multi-factor authentication, so a correct password alone is not enough.

Rate limiting does **not** fix username enumeration — only uniform responses do. These are separate controls for separate weaknesses, and a remediation report should keep them apart.

---
---

## The vulnerability

The login form returns a **very subtly error response different on the response message like a fullstop(.)**. By watching those differences, an attacker can build a list of real usernames without knowing any passwords. Once a valid username is confirmed, the same form can be brute-forced for its password.

The attack runs in two separate phases. Usernames and passwords are never varied together — each phase changes only one field.

### Phase 1 — Enumerate the username

1. Capture a login request in Burp and send it to Intruder.
2. Mark the **username** field as the payload position. Keep the **password fixed** to a single arbitrary value for every request.
3. Load the candidate username wordlist and run the attack.
4. Compare the responses. One username produces a different result from all the others — in this case the error message changed from *"Invalid username or password."* to *"Invalid username or password"*,

That changed response confirms the username is valid: the application only reaches the "Invalid username or password" branch once the username matches a real account.

### Phase 2 — Brute-force the password

1. Send a fresh login request to Intruder.
2. Fix the **username** to the valid one found in phase 1. Mark the **password** field as the payload position.
3. Load the candidate password wordlist and run the attack.
4. Watch the status code. Every failed attempt returns `200`; the correct password returns `302`, a redirect to the account page. That `302` is the success signal.

Logging in with the discovered credentials completes the lab.

> Note: Burp Community throttles Intruder on purpose, so the attack is slow but works fine for a short wordlist. Turbo Intruder or `ffuf` do the same job far faster for real engagements.

---

## Root cause

The real flaw is **consistanct error message**: the application distinguishes a valid username from an invalid one in what it sends back.

Any observable difference — message text.

---

## Detection (defender's view)

This is where a login attack shows up in logs. The pattern to alert on:

- A high volume of login attempts from a single source in a short window.
- Attempts spread across **many different usernames** (enumeration) or many passwords against **one username** (brute-force).
- A run of failures (`200` / 401) followed by a sudden **success** (`302`).

That failure-then-success sequence is the critical signal: it means an attack worked. It should raise an immediate alert, and ideally trigger a step-up challenge, a session hold, or a notification to the affected account.

Access logs alone will show the attempts, but the value is in correlating them — rate, username spread, and the success that follows the failures — not just reading raw entries.

---

## Remediation

The two problems need two different fixes.

**To stop enumeration:**
- Return a single generic message for every failed login (e.g. *"Invalid username or password"*).
- Keep responses identical in content, length, and timing regardless of whether the username exists. Avoid short-circuiting the password check when the username is invalid, as that is what creates the timing difference.

**To stop brute-force:**
- Rate limit login attempts per source and per account.
- Add CAPTCHA or a progressive delay after a number of failures.
- Require multi-factor authentication, so a correct password alone is not enough.

Rate limiting does **not** fix username enumeration — only uniform responses do. These are separate controls for separate weaknesses, and a remediation report should keep them apart.

---
---

## The vulnerability

The login form returns a **Username enumeration via response timing**. By watching those differences, an attacker can build a list of real usernames without knowing any passwords. Once a valid username is confirmed, the same form can be brute-forced for its password. but in this case we have a http rate limiting. and it will block for 30 minitus.

The attack runs in two separate phases. Usernames and passwords are never varied together — each phase changes only one field.

### Phase 1 — Enumerate the username and and bypass X-Forwarded-For 

1. Capture a login request in Burp and send it to Intruder.
2. Mark the **username** field as the payload position. and also add payload for **X-Forwarded-For**  Keep the **password fixed** to a single arbitrary value for every request.
3. Load the candidate username and X-Forwarded-For wordlist and run the attack. 
4. Compare the responses. One username produces a different result from all the others — response time shows significant difference.
5. Make sure to use pitchfork attack then start the attack


### Phase 2 — Brute-force the password 

1. Send a fresh login request to Intruder.
2. Fix the **username** to the valid one found in phase 1. Mark the **password**  and **X-Forwarded-For** field as the payload position.
3. Load the candidate password wordlist and run the attack.
4. Watch the status code. Every failed attempt returns `200`; the correct password returns `302`, a redirect to the account page. That `302` is the success signal.

Logging in with the discovered credentials completes the lab.

---

## Root cause

The real flaw is **consistanct error message**: the application distinguishes a valid username from an invalid one in what it sends back.

Any observable difference — message text.

---

## Remediation

The two problems need two different fixes.

**To stop X-Forwarded-For:**
- To stop X-Forwarded-For bypass, ensure your trusted proxy overwrites the header and your application only trusts it from known proxy IPs

---



## Lessons

- Enumeration is a low-severity finding on its own, but it is the foundation for credential stuffing and targeted brute-force, so it is worth reporting and fixing.
- The same leak can appear on registration and password-reset pages, not just login. Those are worth checking too.
- Finding the bug is only half the work. Explaining the root cause, how to detect it in production, and how to fix each part is what turns a lab solve into a professional finding.
