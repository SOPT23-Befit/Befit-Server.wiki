# 상품 랭킹 순 조회

| 메소드 | 경로           | 짧은 설명         |
| ------ | -------------- | ----------------- |
| GET    | /count/product | 상품 랭킹 순 조회 |

#### 요청 헤더

```
Content-Type: application/json
Application: token

```

#### 응답 바디

##### 상품 랭킹 순 조회 성공

```
{
    "status": 200,
    "message": "score 기준 내림차순 정렬 상품 랭킹 리스트 조회 성공",
    "data": [
        {
            "p_id" : 1,
			"u_id" : 3,
			"b_id" : 1,
			"b_name" : "유니클로",
			"p_name" : "후리스",
			"p_price" : "30,000원",
			"p_logo" : "https://productsURL",
			"p_link" :"https://store-kr.uniqlo.com/display/showDisplayCache.lecs?goodsNo=NQ31116569&displayNo=NQ1A02A08A45&stonType=P&storeNo=83&siteNo=50706",
			"p_style1" : "BASIC",
			"p_style2" : "CASUAL"
        },
        {
            "p_id" : 1,
			"u_id" : 3,
			"b_id" : 1,
			"b_name" : "유니클로",
			"p_name" : "후리스",
			"p_price" : "30,000원",
			"p_logo" : "https://productsURL",
			"p_link" :"https://store-kr.uniqlo.com/display/showDisplayCache.lecs?goodsNo=NQ31116569&displayNo=NQ1A02A08A45&stonType=P&storeNo=83&siteNo=50706",
			"p_style1" : "BASIC",
			"p_style2" : "CASUAL"
        }
    ]
}

```

##### 상품 랭킹 순 조회 실패

```
{
    "status": 400,
    "message": "상품 조회 실패",
    "data": null
}

```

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