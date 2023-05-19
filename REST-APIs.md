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

# Preset_times

## GET /pillbox/users/preset_times
유저의 모든 미리지정된 복용시간을 가져온다.
### Response
#### 성공
```json
{"result": "ok", "data": [preset_time]}
```
#### 실패
* 404 
   * 등록된 복용시간이 없는 경우
## GET /pillbox/users/preset_times/{:preset_time_id}

### Response
#### 성공
```json
{"result": "ok", "data": preset_time}
```
#### 실패
* 404 
   * 해당 복용시간이 없는 경우

## POST /pillbox/users/preset_times/
### Request Body
모델 참조
### Response
#### 성공
```json
{"result": "ok", "data": preset_time_id}
```
#### 실패
* 400
   * 같은 이름으로 존재할때 "already exist name"
   * 시간이 형식에 맞지 않을 때 "need right time format(ISO)"

## PATCH /pillbox/users/preset_times/{preset_time_id}
POST /pillbox/users/preset_times와 동일하나 Id가 이상하면 400 "invalid preset time id"가 응답으로 온다.

## DELETE /pillbox/users/preset_times/{preset_times_id}
### Response
#### 성공
```json
{"result":"ok"}
```
#### 실패
* 400
    * id가 이상할 경우 "invalid preset time id"
* 404
    * 해당 복용시간이 없는경우 "There is no data"

# Validation 

DUR 정보를 기반으로 한 복용 적합성 테스트

받은 Item_seq 배열과 이미 복용하고 있는 의약품 item_seq들과 적합성을 테스트한다.

받은 item_seq 배열에서 마지막 것은 적합성 테스트를 하지 않는 의약품의 품목코드이고,
 
나머지는 이전 요청들에서 검증된 의약품 코드이다.

[{이미 이전 요청들에서 테스트를 거친 의약품} | {이번에 추가하는 의약품의 품목코드} ]

검증할 수록 배열들이 길어진다.

병용 테스트 시 
[이미 DB에 등록된 품목코드] + [이미 이전 요청들에서 테스트를 거친 의약품], {이번에 추가하는 의약품의 품목코드} 

이렇게 테스트한다.

사용자의 조합 테스트는 {이번에 추가하는 의약품의 품목코드} 이다.

기반 정보
* 병용 (의약품들의 조합)
* 나이 (소아, 청소년, 노년 같은 특정 나이대)
* 임신여부

## POST /pillbox/users/validation
### Request
Validation model
### Response
#### 적합
```json
{"result" : "ok"}
```
#### 부적합
status code : 200
```json
{"result" : "can not mix with [pills]"}
{"result" : "user can not use pills, because [Taboo cases]"}
```

# Pill_histories

의약품 복용 기록을 관리함

## GET /pillbox/user/pill_histories

### Parameters
* ended_histories
    * boolean, default = false
    * 모든 복용기록도 가져옴
* only_ended_histories
    * boolean, default = false
    * 복용기간이 끝난 데이터를 가져옴 (서버시간 기준)
* name
    * str, default = ""
    * 복용기록과 같은 이름을 가진 복용기록을 가져옴

### Response

#### 성공

```json
{
  "result": "ok",
  "datas": [pill_histories]
}
```

#### 실패

```json
// status code 401
{"result": "Unauthoriazation"}
// status code 404
{"result": "No User Data"}
// 매개변수 충돌 status code 400
{"result": "choose one parameter from all_histories and only_ended_histories"}
```

## GET /pillbox/users/pill_histories/{pill_histories_id}

하나의 pill_history를 가져온다.

### Parameters
* pill_histories_id
    * str, default = None

### Response
#### 성공 
해당된 pill_history를 가져온다.
```json
{"result": "ok", "datas" : pill_history}
```
#### 실패
```json
{"result": "there is no data with" history_id}
```

## POST /pillbox/users/pill_histories
### Request
Pill_History
### Response
#### 성공
```json
{"result" : "ok", "data" : objectId}
```
#### 실패
```json
{"result": "Need history name"}
{"result": "Need start_date and end_date"}
{"result": "start_date less then end_date"}
{"result": "Need pill list"}
{"result": "pill history already exists"}
```
## PATCH /pillbox/users/pill_histories
### Request
Pill_History
### Response
#### 성공
```json
{"result": "ok"}
```
#### 실패
```json
{"result": "start_date must be less then end_date"}
{"result": "end_date must be greater than start_date"}
{"result": "Need pill list"}
{"result": "history name already exist"}
```
## DELETE /pillbox/users/pill_histories/{history_id}
### Parameter
* history_id
### Response
#### 성공
```json
{"result": "ok"}
```
#### 실패
```json
{"result": "There is no data"}
```


# Pills
## GET /pillbox/pills/{item_seq}
item_seq에 맞는 정보를 html 페이지로 보여줌
