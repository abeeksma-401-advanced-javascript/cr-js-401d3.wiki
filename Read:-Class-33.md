## Context: react

* provides a way to share values between components without having to explicitly pass a prop through every level of the tree
* use context to share data that can be considered "global"
* use is when this "global" data is required by MANY components
* `const YourContext = React.createContext(defaultValue);` is used to create a context object
* when react renders a component that subscribes to this Context object it will read the current context value from the closest matching Provider above it in the tree
* the defaultValue argument is ONLY used when a coponent does not have a matching Provider above it in the tree
* Every Context object comes with a Provider React component that allows consuming components to subscribe to context changes
* one provider can be connected to many consumers
* all components that are descendants of a Provider will re-render whenever the Provider's value prop changes. 
