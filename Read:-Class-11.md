* Authentication General Guidlines
  * Make sure usernames/userids are case insensitive, names should also be unique
  * Do not allow login with sensitive accounts to front end interface
  * Do not use the same authentications solution used internally for unsecured acces
  * Minimum length of passwords should be enforced by the applicaiotn
  * Maximum length of passwords should not be set too low
  * Applications should enforce password complexity rules and require a minimum level of complexity
  * Ban commonly used passwords topologies
  * Make sure every character a user types in is actually included in the password
  * Be clear on what passwords policies you use
  * Implement secure password recovery mechanisms
  * Store passwords securely in the right cryptographic technique
  * Transmit passwords only over TLS or other strong transport.
  *  Require re-authentication for sensitive features to mitigate CSRF and session hijacking.
  * Prevent Brute-force attack with passwords lockout mechanisms
  * Enable logging and monitoring of authentication functions, log failures, log password failures, log account lockouts
  * Oauth, is a protocol that allows an application to authenticate against a server as a user, without using passwords or a third party server. 
  *OpenID, is an HTTP base protocol that uses identity providers to validate a user. 
  *SAML, security Assertion Markup Language. uses identity providers like openid but is XML based and provides more flexibility. 