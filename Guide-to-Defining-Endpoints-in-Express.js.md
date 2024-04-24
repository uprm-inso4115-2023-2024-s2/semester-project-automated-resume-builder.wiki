# About
All enpoints must be separated into two separate files. The first file is called entity.routes.js where entity is the name of the entity. This file serves as a header to be able to visualize which endpoints the entity has implemented. The second file is called entity.controller.js. This file contains all the implementations that are declared in the entity.routes.js file. 

# Routes

### ***File structure***:

* File name: ***(entity.routes.js)*** Example ***(tasks.routes.js)***

* File location: Routes folder ('api/routes')

* Purpose: Define all routes related to a specific entity and bind them to their corresponding controllers.

### ***Code example***
```js
const { Router } = require('express');
const { getAllTasks, getTask, createTask, deleteTask, updateTask } = require('../controllers/tasks.controller');

const router = Router();

router.get('/tasks', getAllTasks);
router.get('/tasks/:id', getTask);
router.post('/tasks', createTask);
router.delete('/tasks/:id', deleteTask);
router.put('/tasks/:id', updateTask);

module.exports = router;

```

# Controller

### ***File structure***:

* File name: ***(entity.controller.js)*** Example ***(tasks.controller.js)***

* File location: Controller folder ('api/controller')

* Purpose: It contains the business logic for each operation that can be performed on the entities.

### ***Code example***
```js
const pool = require('../db');

const getAllTasks = async (req, res, next) => {
    try {
        //Implementation here
    } catch (error) {
        next(error);
    }
};

const getTask= async (req, res, next) => {
    try {
        //Implementation here
    } catch (error) {
        next(error);
    }
};

const createTask= async (req, res, next) => {
    try {
        //Implementation here
    } catch (error) {
        next(error);
    }
};


const deleteTask= async (req, res, next) => {
    try {
        //Implementation here
    } catch (error) {
        next(error);
    }
};


const updateTask = async (req, res, next) => {
    try {
        //Implementation here
    } catch (error) {
        next(error);
    }
};


module.exports = { getAllTasks, getTask, createTask, deleteTask, updateTask };

```

### All functions have to be documented with JSDocs.
```js
/**
 * Function explanation
 * 
 * @param {Object} req - The request object representing the HTTP request.
 * @param {Object} res - The response object representing the HTTP response.
 * @param {Function} next - The next middleware function in the stack.
 *
 * @returns {void} Returns nothing.
 */
const myfunct= async (req, res, next) =>{

}
```