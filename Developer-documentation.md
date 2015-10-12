#Notes:
* When editing the questionnaire, it will be necessary to create 'pending' components, for example a component can be referenced in a control while it is not yet created. For this, a special component group will be created and attached to the questionnaire. This group will have the reserved id 'PENDING_COMPONENTS'.

#References:
* Airbnb [ES6 style guide](https://github.com/airbnb/javascript) and [React style guide](https://github.com/airbnb/javascript/tree/master/react)
* [Thinking in React](http://facebook.github.io/react/docs/thinking-in-react.html)

#Tools of the trade:
## Data
* [DefiantJS](http://www.defiantjs.com/) : XPath for JSON objects. [Status : PENDING]

## Doc
* [ESDoc](https://esdoc.org/) : documentation tool for Javascript code [Status : PENDING]

#How tos
##React
### Props
A clean way to document a React component is to start its declaration with the `propTypes` object, making all the usable props explicit. And by the way, it allows props validation. 

```javascript
var Player = React.createClass({
  propTypes : {
    name: React.PropTypes.string,
    isInjured: React.PropTypes.boolean,
    getStats: React.PropTypes.func
  }
  // more
});

React.render(
  <Player name="Lebron James" isInjured=false getStats={getStats.bind(null, "James")} />,
  document.getElementById('player'));

```

See the [official documentation](https://facebook.github.io/react/docs/reusable-components.html).
##Logging
For logging purposes, we recommend using [our custom logger](https://github.com/InseeFr/Pogues/blob/master/src/js/logger/Logger.js).

Using it is simple as: 

```javascript
var Logger = require('../logger/Logger');

var logger = new Logger('Script', 'Module');

logger.info('hello!') // in the browser console --> [Module][Script] hello!

logger.debug('see my beautiful object', {k:'v'}, ':)');
```

This logger uses the [Config file](https://github.com/InseeFr/Pogues/blob/master/src/js/config/config.js) to actively determine if logging instructions in scripts in a module must be processed. If the module or namespace of a script is not in Config.log.activeNamespaces, then logging will not happen.