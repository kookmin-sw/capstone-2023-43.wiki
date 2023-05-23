# Timestamp

## GET /pillbox/users/pill_histories/{pill_history_id}/timestamps

### Response
#### 성공
```json
{
    "result": "ok",
    "data": {
        "2023-05-22T00:00:00": [
            "6466104abc9e9204334966b6"
        ],
        "2023-05-23T00:00:00": [],
        "2023-05-24T00:00:00": [],
        "2023-05-25T00:00:00": [],
        "2023-05-26T00:00:00": [],
        "2023-05-27T00:00:00": [],
        "2023-05-28T00:00:00": [],
        "2023-05-29T00:00:00": [],
        "2023-05-30T00:00:00": []
    }
}
```
해당 복용기록에 일일 복용 기록을 반환합니다.
#### 실패
* 400
   * pill_history_id가 유효하지 않을 때 "invalid history id"
* 404
   * 데이터가 없을 때 "There is no data" 또는 "history not found"

## POST /pillbox/users/pill_histories/{pill_history_id}/timestamps
### Request
```json
{
 "date_key" : str,
 "preset_time_id" : str
}
```
### Response

#### 성공
```json
{"result" : "ok"}
```

#### 실패

* 404
    * timestamp에 맞는 날짜가 없는 경우 "not found path"
* 400 
    * 유효하지 않는 id를 받은 경우 "invalid history id"
