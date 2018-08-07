## Fronted Routes 
Our components are organized as follows:
* `Root`
   *  `App`
   * `NavBar `
      * (main component goes here)
      * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`
* `/`
  * `splash`
* `/login`
  * `SessionForm`
* `/singup`
  * `SessionForm`
* `/feed`
  * `PostIndex`
      * `PostIndexItem`
* `/users/:userId`
   * `ProfileComponent`
   * `PostIndex`
       * `PostIndexItem`
* `/posts/new`
   * `postform`
* `/posts/:postId`
   * `／posts/:postId/edit`
* `/posts/:postId/edit`
   * `PostForm`