# New API of Cape.RoutingMapper

This is still a proposal.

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
  m.many('articles');
  // Define three routes:
  //   'home_address' => to HomeAddress.Content
  //   'home_address/new' => HomeAddress.Form (*)
  //   'home_address/edit' => HomeAddress.Form (*)
  // (*) The component 'HomeAddress.Form' is shared by two actions.
  m.one('home_address');
  // Define ten routes
  //   'books' => Books.List
  //   'books/:id' => Books.Item
  //   'books/selected' => Books.Selected
  //   'books/:id/summary' => Books.Summary
  //   'books/:id/info' => Books.Info
  //   'books/new/quick' => Books.Quick
  //   'books/:book_id/reviews' => Reviews.List
  //   'books/:book_id/reviews/:id' => Reviews.Item
  //   'books/:book_id/reviews/new' => Reviews.Form
  //   'books/:book_id/reviews/:id/edit' => Reviews.Form
  m.many('books', { except: [ 'new', 'edit' ] }, function(m) {
    m.collection('selected');
    m.member('summary', 'info');
    m.new('quick');
    m.many('reviews');
  });
  // Define four routes
  //   'account' => 'Accounts.Item'
  //   'account/edit' => 'Accounts.Form'
  //   'account/summary' => 'Accounts.Summary'
  //   'account/emails'  => 'Emails.List'
  m.one('account', { only: ['show', 'edit'] }, function(m) {
    m.view('summary');
    m.many('emails', { only: ['index'] });
  });
  // Define a route
  //   'announcements' => Announcements.List
  m.many('announcements', { only: [ 'list' ]});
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
    m.many('articles');
  })
})
```

If we define a route with

```javascript
var router = new Cape.Router();
router.draw(function(m) {
  m.namespace('admin', function(m) {
    m.many('members', { only: [] }, function(m) {
      m.many('passwords', { only: 'edit' }
    })
  })
})
```

then the route has following properties:

* `namespace` -- `'admin'`
* `resource` -- `'members/passwords'`
* `action` -- `'edit'`
* `container` -- `'admin.passwords'`
* `component` -- `'form'`

## Another proposal

```javascript
var router = new Cape.Router();
router.draw(function(m) {
  // Define four routes:
  //   'articles' => to Articles.List
  //   'articles/:id' => Articles.Item
  //   'articles/form' => Articles.Form
  //   'articles/:id/form' => Articles.Form
  m.many('articles');
  // Define two routes:
  //   'home_address' => to HomeAddress.Content
  //   'home_address/form' => HomeAddress.Form
  m.one('home_address');
})
```
