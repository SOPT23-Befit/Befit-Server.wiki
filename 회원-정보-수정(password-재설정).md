
# 회원 정보 수정 (password 재설정)

| 메소드 | 경로  | 짧은 설명      |
| ------ | ----- | -------------- |
| PUT    | /user | 회원 정보 수정 (password 재설정) |

#### 요청 헤더

```
Content-Type: application/json
```

#### 요청 바디

```
{
	"userIdx" : 14,
	"password" : "12345"
}
```

#### 응답 바디

##### 회원 정보 수정 성공

```
{
    "status": 200,
    "message": "user_no : 1 회원 정보 수정 성공",
    "data": null
}
```

##### 회원 정보 수정 실패
> password 누락
```
{
    "status": 404,
    "message": "회원을 찾을 수 없습니다.",
    "data": null
}
```
 
> index 누락
```
{
    "status": 204,
    "message": "회원 수정 정보가 잘못되었습니다.",
    "data": null
}
```

> 내용 누락
```
{
    "status": 400,
    "message": "회원 수정 정보가 없습니다.",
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

