
# Class Method vs Static Method

---

## 1️⃣ 기본 개념과 문법

```python
class Calculator:
    """계산기 클래스 - 3가지 메서드 타입 예시"""
    
    # 클래스 변수
    pi = 3.14159
    calculation_count = 0
    
    def __init__(self, name):
        self.name = name  # 인스턴스 변수
    
    # 1. Instance Method (인스턴스 메서드)
    def add(self, a, b):
        """인스턴스 메서드: self 매개변수 필요"""
        Calculator.calculation_count += 1
        result = a + b
        print(f"📱 {self.name}이(가) 계산: {a} + {b} = {result}")
        return result
    
    # 2. Class Method (클래스 메서드)
    @classmethod
    def multiply_by_pi(cls, radius):
        """클래스 메서드: cls 매개변수로 클래스 자체에 접근"""
        cls.calculation_count += 1
        result = cls.pi * radius * radius
        print(f"🏛️ 클래스 메서드로 원의 넓이 계산: π × {radius}² = {result:.2f}")
        return result
    
    # 3. Static Method (정적 메서드)
    @staticmethod
    def is_even(number):
        """정적 메서드: self나 cls 없이 독립적으로 실행"""
        result = number % 2 == 0
        print(f"🔧 정적 메서드로 짝수 판별: {number} → {'짝수' if result else '홀수'}")
        return result
    
    @classmethod
    def get_calculation_count(cls):
        """클래스 메서드: 클래스 변수에 접근"""
        return cls.calculation_count
    
    @staticmethod
    def factorial(n):
        """정적 메서드: 수학적 계산 (클래스와 무관)"""
        if n <= 1:
            return 1
        return n * Calculator.factorial(n - 1)
```

---

## 2️⃣ 기본 문법과 매개변수

```python
class MyClass:
    # Instance Method
    def instance_method(self):  # self 필수
        pass
    
    # Class Method  
    @classmethod
    def class_method(cls):      # cls 필수
        pass
    
    # Static Method
    @staticmethod
    def static_method():        # 매개변수 없음
        pass
```

---

## 3️⃣ 접근 권한

| 메서드 타입  | 인스턴스 변수 접근 | 클래스 변수 접근 | 다른 메서드 호출 |
|-------------|------------------|----------------|----------------|
| **Instance** | ✅ `self.변수` | ✅ `self.__class__.변수` | ✅ `self.메서드()` |
| **Class**    | ❌ 불가능 | ✅ `cls.변수` | ✅ `cls.메서드()` |
| **Static**   | ❌ 불가능 | ❌ 불가능 | ❌ 직접 호출만 |

---

## 4️⃣ 호출 방식

```python
obj = MyClass()

# Instance Method
obj.instance_method()         # 일반적인 방법
MyClass.instance_method(obj)  # 명시적 방법

# Class Method
MyClass.class_method()  # 권장
obj.class_method()      # 가능하지만 권장하지 않음

# Static Method
MyClass.static_method()  # 권장
obj.static_method()      # 가능
```

---

## 5️⃣ 언제 사용할까?

### 🔹 Instance Method
- 개별 객체의 데이터를 다룰 때
- 객체 상태를 변경할 때

```python
def deposit(self, amount):
    self.balance += amount
```

---

### 🔹 Class Method
- **대안 생성자**로 사용할 때
- 클래스 변수에 접근할 때

```python
@classmethod
def from_string(cls, data_string):
    return cls(processed_data)
```

---

### 🔹 Static Method
- 클래스와 관련 있지만 독립적인 유틸리티 함수
- 상태에 의존하지 않는 순수 함수

```python
@staticmethod
def validate_email(email):
    return "@" in email and "." in email
```

---

## 6️⃣ 실제 활용 패턴

```python
class User:
    total_users = 0
    
    def __init__(self, name, email):
        self.name = name
        self.email = email
        User.total_users += 1
    
    # Instance Method
    def update_email(self, new_email):
        self.email = new_email
    
    # Class Method
    @classmethod
    def from_json(cls, json_data):
        return cls(json_data['name'], json_data['email'])
    
    @classmethod
    def get_user_count(cls):
        return cls.total_users
    
    # Static Method
    @staticmethod
    def is_valid_email(email):
        return "@" in email
```

---

## 📌 핵심 포인트

- **Instance Method** → "이 객체로 뭔가 하기"
- **Class Method** → "이 클래스로 뭔가 만들기 / 관리하기"
- **Static Method** → "이 클래스 영역의 독립적인 도구"
