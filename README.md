# Authors

1. Michael Marras

# Check your understanding
1. Where would you fit your automated tests in your Recipe project development pipeline? Select one of the following and explain why.

- I'd put my automated tests Within a Github action that runs whenever code is pushed. That way code that fails the tests is never pushed. 

2. Would you use an end to end test to check if a function is returning the correct output? (yes/no)

- No

3. What is the difference between navigation and snapshot mode?

- The navigation mode analyzes a page right after it loads and will provide an overall performance metric where as snapshot mode analyzes a pages current state. Snapshot mode cannot analyze performance or make changes to the DOM tree. Snapshot is best for finding accessibility issues.

4. Name three things we could do to improve the CSE 110 shop site based on the Lighthouse results.

- SEO, Document does not have a meta description
- Accessibility, <html> element does not have a [lang] attribute
- Render-blocking requests, Requests are blocking the page's initial render, which may delay LCP. Deferring or inlining can move these network requests out of the critical path.