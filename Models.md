## Users
### Mongo
```json
{
   "_id":"c37a4dc2-f34c-496f-b71b-f938bc74d80b",
   "blood_pressure":1,
   "is_pregnancy":false,
   "is_diabetes":false,
   "pill_histories":[
      
   ]
}
```

### Response
```json
{
   "blood_pressure":1,
   "is_pregnancy":false,
   "is_diabetes":false,
}

```


## Pill_histories
### Mongo
```json
{
   "_id":"644fee3fa7647322af922a9a",
   "start_date":"2023-05-19T00:00:00.000+0000",
   "end_date":"2023-05-20T00:00:00.000+0000",
   "name":"helloworld",
   "pills":[
      199700810,
      202005623
   ]
}

```


### Response
```json
{
   "_id":"644fee3fa7647322af922a9a",
   "start_date":"2023-05-19T00:00:00.000+0000",
   "end_date":"2023-05-20T00:00:00.000+0000",
   "name":"helloworld",
   "pills":[
      199700810,
      202005623
   ]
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
