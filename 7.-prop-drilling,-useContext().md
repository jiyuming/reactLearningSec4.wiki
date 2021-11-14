in a big component tree, side effects of passing props from top component to lower component
1. passing down from very top to very bottom
2. avoid this prop drilling, pass directly from top level to lower level
``` javascript
const PersonContext = React.createContext();
const TopComponent = () =>{
...
return (
    <PersonContext.Provider value={ {removePerson}}> // pass removePerson as an object
      <List people={people} />
    </PersonContext.Provider> );
} ...
const LowerComponent =(...) =>{
    const { removePerson } = useContext(PersonContext); ... // use directly
}
```