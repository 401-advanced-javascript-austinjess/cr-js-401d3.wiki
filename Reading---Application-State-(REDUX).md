# Redux
- A **predictable state container** for JavaScript apps

Example (_going to the bank_)
- **INTENTION/ACTION** => WITHDRAW_MONEY

- _The bank vault is to the bank what the Redux Store is to Redux_
- _The state of your application is the money that you spend_

**Principle #1**
* The State of your whole application is stored in an object tree within a single Redux store
- **Single source of truth**

**Principle #2**
* The only way to change the state is to **emit an action**, an object describing what happened
example: 
```
{
  type: "WITHDRAW_MONEY",
  amount: "$10,000"
}
```
- **State is read-only**

- _The cashier is to the bank what the reducer is to Redux_

- Now when you want to update the state of your application, _you convey your action to the reduce_ -- our own cashier

**Principle #3**
* To specify how the state tree is transformed by actions, **you write pure reducers**


