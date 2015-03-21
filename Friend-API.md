# Friend API

## /friends/fetch/**UUID**
+ GET request require

### success
```
{
  status: {
    code: "600"
    message: "send frend list"
    condition: "OK"
  }-
  body: {
    0: {
      Profile: {
        id: "4"
        type_id: "1"
        nickname: "vvr2veqv"
        sex_id: "1"
        birthday: "2015-03-20"
        free_writing: null
        user_id: "2"
        color: ""
        twitter: null
        facebook: null
        crated: "0000-00-00 00:00:00"
        modified: "2015-03-22 02:35:10"
        age: 0
      }-
      User: {
        id: "2"
        uuid: "bac71caba2e71846e9f6f677cc60a1ee28e457edbbb6c7fe35bedfd82cd96085"
        created: "2015-03-21 13:25:53"
        modified: "2015-03-21 13:25:53"
      }-
      Sex: {
        id: "1"
        name: "男性"
        created: "2015-03-21 11:36:33"
        modified: "2015-03-21 11:36:33"
      }-
      Type: {
        id: "1"
        name: "シティーサイクル"
        created: "2015-03-21 11:36:33"
        modified: "2015-03-21 11:36:33"
      }-
    }-
    1: {
      Profile: {
        id: "3"
        type_id: "1"
        nickname: "vvr2veqv"
        sex_id: "1"
        birthday: "2015-03-20"
        free_writing: null
        user_id: "3"
        color: ""
        twitter: null
        facebook: null
        crated: "0000-00-00 00:00:00"
        modified: "2015-03-22 02:35:03"
        age: 0
      }-
      User: {
        id: "3"
        uuid: "ac033e0ec07ff70e6794371bbbeeb7b314ff4e5371a8b515623511317ee230a4"
        created: "2015-03-21 13:41:09"
        modified: "2015-03-21 13:41:09"
      }-
      Sex: {
        id: "1"
        name: "男性"
        created: "2015-03-21 11:36:33"
        modified: "2015-03-21 11:36:33"
      }-
      Type: {
        id: "1"
        name: "シティーサイクル"
        created: "2015-03-21 11:36:33"
        modified: "2015-03-21 11:36:33"
      }-
    }-
  }-
}
```