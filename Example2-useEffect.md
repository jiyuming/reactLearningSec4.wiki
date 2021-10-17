### 1. useEffect by default runs after every re-render
### 2. the second parameter - "dependencies" array
* The useEffect hook takes a second parameter, a “dependencies” array, that will only re-run the effect when the values within the array change across re-renders. This allows us to optimize how many times the effect is run.
* By default, useEffect always runs after render has run. This means if you don't include a dependency array, and you're using useEffect to fetch data to display it, you will always trigger another render after useEffect runs.
### 3. fetch data: list github users
useEffect(**this parameter must not be an async function**)
```javascript
const [users, setUsers] = useState([]);

const getUsers = async()=>{
  const response = await fetch(url);
  const users = await response.json();
  //setUsers(users); // cause infinite loop, why? setUsers() -> re-render -> useEffect() runs after every re-render -> trigger re-render
                     // how to fix it? add dependencies array
}

useEffect(()=>{
  getUsers();
})  // change it to }, []) to avoid loop
```