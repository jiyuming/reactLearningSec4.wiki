### 1. displays a title and a button, change the title when user clicks the button 
created a fragment displays a title and a button, failed. (index.css: .btn{...} .btn:hover{...} Hover the mouse on the button, button color changes)
### 2. use React function **useState** to change the title. 
```javascript
  let [title, changeTitle] = useState('Title to be changed');

  const handleClick = () => {
    counter++;
    changeTitle('Title changed ' + counter + ' times');
  };
```
### 3. lists people from an array, one button to clear all items, each item has a button to clear that single item
3.1 use React.useState() to retrieve the array data\
3.2 return a React.Fragment
```javascript
<React.Fragment>...</React.Fragment>
```
3.3 use .map() to get each item from the array and display it
```javascript
people.map((person) => {
  const person ={id, name} = person;
return(...);
```
3.4 create a clear all button, could use inline function, inline function has to be an arrow function which is not called immediately\
3.5 create a clear button for each item
* 3.5.1 create event handler, use .filter() to create new array
```javascript
//click 'remove', other people's name not displayed
  const removeItem = (id) => {
    let newPeople = people.filter((person) => { person.id !== id; }); // correction: people.filter((person) => person.id !== id ); 
    setPeople(newPeople);                                            // the callback in .filter returns a boolean, so person.id != id is a condition
  };
```