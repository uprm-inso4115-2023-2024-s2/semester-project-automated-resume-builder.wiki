# About
Secure Authentication refers to the processes and techniques used to verify the identity of users before allowing them access to certain resources or data. Secure authentication ensures that only legitimate users can access the application, service or system, thus protecting against unauthorized access.

# Common Practices to Ensure Authentication
1. ***Use of Strong Passwords:*** Requires that passwords meet certain complexity criteria, such as minimum length, and the inclusion of numbers, upper and lower case letters, and special symbols.

2. ***Password Hashing and Salting:*** When storing passwords, they should never be stored in plain text. It uses secure hashing algorithms such as bcrypt, along with a unique "salt" for each password, to protect them even if data is compromised.

3. ***Multi-Factor Authentication (MFA):*** Adds an extra layer of security by requiring two or more proofs of identity from different categories (something the user knows, has, or is) to verify their identity.

4. ***Session Lockout and Expiration Policies:*** Limits the number of failed login attempts and sets an expiration time for sessions, helping to prevent brute force attacks and misuse of active sessions.

# Example code

1. Install the necessary packages:
```
npm install express bcryptjs body-parser
```

2. Create your app.js file and configure Express:
```js
const express = require('express');
const bodyParser = require('body-parser');
const bcrypt = require('bcryptjs');
const app = express();
const PORT = 3000;

app.use(bodyParser.urlencoded({ extended: false }));

// Imagina que esta es nuestra "base de datos" en memoria
let users = [];

app.listen(PORT, () => console.log(`Server running on port ${PORT}`));

```

3. Add a route to register new users. Here, you will use bcrypt to hash the passwords before saving them.
```js
app.post('/register', async (req, res) => {
  try {
    // Genera un hash para la contraseña
    const hashedPassword = await bcrypt.hash(req.body.password, 10);
    // Guarda el usuario con la contraseña hasheada
    users.push({
      id: Date.now().toString(), // Un identificador simple basado en el tiempo actual
      email: req.body.email,
      password: hashedPassword
    });
    res.redirect('/login');
  } catch {
    res.redirect('/register');
  }
});

```


4. Create a route for users to sign in. Here, you will verify the entered password by hashing it and comparing it to the stored hash.
```js
app.post('/login', async (req, res) => {
  const user = users.find(user => user.email === req.body.email);
  if (user == null) {
    return res.status(400).send('No se puede encontrar el usuario');
  }
  try {
    if (await bcrypt.compare(req.body.password, user.password)) {
      res.send('¡Éxito en el login!');
    } else {
      res.send('¡Contraseña incorrecta!');
    }
  } catch {
    res.status(500).send();
  }
});

```
