# Cape.JS Todo List

## Cape.*

* `Cape.router` should have a _singleton_ instance of `Cape.Router` from the beginning.
* `Cape.vars` should have an empty object, which users can set arbitrary object to. Deprecate `Router#vars`.

## Cape.Component

## Cape.MarkupBuilder

* When `#on()` takes a string as second argument, it should bind the event to a function such as
`function(e) { Cape.router.navigateTo(str) }`. 
With this change, we can write like `m.onclick('articles').class('btn btn-default').span('Articles')`.
    * Or, add `#linkTo(str)` method.

## Cape.DataStore

## Cape.CollectionAgent

* Add `#show()` method.

## Cape.ResourceAgent

## Cape.Router

* The `#show` method should take the second argument (`params`).
* The `#redirectTo` method should take the second argument (`params`) and the third argument (`options`) like `#navigateTo` method.

## Cape.RoutingMapper

## Todo List (v1.5)

* Add `#historyBack` that calls `window.history.back()`. See [#7](https://github.com/oiax/capejs/pull/7)
* Rails like named routes and `Router#navigate(obj, obj, ...)`.
* Add `#beforeRefresh` and `#afterRefresh` callbacks to the `Component`.
* Allow users to see the list of routes (debug mode).
* Write tests on before navigation callbacks.

## Todo List (v2.0)

* Rewrite all in ECMAScript 6.
* Deprecate `Cape.extend`, `Cape.deepExtend`, and `Cape.merge` in favor of [Object.assign()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/assign).
* (Pending) Deprecate `Cape.createComponentClass` and `Cape.createDataStoreClass`. 
Developers are advised to define classes like this:

```
;(function(global) {
  var TodoList = function TodoList() {
    Cape.Component.apply(this, arguments);
  }
  Cape.extend(TodoList.prototype, Cape.Component.prototype);
  Cape.extend(TodoList.prototype, {
    render: function(m) {
      ...
    }
  });

  global.TodoList = TodoList;
})(window);
```

* `RoutingMapper` should take class itself instead of class name.

```javascript
router.draw(m => {
  m.root(TopPage)
  m.page('help', Help)
  m.resources('users', Users, { only: [ 'index', 'show' ] })
```

> In ECMAScript 2015, the classes defined in global context are _not_ properties of global object `window`.

* Deprecate `Cape.DataStore`.