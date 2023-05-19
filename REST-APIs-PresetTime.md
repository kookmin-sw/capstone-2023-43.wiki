# PresetTime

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
