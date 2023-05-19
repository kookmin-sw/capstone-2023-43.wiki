## Users
### Mongo
```json
{
   "_id": UUID,
   "name" : NAME,
   "gender" : "F" or "M",
   "blood_pressure": (-1, 0, 1 중 일택),
   "is_pregnancy":false,
   "is_diabetes":false,
   "birthday" : ISODate,
   "pill_histories":[
   ],
   "preset_times": [
   ]
}
```

### Models
#### GET
```json
{
   "_id":"UUID",
   "name" : "NAME",
   "gender" : "F",
   "blood_pressure":1,
   "is_pregnancy":false,
   "is_diabetes":false,
   "birthday" : ISODate(""),
   "pill_histories":[
   ],
   "preset_times": [
   ]
}

```

#### POST
```json
{
   "name" : "NAME",
   "gender" : "F",
   "blood_pressure":1,
   "is_pregnancy":false,
   "is_diabetes":false,
   "birthday" : ISODate("")
}
```
#### PATCH
부분 변경이라 모든 키가 옵션널함
```json
{
   "name" : "NAME",
   "gender" : "F",
   "blood_pressure":1,
   "is_pregnancy":false,
   "is_diabetes":false,
   "birthday" : ISODate("")
}
```

## Pill_histories
### Mongo
```json
{
   "_id":ObjectId,
   "start_date":date,
   "end_date":date,
   "name":"Name",
   "pills":[
       item_seqs
   ],
   "preset_times": [
      preset_time_ids
   ]
}

```


### Models
#### GET
```json
{
   "_id":ObjectId,
   "start_date":date,
   "end_date":date,
   "name":"Name",
   "pills":[
       item_seqs
   ],
   "preset_times": [
      preset_time_ids
   ]
}
```
#### POST
```json
{
   "_id":ObjectId,
   "start_date":date,
   "end_date":date,
   "name":"Name",
   "pills":[
       item_seqs
   ],
   "preset_times": [
      preset_time_ids
   ]
}
```

#### PATCH
```json
{
   "_id":ObjectId,
   "start_date":date,
   "end_date":date,
   "name":"Name",
   "pills":[
       item_seqs
   ],
   "preset_times": [
      preset_time_ids
   ]
}
```

## PresetTime
Time은 ISO 기준에 맞는 형태의 문자열이다.
"HH:MM:SS"
### Mongo
```json
{
    "_id" : ObjectId,
    "name" : Name,
    "time" : Time
}
```
### Models
#### GET
```json
{
    "_id" : ObjectId,
    "name" : Name,
    "time" : Time
}
```
#### POST
```json
{
    "name" : Name,
    "time" : Time
}
```
#### PATCH

```json
{
    "name" : Name,
    "time" : Time
}
```
## Validation
### Resquest
```json
{
   "start_date":"2023-05-19T00:00:00.000+0000",
   "end_date":"2023-05-20T00:00:00.000+0000",
   "pills":[
      199700810,
      202005623
   ]
}
```
