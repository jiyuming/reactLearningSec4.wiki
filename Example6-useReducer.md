 ## for complex state manipulations
### 1. use useReducer instead of useState
* useReducer(reducer function, default state) 
* returns **an array** with 2 values. The first one is the **state value**, and the second value is the **dispatch function** which is further used to trigger an action with the help of array destructuring.
```javascript
const reducer = (state, action) => {}; // further to trigger an action
const defaultState = {                 // a state value
  people: [],
  isModalOpen: false,
  modalContent: 'hi there',
};

const Index = () => {
  const [state, dispatch] = useReducer(reducer, defaultState);...
```

### 2. an input field, add button, show modal: entered name, submit, show modal, display list; empty input, submit, show modal, display list