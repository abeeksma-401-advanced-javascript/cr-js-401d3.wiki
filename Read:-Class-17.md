## Node.Js Event Emitter
* Objects that emit events are members are EventEmitter class
* When an EE object emits and event all functions attatched to that event are called synchronously 
* If we want to break that flow and switch to async we can use setImmediate() or process.nextTick() methods
* IF we want to invoke only once we can use eventEmitter.once()
