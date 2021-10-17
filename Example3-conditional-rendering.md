### 1. fetch github user: Loading, Error, Uer
### 2. short-circuit evaluation and ternary operator
```javascript
<h1>{text || 'john doe'}</h1>
{isError && <h2>Error...</h2>}
{isError ? <p>ther is an error...</p> : <h2>there is no error</h2>}
```
### 3. show/hide components
```javascript
useEffect(() => {
    window.addEventListener('resize', checkSize);
    return () => {                                // !!! clean up function
      window.removeEventListener('resize', checkSize);
    };
  }, []);
```