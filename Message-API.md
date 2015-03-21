# Message API

## /messages/send/**UUID**
+ POST request approval only

### post sample data
```
{
  "to_user_id": "bac71caba2e71846e9f6f677cc60a1ee28e457edbbb6c7fe35bedfd82cd96085",   // message to User UUID
  "body":"hoge hoge hoge hoge hoge hoge hoge hoge"                                    // message body
}
```
↓Copy
```
{"to_user_id": "bac71caba2e71846e9f6f677cc60a1ee28e457edbbb6c7fe35bedfd82cd96085","body":"hoge hoge hoge hoge hoge hoge hoge hoge"}
```

### success 
+ sample : /messages/send/8fe443f8f5f9c24a7d0ad85f5341c7663b8058481da1ea5648a1d4f556e4ba41
```
{
  status: {
    code: "300"
    message: "Message sended."
    condition: "OK"
  }-
  body: "Success"
}
```

### error
```
{
  status: {
    code: "-300"
    message: "POST Request Only"
    condition: "NG"
    meta: {
      url: "/messages/send/8fe443f8f5f9c24a7d0ad85f5341c7663b8058481da1ea5648a1d4f556e4ba41"
      method: "PUT"
    }-
  }-
}
```

## /messages/fetch/**UUID**
+ GET request recomend

### success 
+ sample : /messages/fetch/8fe443f8f5f9c24a7d0ad85f5341c7663b8058481da1ea5648a1d4f556e4ba41
```
{
  status: {
    code: "310"
    message: "fetch Message from UUID"
    condition: "OK"
  }-
  body: {
    0: {
      Message: {
        id: "5"
        to_user_id: "bac71caba2e71846e9f6f677cc60a1ee28e457edbbb6c7fe35bedfd82cd96085"
        from_user_id: "8fe443f8f5f9c24a7d0ad85f5341c7663b8058481da1ea5648a1d4f556e4ba41"
        body: "hoge hoge hoge hoge hoge hoge hoge hoge"
        created: "2015-03-21 16:34:48"
        modified: "2015-03-21 16:34:48"
      }-
    }-
    1: {
      Message: {
        id: "4"
        to_user_id: "8fe443f8f5f9c24a7d0ad85f5341c7663b8058481da1ea5648a1d4f556e4ba41"
        from_user_id: "bac71caba2e71846e9f6f677cc60a1ee28e457edbbb6c7fe35bedfd82cd96085"
        body: "hoge hoge hoge hoge hoge hoge hoge hoge"
        created: "2015-03-21 15:01:52"
        modified: "2015-03-21 15:01:52"
      }-
    }-
    2: {
      Message: {
        id: "3"
        to_user_id: "8fe443f8f5f9c24a7d0ad85f5341c7663b8058481da1ea5648a1d4f556e4ba41"
        from_user_id: "bac71caba2e71846e9f6f677cc60a1ee28e457edbbb6c7fe35bedfd82cd96085"
        body: "hoge hoge hoge hoge"
        created: "2015-03-21 15:01:41"
        modified: "2015-03-21 15:01:41"
      }-
    }-
    3: {
      Message: {
        id: "2"
        to_user_id: null
        from_user_id: "8fe443f8f5f9c24a7d0ad85f5341c7663b8058481da1ea5648a1d4f556e4ba41"
        body: "hoge hoge hoge hoge"
        created: "2015-03-21 14:49:39"
        modified: "2015-03-21 14:49:39"
      }-
    }-
    4: {
      Message: {
        id: "1"
        to_user_id: null
        from_user_id: "8fe443f8f5f9c24a7d0ad85f5341c7663b8058481da1ea5648a1d4f556e4ba41"
        body: "hoge hoge hoge hoge"
        created: "2015-03-21 14:49:10"
        modified: "2015-03-21 14:49:10"
      }-
    }-
  }-
}
```

### error
```
{
  status: {
    code: "-310"
    message: "Not found User data"
    condition: "NG"
    meta: {
      url: "/messages/fetch/8fe443f8f5f9c24a7d0ad85f5341c7663b8058481da1ea5648a1d4f556e4ba4"
      method: "GET"
    }-
  }-
}
```
