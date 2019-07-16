## Understanding Reduxx
* Redux is a predictable state container for JS apps
   * meaning it helps you write applications that behave consistently
* though kind of complicated, large and you have to write a bit, i helps in larger apps with lots of moving parts where managementn becomes a huge concern. 
* it like going to the bank to get cash
  * go to bank, talk to cashier, cashier gets the money
    * the vault is the STORE keeping things intact, the money is the STATE, the cashier is the REDUCER
* remember to keep keep state as read only, don't mutate your state
  * whenever you need to change/update the state of your Redux app, you need to dispatch an action, an object describing what happened
* to specify how the state tree is transformed by actions you write pure reducers

