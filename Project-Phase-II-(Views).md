Second phase of your web2py based project includes these steps:

* Choose a CSS template which fits your site's theme and adapt it to web2py templating system. Split your main template file into different parts (i.e. header, sidebar etc.) for easier maintenance.

* Create an About page and list group member name and numbers in it. Make this page part of your navigation menu.

* Similar to what we did for books in our class example application:

   * In your default controller, create a global collection (list or a dict) to store your items data. Each item data should contain at least four properties of the main item type you proposed. 5 different items would suffice.
   * By using this variable create a page which will list your items as links in a nice manner. For instance if your item is Games, then `app/default/games` could be this page and each link may have the format `app/default/game/n` where `n` is the id of the item (hint: use `request.args` for `n`). Make this listing page also part of your navigation menu.
   * Create also a handler/view for individual item pages and show item data in a nice manner to the user. So the links in the listing page described above should work.

These are the minimal and required steps for this phase. If you want, you can send a more advanced version (i.e more than one item type).

**Submission**: Pack your application directory through web2py's admin panel and send the .w2p zipped file to pembeci@gmail.com until 29 Nov 2016 Tuesday midnight. 