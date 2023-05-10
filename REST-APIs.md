# Users

## GET /pillbox/users

사용자 정보를 가져오는 API

### Return

```json
{"result" : "ok", "datas": user}
```

## POST /pillbox/users
### Request
User model을 받는다. 
### Response
#### 성공
```json
{"result" : "ok"}
```
#### 실패
```json
// status : 400
{"result": "already exists"}
```


## PATCH /pillbox/users
### Request
User 모델을 받는다.
### Response
#### 성공
```json
{"result" : "ok"}
```
#### 실패
```json
// status : 400
{"result": "not exist User"}
// status : 400
{"result": "not updated"}
```
# Validation 

DUR 정보를 기반으로 한 복용 적합성 테스트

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
{"result": "Unauthoriazation"}
{"result": "No User Data"}
// 매개변수 충돌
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
### Response
## PATCH /pillbox/users/pill_histories
### Request
### Response
## DELETE /pillbox/users/pill_histories
### Request
### Response

# Pills
## GET /pillbox/pills/{item_seq}
item_seq에 맞는 정보를 html 페이지로 보여줌
