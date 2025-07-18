웹 API에서 JSON을 전송하고 사용하는 방식은 클라이언트와 서버 간의 명확한 약속(HTTP 프로토콜)을 기반으로 이루어집니다. 전체 과정은 **인코딩(Encoding)**, **전송(Transmission)**, **디코딩(Decoding)** 세 단계로 나눌 수 있습니다.

-----

### 🌐 전체 흐름 요약 (클라이언트 → 서버 → 클라이언트)

1.  **클라이언트 (요청)**: 웹 브라우저나 앱이 서버에 데이터를 요청합니다. 이때 "저는 JSON 형식의 데이터를 원합니다"라는 의미로 HTTP 헤더에 `Accept: application/json`을 포함하여 보냅니다.
2.  **서버 (인코딩 및 응답)**:
      * 요청을 받아 데이터베이스 등에서 필요한 데이터를 조회합니다. (e.g., Python 딕셔너리, Java 객체)
      * 이 데이터를 JSON 형식의 **문자열로 변환**합니다. 이 과정을 **인코딩** 또는 \*\*직렬화(Serialization)\*\*라고 합니다.
      * 클라이언트에게 "이 데이터는 JSON 형식입니다"라고 알려주기 위해 HTTP 응답 헤더에 `Content-Type: application/json`을 설정합니다.
      * HTTP 응답 본문(Body)에 인코딩된 JSON 문자열을 담아 클라이언트로 전송합니다.
3.  **클라이언트 (디코딩)**:
      * 서버로부터 받은 응답을 확인하고, 본문에 담긴 JSON 문자열을 추출합니다.
      * 이 JSON 문자열을 자바스크립트 객체 등 자신이 사용할 수 있는 데이터 구조로 변환합니다. 이 과정을 **디코딩** 또는 \*\*파싱(Parsing)\*\*이라고 합니다.
      * 변환된 데이터를 화면에 표시하거나 다른 로직에 활용합니다.

-----

### ⚙️ 단계별 상세 설명 및 코드 예시

간단한 사용자 정보를 조회하는 API를 예로 들어보겠습니다.

#### 1\. 서버 측: 데이터 인코딩 및 전송 (Python & Flask)

서버는 내부 데이터를 JSON 문자열로 인코딩하고, 적절한 HTTP 헤더와 함께 전송합니다. 인기 있는 Python 웹 프레임워크인 **Flask**는 이 과정을 매우 간단하게 처리해줍니다.

```python
# server.py
from flask import Flask, jsonify

app = Flask(__name__)

@app.route('/api/user/1')
def get_user():
    # 1. 데이터베이스나 다른 소스에서 데이터 조회 (Python 딕셔너리 형태)
    user_data = {
        "id": 1,
        "username": "gildong",
        "email": "gildong@example.com",
        "isActive": True
    }

    # 2. jsonify가 알아서 처리해주는 과정
    #   - user_data 딕셔너리를 JSON 문자열로 인코딩 (직렬화)
    #   - HTTP 응답 헤더에 'Content-Type: application/json'을 설정
    #   - 인코딩된 JSON을 응답 본문에 담아 전송
    return jsonify(user_data)

if __name__ == '__main__':
    app.run(debug=True)
```

**핵심:** Flask의 `jsonify` 함수가 Python 딕셔너리를 올바른 JSON 응답으로 만드는 모든 과정을 자동으로 처리합니다. 내부적으로는 `json.dumps()`를 사용하여 인코딩을 수행합니다.

#### 2\. 클라이언트 측: 데이터 요청 및 디코딩 (JavaScript Fetch API)

클라이언트(웹 브라우저)는 `fetch` API를 사용해 서버에 데이터를 요청하고, 받은 JSON 문자열을 자바스크립트 객체로 디코딩하여 사용합니다.

```html
<!DOCTYPE html>
<html lang="ko">
<head>
    <title>API 테스트</title>
</head>
<body>
    <h1>사용자 정보</h1>
    <p><strong>이름:</strong> <span id="username"></span></p>
    <p><strong>이메일:</strong> <span id="email"></span></p>

    <script>
        // 서버의 API 엔드포인트에 데이터 요청
        fetch('/api/user/1')
            // 1. 서버로부터 HTTP 응답을 받음
            .then(response => {
                // response.json()이 알아서 처리해주는 과정
                //  - 응답 본문의 JSON 문자열을 읽어옴
                //  - JSON 문자열을 JavaScript 객체로 디코딩 (파싱)
                return response.json(); 
            })
            // 2. 디코딩된 JavaScript 객체를 'data' 변수로 받음
            .then(data => {
                console.log('서버로부터 받은 데이터:', data);
                
                // 3. 데이터를 웹 페이지에 표시
                document.getElementById('username').textContent = data.username;
                document.getElementById('email').textContent = data.email;
            })
            .catch(error => console.error('에러 발생:', error));
    </script>
</body>
</html>
```

**핵심:** `fetch` API의 `response.json()` 메서드가 응답 본문을 읽고 JSON을 자바스크립트 객체로 변환하는 디코딩 과정을 자동으로 수행합니다. 개발자는 변환된 객체를 바로 사용할 수 있어 매우 편리합니다.