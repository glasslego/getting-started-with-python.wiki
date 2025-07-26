## pre-commit 이란?
- pre-commit은 코드를 Git에 커밋하기 전에 자동으로 코드 품질을 검사해주는 도구
- 쉽게 말해, 코드를 저장하기 전에 "이 코드가 괜찮은지" 미리 확인해주는 도우미

## 왜 필요한가요?

개발하다 보면 이런 실수들을 하게 됩니다:
- 코드 스타일이 일관되지 않음 (들여쓰기, 공백 등)
- 문법 오류나 간단한 버그
- 파일 끝에 불필요한 공백
- 큰 파일이나 민감한 정보를 실수로 포함

pre-commit은 이런 문제들을 커밋하기 전에 미리 잡아내서 깔끔한 코드만 저장소에 올라가도록 도와줍니다.

## 어떻게 작동하나요?

1. **설치**: `pip install pre-commit`으로 설치
2. **설정 파일 생성**: 프로젝트 루트에 `.pre-commit-config.yaml` 파일 생성
3. **활성화**: `pre-commit install` 명령어로 Git 훅 설정
4. **자동 실행**: 이후 `git commit` 할 때마다 자동으로 검사 실행

## 설정 파일 예시

```yaml
repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v4.4.0
    hooks:
      - id: trailing-whitespace  # 줄 끝 공백 제거
      - id: end-of-file-fixer   # 파일 끝 개행 추가
      - id: check-yaml          # YAML 파일 문법 검사
      - id: check-added-large-files  # 큰 파일 체크
```

## 실제 사용 과정

1. 코드 수정 후 `git add .`
2. `git commit -m "커밋 메시지"` 입력
3. pre-commit이 자동으로 실행되어 코드 검사
4. 문제가 있으면 커밋이 중단되고 수정 사항 안내
5. 문제를 수정한 후 다시 커밋 시도

## 장점

- **자동화**: 매번 수동으로 확인할 필요 없음
- **팀 협업**: 모든 팀원이 동일한 코드 품질 기준 유지
- **실수 방지**: 문제있는 코드가 저장소에 올라가는 것을 방지
- **시간 절약**: 리뷰 시간 단축