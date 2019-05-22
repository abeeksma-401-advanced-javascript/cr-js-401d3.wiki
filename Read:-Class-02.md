* 3 different kinds of prototypical inheritance: es6+ ed
  * delegation/differential inheritance 
    * delegate prototype is an object that serves as a base for another ob
    * access a property on new it check there then prototype and so up the chain until it hits the root
    * can preserve memory resources because you only need one copy of each method shared by all instances!
    * drawback to delegation is that is no good for storing state (mutations carry one for all!)
  * Concatenative Inheritance/cloning/mixings
    * process of copying properties from one object to another without reference 
    * good way to store default states
    * better when combined with closures
  * functional inheritance 
    * uses factory functions then tacks on new props with concat inheritance
    * referred to as functional mixins
    * functions for extension allow function colsure to encapsulate private data (can force private state. 
    * can make it only usuable by privileged methods (methods defined withing closure's function scope)
  * Composition Over Class Inheritance
    * like guitar effect pedalboard! (something i actually get)
    * just plug in all the things you want to use
  * Stamps
    * are composable factory functions
    * returns objects instances based on descriptor
    * composable is a stamp or a plain old js object stamp descriptor
    * descriptor is a meta data object that containsn info needed to create object instance
    * descriptor contains 'methods' 'properties' 'initalizers' 'static properties'
  
* You-Don't-Know-JS/this & object prototypes
  *

* Eloquent JavaScript Functional Programming
  * functional programming produces abstraction through clever ways of combining functions
  * functions operating on other functions are higher order functions (can be used to generalize many algorithms)
  *

* Functional Programming In JavaScript (with practical examples part 1 )
  *
