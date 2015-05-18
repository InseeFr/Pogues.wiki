This document provides a description of the design or architectural choices for the Pogues app.

#Overview

Shortly, Pogues is a [Single Page Application](http://en.wikipedia.org/wiki/Single-page_application), meaning most if not all of its business and navigation logic is in the browser.

To master complexity, we adopted the Flux pattern, that provides a clean separation of concern and a one-way dataflow :

![Flux diagram](https://facebook.github.io/flux/img/flux-simple-f8-diagram-explained-1300w.png)

