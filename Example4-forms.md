### 1. create a form to add a person with name and email: grab user input data
* event handler when submit a form
* <lable> attribute in React
### 2. change the state after input changes
```javascript
         <input
            type="text"
            id="firstName"
            name="firstName"
            value={firstName}
            onChange={(e) => setFirstName(e.target.value)} />
```
### 3. save add person to a list and display each item
* store the input person, add the new person to the list
```javascript
  const [people, setPeople] = useState([]);
...
      const person = { id: new Date().getTime().toString(), firstName, email };
      setPeople((people) => {
        return [...people, person];
      });
```
* display each person
```javascript
       {people.map((person) => {
          const { id, firstName, email } = person;
          return (
            <div className="item" key={id}> // must have a key
              <h3>{firstName}</h3>
              <p>{email}</p>
            </div>
          );
        })}
```
### 4. simplyfy the code to handle large amount of user input
```javascript
const handleChange = (e) => {
    const name = e.target.name; // <input name='...' value=... ...>
    const value = e.target.value;
    setPerson({ ...person, [name]: value }); // '...person' to copy exsited person properties, because you have 3 input, state updated each time
                                             // '[name]' to tell the property name dynamicly
  };
```
```javascript
const handleSubmit = (e) => {
    e.preventDefault();
    if (person.firstName && person.email && person.age) {
      const newPerson = { ...person, id: new Date().getTime().toString() };
      // setPeople((people) => {              // pass in a function
      //   return [...people, newPerson];
      // });
      setPeople([...people, newPerson]);     // pass in a value
      setPerson({ firstName: '', email: '', age: '' });
    } else {console.log('empty values');}
  };
```