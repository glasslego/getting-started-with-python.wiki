### **Dataclass란?**
Dataclass는 Python 3.7+에서 도입된 기능으로, **데이터를 저장하는 클래스를 간편하게 만들 수 있게** 해주는 데코레이터입니다.

### **왜 Dataclass를 사용할까?**

**일반 클래스의 문제점:**
```python
class Student:
    def __init__(self, name, age, grades):
        self.name = name
        self.age = age  
        self.grades = grades
    
    def __repr__(self):  # 출력 형식 정의
        return f"Student(name='{self.name}', age={self.age}, grades={self.grades})"
    
    def __eq__(self, other):  # 동등성 비교
        return (self.name == other.name and 
                self.age == other.age and 
                self.grades == other.grades)
```

**Dataclass로 간편하게:**
```python
@dataclass
class Student:
    name: str
    age: int
    grades: Dict[str, int]
    # __init__, __repr__, __eq__ 자동 생성!
```

### **주요 장점**

1. **보일러플레이트 코드 제거**: `__init__`, `__repr__`, `__eq__` 자동 생성
2. **타입 힌트 강제**: 명확한 데이터 구조 정의
3. **가독성 향상**: 클래스의 목적이 명확함
4. **JSON 호환성**: `asdict()`로 쉽게 딕셔너리 변환

### **핵심 기능들**

#### 1. **기본 기능**
```python
@dataclass
class Point:
    x: float
    y: float

point = Point(1.0, 2.0)
print(point)  # Point(x=1.0, y=2.0) - 자동 __repr__
```

#### 2. **기본값과 팩토리**
```python
@dataclass
class User:
    name: str
    created_at: datetime = field(default_factory=datetime.now)
    tags: List[str] = field(default_factory=list)  # 빈 리스트
```

#### 3. **고급 옵션**
```python
@dataclass(frozen=True, order=True)
class Score:
    subject: str
    points: int
    # frozen=True: 불변 객체
    # order=True: 비교 연산자 자동 생성
```

### **실제 활용 사례**

#### **1. API 응답 모델**
```python
@dataclass
class ApiResponse:
    status: str
    data: Dict
    message: Optional[str] = None
    
    @classmethod
    def from_json(cls, json_data):
        return cls(**json_data)
```

#### **2. 설정 클래스**
```python
@dataclass
class DatabaseConfig:
    host: str = "localhost"
    port: int = 5432
    username: str = ""
    password: str = field(repr=False)  # 비밀번호는 출력에서 숨김
```

#### **3. 데이터 처리**
```python
@dataclass
class LogEntry:
    timestamp: datetime
    level: str
    message: str
    
    def to_dict(self):
        return asdict(self)
```

### **언제 사용해야 할까?**

✅ **좋은 사용 사례:**
- 데이터 저장이 주목적인 클래스
- API 모델 클래스
- 설정 클래스
- DTO (Data Transfer Object)

❌ **피해야 할 경우:**
- 복잡한 비즈니스 로직이 많은 클래스
- 상태 변화가 복잡한 클래스
- 성능이 극도로 중요한 경우