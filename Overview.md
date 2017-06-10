# Overview

Main purpose of nsynjs is to provide JavaScript developer with ability to switch from event-driven programming back to traditional for some pieces of logic. Nsynjs introduces layer of synchronous logic, that is executed in it's own event loop, has it's own stack and local variables.

Almost any function can be executed synchronously via nsynjs engine by `nsynjs.run()` method. Nsynjs will decompose each statement, expression, reference, etc and evaluate them piece by piece, the same way traditional JavaScript would do. The difference is in how function calls are handled.

Traditional JavaScript can handle it in 2 ways:

1. ES2015 JavaScript would execute function call, get the result and continue.

2. JavaScript of Tomorrow (ES7) has an option: if function is marked with "async/await" keyword, the engine would pause until the promise, that function have to return, is resolved or rejected.

Nsynjs, on the other hand, handles function calls differently. Once function call is encounterd, nsynjs evaluates type of function that is being called:

1. If function is defined inside nsynjs-executed logic, it will be executed via nsynjs engine synchronously.
2. If function is has property `nsynjsHasCallback` set to 'true', that means this function is a wrapper, that calls some asynchronous function with callback, and that nsynjs engine should pause. It is a responsibility of logic inside callback to post the results and to resume execution.
3. Otherwise function is native code that returns result immediately. There are 2 possible scenarios here:
  * Returned result is NOT a promise (does not have `then()` method) - in this case engine just continues execution.
  * Returned result is a promise (has `then()` method) - in this case engine would wait for it to resolve or reject.