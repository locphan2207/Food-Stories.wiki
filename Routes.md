## Frontend Routes
   _**Note**: The original page does not use a lot of front-end routes. It almost reloads the entire page every time users navigate throughout the website. However, my goal is to try my best to design this project as a single-page web application. So here it goes, the frontend routes._  

* /login
* /signup
* /recipes
  * /recipes/:recipeId
* /stories
  * /stories/:storyId 
* /how-tos
  * /how-tos/:videoId (use videoId because how-to is also video)
* /videos
  * /videos/:videoId 
***
## API Endpoints
### users 
`POST /api/users` - sign up  

### stories
`GET /api/stories` - returns relevant stories  
`GET /api/stories/:id` - returns story  
`POST /api/stories` - creates a story  
`PATCH /api/stories/:id` - edit a story  
`DELETE /api/stories/:id` - remove a story  

### recipes
`GET /api/recipes` - returns relevant recipes  
`GET /api/recipes/:id` - returns recipe  
`POST /api/recipes` - creates a recipe  
`PATCH /api/recipes/:id` - edit a recipe  
`DELETE /api/recipes/:id` - remove a recipe  

### videos
`GET /api/videos` - returns relevant videos  
`GET /api/videos/:id` - returns video  
`POST /api/videos` - creates a video  
`PATCH /api/videos/:id` - edit a video  
`DELETE /api/videos/:id` - remove a video  

### comments
`POST /api/:storyId/comments` - comment a story  
`POST /api/:recipeId/comments` - comment a recipe  
`DELETE /api/comments/:commentId` - delete a comment  

### ratings
`POST /api/:storyId/ratings` - rate a story  
`POST /api/:recipeId/ratings` - rate a recipe  
`PUT /api/ratings/:ratingId` - update a rating   

### likes
`POST /api/:commentId/likes` - like a comment  
`DELETE /api/likes/:likeId` - unlike   
