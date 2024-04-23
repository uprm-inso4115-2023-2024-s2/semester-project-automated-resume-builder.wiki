# About
Cross-Site Scripting (XSS) attack mitigation is essential for any web application. XSS is a type of security vulnerability that allows attackers to inject malicious scripts into pages viewed by other users. These scripts can steal session cookies, credentials, or even redirect users to malicious sites.

# Example of how to do it
Imagine you have a website with a forum where users can post comments. A malicious user notices that the website directly inserts user comments into the web page without sanitizing the content to remove or escape the HTML/JavaScript code.

1. ***Posting the Malicious Comment:***
The attacker posts a forum comment that includes a malicious script. For example, you could post something like this:
```html
Look at this video! <script>alert('You have been hacked');</script>
```

2. ***Viewing the Comment by Other Users:***
When other users visit the forum page, the browser attempts to render the comment and executes the embedded JavaScript code. In this simple case, an alert will be displayed saying "You have been hacked." However, in real attacks, the script could be much more malicious, such as stealing session cookies or performing actions on behalf of the user without the user's consent.

# How does it work
1. Reflected XSS: If the website takes user input from the URL or forms and displays it on the page without proper sanitization, the attacker could send a prepared link to the victim. Upon opening the link, the malicious script would be executed for that specific user.

2. Stored XSS: In the case of the forum, the comment with the script is saved in the website's database. Every time a user loads the forum page, the malicious script is served and executed in the browser of each user who views the comment.

3. DOM-Based XSS: Occurs when the malicious script alters the DOM of the page in the user's browser, based on unsanitized input manipulated by client-side JavaScript.

# Mitigation
1. Input Sanitation: Ensure that any user-entered content is properly sanitized to remove or neutralize any HTML or JavaScript code. This can be done on the server before saving the content to the database or before displaying it on the web page.

2. Content Escaping: When inserting user-entered content into your HTML, be sure to properly escape special characters so that they are treated as plain text and not as part of the HTML/JavaScript code.

3. Content Security Policy (CSP): Implements CSP as an additional layer of security that can help mitigate the effects of XSS attacks by limiting the resources that the browser is allowed to load.


# Code example

1. ***Entrance Sanitization:***
Before saving or displaying content entered by a user, you remove or neutralize any potentially malicious code.

Example: Let's say you have a feedback form on your website. A user submits a comment that includes a malicious <script> tag. Before storing this comment in the database or rendering it to the web page, you use a sanitization library to remove or disable any HTML/JavaScript code. In this example, sanitize() is a hypothetical function that would remove or neutralize any tags or JavaScript code.
```js
// Entrada del usuario
var comentarioUsuario = "Este es un comentario inofensivo <script>malware()</script>";

// Sanitización
comentarioUsuario = sanitize(comentarioUsuario);

// Ahora, comentarioUsuario = "Este es un comentario inofensivo"

```
---

2. ***Content Escape***
Concept: When you insert user-supplied content into HTML, you convert special characters into HTML entities so that they are interpreted as text rather than executable code.

Example: If you are displaying user comments on a web page, you would escape the comment content to ensure that any HTML tags are treated as text.

```html
<!-- Ejemplo de cómo escapar contenido en el lado del cliente (HTML) -->
<!-- El comentario del usuario es: <b>¡Hola mundo!</b> -->
<div>Comentario del usuario: &lt;b&gt;¡Hola mundo!&lt;/b&gt;</div>

```
Here, &lt; and &gt; are the HTML entities for '<' and '>', respectively, which prevents the browser from interpreting the content as an actual HTML tag.


3. ***Content Security Policy (CSP)***
Concept: CSP is a security layer that helps detect and mitigate certain types of attacks, including XSS attacks, by restricting the resources that the browser is allowed to load.

Example: You configure CSP using an HTTP header to only allow scripts from trusted sources and block any others.
```
Content-Security-Policy: default-src 'self'; script-src 'self' https://apis.confiables.com

```
In this CSP example, default-src 'self'; indicates that all resources must be loaded from the same source as the page. script-src 'self' https://apis.confiables.com; allows scripts to be loaded only from the same origin of the page ('self') and from https://apis.confiables.com, blocking any other external script, which significantly reduces the risk of execution of injected malicious scripts.
