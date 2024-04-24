# About

To keep the react component logic cleaner and free of very large code blocks of just css and sx layouts, the best practice is to separate both codes for better long-term maintenance and better readability and understanding of the react logic. the same. That is why below we will show an example of how to separate both parts of a react component and separate them into different files for a better understanding of the code.

## Example of a component that has js, css and sx in the same file:
```jsx
import React from 'react';
import Button from '@mui/material/Button';
import TextField from '@mui/material/TextField';

function ComplexComponent() {
    return (
        <div style={{
            display: 'flex',
            flexDirection: 'column',
            alignItems: 'center',
            padding: '50px',
            gap: '20px',
            backgroundColor: '#f0f0f0',
            border: '2px dashed #ccc',
            borderRadius: '10px'
        }}>
            <h1 style={{
                color: '#333',
                fontFamily: 'Arial, sans-serif',
                fontSize: '24px'
            }}>Welcome to Our Website</h1>
            <TextField
                label="Your Name"
                variant="outlined"
                style={{
                    width: '300px',
                    backgroundColor: '#fff',
                    borderRadius: '5px'
                }}
            />
            <TextField
                label="Your Email"
                type="email"
                variant="outlined"
                style={{
                    width: '300px',
                    backgroundColor: '#fff',
                    borderRadius: '5px'
                }}
            />
            <Button sx={{
                padding: '10px 30px',
                fontSize: '16px',
                fontWeight: 'bold',
                letterSpacing: '1px',
                textTransform: 'uppercase',
                borderRadius: '20px',
                color: '#fff',
                backgroundColor: 'blue',
                '&:hover': {
                    backgroundColor: 'darkblue'
                },
                '&:active': {
                    boxShadow: 'inset 0 3px 5px rgba(0,0,0,0.2)'
                }
            }}>
                Submit
            </Button>
            <footer style={{
                marginTop: '20px',
                fontSize: '14px',
                color: '#666'
            }}>
                © 2024 YourWebsite. All rights reserved.
            </footer>
        </div>
    );
}

export default ComplexComponent;
```


## Now separating the sx and css styles into another js file:
```jsx
export const containerStyles = {
    display: 'flex',
    flexDirection: 'column',
    alignItems: 'center',
    padding: '50px',
    gap: '20px',
    backgroundColor: '#f0f0f0',
    border: '2px dashed #ccc',
    borderRadius: '10px'
};

export const titleStyles = {
    color: '#333',
    fontFamily: 'Arial, sans-serif',
    fontSize: '24px'
};

export const textFieldStyles = {
    width: '300px',
    backgroundColor: '#fff',
    borderRadius: '5px'
};

export const buttonSx = {
    padding: '10px 30px',
    fontSize: '16px',
    fontWeight: 'bold',
    letterSpacing: '1px',
    textTransform: 'uppercase',
    borderRadius: '20px',
    color: '#fff',
    backgroundColor: 'blue',
    '&:hover': {
        backgroundColor: 'darkblue'
    },
    '&:active': {
        boxShadow: 'inset 0 3px 5px rgba(0,0,0,0.2)'
    }
};

export const footerStyles = {
    marginTop: '20px',
    fontSize: '14px',
    color: '#666'
};
```

## The component with the css and sx separated:
```jsx
import React from 'react';
import Button from '@mui/material/Button';
import TextField from '@mui/material/TextField';
import {
    containerStyles,
    titleStyles,
    textFieldStyles,
    buttonSx,
    footerStyles
} from './ComplexStyles';  // Asegúrate de que la ruta sea correcta

function ComplexComponent() {
    return (
        <div style={containerStyles}>
            <h1 style={titleStyles}>Welcome to Our Website</h1>
            <TextField
                label="Your Name"
                variant="outlined"
                style={textFieldStyles}
            />
            <TextField
                label="Your Email"
                type="email"
                variant="outlined"
                style={textFieldStyles}
            />
            <Button sx={buttonSx}>
                Submit
            </Button>
            <footer style={footerStyles}>
                © 2024 YourWebsite. All rights reserved.
            </footer>
        </div>
    );
}

export default ComplexComponent;
```
Now you can better see the code in the component.