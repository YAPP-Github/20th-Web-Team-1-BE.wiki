### 나무숲
```http
-- GET /api/users/{userId}/forest(?page=0) -- 수정
GET /api/forest(?page=0)
```

응답
 - 성공
   - ForestResponseDto
   - List<Tree> (TreeId, TreeName)
   - entireTreeSize
   - List사이즈 최대 4개, entireTreeSize 최대 8개 
 - 실패 400
   - page요청 잘못되었을때 (page는 0,1만 가능)
 - 실패 404
  - 존재하지 않는 userId

### 나무
```http
--GET /api/users/{userId}/forest/{treeId}--수정
GET /api/forest/{treeId}
```
- 성공 200
  - TreeResponseDto
  - ```
    id, name, level, prevId(미리계산), nextId(미리계산), 
    messages: { messagesId, content, anonymous, senderNickName, senderProfileImage, }
    ```
- 실패 404
  - 존재하지 않는 treeId (prev,next 에러처리도 한번에 가능)
  - 존재하지 않는 userId