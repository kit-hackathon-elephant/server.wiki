# User API

## /users/signup

### success
```
{
  status: {
    code: "10",
    message: "Generate UUID",
    condition: "OK"
  },
  body: {
    uuid: "544a3c367e11233f1740b9a99c12d06e2f6c0007a7faf600b238d423f0952ad7"
  }
}
```

## /users/info/<UUID>

### success
```
{
  status: {
    code: "11",
    message: "Success find User info from uuid",
    condition: "OK"
  },
  body: {
    id: "7",
    uuid: "544a3c367e11233f1740b9a99c12d06e2f6c0007a7faf600b238d423f0952ad7",
    created: "2015-03-20 22:25:11",
    modified: "2015-03-20 22:25:11"
  }
}
```

### error 
```
{
  status: {
    code: "-11"
    message: "Error try agein"
    condition: "NG"
    meta: {
      url: "/users/info"
      method: "GET"
    }-
  }-
}
```