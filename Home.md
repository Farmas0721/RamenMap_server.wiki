RamenMap_server

# API使用
* 店の位置情報
* 店の詳細
* ラーメンデータ

## 店の位置情報
### resouse url

<a href="http/farmas.com/store_spot.json">http/farmas.com/store_spot.json</a>

### request method

GET

### return paramerter

```json
{
    "store_name" : "二郎　札幌店",
    "store_namber" : "12323",
    "latitude" : "1474099498",
    "longitude" : "1234536545"
}
```

## 店の詳細
resource url <a href="http/farmas.com/store_spot.json">http/farmas.com/store_spot.json</a>

### request method

GET

### request paramerter

http/farmas.com/store_spot.json?p="store_namber"

### return paramerter

```json
{
    "store_name" : "二郎　札幌店",
    "store_namber" : "12323",
    "address" : "1474099498",
    "postal_code" : "1234536545"
    "phone_number" : "1234536545"
}
```

## 店の詳細
resource url <a href="http/farmas.com/store_spot.json">http/farmas.com/store_spot.json</a>

### request method

GET

### return paramerter

```json
{
    "ramen_name" : "全マシ",
    "soup" : "1474099498",
    "taste" : "1234536545",
    "thickness_noodles" : "1234536545",
    "image_url" : "1234536545"
}
```
