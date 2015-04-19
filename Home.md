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
  // Same as m.page('docs/about', 'docs.about').
  m.page('docs/about');
  // Defines four routes:
  //   'articles' => to Articles.List
  //   'articles/:id' => Articles.Item
  //   'articles/new' => Articles.Form (*)
  //   'articles/:id/edit' => Articles.Form (*)
  // (*) The component 'Articles.Form' is shared by 'new' and 'edit' pages.
  m.list('articles');
  // Defines three routes:
  //   'home_address' => to HomeAddress.Content
  //   'home_address/new' => HomeAddress.Form (*)
  //   'home_address/edit' => HomeAddress.Form (*)
  // (*) The component 'HomeAddress.Form' is shared by 'new' and 'edit' pages.
  m.list('books', { except: [ 'new', 'edit' ]});
  m.list('announcements', { only: [ 'list' ]});
  m.namespace('admin', { path: 'adm' }, function(m) {
    m.root('top.index'); // Connects 'adm' to Admin.Top.Index.
    m.page('help', 'docs.help'); // Connects 'adm/help' to Admin.Docs.Help.
    m.list('articles');
  })
})
```
