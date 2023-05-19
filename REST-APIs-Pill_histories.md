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

* 404
    * 해당 유저가 없을때 "user not found"
    * 복용기록들을 찾을 수 없을 때 "not found pill histories"
* 400
    * all_histories 와 only_ended_histories 가 모두 올때 "choose one parameter from all_histories and only_ended_histories"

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
* 400
    * 맞지 않는 id가 온경우 "pass invalid history id"
* 404
    * 해당 유저가 없을때 "user not found"
    * 복용기록들을 찾을 수 없을 때 "not found pill histories" or "there is no data with [history_id]"

## POST /pillbox/users/pill_histories
### Request
Pill_History
### Response
#### 성공
```json
{"result" : "ok", "data" : objectId}
```
#### 실패
* 400
    * 이름이 없는 경우 "Need history name"
    * 날짜가 없는 경우 "Need start_date and end_date"
    * 날짜가 유효하지 않는 경우 "start_date less then end_date"
    * 표준품목코드 리스트가 없는 경우 "Need pill list"
    * 등록된 복용시간이 존재하지 않는 경우 "preset_time_id not exist"
    * 표준품목코드(9글자)에 맞지 않는 경우 "Invalid item_seq {pill}"
* 409
    * 해당 기록 이름이 존재하는 경우 "pill history already exists"

## PATCH /pillbox/users/pill_histories
### Request
Pill_History
### Response
#### 성공
```json
{"result": "ok"}
```
#### 실패
POST /pillbox/users/pill_histories와 동일함
## DELETE /pillbox/users/pill_histories/{history_id}
### Parameter
* history_id
### Response
#### 성공
```json
{"result": "ok"}
```
#### 실패
* 400
    * history_id가 적절하지 않는 경우 "invalid history id"
* 404
    * 복용기록이 존재하지 않는 경우 "There is no data"

