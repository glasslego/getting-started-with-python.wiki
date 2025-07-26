## 🤔 Markdown이 뭐야?

**Markdown** = 간단한 **문서 작성 언어**  
*"마크다운"이라고 읽어요!*

- **텍스트만으로** 서식 있는 문서를 만들 수 있어요
- **HTML보다 훨씬 간단**하고 읽기 쉬워요
- **GitHub, 블로그, 메모앱**에서 널리 사용돼요

**어디서 사용하나요?**
- GitHub README.md 파일
- 블로그 포스팅 (Jekyll, Hugo 등)
- 노션, Obsidian 같은 메모 앱
- 기술 문서, API 문서
- 슬랙, 디스코드 메시지

---

## ✍️ 기본 문법 (5분이면 마스터!)

### 1️⃣ **제목 (Heading)**
```markdown
# 가장 큰 제목 (H1)
## 두 번째 제목 (H2)
### 세 번째 제목 (H3)
#### 네 번째 제목 (H4)
##### 다섯 번째 제목 (H5)
###### 가장 작은 제목 (H6)
```

**결과:**
# 가장 큰 제목 (H1)
## 두 번째 제목 (H2)
### 세 번째 제목 (H3)

### 2️⃣ **텍스트 강조**
```markdown
**굵은 글씨** 또는 __굵은 글씨__
*기울임체* 또는 _기울임체_
***굵은 기울임체***
~~취소선~~
`인라인 코드`
```

**결과:**
- **굵은 글씨**
- *기울임체*
- ***굵은 기울임체***
- ~~취소선~~
- `인라인 코드`

### 3️⃣ **리스트 (목록)**
```markdown
# 순서 없는 리스트
- 항목 1
- 항목 2
  - 하위 항목 2-1
  - 하위 항목 2-2
- 항목 3

# 또는 * 나 + 도 사용 가능
* 항목 A
* 항목 B

# 순서 있는 리스트
1. 첫 번째
2. 두 번째
3. 세 번째
   1. 하위 항목 3-1
   2. 하위 항목 3-2
```

**결과:**
- 항목 1
- 항목 2
  - 하위 항목 2-1
  - 하위 항목 2-2
- 항목 3

1. 첫 번째
2. 두 번째
3. 세 번째

### 4️⃣ **링크와 이미지**
```markdown
# 링크
[링크 텍스트](https://www.google.com)
[GitHub](https://github.com)

# 이미지
![이미지 설명](이미지주소.jpg)
![고양이](https://example.com/cat.jpg)

# 이미지에 링크 걸기
[![이미지 설명](이미지주소.jpg)](링크주소)
```

### 5️⃣ **인용문**
```markdown
> 이것은 인용문입니다.
> 여러 줄로 작성할 수 있어요.

> 중첩된 인용문도 가능합니다.
>> 이렇게 말이죠.
```

**결과:**
> 이것은 인용문입니다.
> 여러 줄로 작성할 수 있어요.

### 6️⃣ **코드 블록**
```markdown
# 인라인 코드
`print("Hello World")`

# 코드 블록 (언어 지정)
```python
def hello():
    print("안녕하세요!")
    return "Hello"
```

# 또는 언어 지정 없이
```
일반 텍스트 코드 블록
```
```

---

## 🎨 고급 문법

### 1. **표 (Table)**
```markdown
| 이름 | 나이 | 직업 |
|------|------|------|
| 홍길동 | 25 | 개발자 |
| 김철수 | 30 | 디자이너 |
| 이영희 | 28 | 기획자 |

# 정렬도 가능
| 왼쪽 정렬 | 가운데 정렬 | 오른쪽 정렬 |
|:----------|:-----------:|-----------:|
| Left | Center | Right |
| 왼쪽 | 가운데 | 오른쪽 |
```

**결과:**
| 이름 | 나이 | 직업 |
|------|------|------|
| 홍길동 | 25 | 개발자 |
| 김철수 | 30 | 디자이너 |
| 이영희 | 28 | 기획자 |

### 2. **체크박스 (할 일 목록)**
```markdown
- [x] 완료된 작업
- [ ] 진행 중인 작업
- [ ] 해야 할 작업
  - [x] 하위 작업 완료
  - [ ] 하위 작업 미완료
```

**결과:**
- [x] 완료된 작업
- [ ] 진행 중인 작업
- [ ] 해야 할 작업

### 3. **구분선**
```markdown
첫 번째 섹션

---

두 번째 섹션

***

세 번째 섹션

___
```

### 4. **줄바꿈**
```markdown
# 방법 1: 줄 끝에 스페이스 2개
첫 번째 줄  
두 번째 줄

# 방법 2: 빈 줄 하나
첫 번째 문단

두 번째 문단
```

---

## 🚀 실용적인 Markdown 예시들

### 📋 1. GitHub README.md
```markdown
# 프로젝트 이름

간단한 프로젝트 설명을 여기에 작성합니다.

## 🚀 시작하기

### 필요 조건
- Python 3.8+
- Node.js 16+
- Git

### 설치 방법
```bash
# 저장소 클론
git clone https://github.com/username/project.git

# 디렉토리 이동
cd project

# 의존성 설치
pip install -r requirements.txt
```

### 사용법
```python
from myproject import hello

# 기본 사용법
result = hello.greet("World")
print(result)  # "Hello, World!"
```

## 📖 API 문서

### `greet(name)`
사용자에게 인사말을 반환합니다.

**매개변수:**
- `name` (str): 인사할 대상의 이름

**반환값:**
- str: 인사말 문자열

**예시:**
```python
>>> greet("Alice")
"Hello, Alice!"
```

## 🤝 기여하기

1. 이 저장소를 Fork 하세요
2. 새 브랜치를 만드세요 (`git checkout -b feature/새기능`)
3. 변경사항을 커밋하세요 (`git commit -am '새 기능 추가'`)
4. 브랜치에 Push 하세요 (`git push origin feature/새기능`)
5. Pull Request를 작성하세요

## 📄 라이선스

이 프로젝트는 MIT 라이선스 하에 배포됩니다. 
자세한 내용은 [LICENSE](LICENSE) 파일을 참조하세요.

## 📞 연락처

- 이메일: developer@example.com
- 웹사이트: [https://myproject.com](https://myproject.com)
- 이슈: [GitHub Issues](https://github.com/username/project/issues)
```

### 📝 2. 블로그 포스트
```markdown
---
title: "Python으로 웹 크롤링 시작하기"
date: 2024-01-15
tags: [Python, 웹크롤링, BeautifulSoup]
category: 개발
---

# Python으로 웹 크롤링 시작하기

웹 크롤링은 웹사이트에서 데이터를 자동으로 추출하는 기술입니다. 
이번 포스트에서는 Python을 사용해서 간단한 웹 크롤링을 해보겠습니다.

## 📋 목차

1. [웹 크롤링이란?](#웹-크롤링이란)
2. [필요한 라이브러리](#필요한-라이브러리)
3. [실습: 뉴스 제목 크롤링](#실습-뉴스-제목-크롤링)
4. [주의사항](#주의사항)

## 웹 크롤링이란?

> 웹 크롤링(Web Crawling)은 웹페이지를 체계적으로 탐색하고 
> 정보를 추출하는 자동화된 과정입니다.

**사용 예시:**
- 📰 뉴스 기사 수집
- 💰 가격 비교 서비스
- 📊 데이터 분석을 위한 정보 수집

## 필요한 라이브러리

```bash
pip install requests beautifulsoup4 pandas
```

| 라이브러리 | 용도 | 설치 명령 |
|-----------|------|-----------|
| requests | HTTP 요청 | `pip install requests` |
| BeautifulSoup | HTML 파싱 | `pip install beautifulsoup4` |
| pandas | 데이터 처리 | `pip install pandas` |

## 실습: 뉴스 제목 크롤링

### 1단계: 라이브러리 import
```python
import requests
from bs4 import BeautifulSoup
import pandas as pd
```

### 2단계: 웹페이지 요청
```python
url = "https://example-news.com"
response = requests.get(url)

if response.status_code == 200:
    print("✅ 요청 성공!")
else:
    print("❌ 요청 실패:", response.status_code)
```

### 3단계: HTML 파싱
```python
soup = BeautifulSoup(response.text, 'html.parser')
titles = soup.find_all('h2', class_='news-title')

# 제목 텍스트만 추출
news_titles = [title.text.strip() for title in titles]
print(f"📰 총 {len(news_titles)}개의 뉴스를 찾았습니다.")
```

## ⚠️ 주의사항

### 1. 로봇 배제 표준 확인
```markdown
https://example.com/robots.txt
```

### 2. 요청 간격 조절
```python
import time

for url in urls:
    # 요청 사이에 1초 대기
    time.sleep(1)
    response = requests.get(url)
```

### 3. 이용약관 준수
- 웹사이트의 **이용약관**을 반드시 확인하세요
- **과도한 요청**으로 서버에 부하를 주지 마세요
- **저작권**을 존중하세요

---

## 🎯 마무리

오늘은 Python을 사용한 기본적인 웹 크롤링 방법을 알아봤습니다.

**다음에 다룰 내용:**
- [ ] Selenium을 사용한 동적 페이지 크롤링
- [ ] API를 활용한 데이터 수집
- [ ] 크롤링 데이터 시각화

**유용한 링크:**
- [BeautifulSoup 공식 문서](https://www.crummy.com/software/BeautifulSoup/bs4/doc/)
- [Requests 라이브러리 가이드](https://docs.python-requests.org/)

**질문이나 피드백이 있으시면 댓글로 남겨주세요!** 💬
```

### 📓 3. 회의록/메모
```markdown
# 📅 프로젝트 회의록 - 2024.01.15

## 참석자
- 김팀장 (프로젝트 매니저)
- 이개발 (백엔드 개발자)
- 박디자인 (UI/UX 디자이너)
- 최기획 (기획자)

## 📋 안건

### 1. 이번 주 진행 상황
- [x] **백엔드**: API 설계 완료
- [x] **프론트엔드**: 메인 페이지 UI 완성
- [ ] **기획**: 사용자 시나리오 작성 (진행 중)
- [ ] **디자인**: 로고 디자인 (대기 중)

### 2. 주요 논의사항

#### 🎨 디자인 방향
> "사용자 친화적이면서도 세련된 느낌을 주고 싶습니다." - 박디자인

**결정사항:**
- 컬러 팔레트: 블루 (#2563eb) + 그레이 (#6b7280)
- 폰트: Pretendard 사용
- 아이콘: Heroicons 라이브러리 활용

#### 🔧 기술 스택
| 분야 | 기술 | 담당자 |
|------|------|--------|
| 프론트엔드 | React + TypeScript | 이개발 |
| 백엔드 | FastAPI + PostgreSQL | 이개발 |
| 배포 | Docker + AWS | 김팀장 |

### 3. 다음 주 할 일

**우선순위 HIGH:**
1. 🔴 사용자 인증 API 구현 (이개발)
2. 🔴 로그인 페이지 디자인 (박디자인)
3. 🔴 데이터베이스 스키마 확정 (김팀장)

**우선순위 MEDIUM:**
- 🟡 테스트 케이스 작성 (이개발)
- 🟡 사용자 가이드 초안 (최기획)

**우선순위 LOW:**
- 🟢 성능 최적화 검토
- 🟢 접근성 개선 방안

### 4. 이슈 및 리스크

#### ⚠️ 주요 이슈
- **문제**: 외부 API 응답 속도가 예상보다 느림
- **원인**: 서드파티 서비스의 서버 지연
- **해결방안**: 캐싱 전략 도입 검토

#### 📊 진행률
```
전체 진행률: ████████░░ 80%

- 기획: ██████████ 100%
- 디자인: ███████░░░ 70%
- 개발: ████████░░ 80%
- 테스트: ███░░░░░░░ 30%
```

### 5. Action Items

| 작업 | 담당자 | 마감일 | 상태 |
|------|--------|--------|------|
| API 문서 작성 | 이개발 | 01/20 | 🔄 진행중 |
| 와이어프레임 수정 | 박디자인 | 01/18 | ⏳ 예정 |
| 요구사항 검토 | 최기획 | 01/22 | ⏳ 예정 |

---

## 📞 Next Meeting
**일시**: 2024년 1월 22일 (월) 오후 2시  
**장소**: 회의실 A  
**주요 안건**: 개발 진행 상황 점검, 중간 데모 준비

**회의록 작성**: 최기획  
**검토**: 김팀장
```

---

## 🎭 Markdown 스타일 가이드

### ✅ 좋은 Markdown 작성법

```markdown
# 1. 헤딩 구조를 논리적으로
# 메인 제목 (H1은 하나만)
## 주요 섹션 (H2)
### 하위 섹션 (H3)

# 2. 빈 줄로 구분하기
첫 번째 문단입니다.

두 번째 문단입니다.

# 3. 일관된 리스트 스타일
- 항목 1
- 항목 2
- 항목 3

# 4. 의미 있는 링크 텍스트
[GitHub 저장소 보기](https://github.com/user/repo)
❌ [여기를 클릭하세요](https://github.com/user/repo)

# 5. 이모지로 가독성 향상
## 🎯 목표
## 📋 할 일 목록
## ⚠️ 주의사항
```

### ❌ 피해야 할 Markdown 패턴

```markdown
# 1. 헤딩 남용
# 제목
## 부제목
### 소제목
#### 작은 제목
##### 더 작은 제목  # 너무 많은 레벨

# 2. 링크 텍스트 부실
[클릭](링크)  # 의미 없는 텍스트
[여기](링크)  # 맥락 없는 텍스트

# 3. 코드 블록에 언어 지정 안 함
```
def hello():  # 언어 지정 없음
    print("hi")
```

# 올바른 방법
```python
def hello():
    print("hi")
```

# 4. 표 정렬 무시
|이름|나이|직업|  # 가독성 떨어짐
|---|---|---|
|홍길동|25|개발자|

# 올바른 방법
| 이름   | 나이 | 직업    |
|--------|------|---------|
| 홍길동 | 25   | 개발자  |
```

---

## 🔧 Markdown 도구 추천

### 📝 에디터
1. **VS Code** + Markdown Preview Enhanced 확장
2. **Typora** - WYSIWYG 마크다운 에디터
3. **Mark Text** - 실시간 프리뷰 에디터
4. **Obsidian** - 메모 + 마크다운
5. **Notion** - 마크다운 지원하는 노트 앱

### 🌐 온라인 도구
1. **StackEdit** - 브라우저에서 마크다운 편집
2. **Dillinger** - 온라인 마크다운 에디터  
3. **HackMD** - 협업용 마크다운 플랫폼

### 📱 모바일 앱
1. **iA Writer** (iOS/Android)
2. **Ulysses** (iOS/Mac)
3. **Bear** (iOS/Mac)

---

## 💡 Markdown 활용 팁

### 1. 문서 템플릿 만들기
```markdown
# 📋 프로젝트 템플릿

## 📖 개요
[프로젝트 설명]

## 🎯 목표
- [ ] 목표 1
- [ ] 목표 2

## 🛠️ 기술 스택
| 분야 | 기술 |
|------|------|
| Frontend | React |
| Backend | Node.js |

## 📅 일정
- **시작일**: YYYY-MM-DD
- **마감일**: YYYY-MM-DD

## 👥 팀원
- **PM**: 이름
- **개발**: 이름
- **디자인**: 이름
```

### 2. README.md 체크리스트
```markdown
- [ ] 프로젝트 제목과 설명
- [ ] 설치 방법
- [ ] 사용법 예시
- [ ] API 문서 (해당되는 경우)
- [ ] 기여 가이드라인
- [ ] 라이선스 정보
- [ ] 연락처 정보
- [ ] 스크린샷이나 데모 링크
```

### 3. 키보드 단축키 (VS Code)
- `Ctrl + Shift + V`: 미리보기 열기
- `Ctrl + K V`: 옆에 미리보기 열기
- `Ctrl + B`: **굵게**
- `Ctrl + I`: *기울임*

이제 Markdown으로 멋진 문서를 만들 수 있어요! 🎉