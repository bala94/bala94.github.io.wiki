> Make your component aware of breakpoint and device width just by connecting to store.

This is a helper library to make your redux based application more responsive. 

 You may need _redux-breakpoint_ library for the following cases:

1) When you have to write different rendering logic for different device width breakpoint. (JS and CSS media-query are not mutual friends). 

2) If you are writing or using any component level responsive library to detect width change/ breakpoint change, then you're against the core principle of Redux - **Single source of truth** .  Device width change / breakpoint change is global for your application, So it must be in redux store.

3) It can be used in React/ Angular2 or in any other application where redux is used.

**[Live Demo](https://bala94.github.io/)**


## Installation

`npm install redux-breakpoint --save`

## How to use

```js
import React from 'react'
import ReactDOM from 'react-dom'
import { createStore, combineReducers } from 'redux'
import { Provider } from 'react-redux'
import syncHistoryWithStore, {breakpointReducer} from 'redux-breakpoint'

import reducers from '<file-path>/reducers'

// Add the breakpoint reducer to your store
const store = createStore(
  combineReducers({
    ...reducers,
    breakpoint: breakpointReducer
  })
)

// make your store sync with device width change.
syncBreakpointWithStore(store);

ReactDOM.render(
  <Provider store={store}>
    <App/>
  </Provider>,
  document.getElementById('root')
)
```

 


###  syncBreakPointWithStore() 
  This is similar to syncHistoryWithStore from react-redux-router.
  As soon as you created the store object, call syncBreakPointWithStore function by passing your store object as written in the above code.

### breakpointReducer
  This is similar to routerReducer from react-redux-router. Wherever you combine the reducer, just add this along. 


### Example usage
  We'll take one Real use case. Let's say we want to use [DateRangePicker](https://github.com/airbnb/react-dates) component from airbnb's react-dates library.
  It has a property called orientation. And the value can be either "horizontal" or "vertical". To make this component responsive, I have to pass the property value as "vertical" For xs breakpoint (Mobile potrait), for other breakpoints I want to pass it as "horizontal". It's obvious that CSS media-query can't help in this case. **redux-breakpoint** is there to help us.  **Let's go..**
  

```js
import React from 'react'
import {connect} from 'react-redux';
import {DateRangePicker} from 'react-dates'  //Sample

class ExampleComponent extends React.Component{
  
   render(){
      let orientation = "horizontal";
      let {breakpoint} = this.props;
      if(breakpoint.isSmall){
         orientation = "vertical";
      } 
       
      return(

     <DateRangePicker orientation={orientation} /> 
     )
   }

}
mapStateToProps(state){ 
  return {
    breakpoint: state.breakpoint
  }
}

)
```

That's all it takes. It's just one example. When your application grow, you might need more Components/Container to be aware of breakpoints. So it does makes sense to keep the Breakpoint in Store and the calculation logic in reducer.
