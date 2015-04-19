# Cape.JS WIKI

* [[Todo List]]
* [[New Routing API]]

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
var router = new Cape.Router();
router.draw(function(m) {
  // Define a route for empty hash.
  m.root('top.index');
  // Define a route from 'help' => Docs.Help.
  m.page('help', 'docs.help');
  // Define a route from 'docs/about' => Docs.About.
  // Same as m.page('docs/about', 'docs.about').
  m.page('docs/about');
  // Define four routes:
  //   'articles' => to Articles.List
  //   'articles/:id' => Articles.Item
  //   'articles/new' => Articles.Form (*)
  //   'articles/:id/edit' => Articles.Form (*)
  // (*) The component 'Articles.Form' is shared by two pages.
  m.list('articles');
  // Define three routes:
  //   'home_address' => to HomeAddress.Content
  //   'home_address/new' => HomeAddress.Form (*)
  //   'home_address/edit' => HomeAddress.Form (*)
  // (*) The component 'HomeAddress.Form' is shared by two pages.
  m.item('home_address');
  // Define six routes
  //   'books' => Books.List
  //   'books/:id' => Books.Item
  //   'books/:book_id/reviews' => Reviews.List
  //   'books/:book_id/reviews/:id' => Reviews.Item
  //   'books/:book_id/reviews/new' => Reviews.Form
  //   'books/:book_id/reviews/:id/edit' => Reviews.Form
  m.list('books', { except: [ 'new', 'edit' ]}, function(m) {
    m.list('reviews');
  });
  // Define a route
  //   'announcements' => Announcements.List
  m.list('announcements', { only: [ 'list' ]});
  // Define a namespace
  m.namespace('admin', function(m) {
    // Connects 'admin' to Admin.Top.Index.
    m.root('top.index');
    // Connects 'admin/help' to Admin.Docs.Help.
    m.page('help', 'docs.help');
    // Define four routes:
    //   'admin/articles' => to Admin.Articles.List
    //   'admin/articles/:id' => Admin.Articles.Item
    //   'admin/articles/new' => Admin.Articles.Form
    //   'admin/articles/:id/edit' => Admin.Articles.Form
    m.list('articles');
  })
})
```
