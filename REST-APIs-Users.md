# Users

## GET /pillbox/users

사용자 정보를 가져오는 API

### Reseponse
#### 성공
```json
{"result" : "ok", "datas": user}
```
#### 실패
* 404
  * "user not found"
* 500
  * "internal error key error"
  * "interanl error"

## POST /pillbox/users
### Request
User model을 받는다. 
### Response
#### 성공
status code : 201
```json
{"result" : "ok"}
```
#### 실패
* 400
   * 남자인데 임신한상태라고 할때 "human male cannot get pregnant"
   * 성별 선택이 이상할때 "choose gender male or female"
   * 현재보다 미래에 태어났다고 할때 "birth day error"
   * 혈압을 고, 저, 정상 중에 안고를때 "choose blood_pressure state [high(1), normal(0), low(-1)]"
   * 사용자 이름이 공백인 경우 "user name is blank"

## PATCH /pillbox/users
### Request
User 모델을 받는다.
### Response
#### 성공
```json
{"result" : "ok"}
```
#### 실패
POST /pillbox/users 참조
남자인데 임신 여부를 따지는 코드는 이곳에서도 반복되며, 실제 DB데이터를 가져와 비교한다.
