# React Component Hierarchy
## Function Component Hierarchy
 * `App`
    * `NavBar`
    * `Main`
    * `Footer`
## NavBar
 * `NavBar`
    * `SessionButtonsContainer` + `SessionButtons`
    * `SearchBarContainer`

**All other components will be rendered inside `Main`**
## Session
 * `SessionFormContainer` + `SessionForm`
## Main Page
* `RecipesContainer`
   * `Recipes`
        * `RecipePhotos` + `RecipeVideos`
## Profile
* `UserRecipesContainer`
    * `Recipes`
## Create Recipe
* `AddRecipeContainer`
   * `ImageUpload`
   * `Steps`

