# Prettier
What is Prettier?
Prettier is a code formatter that supports many languages and focuses on maintaining a consistent code style. It does not check the correctness of the code but instead automatically reformats the code based on defined rules, ensuring that all files follow the same formatting style.

# ESLint
¿Qué es ESLint?
ESLint is a static analysis tool. Its goal is to identify problematic patterns found in JavaScript or TypeScript code. ESLint helps prevent errors and maintain a standard of code quality by allowing developers to configure or use rules that dictate code style and potential errors.

## Before using Prettier:
```js
function calcular(dato1,dato2){if(dato1>dato2)
{console.log("dato1 es mayor que dato2");} else{console.log("dato2 es igual o mayor");}}
```

## After using Prettier:
```js
function calcular(dato1, dato2) {
  if (dato1 > dato2) {
    console.log("dato1 es mayor que dato2");
  } else {
    console.log("dato2 es igual o mayor");
  }
}
```

Basic configuration of '.prettierrc':
```json
{
  "semi": true,
  "trailingComma": "none",
  "singleQuote": true,
  "printWidth": 80,
  "tabWidth": 2
}
```

## Before using ESlint:
```js
function handleData(data) {
    if(data!= null)
        console.log(data)
}
```

## After using ESlint
```js
function handleData(data) {
    if (data !== null) { // Corrige la comparación para ser explícita y corrige el formateo
        console.log(data);
    }
}
```

## Basic configuration of '.eslintrc.js'
```js
module.exports = {
    env: {
        browser: true,
        es2021: true
    },
    extends: "eslint:recommended",
    parserOptions: {
        ecmaVersion: 12,
        sourceType: "module"
    },
    rules: {
        "no-unused-vars": "warn",
        "no-console": "off",
        "eqeqeq": ["error", "always"]
    }
};
```