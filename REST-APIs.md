# Users
[상세](https://github.com/kookmin-sw/capstone-2023-43/wiki/REST-APIs-Users)
# PresetTimes
[상세](https://github.com/kookmin-sw/capstone-2023-43/wiki/REST-APIs-PresetTime)
# Pill_histories
[상세](https://github.com/kookmin-sw/capstone-2023-43/wiki/REST-APIs-Pill_histories)
## timestamps
[상세](https://github.com/kookmin-sw/capstone-2023-43/wiki/REST-APIs-Timestamp)
# Validation
[상세](https://github.com/kookmin-sw/capstone-2023-43/wiki/REST-APIs-Validation)

# Utils
## GET /pillbox/pills/{item_seq}
item_seq에 맞는 정보를 html 페이지로 보여줌
## GET /pillbox/users/pills
사용자가 현재 복용하고 있는 의약품의 표준품목코드를 array로 념겨줌
### Response
```json
{"result":"ok", "data": [표준품목코드]}
```