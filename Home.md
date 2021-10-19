# OAuth2.0 Backend API

이 문서는 OAuth2.0 프로젝트 인증서버의 API 명세서임.

제공하는 API는 아래와 같음.

* [AgreementAPI](#AgreementAPI) `/oauth2/api/agreement` - 정보 제공 동의 API
* [LoginAPI](#LoginAPI) `/oauth2/api/login` - 로그인 API
* [LogoutAPI](#LogoutAPI) `/oauth2/api/logout` - 로그아웃 API
* [RevokeAPI](#RevokeAPI) `/oauth2/api/revoke` - 연동 해제 API
* [UserInfoAPI](#UserInfoAPI)`/oauth2/api/userinfo` - 사용자 정보 API



## AgreementAPI

정보 제공 동의 API

### 



## LoginAPI

로그인 API

### 플랫폼 로그인 URL API

`API_KEY`, `SECRET_KEY`, `CALLBACK_URL`을 통해 플랫폼 로그인 URL을 반환한다.

플랫폼 로그인 결과에 따라 정상일 경우 `code`를, 비정상일 경우 `error`를 URL 파라미터로 담아 `CALLBACK_URL`로 리다이렉션한다.

#### 요청

``` txt
GET https://api.itcode.dev/oauth2/api/login/{:platform}
```

|  parameter  | type  |   data   | required |     description      |
| :---------: | :---: | :------: | :------: | :------------------: |
| {:platform} | path  | `String` |    Y     | 플랫폼 (소문자 표기) |

#### 응답

``` json
{
	"flag": true,
	"title": "success",
	"message": "naver authrorization url response success",
	"body": "https://nid.naver.com/oauth2.0/authorize?response_type=code&client_id=czCaqAOB1aAjNRk6N_Oq&redirect_uri=https%3A%2F%2Fproject.itcode.dev%2Foauth2%2Fcallback%3Fplatform%3Dnaver&state=b73ed0eb-abcc-4f95-b1d9-d52623e90946"
}
```

위 응답은 `https://api.itcode.dev/oauth2/api/login/naver`의 예시다.

| parameter |   data    |    description    |
| :-------: | :-------: | :---------------: |
|   flag    | `boolean` |     동작 결과     |
|   title   | `String`  |       제목        |
|  message  | `String`  |       내용        |
|   body    | `String`  | 플랫폼 로그인 URL |

## LogoutAPI

로그아웃 API



## RevokeAPI

연동 해제 API



## UserInfoAPI

사용자 정보 API