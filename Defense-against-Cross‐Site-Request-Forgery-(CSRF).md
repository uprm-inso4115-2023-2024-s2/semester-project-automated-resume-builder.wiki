# About
Defense against Cross-Site Request Forgery (CSRF or XSRF) is vital to web application security. CSRF is an attack that tricks a victim's browser into performing unwanted actions on a website to which they are authenticated, taking advantage of the trust that site has in the user's browser. For example, if a user is authenticated at their online bank and simultaneously visits a malicious site, that site could send a request to the online bank on the user's behalf without their knowledge.

# Mitigation Strategies
1. Tokens Anti-CSRF:

The most common technique to defend against CSRF is the use of anti-CSRF tokens, also known as synchronicity tokens. These tokens are unique, secret values that are generated on the server and included as part of client form requests/submissions. The server verifies that the token sent in the request matches the expected token.

Conceptual Implementation:

When a user accesses a form in your application, the server generates a unique CSRF token and stores it in the user's session.
The token is included in the form as a hidden field.
When the form is submitted, the server verifies that the form's token matches the token stored in the user's session.

2. Use the SameSite Header in Cookies:

The SameSite header in cookies can help prevent CSRF attacks by restricting how cookies are sent with cross-site requests. Cookies marked 'SameSite=Strict' will only be sent in same-site requests, which prevents them from being sent in CSRF requests from external sites.

Cookie Configuration Example:
```
Set-Cookie: SessionId=12345; SameSite=Strict;
```

3. Verification of the Origin of the Request:

Checking the origin and referrer of HTTP requests can help prevent CSRF. This technique involves checking the Origin or Referer headers of incoming requests to ensure they match the expected domain.

Conceptual Example:

```JS
function verificarOrigen(req) {
  const origenPermitido = "https://tuapp.com";
  const origenSolicitud = req.headers.origin || req.headers.referer;
  
  if (!origenSolicitud || !origenSolicitud.startsWith(origenPermitido)) {
    throw new Error("Origen de solicitud sospechoso");
  }
}

```

4. Require Authentication for Every Request:

For critical operations, consider requiring the user to authenticate again or provide additional confirmation before executing the action. This can help ensure that the request is intentional.
