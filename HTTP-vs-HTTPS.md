
```
HTTP와 HTTPS는 웹에서 데이터를 주고받기 위해 사용하는 **통신 규약(Protocol)**입니다. 
둘의 가장 큰 차이점은 **보안**에 있습니다.
쉽게 말해, HTTP는 주고받는 대화가 모두에게 들리는 '공개된 외침'이라면, HTTPS는 둘만 아는 암호로 대화하는 '귓속말'과 같습니다.
```

---

## HTTP (HyperText Transfer Protocol)

HTTP는 웹 브라우저와 웹 서버가 서로 통신하기 위한 기본적인 약속입니다. 여러분이 웹사이트에 접속할 때, 브라우저는 서버에 "이 웹페이지를 보여줘"라는 **요청(Request)**을 보내고, 서버는 해당 페이지의 데이터(HTML, CSS, 이미지 등)를 **응답(Response)**으로 보내주는 방식으로 동작합니다.

하지만 HTTP는 데이터를 암호화하지 않고 **그대로 전송(Plain Text)**합니다. 만약 중간에 누군가 이 데이터를 엿본다면(스니핑), 아이디, 비밀번호, 개인 정보 등이 그대로 노출될 수 있는 심각한 보안 취약점이 있습니다.

### HTTP 요청/응답 예시

여러분이 `http://example.com`에 접속한다고 상상해봅시다. 브라우저는 다음과 같은 요청 메시지를 서버로 보냅니다.

```http
GET /index.html HTTP/1.1
Host: example.com
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) ...
Accept-Language: ko-KR,ko;q=0.9,en-US;q=0.8,en;q=0.7
```

- `GET`: `/index.html` 파일을 달라는 요청입니다.
- `Host`: 어느 서버에 요청하는지를 나타냅니다.

만약 로그인 창에 아이디(`my_id`)와 비밀번호(`my_password123`)를 입력하고 전송한다면, 이 정보가 다음과 같이 그대로 노출될 수 있습니다.

```http
POST /login HTTP/1.1
Host: example.com
...
username=my_id&password=my_password123
```

---

## HTTPS (HyperText Transfer Protocol Secure)

HTTPS는 HTTP의 보안 문제를 해결하기 위해 등장했습니다. 'S'는 **Secure(보안)**를 의미하며, **SSL(Secure Sockets Layer)** 또는 **TLS(Transport Layer Security)**라는 프로토콜을 사용해 주고받는 모든 데이터를 암호화합니다. 🔒

HTTPS는 서버와 클라이언트 사이에 암호화된 통신 채널을 만듭니다. 덕분에 중간에 데이터를 가로채더라도 암호화되어 있어 그 내용을 해독하기가 거의 불가능합니다.

### HTTPS의 핵심: SSL/TLS 암호화

HTTPS는 다음과 같은 방식으로 보안을 제공합니다:

1. **데이터 암호화 (Confidentiality)**: 제3자가 데이터를 엿봐도 내용을 알 수 없도록 합니다. 대칭키와 공개키 암호화 방식을 함께 사용해 안전하고 효율적으로 데이터를 암호화합니다.

2. **데이터 무결성 (Integrity)**: 데이터가 전송 중에 위변조되지 않았음을 보장합니다.

3. **인증 (Authentication)**: 접속하려는 서버가 신뢰할 수 있는 서버인지 **SSL/TLS 인증서**를 통해 확인할 수 있습니다. 브라우저 주소창의 자물쇠 아이콘이 바로 이 인증서가 유효하다는 뜻입니다.

### HTTPS 통신 과정 (SSL/TLS Handshake)

컴퓨터공학적으로 조금 더 깊게 들어가 보면, HTTPS 통신은 'SSL/TLS Handshake'라는 과정을 통해 암호화된 연결을 설정합니다:

1. **Client Hello**: 클라이언트(브라우저)가 서버에 접속하며, 자신이 사용할 수 있는 암호화 방식 목록과 랜덤 데이터를 보냅니다.

2. **Server Hello**: 서버는 클라이언트가 보낸 암호화 방식 중 하나를 선택하고, 자신의 **SSL/TLS 인증서**와 랜덤 데이터를 클라이언트에 보냅니다.

3. **Authentication**: 클라이언트는 서버로부터 받은 인증서가 신뢰할 수 있는 기관(CA, Certificate Authority)에서 발급된 것인지 확인합니다.

4. **Key Exchange**: 클라이언트는 서버의 인증서에 포함된 **공개키**를 사용해 앞으로 데이터를 암호화할 **대칭키**를 생성하고, 이를 암호화하여 서버에 전달합니다. 서버는 자신의 **개인키**로 이를 복호화하여 대칭키를 얻습니다.

5. **Finished**: 이제 클라이언트와 서버는 공유된 대칭키를 이용해 모든 데이터를 암호화하여 안전하게 통신을 시작합니다.

### HTTPS 요청 예시

HTTPS로 전송되는 데이터는 다음과 같이 암호화되어 사람이 알아볼 수 없는 형태로 바뀝니다. 위에서 보았던 로그인 정보가 이렇게 변하는 것입니다:

```http
POST /login HTTP/2
Host: example.com
...
aJ2sD5hG8kLpQ3rXtYvZbC9fE... (암호화된 데이터)
```

---

## HTTP vs HTTPS 핵심 비교

| 구분 | HTTP | HTTPS |
|------|------|-------|
| URL 접두사 | http:// | https:// |
| 보안 | 암호화되지 않음 (평문 전송) | SSL/TLS로 암호화 |
| 포트 번호 | 80 | 443 |
| 신뢰성 | 서버 인증 불가 | SSL/TLS 인증서로 서버 신뢰성 확인 |
| SEO | 검색엔진 최적화(SEO)에 불리 | SEO에 유리 (구글 등에서 사용 권장) |

---

## 결론

결론적으로, 오늘날 대부분의 웹사이트는 사용자의 정보를 보호하고 신뢰를 주기 위해 **HTTPS를 사용하는 것이 표준**입니다. 특히 로그인, 결제 등 민감한 정보를 다루는 서비스에서는 HTTPS가 필수적입니다.

## 참조 사이트
* https://developer.mozilla.org/ko/docs/Web/HTTP