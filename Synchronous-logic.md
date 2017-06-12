Nsynjs allows to write and execute synchronous logic so that before next step is executed, all asynchronous events from previous step are finished:

1. If some function call returned a promise, synchronous logic will pause until promise is resolved or rejected.

2. If some step initiated function call with callback ([wrapper](https://github.com/amaksr/nsynjs/wiki/Wrappers)), synchronous logic will pause until callback is finished.

So, ideally, synchronous logic layer should be free from any functions with callbacks and promises.

# Writing logic with Promises

Traditional logic with promises require to use `than()` and `catch()` methods. With nsynjs it is not necessary: nsynjs checks if function returned promise (object with `than()` method), and if yes, it will automatically wait for promise resolution or rejection. When promise is resolved, it's value will be assigned to `data` property of returned value. If rejected, the exception will be thrown.

So, the use of any promisified function can be as simple as this:

    var responseObj = window.fetch(url).data;

or this:

    var fileContent = window.fetch(url).data.text().data

# Writing logic with wrappers

Using wrappers in synchronous logic is similar to using promisified functions, except wrappers are not limited to use `data` property, and may return results via different properties of returned object.

Wrapper functions are detected prior to function evaluation by checking if `nsynjsHasCallback` property of that function is set.