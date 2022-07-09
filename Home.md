Welcome to the 20th-Web-Team-1-BE wiki!


# 배포 로그

## 3차
### 기간 
2022.06.26 (월) ~ 2022.07.04 (월)

### 작업 내용

구분 | 변경 내용 | 관련 API | PR | 담당 | 기타
-- | -- | -- | -- | -- | -- 
수정  | - TreeRequestDto.name 최대 글자수 20->10자로 변경, 에러메시지 수정 |`POST /api/forest`,`PUT /api/forest/treeId`|  #35  | 강지수
수정  | 비로그인 유저 헤더에 토큰 없이도 요청할 수 있게 api 수정  | `GET /api/forest` `GET /api/forest/{treeId}` `POST /api/messages`  | #38   |  강지수
추가 | 메세지 읽음 처리 API 추가|  `PUT /api/messages/alreadyRead` | #34 #49 |  김수빈, 강지수 | 알림나무 갱신에도 반영
 수정 | request 파라미터명 변경 messageIdList -> messageIds  | `PUT /api/messages/opening` | #34  |  김수빈
 수정 | TreeResponseDto에 열매타입 추가  | `GET /api/forest`  |  #48  | 강지수 | 영민님건의
 수정|  응답값 void -> (Long) id 성공시 변경된 treeId 반환 | `PUT /api/forest/{treeId}`   | #48   | 강지수 | 영민님건의
 수정|  알림나무 url `/api/notice`->`/api/notices`로 변경 |`GET /api/notices` `GET /api/notices/batch`  | #49   | 강지수 
 수정|  알림나무 조회 파라미터 userId ->  X (헤더 토큰에서 로그인유저 정보얻어 사용하도록 변경) |`GET /api/notices`   | #49   | 강지수 
