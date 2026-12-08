Garrett Thomas and Abbie Barton

# Self Attacks
## Abbie
### Test 1: 
| Item | Result |
| --- | --- |
| Date | Dec 8, 2026 |  
| Target | https://pizza.abbiebarton.click |  
| Classification | Broken Access Control |  
| Severity | 3 |  
| Description | In Burp, logged in as admin and created a franchise, then logged in as a diner and used the diner's credentials to call the delete-franchise endpoint. It returned 200 even though a diner isn't an admin. |  
| Images | <img width="1161" height="496" alt="Screenshot 2026-12-08 at 11 42 03 AM" src="https://github.com/user-attachments/assets/c758020a-1c82-4e2f-b306-36c1c26dc85a" /> |  
| Corrections | Locked down the admin endpoints so non-admins can't make admin-only calls, specifically the delete-franchise endpoint. |  

### Test 2: 
| Item | Result |
| --- | --- |
| Date | Dec 8, 2026 |  
| Target | https://pizza.abbiebarton.click |  
| Classification | Identification and Authentication Failures |  
| Severity | 1 |  
| Description | Sent a create-franchise request to Repeater and tampered with the token three ways: removed it entirely, replaced it with 'faketoken', and deleted the last ~10 characters. All three returned 401 Unauthorized. |  
| Images | <img width="1162" height="500" alt="Screenshot 2026-12-08 at 11 43 25 AM" src="https://github.com/user-attachments/assets/20620659-a0c2-45ed-9049-cccde25ec681" /> |  
| Corrections | None needed - token validation is working correctly. |  

### Test 3: 
| Item | Result |
| --- | --- |
| Date | Dec 8, 2026 |  
| Target | https://pizza.abbiebarton.click |  
| Classification | Injection |  
| Severity | 3 |  
| Description | Sent the auth-login request to Repeater and tried common SQL injection strings (' OR '1'='1, admin@jwt.com'--, and others from a SQLi cheat sheet) in the email and password fields. Login was parameterized, but the same approach against the update-user endpoint returned a 500 SQL syntax error, showing the query is injectable. |  
| Images | <img width="1167" height="569" alt="Screenshot 2026-12-08 at 11 45 18 AM" src="https://github.com/user-attachments/assets/150e39b6-d713-4943-bff9-92fcd280a99d" /> |  
| Corrections | Locked down the update-user endpoint so input values aren't concatenated directly into SQL (parameterized queries). |  

### Test 4: 
| Item | Result |
| --- | --- |
| Date | Dec 8, 2026 |  
| Target | https://pizza.abbiebarton.click |  
| Classification | Identification and Authentication Failures |  
| Severity | 3 |  
| Description | Sent the login request to Intruder and tried a list of candidate passwords. None of the guessed strings worked, but an empty string successfully logged in. |  
| Images | (forgot to get an image of this one before I fixed it) |  
| Corrections | Backend now rejects an empty password and returns a 400 error. |  

### Test 5: 
| Item | Result |
| --- | --- |
| Date | Dec 8, 2026 |  
| Target | https://pizza.abbiebarton.click |  
| Classification | Security Misconfiguration |  
| Severity | 1 |  
| Description | Added the Dastardly scan to the GitHub Actions pipeline. It returned a clean scan, meaning the security issues Dastardly checks for are not present on JWT Pizza. |  
| Images | <img width="1142" height="311" alt="Screenshot 2026-12-08 at 11 47 57 AM" src="https://github.com/user-attachments/assets/d5383c8e-562f-4f87-9306-2017baaeb59d" /> |  
| Corrections | None needed - scan passed clean. |

## Garrett

# Peer Attacks
## Abbie -> Garrett's site
### Test 1: Logging in with admin
| Item | Result |
| --- | --- |
| Date | Dec 8, 2026 |  
| Target | https://pizza.garywaters.click |  
| Classification | Authentication Failures |  
| Severity | 3 |  
| Description | Logged into admin using default credentials |  
| Images | <img width="1197" height="553" alt="Screenshot 2026-12-08 at 11 02 41 AM" src="https://github.com/user-attachments/assets/038df682-7d8b-483c-a31f-b835d8c6dc9b" /> |  
| Corrections | Remove all default auth configurations from database | 

### Test 2: 
| Item | Result |
| --- | --- |
| Date | Dec 8, 2026 |  
| Target | https://pizza.garywaters.click |  
| Classification | Broken Access Control |  
| Severity | 3 |  
| Description | Non-admin user used to delete franchise |  
| Images | <img width="788" height="300" alt="Screenshot 2026-12-08 at 11 00 19 AM" src="https://github.com/user-attachments/assets/fdc21e56-7a6f-4bfa-933f-f871688e0676" /> <img width="735" height="273" alt="Screenshot 2026-12-08 at 10 59 33 AM" src="https://github.com/user-attachments/assets/bfcea258-4c42-4a40-924c-0291439d9fbc" /> |  
| Corrections | Lock down all admin endpoints to check for correct role and token |  

### Test 3:
| Item | Result |
| --- | --- |
| Date | Dec 8, 2026 |  
| Target | https://pizza.garywaters.click |  
| Classification | Injection |  
| Severity | 3 |  
| Description | SQL injection for admin password used to access account |  
| Images | <img width="1165" height="619" alt="Screenshot 2026-12-08 at 11 11 50 AM" src="https://github.com/user-attachments/assets/7fa1fe7f-3525-49f8-aaaa-efd0346a1e50" /> |  
| Corrections | Sanitize all inputs for login so SQL injection doesn't work | 

### Test 4: 
| Item | Result |
| --- | --- |
| Date | Dec 8, 2026 |  
| Target | https://pizza.garywaters.click |  
| Classification | Security Misconfiguration |  
| Severity | 3 |  
| Description | Entered a single quote after the name, and the API returned a raw MySQL syntax and stack trace, showing that there is an unparameterized query in the update user api path |  
| Images | <img width="1157" height="605" alt="Screenshot 2026-12-08 at 11 28 10 AM" src="https://github.com/user-attachments/assets/5165a91a-d798-4192-b0d9-39568c186058" /> |  
| Corrections | Return a generic error to clients, and only have verbose errors logged internally - use parameterized queries in the update user path |

### Test 5:
| Item | Result |
| --- | --- |
| Date | Dec 8, 2026 |  
| Target | https://pizza.garywaters.click |  
| Classification | Broken Access Control |  
| Severity | 1 |  
| Description | Tried to edit the admin user's account with a diner user's token. The server returned a 403 error - a user can only edit their own account. |  
| Images | <img width="1155" height="593" alt="Screenshot 2026-12-08 at 11 36 16 AM" src="https://github.com/user-attachments/assets/79c86fed-2486-4923-a105-1b83378fc150" /> |  
| Corrections | None - working correctly | 

## Garrett -> Abbie's site

# Combined Summary of Learnings
Overall we 
