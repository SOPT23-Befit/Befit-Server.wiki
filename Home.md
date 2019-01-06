Welcome to the Befit-Server wiki!

## 13.209.168.93:8080
## befitapi.tk:8080

완료 사항
```
auth - 로그인
user - 회원 조회 / 회원 가입 / 특정 회원 브랜드 수정 / 특정 회원 통합 로그인 폼 정보 수정 / 회원 탈퇴 / 패스워드 찾기를 위한 회원 조회 / 회원 정보 수정
likes - 좋아요 한 브랜드 리스트 조회 / 브랜드 좋아요 / 브랜드 좋아요 취소
brands - 모든 브랜드 리스트 조회 (이니셜로 조회) / 특정 브랜드 정보 조회 / 브랜드 랭킹 내림차순 리스트 조회
search - 브랜드 검색
products - 상품 전체 조회 / 카테고리 상품 조회(인기순,신상순) / 브랜드 상품 조회(인기순, 신상순)
```

| 브랜드 명    | 브랜드 idx |
| ------------ | ---------- |
| MINAV        |            |
| LAFUDGESTORE |            |
|              |            |
|              |            |
|              |            |
|              |            |
|              |            |
|              |            |
|              |            |
|              |            |
|              |            |
|              |            |
|              |            |
|              |            |
|              |            |
|              |            |
|              |            |
|              |            |
|              |            |

##### 여성 메인 브랜드
| 브랜드 명       | 브랜드 idx |
| --------------- | ---------- |
| MINAV           | 2          |
| LAFUDGESTORE    | 3          |
| MORE OR LESS    | 32         |
| OiOi            | 37         |
| ANDERSSON BELL  | 9          |
| ROMANTIC CROWN  | 12         |
| CRITIC          | 14         |
| THISISNEVERTHAT | 17         |

##### 남성 메인 브랜드 
| IST KUNST       | 18         |
| INSILENCE       | 22         |
| COVERNAT        | 7          |
| LIBERTENG       | 10         |
| ANDERSSON BELL  | 9          |
| ROMANTIC CROWN  | 12         |
| CRITIC          | 14         |
| THISISNEVERTHAT | 17         |


API 명세서

- auth 

  - [로그인](https://github.com/SOPT23-Befit/Befit-Server/wiki/%EB%A1%9C%EA%B7%B8%EC%9D%B8) 

    ```
    [POST] /login
    ```

- user

  - [회원 조회](https://github.com/SOPT23-Befit/Befit-Server/wiki/%ED%9A%8C%EC%9B%90-%EC%A1%B0%ED%9A%8C)

    ```
    [GET] /user  (+token)
    ```

  - [패스워드 찾기를 위한 회원 조회](https://github.com/SOPT23-Befit/Befit-Server/wiki/%ED%8C%A8%EC%8A%A4%EC%9B%8C%EB%93%9C-%EC%B0%BE%EA%B8%B0%EB%A5%BC-%EC%9C%84%ED%95%9C-%ED%9A%8C%EC%9B%90-%EC%A1%B0%ED%9A%8C)

    ```
    [POST] /user/passwordFind  (+request_body)
    ```

  - [회원 가입](https://github.com/SOPT23-Befit/Befit-Server/wiki/%ED%9A%8C%EC%9B%90-%EA%B0%80%EC%9E%85)

    ```
    [POST] /user (+request_body)
    ```

  - [회원 정보 수정 (password 변경)](https://github.com/SOPT23-Befit/Befit-Server/wiki/%ED%9A%8C%EC%9B%90-%EC%A0%95%EB%B3%B4-%EC%88%98%EC%A0%95(password-%EC%9E%AC%EC%84%A4%EC%A0%95))

    ```
    [PUT] /user (+token) <!--password 변경 api-->
    ```

  - [특정 회원 브랜드 수정](https://github.com/SOPT23-Befit/Befit-Server/wiki/%ED%8A%B9%EC%A0%95-%ED%9A%8C%EC%9B%90-%EB%B8%8C%EB%9E%9C%EB%93%9C-%EC%88%98%EC%A0%95)

    ```
    [PUT] /user/brand (+token +request_body)
    ```

  - [특정 회원 통합 로그인 폼 정보 수정](https://github.com/SOPT23-Befit/Befit-Server/wiki/%ED%8A%B9%EC%A0%95-%ED%9A%8C%EC%9B%90-%ED%86%B5%ED%95%A9-%EB%A1%9C%EA%B7%B8%EC%9D%B8-%ED%8F%BC-%EC%A0%95%EB%B3%B4-%EC%88%98%EC%A0%95)

    ```
    [PUT] /user/conbineForm (+token +request_body)
    ```

  - [회원 탈퇴](https://github.com/SOPT23-Befit/Befit-Server/wiki/%ED%9A%8C%EC%9B%90-%ED%83%88%ED%87%B4)

    ```
    [DELETE] /user (+token)
    ```



- likes

  - [좋아요 한 상품 리스트 조회](https://github.com/SOPT23-Befit/Befit-Server/wiki/%EC%A2%8B%EC%95%84%EC%9A%94-%ED%95%9C-%EC%83%81%ED%92%88-%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EC%A1%B0%ED%9A%8C) 

    ```
    [GET] /likes/products (+token)
    ```

  - [상품 좋아요](https://github.com/SOPT23-Befit/Befit-Server/wiki/%EC%83%81%ED%92%88-%EC%A2%8B%EC%95%84%EC%9A%94)

    ```
    [POST] /likes/products/{product_idx} (+token)
    ```

  - [상품 좋아요 취소](https://github.com/SOPT23-Befit/Befit-Server/wiki/%EC%83%81%ED%92%88-%EC%A2%8B%EC%95%84%EC%9A%94-%EC%B7%A8%EC%86%8C) 

    ```
    [DELETE] /likes/products/{product_idx} (+token)
    ```

  - [좋아요 한 브랜드 리스트 조회](https://github.com/SOPT23-Befit/Befit-Server/wiki/%EC%A2%8B%EC%95%84%EC%9A%94-%ED%95%9C-%EB%B8%8C%EB%9E%9C%EB%93%9C-%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EC%A1%B0%ED%9A%8C)

    ```
    [GET] /likes/brands (+token)
    ```

  - [브랜드 좋아요](https://github.com/SOPT23-Befit/Befit-Server/wiki/%EB%B8%8C%EB%9E%9C%EB%93%9C-%EC%A2%8B%EC%95%84%EC%9A%94) 

    ```
    [POST] /likes/brands/{brand_idx} (+token)
    ```

  - [브랜드 좋아요 취소](https://github.com/SOPT23-Befit/Befit-Server/wiki/%EB%B8%8C%EB%9E%9C%EB%93%9C-%EC%A2%8B%EC%95%84%EC%9A%94-%EC%B7%A8%EC%86%8C) 

    ```
    [DELETE] /likes/brands/{brand_idx} (+token)
    ```



- brands

  - [이니셜로 브랜드 리스트 조회](https://github.com/SOPT23-Befit/Befit-Server/wiki/%EC%9D%B4%EB%8B%88%EC%85%9C%EB%A1%9C-%EB%B8%8C%EB%9E%9C%EB%93%9C-%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EC%A1%B0%ED%9A%8C)

    ```
    [GET] /brands?initial={initial} (+token)
    ```

  - [특정 브랜드 정보 조회](https://github.com/SOPT23-Befit/Befit-Server/wiki/%ED%8A%B9%EC%A0%95-%EB%B8%8C%EB%9E%9C%EB%93%9C-%EC%A0%95%EB%B3%B4-%EC%A1%B0%ED%9A%8C)

    ```
    [GET] /brands/{brand_idx} (+token)
    ```

  - [브랜드 랭킹 내림차순 리스트 조회 - 10개](https://github.com/SOPT23-Befit/Befit-Server/wiki/%EB%B8%8C%EB%9E%9C%EB%93%9C-%EB%9E%AD%ED%82%B9-%EB%82%B4%EB%A6%BC%EC%B0%A8%EC%88%9C-%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EC%A1%B0%ED%9A%8C)

    ```
    [GET] /brands/preference (+token)
    ```

  - [랜덤 3개 브랜드 별 인기 상품 리스트 조회](https://github.com/SOPT23-Befit/Befit-Server/wiki/%EB%9E%9C%EB%8D%A4-3%EA%B0%9C-%EB%B8%8C%EB%9E%9C%EB%93%9C-%EB%B3%84-%EC%9D%B8%EA%B8%B0-%EC%83%81%ED%92%88-%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EC%A1%B0%ED%9A%8C)

    ```
    [GET] /brands/useStyleRec (+token)
    ```

- products

  - [상품 리스트 조회 (전체, 카테고리, 브랜드 {with 최신순 인기순} )](https://github.com/SOPT23-Befit/Befit-Server/wiki/%EC%83%81%ED%92%88-%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EC%A1%B0%ED%9A%8C-(%EC%A0%84%EC%B2%B4,-%EC%B9%B4%ED%85%8C%EA%B3%A0%EB%A6%AC,-%EB%B8%8C%EB%9E%9C%EB%93%9C-%7Bwith-%EC%B5%9C%EC%8B%A0%EC%88%9C-%EC%9D%B8%EA%B8%B0%EC%88%9C%7D-))

    ```
    [GET] /products (+token)
    [GET] /products/new/category/{category_idx} (+token)
    [GET] /products/popular/category/{category_idx} (+token)
    [GET] /products/new/brand/{brand_idx} (+token)
    [GET] /products/popular/brand/{brand_idx} (+token)    
    ```


  - [특정 상품 정보 조회](https://github.com/SOPT23-Befit/Befit-Server/wiki/%ED%8A%B9%EC%A0%95-%EC%83%81%ED%92%88-%EC%A0%95%EB%B3%B4-%EC%A1%B0%ED%9A%8C)

    ```
    [GET] /products/{product_idx} (+token)
    ```
    
  - [특정 유저를 위한 상품 추천 리스트 조회](https://github.com/SOPT23-Befit/Befit-Server/wiki/%ED%8A%B9%EC%A0%95-%EC%9C%A0%EC%A0%80%EB%A5%BC-%EC%9C%84%ED%95%9C-%EC%83%81%ED%92%88-%EC%B6%94%EC%B2%9C-%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EC%A1%B0%ED%9A%8C)

    ```
    [GET] /products/forUserRec (+token)
    ```



- closet
  - [옷장 아이템 등록을 위한 상품 검색](https://github.com/SOPT23-Befit/Befit-Server/wiki/%EC%98%B7%EC%9E%A5-%EC%95%84%EC%9D%B4%ED%85%9C-%EB%93%B1%EB%A1%9D%EC%9D%84-%EC%9C%84%ED%95%9C-%EC%83%81%ED%92%88-%EA%B2%80%EC%83%89)
    
    ```
    [GET] /closet/brands/{brand_idx}/category/{category_idx} (+token)
    ```

  - [나의 옷장 아이템 등록](https://github.com/SOPT23-Befit/Befit-Server/wiki/%EB%82%98%EC%9D%98-%EC%98%B7%EC%9E%A5-%EC%95%84%EC%9D%B4%ED%85%9C-%EB%93%B1%EB%A1%9D)

    ```
    [POST] /closet (+token +request_body)
    ```

  - [나의 옷장 아이템 삭제](https://github.com/SOPT23-Befit/Befit-Server/wiki/%EB%82%98%EC%9D%98-%EC%98%B7%EC%9E%A5-%EC%95%84%EC%9D%B4%ED%85%9C-%EC%82%AD%EC%A0%9C)

    ```
    [DELETE] /closet/{closet_idx} (+token)
    ```

  - [나의 옷장 리스트 조회 (카테고리별)](https://github.com/SOPT23-Befit/Befit-Server/wiki/%EB%82%98%EC%9D%98-%EC%98%B7%EC%9E%A5-%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EC%A1%B0%ED%9A%8C---%EC%B9%B4%ED%85%8C%EA%B3%A0%EB%A6%AC%EB%B3%84)

    ```
    [GET] /closet (+token)
    ```

  - [나의 옷장 특정 아이템 조회](https://github.com/SOPT23-Befit/Befit-Server/wiki/%EB%82%98%EC%9D%98-%EC%98%B7%EC%9E%A5-%ED%8A%B9%EC%A0%95-%EC%95%84%EC%9D%B4%ED%85%9C-%EC%A1%B0%ED%9A%8C) 

    ```
    [GET] /closet/{closet_idx} (+token)
    ```

  - [나의 옷장 아이템과 나의 선택 상품 사이즈 비교 조회](https://github.com/SOPT23-Befit/Befit-Server/wiki/%EB%82%98%EC%9D%98-%EC%98%B7%EC%9E%A5-%EC%95%84%EC%9D%B4%ED%85%9C%EA%B3%BC-%EB%82%98%EC%9D%98-%EC%84%A0%ED%83%9D-%EC%83%81%ED%92%88-%EC%82%AC%EC%9D%B4%EC%A6%88-%EB%B9%84%EA%B5%90-%EC%A1%B0%ED%9A%8C)

    ```
    [GET] /closet/{closet_idx}/compare/{product_idx} (+token)
    ```

- search

  - [브랜드 검색](https://github.com/SOPT23-Befit/Befit-Server/wiki/%EB%B8%8C%EB%9E%9C%EB%93%9C-%EA%B2%80%EC%83%89)

    ```
    [GET] /search/brands?name={name} (+token)
    ```

  - [상품 검색](https://github.com/SOPT23-Befit/Befit-Server/wiki/%EC%83%81%ED%92%88-%EA%B2%80%EC%83%89)

    ```
    [GET] /search/products?name={name} (+token)
    ```

