## Rendering Elements

* Elements are like the building blocks of React apps, they are plain objects unlike browser DOM elements. React DOM takes care of updating the DOM to match the React elements.

## Rendering an Element into the DOM

* Applications built with just React usually have a single root DOM node. If you are integrating React into an existing app, you may have as many isolated root DOM nodes as you like. To render a React element into a root DOM node, pass both to ReactDOM.render():
