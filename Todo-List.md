# Cape.JS Todo List

## Cape.*

* Debug mode.
* Write API docs.
* Write tutorials.

## Cape.Component

## Cape.MarkupBuilder

## Cape.DataStore

## Cape.CollectionAgent

* Add `namespace` and `parent` options. Remove the `pathPrefix` option.

## Cape.Router

* Allow users to see the list of routes (debug mode).
* Write tests on before navigation callbacks.

## Cape.RoutingMapper

## Todo List (v1.2)

* Better handling of check boxes. true, false, 1, 0. Add `#is` method to `Cape.Component`.
* Add `#historyBack` that calls `window.history.back()`. See [#7](https://github.com/oiax/capejs/pull/7)
* Rails like named routes and `Router#navigate(obj, obj, ...)`.
* Add `#beforeRefresh` and `#afterRefresh` callbacks to the `Component`.

## Todo List (v1.3)

* Require [node-extend](https://github.com/justmoon/node-extend)

## Todo List (v2.0)

* Deprecate `Cape.extend`, `Cape.deepExtend`, and `Cape.merge` in favor of `node-extend`.
* (Pending) Deprecate `Cape.createComponentClass` and `Cape.createDataStoreClass`. 
Developers are adviced to define classes like this:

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
