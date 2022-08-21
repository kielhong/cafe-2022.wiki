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
 

## Issue
* MongoDB ZonedDateTime 이슈
  * Custom Converter 를 만들어야 함 - https://www.baeldung.com/spring-data-mongodb-zoneddatetime
* MongoDB LocalDateTime precision 이슈
  * https://stackoverflow.com/a/59987317/9339330
  * MongoDB Date type has a precision of milliseconds. nanoseconds 부분이 사라짐
