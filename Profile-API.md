# Profile API

## /profiles/register/**UUID**
+ GET POST Request approval
+ UUID require

### post data sample
```
{
  "type_id":"1",            // integer 
  "nickname":"vvr2veqv",    // alphaNumeric
  "sex_id": "1",            // integer
  "birthday":"2015-03-20"   // date (format : Ymd or Y-m-d)
}
```
copy ↓
```
{"type_id":"1","nickname":"vvr2veqv","sex_id": "1","birthday":"2015-03-20"}
```

### success (GET)
```
{
  status: {
    code: "200"
    message: "Return sex_list and type_list"
    condition: "OK"
  }-
  body: {
    sex: {
      1: "男性"
      2: "女性"
      3: "その他"
    }-
    type: {
      1: "シティーサイクル"
      2: "通学自転車"
      3: "電動自転車"
      4: "折りたたみ自転車"
      5: "クロスバイク"
      6: "ピストバイク"
      7: "ロードバイク"
      8: "マウンテンバイク"
      9: "BMX"
    }-
  }-
}
```

### success (POST)
```
{
  status: {
    code: "201"
    message: "Save Profile data"
    condition: "OK"
  }-
  body: {
    Profile: {
      type_id: "2"
      nickname: "vvr2veqv"
      sex_id: "1"
      birthday: "2015-03-20"
      user_id: "1"
    }-
  }-
}
```

### error
```
{
  status: {
    code: "-200"
    message: "Not found User data"
    condition: "NG"
    meta: {
      url: "/profiles/register/9a0ef700a5cedf34b26f3bec0b6a8b43697df1d8eb4332a51cc32cfc6a3a2c8d"
      method: "POST"
      postData: "{"type_id":"2","nickname":"vvr2veqv","sex_id": "1","birthday":"2015-03-20"}"
    }-
  }-
}
```

## /profiles/detail/**UUID**

### success
```
{
  status: {
    code: "210"
    message: "Return Profile data"
    condition: "OK"
  }-
  body: {
    Profile: {
      id: "1"
      type_id: "2"
      nickname: "vvr2veqv"
      sex_id: "1"
      birthday: "2015-03-20"
      free_writing: null
      user_id: "1"
      image_flag: false
    }-
    User: {
      id: "1"
      uuid: "68f7f7efd5eaf2f880cf2428434c2698b09a149535233a35a7aee7f747e5d2bb"
      created: "2015-03-21 11:49:57"
      modified: "2015-03-21 11:49:57"
      }-
    Sex: {
      id: "1"
      name: "男性"
      created: "2015-03-21 11:36:33"
      modified: "2015-03-21 11:36:33"
    }-
    Type: {
      id: "2"
      name: "通学自転車"
      created: "2015-03-21 11:36:33"
      modified: "2015-03-21 11:36:33"
    }-
  }-
}
```

### error
```
{
  status: {
    code: "-210"
    message: "Not found User data"
    condition: "NG"
    meta: {
      url: "/profiles/detail/68f7f7efd5eaf2f880cf2428434c2698b09a149535233a35a7aee7f747e5d2b"
      method: "POST"
      postData: "{"type_id":"2","nickname":"vvr2veqv","sex_id": "1","birthday":"2015-03-20"}"
    }-
  }-
}
```

## /profile/edit/**UUID**

### success
```
{
  status: {
    code: "221"
    message: "Save Profile data"
    condition: "OK"
  }-
  body: {
    Profile: {
      type_id: "2"
      nickname: "vvr2veqv"
      sex_id: "1"
      birthday: "2015-03-20"
      id: "1"
      user_id: "1"
    }-
  }-
}
```

### error
```
{
  status: {
    code: "-221"
    message: "Validate Error"
    condition: "NG"
    validation: {
      Profile: {
        type_id: "numeric only"
      }-
    }-
  }-
}
```