The combination of Web Components Custom Elements and JavaScript `__proto__` causes some headaches for FakeMaker. 

Custom Elements use the prototype chain to attach application behavior to DOM Elements. When a Custom Element type is attached to the DOM with `document.registerElement()`, the second argument has an optional `prototype` property intended to be the `__proto__` value of every Custom Element instance. This optional object must have `HTMLElement.prototype` on its prototype chain.

During the `document.registerElement()` call, the Custom Element lifecycle function `createdCallback()` fires. This function is application-defined but called by DOM; it is a method of a DOM element.  Thus it's `this` pointer must be a proxy, but it will have a non-proxy object -- the app-defined lifecycle functions at least -- on its proto chain followed by `HTMLElement.prototype`, a proxied object, further along the chain. For example, the proto chain might be a proxy (`this` own properties), a non-proxy (app-defined lifecycle functions), then a proxy (`HTMLElement.prototype`), followed by additional proxied Element proto objects.

Now consider `name` property lookup inside of the application-defined lifecycle function, given that we want to return a proxy for any DOM object accessed by the application and yet we do want to proxy any application-defined objects. The `get` operation traps when called on `this`. If we find the `name` as a 'own' property we know to return a proxied result. Otherwise we need to look on the proto chain for `name`. 

To look on the proto chain we can call `Reflect.get(proto, name, reciever)`. If `name` is an own property, then we only need to consider the proto object itself. If the proto object is not DOM, then we should return the value as given by the `Reflect.get` call. Otherwise the proto object is DOM and we need to proxy the returned object. How can we determine if the proto object is DOM?

Typically the answer is "DOM objects are always proxied, so `isDOM` is the same as `isAProxy`". This test will work for Custom Element's `this` (isAProxy true) and for its `__proto__` (isAProxy false). 

If the `name` is not an own property, then the `Reflect.get()` call will traverse the proto chain. If `name` is an own property of a non-DOM proto object, the result should not be proxied; otherwise the get call will trap in the proxied `HTMLElement.prototype` object. 

In the get trap for `HTMLElement.prototype` we again may have an own property, which we know how to deal with. But if we need to move further up the proto chain we have a problem: the `__proto__` object on the `HTMLElement.prototype` is DOM but not a proxy. 

To solve this issue we assume that all proto objects of proxies are DOM unless we have specifically excluded the object. Then, just before we invoke the `document.registerElement()` call from our apply trap handler, we place the app-defined prototype objects on the exclusion list (`expandoPrototypes`)