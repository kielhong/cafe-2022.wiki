## Cafe
* GET /cafes?categoryId={categoryId}
* GET /cafes/{cafeId}
* POST /cafes
  * id: String
  * name
  * description
  * categoryId
* PUT /cafes
* DELETE /cafes/{cafeId}

## Board
* GET /boards?cafeId={cafeId}
  * default order = listOrder asc
* GET /boards/{boardId}
* POST /boards
  * cafeId
  * name
  * listOrder

## Article
* GET /articles?boardId={boardId}&page=1&size=15
* GET /articles/{articleId}
* POST /articles
  * subject
  * body
  * user 
    * username
    * nickname

## Comment
* GET /comments?articleId={articleId}
* POST /comments
   * body
   * user
     * username
     * nickname
 

