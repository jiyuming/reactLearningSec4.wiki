### 1. create a form to add a person with name and email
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