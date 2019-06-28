## Concepts to know in React.JS
* The component lifecycle
  * components are born, do something, then die.
  * They are constructed
  * Then they are rendered
  * They then update every time their state or props change
  * if the shouldComponentUpdate returns false the update cycle ends
  * they can also be forceUpdate d. Which directly causes a rerender (typically avoided)
  * After the component has run its course it gets unmounted...and dies
* High order Components
  * is a function that takes a component and returns a new one
* React State and setState()
  * the only way we should change state is the setState method
  * this takes an object and merges it into the current state
  * setState is async!
* React Context
  * global state for components
  * React context API allows you to create global context objects that can be given to any component you make. Allowing you to share data without having to pass props down all the way through the DOM tree
  * take initial state, and set it as wrapper components state, define any methods, wrap component in the Contect.Provider component. Pass in out state and function into the value props. Now the children get these in context when wrapped with the Context.Consumer component. 
