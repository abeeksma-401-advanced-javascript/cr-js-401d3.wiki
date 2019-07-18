## Async Actions
* two crucial moments
  * the moment you start the call
  * the moment you receive an answer
* each moment usually requires change in application state, for api request you'll want to dispatch at least 3 different kinds of actions
   * an action that informs the reducers that the request began
   * an action informing the reducers that the request finished successfully
   * an action informing the reducers that the request failed
## THUNK
* redux thunk is a middleware that lets you call action creators that return a function instead of an action object. 
* used to delay the evaluation/calculation of an operation
* most commen use-case for Thunk isi for communicaating asychronisly with API to retrieve or save data
