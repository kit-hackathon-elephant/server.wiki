# TEST API Wiki

## /tests/get
+ GET request Only

### success
```
{
  status: {
    code: "1",
    message: "Success",
    condition: "OK"
  },
  body: "Responce Object here!!"
}
```

### error
```
{
  status: {
    code: "-1"
    message: "This method accept GET request only."
    condition: "NG"
    meta: {
      url: "/tests/get"
      method: "POST"
      postData: ""
    }-
  }-
}
```

## /tests/post
+ POST request only

### sample post data
```
{"id":"test","body":"test"}
```
### success
```
{
  status: {
    code: "3"
    message: "The post data has been acquisition."
    condition: "OK"
  }-
  body: {
    PostData: {
      id: "test"
      body: "test"
    }-
  }-
}
```
### error
```
{
 status: {
    code: "-3"
    message: "The post data not found."
    condition: "NG"
    meta: {
      url: "/tests/post"
      method: "POST"
      postData: ""
    }-
  }-
}
```
```
{
  status: {
    code: "-2",
    message: "This method accept POST request only.",
    condition: "NG",
    meta: {
      url: "/tests/post",
      method: "GET"
    }
  }
}
```

## /tests/param/elephant/hackathon

### success
```
{
  status: {
    code: "4",
    message: "The parameters has been acquisition",
    condition: "OK"
  },
  body: {
    Param: {
      param0: "elephant",
      param1: "hackathon"
    }
  }
}
```

### error
```
{
  status: {
    code: "4",
    message: "The parameters has been acquisition",
    condition: "OK"
  },
  body: {
    Param: {
      param0: null,
      param1: null
    }
  }
}
```