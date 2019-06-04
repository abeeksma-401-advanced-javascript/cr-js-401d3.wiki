## OAuth2 Simplified
  * Firstly y Register a new app with the service, the service will only redirect users to a registered URI
  * After registration you get a client ID and a client Secrect. Client ID is considered public info and is used to build login URLS or in javascript source code. The client secret IS CONFIDENTIAL!
  * First step of Auth, get authorization from the user.
    * authorization code
    * password
    * client credentials
    * implicit
  * Web server apps are the most common type of application when dealing with OAuth. Is able to use client secret when communicating with the authorization server.
    * Create log in link 
        * `https://authorization-server.com/auth?response_type=code&
  client_id=CLIENT_ID&redirect_uri=REDIRECT_URI&scope=photos&state=1234zy`
      * redirects back to my site with an auth code
      * compare the code
      * Token exchange   
        * `POST https://api.authorization-server.com/token
  grant_type=authorization_code&
  code=AUTH_CODE_HERE&
  redirect_uri=REDIRECT_URI&
  client_id=CLIENT_ID&
  client_secret=CLIENT_SECRET`
