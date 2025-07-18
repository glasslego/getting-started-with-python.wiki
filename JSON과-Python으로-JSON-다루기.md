## 1. JSON이란?

### 1.1 JSON 개념
**JSON (JavaScript Object Notation)**은 데이터를 저장하고 전송하기 위한 경량의 텍스트 기반 데이터 교환 형식

#### 주요 특징
- **경량성**: XML보다 간결하고 읽기 쉬움
- **언어 독립적**: JavaScript에서 시작되었지만 대부분의 프로그래밍 언어에서 지원
- **구조화**: 키-값 쌍으로 구성된 구조화된 데이터
- **표준화**: RFC 7159 표준으로 정의됨

#### 사용 용도
- **웹 API**: REST API의 데이터 전송 형식
- **설정 파일**: 애플리케이션 설정 저장
- **데이터 저장**: NoSQL 데이터베이스 (MongoDB 등)
- **데이터 교환**: 시스템 간 데이터 전송

### 1.2 JSON 문법 규칙

#### 기본 문법
```json
{
  "name": "Alice",
  "age": 25,
  "isStudent": false,
  "address": null,
  "hobbies": ["reading", "swimming", "coding"],
  "contact": {
    "email": "alice@example.com",
    "phone": "010-1234-5678"
  }
}
```

#### 데이터 타입
1. **문자열**: 쌍따옴표로 감싸기 `"hello"`
2. **숫자**: 정수나 소수 `42`, `3.14`
3. **불린**: `true` 또는 `false`
4. **null**: `null`
5. **객체**: 중괄호 `{}`로 감싸진 키-값 쌍
6. **배열**: 대괄호 `[]`로 감싸진 값들의 목록

#### 문법 규칙
- 키는 반드시 문자열이고 쌍따옴표로 감싸야 함
- 문자열은 쌍따옴표만 사용 (홑따옴표 불가)
- 마지막 요소 뒤에 쉼표 금지
- 주석 사용 불가

## 2. Python에서 JSON 다루기

### 2.1 json 모듈 기본 사용법

```python
import json

# 1. Python 객체를 JSON 문자열로 변환 (직렬화/Serialization)
data = {
    "name": "Alice",
    "age": 25,
    "is_student": False,
    "grades": [85, 92, 78],
    "address": {
        "city": "Seoul",
        "zipcode": "12345"
    }
}

# dict를 JSON 문자열로 변환
json_string = json.dumps(data)
print("JSON 문자열:")
print(json_string)
print(f"타입: {type(json_string)}")

# 2. JSON 문자열을 Python 객체로 변환 (역직렬화/Deserialization)
json_text = '{"name": "Bob", "age": 30, "hobbies": ["music", "sports"]}'
python_obj = json.loads(json_text)
print("\nPython 객체:")
print(python_obj)
print(f"타입: {type(python_obj)}")
print(f"이름: {python_obj['name']}")

# 3. 들여쓰기로 보기 좋게 출력
pretty_json = json.dumps(data, indent=2)
print("\n들여쓰기 적용된 JSON:")
print(pretty_json)

# 4. 한글 문자 처리
korean_data = {
    "이름": "김철수",
    "나이": 30,
    "직업": "개발자",
    "취미": ["독서", "영화감상", "코딩"]
}

# ensure_ascii=False로 한글 문자 그대로 유지
korean_json = json.dumps(korean_data, ensure_ascii=False, indent=2)
print("\n한글 데이터 JSON:")
print(korean_json)

# 5. 키 정렬
sorted_json = json.dumps(data, indent=2, sort_keys=True)
print("\n키 정렬된 JSON:")
print(sorted_json)
```

### 2.2 JSON 파일 읽기와 쓰기

```python
import json

# JSON 파일에 데이터 저장
students_data = {
    "course": "Python Programming",
    "semester": "2024-1",
    "instructor": "김선생",
    "students": [
        {
            "id": 1,
            "name": "Alice",
            "age": 22,
            "grades": {"midterm": 85, "final": 92},
            "active": True
        },
        {
            "id": 2,
            "name": "Bob",
            "age": 23,
            "grades": {"midterm": 78, "final": 88},
            "active": True
        },
        {
            "id": 3,
            "name": "Charlie",
            "age": 21,
            "grades": {"midterm": 92, "final": 95},
            "active": False
        }
    ]
}

# 파일에 JSON 데이터 쓰기
with open('students.json', 'w', encoding='utf-8') as f:
    json.dump(students_data, f, ensure_ascii=False, indent=2)
    
print("students.json 파일이 생성되었습니다.")

# 파일에서 JSON 데이터 읽기
with open('students.json', 'r', encoding='utf-8') as f:
    loaded_data = json.load(f)

print("\n파일에서 읽어온 데이터:")
print(f"과목: {loaded_data['course']}")
print(f"학기: {loaded_data['semester']}")
print(f"강사: {loaded_data['instructor']}")
print(f"학생 수: {len(loaded_data['students'])}")

# 학생 정보 출력
print("\n학생 목록:")
for student in loaded_data['students']:
    avg_grade = (student['grades']['midterm'] + student['grades']['final']) / 2
    status = "재학" if student['active'] else "휴학"
    print(f"  {student['name']} (ID: {student['id']}): 평균 {avg_grade:.1f}점 - {status}")

# 특정 학생 정보 수정
for student in loaded_data['students']:
    if student['name'] == 'Bob':
        student['grades']['final'] = 95  # Bob의 기말고사 점수 수정
        break

# 수정된 데이터를 다시 파일에 저장
with open('students_updated.json', 'w', encoding='utf-8') as f:
    json.dump(loaded_data, f, ensure_ascii=False, indent=2)

print("\n수정된 데이터가 'students_updated.json'에 저장되었습니다.")

# 실용적인 예시: 설정 파일 관리
config_data = {
    "database": {
        "host": "localhost",
        "port": 5432,
        "name": "myapp_db",
        "username": "admin"
    },
    "api": {
        "timeout": 30,
        "retries": 3,
        "base_url": "https://api.example.com"
    },
    "features": {
        "debug_mode": False,
        "logging_enabled": True,
        "cache_enabled": True
    }
}

# 설정 파일 저장
with open('config.json', 'w', encoding='utf-8') as f:
    json.dump(config_data, f, indent=2)

print("\n설정 파일 'config.json'이 생성되었습니다.")

# 설정 파일 읽기 및 사용
with open('config.json', 'r', encoding='utf-8') as f:
    config = json.load(f)

# 설정값 사용 예시
db_host = config['database']['host']
db_port = config['database']['port']
api_timeout = config['api']['timeout']
debug_mode = config['features']['debug_mode']

print(f"\n현재 설정:")
print(f"  데이터베이스: {db_host}:{db_port}")
print(f"  API 타임아웃: {api_timeout}초")
print(f"  디버그 모드: {'켜짐' if debug_mode else '꺼짐'}")

# JSON 파일에서 특정 데이터만 추출
def get_active_students(json_file):
    """재학 중인 학생들만 반환"""
    with open(json_file, 'r', encoding='utf-8') as f:
        data = json.load(f)
    
    active_students = []
    for student in data['students']:
        if student['active']:
            active_students.append({
                'name': student['name'],
                'id': student['id'],
                'average': (student['grades']['midterm'] + student['grades']['final']) / 2
            })
    
    return active_students

# 활성 학생 목록 조회
active_students = get_active_students('students.json')
print(f"\n재학 중인 학생 ({len(active_students)}명):")
for student in active_students:
    print(f"  {student['name']} (ID: {student['id']}): 평균 {student['average']:.1f}점")

# 여러 JSON 파일 처리
json_files = ['students.json', 'config.json']

for filename in json_files:
    try:
        with open(filename, 'r', encoding='utf-8') as f:
            data = json.load(f)
        print(f"\n'{filename}' 파일 정보:")
        print(f"  키 개수: {len(data)}")
        print(f"  최상위 키들: {list(data.keys())}")
    except FileNotFoundError:
        print(f"'{filename}' 파일을 찾을 수 없습니다.")
    except json.JSONDecodeError as e:
        print(f"'{filename}' 파일의 JSON 형식이 올바르지 않습니다: {e}")

# 안전한 JSON 파일 처리 함수
def safe_load_json(filename, default=None):
    """안전하게 JSON 파일을 로드하는 함수"""
    try:
        with open(filename, 'r', encoding='utf-8') as f:
            return json.load(f)
    except FileNotFoundError:
        print(f"파일 '{filename}'을 찾을 수 없습니다.")
        return default
    except json.JSONDecodeError as e:
        print(f"JSON 파싱 오류: {e}")
        return default
    except Exception as e:
        print(f"예상치 못한 오류: {e}")
        return default

# 안전한 파일 로드 테스트
safe_data = safe_load_json('nonexistent.json', {})
print(f"\n존재하지 않는 파일 로드 결과: {safe_data}")

safe_students = safe_load_json('students.json', [])
print(f"안전하게 로드된 학생 수: {len(safe_students.get('students', []))}")
```

## 마무리

JSON은 현대 웹 개발과 데이터 교환에서 필수적인 형식입니다. Python의 `json` 모듈을 사용하면:

### 핵심 기능
- **`json.dumps()`**: Python 객체 → JSON 문자열
- **`json.loads()`**: JSON 문자열 → Python 객체  
- **`json.dump()`**: Python 객체 → JSON 파일
- **`json.load()`**: JSON 파일 → Python 객체

### 중요 옵션
- **`indent=2`**: 들여쓰기로 가독성 향상
- **`ensure_ascii=False`**: 한글 등 non-ASCII 문자 그대로 유지
- **`sort_keys=True`**: 키를 알파벳 순으로 정렬

### 활용 분야
- 웹 API 데이터 처리
- 설정 파일 관리
- 데이터 저장 및 교환
- 로그 데이터 구조화

JSON을 잘 활용하면 데이터를 효율적으로 저장하고 전송할 수 있으며, 다양한 시스템 간의 데이터 교환이 원활해집니다."app": {
                "name": "MyApp",
                "version": "1.0.0",
                "debug": False,
                "language": "ko"
            },
            "database": {
                "host": "localhost",
                "port": 5432,
                "name": "myapp_db",
                "pool_size": 10
            },
            "api": {
                "timeout": 30,
                "retries": 3,
                "base_url": "https://api.example.com"
            },
            "logging": {
                "level": "INFO",
                "file": "app.log",
                "max_size": "10MB"
            }
        }
    
    def save_config(self, config=None):
        """설정 파일 저장"""
        if config is None:
            config = self.config
        
        try:
            with open(self.config_file, 'w', encoding='utf-8') as f:
                json.dump(config, f, ensure_ascii=False, indent=2)
            print(f"설정이 {self.config_file}에 저장되었습니다.")
        except Exception as e:
            print(f"설정 저장 오류: {e}")
    
    def get(self, key_path, default=None):
        """점 표기법으로 설정값 가져오기 (예: 'database.host')"""
        keys = key_path.split('.')
        value = self.config
        
        try:
            for key in keys:
                value = value[key]
            return value
        except (KeyError, TypeError):
            return default
    
    def set(self, key_path, value):
        """점 표기법으로 설정값 변경하기"""
        keys = key_path.split('.')
        config = self.config
        
        # 마지막 키 전까지 이동
        for key in keys[:-1]:
            if key not in config:
                config[key] = {}
            config = config[key]
        
        # 값 설정
        config[keys[-1]] = value
        self.save_config()
    
    def update_config(self, updates):
        """설정 일괄 업데이트"""
        def deep_update(base_dict, update_dict):
            for key, value in update_dict.items():
                if key in base_dict and isinstance(base_dict[key], dict) and isinstance(value, dict):
                    deep_update(base_dict[key], value)
                else:
                    base_dict[key] = value
        
        deep_update(self.config, updates)
        self.save_config()

# 설정 관리자 사용 예시
config_manager = ConfigManager("app_config.json")

# 설정값 조회
print("=== 현재 설정 ===")
print(f"앱 이름: {config_manager.get('app.name')}")
print(f"데이터베이스 호스트: {config_manager.get('database.host')}")
print(f"API 타임아웃: {config_manager.get('api.timeout')}초")
print(f"디버그 모드: {config_manager.get('app.debug')}")

# 설정값 변경
print("\n=== 설정 변경 ===")
config_manager.set('app.debug', True)
config_manager.set('database.host', '192.168.1.100')

# 여러 설정 한번에 업데이트
updates = {
    "app": {
        "version": "1.1.0"
    },
    "api": {
        "timeout": 60,
        "retries": 5
    },
    "new_feature": {
        "enabled": True,
        "config": {"option1": "value1"}
    }
}

config_manager.update_config(updates)

print("설정이 업데이트되었습니다.")
print(f"새로운 버전: {config_manager.get('app.version')}")
print(f"새로운 API 타임아웃: {config_manager.get('api.timeout')}초")
```

#### 2.6.3 로그 데이터 분석
```python
import json
from datetime import datetime, timedelta
from collections import Counter, defaultdict

# 로그 데이터 생성 (실제로는 로그 파일에서 읽어옴)
def generate_sample_logs():
    """샘플 로그 데이터 생성"""
    import random
    
    log_levels = ['INFO', 'WARNING', 'ERROR', 'DEBUG']
    modules = ['auth', 'database', 'api', 'cache', 'email']
    messages = {
        'INFO': ['User logged in', 'Request processed', 'Cache hit', 'Email sent'],
        'WARNING': ['Slow query detected', 'Cache miss', 'Retry attempt'],
        'ERROR': ['Database connection failed', 'Authentication failed', 'Email delivery failed'],
        'DEBUG': ['Variable state', 'Function call', 'Debug checkpoint']
    }
    
    logs = []
    base_time = datetime.now() - timedelta(hours=24)
    
    for i in range(100):
        level = random.choice(log_levels)
        module = random.choice(modules)
        message = random.choice(messages[level])
        
        log_entry = {
            "timestamp": (base_time + timedelta(minutes=random.randint(0, 1440))).isoformat(),
            "level": level,
            "module": module,
            "message": message,
            "user_id": random.randint(1000, 9999) if level in ['INFO', 'ERROR'] else None,
            "response_time": random.uniform(0.1, 5.0) if module == 'api' else None,
            "error_code": random.choice([400, 401, 403, 500, 502]) if level == 'ERROR' else None
        }
        logs.append(log_entry)
    
    return logs

# 로그 파일 생성
sample_logs = generate_sample_logs()

# JSONL 형식으로 저장 (각 줄이 JSON 객체)
with open('app_logs.jsonl', 'w', encoding='utf-8') as f:
    for log in sample_logs:
        f.write(json.dumps(log, ensure_ascii=False) + '\n')

print("샘플 로그 파일 'app_logs.jsonl'이 생성되었습니다.")

# 로그 분석 클래스
class LogAnalyzer:
    def __init__(self, log_file):
        self.logs = self.load_logs(log_file)
    
    def load_logs(self, log_file):
        """JSONL 파일에서 로그 로드"""
        logs = []
        try:
            with open(log_file, 'r', encoding='utf-8') as f:
                for line_num, line in enumerate(f, 1):
                    line = line.strip()
                    if line:
                        try:
                            log_entry = json.loads(line)
                            logs.append(log_entry)
                        except json.JSONDecodeError as e:
                            print(f"라인 {line_num}에서 JSON 파싱 오류: {e}")
        except FileNotFoundError:
            print(f"로그 파일 '{log_file}'을 찾을 수 없습니다.")
        
        return logs
    
    def analyze_by_level(self):
        """로그 레벨별 분석"""
        level_counts = Counter(log['level'] for log in self.logs)
        
        print("=== 로그 레벨별 분석 ===")
        total = sum(level_counts.values())
        for level, count in level_counts.most_common():
            percentage = (count / total) * 100
            print(f"{level:8}: {count:3}건 ({percentage:5.1f}%)")
        
        return level_counts
    
    def analyze_by_module(self):
        """모듈별 분석"""
        module_stats = defaultdict(lambda: {'total': 0, 'errors': 0})
        
        for log in self.logs:
            module = log['module']
            module_stats[module]['total'] += 1
            if log['level'] == 'ERROR':
                module_stats[module]['errors'] += 1
        
        print("\n=== 모듈별 분석 ===")
        for module, stats in sorted(module_stats.items()):
            error_rate = (stats['errors'] / stats['total']) * 100 if stats['total'] > 0 else 0
            print(f"{module:10}: {stats['total']:3}건 (오류율: {error_rate:5.1f}%)")
        
        return module_stats
    
    def analyze_errors(self):
        """에러 분석"""
        error_logs = [log for log in self.logs if log['level'] == 'ERROR']
        
        if not error_logs:
            print("\n=== 에러 없음 ===")
            return
        
        print(f"\n=== 에러 분석 (총 {len(error_logs)}건) ===")
        
        # 에러 코드별 분석
        error_codes = Counter(log.get('error_code') for log in error_logs if log.get('error_code'))
        if error_codes:
            print("에러 코드별:")
            for code, count in error_codes.most_common():
                print(f"  {code}: {count}건")
        
        # 에러 메시지별 분석
        error_messages = Counter(log['message'] for log in error_logs)
        print("\n에러 메시지별:")
        for message, count in error_messages.most_common():
            print(f"  {message}: {count}건")
    
    def analyze_performance(self):
        """성능 분석 (API 응답시간)"""
        api_logs = [log for log in self.logs if log.get('response_time') is not None]
        
        if not api_logs:
            print("\n=== 성능 데이터 없음 ===")
            return
        
        response_times = [log['response_time'] for log in api_logs]
        
        print(f"\n=== API 성능 분석 ({len(api_logs)}건) ===")
        print(f"평균 응답시간: {sum(response_times) / len(response_times):.2f}초")
        print(f"최소 응답시간: {min(response_times):.2f}초")
        print(f"최대 응답시간: {max(response_times):.2f}초")
        
        # 느린 요청 (3초 이상)
        slow_requests = [log for log in api_logs if log['response_time'] > 3.0]
        print(f"느린 요청 (3초 이상): {len(slow_requests)}건")
        
        if slow_requests:
            print("느린 요청 상세:")
            for log in slow_requests[:5]:  # 상위 5개만 표시
                print(f"  {log['timestamp']}: {log['response_time']:.2f}초 - {log['message']}")
    
    def export_summary(self, output_file):
        """분석 결과를 JSON으로 내보내기"""
        summary = {
            "analysis_timestamp": datetime.now().isoformat(),
            "total_logs": len(self.logs),
            "level_distribution": dict(Counter(log['level'] for log in self.logs)),
            "module_distribution": dict(Counter(log['module'] for log in self.logs)),
            "error_count": len([log for log in self.logs if log['level'] == 'ERROR']),
            "time_range": {
                "start": min(log['timestamp'] for log in self.logs) if self.logs else None,
                "end": max(log['timestamp'] for log in self.logs) if self.logs else None
            }
        }
        
        with open(output_file, 'w', encoding='utf-8') as f:
            json.dump(summary, f, ensure_ascii=False, indent=2)
        
        print(f"\n분석 결과가 '{output_file}'로 내보내졌습니다.")

# 로그 분석 실행
analyzer = LogAnalyzer('app_logs.jsonl')

if analyzer.logs:
    analyzer.analyze_by_level()
    analyzer.analyze_by_module()
    analyzer.analyze_errors()
    analyzer.analyze_performance()
    analyzer.export_summary('log_analysis_summary.json')
else:
    print("분석할 로그 데이터가 없습니다.")
```