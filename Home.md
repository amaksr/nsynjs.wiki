# Wiki of nsynjs - sequential JavaScript executor

Nsynjs is alternative JavaScript execution engine that automatically suspends execution until promises are resolved, and callbacks are finished, so you can write procedural code like this:

    var content = window.fetch(url).data.text().data;
                         ^               ^
                         |               |
                         |               +-- 2nd promise: nsynjs will wait and put result
                         |                   of 'resolve' into 'data'
                         |
                         +-- 1st promise: nsynjs will pause and put result into 'data'