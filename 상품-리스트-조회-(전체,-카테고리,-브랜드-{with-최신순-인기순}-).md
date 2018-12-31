# 상품 리스트 조회 (전체, 카테고리, 브랜드 {with 최신순 인기순} )

| 메서드 | 경로                                           | 짧은 설명                    |
| ------ | ---------------------------------------------- | ---------------------------- |
| GET    | /products                                      | 상품 전체 조회               |
| GET    | /products/new/category/{category_idx}          | 카테고리 조회, 최신순        |
| GET    | /products/popular/category/{category_idx}      | 카테고리 조회, 인기순        |
| GET    | /products/new/brand/{brand_idx}                | 브랜드 상품 조회, 최신순     |
| GET    | /products/popular/brand/{brand_idx}            | 브랜드 상품 조회, 인기순     |
| GET    | /product/brand/{brand_idx}?category={category} | 브랜드, 카테고리 조회 (옷장) |



#### 요청 헤더

```
Content-Type: application/json
Authorization: token
```



#### 응답 바디



#### [응답 성공]

##### 상품 전체 조회 성공

```
{
    "status": 200,
    "message": "상품 전체 조회 성공",
    "data": [
        {
            "products": {
                "idx": 1,
                "name": "[5차 딜리버리][UNISEX] 헤비 울 오버핏 로브 롱코트 (Black)",
                "price": "249,000",
                "image_url": "https://image.musinsa.com/images/goods_img/20161103/440575/440575_2_500.jpg",
                "product_category": "Coat",
                "brand_idx": 1,
                "link": "",
                "measure": {
                    "L": {
                        "총장": "116",
                        "가슴단면": "60",
                        "소매길이": "87",
                        "어깨너비": "0"
                    },
                    "M": {
                        "총장": "113",
                        "가슴단면": "57.5",
                        "소매길이": "86",
                        "어깨너비": "0"
                    },
                    "S": {
                        "총장": "110",
                        "가슴단면": "55.5",
                        "소매길이": "83.5",
                        "어깨너비": "0"
                    }
                },
                "date": "2018-12-09T00:00:00.000+0000",
                "like_score": 1
            },
            "brand_Korean_name": "프레리",
            "brand_English_name": "PRAIRIE",
            "product_like": false
        },
        {
            "products": {
                "idx": 1,
                "name": "[10차 딜리버리][UNISEX] 프레리-도그 자수 글렌체크 울 오버 셔츠 (BR",
                "price": "79,000",
                "image_url": "https://image.musinsa.com/images/goods_img/20170928/645911/645911_1_500.jpg",
                "product_category": "Shirts",
                "brand_idx": 1,
                "link": "",
                "measure": {
                    "L": {
                        "총장": "91",
                        "가슴단면": "61",
                        "소매길이": "58",
                        "어깨너비": "59"
                    },
                    "M": {
                        "총장": "87",
                        "가슴단면": "58",
                        "소매길이": "56",
                        "어깨너비": "57"
                    },
                    "S": {
                        "총장": "85",
                        "가슴단면": "55",
                        "소매길이": "53.5",
                        "어깨너비": "54"
                    }
                },
                "date": "2018-11-27T00:00:00.000+0000",
                "like_score": 597
            },
            "brand_Korean_name": "프레리",
            "brand_English_name": "PRAIRIE",
            "product_like": false
        }]
}
```

##### 카테고리 상품 조회 신상순

```
{
    "status": 200,
    "message": "카테고리 상품 조회 신상순",
    "data": [
        { (위와 같은 양식) } 
    ]
}        
```

##### 카테고리 상품 조회 인기순

```
{
    "status": 200,
    "message": " 카테고리 상품 조회 인기순",
    "data": [
        { (위와 같은 양식) } 
    ]
}        
```

##### 브랜드 상품 조회 신상순

```
{
    "status": 200,
    "message": "브랜드 상품 조회 신상순",
    "data": [
        { (위와 같은 양식) } 
    ]
}        
```

##### 브랜드 상품 조회 인기순

```
{
    "status": 200,
    "message": "브랜드 상품 조회 인기순",
    "data": [
        { (위와 같은 양식) } 
    ]
}        
```



#### [응답 실패]

##### 모든 상품 리스트 조회 실패

```
{
    "status": 400,
    "message": "상품 리스트 조회 실패",
    "data": null
}
```



##### 잘못된 상품 리스트 조회 URL

```
{
    "status": 404,
    "message": "잘못된 상품 리스트 조회 URL",
    "data": null
}
```

> 404 에러 url 맞지 않음 (type 틀리거나, sort 틀림) or category 인덱스 벗어남 or



##### 인증 실패

```
{
    "status": 401,
    "message": "인증 실패",
    "data": null
}
```



##### 서버 내부 오류

```
{
    "status": 500,
    "message": "서버 내부 에러",
    "data": null
}
```



##### 데이터베이스 에러

```
{
    "status": 600,
    "message": "데이터베이스 에러",
    "data": null
}
```