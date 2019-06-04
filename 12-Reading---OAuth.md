# OAuth

**The first step of OAuth is to get authorization from the user**

- Once the user clicks 'Allow' the service redirects the user back to the site with an auth code
`https://example-app.com/cb?code=AUTH_CODE_HERE&state=1234zyx
`
- From here, you want to compare your state values and then store that value in a cookie or a session

### Grant Types
1. Authorization Code 
- For apps running on a web server, browser-based, and mobile apps
2. Password
- For logging in with a username or password
3. Client Credentials
- For application access
4. Implicit
- Recommended for clients without a secret

