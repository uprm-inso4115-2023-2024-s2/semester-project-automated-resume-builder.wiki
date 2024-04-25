# About
In addition to the core technologies, the UPResuMe project integrates various “minor technologies” that serve crucial roles in terms of system functionality and security. These technologies and their application within the project are described below:

## 1. Express.js
Function: Express.js is a framework for Node.js that makes it easy to implement web applications and APIs. It is valued for its lightness and flexibility, offering a robust set of functionalities for handling HTTP requests, middleware configuration and routing. In UPResuMe, Express.js is used to organize the backend server, managing interactions and business logic in an efficient and scalable way.

## 2.Bcrypt
Function: Bcrypt is a library used for secure password hashing. Given the importance of security in modern web applications, Bcrypt provides a reliable method of encrypting passwords before storage in the database, thus protecting sensitive user information from unauthorized access.

## 3. JWT (JSON Web Tokens)
Feature: JWT is a token-based authentication technique that facilitates the secure transmission of information between parties as a JSON object in a compact manner. In UPResuMe, JWT is used to handle user sessions, allowing authentication states to be securely persisted between requests without needing to store user information in the server session.

## 4. PDFKit
Feature: PDFKit is a library that allows the generation of PDF documents from Node.js. In the project, it is used to create custom PDFs, such as resumes or reports generated from user data. This is essential to provide document download functionality in the standard PDF format.

## 5. Dotenv
Feature: Dotenv is a dependency that helps load environment variables from a .env file to process.env, making it easier to manage environment-dependent and private configurations without including them in the source code. This is especially useful for handling API keys, database secrets, and other sensitive settings securely and efficiently.

## 6. Corks
Feature: Cors (Cross-Origin Resource Sharing) is a middleware package for Express that allows you to configure cross-origin resource sharing policies. In UPResuMe, it is used to allow the frontend, possibly hosted on a different domain, to seamlessly interact with the backend, handling HTTP requests that cross domain boundaries in a secure and controlled manner.

These minor technologies are fundamental to the performance, security and functionality of the UPResuMe project, complementing the capabilities of the major technologies and ensuring that the platform is robust and reliable.