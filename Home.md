# Wiki of nsynjs - sequential JavaScript executor

Nsynjs is an alternative JavaScript execution engine that automatically suspends execution until promises are resolved, and callbacks are finished, so you can write procedural code like this:

    var content = window.fetch(url).data.text().data;
                         ^               ^
                         |               |
                         |               +-- 2nd promise: nsynjs will wait and put result
                         |                   of 'resolve' into 'data'
                         |
                         +-- 1st promise: nsynjs will pause and put result into 'data'

Nsynjs allows to execute mix of asynchronous calls, arbitrary JavaScript logic, recursion, etc as if it was synchronous:

    // 2 asynchronous promisified calls
    var loginInfo = window.fetch('/login',loginData).data.text().data;

    var friends, friendsOnline=[];
    if(loginInfo.loggedIn) {

        // another 2 asynchronous promisified calls
        friends = window.fetch('/friends',options).data.text().data;

        for(var i=0; i < friends.length; i++) 

            // 2 more dependant asynchronous promisified calls
            if(window.fetch('/status?'+friends[i], opts).data.text().data.isOnline)
                friendsOnline.push(friends[i]);
    }
    return [loginInfo,friendOnline];