

<details markdown="1">
  <summary><h2>응답</h2></summary>
  <div>

### 응답 형식

**************************요청 성공 시**************************

- HTTP 상태 코드 및 API 별 성공에 대한 응답 내용 반환
- 이후 API 명세 참고

**************************요청 실패 시**************************

- HTTP 상태 코드 및 JSON 형식의 에러 메시지 반환
    
    ```java
    {
    	message: String
    }
    ```
    

### HTTP 상태 코드

| 상태 코드 | 상태 | 설명 |
| --- | --- | --- |
| 200 OK | 성공 | 요청을 성공적으로 수행 |
| 201 Created | 성공 | 리소스 생성 |
| 400 Bad Request | 실패 | 잘못된 요청 |
| 401 Unauthorized | 실패 | 비인증 상태 |
| 403 Forbidden | 실패 | 권한 거부 |
| 404 Not Found | 실패 | 존재하지 않는 리소스에 대한 요청 |
| 500 Internal Server Error | 실패 | 서버 에러 |
  </div>
</details>

<details markdown="1">
  <summary><h2>인증 & 인가 API</h2></summary>
  <div>


### 로그인

**request**

`POST` /oauth2/login/{oauth2Type}

```java
POST /oauth2/login/kakao HTTP/1.1
Content-Type: application/json

{
	"accessToken" : "kakaoAccessToken",
  "deviceToken" : "deviceToken"
}
```

- 본문
    
    
    | 이름 | 타입 | 설명 | 필수 |
    | --- | --- | --- | --- |
    | accessToken | String | 소셜 로그인 AccessToken | O |
    | deviceToken | String | 기기 디바이스 토큰 | O |

**response**

```java
HTTP/1.1 200 OK
Content-Type: application/json

{
  "accessToken" : "Bearer accessToken",
  "refreshToken" : "Bearer refreshToken",
  "isSignUpUser" : false
}
```

- 본문
    
    
    | 이름 | 타입 | 설명 | 필수 |
    | --- | --- | --- | --- |
    | accessToken | String | Access Token | O |
    | refreshToken | String | Refresh Token | O |
    | isSignUpUser | Boolean | 최초 로그인 여부(회원가입) | O |

### AccessToken 재발급

**request**

`POST` /oauth2/refresh-token

```java
POST /oauth2/refresh-token HTTP/1.1
Content-Type: application/json

{
  "refreshToken" : "Bearer refreshToken"
}
```

- 본문
    
    
    | 이름 | 타입 | 설명 | 필수 |
    | --- | --- | --- | --- |
    | refreshToken | String | Refresh Token | O |

**response**

```java
HTTP/1.1 200 OK
Content-Type: application/json

{
  "accessToken" : "Bearer accessToken",
  "refreshToken" : "Bearer refreshToken"
}
```

- 본문
    
    
    | 이름 | 타입 | 설명 | 필수 |
    | --- | --- | --- | --- |
    | accessToken | String | 재발급한 Access Token | O |
    | refreshToken | String | 기존 Refresh Token | O |

### AccessToken 유효성 검사

**request**

`GET` /oauth2/validate-token

```java
GET /oauth2/validate-token HTTP/1.1
Content-Type: application/json
Authorization: Bearer accessToken
```

- 헤더
    
    
    | 이름 | 설명 | 필수 |
    | --- | --- | --- |
    | Authorization | 회원 Bearer 인증 정보
    액세스 토큰으로 인증 요청 | O |

**response**

```java
HTTP/1.1 200 OK
Content-Type: application/json

{
  "validated" : true
}
```

- 본문
    
    
    | 이름 | 타입 | 설명 | 필수 |
    | --- | --- | --- | --- |
    | validated | Boolean | Access Token이 유효한지 여부 | O |

### 로그아웃

**request**

`POST` /oauth2/logout

```java
POST /oauth2/logout HTTP/1.1
Content-Type: application/json
Authorization: Bearer accessToken

{
  "refreshToken" : "Bearer refreshToken"
}
```

- 헤더
    
    
    | 이름 | 설명 | 필수 |
    | --- | --- | --- |
    | Authorization | 회원 Bearer 인증 정보
    액세스 토큰으로 인증 요청 | O |
- 본문
    
    
    | 이름 | 타입 | 설명 | 필수 |
    | --- | --- | --- | --- |
    | refreshToken | String | Refresh Token | O |

**response**

```java
HTTP/1.1 204 No Content
```

### 탈퇴

**request**

`DELETE` /oauth2/withdrawal

```java
POST /oauth2/withdrawal HTTP/1.1
Content-Type: application/json
Authorization: Bearer accessToken

{
  "refreshToken" : "Bearer refreshToken"
}
```

- 헤더
    
    
    | 이름 | 설명 | 필수 |
    | --- | --- | --- |
    | Authorization | 회원 Bearer 인증 정보
    액세스 토큰으로 인증 요청 | O |
- 본문
    
    
    | 이름 | 타입 | 설명 | 필수 |
    | --- | --- | --- | --- |
    | refreshToken | String | Refresh Token | O |

**response**

```java
HTTP/1.1 204 No Content
```

  </div>
</details>










