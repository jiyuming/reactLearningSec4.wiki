### 1. custom hooks
 * why use custom hooks? to reuse the functionality
* how to use it? same as useState, useEffect
### 2. property types
* what you get back from an API is not garanteed. \
ie. products: [{id: '...', name: '...', image: {url:'...'}}...]. if one object does not have an image property, the code is broken
* use `import PropTypes from 'prop-types';` to check property
* set default properties for an object, there are 2 ways
### 3. react router

### 4. React.memo(), useMemo, useCallback