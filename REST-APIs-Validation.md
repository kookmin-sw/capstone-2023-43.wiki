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
사용자와 조합이 안좋은 케이스
특정 나이대 : "certen age group"
임신부 : "pregnancy"
노인 : "elders"
```json
{"result" : "not ok", "mix_taboos" : [조합상 안좋은 의약품 코드들], "taboo_case": [사용자와 조합이 안좋은 케이스]}
{"result" : "user can not use pills, because [Taboo cases]"}
```
