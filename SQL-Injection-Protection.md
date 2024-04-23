# About
SQL injection is a type of injection attack that allows attackers to execute malicious SQL queries through the user interface of an application, exploiting security vulnerabilities in the implementation of the application's interaction with its database. This may result in unauthorized access to sensitive data, data destruction, and other negative impacts.

# Code example
The following code shows a login function that receives two strings that are used directly in the query string.
```js
// Función insegura de inicio de sesión
function loginInseguro(username, password) {
  // Construcción insegura de la consulta SQL
  const query = `SELECT * FROM users WHERE username = '${username}' AND password = '${password}'`;

  connection.query(query, (error, results, fields) => {
    if (error) throw error;
    // Lógica para verificar si el inicio de sesión fue exitoso
    console.log(results);
  });
}
```

If the function receives as a parameter a username = 'username_del_user --' the query would look like this:
```sql
SELECT * FROM users WHERE username = 'username_del_usuario' -- AND password = '${password}'
```

Making it unnecessary to take the password into account, giving the user access in a malicious way.

The safe way to query the database is as follows:
```js
// Función segura de inicio de sesión
function loginSeguro(username, password) {
  // Uso de consultas preparadas para prevenir inyección SQL
  const query = 'SELECT * FROM users WHERE username = ? AND password = ?';

  connection.query(query, [username, password], (error, results, fields) => {
    if (error) throw error;
    // Lógica para verificar si el inicio de sesión fue exitoso
    console.log(results);
  });
}
```
