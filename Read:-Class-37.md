## Building forms using React
* react recommends using controlled components over refs to implement forms. 
* form data is usually handed by components and is typically impemented using controlled components
* the container components is responsible for maintaining the state, and each input gets a component of its own, which we call dumb components.
* then we use callback functions to handle form events 
* the callback function is triggered on events then pushes form values to local state

* another technique is uncontrolled components for creating input forms. 
  * this more like traditional HTML forms as the input form data is stored inside the DOM and not within the component
  * elements like the <input> and <textarea> maintain their own state which is updated when the input values change. 
