# 게시판 서비스 API 문서
***
```/article```   
#### POST
- 게시글 작성 기능

#### Request body
```json
{
  "title": "제목(string)",
  "content": "내용(string)" 
}
```
#### Response body
###### Status Code: 200 Ok (정상 요청)
```json
{
  "id": "번호(number)",
  "title": "제목(string)",
  "content": "내용(string)",
  "createdAt": "생성 날짜와 시간(LocalDateTime)",
  "updatedAt": "수정 날짜와 시간(LocalDateTime)",
}
```
###### Status Code: 400 Bad Request (올바르지 않은 요청)   

```json
{
    "code": "400",
    "error type": "Bad Request",
    "message": "오류메시지(String)"
}
```
###### Status Code: 406 Not Acceptable (유효성 검사 처리) 
```json
{
    "code": "406",
    "error type": "Not Acceptable",
    "message": "오류메시지, 오류 내용(String)"
}
```

***
```/ariticle/all```  
#### GET
- 모든 게시글 불러오기 기능

#### Response body
###### Status Code: 200 Ok (정상 요청)

```json
{
  [
   {
     "id": "번호(number)",
     "title": "제목(string)",
     "content": "내용(string)",
     "createdAt": "생성 날짜와 시간(LocalDateTime)",
     "updatedAt": "수정 날짜와 시간(LocalDateTime)",
   },
  ]
}
```
###### Status Code: 400 Bad Request (올바르지 않은 요청)

```json
{
    "code": "400",
    "error type": "Bad Request",
    "message": "오류메시지(String)"
}
```
***

```/article?id={id}```
#### GET
- 특정 게시글 조회 기능
#### Request Param
```id: "번호(number)"```

#### Response body
###### Status Code: 200 Ok (정상 요청)

```json
{
  "id": "번호(number)",
  "title": "제목(string)",
  "content": "내용(string)",
  "createdAt": "생성 날짜와 시간(LocalDateTime)",
  "updatedAt": "수정 날짜와 시간(LocalDateTime)",
}
```
###### Status Code: 400 Bad Request (올바르지 않은 요청)
```json
{
  "message": "오류메세지(string)"
}
```
***


```/article/change```
#### POST
- 특정 게시글 수정 기능
#### Request body
```json
{
  "id": "아이디(number)",
  "title": "변경제목(string)",
  "content": "변경내용(string)",
}
```
#### Response body
###### Status Code: 200 Ok (정상 요청)
```json
{
  "id": "번호(number)",
  "title": "제목(string)",
  "content": "내용(string)",
  "createdAt": "생성 날짜와 시간(LocalDateTime)",
  "updatedAt": "수정 날짜와 시간(LocalDateTime)",
}
```
###### Status Code: 400 Bad Request (올바르지 않은 요청)
```json
{
    "code": "400",
    "error type": "Bad Request",
    "message": "오류메시지(String)"
}
```

###### Status Code: 406 Not Acceptable (유효성 검사 체크)
```json
{
    "code": "406",
    "error type": "Not Acceptable",
    "message": "오류메시지, 오류 내용(String)"
}
```

***
```/article/sortedAll```
#### GET
- 모든 게시글 생성 시간 순, 100개 정렬
#### Response body
###### Status Code: 200 Ok (정상 요청)
```json
[
    {
        "id": "번호(number)",
        "title": "제목(String)",
        "content": "내용(String)",
        "createdAt": "생성 날짜와 시간(LocalDateTime)",
        "updatedAt": "수정 날짜와 시간(LocalDateTime)",
    },
```
###### Status Code: 400 Bad Request (올바르지 않은 요청)
```json
{
    "code": "400",
    "error type": "Bad Request",
    "message": "오류 메시지(String)"
}
```
***
```/article/search-title?page={page}&keyword={keyword}```
#### GET
- 게시글 제목 키워드 검색
#### Request Param
```
   page: "페이지번호(number)",
   keyword: "검색키워드(String)"
```
#### Response body
###### Status Code: 200 Ok (정상 요청)
```json
[
    {
        "id": "번호(number)",
        "title": "제목(String)",
        "content": "내용(String)",
        "createdAt": "생성 날짜와 시간(LocalDateTime)",
        "updatedAt": "수정 날짜와 시간(LocalDateTime)",
    },
```
###### Status Code: 400 Bad Request (올바르지 않은 요청)
```json
{
    "code": "400",
    "error type": "Bad Request",
    "message": "오류 메시지(String)"
}
```

***
```/article?id={id}```
#### DELETE
- 특정 게시글 삭제 기능
#### Request Param
```id: "번호(number)"```
#### Response body
###### Status Code: 200 Ok (정상 요청)
###### Status Code: 400 Bad Request (올바르지 않은 요청)
```json
{
    "code": "400",
    "error type": "Bad Request",
    "message": "오류메시지(String)"
}
```

