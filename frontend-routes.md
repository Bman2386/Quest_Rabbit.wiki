Components are organized as follows

* `Root`
    * `App`
      * `Navbar`
      * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

* /
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/users/:userId`
  * `ProfileComponent`
    * `QuestIndex`
       * `QuestIndexItem`
* `/quest/new`
    * `QuestForm`
* `quest/:questId`
     * `QuestShow`
* `quest/:questId`
     * `CompleteQuestForm`
* `/review/new`
     * `ReviewForm`
* `/review/`
     * `ReviewIndex`
* `/categories/`
     * `ShowCategories`

