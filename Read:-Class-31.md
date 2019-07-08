## Hooks at a glance
* Hooks allow you to use state and other React features without writing a class
* Hooks are backwards-compatible
* EXAMPLE: `import React, { useState } from 'react';
 
function Example() {
  // Declare a new state variable, which we'll call "count"
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>You clicked {count} times</p>
      <button onClick={() => setCount(count + 1)}>
        Click me
      </button>
    </div>
  );
}`
* State Hook can be used more than once in a single component
* the array destructing syntax lets us give different names to the state variables we declared by calling useState
* YOU MUST DO IT IN THE ORDER YOU WANT IT ALWAYS
* hooks are functions that let you 'hook into' React state and lifecycle features from function components
* they don't work inside classes
* Only call hooks at the top level , don't call inside loops, conditions, or nested functions
* only call Hooks from React function components. Don't call hoos from regular JavaScript functions
