# Cape.JS WIKI

## TODO LIST

### `Cape.*`

* Write API docs.
* Write tutorials.

### `Cape.Component`

### `Cape.MarkupBuilder`

* Add `#labelOf` to create a `label` node with appropriate `for` attribute. When `'gender'` is given as its first argument, it sets `'field-gender'` to the `for` attribute of `label` node. If the form has a name like `'alpha'`, the value of `for` attribute should be `'alpha-field-gender'`.
* `#textField`, `#textareaField`, `#checkBox`, `#radioButton`, and `#selectBox` should set the element's `id` attribute according to the naming rule of `#labelOf`.
* Alias `#sp` to `#space` method.

### `Cape.DataStore`

### `Cape.Router`

* Add `#historyBack` that calls `window.history.back()`. See [#7](https://github.com/oiax/capejs/pull/7)
* Add `#root` method.

### `Cape.RoutingMapper`

* Change the format of `#match` method's first argument from `component#action` to `namespace/component`.
* Deep nesting of namespaces.
* Fix bug of `#resources` and `#resource`. Their second argument should be optional.
