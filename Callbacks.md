By **callbacks** we mean app functions supplied to DOM for future use as event handlers. We have to do extra work for callbacks:
* We don't want to proxy the callback functions themselves: they should run in the player not be recorded.
* The `this` and the arguments may need to be proxies if they represent DOM elements. 
* The only correct value for these function objects is given by the app function code (we need to let the app pass us the function in both record and play back phases.

To handle callbacks, we create a list of them while recording, when the app calls DOM functions accepting callbacks. There are not so many such functions (eg `addEventListener()`, `setTimeout()`, but we can simply record all functions coming in as arguments to functions we proxy. Then the app-supplied callback is wrapped in another function to do special callback recording and to set up the `this` and arguments values to proxies as needed. The special callback record includes the index of the callback in the callback-list and the index of the proxy for `this`. 

However, one DOM function accepts callbacks as properties of an argument, `document.registerElement()`. We need special code for this case.

On playback we have to rebuild the list so we know which app function to call when the special callback records show up. Of course in playback we don't have DOM functions or proxies. Instead we have 'fake_functions'; these have 'registered_callbacks' array giving the number of function objects representing callbacks recorded. As we call the fake_functions in playback we build up the callbacks array to be consulted when we hit a special callback record corresponding to the recorded event.
