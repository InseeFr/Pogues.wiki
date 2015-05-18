This document provides a description of the design or architectural choices for the Pogues app.

#Overview

The four most important ideas are :

1. Pogues is a [Single Page Application](http://en.wikipedia.org/wiki/Single-page_application), meaning most if not all of its business and navigation logic is in the browser.

2. To master complexity, we adopted the [Flux](http://facebook.github.io/flux/) pattern, that provides a clean separation of concern and a [one-way dataflow](https://facebook.github.io/flux/img/flux-simple-f8-diagram-explained-1300w.png).

3. The views are [React](https://facebook.github.io/react/) components.

4. Models (i.e. business entities like questionnaire) are expressed through ES6 classes syntax.