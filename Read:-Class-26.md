#Hello World (react style)
* `ReactDOM.render(
  <h1>Hello, world!</h1>,
  document.getElementById('root')
);`  this is the tiniest of React apps. It displays Hello, World! to a page

# Introducing...... JSX!!!!
*  JSX produces React "elements"
*  JSX helps render logic with other UI logix
* `const name = 'Josh Perez';
 const element = <h1>Hello, {name}</h1>;

 ReactDOM.render(
   element,
   document.getElementById('root')
 );`  this is a short example of JSX, notice the funky h tags within the js?!
*  You can put any valid JS expression inside of those curly braces in JSX
* After compilation JSX expresion become regular JS function calls and evaluate to JS Ojbects. This means you can use JSX inside of if statements and for loop, assign it to variables, accept it as arguments and even return it from functions! Pretty nifty jazz magic if i don't say so myself. 
#Rendering the Elements (i bringeth the rain!)
* react elements are plain objects and are cheap to recreate. React DOM takes care of updating the DOM to match react elements.
* We get a nice happy div box somewhere in our HTML file like this `<div id="root"></div>`
* That bugger is called a 'root' DOM node because everything inside will be managed by REACT DOM!!
* to render an element into the root pass both to ReactDOM.render() `const element = <h1>Hello, world</h1>;
ReactDOM.render(element, document.getElementById('root'));`
* Reach elements are immutable. Once you make it you can't change its children or attributes. So we just make a new one
* react only updates what is necessary, so you dont have to reload all of the everything all the time. 
