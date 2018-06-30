# (I) Registration and Login

# (II) Challenge workflow

# (III) Smart Contract token work flow

# 3.1 - Case: Posting Challenge

      a.One user A registers into our system with his NAS Wallet Address (n1xyz1...)

      b.The user A logins and start post one challenge
      
      c.Another user B registers into our system with his NAS Wallet Address (n1xyz2...)
      
      d.The user B logins and answer the challenge

      e.The user A accept the answer

      f.The reward was triggered by smart contract, so A is paid and B is paid. The token numbers need to be matched to what was designed

      g. Use a tool to check the NRC20 token 

Brandon tool: [NRC20 token viewer](http://ec2-54-177-112-61.us-west-1.compute.amazonaws.com:8080/)

# (IV) Knowledge Center

# (V) Issues
Here's how we define the priority of issues:
* P0 - Critical Outage
* P1 - Highest Priority
* P2 - High Priority
* P3 - Medium Priority
* P4 - Low Priority

- Didn't check an empty answer, a user can post an empty answer.  (P1)
- Like && Dislike, there's no limitation, one user should have only one vote for each topic.  (P0)
- All post can't edit or delete, is it by design? (P1)
- In user profile, the hyperlink of questions and answers don't work. (P2)
- If a post is closed, the like and dislike also need to be disabled. (P3)
- In challenge page, the pagination feature should be added.   (P2)
- In Recently answered page, the count of answers is missed. (P3)
- Add payment address doesn't work, if a user didn't provide payment address in register time, there's no way to add it. (P3)
- Make a change in registration form, in payment address field put comments saying ("Nebulas address n1xxx, empty if you do not want NRC20 token reward"). (P2)
- Registration form page seems all other language context (P1)
- Forget password button, we can remove if it does not work (P1)
