# Cape.JS Todo List

## Cape.*

* Move `session` property to `Cape.Router`
* Debug mode.
* Write API docs.
* Write tutorials.

## Cape.Component

* Allow the `#val` method to take an object as a attribute set.

## Cape.MarkupBuilder

* Add `#style` method which allows users to specify styles cumulatively.
* Allow `#attr`, `#class`, `#data`, `#style` to take an object as the first argument to 
  set several values at a time.

## Cape.DataStore

* Add `#reload` method which take a route object as its first argument.

## Cape.Router

* Allow the URL hash to include query part such as `?name=John&page=3`
* Allow users to see the list of routes (debug mode).
* Write tests on before navigation callbacks.
* Add `#historyBack` that calls `window.history.back()`. See [#7](https://github.com/oiax/capejs/pull/7)

## Cape.RoutingMapper

## Todo List (v1.1)

* Rails like named routes and `Router#navigate(obj, obj, ...)`.