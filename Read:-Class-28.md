##setState()
* React components with state render UI based on that state
* setState is the only legit way to update state after the initial state stetup
* `setState({ searchTerm: event.target.value })` example
*  setState() starts the reconciliation process. (the was React updates the DOM)
* the reconciliation process does not change the entire tree, except in a situation where the root of the tree is changes
* rule of thumb is to never mutate state directly, use setState()
* Object.assign() is used to copy data from a source object to a target object, if the data has the same keys
* this.state cannot always be depended on for changing previous state use an updater function like this example `changeCount = () => {
  this.setState((prevState) => {
    return { count: prevState.count - 1}
  })
}`
## Functional vs Class-Components 
* a functional component is just a plain JS function which accepts props as an argument and returns a react elements
* a class component require you to extend from React.Component and create a render function  which returns a React element. 
* functional components cannot use setState() as they are just plain JS
## Handling Events
* events are named using camelCase 
* with JSX you pass a function as the even handler rather than a string
