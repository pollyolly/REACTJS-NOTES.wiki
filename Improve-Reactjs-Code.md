### 1. Use Constants
```
// constants.js or en.js
const MESSAGES = { 
    'HEADING': 'welcome to the website",
    'ENTER_YOUR_NAME': 'Enter user name',
    'HOME': [{
        'HEADING': 'welcome to the home'
     }]
}

Object.freeze(MESSAGES); #Prevent outside value change

export default MESSAGES;
```
```
// Using constants.js in component
import MESSAGES from '../constants/constants

const Home = () => {
    return(
        <p>{MESSAGES.HEADING}</h1>
    )
}

export default Home;
```
### 2. Use Helpers / Utils
```
// dateUtils.js : Moved the formatDate to a seprate util file to have reusability

export function formatDate(date) {
    const options = { year: 'numeric', month: 'long', day: 'numeric' };
    return new Date(date).toLocaleDateString(undefined, options);
}
```
```
// Updated Blog.jsx component after util
import React, { Component } from 'react';
import { formatDate } from './dateUtils'; 

const Blog = ({title, content, date}) => {
	return (
        <div>
            <h2>{title}</h2>
            <p>{content}</p>
            <p>Published on: {formatDate(date)}</p>
        </div>
    );
}
}
```
### 3. Learn How to Use Props
How to Use Props
```
const Input = (props) => {
    return <input 
    type={props.type} 
    placeholder={props.placeholder} 
    name={props.name} 
    className="block p-2 my-2 text-black" 
    onChange={props.changeHandler}/>
}

export default Input;
```
How to destructure props
```
const { type, placeholder, name, changeHandler } = props

const Input = (props) => {
    const { type, placeholder, name, changeHandler } = props;
    return <input 
    type={type} 
    placeholder={placeholder} 
    name={name} 
    className="block p-2 my-2 text-black" 
    onChange={changeHandler}/>
}
```
How to destructure props in component arguments
```
const Input = ({ type, placeholder, name, changeHandler }) => {
    return <input 
    type={type} 
    placeholder={placeholder} 
    name={name} 
    className="block p-2 my-2 text-black" 
    onChange={changeHandler}/>
}
```
### 4. Have One File for Each Component
```
// Don't do this:
import React from 'react';

// File name: Input.jsx
// This example shows how we are exporting 2 components from one file
// We should NOT do this
const Input = ({ type, placeholder, name, changeHandler }) => {
    return <>
    <input 
    type={type} 
    placeholder={placeholder} 
    name={name} 
    className="block p-2 my-2 text-black" 
    onChange={changeHandler}/>
    
    <Icon type="warning"/>
}
        <>

const Icon = ({ type, url}) => {
    return <img src={url} data-type={type} />
}

export {Input, Icon};
```

```
// Do this instead:
// Input.jsx: create 2 separate files for Input and InputIcon
import React from 'react';

const Input = ({ type, placeholder, name, changeHandler }) => {
    return <input 
    type={type} 
    placeholder={placeholder} 
    name={name} 
    className="block p-2 my-2 text-black" 
    onChange={changeHandler}/>
}

export default Input;
```
### 5. Don't Use Inline Functions
```
// Don't do this:
import React, { useState } from 'react';

function CounterInline() {
  const [count, setCount] = useState(0);

  const handleIncrement = () => {
    setCount(count + 1);
  };

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={handleIncrement}>Increment</button> 
    </div>
  );
}

export default CounterInline;

```
```
// Do this instead:
import React, { useState } from 'react';

// Standalone function for incrementing
function incrementCount(currentCount, setCount) {
  setCount(currentCount + 1);
}

const CounterStandalone = () => {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => incrementCount(count, setCount)}>Increment</button>
    </div>
  );
}

export default CounterStandalone;
```
### 6. Implement a 404 Component and Route
```
   <route path="*" component={<Error404/>} />
```
### 7. Fetch Data Progressively
fetch the data on-demand – for example, on scrolling into view, on clicking of the pagination, and so on.
```
// install react-lazyload package
npm install react-lazyload
```
```
// Create a component - ItemList.jsx
import React, { useState, useEffect } from 'react';
import axios from 'axios';

const ItemList = () => {
  const [items, setItems] = useState([]);

  useEffect(() => {
    // Fetch data from your API here
    axios.get('https://example.com/api/items')
      .then(response => {
        setItems(response.data);
      })
      .catch(error => {
        console.error('Error fetching data:', error);
      });
  }, []);

  return (
    <div>
      <h2>Item List</h2>
      <ul>
        {items.map(item => (
          <li key={item.id}>
            {item.name}
          </li>
        ))}
      </ul>
    </div>
  );
};

export default ItemList;
```
```
// App.js
import React, { lazy, Suspense } from 'react';
import LazyLoad from 'react-lazyload';

// Import the lazy-loaded component
const ItemList = lazy(() => import('./ItemList'));

function App() {
  return (
    <div>
      <h1>React LazyLoad with API Data Example</h1>

      {/* Use React LazyLoad to lazy-load the component */}
      <LazyLoad height={200}>
        <Suspense fallback={<div>Loading...</div>}>
          <ItemList />
        </Suspense>
      </LazyLoad>
    </div>
  );
}

export default App;

```
### 8. Use Unique Values for Key Attributes
```
// List.jsx
import React from 'react';

const List = ({ items }) => (

  return(<ul>
    {items.map((item, index) => (
      <li key={index}>{item}</li>
    ))}
  </ul>)
);

export default List;
```
```
// App.jsx
import List from './List';

const App = () => {
  const items = ['Item 1', 'Item 2', 'Item 3', 'Item 4', 'Item 5'];

  return (
    <div>
      <h1>Simple List Example</h1>
      <List items={items} />
    </div>
  );
};

export default App;
```
### 9. Use Types
```
import React from 'react';
import PropTypes from 'prop-types';

const UserCard = ({ name, age, email }) => {
  return (
    <div>
      <h2>User Card</h2>
      <p>Name: {name}</p>
      <p>Age: {age}</p>
      <p>Email: {email}</p>
    </div>
  );
};

// Define the prop types for the UserCard component
UserCard.propTypes = {
  name: PropTypes.string.isRequired, // A required string prop
  age: PropTypes.number.isRequired,  // A required number prop
  email: PropTypes.string,           // An optional string prop
};
```
```
import UserCard from 'userCard';

const App = () => {
  return (
    <div>
      <h1>PropTypes Example</h1>
      <UserCard name="John Doe" age={30} email="john@example.com" />
    </div>
  );
};

export default App;
```
### 10. Use the lazy()  and Suspense() Functions
```
const LazyComponent = lazy(() => import('./LazyComponent'));
```
```
 <Suspense fallback={<div>Loading...</div>}>
        {/* The LazyComponent will only be loaded when needed */}
        <LazyComponent />
 </Suspense>
```