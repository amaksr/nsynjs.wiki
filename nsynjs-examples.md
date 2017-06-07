# nsynjs examples

## Node

### [node-async-constructor](https://github.com/amaksr/nsynjs/tree/master/examples/node-async-constructor)
 Constructor that calls slow asynchronous functions.

### [node-copy-files](https://github.com/amaksr/nsynjs/tree/master/examples/node-copy-files)
 Recursive copy of directory tree from one place to another, copying of large files chunk-by-chunk.

### [node-module-loading](https://github.com/amaksr/nsynjs/tree/master/examples/node-module-loading)
 Example of loading modules of various types into both native code and synchronous code.

### [node-mysql](https://github.com/amaksr/nsynjs/tree/master/examples/node-mysql)
 Sequential inserting large number of rows into MySQL database.

### [node-readline](https://github.com/amaksr/nsynjs/tree/master/examples/node-readline)
 Example of reading text file of any size line-by-line.

## Browser

### [browser-ajax-seq.html](https://github.com/amaksr/nsynjs/blob/master/examples/browser-ajax-seq.html) [browser-ajax-seq.js](https://github.com/amaksr/nsynjs/blob/master/examples/browser-ajax-seq.js)
 Loading URLs sequentially, stopping synchronous code with cancelling underlying pending ajax request.

### [browser-cached-ajax-seq.html](https://github.com/amaksr/nsynjs/blob/master/examples/browser-cached-ajax-seq.html) [browser-cached-ajax-seq.js](https://github.com/amaksr/nsynjs/blob/master/examples/browser-cached-ajax-seq.js)
 Loading URLs sequentially with some cache logic, stopping synchronous code with cancelling underlying pending ajax request.

### [browser-goto.html](https://github.com/amaksr/nsynjs/blob/master/examples/browser-goto.html)
 Example of _goto_.

### [browser-array-map-plyfill.html](https://github.com/amaksr/nsynjs/blob/master/examples/browser-array-map-plyfill.html)
Compiling polyfill of Array.prototype.map, and making Array.prototype.map nsynjs-compatible.