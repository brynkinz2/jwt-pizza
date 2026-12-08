# Attacks for Chloe Sneddon and Brynlee Tew

## Self Attacks

#### Brynlee Tew

**Attack 1: Intruder Brute Force Password Attack**
| Item | Result |
|------|------:|
| Date | December 8, 2026 |
| Target | pizza.brynleespizza.click |
| Classification | Broken Authentication (Identification and Authentication Failures) |
| Severity | 1 - Low |
| Description | Used Burp Intruder to send a list of candidate passwords against the login endpoint (PUT /api/auth). The application correctly returned a successful response only for the valid password and failed for all incorrect attempts, with no evidence of account lockout, CAPTCHA, or rate limiting triggered during the attack. |
| Images | screenshot |
| Corrections | None made. No password was successfully cracked and the app behaved correctly, but adding rate limiting or account lockout after repeated failures would further harden the login endpoint against larger-scale brute force attempts. |

**Attack 2: Sequencer Token Entropy Analysis**
| Item | Result |
|------|------:|
| Date | December 8, 2026 |
| Target | pizza.brynleespizza.click |
| Classification | Broken Authentication (Identification and Authentication Failures) / Cryptographic Failures |
| Severity | 2 - Medium |
| Description | Used Burp Sequencer to capture and analyze auth tokens issued by the login endpoint. The overall quality of randomness was rated "extremely poor," with effective entropy estimated at only 4 bits at a 1% significance level. Low entropy in the token could make it easier for an attacker to predict or forge valid tokens. |
| Images | add screenshot|
| Corrections | make changes |

**Attack 3: JWT Algorithm/Signature Tampering**
| Item | Result |
|------|------:|
| Date | December 8, 2026 |
| Target | pizza.brynleespizza.click |
| Classification | Broken Authentication (Identification and Authentication Failures) |
| Severity | 0 - Unsuccessful |
| Description | Attempted to escalate privileges by decoding the JWT payload, changing the role claim, and re-encoding it while reattaching the original signature. Sent the modified token to an authenticated endpoint. The server rejected the tampered token with an unauthorized response, indicating signature verification is correctly enforced. |
| Images | Screenshot of Repeater request/response showing the rejected (unauthorized) response to the tampered token. |
| Corrections | None needed. The application correctly validated the token signature and rejected the modified payload. |


| Item | Result |
|------|------:|
| Date | x | 
| Target | x | 
| Classification | x |
| Severity | x |
| Description | x |
| Images | x |
| Corrections | x |

