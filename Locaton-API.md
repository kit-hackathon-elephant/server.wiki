# Location API

## /locations/recode/**UUID**
+ POST request only

### POST sample
```
{
  "longitude" : "136.6284589",
  "latitude" : "36.52887"
}
```
copy
```
{"longitude" : "136.6284589", "latitude" : "36.52887"}
```

### success
```
{
  status: {
    code: "400"
    message: "Save location data"
    condition: "OK"
  }-
  body: "Success"
}
```