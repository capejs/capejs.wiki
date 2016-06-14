# Cape.JS Todo List

## Cape.*

## Cape.Component

## Cape.MarkupBuilder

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
