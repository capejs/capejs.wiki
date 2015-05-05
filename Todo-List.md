# Cape.JS Todo List

## Cape.*

* Setup Travis CI.
* Debug mode.
* Write API docs.
* Write tutorials.

## Cape.Component

* Remove `afterMount`.
* Remove `if (global.Cape.router) global.Cape.router.detach(this);`.

## Cape.MarkupBuilder

* Add `#on`. Usage:

```javascript
m.on('click', function(e) { this.addItem() }).span('Add');
```

## Cape.DataStore

## Cape.Router

* Allow users to see the list of routes (debug mode).
* Write tests on before navigation callbacks.

## Cape.RoutingMapper

## Todo List (v1.1)

* Add `#historyBack` that calls `window.history.back()`. See [#7](https://github.com/oiax/capejs/pull/7)
* Rails like named routes and `Router#navigate(obj, obj, ...)`.