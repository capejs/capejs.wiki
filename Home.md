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

### `Cape.RoutingMapper`

## New API of `Cape.RoutingMapper` (Proposal)

```javascript
mapper.draw(function(m) {
  m.root('top.index');
  m.page('help', 'docs.help');
  m.page('docs/about); // Same as m.page('docs/about', 'docs.about').
  m.list('articles'); // Defines routes to Articles.List, Articles.Item, and Articles.Form.
                      // Connects 'articles' to Articles.List.
                      // Connects 'articles/:id' to Articles.Item.
                      // Connects 'articles/:id/edit' and 'articles/new' to Articles.Form.
  m.item('home_address'); // Defines routes to HomeAddress.Content and HomeAddress.Form
                          // Connects 'home_address' to HomeAddress.Content.
                          // Connects 'home_address/new' and 'home_address/edit' to HomeAddress.Form.
  m.list('books', { except: [ 'new', 'edit' ]});
  m.namespace('admin', { path: 'adm' }, function(m) {
    m.root('top.index'); // Connects 'adm' to Admin.Top.Index.
    m.page('help', 'docs.help'); // Connects 'adm/help' to Admin.Docs.Help.
    m.list('articles');
  })
})
```
