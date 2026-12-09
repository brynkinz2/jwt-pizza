# Attacks for Chloe Sneddon and Brynlee Tew

## Self Attacks

### Brynlee Tew

**Attack 1: Intruder Brute Force Password Attack**
| Item | Result |
|------|:------|
| Date | December 8, 2026 |
| Target | pizza.brynleespizza.click |
| Classification | Broken Authentication (Identification and Authentication Failures) |
| Severity | 1 - Low |
| Description | Used Burp Intruder to send a list of candidate passwords against the login endpoint (PUT /api/auth). The application correctly returned a successful response only for the valid password and failed for all incorrect attempts, with no evidence of account lockout, CAPTCHA, or rate limiting triggered during the attack. |
| Images | ![attack 1](bryn_att1.png) |
| Corrections | None made. No password was successfully cracked and the app behaved correctly, but adding rate limiting or account lockout after repeated failures would further harden the login endpoint against larger-scale brute force attempts. |

**Attack 2: Sequencer Token Entropy Analysis**
| Item | Result |
|------|:------|
| Date | December 8, 2026 |
| Target | pizza.brynleespizza.click |
| Classification | Broken Authentication (Identification and Authentication Failures) / Cryptographic Failures |
| Severity | 2 - Medium |
| Description | Replaced the hardcoded/weak JWT signing secret with a 256-bit cryptographically random secret stored in an environment variable, and added a random jti (JWT ID) claim to each token payload using crypto.randomUUID() to increase per-token entropy. Re-ran Burp Sequencer against freshly issued tokens and confirmed the effective entropy improved significantly from the original "extremely poor" rating. |
| Images | ![attack 2](bryn_att2.png) | 
| Corrections | make changes |

**Attack 3: JWT Algorithm/Signature Tampering**
| Item | Result |
|------|:------|
| Date | December 8, 2026 |
| Target | pizza.brynleespizza.click |
| Classification | Broken Authentication (Identification and Authentication Failures) |
| Severity | 0 - Unsuccessful |
| Description | Attempted to escalate privileges by decoding the JWT payload, changing the role claim, and re-encoding it while reattaching the original signature. Sent the modified token to an authenticated endpoint. The server rejected the tampered token with an unauthorized response, indicating signature verification is correctly enforced. |
| Images | ![attack 3](bryn_att3.png) |
| Corrections | None needed. The application correctly validated the token signature and rejected the modified payload. |

**Attack 4: Broken Access Control - Unauthorized Franchise Deletion**
| Item | Result |
|------|:------|
| Date | December 8, 2026 |
| Target | pizza-service.brynleespizza.click |
| Classification | Broken Access Control |
| Severity | 3 - High |
| Description | Tested whether admin-only functionality enforces server-side role checks. Attempting to create a franchise (POST /api/franchise) using a diner-level account was correctly rejected. However, sending a DELETE request to the franchise endpoint (DELETE /api/franchise/:id) using the same diner token succeeded, allowing a non-admin user to delete a franchise. This indicates inconsistent authorization enforcement across admin endpoints - creation is protected, but deletion is not. |
| Images | ![attack 4](bryn_att4.png) |
| Corrections | Added server-side middleware to the DELETE /api/franchise/:id route that verifies the requesting user's role claim includes admin before processing the request, matching the existing check already present on the franchise creation route. Re-tested with a diner-level token and confirmed the request is now correctly rejected. |

**Attack 5: SQL Injection via Profile Name Field**
| Item | Result |
|------|:------|
| Date | December 9, 2026 |
| Target | pizza-service.brynleespizza.click |
| Classification | Injection (SQL Injection) |
| Severity | 2 - Medium |
| Description | While testing the profile "name" field for XSS, an injected payload containing a single quote caused a backend SQL syntax error, revealing that user input is concatenated directly into a SQL query rather than parameterized. Follow-up testing with the payload test' OR '1'='1 against PUT /api/user/4 returned a 200 OK response, but instead of storing the literal string, the name field was overwritten with "1" - indicating the OR '1'='1' clause was evaluated as SQL logic rather than treated as plain text. This confirms the endpoint is vulnerable to SQL injection, though in this instance it only affected the authenticated user's own record. |
| Images | ![attack 5](bryn_att5.png) |
| Corrections | Replaced the string-concatenated SQL query on the user update endpoint with a parameterized query/prepared statement, so user input is treated strictly as data and can no longer alter query logic. Re-tested with the original injection payloads (test' and test' OR '1'='1) and confirmed both are now stored literally as plain text with no SQL errors or logic evaluation. |


### Chloe Sneddon

| Item | Result |
|------|:------|
| Date | 12/08 | 
| Target | pizza.chloesneddon.com | 
| Classification | Broken Access Control |
| Severity | 4 |
| Description | Used Burp interpreter to attempt a series of common password to a known username through PUT api/auth. Empty password field succeeded |
| Images | ![attack 1](chloe_attack_1.png) |
| Corrections | added a check for non-empty password in service in database.js |

| Item | Result |
|------|:------|
| Date | 12/08 | 
| Target | pizza.chloesneddon.com |
| Classification | Cryptographic Failures |
| Severity | 4 |
| Description | used Burp sequencer to find patterns in authentication through PUT /api/auth. Authentication Tokens were found to not  becompletely random and can therefore be guessed |
| Images | ![pt 1](chloe_attack_2_1.png) ![](chloe_attack_2_2.png) |
| Corrections | Secured auth tokens through additional use of a uuid to add complexity and randomness to auth token |

| Item | Result |
|------|:------|
| Date | 12/08 | 
| Target | pizza.chloesneddon.com |
| Classification | Mishandled Exceptions |
| Severity | 0 |
| Description | Attempted to find a mishandled exception when a logout attempt is executed more than once. No sensitive data was returned |
| Images | ![](chloe_attack_3.png) |
| Corrections | No needed corrections |

| Item | Result |
|------|:------|
| Date | 12/08 | 
| Target | pizza.chloesneddon.com |
| Classification | Broken Access Control |
| Severity | 1 |
| Description |  Gained a franchise list data without an authentication token. Burp Repeater Get /api/franchise |
| Images | ![](chloe_attack_4.png) |
| Corrections | added authentication requirements to GET /api/franchise request |

| Item | Result |
|------|:------|
| Date | 12/08 | 
| Target | pizza.chloesneddon.com |
| Classification | Mishandled Exceptions |
| Severity | 1 |
| Description | Using Burp comparer, I discovered that the error message for a failed login (PUT /api/auth) returns information about service configuration and files. |
| Images | ![](chloe_attack_5.png) |
| Corrections | I figured out that all 500 and default errors contain the full stack trace. I fixed this by removing the trace message from the response object.     |

## Peer Attacks

### Brynlee's attacks on Chloe
**Attack 1: SQL Injection via Profile Name Field**
| Item | Result |
|------|:------|
| Date | December 9, 2026 |
| Target | pizza.chloesneddon.com |
| Classification | Injection (SQL Injection) |
| Severity | 0 - Unsuccessful |
| Description | Attempted SQL injection via the profile name update endpoint (PUT /api/user/:id), using a single quote and a logic-based payload (test' OR '1'='1'). Both payloads were stored literally as plain text in the name field, with no SQL errors and no evidence of the injected logic being evaluated by the database. This indicates the endpoint properly escapes or parameterizes user input before executing the query. |
| Images | ![](att_on_chloe1.png) |
| Corrections | None needed - the endpoint correctly handled the injection attempt. |

**Attack 2: Broken Access Control - Unauthorized Franchise Deletion**
| Item | Result |
|------|:------|
| Date | December 9, 2026 |
| Target | pizza.chloesneddon.com |
| Classification | Broken Access Control |
| Severity | 3 - High |
| Description | Tested whether admin-only franchise endpoints enforce server-side role checks using a diner-level account. Attempting to create a franchise (POST /api/franchise) with a diner token was correctly rejected. However, sending a DELETE request to the franchise endpoint (DELETE /api/franchise/:id) using the same diner token succeeded, allowing a non-admin user to delete a franchise. This shows inconsistent authorization enforcement - the create route checks the role, but the delete route does not. |
| Images | ![](att_on_chloe2.png) |
| Corrections | |

**Attack 3: Insecure Direct Object Reference (IDOR) on User Profile Update**
| Item | Result |
|------|:------|
| Date | December 9, 2026 |
| Target | pizza.chloesneddon.com |
| Classification | Broken Access Control (IDOR) |
| Severity | 0 - Unsuccessful |
| Description | The application exclusively uses a self-referential /api/user/me pattern for profile reads, with the sole exception being the profile name update endpoint, which takes a numeric user ID directly in the request path. Attempted to modify another user's name by sending a PUT request to that endpoint with a different user's ID while authenticated as a diner-level account. The server returned an unauthorized response, correctly rejecting the request and confirming that ownership is verified server-side rather than trusted from the client-supplied ID. |
| Images | ![](att_on_chloe3.png) |
| Corrections | None needed - the endpoint correctly enforces ownership checks server-side, independent of what IDs the client sends. |

**Attack 4: Mass Assignment via Registration Endpoint**
| Item | Result |
|------|:------|
| Date | December 9, 2026 |
| Target | pizza.chloesneddon.com |
| Classification | Broken Access Control (Mass Assignment) |
| Severity | 0 - Unsuccessful |
| Description | Attempted privilege escalation by registering a new account via POST /api/auth with an added "roles":[{"role":"admin"}] field injected into the request body, alongside the standard name/email/password fields. The server ignored the client-supplied roles field and defaulted the new account to the diner role. Confirmed via the response body and by logging in as the new account, which only had standard diner-level access and privileges. |
| Images | ![](att_on_chloe4_1.png) ![](att_on_chloe4_2.png) |
| Corrections | None needed - the registration endpoint correctly disregards client-supplied role data and assigns roles server-side. |

**Attack 5: Price Tampering via Order Submission**

| Item | Result |
|------|:------|
| Date | December 9, 2026 |
| Target | pizza.chloesneddon.com |
| Classification | Broken Access Control / Business Logic Vulnerability |
| Severity | 2 - Medium |
| Description | The order submission endpoint (POST /api/order) accepts a client-supplied "price" field for each item rather than calculating the price server-side from the menu. Modified the price field in the request body to both $0.00 and $5000 for order items, and the server accepted both without validation, confirming that a user could place orders for free or with arbitrary manipulated prices. |
| Images | ![](att_on_chloe5.png) |
| Corrections |  |


### Chloe's Attacks on Brynlee
| Item | Result |
|------|------:|
| Date | 12/09 | 
| Target | pizza.brynleespizza.click | 
| Classification | Mishandled Exceptions |
| Severity | 1 |
| Description | Using Burp comparer, I discovered that the error message for a failed login (PUT /api/auth) returns information about service configuration and files. |
| Images | ![](attack_on_bryn_1.png) |
| Corrections | Updated the global error-handling middleware so error responses sent to the client only include a generic, safe message rather than the raw stack trace or internal configuration details. Full error details are still logged server-side for debugging. Re-tested the failed login flow and confirmed the response no longer exposes service configuration or file information. |

| Item | Result |
|------|------:|
| Date | 12/09 | 
| Target | pizza.brynleespizza.click | 
| Classification | Cryptographic Failures |
| Severity | 4 |
| Description | used Burp sequencer to find patterns in authentication through PUT /api/auth. Authentication Tokens were found to not  becompletely random and can therefore be guessed |
| Images | ![](attack_on_bryn_2.png) |
| Corrections | Replaced the JWT signing secret with a 256-bit cryptographically random secret stored in an environment variable, and added a random jti (JWT ID) claim to each token to increase entropy. Re-ran Burp Sequencer against freshly issued tokens and confirmed entropy improved significantly from the original "extremely poor" rating. |

| Item | Result |
|------|------:|
| Date | 12/09 | 
| Target | pizza.brynleespizza.click | 
| Classification | Broken Access Control |
| Severity | 4 |
| Description | Used Burp interpreter to attempt a series of common password to a known username through PUT api/auth. Empty password field succeeded |
| Images | ![attack 1](attack_on_bryn_3.png) |
| Corrections | Added validation to the login endpoint that rejects requests with an empty, null, or missing password before any credential check occurs, returning a standard unauthorized error. Re-tested with an empty password field and confirmed the login attempt is now correctly rejected. |

| Item | Result |
|------|------:|
| Date | 12/09 | 
| Target | pizza.brynleespizza.click | 
| Classification | Broken Access Control |
| Severity | 0 |
| Description | Attempted to order pizza's without authentication token. unauthorized error was returned |
| Images | ![](attack_on_bryn_4.png) |
| Corrections | None needed |

| Item | Result |
|------|------:|
| Date | 12/09 | 
| Target | pizza.brynleespizza.click | 
| Classification | Mishandled Exceptions |
| Severity | 1 |
| Description | Attempted to inject into an sql query. Error message provided details about configuration of the query and exposes potential for an injection attack to be possible. |
| Images | ![](attack_on_bryn_5.png) |
| Corrections | Updated the global error-handling middleware so SQL and other internal errors no longer return raw query or configuration details to the client, returning a generic error message instead. Re-tested the injection attempt and confirmed the response no longer exposes query configuration details. |



## Summary of Learnings
This deliverable was very cool for both of us to be able to explore not only vulnerabilities in security, but also software to find those vulnerabilities. Because in our school environment, website security is usually low stakes, it created an opportunity for us to see how important code structure is. It allowed us to see our code from a consumer POV and recognize things that we wouldn't want accessible in an attack. 

One thing that we noticed was that auth tokens in JWT were not originally very random. In our old state of code, it would have been very easy for an attacker to brute force guess other users tokens, which is dangerous when on a website with sensitive data. Another cool thing to see was how there were levels to security, and it is important to prioritize protecting against the more severe attacks. For example, with tokens, it would obviously be bad if someone got into our JWT account by guessing our token, but it would be worse if when they got in, they had access to our password. So there was a second layer of protection in that way.

Another big one that was not expected was error handling leaking information. We realized how important to have clean error handling so as not to expose sensitive information in those error messages. This was not something we have ever noticed in our projects throughout school, because when we are the only ones testing our code, its easy to miss things. Overall, we learned a lot about better systems for finding vulnerabilities, as well as how to tighten our security to avoid those vulnerabilities.
