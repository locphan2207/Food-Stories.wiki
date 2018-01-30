### General
* App
  * NavBar
  * MainPage (all other Components are rendered inside here)
  * Footer

***
### Session Form
* `SessionFormContainer` + `SessionForm`

***
### Recipe Index / Story Index / Category Index
* `RecipeIndexContainer` + `RecipeIndex`
  * `RecipeIndexItem` (Can be reused for Story, Category)

***
### Search Form
* `SearchFormContainer` + `SearchForm`
  * `FilterOptionsContainer` + `FilterOptions`
      * `FilterOptionItem`
  * `SearchResult`  
***
### Article (for Recipe and Story Showpage)
* `Article`
  * `ArticleHeader`
    * `ArticleNavbarContainer` + `ArticleNavbar`
  * `ArticleBody`
    * `ArticleTitle`
    * `ArticleAuthor`
    * `ArticleText`

***
### Comment
* `CommentContainer` + `Comment`
  * `CommentFormContainer` + `CommentForm`
  * `CommentIndexContainer` + `CommentIndex`
      * `CommentIndexItem`  

***
### Suggestion
* `SuggestionContainer` + `Suggestion`
  * `SuggestionItem`  

***
**BONUS** (for later)
### How-To Index / Video Index
* `HowtoIndexContainer` + `HowtoIndex`
  * `HowtoIndexItem` (Can be reused for Video)