Welcome to the 20th-Web-Team-1-BE wiki!


# 배포 로그

## 3차 [3차스프린트](https://github.com/YAPP-Github/20th-Web-Team-1-BE/milestone/3)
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

## 4차 [4차스프린트](https://github.com/YAPP-Github/20th-Web-Team-1-BE/milestone/4)
### 기간 
2022.07.05 (화) ~ 2022.07.09 (토)

### 작업 내용

구분 | 변경 내용 | 관련 API | PR | 담당 | 기타
-- | -- | -- | -- | -- | -- 
수정 | - 로그인 관련 API HttpMethod GET->POST로 변경 |`GET->POST /api/signin`, `GET->POST /api/refresh-token`|  #57  | 강지수 | 
추가| - 로그아웃 API 구현 |`POST /api/logout`|  #57  | 강지수 | 로그아웃시 헤더에 httpOnly로 들어있는 refreshToken 쿠키 삭제됨
 추가| - 메세지 읽음 처리 |`PUT /api/messages/alreadyRead`|  #49  | 김수빈 | 
 추가| - 유저 정보 조회 |`GET /api/users/info`|  #53  | 김수빈 | 
 추가| - 유저 닉네임 변경 |`PUT /api/users/nickname`|  #53  | 김수빈 | 
 추가| - 메세지 상세 조회 |`GET /api/messages/{messageId}`|  #56  | 김수빈 | 
 추가| - 폴더(나무) 삭제 |`DELETE /api/forest/{treeId}`|  #61 | 강지수 | 기본폴더는 삭제 불가 
 
