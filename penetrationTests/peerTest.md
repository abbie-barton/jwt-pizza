Test 1: Making admin call with diner (broken access control)
    In burp suite, I logged in with an admin and created a franchise. Then I logged in with a diner and used the diner email to delete a franchise, which gave back a 200 even though the diner isn't an admin.
    Fixed this by locking down the admin endpoints so that someone who isn't an admin can't make admin-only calls (specifically the delete franchise endpoint).

Test 2: Token Tampering in a request
    I sent a create franchise request to the repeater and did the following things to the token: deleted the whole thing, replaced it with 'faketoken', and deleted the last ten characters or so. All of these came back with a 401 Unauthorized error.

Test 3: SQL injection
    I sent the auth login to the repeater, then tried different SQL injections like ' OR '1'='1 or admin@jwt.com'-- (with some other common strings I looked up on https://www.invicti.com/blog/web-security/sql-injection-cheat-sheet) for the email and password. Then I tried doing that for updating a user, and it gave back 500 error, saying that the SQL wasn't the correct syntax. I'm not sure what SQL is the correct syntax but that shows that someone who know could get right into our database with SQL injection
    Fixed by locking down the update user endpoint so that the values aren't pasted directly into SQL.

Test 4: Brute force
    In burp suite I sent the login request to the Intruder and sent a couple of different possible passwords. None of the other strings worked, but I found that an empty string could log in.
    Fixed this by making sure that no one can log in with an empty string - the backend won't accept an empty string and will return a 400 error.

Test 5: Dastardly
    Added the Dastardly scan to the GitHub Actions pipeline. It returned a clean scan, which means the security issues that it checks for are clean on JWT pizza.

PARTNER TESTS
Test 1: Logging in with admin
    I was able to log into my partner's admin page with the same credentials that are provided in the JWT Pizza spec online. From there I was able to see the list of users so I could try to get into a franchisee account, which worked with the 'franchisee' password also provided in the spec. 

Test 2: 
    I tested the same vulnerability I found in my own site - deleting a franchise with a diner. In the repeater I replaced the admin token with the diner token that was made when I registered a new user. This came back with a 200, so a user that isn't an admin can delete a franchise.