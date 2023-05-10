# Users

## GET /pillbox/users

사용자 정보를 가져오는 API

### Return

```json
{
    "_id": "user_id",
    "is_preg
}
```

## POST /pillbox/users

## PATCH /pillbox/users

# Validation 

DUR 정보를 기반으로 한 복용 적합성 테스트

기반 정보
* 병용 (의약품들의 조합)
* 나이 (소아, 청소년, 노년 같은 특정 나이대)
* 임신여부

## POST /pillbox/users/validation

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


