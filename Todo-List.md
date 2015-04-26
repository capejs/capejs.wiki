# Cape.JS Todo List

## Cape.*

* Move `session` property to `Cape.Router`
* Debug mode.
* Write API docs.
* Write tutorials.

## Cape.Component

* The `#mount` method should take a `Navigation` object as its second argument.
* Add `#reload` method which take a `Navigation` object as its first argument.
* ~~The `#val(key, value)` method should call refresh() if the object has been mounted.~~
* Allow the `#val` method to take an object as a attribute set.
* ~~Make `#refresh` private.~~
* ~~Add `state` property to hold private data (like React).~~
* ~~Add `#setState` to set values of `state` property (like React).~~
* ~~Thread safety on refresh().~~ -- Not necessary, maybe. See [EventLoop](https://developer.mozilla.org/en-US/docs/Web/JavaScript/EventLoop).

```
    for (var key in options) {
      if (typeof options[key] === 'function') {
        options[key] = options[key].bind(Cape.clone(this.main.component))
      }
    }
```

## Cape.MarkupBuilder

* Add `#style` method which allows users to specify styles cumulatively.
* Allow `#attr`, `#class`, `#data`, `#style` to take an object as the first argument to 
  set several values at a time.
* ~~Escape texts by default.~~
* ~~Add `#rawText` to add text node without escape.~~

## Cape.DataStore

* Add `#reload` method which take a route object as its first argument.

## Cape.Router

* Remove these properties: `params`, `namespace`, `resource`, `action`, `container`, `component`, `wait`.
* Pass a `Navigation` object to the component to be mounted.
* Pass a `Navigation` object to the components when `#notify` is called.
* Allow the URL hash to include query part such as `?name=John&page=3`
* Allow users to see the list of routes (debug mode).
* Write tests on before navigation callbacks.
* Add `#historyBack` that calls `window.history.back()`. See [#7](https://github.com/oiax/capejs/pull/7)

## Cape.RoutingMapper

## Cape.Navigation

* New class. This holds these properties: `params`, `namespace`, `resource`, `action`, `container`, `component`, `wait`.
## Todo List (v1.1)

* Rails like named routes and `Router#navigate(obj, obj, ...)`.