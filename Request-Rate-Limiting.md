# About
Rate Limiting is an essential control technique in web applications and APIs to prevent abuse of services. It consists of restricting the number of requests that a user can make to an API or a web service in a given period. This helps protect against denial of service (DoS) attacks, API abuse, and ensure fair use of resources among all users.

# Rate Limiting Objectives
1. Protect Services Against Overuse: Preventing one user or service from consuming a disproportionate amount of resources, thus ensuring the availability of the service to everyone.
2. Mitigate Brute Force Attacks: Limit the number of login attempts or verification of sensitive data that an attacker can make in a period.
3. Maintain Service Quality: Prevent service degradation due to excessive load, maintaining an optimal user experience.

# Code example
To illustrate how the aforementioned Rate Limiting objectives can be implemented, let's create a simple code example in Node.js using Express. This example will demonstrate how to configure rate limits to protect against overuse, mitigate brute force attacks, and maintain quality of service.

You will need to install Express and express-rate-limit to follow this example:
```
npm install express express-rate-limit
```

```js
const express = require('express');
const rateLimit = require('express-rate-limit');

const app = express();

// 1. Proteger los servicios contra el sobreuso
const generalLimiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutos
  max: 100, // Limita a 100 solicitudes por IP cada 15 minutos
  message: "Demasiadas solicitudes de esta IP, por favor intenta de nuevo después de 15 minutos."
});

// Aplicar el límite general a todas las solicitudes
app.use(generalLimiter);

// 2. Mitigar ataques de fuerza bruta en el login
const loginLimiter = rateLimit({
  windowMs: 60 * 60 * 1000, // 1 hora
  max: 5, // Limita a 5 intentos de inicio de sesión por IP cada hora
  message: "Demasiados intentos de inicio de sesión desde esta IP, por favor intenta de nuevo después de una hora."
});

// Aplicar el límite específico solo a la ruta de login
app.post('/login', loginLimiter, (req, res) => {
  // Lógica de autenticación aquí
  res.send('Intento de login');
});

// 3. Mantener la calidad del servicio
const searchLimiter = rateLimit({
  windowMs: 10 * 60 * 1000, // 10 minutos
  max: 20, // Limita a 20 búsquedas por IP cada 10 minutos
  message: "Demasiadas solicitudes de búsqueda, por favor intenta de nuevo después de 10 minutos."
});

// Aplicar límite específico a la búsqueda para prevenir degradación del servicio
app.get('/search', searchLimiter, (req, res) => {
  // Lógica de búsqueda aquí
  res.send('Resultados de búsqueda');
});

app.listen(3000, () => {
  console.log('Servidor ejecutándose en el puerto 3000');
});
```

Explanation:

1. Overuse Protection: 
An overall limit of 100 requests per IP every 15 minutes is set for all requests, which helps prevent a user or service from consuming a disproportionate amount of resources.
2. Brute Force Attack Mitigation: 
For the login route, a stricter limit of 5 attempts per hour per IP applies. This is crucial to protect against attackers trying to guess passwords.
3. Maintaining Quality of Service: 
A specific limit is used for potentially costly operations, such as lookups, limiting to 20 requests per IP every 10 minutes. This helps prevent service degradation under heavy load.