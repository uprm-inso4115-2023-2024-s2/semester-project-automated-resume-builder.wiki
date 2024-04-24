# About

In React, there are several ways to define components, each with its specific features and use cases. Below is a guide to the main ways to define components in React, highlighting the differences between them and when you might want to use each type.

---

## 1. Functional Components
Functional components are the most common and modern way to define components in React, especially since the introduction of Hooks in version 16.8, which allow you to use state and other React features without writing a class.

Basic example:
```jsx
function Welcome(props) {
  return <h1>Hello, {props.name}</h1>;
}

```
With Hooks (e.g. useState and useEffect):
```jsx
import React, { useState, useEffect } from 'react';

function Timer() {
  const [seconds, setSeconds] = useState(0);

  useEffect(() => {
    const interval = setInterval(() => {
      setSeconds(seconds => seconds + 1);
    }, 1000);
    
    return () => clearInterval(interval);
  }, []);

  return <div>Seconds: {seconds}</div>;
}

```


## 2. Class Components

Before the introduction of Hooks, class components were the only way to use features like local state and component lifecycles. Although functional components are more common now, class components are still useful and necessary in many existing projects.
Basic example:
```jsx
import React, { Component } from 'react';

class Welcome extends Component {
  render() {
    return <h1>Hello, {this.props.name}</h1>;
  }
}

```

With state and lifecycle methods:
```jsx
import React, { Component } from 'react';

class Timer extends Component {
  constructor(props) {
    super(props);
    this.state = { seconds: 0 };
  }

  componentDidMount() {
    this.interval = setInterval(() => {
      this.setState(state => ({ seconds: state.seconds + 1 }));
    }, 1000);
  }

  componentWillUnmount() {
    clearInterval(this.interval);
  }

  render() {
    return <div>Seconds: {this.state.seconds}</div>;
  }
}

```

## Exclusive Use of Functional Components

***Standardized Definition:*** All React components will be defined using the functional component syntax, as shown in the following example:
```jsx
import React, { useState } from 'react';

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <h1>Count: {count}</h1>
      <button onClick={() => setCount(count + 1)}>Increment</button>
      <button onClick={() => setCount(count - 1)}>Decrement</button>
      <button onClick={() => setCount(0)}>Reset</button>
    </div>
  );
}

export default Counter;

```
## Reasons for this Decision
1. Simplicity and Concision:

Functional components are simpler and more concise than class components. This simplicity makes the code easier to understand and maintain, especially for new developers joining the project.

2. Using Hooks:

Adopting Hooks in functional components allows us to use state features and other React side effects without needing a class. This not only reduces the amount of code, but also improves its readability and efficiency.

3. Code Consistency:

By using a single syntax for all components, we eliminate any inconsistencies that may arise from mixing functional and class components. This makes code review, testing, and debugging easier.

4. React Best Practices and Updates:

React continues to evolve and promote the use of functional components and Hooks. By following this approach, our project remains aligned with current and future best practices, ensuring that we are using the most modern and efficient features of React.

## One Component per File

Organization Directive:

Each file will contain a single component. This practice not only improves the readability of the code, but also makes it easier to manage by maintaining a clear and modular structure. Each component can be found, tested and updated independently, increasing development and maintenance efficiency.