### useState: display a title and a button, change the title when user clicks the button
1. created a fragment displays a title and a button, failed. (index.css: .btn{...} .btn:hover{...} Hover the mouse on the button, button color changes)
2. use React function **useStatee** to change the title. userState(
```javascript
  let [title, changeTitle] = useState('Title to be changed');

  const handleClick = () => {
    counter++;
    changeTitle('Title changed ' + counter + ' times');
  };
```