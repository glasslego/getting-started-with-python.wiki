## cURL이란?
* cURL은 **Command line URL**의 줄임말로, 명령어를 통해 인터넷에서 데이터를 주고받을 수 있게 해주는 도구
* 웹 브라우저 없이도 명령어 한 줄로 웹사이트에서 데이터를 가져오거나, API와 통신하거나, 파일을 다운로드할 수 있게 해주는 프로그램
* 개발자들이 웹 서비스를 테스트하거나 자동화할 때 매우 유용

## 기본 사용 예시
* https://curl.se/docs/tutorial.html

```bash
# 웹페이지 내용 가져오기
curl https://www.example.com

# 파일 다운로드
curl -O https://example.com/file.zip

# API 요청 보내기
curl -X POST -H "Content-Type: application/json" -d '{"name":"홍길동"}' https://api.example.com/users
```

## 주요 특징
- HTTP, HTTPS, FTP 등 다양한 프로토콜 지원
- GET, POST, PUT, DELETE 등 모든 HTTP 메서드 사용 가능
- 헤더 설정, 쿠키 처리, 인증 등 웹 브라우저의 대부분 기능 제공
- 대부분의 운영체제에 기본 설치되어 있음## 유용한 cURL 관련 사이트

### 공식 사이트 및 문서
- **cURL 공식 사이트**: https://curl.haxx.se/ (최신 버전 다운로드 및 공식 문서)
- **cURL 다운로드 페이지**: https://curl.haxx.se/download.html