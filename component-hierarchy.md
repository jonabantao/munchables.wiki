# React Component Hierarchy
## Function Component Hierarchy
 * `App`
    * `NavBar`
    * `Main` (Using Switch from React Router)
    * `Footer`
## NavBar
 * `NavBar`
    * `SessionButtonsContainer` + `SessionButtons`
    * `SearchBarContainer`
    * `Link To root button`
    * `Link To recipe/new` - Will be Route protected to disallow users not logged in.
## Footer
  * Mostly static. Links to own profile.

**All other components will be rendered inside `Main` using `Switch` and `Routes`**
## Session
 * `SessionFormContainer` + `SessionForm`
## Main Page
* `HeroImageComponent`
  * (BONUS) `HeroImageLinkList` (auto-scrolling)
* `RecipesIndexContainer` +  `RecipesIndexList`
  * `RecipeItem`
    * `RecipePhotos` + `RecipeVideos`
## Recipe Page
* `RecipeDetailContainer` + `RecipeDetail`
  * `RecipeMediaList`
    * `RecipeImageItem` + `RecipeVideoItem`
  * `RecipeBody`
  * `CommentListContainer`
    * `NewCommentButton`
      * `NewCommentForm`
## Create Recipe
* `NewRecipeContainer` + `NewRecipeForm`
   * `ImageUpload`
   * (BONUS: Split body into 'steps') `Steps`

