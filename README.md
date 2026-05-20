# Team Members : Albert Hoang
## Check Your Understanding

1. Where would you fit your automated tests in your Recipe project development pipeline? Select one of the following and explain why.

- **Option 1**: I would put the automated test into Github Action, This is ebcause whenever code i pushed, it would automate the test and run it. It checks the codes before merged with others, which can help catch bugs early. You still should run test locally then push to github and run it on github actions too. 

2. Would you use an end to end test to check if a function is returning the correct output?
 **NO**

3. What is the difference between navigation and snapshot mode?

- **Navigation mode** analyzes the page from a fresh load. It measures things like the accessiblity, and is best practice for full page visits.
- **Snapshot mode** analyzes the page in its current state after it has already loaded. This is good for checking the DOM and UI after all the interactions. But this does not include the full loading of the page.

4. Name three things we could do to improve the CSE 110 shop site based on the Lighthouse results.
- **1**: Performance
- **2**: SEO
- **3**: Accessibility
