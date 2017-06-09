> Make your component aware of breakpoint and device width just by connecting to store.

This is a helper library to make your redux based application more responsive. 

## If you use Redux in your application You may need **redux-breakpoint** library for the following cases,
     * When you have to write different rendering logic for different device width breakpoint. Because, your JS is not a close friend with CSS media-query. 

     * If you are writing or using any component level responsive library to detect width change/ breakpoint change, then you're against the core principle of Redux - **Single source of truth. **  Device width change / breakpoint change is common for all component, So it must be in redux store.


## Installation

`npm install redux-breakpoint --save`

### 2) Use syncBreakPointWithStore() 
  It is similar to syncHistoryWithStore from react-redux-router.
  In your index.js, call syncBreakPointWithStore function by passing your store object.

`import syncBreakPointWithStore from redux-breakpoint 
 ...
 store = createStore(
 syncBreakPointWithStore(store);
 ...
`


In React, Angular2 or in any component based web development, we use more third-party co