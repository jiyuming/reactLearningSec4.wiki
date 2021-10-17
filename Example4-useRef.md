## useRef 
* preserves value; 
* does not trigger re-render; 
* targets DOM elements/nodes
```javascript
useEffect(() => {
    refContainer.current.focus();
  }); ...
<input type="text" ref={refContainer} />
```