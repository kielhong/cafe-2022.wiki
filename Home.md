## Cafe
* GET /cafes?categoryId={categoryId}
* GET /cafes/{cafeId}
* POST /cafes
  * id: String
  * name
  * description
  * categoryId
* PUT /cafes/{cafeId}
  * name
  * description
  * categoryId
* DELETE /cafes/{cafeId}

## Board
* GET /boards?cafeId={cafeId}
  * default order = listOrder asc
* GET /boards/{boardId}
* POST /boards
  * cafeId
  * name
  * boardType: BoardType
  * listOrder

## Article
* GET /articles?boardId={boardId}&page=1&size=15
* GET /articles/{articleId}
* POST /articles
  * boardId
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
 

