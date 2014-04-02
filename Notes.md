Expandos:

* `this` is a proxy and `foo` is a DOM function: `this.foo()` needs to run thru 'apply' trap. Not an **expando**.
* `this` is a proxy and `foo` is added by JS: `this.foo()` should be a normal call, so 'get' trap returns the function and js uses the proxy for `this` in the call. Is an **expando**.
* `this` is a proxy and `foo` is added via eg `options.prototype` all to `registerElement()`. Also an **expando**.

To test expandos we need to know which functions are DOM functions. Currently we do this by recording 'original properties' on objects when proxy is created.
