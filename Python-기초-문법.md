## 1. 변수와 자료형

### 1.1 변수 선언과 할당
```python
# 변수 선언 (타입 지정 없이)
name = "Alice"
age = 25
height = 165.5
is_student = True

# 다중 할당
x, y, z = 1, 2, 3
a = b = c = 10

# 변수명 규칙
valid_name = "good"      # 문자, 숫자, _ 사용 가능
_private = "private"     # _로 시작 가능
number123 = "good"       # 숫자 포함 가능
# 2invalid = "bad"       # 숫자로 시작 불가
# my-var = "bad"         # - 사용 불가
```

### 1.2 기본 자료형

#### 1.2.1 숫자형 (Numbers)
```python
# 정수 (int)
integer_num = 42
big_integer = 1234567890123456789  # 임의 크기 지원

# 실수 (float)
float_num = 3.14
scientific = 1.23e-4  # 과학적 표기법

# 복소수 (complex)
complex_num = 3 + 4j

# 진법 표현
binary = 0b1010      # 2진법 (10)
octal = 0o12         # 8진법 (10)
hexadecimal = 0xa    # 16진법 (10)

# 타입 확인
print(type(integer_num))  # <class 'int'>
print(isinstance(float_num, float))  # True
```

#### 1.2.2 문자열 (String)
```python
# 문자열 생성
single_quote = 'Hello'
double_quote = "World"
triple_quote = """여러 줄
문자열
가능"""

# 문자열 연산
greeting = "Hello" + " " + "World"  # 연결
repeat = "Ha" * 3                   # 반복: "HaHaHa"

# 문자열 인덱싱과 슬라이싱
text = "Python"
print(text[0])     # 'P' (첫 번째 문자)
print(text[-1])    # 'n' (마지막 문자)
print(text[0:3])   # 'Pyt' (0부터 2까지)
print(text[2:])    # 'thon' (2부터 끝까지)
print(text[:4])    # 'Pyth' (처음부터 3까지)
print(text[::2])   # 'Pto' (2칸씩 건너뛰기)

# 문자열 메서드
name = "  Alice Bob  "
print(name.strip())           # "Alice Bob" (공백 제거)
print(name.upper())           # "  ALICE BOB  "
print(name.lower())           # "  alice bob  "
print(name.replace("Alice", "Charlie"))  # "  Charlie Bob  "
print(name.split())           # ['Alice', 'Bob']
print("o" in "Hello")         # True (포함 여부)

# 문자열 포매팅
name = "Alice"
age = 25

# 1) % 포매팅 (구식)
print("이름: %s, 나이: %d" % (name, age))

# 2) .format() 메서드
print("이름: {}, 나이: {}".format(name, age))
print("이름: {name}, 나이: {age}".format(name=name, age=age))

# 3) f-string (Python 3.6+, 추천)
print(f"이름: {name}, 나이: {age}")
print(f"계산: {2 + 3}")
```

#### 1.2.3 불린형 (Boolean)
```python
# 불린값
is_true = True
is_false = False

# 불린 연산
print(True and False)  # False
print(True or False)   # True
print(not True)        # False

# 다른 타입의 불린 변환
print(bool(1))         # True
print(bool(0))         # False
print(bool(""))        # False (빈 문자열)
print(bool("hello"))   # True
print(bool([]))        # False (빈 리스트)
print(bool([1, 2]))    # True
```

### 1.3 컬렉션 자료형

#### 1.3.1 리스트 (List)
```python
# 리스트 생성
numbers = [1, 2, 3, 4, 5]
mixed = [1, "hello", 3.14, True]
empty_list = []
nested = [[1, 2], [3, 4], [5, 6]]

# 리스트 인덱싱과 슬라이싱
print(numbers[0])      # 1
print(numbers[-1])     # 5
print(numbers[1:4])    # [2, 3, 4]

# 리스트 메서드
fruits = ["apple", "banana"]
fruits.append("orange")           # 끝에 추가
fruits.insert(1, "grape")         # 특정 위치에 삽입
fruits.remove("banana")           # 값으로 제거
popped = fruits.pop()             # 마지막 요소 제거 후 반환
fruits.extend(["kiwi", "mango"])  # 여러 요소 추가

print(fruits)  # ['apple', 'grape', 'orange', 'kiwi', 'mango']
print(len(fruits))      # 길이
print(fruits.count("apple"))  # 개수 세기
print(fruits.index("grape"))  # 인덱스 찾기

# 리스트 정렬
numbers = [3, 1, 4, 1, 5]
numbers.sort()          # 원본 수정
print(numbers)          # [1, 1, 3, 4, 5]

numbers = [3, 1, 4, 1, 5]
sorted_nums = sorted(numbers)  # 새 리스트 반환
print(sorted_nums)      # [1, 1, 3, 4, 5]
print(numbers)          # [3, 1, 4, 1, 5] (원본 유지)

# 리스트 컴프리헨션
squares = [x**2 for x in range(5)]          # [0, 1, 4, 9, 16]
evens = [x for x in range(10) if x % 2 == 0]  # [0, 2, 4, 6, 8]
```

#### 1.3.2 튜플 (Tuple)
```python
# 튜플 생성 (불변)
coordinates = (10, 20)
single_tuple = (42,)  # 단일 요소 튜플은 쉼표 필요
empty_tuple = ()

# 튜플 언패킹
x, y = coordinates
print(f"x: {x}, y: {y}")  # x: 10, y: 20

# 튜플은 수정 불가
# coordinates[0] = 30  # TypeError 발생

# 튜플 메서드
numbers = (1, 2, 3, 2, 4, 2)
print(numbers.count(2))   # 3
print(numbers.index(3))   # 2
```

#### 1.3.3 딕셔너리 (Dictionary)
```python
# 딕셔너리 생성
person = {
    "name": "Alice",
    "age": 25,
    "city": "Seoul"
}

# 빈 딕셔너리
empty_dict = {}
# 또는
empty_dict = dict()

# 딕셔너리 접근과 수정
print(person["name"])        # "Alice"
print(person.get("age"))     # 25
print(person.get("height", "Unknown"))  # "Unknown" (기본값)

person["age"] = 26           # 수정
person["height"] = 165       # 추가
del person["city"]           # 삭제

# 딕셔너리 메서드
print(person.keys())         # dict_keys(['name', 'age', 'height'])
print(person.values())       # dict_values(['Alice', 26, 165])
print(person.items())        # dict_items([('name', 'Alice'), ('age', 26), ('height', 165)])

# 딕셔너리 순회
for key in person:
    print(f"{key}: {person[key]}")

for key, value in person.items():
    print(f"{key}: {value}")

# 딕셔너리 컴프리헨션
squares = {x: x**2 for x in range(5)}  # {0: 0, 1: 1, 2: 4, 3: 9, 4: 16}
```

#### 1.3.4 집합 (Set)
```python
# 집합 생성 (중복 제거, 순서 없음)
numbers = {1, 2, 3, 4, 5}
unique_chars = set("hello")  # {'h', 'e', 'l', 'o'}

# 집합 연산
set1 = {1, 2, 3, 4}
set2 = {3, 4, 5, 6}

print(set1 | set2)    # 합집합: {1, 2, 3, 4, 5, 6}
print(set1 & set2)    # 교집합: {3, 4}
print(set1 - set2)    # 차집합: {1, 2}
print(set1 ^ set2)    # 대칭차집합: {1, 2, 5, 6}

# 집합 메서드
fruits = {"apple", "banana"}
fruits.add("orange")         # 요소 추가
fruits.update(["grape", "kiwi"])  # 여러 요소 추가
fruits.remove("banana")      # 요소 제거 (없으면 에러)
fruits.discard("mango")      # 요소 제거 (없어도 에러 없음)

print("apple" in fruits)     # True (포함 여부)
```

### 1.4 타입 변환
```python
# 명시적 타입 변환
str_num = "123"
int_num = int(str_num)       # 123
float_num = float(str_num)   # 123.0

num = 42
str_from_num = str(num)      # "42"

# 리스트, 튜플, 집합 간 변환
list_data = [1, 2, 3, 2]
tuple_data = tuple(list_data)    # (1, 2, 3, 2)
set_data = set(list_data)        # {1, 2, 3}
back_to_list = list(set_data)    # [1, 2, 3]

# 문자열을 리스트로
chars = list("hello")            # ['h', 'e', 'l', 'l', 'o']
words = "apple,banana,orange".split(",")  # ['apple', 'banana', 'orange']
```

## 2. 조건문과 반복문

### 2.1 조건문 (if, elif, else)

#### 2.1.1 기본 if문
```python
age = 18

if age >= 18:
    print("성인입니다.")
else:
    print("미성년자입니다.")

# 다중 조건
score = 85

if score >= 90:
    grade = "A"
elif score >= 80:
    grade = "B"
elif score >= 70:
    grade = "C"
else:
    grade = "F"

print(f"점수: {score}, 등급: {grade}")
```

#### 2.1.2 비교 연산자
```python
x = 10
y = 20

print(x == y)    # False (같음)
print(x != y)    # True (다름)
print(x < y)     # True (작음)
print(x <= y)    # True (작거나 같음)
print(x > y)     # False (큼)
print(x >= y)    # False (크거나 같음)

# 체인 비교
age = 25
print(18 <= age <= 65)  # True
```

#### 2.1.3 논리 연산자
```python
age = 25
has_license = True

# and: 둘 다 True여야 True
if age >= 18 and has_license:
    print("운전 가능")

# or: 하나라도 True면 True
weekend = True
holiday = False
if weekend or holiday:
    print("쉬는 날")

# not: 반대
is_working = False
if not is_working:
    print("일하지 않는 중")
```

#### 2.1.4 멤버십 연산자
```python
fruits = ["apple", "banana", "orange"]

if "apple" in fruits:
    print("사과가 있습니다.")

if "grape" not in fruits:
    print("포도가 없습니다.")

# 문자열에서도 사용 가능
text = "Python Programming"
if "Python" in text:
    print("Python이 포함되어 있습니다.")
```

#### 2.1.5 삼항 연산자 (조건부 표현식)
```python
age = 20
status = "성인" if age >= 18 else "미성년자"
print(status)  # "성인"

# 함수 호출에서도 사용
def get_abs(x):
    return x if x >= 0 else -x

print(get_abs(-5))  # 5
```

### 2.2 반복문

#### 2.2.1 for 루프
```python
# 리스트 반복
fruits = ["apple", "banana", "orange"]
for fruit in fruits:
    print(f"과일: {fruit}")

# range() 함수 사용
for i in range(5):          # 0, 1, 2, 3, 4
    print(i)

for i in range(1, 6):       # 1, 2, 3, 4, 5
    print(i)

for i in range(0, 10, 2):   # 0, 2, 4, 6, 8
    print(i)

# enumerate() 사용 (인덱스와 값)
for index, fruit in enumerate(fruits):
    print(f"{index}: {fruit}")

# 딕셔너리 반복
person = {"name": "Alice", "age": 25, "city": "Seoul"}

for key in person:
    print(f"{key}: {person[key]}")

for key, value in person.items():
    print(f"{key}: {value}")

# zip() 함수 (여러 리스트 동시 반복)
names = ["Alice", "Bob", "Charlie"]
ages = [25, 30, 35]

for name, age in zip(names, ages):
    print(f"{name}: {age}세")
```

#### 2.2.2 while 루프
```python
# 기본 while문
count = 0
while count < 5:
    print(f"카운트: {count}")
    count += 1

# 무한 루프 (조건부 탈출)
while True:
    user_input = input("종료하려면 'quit' 입력: ")
    if user_input == "quit":
        break
    print(f"입력값: {user_input}")

# while-else
num = 5
while num > 0:
    print(num)
    num -= 1
else:
    print("카운트다운 완료!")  # break로 나가지 않으면 실행
```

#### 2.2.3 반복문 제어 (break, continue)
```python
# break: 루프 완전히 종료
for i in range(10):
    if i == 5:
        break
    print(i)  # 0, 1, 2, 3, 4

# continue: 현재 반복만 건너뛰고 다음 반복 계속
for i in range(10):
    if i % 2 == 0:  # 짝수면 건너뛰기
        continue
    print(i)  # 1, 3, 5, 7, 9

# 중첩 루프에서 break
for i in range(3):
    for j in range(3):
        if j == 1:
            break  # 안쪽 루프만 종료
        print(f"i: {i}, j: {j}")
```

#### 2.2.4 리스트 컴프리헨션 (고급)
```python
# 기본 형태
numbers = [1, 2, 3, 4, 5]
squares = [x**2 for x in numbers]
print(squares)  # [1, 4, 9, 16, 25]

# 조건부 컴프리헨션
evens = [x for x in range(10) if x % 2 == 0]
print(evens)  # [0, 2, 4, 6, 8]

# 중첩 루프
matrix = [[i*j for j in range(3)] for i in range(3)]
print(matrix)  # [[0, 0, 0], [0, 1, 2], [0, 2, 4]]

# 딕셔너리 컴프리헨션
word_lengths = {word: len(word) for word in ["apple", "banana", "orange"]}
print(word_lengths)  # {'apple': 5, 'banana': 6, 'orange': 6}

# 집합 컴프리헨션
unique_lengths = {len(word) for word in ["apple", "banana", "orange", "grape"]}
print(unique_lengths)  # {5, 6}
```

## 3. 함수

### 3.1 함수 정의와 호출

#### 3.1.1 기본 함수
```python
# 기본 함수 정의
def greet():
    print("안녕하세요!")

# 함수 호출
greet()  # "안녕하세요!"

# 매개변수가 있는 함수
def greet_person(name):
    print(f"안녕하세요, {name}님!")

greet_person("Alice")  # "안녕하세요, Alice님!"

# 반환값이 있는 함수
def add(a, b):
    return a + b

result = add(3, 5)
print(result)  # 8
```

#### 3.1.2 매개변수와 인수

##### 기본 매개변수
```python
def greet(name, greeting="안녕하세요"):
    return f"{greeting}, {name}님!"

print(greet("Alice"))              # "안녕하세요, Alice님!"
print(greet("Bob", "반갑습니다"))   # "반갑습니다, Bob님!"
```

##### 키워드 인수
```python
def introduce(name, age, city="서울"):
    return f"이름: {name}, 나이: {age}, 도시: {city}"

# 위치 인수
print(introduce("Alice", 25))

# 키워드 인수
print(introduce(age=30, name="Bob", city="부산"))

# 혼합 사용 (위치 인수가 먼저)
print(introduce("Charlie", age=35, city="대구"))
```

##### 가변 인수
```python
# *args: 여러 개의 위치 인수
def sum_all(*numbers):
    return sum(numbers)

print(sum_all(1, 2, 3, 4, 5))  # 15
print(sum_all(10, 20))         # 30

# **kwargs: 여러 개의 키워드 인수
def print_info(**info):
    for key, value in info.items():
        print(f"{key}: {value}")

print_info(name="Alice", age=25, city="서울")
# name: Alice
# age: 25
# city: 서울

# 혼합 사용
def flexible_func(required, *args, **kwargs):
    print(f"필수: {required}")
    print(f"추가 위치 인수: {args}")
    print(f"키워드 인수: {kwargs}")

flexible_func("필수값", 1, 2, 3, name="Alice", age=25)
```

### 3.2 함수의 고급 기능

#### 3.2.1 람다 함수
```python
# 람다 함수 (익명 함수)
square = lambda x: x**2
print(square(5))  # 25

# 여러 매개변수
add = lambda x, y: x + y
print(add(3, 4))  # 7

# 함수의 인수로 사용
numbers = [1, 2, 3, 4, 5]
squared = list(map(lambda x: x**2, numbers))
print(squared)  # [1, 4, 9, 16, 25]

evens = list(filter(lambda x: x % 2 == 0, numbers))
print(evens)  # [2, 4]
```

#### 3.2.2 내장 함수들
```python
numbers = [1, 2, 3, 4, 5]

# map(): 각 요소에 함수 적용
def square(x):
    return x**2

squared = list(map(square, numbers))
print(squared)  # [1, 4, 9, 16, 25]

# filter(): 조건을 만족하는 요소만 필터링
def is_even(x):
    return x % 2 == 0

evens = list(filter(is_even, numbers))
print(evens)  # [2, 4]

# reduce(): 누적 연산 (functools 모듈 필요)
from functools import reduce

def add(x, y):
    return x + y

total = reduce(add, numbers)
print(total)  # 15

# sorted(): 정렬
students = [("Alice", 85), ("Bob", 92), ("Charlie", 78)]
sorted_by_grade = sorted(students, key=lambda x: x[1], reverse=True)
print(sorted_by_grade)  # [('Bob', 92), ('Alice', 85), ('Charlie', 78)]
```

#### 3.2.3 함수의 스코프
```python
# 전역 변수
global_var = "전역 변수"

def function1():
    # 지역 변수
    local_var = "지역 변수"
    print(f"함수 내부: {global_var}")
    print(f"함수 내부: {local_var}")

function1()
# print(local_var)  # NameError: 함수 외부에서 지역 변수 접근 불가

# global 키워드
counter = 0

def increment():
    global counter  # 전역 변수 수정
    counter += 1

increment()
print(counter)  # 1

# nonlocal 키워드 (중첩 함수)
def outer():
    x = 10
    
    def inner():
        nonlocal x  # 외부 함수의 변수 수정
        x += 1
        return x
    
    return inner

func = outer()
print(func())  # 11
print(func())  # 12
```

#### 3.2.4 데코레이터 (기초)
```python
# 간단한 데코레이터
def my_decorator(func):
    def wrapper():
        print("함수 실행 전")
        func()
        print("함수 실행 후")
    return wrapper

@my_decorator
def say_hello():
    print("안녕하세요!")

say_hello()
# 함수 실행 전
# 안녕하세요!
# 함수 실행 후

# 인수가 있는 함수용 데코레이터
def timer_decorator(func):
    import time
    def wrapper(*args, **kwargs):
        start = time.time()
        result = func(*args, **kwargs)
        end = time.time()
        print(f"실행 시간: {end - start:.4f}초")
        return result
    return wrapper

@timer_decorator
def slow_function():
    import time
    time.sleep(1)
    return "완료"

result = slow_function()
```

## 4. 클래스와 객체지향

### 4.1 클래스 기초

#### 4.1.1 클래스 정의와 객체 생성
```python
# 기본 클래스 정의
class Person:
    # 클래스 변수 (모든 인스턴스가 공유)
    species = "Homo sapiens"
    
    # 생성자 메서드
    def __init__(self, name, age):
        # 인스턴스 변수
        self.name = name
        self.age = age
    
    # 인스턴스 메서드
    def introduce(self):
        return f"안녕하세요, 저는 {self.name}이고 {self.age}세입니다."
    
    def have_birthday(self):
        self.age += 1
        print(f"{self.name}의 나이가 {self.age}세가 되었습니다.")

# 객체 생성
person1 = Person("Alice", 25)
person2 = Person("Bob", 30)

# 메서드 호출
print(person1.introduce())  # "안녕하세요, 저는 Alice이고 25세입니다."
person1.have_birthday()     # "Alice의 나이가 26세가 되었습니다."

# 속성 접근
print(person1.name)         # "Alice"
print(person1.age)          # 26
print(Person.species)       # "Homo sapiens"
```

#### 4.1.2 클래스 메서드와 정적 메서드
```python
class MathUtils:
    pi = 3.14159
    
    def __init__(self, name):
        self.name = name
    
    # 인스턴스 메서드
    def instance_method(self):
        return f"{self.name}에서 호출됨"
    
    # 클래스 메서드
    @classmethod
    def circle_area(cls, radius):
        return cls.pi * radius ** 2
    
    # 정적 메서드
    @staticmethod
    def add(a, b):
        return a + b

# 사용 예시
math_obj = MathUtils("계산기")

# 인스턴스 메서드 (객체를 통해 호출)
print(math_obj.instance_method())

# 클래스 메서드 (클래스를 통해 호출)
print(MathUtils.circle_area(5))  # 78.53975

# 정적 메서드 (클래스나 객체 모두를 통해 호출 가능)
print(MathUtils.add(3, 4))       # 7
print(math_obj.add(3, 4))        # 7
```

### 4.2 상속

#### 4.2.1 기본 상속
```python
# 부모 클래스
class Animal:
    def __init__(self, name):
        self.name = name
    
    def speak(self):
        pass  # 추상 메서드 (자식 클래스에서 구현)
    
    def info(self):
        return f"이름: {self.name}"

# 자식 클래스
class Dog(Animal):
    def __init__(self, name, breed):
        super().__init__(name)  # 부모 클래스 생성자 호출
        self.breed = breed
    
    def speak(self):  # 메서드 오버라이딩
        return "멍멍!"
    
    def fetch(self):  # 자식 클래스만의 메서드
        return f"{self.name}이 공을 가져왔습니다."

class Cat(Animal):
    def speak(self):
        return "야옹!"
    
    def climb(self):
        return f"{self.name}이 나무에 올라갔습니다."

# 사용 예시
dog = Dog("바둑이", "진돗개")
cat = Cat("나비")

print(dog.info())    # "이름: 바둑이"
print(dog.speak())   # "멍멍!"
print(dog.fetch())   # "바둑이이 공을 가져왔습니다."

print(cat.info())    # "이름: 나비"
print(cat.speak())   # "야옹!"
print(cat.climb())   # "나비이 나무에 올라갔습니다."

# 다형성
animals = [dog, cat]
for animal in animals:
    print(f"{animal.name}: {animal.speak()}")
```

#### 4.2.2 다중 상속
```python
class Flyable:
    def fly(self):
        return "날고 있습니다."

class Swimmable:
    def swim(self):
        return "수영하고 있습니다."

class Duck(Animal, Flyable, Swimmable):
    def speak(self):
        return "꽥꽥!"

duck = Duck("도날드")
print(duck.speak())  # "꽥꽥!
```

# Python 기본 문법 완전 정리

## 1. 변수와 자료형

### 1.1 변수 선언과 할당
```python
# 변수 선언 (타입 지정 없이)
name = "Alice"
age = 25
height = 165.5
is_student = True

# 다중 할당
x, y, z = 1, 2, 3
a = b = c = 10

# 변수명 규칙
valid_name = "good"      # 문자, 숫자, _ 사용 가능
_private = "private"     # _로 시작 가능
number123 = "good"       # 숫자 포함 가능
# 2invalid = "bad"       # 숫자로 시작 불가
# my-var = "bad"         # - 사용 불가
```

### 1.2 기본 자료형

#### 1.2.1 숫자형 (Numbers)
```python
# 정수 (int)
integer_num = 42
big_integer = 1234567890123456789  # 임의 크기 지원

# 실수 (float)
float_num = 3.14
scientific = 1.23e-4  # 과학적 표기법

# 복소수 (complex)
complex_num = 3 + 4j

# 진법 표현
binary = 0b1010      # 2진법 (10)
octal = 0o12         # 8진법 (10)
hexadecimal = 0xa    # 16진법 (10)

# 타입 확인
print(type(integer_num))  # <class 'int'>
print(isinstance(float_num, float))  # True
```

#### 1.2.2 문자열 (String)
```python
# 문자열 생성
single_quote = 'Hello'
double_quote = "World"
triple_quote = """여러 줄
문자열
가능"""

# 문자열 연산
greeting = "Hello" + " " + "World"  # 연결
repeat = "Ha" * 3                   # 반복: "HaHaHa"

# 문자열 인덱싱과 슬라이싱
text = "Python"
print(text[0])     # 'P' (첫 번째 문자)
print(text[-1])    # 'n' (마지막 문자)
print(text[0:3])   # 'Pyt' (0부터 2까지)
print(text[2:])    # 'thon' (2부터 끝까지)
print(text[:4])    # 'Pyth' (처음부터 3까지)
print(text[::2])   # 'Pto' (2칸씩 건너뛰기)

# 문자열 메서드
name = "  Alice Bob  "
print(name.strip())           # "Alice Bob" (공백 제거)
print(name.upper())           # "  ALICE BOB  "
print(name.lower())           # "  alice bob  "
print(name.replace("Alice", "Charlie"))  # "  Charlie Bob  "
print(name.split())           # ['Alice', 'Bob']
print("o" in "Hello")         # True (포함 여부)

# 문자열 포매팅
name = "Alice"
age = 25

# 1) % 포매팅 (구식)
print("이름: %s, 나이: %d" % (name, age))

# 2) .format() 메서드
print("이름: {}, 나이: {}".format(name, age))
print("이름: {name}, 나이: {age}".format(name=name, age=age))

# 3) f-string (Python 3.6+, 추천)
print(f"이름: {name}, 나이: {age}")
print(f"계산: {2 + 3}")
```

#### 1.2.3 불린형 (Boolean)
```python
# 불린값
is_true = True
is_false = False

# 불린 연산
print(True and False)  # False
print(True or False)   # True
print(not True)        # False

# 다른 타입의 불린 변환
print(bool(1))         # True
print(bool(0))         # False
print(bool(""))        # False (빈 문자열)
print(bool("hello"))   # True
print(bool([]))        # False (빈 리스트)
print(bool([1, 2]))    # True
```

### 1.3 컬렉션 자료형

#### 1.3.1 리스트 (List)
```python
# 리스트 생성
numbers = [1, 2, 3, 4, 5]
mixed = [1, "hello", 3.14, True]
empty_list = []
nested = [[1, 2], [3, 4], [5, 6]]

# 리스트 인덱싱과 슬라이싱
print(numbers[0])      # 1
print(numbers[-1])     # 5
print(numbers[1:4])    # [2, 3, 4]

# 리스트 메서드
fruits = ["apple", "banana"]
fruits.append("orange")           # 끝에 추가
fruits.insert(1, "grape")         # 특정 위치에 삽입
fruits.remove("banana")           # 값으로 제거
popped = fruits.pop()             # 마지막 요소 제거 후 반환
fruits.extend(["kiwi", "mango"])  # 여러 요소 추가

print(fruits)  # ['apple', 'grape', 'orange', 'kiwi', 'mango']
print(len(fruits))      # 길이
print(fruits.count("apple"))  # 개수 세기
print(fruits.index("grape"))  # 인덱스 찾기

# 리스트 정렬
numbers = [3, 1, 4, 1, 5]
numbers.sort()          # 원본 수정
print(numbers)          # [1, 1, 3, 4, 5]

numbers = [3, 1, 4, 1, 5]
sorted_nums = sorted(numbers)  # 새 리스트 반환
print(sorted_nums)      # [1, 1, 3, 4, 5]
print(numbers)          # [3, 1, 4, 1, 5] (원본 유지)

# 리스트 컴프리헨션
squares = [x**2 for x in range(5)]          # [0, 1, 4, 9, 16]
evens = [x for x in range(10) if x % 2 == 0]  # [0, 2, 4, 6, 8]
```

#### 1.3.2 튜플 (Tuple)
```python
# 튜플 생성 (불변)
coordinates = (10, 20)
single_tuple = (42,)  # 단일 요소 튜플은 쉼표 필요
empty_tuple = ()

# 튜플 언패킹
x, y = coordinates
print(f"x: {x}, y: {y}")  # x: 10, y: 20

# 튜플은 수정 불가
# coordinates[0] = 30  # TypeError 발생

# 튜플 메서드
numbers = (1, 2, 3, 2, 4, 2)
print(numbers.count(2))   # 3
print(numbers.index(3))   # 2
```

#### 1.3.3 딕셔너리 (Dictionary)
```python
# 딕셔너리 생성
person = {
    "name": "Alice",
    "age": 25,
    "city": "Seoul"
}

# 빈 딕셔너리
empty_dict = {}
# 또는
empty_dict = dict()

# 딕셔너리 접근과 수정
print(person["name"])        # "Alice"
print(person.get("age"))     # 25
print(person.get("height", "Unknown"))  # "Unknown" (기본값)

person["age"] = 26           # 수정
person["height"] = 165       # 추가
del person["city"]           # 삭제

# 딕셔너리 메서드
print(person.keys())         # dict_keys(['name', 'age', 'height'])
print(person.values())       # dict_values(['Alice', 26, 165])
print(person.items())        # dict_items([('name', 'Alice'), ('age', 26), ('height', 165)])

# 딕셔너리 순회
for key in person:
    print(f"{key}: {person[key]}")

for key, value in person.items():
    print(f"{key}: {value}")

# 딕셔너리 컴프리헨션
squares = {x: x**2 for x in range(5)}  # {0: 0, 1: 1, 2: 4, 3: 9, 4: 16}
```

#### 1.3.4 집합 (Set)
```python
# 집합 생성 (중복 제거, 순서 없음)
numbers = {1, 2, 3, 4, 5}
unique_chars = set("hello")  # {'h', 'e', 'l', 'o'}

# 집합 연산
set1 = {1, 2, 3, 4}
set2 = {3, 4, 5, 6}

print(set1 | set2)    # 합집합: {1, 2, 3, 4, 5, 6}
print(set1 & set2)    # 교집합: {3, 4}
print(set1 - set2)    # 차집합: {1, 2}
print(set1 ^ set2)    # 대칭차집합: {1, 2, 5, 6}

# 집합 메서드
fruits = {"apple", "banana"}
fruits.add("orange")         # 요소 추가
fruits.update(["grape", "kiwi"])  # 여러 요소 추가
fruits.remove("banana")      # 요소 제거 (없으면 에러)
fruits.discard("mango")      # 요소 제거 (없어도 에러 없음)

print("apple" in fruits)     # True (포함 여부)
```

### 1.4 타입 변환
```python
# 명시적 타입 변환
str_num = "123"
int_num = int(str_num)       # 123
float_num = float(str_num)   # 123.0

num = 42
str_from_num = str(num)      # "42"

# 리스트, 튜플, 집합 간 변환
list_data = [1, 2, 3, 2]
tuple_data = tuple(list_data)    # (1, 2, 3, 2)
set_data = set(list_data)        # {1, 2, 3}
back_to_list = list(set_data)    # [1, 2, 3]

# 문자열을 리스트로
chars = list("hello")            # ['h', 'e', 'l', 'l', 'o']
words = "apple,banana,orange".split(",")  # ['apple', 'banana', 'orange']
```

## 2. 조건문과 반복문

### 2.1 조건문 (if, elif, else)

#### 2.1.1 기본 if문
```python
age = 18

if age >= 18:
    print("성인입니다.")
else:
    print("미성년자입니다.")

# 다중 조건
score = 85

if score >= 90:
    grade = "A"
elif score >= 80:
    grade = "B"
elif score >= 70:
    grade = "C"
else:
    grade = "F"

print(f"점수: {score}, 등급: {grade}")
```

#### 2.1.2 비교 연산자
```python
x = 10
y = 20

print(x == y)    # False (같음)
print(x != y)    # True (다름)
print(x < y)     # True (작음)
print(x <= y)    # True (작거나 같음)
print(x > y)     # False (큼)
print(x >= y)    # False (크거나 같음)

# 체인 비교
age = 25
print(18 <= age <= 65)  # True
```

#### 2.1.3 논리 연산자
```python
age = 25
has_license = True

# and: 둘 다 True여야 True
if age >= 18 and has_license:
    print("운전 가능")

# or: 하나라도 True면 True
weekend = True
holiday = False
if weekend or holiday:
    print("쉬는 날")

# not: 반대
is_working = False
if not is_working:
    print("일하지 않는 중")
```

#### 2.1.4 멤버십 연산자
```python
fruits = ["apple", "banana", "orange"]

if "apple" in fruits:
    print("사과가 있습니다.")

if "grape" not in fruits:
    print("포도가 없습니다.")

# 문자열에서도 사용 가능
text = "Python Programming"
if "Python" in text:
    print("Python이 포함되어 있습니다.")
```

#### 2.1.5 삼항 연산자 (조건부 표현식)
```python
age = 20
status = "성인" if age >= 18 else "미성년자"
print(status)  # "성인"

# 함수 호출에서도 사용
def get_abs(x):
    return x if x >= 0 else -x

print(get_abs(-5))  # 5
```

### 2.2 반복문

#### 2.2.1 for 루프
```python
# 리스트 반복
fruits = ["apple", "banana", "orange"]
for fruit in fruits:
    print(f"과일: {fruit}")

# range() 함수 사용
for i in range(5):          # 0, 1, 2, 3, 4
    print(i)

for i in range(1, 6):       # 1, 2, 3, 4, 5
    print(i)

for i in range(0, 10, 2):   # 0, 2, 4, 6, 8
    print(i)

# enumerate() 사용 (인덱스와 값)
for index, fruit in enumerate(fruits):
    print(f"{index}: {fruit}")

# 딕셔너리 반복
person = {"name": "Alice", "age": 25, "city": "Seoul"}

for key in person:
    print(f"{key}: {person[key]}")

for key, value in person.items():
    print(f"{key}: {value}")

# zip() 함수 (여러 리스트 동시 반복)
names = ["Alice", "Bob", "Charlie"]
ages = [25, 30, 35]

for name, age in zip(names, ages):
    print(f"{name}: {age}세")
```

#### 2.2.2 while 루프
```python
# 기본 while문
count = 0
while count < 5:
    print(f"카운트: {count}")
    count += 1

# 무한 루프 (조건부 탈출)
while True:
    user_input = input("종료하려면 'quit' 입력: ")
    if user_input == "quit":
        break
    print(f"입력값: {user_input}")

# while-else
num = 5
while num > 0:
    print(num)
    num -= 1
else:
    print("카운트다운 완료!")  # break로 나가지 않으면 실행
```

#### 2.2.3 반복문 제어 (break, continue)
```python
# break: 루프 완전히 종료
for i in range(10):
    if i == 5:
        break
    print(i)  # 0, 1, 2, 3, 4

# continue: 현재 반복만 건너뛰고 다음 반복 계속
for i in range(10):
    if i % 2 == 0:  # 짝수면 건너뛰기
        continue
    print(i)  # 1, 3, 5, 7, 9

# 중첩 루프에서 break
for i in range(3):
    for j in range(3):
        if j == 1:
            break  # 안쪽 루프만 종료
        print(f"i: {i}, j: {j}")
```

#### 2.2.4 리스트 컴프리헨션 (고급)
```python
# 기본 형태
numbers = [1, 2, 3, 4, 5]
squares = [x**2 for x in numbers]
print(squares)  # [1, 4, 9, 16, 25]

# 조건부 컴프리헨션
evens = [x for x in range(10) if x % 2 == 0]
print(evens)  # [0, 2, 4, 6, 8]

# 중첩 루프
matrix = [[i*j for j in range(3)] for i in range(3)]
print(matrix)  # [[0, 0, 0], [0, 1, 2], [0, 2, 4]]

# 딕셔너리 컴프리헨션
word_lengths = {word: len(word) for word in ["apple", "banana", "orange"]}
print(word_lengths)  # {'apple': 5, 'banana': 6, 'orange': 6}

# 집합 컴프리헨션
unique_lengths = {len(word) for word in ["apple", "banana", "orange", "grape"]}
print(unique_lengths)  # {5, 6}
```

## 3. 함수

### 3.1 함수 정의와 호출

#### 3.1.1 기본 함수
```python
# 기본 함수 정의
def greet():
    print("안녕하세요!")

# 함수 호출
greet()  # "안녕하세요!"

# 매개변수가 있는 함수
def greet_person(name):
    print(f"안녕하세요, {name}님!")

greet_person("Alice")  # "안녕하세요, Alice님!"

# 반환값이 있는 함수
def add(a, b):
    return a + b

result = add(3, 5)
print(result)  # 8
```

#### 3.1.2 매개변수와 인수

##### 기본 매개변수
```python
def greet(name, greeting="안녕하세요"):
    return f"{greeting}, {name}님!"

print(greet("Alice"))              # "안녕하세요, Alice님!"
print(greet("Bob", "반갑습니다"))   # "반갑습니다, Bob님!"
```

##### 키워드 인수
```python
def introduce(name, age, city="서울"):
    return f"이름: {name}, 나이: {age}, 도시: {city}"

# 위치 인수
print(introduce("Alice", 25))

# 키워드 인수
print(introduce(age=30, name="Bob", city="부산"))

# 혼합 사용 (위치 인수가 먼저)
print(introduce("Charlie", age=35, city="대구"))
```

##### 가변 인수
```python
# *args: 여러 개의 위치 인수
def sum_all(*numbers):
    return sum(numbers)

print(sum_all(1, 2, 3, 4, 5))  # 15
print(sum_all(10, 20))         # 30

# **kwargs: 여러 개의 키워드 인수
def print_info(**info):
    for key, value in info.items():
        print(f"{key}: {value}")

print_info(name="Alice", age=25, city="서울")
# name: Alice
# age: 25
# city: 서울

# 혼합 사용
def flexible_func(required, *args, **kwargs):
    print(f"필수: {required}")
    print(f"추가 위치 인수: {args}")
    print(f"키워드 인수: {kwargs}")

flexible_func("필수값", 1, 2, 3, name="Alice", age=25)
```

### 3.2 함수의 고급 기능

#### 3.2.1 람다 함수
```python
# 람다 함수 (익명 함수)
square = lambda x: x**2
print(square(5))  # 25

# 여러 매개변수
add = lambda x, y: x + y
print(add(3, 4))  # 7

# 함수의 인수로 사용
numbers = [1, 2, 3, 4, 5]
squared = list(map(lambda x: x**2, numbers))
print(squared)  # [1, 4, 9, 16, 25]

evens = list(filter(lambda x: x % 2 == 0, numbers))
print(evens)  # [2, 4]
```

#### 3.2.2 내장 함수들
```python
numbers = [1, 2, 3, 4, 5]

# map(): 각 요소에 함수 적용
def square(x):
    return x**2

squared = list(map(square, numbers))
print(squared)  # [1, 4, 9, 16, 25]

# filter(): 조건을 만족하는 요소만 필터링
def is_even(x):
    return x % 2 == 0

evens = list(filter(is_even, numbers))
print(evens)  # [2, 4]

# reduce(): 누적 연산 (functools 모듈 필요)
from functools import reduce

def add(x, y):
    return x + y

total = reduce(add, numbers)
print(total)  # 15

# sorted(): 정렬
students = [("Alice", 85), ("Bob", 92), ("Charlie", 78)]
sorted_by_grade = sorted(students, key=lambda x: x[1], reverse=True)
print(sorted_by_grade)  # [('Bob', 92), ('Alice', 85), ('Charlie', 78)]
```

#### 3.2.3 함수의 스코프
```python
# 전역 변수
global_var = "전역 변수"

def function1():
    # 지역 변수
    local_var = "지역 변수"
    print(f"함수 내부: {global_var}")
    print(f"함수 내부: {local_var}")

function1()
# print(local_var)  # NameError: 함수 외부에서 지역 변수 접근 불가

# global 키워드
counter = 0

def increment():
    global counter  # 전역 변수 수정
    counter += 1

increment()
print(counter)  # 1

# nonlocal 키워드 (중첩 함수)
def outer():
    x = 10
    
    def inner():
        nonlocal x  # 외부 함수의 변수 수정
        x += 1
        return x
    
    return inner

func = outer()
print(func())  # 11
print(func())  # 12
```

#### 3.2.4 데코레이터 (기초)
```python
# 간단한 데코레이터
def my_decorator(func):
    def wrapper():
        print("함수 실행 전")
        func()
        print("함수 실행 후")
    return wrapper

@my_decorator
def say_hello():
    print("안녕하세요!")

say_hello()
# 함수 실행 전
# 안녕하세요!
# 함수 실행 후

# 인수가 있는 함수용 데코레이터
def timer_decorator(func):
    import time
    def wrapper(*args, **kwargs):
        start = time.time()
        result = func(*args, **kwargs)
        end = time.time()
        print(f"실행 시간: {end - start:.4f}초")
        return result
    return wrapper

@timer_decorator
def slow_function():
    import time
    time.sleep(1)
    return "완료"

result = slow_function()
```

## 4. 클래스와 객체지향

### 4.1 클래스 기초

#### 4.1.1 클래스 정의와 객체 생성
```python
# 기본 클래스 정의
class Person:
    # 클래스 변수 (모든 인스턴스가 공유)
    species = "Homo sapiens"
    
    # 생성자 메서드
    def __init__(self, name, age):
        # 인스턴스 변수
        self.name = name
        self.age = age
    
    # 인스턴스 메서드
    def introduce(self):
        return f"안녕하세요, 저는 {self.name}이고 {self.age}세입니다."
    
    def have_birthday(self):
        self.age += 1
        print(f"{self.name}의 나이가 {self.age}세가 되었습니다.")

# 객체 생성
person1 = Person("Alice", 25)
person2 = Person("Bob", 30)

# 메서드 호출
print(person1.introduce())  # "안녕하세요, 저는 Alice이고 25세입니다."
person1.have_birthday()     # "Alice의 나이가 26세가 되었습니다."

# 속성 접근
print(person1.name)         # "Alice"
print(person1.age)          # 26
print(Person.species)       # "Homo sapiens"
```

#### 4.1.2 클래스 메서드와 정적 메서드
```python
class MathUtils:
    pi = 3.14159
    
    def __init__(self, name):
        self.name = name
    
    # 인스턴스 메서드
    def instance_method(self):
        return f"{self.name}에서 호출됨"
    
    # 클래스 메서드
    @classmethod
    def circle_area(cls, radius):
        return cls.pi * radius ** 2
    
    # 정적 메서드
    @staticmethod
    def add(a, b):
        return a + b

# 사용 예시
math_obj = MathUtils("계산기")

# 인스턴스 메서드 (객체를 통해 호출)
print(math_obj.instance_method())

# 클래스 메서드 (클래스를 통해 호출)
print(MathUtils.circle_area(5))  # 78.53975

# 정적 메서드 (클래스나 객체 모두를 통해 호출 가능)
print(MathUtils.add(3, 4))       # 7
print(math_obj.add(3, 4))        # 7
```

### 4.2 상속

#### 4.2.1 기본 상속
```python
# 부모 클래스
class Animal:
    def __init__(self, name):
        self.name = name
    
    def speak(self):
        pass  # 추상 메서드 (자식 클래스에서 구현)
    
    def info(self):
        return f"이름: {self.name}"

# 자식 클래스
class Dog(Animal):
    def __init__(self, name, breed):
        super().__init__(name)  # 부모 클래스 생성자 호출
        self.breed = breed
    
    def speak(self):  # 메서드 오버라이딩
        return "멍멍!"
    
    def fetch(self):  # 자식 클래스만의 메서드
        return f"{self.name}이 공을 가져왔습니다."

class Cat(Animal):
    def speak(self):
        return "야옹!"
    
    def climb(self):
        return f"{self.name}이 나무에 올라갔습니다."

# 사용 예시
dog = Dog("바둑이", "진돗개")
cat = Cat("나비")

print(dog.info())    # "이름: 바둑이"
print(dog.speak())   # "멍멍!"
print(dog.fetch())   # "바둑이이 공을 가져왔습니다."

print(cat.info())    # "이름: 나비"
print(cat.speak())   # "야옹!"
print(cat.climb())   # "나비이 나무에 올라갔습니다."

# 다형성
animals = [dog, cat]
for animal in animals:
    print(f"{animal.name}: {animal.speak()}")
```

#### 4.2.2 다중 상속
```python
class Flyable:
    def fly(self):
        return "날고 있습니다."

class Swimmable:
    def swim(self):
        return "수영하고 있습니다."

class Duck(Animal, Flyable, Swimmable):
    def speak(self):
        return "꽥꽥!"

duck = Duck("도날드")
print(duck.speak())  # "꽥꽥!"
print(duck.fly())    # "날고 있습니다."
print(duck.swim())   # "수영하고 있습니다."

# MRO (Method Resolution Order) 확인
print(Duck.__mro__)  # 메서드 검색 순서
```

### 4.3 캡슐화

#### 4.3.1 접근 제어자
```python
class BankAccount:
    def __init__(self, owner, initial_balance=0):
        self.owner = owner              # public
        self._balance = initial_balance # protected (관례상 비공개)
        self.__account_number = self._generate_account_number()  # private
    
    def _generate_account_number(self):  # protected 메서드
        import random
        return f"ACC{random.randint(100000, 999999)}"
    
    def __validate_amount(self, amount):  # private 메서드
        return amount > 0
    
    # 잔액 조회 (getter)
    def get_balance(self):
        return self._balance
    
    # 입금
    def deposit(self, amount):
        if self.__validate_amount(amount):
            self._balance += amount
            return True
        return False
    
    # 출금
    def withdraw(self, amount):
        if self.__validate_amount(amount) and amount <= self._balance:
            self._balance -= amount
            return True
        return False
    
    def get_account_info(self):
        return f"계좌주: {self.owner}, 계좌번호: {self.__account_number}"

# 사용 예시
account = BankAccount("Alice", 1000)

print(account.owner)           # "Alice" (public 접근 가능)
print(account.get_balance())   # 1000

account.deposit(500)
print(account.get_balance())   # 1500

# print(account.__account_number)  # AttributeError (private 접근 불가)
# 하지만 name mangling으로 접근 가능 (권장하지 않음)
print(account._BankAccount__account_number)  # 실제 계좌번호
```

#### 4.3.2 프로퍼티 (Property)
```python
class Temperature:
    def __init__(self):
        self._celsius = 0
    
    # getter
    @property
    def celsius(self):
        return self._celsius
    
    # setter
    @celsius.setter
    def celsius(self, value):
        if value < -273.15:
            raise ValueError("절대영도보다 낮을 수 없습니다.")
        self._celsius = value
    
    # 계산된 속성
    @property
    def fahrenheit(self):
        return (self._celsius * 9/5) + 32
    
    @fahrenheit.setter
    def fahrenheit(self, value):
        self._celsius = (value - 32) * 5/9
    
    @property
    def kelvin(self):
        return self._celsius + 273.15

# 사용 예시
temp = Temperature()
temp.celsius = 25
print(f"섭씨: {temp.celsius}°C")      # 25°C
print(f"화씨: {temp.fahrenheit}°F")   # 77.0°F
print(f"켈빈: {temp.kelvin}K")        # 298.15K

temp.fahrenheit = 100
print(f"섭씨: {temp.celsius}°C")      # 37.77777777777778°C
```

### 4.4 특수 메서드 (매직 메서드)
```python
class Vector:
    def __init__(self, x, y):
        self.x = x
        self.y = y
    
    # 문자열 표현
    def __str__(self):
        return f"Vector({self.x}, {self.y})"
    
    def __repr__(self):
        return f"Vector({self.x}, {self.y})"
    
    # 연산자 오버로딩
    def __add__(self, other):
        return Vector(self.x + other.x, self.y + other.y)
    
    def __sub__(self, other):
        return Vector(self.x - other.x, self.y - other.y)
    
    def __mul__(self, scalar):
        return Vector(self.x * scalar, self.y * scalar)
    
    # 비교 연산자
    def __eq__(self, other):
        return self.x == other.x and self.y == other.y
    
    def __lt__(self, other):
        return self.magnitude() < other.magnitude()
    
    # 길이 반환
    def __len__(self):
        return int(self.magnitude())
    
    # 인덱싱 지원
    def __getitem__(self, index):
        if index == 0:
            return self.x
        elif index == 1:
            return self.y
        else:
            raise IndexError("벡터는 0, 1 인덱스만 지원합니다.")
    
    def magnitude(self):
        return (self.x**2 + self.y**2)**0.5

# 사용 예시
v1 = Vector(3, 4)
v2 = Vector(1, 2)

print(v1)           # Vector(3, 4)
print(v1 + v2)      # Vector(4, 6)
print(v1 - v2)      # Vector(2, 2)
print(v1 * 2)       # Vector(6, 8)
print(v1 == v2)     # False
print(len(v1))      # 5
print(v1[0], v1[1]) # 3 4
```

## 5. 모듈과 패키지

### 5.1 모듈

#### 5.1.1 모듈 생성과 import
```python
# math_utils.py 파일 생성
def add(a, b):
    """두 수를 더합니다."""
    return a + b

def multiply(a, b):
    """두 수를 곱합니다."""
    return a * b

PI = 3.14159

class Calculator:
    def __init__(self):
        self.history = []
    
    def calculate(self, operation, a, b):
        if operation == "add":
            result = add(a, b)
        elif operation == "multiply":
            result = multiply(a, b)
        else:
            result = None
        
        self.history.append(f"{operation}({a}, {b}) = {result}")
        return result

# 실행될 때만 동작하는 코드
if __name__ == "__main__":
    print("math_utils 모듈이 직접 실행되었습니다.")
    print(f"PI 값: {PI}")
```

```python
# main.py 파일에서 모듈 사용

# 1. 전체 모듈 import
import math_utils
result = math_utils.add(3, 4)
print(result)  # 7

# 2. 특정 함수만 import
from math_utils import add, PI
result = add(5, 6)
print(f"결과: {result}, PI: {PI}")

# 3. 별칭 사용
import math_utils as math
result = math.multiply(3, 4)

# 4. 모든 것을 import (권장하지 않음)
from math_utils import *
calc = Calculator()
print(calc.calculate("add", 10, 20))
```

#### 5.1.2 내장 모듈 사용
```python
# datetime 모듈
import datetime
from datetime import datetime, timedelta

now = datetime.now()
print(f"현재 시간: {now}")

tomorrow = now + timedelta(days=1)
print(f"내일: {tomorrow}")

# random 모듈
import random

print(random.randint(1, 10))      # 1~10 사이 정수
print(random.choice([1, 2, 3, 4, 5]))  # 리스트에서 랜덤 선택
print(random.random())            # 0~1 사이 실수

# os 모듈
import os

print(os.getcwd())                # 현재 작업 디렉토리
print(os.listdir('.'))            # 현재 디렉토리 파일 목록

# sys 모듈
import sys

print(sys.version)                # Python 버전
print(sys.path)                   # 모듈 검색 경로

# math 모듈
import math

print(math.sqrt(16))              # 4.0
print(math.pi)                    # 3.141592653589793
print(math.ceil(4.3))             # 5 (올림)
print(math.floor(4.7))            # 4 (내림)

# json 모듈
import json

data = {"name": "Alice", "age": 25}
json_string = json.dumps(data)    # 딕셔너리를 JSON 문자열로
print(json_string)                # {"name": "Alice", "age": 25}

parsed_data = json.loads(json_string)  # JSON 문자열을 딕셔너리로
print(parsed_data)                # {'name': 'Alice', 'age': 25}
```

### 5.2 패키지

#### 5.2.1 패키지 구조 생성
```
my_package/
    __init__.py
    math_operations/
        __init__.py
        basic.py
        advanced.py
    string_operations/
        __init__.py
        formatting.py
        validation.py
```

```python
# my_package/__init__.py
"""
수학과 문자열 연산을 위한 패키지
"""
__version__ = "1.0.0"
__author__ = "Your Name"

# 패키지 수준에서 import할 수 있는 것들
from .math_operations.basic import add, subtract
from .string_operations.formatting import capitalize_words

# my_package/math_operations/__init__.py
from .basic import add, subtract, multiply, divide
from .advanced import power, sqrt

# my_package/math_operations/basic.py
def add(a, b):
    return a + b

def subtract(a, b):
    return a - b

def multiply(a, b):
    return a * b

def divide(a, b):
    if b == 0:
        raise ValueError("0으로 나눌 수 없습니다.")
    return a / b

# my_package/math_operations/advanced.py
import math

def power(base, exponent):
    return base ** exponent

def sqrt(number):
    return math.sqrt(number)

# my_package/string_operations/formatting.py
def capitalize_words(text):
    return ' '.join(word.capitalize() for word in text.split())

def remove_spaces(text):
    return text.replace(' ', '')
```

```python
# 패키지 사용 예시

# 1. 전체 패키지 import
import my_package
result = my_package.add(3, 4)

# 2. 서브패키지 import
from my_package.math_operations import basic
result = basic.multiply(3, 4)

# 3. 특정 모듈 import
from my_package.math_operations.advanced import power
result = power(2, 3)

# 4. 여러 모듈에서 import
from my_package.math_operations import add, subtract
from my_package.string_operations.formatting import capitalize_words

print(add(10, 5))
print(capitalize_words("hello world"))
```

#### 5.2.2 상대 import와 절대 import
```python
# my_package/math_operations/basic.py 내에서

# 절대 import
from my_package.string_operations.formatting import capitalize_words

# 상대 import
from ..string_operations.formatting import capitalize_words  # 상위 패키지에서
from .advanced import power  # 같은 패키지에서

# my_package/math_operations/calculator.py
from .basic import add, subtract  # 같은 디렉토리
from ..string_operations import formatting  # 상위 디렉토리의 다른 패키지

class Calculator:
    def __init__(self):
        self.result = 0
    
    def add(self, value):
        self.result = add(self.result, value)
        return self
    
    def subtract(self, value):
        self.result = subtract(self.result, value)
        return self
    
    def get_result(self):
        return self.result
```

## 6. 파일 입출력

### 6.1 파일 읽기와 쓰기

#### 6.1.1 기본 파일 조작
```python
# 파일 쓰기
with open('example.txt', 'w', encoding='utf-8') as file:
    file.write("안녕하세요!\n")
    file.write("Python 파일 입출력 예시입니다.\n")

# 파일 읽기
with open('example.txt', 'r', encoding='utf-8') as file:
    content = file.read()
    print(content)

# 줄 단위로 읽기
with open('example.txt', 'r', encoding='utf-8') as file:
    lines = file.readlines()
    for i, line in enumerate(lines, 1):
        print(f"줄 {i}: {line.strip()}")

# 한 줄씩 처리 (메모리 효율적)
with open('example.txt', 'r', encoding='utf-8') as file:
    for line in file:
        print(f"읽은 줄: {line.strip()}")

# 파일 추가 모드
with open('example.txt', 'a', encoding='utf-8') as file:
    file.write("추가된 내용입니다.\n")
```

#### 6.1.2 파일 모드와 옵션
```python
# 다양한 파일 모드
modes = {
    'r': '읽기 전용 (기본값)',
    'w': '쓰기 전용 (파일 내용 삭제)',
    'a': '추가 모드 (파일 끝에 추가)',
    'x': '배타적 생성 (파일이 이미 있으면 실패)',
    'b': '바이너리 모드 (rb, wb, ab)',
    't': '텍스트 모드 (기본값)',
    '+': '읽기+쓰기 모드'
}

# 바이너리 파일 처리
with open('image.jpg', 'rb') as file:
    binary_data = file.read()
    print(f"파일 크기: {len(binary_data)} 바이트")

# 바이너리 파일 복사
with open('image.jpg', 'rb') as src:
    with open('image_copy.jpg', 'wb') as dst:
        dst.write(src.read())

# 파일 존재 여부 확인
import os

if os.path.exists('example.txt'):
    print("파일이 존재합니다.")
    print(f"파일 크기: {os.path.getsize('example.txt')} 바이트")
```

#### 6.1.3 CSV 파일 처리
```python
import csv

# CSV 파일 쓰기
students = [
    ['이름', '나이', '성적'],
    ['Alice', 20, 85],
    ['Bob', 22, 92],
    ['Charlie', 21, 78]
]

with open('students.csv', 'w', newline='', encoding='utf-8') as file:
    writer = csv.writer(file)
    writer.writerows(students)

# CSV 파일 읽기
with open('students.csv', 'r', encoding='utf-8') as file:
    reader = csv.reader(file)
    for row in reader:
        print(row)

# 딕셔너리로 CSV 처리
with open('students.csv', 'r', encoding='utf-8') as file:
    reader = csv.DictReader(file)
    for row in reader:
        print(f"이름: {row['이름']}, 나이: {row['나이']}, 성적: {row['성적']}")

# 딕셔너리로 CSV 쓰기
students_dict = [
    {'이름': 'David', '나이': 23, '성적': 88},
    {'이름': 'Eve', '나이': 20, '성적': 95}
]

with open('students_dict.csv', 'w', newline='', encoding='utf-8') as file:
    fieldnames = ['이름', '나이', '성적']
    writer = csv.DictWriter(file, fieldnames=fieldnames)
    writer.writeheader()
    writer.writerows(students_dict)
```

#### 6.1.4 JSON 파일 처리
```python
import json

# 데이터 준비
data = {
    "students": [
        {"name": "Alice", "age": 20, "grades": [85, 92, 78]},
        {"name": "Bob", "age": 22, "grades": [92, 88, 95]},
        {"name": "Charlie", "age": 21, "grades": [78, 85, 90]}
    ],
    "course": "Python Programming",
    "semester": "2024-1"
}

# JSON 파일 쓰기
with open('students.json', 'w', encoding='utf-8') as file:
    json.dump(data, file, ensure_ascii=False, indent=2)

# JSON 파일 읽기
with open('students.json', 'r', encoding='utf-8') as file:
    loaded_data = json.load(file)
    print(f"과목: {loaded_data['course']}")
    for student in loaded_data['students']:
        avg_grade = sum(student['grades']) / len(student['grades'])
        print(f"{student['name']}: 평균 {avg_grade:.1f}점")

# JSON 문자열 처리
json_string = json.dumps(data, ensure_ascii=False, indent=2)
print("JSON 문자열:")
print(json_string)

parsed_data = json.loads(json_string)
print(f"파싱된 데이터 타입: {type(parsed_data)}")
```

### 6.2 디렉토리와 경로 조작
```python
import os
import shutil
from pathlib import Path

# os 모듈 사용
current_dir = os.getcwd()
print(f"현재 디렉토리: {current_dir}")

# 디렉토리 생성
os.makedirs('test_dir/sub_dir', exist_ok=True)

# 파일/디렉토리 목록
files = os.listdir('.')
for file in files:
    if os.path.isfile(file):
        print(f"파일: {file}")
    elif os.path.isdir(file):
        print(f"디렉토리: {file}")

# 경로 조작
file_path = os.path.join('test_dir', 'sub_dir', 'test.txt')
print(f"경로: {file_path}")
print(f"디렉토리: {os.path.dirname(file_path)}")
print(f"파일명: {os.path.basename(file_path)}")
print(f"확장자: {os.path.splitext(file_path)[1]}")

# pathlib 사용 (Python 3.4+, 더 직관적)
path = Path('test_dir') / 'sub_dir' / 'test.txt'
print(f"경로: {path}")
print(f"부모 디렉토리: {path.parent}")
print(f"파일명: {path.name}")
print(f"확장자: {path.suffix}")

# 파일 생성
path.parent.mkdir(parents=True, exist_ok=True)
path.write_text("테스트 내용", encoding='utf-8')

# 파일 정보
if path.exists():
    print(f"파일 크기: {path.stat().st_size} 바이트")
    print(f"파일 내용: {path.read_text(encoding='utf-8')}")

# 디렉토리 순회
for file_path in Path('.').glob('*.py'):
    print(f"Python 파일: {file_path}")

for file_path in Path('.').rglob('*.txt'):  # 재귀적 검색
    print(f"텍스트 파일: {file_path}")

# 파일/디렉토리 이동과 복사
shutil.copy('students.csv', 'test_dir/students_backup.csv')  # 파일 복사
shutil.move('test_dir/students_backup.csv', 'test_dir/sub_dir/')  # 파일 이동

# 디렉토리 전체 복사
shutil.copytree('test_dir', 'test_dir_copy')

# 디렉토리 삭제
shutil.rmtree('test_dir_copy')
```

## 7. 내장 함수와 표준 라이브러리

### 7.1 주요 내장 함수

#### 7.1.1 기본 내장 함수
```python
# 수학 관련
print(abs(-5))           # 5 (절댓값)
print(round(3.14159, 2)) # 3.14 (반올림)
print(pow(2, 3))         # 8 (거듭제곱)
print(divmod(17, 5))     # (3, 2) (몫과 나머지)

# 형변환
print(int("123"))        # 123
print(float("3.14"))     # 3.14
print(str(42))           # "42"
print(bool(1))           # True
print(list("hello"))     # ['h', 'e', 'l', 'l', 'o']
print(tuple([1, 2, 3]))  # (1, 2, 3)
print(set([1, 2, 2, 3])) # {1, 2, 3}

# 시퀀스 관련
numbers = [1, 2, 3, 4, 5]
print(len(numbers))      # 5 (길이)
print(max(numbers))      # 5 (최댓값)
print(min(numbers))      # 1 (최솟값)
print(sum(numbers))      # 15 (합계)
print(sorted(numbers, reverse=True))  # [5, 4, 3, 2, 1]

# 기타 유용한 함수
print(any([False, True, False]))  # True (하나라도 True면)
print(all([True, True, False]))   # False (모두 True여야)
print(zip([1, 2, 3], ['a', 'b', 'c']))  # zip 객체
print(list(zip([1, 2, 3], ['a', 'b', 'c'])))  # [(1, 'a'), (2, 'b'), (3, 'c')]

# enumerate
fruits = ['apple', 'banana', 'orange']
for index, fruit in enumerate(fruits, start=1):
    print(f"{index}. {fruit}")

# range
print(list(range(5)))         # [0, 1, 2, 3, 4]
print(list(range(2, 8)))      # [2, 3, 4, 5, 6, 7]
print(list(range(0, 10, 2)))  # [0, 2, 4, 6, 8]
```

#### 7.1.2 고급 내장 함수
```python
# map, filter, reduce 예시
numbers = [1, 2, 3, 4, 5]

# map: 각 요소에 함수 적용
squares = list(map(lambda x: x**2, numbers))
print(squares)  # [1, 4, 9, 16, 25]

# filter: 조건을 만족하는 요소만 필터링
evens = list(filter(lambda x: x % 2 == 0, numbers))
print(evens)  # [2, 4]

# reduce: 누적 연산
from functools import reduce
total = reduce(lambda x, y: x + y, numbers)
print(total)  # 15

# isinstance, hasattr, getattr
class Person:
    def __init__(self, name):
        self.name = name
    
    def greet(self):
        return f"Hello, I'm {self.name}"

person = Person("Alice")

print(isinstance(person, Person))        # True
print(hasattr(person, 'name'))          # True
print(hasattr(person, 'age'))           # False
print(getattr(person, 'name'))          # "Alice"
print(getattr(person, 'age', 'Unknown')) # "Unknown" (기본값)

# vars, dir
print(vars(person))  # {'name': 'Alice'} (객체의 __dict__)
print(dir(person))   # 객체의 모든 속성과 메서드 리스트

# id, type
print(id(person))    # 객체의 메모리 주소
print(type(person))  # <class '__main__.Person'>

# globals, locals
def test_function():
    local_var = "지역 변수"
    print("지역 변수들:", locals())

global_var = "전역 변수"
print("전역 변수들 (일부):", {k: v for k, v in globals().items() if not k.startswith('_')})
test_function()
```

### 7.2 중요한 표준 라이브러리

#### 7.2.1 collections 모듈
```python
from collections import Counter, defaultdict, deque, namedtuple, OrderedDict

# Counter: 개수 세기
text = "hello world"
counter = Counter(text)
print(counter)  # Counter({'l': 3, 'o': 2, 'h': 1, 'e': 1, ' ': 1, 'w': 1, 'r': 1, 'd': 1})
print(counter.most_common(3))  # [('l', 3), ('o', 2), ('h', 1)]

words = ['apple', 'banana', 'apple', 'orange', 'banana', 'apple']
word_count = Counter(words)
print(word_count['apple'])  # 3

# defaultdict: 기본값이 있는 딕셔너리
dd = defaultdict(list)
dd['fruits'].append('apple')
dd['fruits'].append('banana')
print(dd)  # defaultdict(<class 'list'>, {'fruits': ['apple', 'banana']})

# 그룹화 예시
students = [('Alice', 'Math'), ('Bob', 'Science'), ('Charlie', 'Math'), ('David', 'Science')]
groups = defaultdict(list)
for name, subject in students:
    groups[subject].append(name)
print(dict(groups))  # {'Math': ['Alice', 'Charlie'], 'Science': ['Bob', 'David']}

# deque: 양방향 큐
dq = deque([1, 2, 3])
dq.appendleft(0)    # 왼쪽에 추가
dq.append(4)        # 오른쪽에 추가
print(dq)           # deque([0, 1, 2, 3, 4])

print(dq.popleft()) # 0 (왼쪽에서 제거)
print(dq.pop())     # 4 (오른쪽에서 제거)
print(dq)           # deque([1, 2, 3])

# namedtuple: 이름이 있는 튜플
Point = namedtuple('Point', ['x', 'y'])
p = Point(3, 4)
print(f"x: {p.x}, y: {p.y}")  # x: 3, y: 4
print(p._asdict())             # {'x': 3, 'y': 4}

Person = namedtuple('Person', 'name age city')
person = Person('Alice', 25, 'Seoul')
print(person.name)             # Alice
```

# Python 기본 문법 완전 정리

## 1. 변수와 자료형

### 1.1 변수 선언과 할당
```python
# 변수 선언 (타입 지정 없이)
name = "Alice"
age = 25
height = 165.5
is_student = True

# 다중 할당
x, y, z = 1, 2, 3
a = b = c = 10

# 변수명 규칙
valid_name = "good"      # 문자, 숫자, _ 사용 가능
_private = "private"     # _로 시작 가능
number123 = "good"       # 숫자 포함 가능
# 2invalid = "bad"       # 숫자로 시작 불가
# my-var = "bad"         # - 사용 불가
```

### 1.2 기본 자료형

#### 1.2.1 숫자형 (Numbers)
```python
# 정수 (int)
integer_num = 42
big_integer = 1234567890123456789  # 임의 크기 지원

# 실수 (float)
float_num = 3.14
scientific = 1.23e-4  # 과학적 표기법

# 복소수 (complex)
complex_num = 3 + 4j

# 진법 표현
binary = 0b1010      # 2진법 (10)
octal = 0o12         # 8진법 (10)
hexadecimal = 0xa    # 16진법 (10)

# 타입 확인
print(type(integer_num))  # <class 'int'>
print(isinstance(float_num, float))  # True
```

#### 1.2.2 문자열 (String)
```python
# 문자열 생성
single_quote = 'Hello'
double_quote = "World"
triple_quote = """여러 줄
문자열
가능"""

# 문자열 연산
greeting = "Hello" + " " + "World"  # 연결
repeat = "Ha" * 3                   # 반복: "HaHaHa"

# 문자열 인덱싱과 슬라이싱
text = "Python"
print(text[0])     # 'P' (첫 번째 문자)
print(text[-1])    # 'n' (마지막 문자)
print(text[0:3])   # 'Pyt' (0부터 2까지)
print(text[2:])    # 'thon' (2부터 끝까지)
print(text[:4])    # 'Pyth' (처음부터 3까지)
print(text[::2])   # 'Pto' (2칸씩 건너뛰기)

# 문자열 메서드
name = "  Alice Bob  "
print(name.strip())           # "Alice Bob" (공백 제거)
print(name.upper())           # "  ALICE BOB  "
print(name.lower())           # "  alice bob  "
print(name.replace("Alice", "Charlie"))  # "  Charlie Bob  "
print(name.split())           # ['Alice', 'Bob']
print("o" in "Hello")         # True (포함 여부)

# 문자열 포매팅
name = "Alice"
age = 25

# 1) % 포매팅 (구식)
print("이름: %s, 나이: %d" % (name, age))

# 2) .format() 메서드
print("이름: {}, 나이: {}".format(name, age))
print("이름: {name}, 나이: {age}".format(name=name, age=age))

# 3) f-string (Python 3.6+, 추천)
print(f"이름: {name}, 나이: {age}")
print(f"계산: {2 + 3}")
```

#### 1.2.3 불린형 (Boolean)
```python
# 불린값
is_true = True
is_false = False

# 불린 연산
print(True and False)  # False
print(True or False)   # True
print(not True)        # False

# 다른 타입의 불린 변환
print(bool(1))         # True
print(bool(0))         # False
print(bool(""))        # False (빈 문자열)
print(bool("hello"))   # True
print(bool([]))        # False (빈 리스트)
print(bool([1, 2]))    # True
```

### 1.3 컬렉션 자료형

#### 1.3.1 리스트 (List)
```python
# 리스트 생성
numbers = [1, 2, 3, 4, 5]
mixed = [1, "hello", 3.14, True]
empty_list = []
nested = [[1, 2], [3, 4], [5, 6]]

# 리스트 인덱싱과 슬라이싱
print(numbers[0])      # 1
print(numbers[-1])     # 5
print(numbers[1:4])    # [2, 3, 4]

# 리스트 메서드
fruits = ["apple", "banana"]
fruits.append("orange")           # 끝에 추가
fruits.insert(1, "grape")         # 특정 위치에 삽입
fruits.remove("banana")           # 값으로 제거
popped = fruits.pop()             # 마지막 요소 제거 후 반환
fruits.extend(["kiwi", "mango"])  # 여러 요소 추가

print(fruits)  # ['apple', 'grape', 'orange', 'kiwi', 'mango']
print(len(fruits))      # 길이
print(fruits.count("apple"))  # 개수 세기
print(fruits.index("grape"))  # 인덱스 찾기

# 리스트 정렬
numbers = [3, 1, 4, 1, 5]
numbers.sort()          # 원본 수정
print(numbers)          # [1, 1, 3, 4, 5]

numbers = [3, 1, 4, 1, 5]
sorted_nums = sorted(numbers)  # 새 리스트 반환
print(sorted_nums)      # [1, 1, 3, 4, 5]
print(numbers)          # [3, 1, 4, 1, 5] (원본 유지)

# 리스트 컴프리헨션
squares = [x**2 for x in range(5)]          # [0, 1, 4, 9, 16]
evens = [x for x in range(10) if x % 2 == 0]  # [0, 2, 4, 6, 8]
```

#### 1.3.2 튜플 (Tuple)
```python
# 튜플 생성 (불변)
coordinates = (10, 20)
single_tuple = (42,)  # 단일 요소 튜플은 쉼표 필요
empty_tuple = ()

# 튜플 언패킹
x, y = coordinates
print(f"x: {x}, y: {y}")  # x: 10, y: 20

# 튜플은 수정 불가
# coordinates[0] = 30  # TypeError 발생

# 튜플 메서드
numbers = (1, 2, 3, 2, 4, 2)
print(numbers.count(2))   # 3
print(numbers.index(3))   # 2
```

#### 1.3.3 딕셔너리 (Dictionary)
```python
# 딕셔너리 생성
person = {
    "name": "Alice",
    "age": 25,
    "city": "Seoul"
}

# 빈 딕셔너리
empty_dict = {}
# 또는
empty_dict = dict()

# 딕셔너리 접근과 수정
print(person["name"])        # "Alice"
print(person.get("age"))     # 25
print(person.get("height", "Unknown"))  # "Unknown" (기본값)

person["age"] = 26           # 수정
person["height"] = 165       # 추가
del person["city"]           # 삭제

# 딕셔너리 메서드
print(person.keys())         # dict_keys(['name', 'age', 'height'])
print(person.values())       # dict_values(['Alice', 26, 165])
print(person.items())        # dict_items([('name', 'Alice'), ('age', 26), ('height', 165)])

# 딕셔너리 순회
for key in person:
    print(f"{key}: {person[key]}")

for key, value in person.items():
    print(f"{key}: {value}")

# 딕셔너리 컴프리헨션
squares = {x: x**2 for x in range(5)}  # {0: 0, 1: 1, 2: 4, 3: 9, 4: 16}
```

#### 1.3.4 집합 (Set)
```python
# 집합 생성 (중복 제거, 순서 없음)
numbers = {1, 2, 3, 4, 5}
unique_chars = set("hello")  # {'h', 'e', 'l', 'o'}

# 집합 연산
set1 = {1, 2, 3, 4}
set2 = {3, 4, 5, 6}

print(set1 | set2)    # 합집합: {1, 2, 3, 4, 5, 6}
print(set1 & set2)    # 교집합: {3, 4}
print(set1 - set2)    # 차집합: {1, 2}
print(set1 ^ set2)    # 대칭차집합: {1, 2, 5, 6}

# 집합 메서드
fruits = {"apple", "banana"}
fruits.add("orange")         # 요소 추가
fruits.update(["grape", "kiwi"])  # 여러 요소 추가
fruits.remove("banana")      # 요소 제거 (없으면 에러)
fruits.discard("mango")      # 요소 제거 (없어도 에러 없음)

print("apple" in fruits)     # True (포함 여부)
```

### 1.4 타입 변환
```python
# 명시적 타입 변환
str_num = "123"
int_num = int(str_num)       # 123
float_num = float(str_num)   # 123.0

num = 42
str_from_num = str(num)      # "42"

# 리스트, 튜플, 집합 간 변환
list_data = [1, 2, 3, 2]
tuple_data = tuple(list_data)    # (1, 2, 3, 2)
set_data = set(list_data)        # {1, 2, 3}
back_to_list = list(set_data)    # [1, 2, 3]

# 문자열을 리스트로
chars = list("hello")            # ['h', 'e', 'l', 'l', 'o']
words = "apple,banana,orange".split(",")  # ['apple', 'banana', 'orange']
```

## 2. 조건문과 반복문

### 2.1 조건문 (if, elif, else)

#### 2.1.1 기본 if문
```python
age = 18

if age >= 18:
    print("성인입니다.")
else:
    print("미성년자입니다.")

# 다중 조건
score = 85

if score >= 90:
    grade = "A"
elif score >= 80:
    grade = "B"
elif score >= 70:
    grade = "C"
else:
    grade = "F"

print(f"점수: {score}, 등급: {grade}")
```

#### 2.1.2 비교 연산자
```python
x = 10
y = 20

print(x == y)    # False (같음)
print(x != y)    # True (다름)
print(x < y)     # True (작음)
print(x <= y)    # True (작거나 같음)
print(x > y)     # False (큼)
print(x >= y)    # False (크거나 같음)

# 체인 비교
age = 25
print(18 <= age <= 65)  # True
```

#### 2.1.3 논리 연산자
```python
age = 25
has_license = True

# and: 둘 다 True여야 True
if age >= 18 and has_license:
    print("운전 가능")

# or: 하나라도 True면 True
weekend = True
holiday = False
if weekend or holiday:
    print("쉬는 날")

# not: 반대
is_working = False
if not is_working:
    print("일하지 않는 중")
```

#### 2.1.4 멤버십 연산자
```python
fruits = ["apple", "banana", "orange"]

if "apple" in fruits:
    print("사과가 있습니다.")

if "grape" not in fruits:
    print("포도가 없습니다.")

# 문자열에서도 사용 가능
text = "Python Programming"
if "Python" in text:
    print("Python이 포함되어 있습니다.")
```

#### 2.1.5 삼항 연산자 (조건부 표현식)
```python
age = 20
status = "성인" if age >= 18 else "미성년자"
print(status)  # "성인"

# 함수 호출에서도 사용
def get_abs(x):
    return x if x >= 0 else -x

print(get_abs(-5))  # 5
```

### 2.2 반복문

#### 2.2.1 for 루프
```python
# 리스트 반복
fruits = ["apple", "banana", "orange"]
for fruit in fruits:
    print(f"과일: {fruit}")

# range() 함수 사용
for i in range(5):          # 0, 1, 2, 3, 4
    print(i)

for i in range(1, 6):       # 1, 2, 3, 4, 5
    print(i)

for i in range(0, 10, 2):   # 0, 2, 4, 6, 8
    print(i)

# enumerate() 사용 (인덱스와 값)
for index, fruit in enumerate(fruits):
    print(f"{index}: {fruit}")

# 딕셔너리 반복
person = {"name": "Alice", "age": 25, "city": "Seoul"}

for key in person:
    print(f"{key}: {person[key]}")

for key, value in person.items():
    print(f"{key}: {value}")

# zip() 함수 (여러 리스트 동시 반복)
names = ["Alice", "Bob", "Charlie"]
ages = [25, 30, 35]

for name, age in zip(names, ages):
    print(f"{name}: {age}세")
```

#### 2.2.2 while 루프
```python
# 기본 while문
count = 0
while count < 5:
    print(f"카운트: {count}")
    count += 1

# 무한 루프 (조건부 탈출)
while True:
    user_input = input("종료하려면 'quit' 입력: ")
    if user_input == "quit":
        break
    print(f"입력값: {user_input}")

# while-else
num = 5
while num > 0:
    print(num)
    num -= 1
else:
    print("카운트다운 완료!")  # break로 나가지 않으면 실행
```

#### 2.2.3 반복문 제어 (break, continue)
```python
# break: 루프 완전히 종료
for i in range(10):
    if i == 5:
        break
    print(i)  # 0, 1, 2, 3, 4

# continue: 현재 반복만 건너뛰고 다음 반복 계속
for i in range(10):
    if i % 2 == 0:  # 짝수면 건너뛰기
        continue
    print(i)  # 1, 3, 5, 7, 9

# 중첩 루프에서 break
for i in range(3):
    for j in range(3):
        if j == 1:
            break  # 안쪽 루프만 종료
        print(f"i: {i}, j: {j}")
```

#### 2.2.4 리스트 컴프리헨션 (고급)
```python
# 기본 형태
numbers = [1, 2, 3, 4, 5]
squares = [x**2 for x in numbers]
print(squares)  # [1, 4, 9, 16, 25]

# 조건부 컴프리헨션
evens = [x for x in range(10) if x % 2 == 0]
print(evens)  # [0, 2, 4, 6, 8]

# 중첩 루프
matrix = [[i*j for j in range(3)] for i in range(3)]
print(matrix)  # [[0, 0, 0], [0, 1, 2], [0, 2, 4]]

# 딕셔너리 컴프리헨션
word_lengths = {word: len(word) for word in ["apple", "banana", "orange"]}
print(word_lengths)  # {'apple': 5, 'banana': 6, 'orange': 6}

# 집합 컴프리헨션
unique_lengths = {len(word) for word in ["apple", "banana", "orange", "grape"]}
print(unique_lengths)  # {5, 6}
```

## 3. 함수

### 3.1 함수 정의와 호출

#### 3.1.1 기본 함수
```python
# 기본 함수 정의
def greet():
    print("안녕하세요!")

# 함수 호출
greet()  # "안녕하세요!"

# 매개변수가 있는 함수
def greet_person(name):
    print(f"안녕하세요, {name}님!")

greet_person("Alice")  # "안녕하세요, Alice님!"

# 반환값이 있는 함수
def add(a, b):
    return a + b

result = add(3, 5)
print(result)  # 8
```

#### 3.1.2 매개변수와 인수

##### 기본 매개변수
```python
def greet(name, greeting="안녕하세요"):
    return f"{greeting}, {name}님!"

print(greet("Alice"))              # "안녕하세요, Alice님!"
print(greet("Bob", "반갑습니다"))   # "반갑습니다, Bob님!"
```

##### 키워드 인수
```python
def introduce(name, age, city="서울"):
    return f"이름: {name}, 나이: {age}, 도시: {city}"

# 위치 인수
print(introduce("Alice", 25))

# 키워드 인수
print(introduce(age=30, name="Bob", city="부산"))

# 혼합 사용 (위치 인수가 먼저)
print(introduce("Charlie", age=35, city="대구"))
```

##### 가변 인수
```python
# *args: 여러 개의 위치 인수
def sum_all(*numbers):
    return sum(numbers)

print(sum_all(1, 2, 3, 4, 5))  # 15
print(sum_all(10, 20))         # 30

# **kwargs: 여러 개의 키워드 인수
def print_info(**info):
    for key, value in info.items():
        print(f"{key}: {value}")

print_info(name="Alice", age=25, city="서울")
# name: Alice
# age: 25
# city: 서울

# 혼합 사용
def flexible_func(required, *args, **kwargs):
    print(f"필수: {required}")
    print(f"추가 위치 인수: {args}")
    print(f"키워드 인수: {kwargs}")

flexible_func("필수값", 1, 2, 3, name="Alice", age=25)
```

### 3.2 함수의 고급 기능

#### 3.2.1 람다 함수
```python
# 람다 함수 (익명 함수)
square = lambda x: x**2
print(square(5))  # 25

# 여러 매개변수
add = lambda x, y: x + y
print(add(3, 4))  # 7

# 함수의 인수로 사용
numbers = [1, 2, 3, 4, 5]
squared = list(map(lambda x: x**2, numbers))
print(squared)  # [1, 4, 9, 16, 25]

evens = list(filter(lambda x: x % 2 == 0, numbers))
print(evens)  # [2, 4]
```

#### 3.2.2 내장 함수들
```python
numbers = [1, 2, 3, 4, 5]

# map(): 각 요소에 함수 적용
def square(x):
    return x**2

squared = list(map(square, numbers))
print(squared)  # [1, 4, 9, 16, 25]

# filter(): 조건을 만족하는 요소만 필터링
def is_even(x):
    return x % 2 == 0

evens = list(filter(is_even, numbers))
print(evens)  # [2, 4]

# reduce(): 누적 연산 (functools 모듈 필요)
from functools import reduce

def add(x, y):
    return x + y

total = reduce(add, numbers)
print(total)  # 15

# sorted(): 정렬
students = [("Alice", 85), ("Bob", 92), ("Charlie", 78)]
sorted_by_grade = sorted(students, key=lambda x: x[1], reverse=True)
print(sorted_by_grade)  # [('Bob', 92), ('Alice', 85), ('Charlie', 78)]
```

#### 3.2.3 함수의 스코프
```python
# 전역 변수
global_var = "전역 변수"

def function1():
    # 지역 변수
    local_var = "지역 변수"
    print(f"함수 내부: {global_var}")
    print(f"함수 내부: {local_var}")

function1()
# print(local_var)  # NameError: 함수 외부에서 지역 변수 접근 불가

# global 키워드
counter = 0

def increment():
    global counter  # 전역 변수 수정
    counter += 1

increment()
print(counter)  # 1

# nonlocal 키워드 (중첩 함수)
def outer():
    x = 10
    
    def inner():
        nonlocal x  # 외부 함수의 변수 수정
        x += 1
        return x
    
    return inner

func = outer()
print(func())  # 11
print(func())  # 12
```

#### 3.2.4 데코레이터 (기초)
```python
# 간단한 데코레이터
def my_decorator(func):
    def wrapper():
        print("함수 실행 전")
        func()
        print("함수 실행 후")
    return wrapper

@my_decorator
def say_hello():
    print("안녕하세요!")

say_hello()
# 함수 실행 전
# 안녕하세요!
# 함수 실행 후

# 인수가 있는 함수용 데코레이터
def timer_decorator(func):
    import time
    def wrapper(*args, **kwargs):
        start = time.time()
        result = func(*args, **kwargs)
        end = time.time()
        print(f"실행 시간: {end - start:.4f}초")
        return result
    return wrapper

@timer_decorator
def slow_function():
    import time
    time.sleep(1)
    return "완료"

result = slow_function()
```

## 4. 클래스와 객체지향

### 4.1 클래스 기초

#### 4.1.1 클래스 정의와 객체 생성
```python
# 기본 클래스 정의
class Person:
    # 클래스 변수 (모든 인스턴스가 공유)
    species = "Homo sapiens"
    
    # 생성자 메서드
    def __init__(self, name, age):
        # 인스턴스 변수
        self.name = name
        self.age = age
    
    # 인스턴스 메서드
    def introduce(self):
        return f"안녕하세요, 저는 {self.name}이고 {self.age}세입니다."
    
    def have_birthday(self):
        self.age += 1
        print(f"{self.name}의 나이가 {self.age}세가 되었습니다.")

# 객체 생성
person1 = Person("Alice", 25)
person2 = Person("Bob", 30)

# 메서드 호출
print(person1.introduce())  # "안녕하세요, 저는 Alice이고 25세입니다."
person1.have_birthday()     # "Alice의 나이가 26세가 되었습니다."

# 속성 접근
print(person1.name)         # "Alice"
print(person1.age)          # 26
print(Person.species)       # "Homo sapiens"
```

#### 4.1.2 클래스 메서드와 정적 메서드
```python
class MathUtils:
    pi = 3.14159
    
    def __init__(self, name):
        self.name = name
    
    # 인스턴스 메서드
    def instance_method(self):
        return f"{self.name}에서 호출됨"
    
    # 클래스 메서드
    @classmethod
    def circle_area(cls, radius):
        return cls.pi * radius ** 2
    
    # 정적 메서드
    @staticmethod
    def add(a, b):
        return a + b

# 사용 예시
math_obj = MathUtils("계산기")

# 인스턴스 메서드 (객체를 통해 호출)
print(math_obj.instance_method())

# 클래스 메서드 (클래스를 통해 호출)
print(MathUtils.circle_area(5))  # 78.53975

# 정적 메서드 (클래스나 객체 모두를 통해 호출 가능)
print(MathUtils.add(3, 4))       # 7
print(math_obj.add(3, 4))        # 7
```

### 4.2 상속

#### 4.2.1 기본 상속
```python
# 부모 클래스
class Animal:
    def __init__(self, name):
        self.name = name
    
    def speak(self):
        pass  # 추상 메서드 (자식 클래스에서 구현)
    
    def info(self):
        return f"이름: {self.name}"

# 자식 클래스
class Dog(Animal):
    def __init__(self, name, breed):
        super().__init__(name)  # 부모 클래스 생성자 호출
        self.breed = breed
    
    def speak(self):  # 메서드 오버라이딩
        return "멍멍!"
    
    def fetch(self):  # 자식 클래스만의 메서드
        return f"{self.name}이 공을 가져왔습니다."

class Cat(Animal):
    def speak(self):
        return "야옹!"
    
    def climb(self):
        return f"{self.name}이 나무에 올라갔습니다."

# 사용 예시
dog = Dog("바둑이", "진돗개")
cat = Cat("나비")

print(dog.info())    # "이름: 바둑이"
print(dog.speak())   # "멍멍!"
print(dog.fetch())   # "바둑이이 공을 가져왔습니다."

print(cat.info())    # "이름: 나비"
print(cat.speak())   # "야옹!"
print(cat.climb())   # "나비이 나무에 올라갔습니다."

# 다형성
animals = [dog, cat]
for animal in animals:
    print(f"{animal.name}: {animal.speak()}")
```

#### 4.2.2 다중 상속
```python
class Flyable:
    def fly(self):
        return "날고 있습니다."

class Swimmable:
    def swim(self):
        return "수영하고 있습니다."

class Duck(Animal, Flyable, Swimmable):
    def speak(self):
        return "꽥꽥!"

duck = Duck("도날드")
print(duck.speak())  # "꽥꽥!"
print(duck.fly())    # "날고 있습니다."
print(duck.swim())   # "수영하고 있습니다."

# MRO (Method Resolution Order) 확인
print(Duck.__mro__)  # 메서드 검색 순서
```

### 4.3 캡슐화

#### 4.3.1 접근 제어자
```python
class BankAccount:
    def __init__(self, owner, initial_balance=0):
        self.owner = owner              # public
        self._balance = initial_balance # protected (관례상 비공개)
        self.__account_number = self._generate_account_number()  # private
    
    def _generate_account_number(self):  # protected 메서드
        import random
        return f"ACC{random.randint(100000, 999999)}"
    
    def __validate_amount(self, amount):  # private 메서드
        return amount > 0
    
    # 잔액 조회 (getter)
    def get_balance(self):
        return self._balance
    
    # 입금
    def deposit(self, amount):
        if self.__validate_amount(amount):
            self._balance += amount
            return True
        return False
    
    # 출금
    def withdraw(self, amount):
        if self.__validate_amount(amount) and amount <= self._balance:
            self._balance -= amount
            return True
        return False
    
    def get_account_info(self):
        return f"계좌주: {self.owner}, 계좌번호: {self.__account_number}"

# 사용 예시
account = BankAccount("Alice", 1000)

print(account.owner)           # "Alice" (public 접근 가능)
print(account.get_balance())   # 1000

account.deposit(500)
print(account.get_balance())   # 1500

# print(account.__account_number)  # AttributeError (private 접근 불가)
# 하지만 name mangling으로 접근 가능 (권장하지 않음)
print(account._BankAccount__account_number)  # 실제 계좌번호
```

#### 4.3.2 프로퍼티 (Property)
```python
class Temperature:
    def __init__(self):
        self._celsius = 0
    
    # getter
    @property
    def celsius(self):
        return self._celsius
    
    # setter
    @celsius.setter
    def celsius(self, value):
        if value < -273.15:
            raise ValueError("절대영도보다 낮을 수 없습니다.")
        self._celsius = value
    
    # 계산된 속성
    @property
    def fahrenheit(self):
        return (self._celsius * 9/5) + 32
    
    @fahrenheit.setter
    def fahrenheit(self, value):
        self._celsius = (value - 32) * 5/9
    
    @property
    def kelvin(self):
        return self._celsius + 273.15

# 사용 예시
temp = Temperature()
temp.celsius = 25
print(f"섭씨: {temp.celsius}°C")      # 25°C
print(f"화씨: {temp.fahrenheit}°F")   # 77.0°F
print(f"켈빈: {temp.kelvin}K")        # 298.15K

temp.fahrenheit = 100
print(f"섭씨: {temp.celsius}°C")      # 37.77777777777778°C
```

### 4.4 특수 메서드 (매직 메서드)
```python
class Vector:
    def __init__(self, x, y):
        self.x = x
        self.y = y
    
    # 문자열 표현
    def __str__(self):
        return f"Vector({self.x}, {self.y})"
    
    def __repr__(self):
        return f"Vector({self.x}, {self.y})"
    
    # 연산자 오버로딩
    def __add__(self, other):
        return Vector(self.x + other.x, self.y + other.y)
    
    def __sub__(self, other):
        return Vector(self.x - other.x, self.y - other.y)
    
    def __mul__(self, scalar):
        return Vector(self.x * scalar, self.y * scalar)
    
    # 비교 연산자
    def __eq__(self, other):
        return self.x == other.x and self.y == other.y
    
    def __lt__(self, other):
        return self.magnitude() < other.magnitude()
    
    # 길이 반환
    def __len__(self):
        return int(self.magnitude())
    
    # 인덱싱 지원
    def __getitem__(self, index):
        if index == 0:
            return self.x
        elif index == 1:
            return self.y
        else:
            raise IndexError("벡터는 0, 1 인덱스만 지원합니다.")
    
    def magnitude(self):
        return (self.x**2 + self.y**2)**0.5

# 사용 예시
v1 = Vector(3, 4)
v2 = Vector(1, 2)

print(v1)           # Vector(3, 4)
print(v1 + v2)      # Vector(4, 6)
print(v1 - v2)      # Vector(2, 2)
print(v1 * 2)       # Vector(6, 8)
print(v1 == v2)     # False
print(len(v1))      # 5
print(v1[0], v1[1]) # 3 4
```

## 5. 모듈과 패키지

### 5.1 모듈

#### 5.1.1 모듈 생성과 import
```python
# math_utils.py 파일 생성
def add(a, b):
    """두 수를 더합니다."""
    return a + b

def multiply(a, b):
    """두 수를 곱합니다."""
    return a * b

PI = 3.14159

class Calculator:
    def __init__(self):
        self.history = []
    
    def calculate(self, operation, a, b):
        if operation == "add":
            result = add(a, b)
        elif operation == "multiply":
            result = multiply(a, b)
        else:
            result = None
        
        self.history.append(f"{operation}({a}, {b}) = {result}")
        return result

# 실행될 때만 동작하는 코드
if __name__ == "__main__":
    print("math_utils 모듈이 직접 실행되었습니다.")
    print(f"PI 값: {PI}")
```

```python
# main.py 파일에서 모듈 사용

# 1. 전체 모듈 import
import math_utils
result = math_utils.add(3, 4)
print(result)  # 7

# 2. 특정 함수만 import
from math_utils import add, PI
result = add(5, 6)
print(f"결과: {result}, PI: {PI}")

# 3. 별칭 사용
import math_utils as math
result = math.multiply(3, 4)

# 4. 모든 것을 import (권장하지 않음)
from math_utils import *
calc = Calculator()
print(calc.calculate("add", 10, 20))
```

#### 5.1.2 내장 모듈 사용
```python
# datetime 모듈
import datetime
from datetime import datetime, timedelta

now = datetime.now()
print(f"현재 시간: {now}")

tomorrow = now + timedelta(days=1)
print(f"내일: {tomorrow}")

# random 모듈
import random

print(random.randint(1, 10))      # 1~10 사이 정수
print(random.choice([1, 2, 3, 4, 5]))  # 리스트에서 랜덤 선택
print(random.random())            # 0~1 사이 실수

# os 모듈
import os

print(os.getcwd())                # 현재 작업 디렉토리
print(os.listdir('.'))            # 현재 디렉토리 파일 목록

# sys 모듈
import sys

print(sys.version)                # Python 버전
print(sys.path)                   # 모듈 검색 경로

# math 모듈
import math

print(math.sqrt(16))              # 4.0
print(math.pi)                    # 3.141592653589793
print(math.ceil(4.3))             # 5 (올림)
print(math.floor(4.7))            # 4 (내림)

# json 모듈
import json

data = {"name": "Alice", "age": 25}
json_string = json.dumps(data)    # 딕셔너리를 JSON 문자열로
print(json_string)                # {"name": "Alice", "age": 25}

parsed_data = json.loads(json_string)  # JSON 문자열을 딕셔너리로
print(parsed_data)                # {'name': 'Alice', 'age': 25}
```

### 5.2 패키지

#### 5.2.1 패키지 구조 생성
```
my_package/
    __init__.py
    math_operations/
        __init__.py
        basic.py
        advanced.py
    string_operations/
        __init__.py
        formatting.py
        validation.py
```

```python
# my_package/__init__.py
"""
수학과 문자열 연산을 위한 패키지
"""
__version__ = "1.0.0"
__author__ = "Your Name"

# 패키지 수준에서 import할 수 있는 것들
from .math_operations.basic import add, subtract
from .string_operations.formatting import capitalize_words

# my_package/math_operations/__init__.py
from .basic import add, subtract, multiply, divide
from .advanced import power, sqrt

# my_package/math_operations/basic.py
def add(a, b):
    return a + b

def subtract(a, b):
    return a - b

def multiply(a, b):
    return a * b

def divide(a, b):
    if b == 0:
        raise ValueError("0으로 나눌 수 없습니다.")
    return a / b

# my_package/math_operations/advanced.py
import math

def power(base, exponent):
    return base ** exponent

def sqrt(number):
    return math.sqrt(number)

# my_package/string_operations/formatting.py
def capitalize_words(text):
    return ' '.join(word.capitalize() for word in text.split())

def remove_spaces(text):
    return text.replace(' ', '')
```

```python
# 패키지 사용 예시

# 1. 전체 패키지 import
import my_package
result = my_package.add(3, 4)

# 2. 서브패키지 import
from my_package.math_operations import basic
result = basic.multiply(3, 4)

# 3. 특정 모듈 import
from my_package.math_operations.advanced import power
result = power(2, 3)

# 4. 여러 모듈에서 import
from my_package.math_operations import add, subtract
from my_package.string_operations.formatting import capitalize_words

print(add(10, 5))
print(capitalize_words("hello world"))
```

#### 5.2.2 상대 import와 절대 import
```python
# my_package/math_operations/basic.py 내에서

# 절대 import
from my_package.string_operations.formatting import capitalize_words

# 상대 import
from ..string_operations.formatting import capitalize_words  # 상위 패키지에서
from .advanced import power  # 같은 패키지에서

# my_package/math_operations/calculator.py
from .basic import add, subtract  # 같은 디렉토리
from ..string_operations import formatting  # 상위 디렉토리의 다른 패키지

class Calculator:
    def __init__(self):
        self.result = 0
    
    def add(self, value):
        self.result = add(self.result, value)
        return self
    
    def subtract(self, value):
        self.result = subtract(self.result, value)
        return self
    
    def get_result(self):
        return self.result
```

## 6. 파일 입출력

### 6.1 파일 읽기와 쓰기

#### 6.1.1 기본 파일 조작
```python
# 파일 쓰기
with open('example.txt', 'w', encoding='utf-8') as file:
    file.write("안녕하세요!\n")
    file.write("Python 파일 입출력 예시입니다.\n")

# 파일 읽기
with open('example.txt', 'r', encoding='utf-8') as file:
    content = file.read()
    print(content)

# 줄 단위로 읽기
with open('example.txt', 'r', encoding='utf-8') as file:
    lines = file.readlines()
    for i, line in enumerate(lines, 1):
        print(f"줄 {i}: {line.strip()}")

# 한 줄씩 처리 (메모리 효율적)
with open('example.txt', 'r', encoding='utf-8') as file:
    for line in file:
        print(f"읽은 줄: {line.strip()}")

# 파일 추가 모드
with open('example.txt', 'a', encoding='utf-8') as file:
    file.write("추가된 내용입니다.\n")
```

#### 6.1.2 파일 모드와 옵션
```python
# 다양한 파일 모드
modes = {
    'r': '읽기 전용 (기본값)',
    'w': '쓰기 전용 (파일 내용 삭제)',
    'a': '추가 모드 (파일 끝에 추가)',
    'x': '배타적 생성 (파일이 이미 있으면 실패)',
    'b': '바이너리 모드 (rb, wb, ab)',
    't': '텍스트 모드 (기본값)',
    '+': '읽기+쓰기 모드'
}

# 바이너리 파일 처리
with open('image.jpg', 'rb') as file:
    binary_data = file.read()
    print(f"파일 크기: {len(binary_data)} 바이트")

# 바이너리 파일 복사
with open('image.jpg', 'rb') as src:
    with open('image_copy.jpg', 'wb') as dst:
        dst.write(src.read())

# 파일 존재 여부 확인
import os

if os.path.exists('example.txt'):
    print("파일이 존재합니다.")
    print(f"파일 크기: {os.path.getsize('example.txt')} 바이트")
```

#### 6.1.3 CSV 파일 처리
```python
import csv

# CSV 파일 쓰기
students = [
    ['이름', '나이', '성적'],
    ['Alice', 20, 85],
    ['Bob', 22, 92],
    ['Charlie', 21, 78]
]

with open('students.csv', 'w', newline='', encoding='utf-8') as file:
    writer = csv.writer(file)
    writer.writerows(students)

# CSV 파일 읽기
with open('students.csv', 'r', encoding='utf-8') as file:
    reader = csv.reader(file)
    for row in reader:
        print(row)

# 딕셔너리로 CSV 처리
with open('students.csv', 'r', encoding='utf-8') as file:
    reader = csv.DictReader(file)
    for row in reader:
        print(f"이름: {row['이름']}, 나이: {row['나이']}, 성적: {row['성적']}")

# 딕셔너리로 CSV 쓰기
students_dict = [
    {'이름': 'David', '나이': 23, '성적': 88},
    {'이름': 'Eve', '나이': 20, '성적': 95}
]

with open('students_dict.csv', 'w', newline='', encoding='utf-8') as file:
    fieldnames = ['이름', '나이', '성적']
    writer = csv.DictWriter(file, fieldnames=fieldnames)
    writer.writeheader()
    writer.writerows(students_dict)
```

#### 6.1.4 JSON 파일 처리
```python
import json

# 데이터 준비
data = {
    "students": [
        {"name": "Alice", "age": 20, "grades": [85, 92, 78]},
        {"name": "Bob", "age": 22, "grades": [92, 88, 95]},
        {"name": "Charlie", "age": 21, "grades": [78, 85, 90]}
    ],
    "course": "Python Programming",
    "semester": "2024-1"
}

# JSON 파일 쓰기
with open('students.json', 'w', encoding='utf-8') as file:
    json.dump(data, file, ensure_ascii=False, indent=2)

# JSON 파일 읽기
with open('students.json', 'r', encoding='utf-8') as file:
    loaded_data = json.load(file)
    print(f"과목: {loaded_data['course']}")
    for student in loaded_data['students']:
        avg_grade = sum(student['grades']) / len(student['grades'])
        print(f"{student['name']}: 평균 {avg_grade:.1f}점")

# JSON 문자열 처리
json_string = json.dumps(data, ensure_ascii=False, indent=2)
print("JSON 문자열:")
print(json_string)

parsed_data = json.loads(json_string)
print(f"파싱된 데이터 타입: {type(parsed_data)}")
```

### 6.2 디렉토리와 경로 조작
```python
import os
import shutil
from pathlib import Path

# os 모듈 사용
current_dir = os.getcwd()
print(f"현재 디렉토리: {current_dir}")

# 디렉토리 생성
os.makedirs('test_dir/sub_dir', exist_ok=True)

# 파일/디렉토리 목록
files = os.listdir('.')
for file in files:
    if os.path.isfile(file):
        print(f"파일: {file}")
    elif os.path.isdir(file):
        print(f"디렉토리: {file}")

# 경로 조작
file_path = os.path.join('test_dir', 'sub_dir', 'test.txt')
print(f"경로: {file_path}")
print(f"디렉토리: {os.path.dirname(file_path)}")
print(f"파일명: {os.path.basename(file_path)}")
print(f"확장자: {os.path.splitext(file_path)[1]}")

# pathlib 사용 (Python 3.4+, 더 직관적)
path = Path('test_dir') / 'sub_dir' / 'test.txt'
print(f"경로: {path}")
print(f"부모 디렉토리: {path.parent}")
print(f"파일명: {path.name}")
print(f"확장자: {path.suffix}")

# 파일 생성
path.parent.mkdir(parents=True, exist_ok=True)
path.write_text("테스트 내용", encoding='utf-8')

# 파일 정보
if path.exists():
    print(f"파일 크기: {path.stat().st_size} 바이트")
    print(f"파일 내용: {path.read_text(encoding='utf-8')}")

# 디렉토리 순회
for file_path in Path('.').glob('*.py'):
    print(f"Python 파일: {file_path}")

for file_path in Path('.').rglob('*.txt'):  # 재귀적 검색
    print(f"텍스트 파일: {file_path}")

# 파일/디렉토리 이동과 복사
shutil.copy('students.csv', 'test_dir/students_backup.csv')  # 파일 복사
shutil.move('test_dir/students_backup.csv', 'test_dir/sub_dir/')  # 파일 이동

# 디렉토리 전체 복사
shutil.copytree('test_dir', 'test_dir_copy')

# 디렉토리 삭제
shutil.rmtree('test_dir_copy')
```

## 7. 내장 함수와 표준 라이브러리

### 7.1 주요 내장 함수

#### 7.1.1 기본 내장 함수
```python
# 수학 관련
print(abs(-5))           # 5 (절댓값)
print(round(3.14159, 2)) # 3.14 (반올림)
print(pow(2, 3))         # 8 (거듭제곱)
print(divmod(17, 5))     # (3, 2) (몫과 나머지)

# 형변환
print(int("123"))        # 123
print(float("3.14"))     # 3.14
print(str(42))           # "42"
print(bool(1))           # True
print(list("hello"))     # ['h', 'e', 'l', 'l', 'o']
print(tuple([1, 2, 3]))  # (1, 2, 3)
print(set([1, 2, 2, 3])) # {1, 2, 3}

# 시퀀스 관련
numbers = [1, 2, 3, 4, 5]
print(len(numbers))      # 5 (길이)
print(max(numbers))      # 5 (최댓값)
print(min(numbers))      # 1 (최솟값)
print(sum(numbers))      # 15 (합계)
print(sorted(numbers, reverse=True))  # [5, 4, 3, 2, 1]

# 기타 유용한 함수
print(any([False, True, False]))  # True (하나라도 True면)
print(all([True, True, False]))   # False (모두 True여야)
print(zip([1, 2, 3], ['a', 'b', 'c']))  # zip 객체
print(list(zip([1, 2, 3], ['a', 'b', 'c'])))  # [(1, 'a'), (2, 'b'), (3, 'c')]

# enumerate
fruits = ['apple', 'banana', 'orange']
for index, fruit in enumerate(fruits, start=1):
    print(f"{index}. {fruit}")

# range
print(list(range(5)))         # [0, 1, 2, 3, 4]
print(list(range(2, 8)))      # [2, 3, 4, 5, 6, 7]
print(list(range(0, 10, 2)))  # [0, 2, 4, 6, 8]
```

#### 7.1.2 고급 내장 함수
```python
# map, filter, reduce 예시
numbers = [1, 2, 3, 4, 5]

# map: 각 요소에 함수 적용
squares = list(map(lambda x: x**2, numbers))
print(squares)  # [1, 4, 9, 16, 25]

# filter: 조건을 만족하는 요소만 필터링
evens = list(filter(lambda x: x % 2 == 0, numbers))
print(evens)  # [2, 4]

# reduce: 누적 연산
from functools import reduce
total = reduce(lambda x, y: x + y, numbers)
print(total)  # 15

# isinstance, hasattr, getattr
class Person:
    def __init__(self, name):
        self.name = name
    
    def greet(self):
        return f"Hello, I'm {self.name}"

person = Person("Alice")

print(isinstance(person, Person))        # True
print(hasattr(person, 'name'))          # True
print(hasattr(person, 'age'))           # False
print(getattr(person, 'name'))          # "Alice"
print(getattr(person, 'age', 'Unknown')) # "Unknown" (기본값)

# vars, dir
print(vars(person))  # {'name': 'Alice'} (객체의 __dict__)
print(dir(person))   # 객체의 모든 속성과 메서드 리스트

# id, type
print(id(person))    # 객체의 메모리 주소
print(type(person))  # <class '__main__.Person'>

# globals, locals
def test_function():
    local_var = "지역 변수"
    print("지역 변수들:", locals())

global_var = "전역 변수"
print("전역 변수들 (일부):", {k: v for k, v in globals().items() if not k.startswith('_')})
test_function()
```

### 7.2 중요한 표준 라이브러리

#### 7.2.1 collections 모듈
```python
from collections import Counter, defaultdict, deque, namedtuple, OrderedDict

# Counter: 개수 세기
text = "hello world"
counter = Counter(text)
print(counter)  # Counter({'l': 3, 'o': 2, 'h': 1, 'e': 1, ' ': 1, 'w': 1, 'r': 1, 'd': 1})
print(counter.most_common(3))  # [('l', 3), ('o', 2), ('h', 1)]

words = ['apple', 'banana', 'apple', 'orange', 'banana', 'apple']
word_count = Counter(words)
print(word_count['apple'])  # 3

# defaultdict: 기본값이 있는 딕셔너리
dd = defaultdict(list)
dd['fruits'].append('apple')
dd['fruits'].append('banana')
print(dd)  # defaultdict(<class 'list'>, {'fruits': ['apple', 'banana']})

# 그룹화 예시
students = [('Alice', 'Math'), ('Bob', 'Science'), ('Charlie', 'Math'), ('David', 'Science')]
groups = defaultdict(list)
for name, subject in students:
    groups[subject].append(name)
print(dict(groups))  # {'Math': ['Alice', 'Charlie'], 'Science': ['Bob', 'David']}

# deque: 양방향 큐
dq = deque([1, 2, 3])
dq.appendleft(0)    # 왼쪽에 추가
dq.append(4)        # 오른쪽에 추가
print(dq)           # deque([0, 1, 2, 3, 4])

print(dq.popleft()) # 0 (왼쪽에서 제거)
print(dq.pop())     # 4 (오른쪽에서 제거)
print(dq)           # deque([1, 2, 3])

# namedtuple: 이름이 있는 튜플
Point = namedtuple('Point', ['x', 'y'])
p = Point(3, 4)
print(f"x: {p.x}, y: {p.y}")  # x: 3, y: 4
print(p._asdict())             # {'x': 3, 'y': 4}

Person = namedtuple('Person', 'name age city')
person = Person('Alice', 25, 'Seoul')
print(person.name)             # Alice
```

#### 7.2.2 itertools 모듈
```python
import itertools

# count: 무한 카운터
counter = itertools.count(10, 2)  # 10부터 2씩 증가
for i, num in enumerate(counter):
    if i >= 5:
        break
    print(num)  # 10, 12, 14, 16, 18

# cycle: 무한 반복
colors = itertools.cycle(['red', 'green', 'blue'])
for i, color in enumerate(colors):
    if i >= 7:
        break
    print(color)  # red, green, blue, red, green, blue, red

# repeat: 값 반복
repeated = list(itertools.repeat('hello', 3))
print(repeated)  # ['hello', 'hello', 'hello']

# chain: 여러 이터러블 연결
list1 = [1, 2, 3]
list2 = [4, 5, 6]
list3 = [7, 8, 9]
chained = list(itertools.chain(list1, list2, list3))
print(chained)  # [1, 2, 3, 4, 5, 6, 7, 8, 9]

# combinations: 조합
items = ['A', 'B', 'C', 'D']
for combo in itertools.combinations(items, 2):
    print(combo)  # ('A', 'B'), ('A', 'C'), ('A', 'D'), ('B', 'C'), ('B', 'D'), ('C', 'D')

# permutations: 순열
for perm in itertools.permutations(['A', 'B', 'C'], 2):
    print(perm)  # ('A', 'B'), ('A', 'C'), ('B', 'A'), ('B', 'C'), ('C', 'A'), ('C', 'B')

# combinations_with_replacement: 중복 허용 조합
for combo in itertools.combinations_with_replacement(['A', 'B'], 2):
    print(combo)  # ('A', 'A'), ('A', 'B'), ('B', 'B')

# product: 데카르트 곱
for prod in itertools.product(['A', 'B'], [1, 2]):
    print(prod)  # ('A', 1), ('A', 2), ('B', 1), ('B', 2)

# groupby: 그룹화
data = [('A', 1), ('A', 2), ('B', 3), ('B', 4), ('C', 5)]
for key, group in itertools.groupby(data, key=lambda x: x[0]):
    print(f"{key}: {list(group)}")
# A: [('A', 1), ('A', 2)]
# B: [('B', 3), ('B', 4)]
# C: [('C', 5)]

# takewhile, dropwhile: 조건부 필터링
numbers = [1, 3, 5, 8, 10, 12, 7, 9]
taken = list(itertools.takewhile(lambda x: x < 8, numbers))
print(taken)  # [1, 3, 5] (조건을 만족하는 동안만)

dropped = list(itertools.dropwhile(lambda x: x < 8, numbers))
print(dropped)  # [8, 10, 12, 7, 9] (조건을 만족하지 않는 첫 번째부터)
```

#### 7.2.3 datetime 모듈
```python
from datetime import datetime, date, time, timedelta, timezone
import calendar

# 현재 날짜와 시간
now = datetime.now()
today = date.today()
current_time = datetime.now().time()

print(f"현재 날짜시간: {now}")
print(f"오늘 날짜: {today}")
print(f"현재 시간: {current_time}")

# 특정 날짜/시간 생성
specific_date = date(2024, 12, 25)
specific_datetime = datetime(2024, 12, 25, 14, 30, 0)
specific_time = time(14, 30, 0)

print(f"크리스마스: {specific_date}")
print(f"특정 시간: {specific_datetime}")

# 날짜 계산
tomorrow = today + timedelta(days=1)
week_later = today + timedelta(weeks=1)
hour_later = now + timedelta(hours=1)

print(f"내일: {tomorrow}")
print(f"일주일 후: {week_later}")
print(f"한 시간 후: {hour_later}")

# 날짜 차이 계산
birthday = date(2000, 5, 15)
age_days = today - birthday
print(f"태어난 지 {age_days.days}일 지났습니다.")

# 문자열 변환
date_string = now.strftime("%Y-%m-%d %H:%M:%S")
print(f"포맷된 날짜: {date_string}")

korean_format = now.strftime("%Y년 %m월 %d일 %H시 %M분")
print(f"한국식 포맷: {korean_format}")

# 문자열에서 날짜 파싱
date_str = "2024-03-15 14:30:00"
parsed_date = datetime.strptime(date_str, "%Y-%m-%d %H:%M:%S")
print(f"파싱된 날짜: {parsed_date}")

# 요일 정보
weekday = today.weekday()  # 0=월요일, 6=일요일
weekday_name = calendar.day_name[weekday]
print(f"오늘은 {weekday_name}입니다.")

# 월 정보
month_name = calendar.month_name[today.month]
print(f"이번 달은 {month_name}입니다.")

# 윤년 확인
print(f"2024년은 윤년인가? {calendar.isleap(2024)}")

# 타임존 처리
utc_now = datetime.now(timezone.utc)
print(f"UTC 시간: {utc_now}")

# 월 달력 출력
print(calendar.month(2024, 3))
```

#### 7.2.4 re 모듈 (정규표현식)
```python
import re

# 기본 패턴 매칭
text = "전화번호: 010-1234-5678, 이메일: user@example.com"

# search: 첫 번째 매치 찾기
phone_pattern = r'\d{3}-\d{4}-\d{4}'
phone_match = re.search(phone_pattern, text)
if phone_match:
    print(f"전화번호: {phone_match.group()}")  # 010-1234-5678

# findall: 모든 매치 찾기
email_pattern = r'\w+@\w+\.\w+'
emails = re.findall(email_pattern, text)
print(f"이메일들: {emails}")  # ['user@example.com']

# 그룹 사용
phone_pattern_groups = r'(\d{3})-(\d{4})-(\d{4})'
match = re.search(phone_pattern_groups, text)
if match:
    print(f"전체: {match.group(0)}")    # 010-1234-5678
    print(f"첫 번째: {match.group(1)}") # 010
    print(f"두 번째: {match.group(2)}") # 1234
    print(f"세 번째: {match.group(3)}") # 5678

# 이름 있는 그룹
pattern_named = r'(?P<area>\d{3})-(?P<exchange>\d{4})-(?P<number>\d{4})'
match = re.search(pattern_named, text)
if match:
    print(f"지역번호: {match.group('area')}")

# 문자열 치환
text = "안녕하세요. 제 전화번호는 010-1234-5678입니다."
masked = re.sub(r'\d{3}-\d{4}-\d{4}', 'XXX-XXXX-XXXX', text)
print(masked)  # "안녕하세요. 제 전화번호는 XXX-XXXX-XXXX입니다."

# split: 패턴으로 문자열 분리
text = "apple,banana;orange:grape"
fruits = re.split(r'[,;:]', text)
print(fruits)  # ['apple', 'banana', 'orange', 'grape']

# 컴파일된 패턴 (성능 향상)
email_regex = re.compile(r'\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Z|a-z]{2,}\b')
text = "연락처: alice@example.com, bob@test.org"
emails = email_regex.findall(text)
print(emails)  # ['alice@example.com', 'bob@test.org']

# 유용한 패턴 예시
patterns = {
    'email': r'\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Z|a-z]{2,}\b',
    'phone': r'\d{2,3}-\d{3,4}-\d{4}',
    'url': r'https?://(?:[-\w.])+(?:[:\d]+)?(?:/(?:[\w/_.])*(?:\?(?:[\w&=%.])*)?(?:#(?:\w*))?)?',
    'ip': r'\b(?:[0-9]{1,3}\.){3}[0-9]{1,3}\b',
    'korean': r'[가-힣]+',
    'number': r'-?\d+(?:\.\d+)?'
}

test_text = """
웹사이트: https://www.example.com
이메일: test@domain.co.kr
전화: 02-1234-5678
IP: 192.168.1.1
이름: 홍길동
가격: -1234.56
"""

for name, pattern in patterns.items():
    matches = re.findall(pattern, test_text)
    print(f"{name}: {matches}")
```

#### 7.2.5 random 모듈
```python
import random

# 기본 랜덤 함수들
print(random.random())           # 0.0 ~ 1.0 사이 실수
print(random.randint(1, 10))     # 1 ~ 10 사이 정수
print(random.randrange(0, 10, 2)) # 0, 2, 4, 6, 8 중 하나
print(random.uniform(1.0, 10.0)) # 1.0 ~ 10.0 사이 실수

# 시퀀스에서 선택
fruits = ['apple', 'banana', 'orange', 'grape']
print(random.choice(fruits))      # 랜덤하게 하나 선택
print(random.choices(fruits, k=3)) # 중복 허용하여 3개 선택
print(random.sample(fruits, 2))   # 중복 없이 2개 선택

# 가중치가 있는 선택
weights = [10, 5, 1, 1]  # apple이 가장 높은 확률
print(random.choices(fruits, weights=weights, k=5))

# 리스트 섞기
numbers = list(range(10))
print(f"원본: {numbers}")
random.shuffle(numbers)
print(f"섞인 후: {numbers}")

# 시드 설정 (재현 가능한 랜덤)
random.seed(42)
print(random.randint(1, 100))  # 항상 같은 값

random.seed(42)  # 같은 시드
print(random.randint(1, 100))  # 위와 같은 값

# 정규분포 랜덤
print(random.gauss(100, 15))     # 평균 100, 표준편차 15인 정규분포
print(random.normalvariate(100, 15))  # 위와 동일

# 랜덤 문자열 생성
import string

def generate_password(length=8):
    characters = string.ascii_letters + string.digits + "!@#$%^&*"
    return ''.join(random.choices(characters, k=length))

print(f"랜덤 비밀번호: {generate_password(12)}")

# 랜덤 데이터 생성
def generate_sample_data(n=10):
    names = ['Alice', 'Bob', 'Charlie', 'David', 'Eve']
    departments = ['Engineering', 'Marketing', 'Sales', 'HR']
    
    data = []
    for _ in range(n):
        person = {
            'name': random.choice(names),
            'age': random.randint(22, 65),
            'department': random.choice(departments),
            'salary': random.randint(30000, 120000)
        }
        data.append(person)
    return data

sample_data = generate_sample_data(5)
for person in sample_data:
    print(person)
```

#### 7.2.6 pathlib 모듈 (현대적 경로 처리)
```python
from pathlib import Path
import shutil

# Path 객체 생성
current_dir = Path.cwd()  # 현재 디렉토리
home_dir = Path.home()    # 홈 디렉토리
file_path = Path('data') / 'files' / 'example.txt'

print(f"현재 디렉토리: {current_dir}")
print(f"홈 디렉토리: {home_dir}")
print(f"파일 경로: {file_path}")

# 경로 정보
print(f"부모 디렉토리: {file_path.parent}")
print(f"파일명: {file_path.name}")
print(f"확장자: {file_path.suffix}")
print(f"확장자 제외 이름: {file_path.stem}")
print(f"모든 확장자: {file_path.suffixes}")

# 절대 경로와 상대 경로
abs_path = file_path.absolute()
print(f"절대 경로: {abs_path}")

# 경로 존재 여부 확인
if file_path.exists():
    print("파일이 존재합니다.")
else:
    print("파일이 존재하지 않습니다.")

# 디렉토리와 파일 구분
path = Path('.')
if path.is_dir():
    print("디렉토리입니다.")
elif path.is_file():
    print("파일입니다.")

# 디렉토리 생성
new_dir = Path('test_directory')
new_dir.mkdir(exist_ok=True)  # 이미 있어도 에러 없음

nested_dir = Path('test') / 'nested' / 'directory'
nested_dir.mkdir(parents=True, exist_ok=True)  # 부모 디렉토리도 생성

# 파일 읽기/쓰기
text_file = Path('example.txt')
text_file.write_text("안녕하세요!\nPython pathlib 예시입니다.", encoding='utf-8')
content = text_file.read_text(encoding='utf-8')
print(f"파일 내용:\n{content}")

# 바이너리 파일
binary_file = Path('example.bin')
binary_file.write_bytes(b'\x00\x01\x02\x03')
binary_content = binary_file.read_bytes()
print(f"바이너리 내용: {binary_content}")

# 파일 목록 순회
for file in Path('.').iterdir():
    if file.is_file():
        print(f"파일: {file.name}")
    elif file.is_dir():
        print(f"디렉토리: {file.name}")

# 패턴 매칭으로 파일 찾기
python_files = list(Path('.').glob('*.py'))
print(f"Python 파일들: {python_files}")

# 재귀적 검색
all_text_files = list(Path('.').rglob('*.txt'))
print(f"모든 텍스트 파일들: {all_text_files}")

# 파일 정보
if text_file.exists():
    stat = text_file.stat()
    print(f"파일 크기: {stat.st_size} 바이트")
    print(f"수정 시간: {stat.st_mtime}")
    
    # 파일 권한 (Unix/Linux)
    print(f"권한: {oct(stat.st_mode)}")

# 파일 이동과 이름 변경
old_name = Path('example.txt')
new_name = Path('renamed_example.txt')
if old_name.exists():
    old_name.rename(new_name)

# 파일 복사 (shutil 필요)
if new_name.exists():
    shutil.copy(new_name, 'copied_example.txt')

# 임시 파일/디렉토리
import tempfile

with tempfile.TemporaryDirectory() as temp_dir:
    temp_path = Path(temp_dir)
    temp_file = temp_path / 'temp.txt'
    temp_file.write_text('임시 파일입니다.')
    print(f"임시 파일 위치: {temp_file}")
    print(f"임시 파일 내용: {temp_file.read_text()}")
# with 블록을 벗어나면 임시 디렉토리 자동 삭제

# 정리
for cleanup_file in ['renamed_example.txt', 'copied_example.txt', 'example.bin']:
    Path(cleanup_file).unlink(missing_ok=True)  # 파일 삭제
    
if new_dir.exists():
    shutil.rmtree(new_dir)  # 디렉토리 삭제
```

## 8. 예외처리

### 8.1 예외의 기본 개념

#### 8.1.1 try-except 기본 구조
```python
# 기본 예외 처리
try:
    number = int(input("숫자를 입력하세요: "))
    result = 10 / number
    print(f"결과: {result}")
except ValueError:
    print("올바른 숫자를 입력해주세요.")
except ZeroDivisionError:
    print("0으로 나눌 수 없습니다.")

# 여러 예외를 한 번에 처리
try:
    number = int(input("숫자를 입력하세요: "))
    result = 10 / number
    print(f"결과: {result}")
except (ValueError, ZeroDivisionError) as e:
    print(f"오류가 발생했습니다: {e}")

# 모든 예외 처리 (권장하지 않음)
try:
    # 위험한 코드
    risky_operation()
except Exception as e:
    print(f"예상치 못한 오류: {e}")

# 예외 정보 없이 처리
try:
    risky_operation()
except:
    print("오류가 발생했습니다.")  # 어떤 오류인지 알 수 없음
```

#### 8.1.2 else와 finally 절
```python
def safe_divide(a, b):
    try:
        result = a / b
    except ZeroDivisionError:
        print("0으로 나눌 수 없습니다.")
        return None
    except TypeError:
        print("숫자만 입력 가능합니다.")
        return None
    else:
        # 예외가 발생하지 않았을 때만 실행
        print("나눗셈이 성공적으로 완료되었습니다.")
        return result
    finally:
        # 예외 발생 여부와 관계없이 항상 실행
        print("나눗셈 연산을 시도했습니다.")

print(safe_divide(10, 2))   # 정상 실행
print(safe_divide(10, 0))   # ZeroDivisionError
print(safe_divide(10, "a")) # TypeError

# 파일 처리에서의 finally 활용
def read_file(filename):
    file = None
    try:
        file = open(filename, 'r', encoding='utf-8')
        content = file.read()
        return content
    except FileNotFoundError:
        print(f"파일 '{filename}'을 찾을 수 없습니다.")
        return None
    except PermissionError:
        print(f"파일 '{filename}'에 접근 권한이 없습니다.")
        return None
    finally:
        # 파일이 열려있다면 반드시 닫기
        if file and not file.closed:
            file.close()
            print("파일을 닫았습니다.")

# with문을 사용하면 더 간단 (권장)
def read_file_better(filename):
    try:
        with open(filename, 'r', encoding='utf-8') as file:
            return file.read()
    except FileNotFoundError:
        print(f"파일 '{filename}'을 찾을 수 없습니다.")
        return None
    except PermissionError:
        print(f"파일 '{filename}'에 접근 권한이 없습니다.")
        return None
    # with문이 자동으로 파일을 닫아줌
```

### 8.2 주요 내장 예외들

#### 8.2.1 일반적인 예외들
```python
# ValueError: 타입은 맞지만 값이 부적절할 때
try:
    number = int("abc")  # 문자열을 숫자로 변환 불가
except ValueError as e:
    print(f"ValueError: {e}")

try:
    import math
    result = math.sqrt(-1)  # 음수의 제곱근
except ValueError as e:
    print(f"ValueError: {e}")

# TypeError: 타입이 맞지 않을 때
try:
    result = "hello" + 5  # 문자열과 숫자 더하기 불가
except TypeError as e:
    print(f"TypeError: {e}")

try:
    numbers = [1, 2, 3]
    numbers[1.5]  # 인덱스는 정수여야 함
except TypeError as e:
    print(f"TypeError: {e}")

# IndexError: 인덱스가 범위를 벗어났을 때
try:
    numbers = [1, 2, 3]
    print(numbers[5])  # 인덱스 5는 존재하지 않음
except IndexError as e:
    print(f"IndexError: {e}")

# KeyError: 딕셔너리에 키가 없을 때
try:
    person = {"name": "Alice", "age": 25}
    print(person["height"])  # 'height' 키가 없음
except KeyError as e:
    print(f"KeyError: {e}")

# AttributeError: 객체에 속성이나 메서드가 없을 때
try:
    number = 42
    number.append(1)  # 정수에는 append 메서드가 없음
except AttributeError as e:
    print(f"AttributeError: {e}")

# FileNotFoundError: 파일이 존재하지 않을 때
try:
    with open("nonexistent_file.txt", "r") as file:
        content = file.read()
except FileNotFoundError as e:
    print(f"FileNotFoundError: {e}")

# PermissionError: 권한이 없을 때
try:
    with open("/root/restricted_file.txt", "w") as file:
        file.write("test")
except PermissionError as e:
    print(f"PermissionError: {e}")

# ImportError/ModuleNotFoundError: 모듈을 찾을 수 없을 때
try:
    import nonexistent_module
except ImportError as e:
    print(f"ImportError: {e}")
```

#### 8.2.2 예외 계층 구조
```python
# 예외 계층을 이용한 처리
def handle_exceptions():
    try:
        # 다양한 오류가 발생할 수 있는 코드
        user_input = input("숫자를 입력하세요: ")
        number = int(user_input)
        result = 10 / number
        items = [1, 2, 3]
        print(items[number])
    except ValueError:
        print("숫자 형식이 올바르지 않습니다.")
    except ZeroDivisionError:
        print("0으로 나눌 수 없습니다.")
    except IndexError:
        print("리스트 인덱스가 범위를 벗어났습니다.")
    except ArithmeticError:  # ZeroDivisionError의 상위 클래스
        print("산술 연산 오류가 발생했습니다.")
    except LookupError:      # IndexError, KeyError의 상위 클래스
        print("조회 오류가 발생했습니다.")
    except Exception as e:   # 모든 예외의 상위 클래스
        print(f"예상치 못한 오류: {e}")

# 예외 타입 확인
def check_exception_type():
    try:
        result = 10 / 0
    except Exception as e:
        print(f"예외 타입: {type(e).__name__}")
        print(f"예외 메시지: {str(e)}")
        print(f"예외 args: {e.args}")
        
        # 특정 예외인지 확인
        if isinstance(e, ZeroDivisionError):
            print("이것은 ZeroDivisionError입니다.")

check_exception_type()
```

### 8.3 사용자 정의 예외

#### 8.3.1 커스텀 예외 클래스
```python
# 기본 커스텀 예외
class CustomError(Exception):
    """사용자 정의 예외"""
    pass

class InvalidAgeError(Exception):
    """나이가 유효하지 않을 때 발생하는 예외"""
    def __init__(self, age, message="나이가 유효하지 않습니다"):
        self.age = age
        self.message = message
        super().__init__(self.message)
    
    def __str__(self):
        return f"{self.message}: {self.age}"

class BankAccountError(Exception):
    """은행 계좌 관련 예외의 기본 클래스"""
    pass

class InsufficientFundsError(BankAccountError):
    """잔액 부족 시 발생하는 예외"""
    def __init__(self, balance, amount):
        self.balance = balance
        self.amount = amount
        message = f"잔액 부족: 현재 잔액 {balance}원, 요청 금액 {amount}원"
        super().__init__(message)

class InvalidAccountError(BankAccountError):
    """잘못된 계좌번호일 때 발생하는 예외"""
    pass

# 커스텀 예외 사용 예시
class Person:
    def __init__(self, name, age):
        self.name = name
        if not self.is_valid_age(age):
            raise InvalidAgeError(age)
        self.age = age
    
    @staticmethod
    def is_valid_age(age):
        return isinstance(age, int) and 0 <= age <= 150

class BankAccount:
    def __init__(self, account_number, initial_balance=0):
        self.account_number = account_number
        self.balance = initial_balance
    
    def withdraw(self, amount):
        if amount > self.balance:
            raise InsufficientFundsError(self.balance, amount)
        self.balance -= amount
        return self.balance
    
    def deposit(self, amount):
        if amount <= 0:
            raise ValueError("입금 금액은 0보다 커야 합니다")
        self.balance += amount
        return self.balance

# 사용 예시
try:
    person = Person("Alice", -5)
except InvalidAgeError as e:
    print(f"Person 생성 실패: {e}")

try:
    account = BankAccount("123456", 1000)
    account.withdraw(1500)
except InsufficientFundsError as e:
    print(f"출금 실패: {e}")
except BankAccountError as e:
    print(f"계좌 오류: {e}")

try:
    account.deposit(-100)
except ValueError as e:
    print(f"입금 실패: {e}")
```

#### 8.3.2 예외 체이닝
```python
# 예외 체이닝: 원래 예외를 유지하면서 새 예외 발생
class DataProcessingError(Exception):
    """데이터 처리 중 발생하는 예외"""
    pass

def process_data(data):
    try:
        # 데이터 처리 중 오류 발생
        result = int(data) / 0
        return result
    except (ValueError, ZeroDivisionError) as e:
        # 원래 예외를 체이닝하여 새 예외 발생
        raise DataProcessingError("데이터 처리 중 오류가 발생했습니다") from e

def advanced_processing(data):
    try:
        return process_data(data)
    except DataProcessingError as e:
        print(f"고급 처리 실패: {e}")
        print(f"원인: {e.__cause__}")
        print(f"원인 타입: {type(e.__cause__).__name__}")

# 예외 체이닝 테스트
try:
    advanced_processing("invalid")
except Exception as e:
    print(f"\n전체 예외 체인:")
    current = e
    while current:
        print(f"- {type(current).__name__}: {current}")
        current = current.__cause__
```

# Python 기본 문법 완전 정리

## 1. 변수와 자료형

### 1.1 변수 선언과 할당
```python
# 변수 선언 (타입 지정 없이)
name = "Alice"
age = 25
height = 165.5
is_student = True

# 다중 할당
x, y, z = 1, 2, 3
a = b = c = 10

# 변수명 규칙
valid_name = "good"      # 문자, 숫자, _ 사용 가능
_private = "private"     # _로 시작 가능
number123 = "good"       # 숫자 포함 가능
# 2invalid = "bad"       # 숫자로 시작 불가
# my-var = "bad"         # - 사용 불가
```

### 1.2 기본 자료형

#### 1.2.1 숫자형 (Numbers)
```python
# 정수 (int)
integer_num = 42
big_integer = 1234567890123456789  # 임의 크기 지원

# 실수 (float)
float_num = 3.14
scientific = 1.23e-4  # 과학적 표기법

# 복소수 (complex)
complex_num = 3 + 4j

# 진법 표현
binary = 0b1010      # 2진법 (10)
octal = 0o12         # 8진법 (10)
hexadecimal = 0xa    # 16진법 (10)

# 타입 확인
print(type(integer_num))  # <class 'int'>
print(isinstance(float_num, float))  # True
```

#### 1.2.2 문자열 (String)
```python
# 문자열 생성
single_quote = 'Hello'
double_quote = "World"
triple_quote = """여러 줄
문자열
가능"""

# 문자열 연산
greeting = "Hello" + " " + "World"  # 연결
repeat = "Ha" * 3                   # 반복: "HaHaHa"

# 문자열 인덱싱과 슬라이싱
text = "Python"
print(text[0])     # 'P' (첫 번째 문자)
print(text[-1])    # 'n' (마지막 문자)
print(text[0:3])   # 'Pyt' (0부터 2까지)
print(text[2:])    # 'thon' (2부터 끝까지)
print(text[:4])    # 'Pyth' (처음부터 3까지)
print(text[::2])   # 'Pto' (2칸씩 건너뛰기)

# 문자열 메서드
name = "  Alice Bob  "
print(name.strip())           # "Alice Bob" (공백 제거)
print(name.upper())           # "  ALICE BOB  "
print(name.lower())           # "  alice bob  "
print(name.replace("Alice", "Charlie"))  # "  Charlie Bob  "
print(name.split())           # ['Alice', 'Bob']
print("o" in "Hello")         # True (포함 여부)

# 문자열 포매팅
name = "Alice"
age = 25

# 1) % 포매팅 (구식)
print("이름: %s, 나이: %d" % (name, age))

# 2) .format() 메서드
print("이름: {}, 나이: {}".format(name, age))
print("이름: {name}, 나이: {age}".format(name=name, age=age))

# 3) f-string (Python 3.6+, 추천)
print(f"이름: {name}, 나이: {age}")
print(f"계산: {2 + 3}")
```

#### 1.2.3 불린형 (Boolean)
```python
# 불린값
is_true = True
is_false = False

# 불린 연산
print(True and False)  # False
print(True or False)   # True
print(not True)        # False

# 다른 타입의 불린 변환
print(bool(1))         # True
print(bool(0))         # False
print(bool(""))        # False (빈 문자열)
print(bool("hello"))   # True
print(bool([]))        # False (빈 리스트)
print(bool([1, 2]))    # True
```

### 1.3 컬렉션 자료형

#### 1.3.1 리스트 (List)
```python
# 리스트 생성
numbers = [1, 2, 3, 4, 5]
mixed = [1, "hello", 3.14, True]
empty_list = []
nested = [[1, 2], [3, 4], [5, 6]]

# 리스트 인덱싱과 슬라이싱
print(numbers[0])      # 1
print(numbers[-1])     # 5
print(numbers[1:4])    # [2, 3, 4]

# 리스트 메서드
fruits = ["apple", "banana"]
fruits.append("orange")           # 끝에 추가
fruits.insert(1, "grape")         # 특정 위치에 삽입
fruits.remove("banana")           # 값으로 제거
popped = fruits.pop()             # 마지막 요소 제거 후 반환
fruits.extend(["kiwi", "mango"])  # 여러 요소 추가

print(fruits)  # ['apple', 'grape', 'orange', 'kiwi', 'mango']
print(len(fruits))      # 길이
print(fruits.count("apple"))  # 개수 세기
print(fruits.index("grape"))  # 인덱스 찾기

# 리스트 정렬
numbers = [3, 1, 4, 1, 5]
numbers.sort()          # 원본 수정
print(numbers)          # [1, 1, 3, 4, 5]

numbers = [3, 1, 4, 1, 5]
sorted_nums = sorted(numbers)  # 새 리스트 반환
print(sorted_nums)      # [1, 1, 3, 4, 5]
print(numbers)          # [3, 1, 4, 1, 5] (원본 유지)

# 리스트 컴프리헨션
squares = [x**2 for x in range(5)]          # [0, 1, 4, 9, 16]
evens = [x for x in range(10) if x % 2 == 0]  # [0, 2, 4, 6, 8]
```

#### 1.3.2 튜플 (Tuple)
```python
# 튜플 생성 (불변)
coordinates = (10, 20)
single_tuple = (42,)  # 단일 요소 튜플은 쉼표 필요
empty_tuple = ()

# 튜플 언패킹
x, y = coordinates
print(f"x: {x}, y: {y}")  # x: 10, y: 20

# 튜플은 수정 불가
# coordinates[0] = 30  # TypeError 발생

# 튜플 메서드
numbers = (1, 2, 3, 2, 4, 2)
print(numbers.count(2))   # 3
print(numbers.index(3))   # 2
```

#### 1.3.3 딕셔너리 (Dictionary)
```python
# 딕셔너리 생성
person = {
    "name": "Alice",
    "age": 25,
    "city": "Seoul"
}

# 빈 딕셔너리
empty_dict = {}
# 또는
empty_dict = dict()

# 딕셔너리 접근과 수정
print(person["name"])        # "Alice"
print(person.get("age"))     # 25
print(person.get("height", "Unknown"))  # "Unknown" (기본값)

person["age"] = 26           # 수정
person["height"] = 165       # 추가
del person["city"]           # 삭제

# 딕셔너리 메서드
print(person.keys())         # dict_keys(['name', 'age', 'height'])
print(person.values())       # dict_values(['Alice', 26, 165])
print(person.items())        # dict_items([('name', 'Alice'), ('age', 26), ('height', 165)])

# 딕셔너리 순회
for key in person:
    print(f"{key}: {person[key]}")

for key, value in person.items():
    print(f"{key}: {value}")

# 딕셔너리 컴프리헨션
squares = {x: x**2 for x in range(5)}  # {0: 0, 1: 1, 2: 4, 3: 9, 4: 16}
```

#### 1.3.4 집합 (Set)
```python
# 집합 생성 (중복 제거, 순서 없음)
numbers = {1, 2, 3, 4, 5}
unique_chars = set("hello")  # {'h', 'e', 'l', 'o'}

# 집합 연산
set1 = {1, 2, 3, 4}
set2 = {3, 4, 5, 6}

print(set1 | set2)    # 합집합: {1, 2, 3, 4, 5, 6}
print(set1 & set2)    # 교집합: {3, 4}
print(set1 - set2)    # 차집합: {1, 2}
print(set1 ^ set2)    # 대칭차집합: {1, 2, 5, 6}

# 집합 메서드
fruits = {"apple", "banana"}
fruits.add("orange")         # 요소 추가
fruits.update(["grape", "kiwi"])  # 여러 요소 추가
fruits.remove("banana")      # 요소 제거 (없으면 에러)
fruits.discard("mango")      # 요소 제거 (없어도 에러 없음)

print("apple" in fruits)     # True (포함 여부)
```

### 1.4 타입 변환
```python
# 명시적 타입 변환
str_num = "123"
int_num = int(str_num)       # 123
float_num = float(str_num)   # 123.0

num = 42
str_from_num = str(num)      # "42"

# 리스트, 튜플, 집합 간 변환
list_data = [1, 2, 3, 2]
tuple_data = tuple(list_data)    # (1, 2, 3, 2)
set_data = set(list_data)        # {1, 2, 3}
back_to_list = list(set_data)    # [1, 2, 3]

# 문자열을 리스트로
chars = list("hello")            # ['h', 'e', 'l', 'l', 'o']
words = "apple,banana,orange".split(",")  # ['apple', 'banana', 'orange']
```

## 2. 조건문과 반복문

### 2.1 조건문 (if, elif, else)

#### 2.1.1 기본 if문
```python
age = 18

if age >= 18:
    print("성인입니다.")
else:
    print("미성년자입니다.")

# 다중 조건
score = 85

if score >= 90:
    grade = "A"
elif score >= 80:
    grade = "B"
elif score >= 70:
    grade = "C"
else:
    grade = "F"

print(f"점수: {score}, 등급: {grade}")
```

#### 2.1.2 비교 연산자
```python
x = 10
y = 20

print(x == y)    # False (같음)
print(x != y)    # True (다름)
print(x < y)     # True (작음)
print(x <= y)    # True (작거나 같음)
print(x > y)     # False (큼)
print(x >= y)    # False (크거나 같음)

# 체인 비교
age = 25
print(18 <= age <= 65)  # True
```

#### 2.1.3 논리 연산자
```python
age = 25
has_license = True

# and: 둘 다 True여야 True
if age >= 18 and has_license:
    print("운전 가능")

# or: 하나라도 True면 True
weekend = True
holiday = False
if weekend or holiday:
    print("쉬는 날")

# not: 반대
is_working = False
if not is_working:
    print("일하지 않는 중")
```

#### 2.1.4 멤버십 연산자
```python
fruits = ["apple", "banana", "orange"]

if "apple" in fruits:
    print("사과가 있습니다.")

if "grape" not in fruits:
    print("포도가 없습니다.")

# 문자열에서도 사용 가능
text = "Python Programming"
if "Python" in text:
    print("Python이 포함되어 있습니다.")
```

#### 2.1.5 삼항 연산자 (조건부 표현식)
```python
age = 20
status = "성인" if age >= 18 else "미성년자"
print(status)  # "성인"

# 함수 호출에서도 사용
def get_abs(x):
    return x if x >= 0 else -x

print(get_abs(-5))  # 5
```

### 2.2 반복문

#### 2.2.1 for 루프
```python
# 리스트 반복
fruits = ["apple", "banana", "orange"]
for fruit in fruits:
    print(f"과일: {fruit}")

# range() 함수 사용
for i in range(5):          # 0, 1, 2, 3, 4
    print(i)

for i in range(1, 6):       # 1, 2, 3, 4, 5
    print(i)

for i in range(0, 10, 2):   # 0, 2, 4, 6, 8
    print(i)

# enumerate() 사용 (인덱스와 값)
for index, fruit in enumerate(fruits):
    print(f"{index}: {fruit}")

# 딕셔너리 반복
person = {"name": "Alice", "age": 25, "city": "Seoul"}

for key in person:
    print(f"{key}: {person[key]}")

for key, value in person.items():
    print(f"{key}: {value}")

# zip() 함수 (여러 리스트 동시 반복)
names = ["Alice", "Bob", "Charlie"]
ages = [25, 30, 35]

for name, age in zip(names, ages):
    print(f"{name}: {age}세")
```

#### 2.2.2 while 루프
```python
# 기본 while문
count = 0
while count < 5:
    print(f"카운트: {count}")
    count += 1

# 무한 루프 (조건부 탈출)
while True:
    user_input = input("종료하려면 'quit' 입력: ")
    if user_input == "quit":
        break
    print(f"입력값: {user_input}")

# while-else
num = 5
while num > 0:
    print(num)
    num -= 1
else:
    print("카운트다운 완료!")  # break로 나가지 않으면 실행
```

#### 2.2.3 반복문 제어 (break, continue)
```python
# break: 루프 완전히 종료
for i in range(10):
    if i == 5:
        break
    print(i)  # 0, 1, 2, 3, 4

# continue: 현재 반복만 건너뛰고 다음 반복 계속
for i in range(10):
    if i % 2 == 0:  # 짝수면 건너뛰기
        continue
    print(i)  # 1, 3, 5, 7, 9

# 중첩 루프에서 break
for i in range(3):
    for j in range(3):
        if j == 1:
            break  # 안쪽 루프만 종료
        print(f"i: {i}, j: {j}")
```

#### 2.2.4 리스트 컴프리헨션 (고급)
```python
# 기본 형태
numbers = [1, 2, 3, 4, 5]
squares = [x**2 for x in numbers]
print(squares)  # [1, 4, 9, 16, 25]

# 조건부 컴프리헨션
evens = [x for x in range(10) if x % 2 == 0]
print(evens)  # [0, 2, 4, 6, 8]

# 중첩 루프
matrix = [[i*j for j in range(3)] for i in range(3)]
print(matrix)  # [[0, 0, 0], [0, 1, 2], [0, 2, 4]]

# 딕셔너리 컴프리헨션
word_lengths = {word: len(word) for word in ["apple", "banana", "orange"]}
print(word_lengths)  # {'apple': 5, 'banana': 6, 'orange': 6}

# 집합 컴프리헨션
unique_lengths = {len(word) for word in ["apple", "banana", "orange", "grape"]}
print(unique_lengths)  # {5, 6}
```

## 3. 함수

### 3.1 함수 정의와 호출

#### 3.1.1 기본 함수
```python
# 기본 함수 정의
def greet():
    print("안녕하세요!")

# 함수 호출
greet()  # "안녕하세요!"

# 매개변수가 있는 함수
def greet_person(name):
    print(f"안녕하세요, {name}님!")

greet_person("Alice")  # "안녕하세요, Alice님!"

# 반환값이 있는 함수
def add(a, b):
    return a + b

result = add(3, 5)
print(result)  # 8
```

#### 3.1.2 매개변수와 인수

##### 기본 매개변수
```python
def greet(name, greeting="안녕하세요"):
    return f"{greeting}, {name}님!"

print(greet("Alice"))              # "안녕하세요, Alice님!"
print(greet("Bob", "반갑습니다"))   # "반갑습니다, Bob님!"
```

##### 키워드 인수
```python
def introduce(name, age, city="서울"):
    return f"이름: {name}, 나이: {age}, 도시: {city}"

# 위치 인수
print(introduce("Alice", 25))

# 키워드 인수
print(introduce(age=30, name="Bob", city="부산"))

# 혼합 사용 (위치 인수가 먼저)
print(introduce("Charlie", age=35, city="대구"))
```

##### 가변 인수
```python
# *args: 여러 개의 위치 인수
def sum_all(*numbers):
    return sum(numbers)

print(sum_all(1, 2, 3, 4, 5))  # 15
print(sum_all(10, 20))         # 30

# **kwargs: 여러 개의 키워드 인수
def print_info(**info):
    for key, value in info.items():
        print(f"{key}: {value}")

print_info(name="Alice", age=25, city="서울")
# name: Alice
# age: 25
# city: 서울

# 혼합 사용
def flexible_func(required, *args, **kwargs):
    print(f"필수: {required}")
    print(f"추가 위치 인수: {args}")
    print(f"키워드 인수: {kwargs}")

flexible_func("필수값", 1, 2, 3, name="Alice", age=25)
```

### 3.2 함수의 고급 기능

#### 3.2.1 람다 함수
```python
# 람다 함수 (익명 함수)
square = lambda x: x**2
print(square(5))  # 25

# 여러 매개변수
add = lambda x, y: x + y
print(add(3, 4))  # 7

# 함수의 인수로 사용
numbers = [1, 2, 3, 4, 5]
squared = list(map(lambda x: x**2, numbers))
print(squared)  # [1, 4, 9, 16, 25]

evens = list(filter(lambda x: x % 2 == 0, numbers))
print(evens)  # [2, 4]
```

#### 3.2.2 내장 함수들
```python
numbers = [1, 2, 3, 4, 5]

# map(): 각 요소에 함수 적용
def square(x):
    return x**2

squared = list(map(square, numbers))
print(squared)  # [1, 4, 9, 16, 25]

# filter(): 조건을 만족하는 요소만 필터링
def is_even(x):
    return x % 2 == 0

evens = list(filter(is_even, numbers))
print(evens)  # [2, 4]

# reduce(): 누적 연산 (functools 모듈 필요)
from functools import reduce

def add(x, y):
    return x + y

total = reduce(add, numbers)
print(total)  # 15

# sorted(): 정렬
students = [("Alice", 85), ("Bob", 92), ("Charlie", 78)]
sorted_by_grade = sorted(students, key=lambda x: x[1], reverse=True)
print(sorted_by_grade)  # [('Bob', 92), ('Alice', 85), ('Charlie', 78)]
```

#### 3.2.3 함수의 스코프
```python
# 전역 변수
global_var = "전역 변수"

def function1():
    # 지역 변수
    local_var = "지역 변수"
    print(f"함수 내부: {global_var}")
    print(f"함수 내부: {local_var}")

function1()
# print(local_var)  # NameError: 함수 외부에서 지역 변수 접근 불가

# global 키워드
counter = 0

def increment():
    global counter  # 전역 변수 수정
    counter += 1

increment()
print(counter)  # 1

# nonlocal 키워드 (중첩 함수)
def outer():
    x = 10
    
    def inner():
        nonlocal x  # 외부 함수의 변수 수정
        x += 1
        return x
    
    return inner

func = outer()
print(func())  # 11
print(func())  # 12
```

#### 3.2.4 데코레이터 (기초)
```python
# 간단한 데코레이터
def my_decorator(func):
    def wrapper():
        print("함수 실행 전")
        func()
        print("함수 실행 후")
    return wrapper

@my_decorator
def say_hello():
    print("안녕하세요!")

say_hello()
# 함수 실행 전
# 안녕하세요!
# 함수 실행 후

# 인수가 있는 함수용 데코레이터
def timer_decorator(func):
    import time
    def wrapper(*args, **kwargs):
        start = time.time()
        result = func(*args, **kwargs)
        end = time.time()
        print(f"실행 시간: {end - start:.4f}초")
        return result
    return wrapper

@timer_decorator
def slow_function():
    import time
    time.sleep(1)
    return "완료"

result = slow_function()
```

## 4. 클래스와 객체지향

### 4.1 클래스 기초

#### 4.1.1 클래스 정의와 객체 생성
```python
# 기본 클래스 정의
class Person:
    # 클래스 변수 (모든 인스턴스가 공유)
    species = "Homo sapiens"
    
    # 생성자 메서드
    def __init__(self, name, age):
        # 인스턴스 변수
        self.name = name
        self.age = age
    
    # 인스턴스 메서드
    def introduce(self):
        return f"안녕하세요, 저는 {self.name}이고 {self.age}세입니다."
    
    def have_birthday(self):
        self.age += 1
        print(f"{self.name}의 나이가 {self.age}세가 되었습니다.")

# 객체 생성
person1 = Person("Alice", 25)
person2 = Person("Bob", 30)

# 메서드 호출
print(person1.introduce())  # "안녕하세요, 저는 Alice이고 25세입니다."
person1.have_birthday()     # "Alice의 나이가 26세가 되었습니다."

# 속성 접근
print(person1.name)         # "Alice"
print(person1.age)          # 26
print(Person.species)       # "Homo sapiens"
```

#### 4.1.2 클래스 메서드와 정적 메서드
```python
class MathUtils:
    pi = 3.14159
    
    def __init__(self, name):
        self.name = name
    
    # 인스턴스 메서드
    def instance_method(self):
        return f"{self.name}에서 호출됨"
    
    # 클래스 메서드
    @classmethod
    def circle_area(cls, radius):
        return cls.pi * radius ** 2
    
    # 정적 메서드
    @staticmethod
    def add(a, b):
        return a + b

# 사용 예시
math_obj = MathUtils("계산기")

# 인스턴스 메서드 (객체를 통해 호출)
print(math_obj.instance_method())

# 클래스 메서드 (클래스를 통해 호출)
print(MathUtils.circle_area(5))  # 78.53975

# 정적 메서드 (클래스나 객체 모두를 통해 호출 가능)
print(MathUtils.add(3, 4))       # 7
print(math_obj.add(3, 4))        # 7
```

### 4.2 상속

#### 4.2.1 기본 상속
```python
# 부모 클래스
class Animal:
    def __init__(self, name):
        self.name = name
    
    def speak(self):
        pass  # 추상 메서드 (자식 클래스에서 구현)
    
    def info(self):
        return f"이름: {self.name}"

# 자식 클래스
class Dog(Animal):
    def __init__(self, name, breed):
        super().__init__(name)  # 부모 클래스 생성자 호출
        self.breed = breed
    
    def speak(self):  # 메서드 오버라이딩
        return "멍멍!"
    
    def fetch(self):  # 자식 클래스만의 메서드
        return f"{self.name}이 공을 가져왔습니다."

class Cat(Animal):
    def speak(self):
        return "야옹!"
    
    def climb(self):
        return f"{self.name}이 나무에 올라갔습니다."

# 사용 예시
dog = Dog("바둑이", "진돗개")
cat = Cat("나비")

print(dog.info())    # "이름: 바둑이"
print(dog.speak())   # "멍멍!"
print(dog.fetch())   # "바둑이이 공을 가져왔습니다."

print(cat.info())    # "이름: 나비"
print(cat.speak())   # "야옹!"
print(cat.climb())   # "나비이 나무에 올라갔습니다."

# 다형성
animals = [dog, cat]
for animal in animals:
    print(f"{animal.name}: {animal.speak()}")
```

#### 4.2.2 다중 상속
```python
class Flyable:
    def fly(self):
        return "날고 있습니다."

class Swimmable:
    def swim(self):
        return "수영하고 있습니다."

class Duck(Animal, Flyable, Swimmable):
    def speak(self):
        return "꽥꽥!"

duck = Duck("도날드")
print(duck.speak())  # "꽥꽥!"
print(duck.fly())    # "날고 있습니다."
print(duck.swim())   # "수영하고 있습니다."

# MRO (Method Resolution Order) 확인
print(Duck.__mro__)  # 메서드 검색 순서
```

### 4.3 캡슐화

#### 4.3.1 접근 제어자
```python
class BankAccount:
    def __init__(self, owner, initial_balance=0):
        self.owner = owner              # public
        self._balance = initial_balance # protected (관례상 비공개)
        self.__account_number = self._generate_account_number()  # private
    
    def _generate_account_number(self):  # protected 메서드
        import random
        return f"ACC{random.randint(100000, 999999)}"
    
    def __validate_amount(self, amount):  # private 메서드
        return amount > 0
    
    # 잔액 조회 (getter)
    def get_balance(self):
        return self._balance
    
    # 입금
    def deposit(self, amount):
        if self.__validate_amount(amount):
            self._balance += amount
            return True
        return False
    
    # 출금
    def withdraw(self, amount):
        if self.__validate_amount(amount) and amount <= self._balance:
            self._balance -= amount
            return True
        return False
    
    def get_account_info(self):
        return f"계좌주: {self.owner}, 계좌번호: {self.__account_number}"

# 사용 예시
account = BankAccount("Alice", 1000)

print(account.owner)           # "Alice" (public 접근 가능)
print(account.get_balance())   # 1000

account.deposit(500)
print(account.get_balance())   # 1500

# print(account.__account_number)  # AttributeError (private 접근 불가)
# 하지만 name mangling으로 접근 가능 (권장하지 않음)
print(account._BankAccount__account_number)  # 실제 계좌번호
```

#### 4.3.2 프로퍼티 (Property)
```python
class Temperature:
    def __init__(self):
        self._celsius = 0
    
    # getter
    @property
    def celsius(self):
        return self._celsius
    
    # setter
    @celsius.setter
    def celsius(self, value):
        if value < -273.15:
            raise ValueError("절대영도보다 낮을 수 없습니다.")
        self._celsius = value
    
    # 계산된 속성
    @property
    def fahrenheit(self):
        return (self._celsius * 9/5) + 32
    
    @fahrenheit.setter
    def fahrenheit(self, value):
        self._celsius = (value - 32) * 5/9
    
    @property
    def kelvin(self):
        return self._celsius + 273.15

# 사용 예시
temp = Temperature()
temp.celsius = 25
print(f"섭씨: {temp.celsius}°C")      # 25°C
print(f"화씨: {temp.fahrenheit}°F")   # 77.0°F
print(f"켈빈: {temp.kelvin}K")        # 298.15K

temp.fahrenheit = 100
print(f"섭씨: {temp.celsius}°C")      # 37.77777777777778°C
```

### 4.4 특수 메서드 (매직 메서드)
```python
class Vector:
    def __init__(self, x, y):
        self.x = x
        self.y = y
    
    # 문자열 표현
    def __str__(self):
        return f"Vector({self.x}, {self.y})"
    
    def __repr__(self):
        return f"Vector({self.x}, {self.y})"
    
    # 연산자 오버로딩
    def __add__(self, other):
        return Vector(self.x + other.x, self.y + other.y)
    
    def __sub__(self, other):
        return Vector(self.x - other.x, self.y - other.y)
    
    def __mul__(self, scalar):
        return Vector(self.x * scalar, self.y * scalar)
    
    # 비교 연산자
    def __eq__(self, other):
        return self.x == other.x and self.y == other.y
    
    def __lt__(self, other):
        return self.magnitude() < other.magnitude()
    
    # 길이 반환
    def __len__(self):
        return int(self.magnitude())
    
    # 인덱싱 지원
    def __getitem__(self, index):
        if index == 0:
            return self.x
        elif index == 1:
            return self.y
        else:
            raise IndexError("벡터는 0, 1 인덱스만 지원합니다.")
    
    def magnitude(self):
        return (self.x**2 + self.y**2)**0.5

# 사용 예시
v1 = Vector(3, 4)
v2 = Vector(1, 2)

print(v1)           # Vector(3, 4)
print(v1 + v2)      # Vector(4, 6)
print(v1 - v2)      # Vector(2, 2)
print(v1 * 2)       # Vector(6, 8)
print(v1 == v2)     # False
print(len(v1))      # 5
print(v1[0], v1[1]) # 3 4
```

## 5. 모듈과 패키지

### 5.1 모듈

#### 5.1.1 모듈 생성과 import
```python
# math_utils.py 파일 생성
def add(a, b):
    """두 수를 더합니다."""
    return a + b

def multiply(a, b):
    """두 수를 곱합니다."""
    return a * b

PI = 3.14159

class Calculator:
    def __init__(self):
        self.history = []
    
    def calculate(self, operation, a, b):
        if operation == "add":
            result = add(a, b)
        elif operation == "multiply":
            result = multiply(a, b)
        else:
            result = None
        
        self.history.append(f"{operation}({a}, {b}) = {result}")
        return result

# 실행될 때만 동작하는 코드
if __name__ == "__main__":
    print("math_utils 모듈이 직접 실행되었습니다.")
    print(f"PI 값: {PI}")
```

```python
# main.py 파일에서 모듈 사용

# 1. 전체 모듈 import
import math_utils
result = math_utils.add(3, 4)
print(result)  # 7

# 2. 특정 함수만 import
from math_utils import add, PI
result = add(5, 6)
print(f"결과: {result}, PI: {PI}")

# 3. 별칭 사용
import math_utils as math
result = math.multiply(3, 4)

# 4. 모든 것을 import (권장하지 않음)
from math_utils import *
calc = Calculator()
print(calc.calculate("add", 10, 20))
```

#### 5.1.2 내장 모듈 사용
```python
# datetime 모듈
import datetime
from datetime import datetime, timedelta

now = datetime.now()
print(f"현재 시간: {now}")

tomorrow = now + timedelta(days=1)
print(f"내일: {tomorrow}")

# random 모듈
import random

print(random.randint(1, 10))      # 1~10 사이 정수
print(random.choice([1, 2, 3, 4, 5]))  # 리스트에서 랜덤 선택
print(random.random())            # 0~1 사이 실수

# os 모듈
import os

print(os.getcwd())                # 현재 작업 디렉토리
print(os.listdir('.'))            # 현재 디렉토리 파일 목록

# sys 모듈
import sys

print(sys.version)                # Python 버전
print(sys.path)                   # 모듈 검색 경로

# math 모듈
import math

print(math.sqrt(16))              # 4.0
print(math.pi)                    # 3.141592653589793
print(math.ceil(4.3))             # 5 (올림)
print(math.floor(4.7))            # 4 (내림)

# json 모듈
import json

data = {"name": "Alice", "age": 25}
json_string = json.dumps(data)    # 딕셔너리를 JSON 문자열로
print(json_string)                # {"name": "Alice", "age": 25}

parsed_data = json.loads(json_string)  # JSON 문자열을 딕셔너리로
print(parsed_data)                # {'name': 'Alice', 'age': 25}
```

### 5.2 패키지

#### 5.2.1 패키지 구조 생성
```
my_package/
    __init__.py
    math_operations/
        __init__.py
        basic.py
        advanced.py
    string_operations/
        __init__.py
        formatting.py
        validation.py
```

```python
# my_package/__init__.py
"""
수학과 문자열 연산을 위한 패키지
"""
__version__ = "1.0.0"
__author__ = "Your Name"

# 패키지 수준에서 import할 수 있는 것들
from .math_operations.basic import add, subtract
from .string_operations.formatting import capitalize_words

# my_package/math_operations/__init__.py
from .basic import add, subtract, multiply, divide
from .advanced import power, sqrt

# my_package/math_operations/basic.py
def add(a, b):
    return a + b

def subtract(a, b):
    return a - b

def multiply(a, b):
    return a * b

def divide(a, b):
    if b == 0:
        raise ValueError("0으로 나눌 수 없습니다.")
    return a / b

# my_package/math_operations/advanced.py
import math

def power(base, exponent):
    return base ** exponent

def sqrt(number):
    return math.sqrt(number)

# my_package/string_operations/formatting.py
def capitalize_words(text):
    return ' '.join(word.capitalize() for word in text.split())

def remove_spaces(text):
    return text.replace(' ', '')
```

```python
# 패키지 사용 예시

# 1. 전체 패키지 import
import my_package
result = my_package.add(3, 4)

# 2. 서브패키지 import
from my_package.math_operations import basic
result = basic.multiply(3, 4)

# 3. 특정 모듈 import
from my_package.math_operations.advanced import power
result = power(2, 3)

# 4. 여러 모듈에서 import
from my_package.math_operations import add, subtract
from my_package.string_operations.formatting import capitalize_words

print(add(10, 5))
print(capitalize_words("hello world"))
```

#### 5.2.2 상대 import와 절대 import
```python
# my_package/math_operations/basic.py 내에서

# 절대 import
from my_package.string_operations.formatting import capitalize_words

# 상대 import
from ..string_operations.formatting import capitalize_words  # 상위 패키지에서
from .advanced import power  # 같은 패키지에서

# my_package/math_operations/calculator.py
from .basic import add, subtract  # 같은 디렉토리
from ..string_operations import formatting  # 상위 디렉토리의 다른 패키지

class Calculator:
    def __init__(self):
        self.result = 0
    
    def add(self, value):
        self.result = add(self.result, value)
        return self
    
    def subtract(self, value):
        self.result = subtract(self.result, value)
        return self
    
    def get_result(self):
        return self.result
```

## 6. 파일 입출력

### 6.1 파일 읽기와 쓰기

#### 6.1.1 기본 파일 조작
```python
# 파일 쓰기
with open('example.txt', 'w', encoding='utf-8') as file:
    file.write("안녕하세요!\n")
    file.write("Python 파일 입출력 예시입니다.\n")

# 파일 읽기
with open('example.txt', 'r', encoding='utf-8') as file:
    content = file.read()
    print(content)

# 줄 단위로 읽기
with open('example.txt', 'r', encoding='utf-8') as file:
    lines = file.readlines()
    for i, line in enumerate(lines, 1):
        print(f"줄 {i}: {line.strip()}")

# 한 줄씩 처리 (메모리 효율적)
with open('example.txt', 'r', encoding='utf-8') as file:
    for line in file:
        print(f"읽은 줄: {line.strip()}")

# 파일 추가 모드
with open('example.txt', 'a', encoding='utf-8') as file:
    file.write("추가된 내용입니다.\n")
```

#### 6.1.2 파일 모드와 옵션
```python
# 다양한 파일 모드
modes = {
    'r': '읽기 전용 (기본값)',
    'w': '쓰기 전용 (파일 내용 삭제)',
    'a': '추가 모드 (파일 끝에 추가)',
    'x': '배타적 생성 (파일이 이미 있으면 실패)',
    'b': '바이너리 모드 (rb, wb, ab)',
    't': '텍스트 모드 (기본값)',
    '+': '읽기+쓰기 모드'
}

# 바이너리 파일 처리
with open('image.jpg', 'rb') as file:
    binary_data = file.read()
    print(f"파일 크기: {len(binary_data)} 바이트")

# 바이너리 파일 복사
with open('image.jpg', 'rb') as src:
    with open('image_copy.jpg', 'wb') as dst:
        dst.write(src.read())

# 파일 존재 여부 확인
import os

if os.path.exists('example.txt'):
    print("파일이 존재합니다.")
    print(f"파일 크기: {os.path.getsize('example.txt')} 바이트")
```

#### 6.1.3 CSV 파일 처리
```python
import csv

# CSV 파일 쓰기
students = [
    ['이름', '나이', '성적'],
    ['Alice', 20, 85],
    ['Bob', 22, 92],
    ['Charlie', 21, 78]
]

with open('students.csv', 'w', newline='', encoding='utf-8') as file:
    writer = csv.writer(file)
    writer.writerows(students)

# CSV 파일 읽기
with open('students.csv', 'r', encoding='utf-8') as file:
    reader = csv.reader(file)
    for row in reader:
        print(row)

# 딕셔너리로 CSV 처리
with open('students.csv', 'r', encoding='utf-8') as file:
    reader = csv.DictReader(file)
    for row in reader:
        print(f"이름: {row['이름']}, 나이: {row['나이']}, 성적: {row['성적']}")

# 딕셔너리로 CSV 쓰기
students_dict = [
    {'이름': 'David', '나이': 23, '성적': 88},
    {'이름': 'Eve', '나이': 20, '성적': 95}
]

with open('students_dict.csv', 'w', newline='', encoding='utf-8') as file:
    fieldnames = ['이름', '나이', '성적']
    writer = csv.DictWriter(file, fieldnames=fieldnames)
    writer.writeheader()
    writer.writerows(students_dict)
```

#### 6.1.4 JSON 파일 처리
```python
import json

# 데이터 준비
data = {
    "students": [
        {"name": "Alice", "age": 20, "grades": [85, 92, 78]},
        {"name": "Bob", "age": 22, "grades": [92, 88, 95]},
        {"name": "Charlie", "age": 21, "grades": [78, 85, 90]}
    ],
    "course": "Python Programming",
    "semester": "2024-1"
}

# JSON 파일 쓰기
with open('students.json', 'w', encoding='utf-8') as file:
    json.dump(data, file, ensure_ascii=False, indent=2)

# JSON 파일 읽기
with open('students.json', 'r', encoding='utf-8') as file:
    loaded_data = json.load(file)
    print(f"과목: {loaded_data['course']}")
    for student in loaded_data['students']:
        avg_grade = sum(student['grades']) / len(student['grades'])
        print(f"{student['name']}: 평균 {avg_grade:.1f}점")

# JSON 문자열 처리
json_string = json.dumps(data, ensure_ascii=False, indent=2)
print("JSON 문자열:")
print(json_string)

parsed_data = json.loads(json_string)
print(f"파싱된 데이터 타입: {type(parsed_data)}")
```

### 6.2 디렉토리와 경로 조작
```python
import os
import shutil
from pathlib import Path

# os 모듈 사용
current_dir = os.getcwd()
print(f"현재 디렉토리: {current_dir}")

# 디렉토리 생성
os.makedirs('test_dir/sub_dir', exist_ok=True)

# 파일/디렉토리 목록
files = os.listdir('.')
for file in files:
    if os.path.isfile(file):
        print(f"파일: {file}")
    elif os.path.isdir(file):
        print(f"디렉토리: {file}")

# 경로 조작
file_path = os.path.join('test_dir', 'sub_dir', 'test.txt')
print(f"경로: {file_path}")
print(f"디렉토리: {os.path.dirname(file_path)}")
print(f"파일명: {os.path.basename(file_path)}")
print(f"확장자: {os.path.splitext(file_path)[1]}")

# pathlib 사용 (Python 3.4+, 더 직관적)
path = Path('test_dir') / 'sub_dir' / 'test.txt'
print(f"경로: {path}")
print(f"부모 디렉토리: {path.parent}")
print(f"파일명: {path.name}")
print(f"확장자: {path.suffix}")

# 파일 생성
path.parent.mkdir(parents=True, exist_ok=True)
path.write_text("테스트 내용", encoding='utf-8')

# 파일 정보
if path.exists():
    print(f"파일 크기: {path.stat().st_size} 바이트")
    print(f"파일 내용: {path.read_text(encoding='utf-8')}")

# 디렉토리 순회
for file_path in Path('.').glob('*.py'):
    print(f"Python 파일: {file_path}")

for file_path in Path('.').rglob('*.txt'):  # 재귀적 검색
    print(f"텍스트 파일: {file_path}")

# 파일/디렉토리 이동과 복사
shutil.copy('students.csv', 'test_dir/students_backup.csv')  # 파일 복사
shutil.move('test_dir/students_backup.csv', 'test_dir/sub_dir/')  # 파일 이동

# 디렉토리 전체 복사
shutil.copytree('test_dir', 'test_dir_copy')

# 디렉토리 삭제
shutil.rmtree('test_dir_copy')
```

## 7. 내장 함수와 표준 라이브러리

### 7.1 주요 내장 함수

#### 7.1.1 기본 내장 함수
```python
# 수학 관련
print(abs(-5))           # 5 (절댓값)
print(round(3.14159, 2)) # 3.14 (반올림)
print(pow(2, 3))         # 8 (거듭제곱)
print(divmod(17, 5))     # (3, 2) (몫과 나머지)

# 형변환
print(int("123"))        # 123
print(float("3.14"))     # 3.14
print(str(42))           # "42"
print(bool(1))           # True
print(list("hello"))     # ['h', 'e', 'l', 'l', 'o']
print(tuple([1, 2, 3]))  # (1, 2, 3)
print(set([1, 2, 2, 3])) # {1, 2, 3}

# 시퀀스 관련
numbers = [1, 2, 3, 4, 5]
print(len(numbers))      # 5 (길이)
print(max(numbers))      # 5 (최댓값)
print(min(numbers))      # 1 (최솟값)
print(sum(numbers))      # 15 (합계)
print(sorted(numbers, reverse=True))  # [5, 4, 3, 2, 1]

# 기타 유용한 함수
print(any([False, True, False]))  # True (하나라도 True면)
print(all([True, True, False]))   # False (모두 True여야)
print(zip([1, 2, 3], ['a', 'b', 'c']))  # zip 객체
print(list(zip([1, 2, 3], ['a', 'b', 'c'])))  # [(1, 'a'), (2, 'b'), (3, 'c')]

# enumerate
fruits = ['apple', 'banana', 'orange']
for index, fruit in enumerate(fruits, start=1):
    print(f"{index}. {fruit}")

# range
print(list(range(5)))         # [0, 1, 2, 3, 4]
print(list(range(2, 8)))      # [2, 3, 4, 5, 6, 7]
print(list(range(0, 10, 2)))  # [0, 2, 4, 6, 8]
```

#### 7.1.2 고급 내장 함수
```python
# map, filter, reduce 예시
numbers = [1, 2, 3, 4, 5]

# map: 각 요소에 함수 적용
squares = list(map(lambda x: x**2, numbers))
print(squares)  # [1, 4, 9, 16, 25]

# filter: 조건을 만족하는 요소만 필터링
evens = list(filter(lambda x: x % 2 == 0, numbers))
print(evens)  # [2, 4]

# reduce: 누적 연산
from functools import reduce
total = reduce(lambda x, y: x + y, numbers)
print(total)  # 15

# isinstance, hasattr, getattr
class Person:
    def __init__(self, name):
        self.name = name
    
    def greet(self):
        return f"Hello, I'm {self.name}"

person = Person("Alice")

print(isinstance(person, Person))        # True
print(hasattr(person, 'name'))          # True
print(hasattr(person, 'age'))           # False
print(getattr(person, 'name'))          # "Alice"
print(getattr(person, 'age', 'Unknown')) # "Unknown" (기본값)

# vars, dir
print(vars(person))  # {'name': 'Alice'} (객체의 __dict__)
print(dir(person))   # 객체의 모든 속성과 메서드 리스트

# id, type
print(id(person))    # 객체의 메모리 주소
print(type(person))  # <class '__main__.Person'>

# globals, locals
def test_function():
    local_var = "지역 변수"
    print("지역 변수들:", locals())

global_var = "전역 변수"
print("전역 변수들 (일부):", {k: v for k, v in globals().items() if not k.startswith('_')})
test_function()
```

### 7.2 중요한 표준 라이브러리

#### 7.2.1 collections 모듈
```python
from collections import Counter, defaultdict, deque, namedtuple, OrderedDict

# Counter: 개수 세기
text = "hello world"
counter = Counter(text)
print(counter)  # Counter({'l': 3, 'o': 2, 'h': 1, 'e': 1, ' ': 1, 'w': 1, 'r': 1, 'd': 1})
print(counter.most_common(3))  # [('l', 3), ('o', 2), ('h', 1)]

words = ['apple', 'banana', 'apple', 'orange', 'banana', 'apple']
word_count = Counter(words)
print(word_count['apple'])  # 3

# defaultdict: 기본값이 있는 딕셔너리
dd = defaultdict(list)
dd['fruits'].append('apple')
dd['fruits'].append('banana')
print(dd)  # defaultdict(<class 'list'>, {'fruits': ['apple', 'banana']})

# 그룹화 예시
students = [('Alice', 'Math'), ('Bob', 'Science'), ('Charlie', 'Math'), ('David', 'Science')]
groups = defaultdict(list)
for name, subject in students:
    groups[subject].append(name)
print(dict(groups))  # {'Math': ['Alice', 'Charlie'], 'Science': ['Bob', 'David']}

# deque: 양방향 큐
dq = deque([1, 2, 3])
dq.appendleft(0)    # 왼쪽에 추가
dq.append(4)        # 오른쪽에 추가
print(dq)           # deque([0, 1, 2, 3, 4])

print(dq.popleft()) # 0 (왼쪽에서 제거)
print(dq.pop())     # 4 (오른쪽에서 제거)
print(dq)           # deque([1, 2, 3])

# namedtuple: 이름이 있는 튜플
Point = namedtuple('Point', ['x', 'y'])
p = Point(3, 4)
print(f"x: {p.x}, y: {p.y}")  # x: 3, y: 4
print(p._asdict())             # {'x': 3, 'y': 4}

Person = namedtuple('Person', 'name age city')
person = Person('Alice', 25, 'Seoul')
print(person.name)             # Alice
```

#### 7.2.2 itertools 모듈
```python
import itertools

# count: 무한 카운터
counter = itertools.count(10, 2)  # 10부터 2씩 증가
for i, num in enumerate(counter):
    if i >= 5:
        break
    print(num)  # 10, 12, 14, 16, 18

# cycle: 무한 반복
colors = itertools.cycle(['red', 'green', 'blue'])
for i, color in enumerate(colors):
    if i >= 7:
        break
    print(color)  # red, green, blue, red, green, blue, red

# repeat: 값 반복
repeated = list(itertools.repeat('hello', 3))
print(repeated)  # ['hello', 'hello', 'hello']

# chain: 여러 이터러블 연결
list1 = [1, 2, 3]
list2 = [4, 5, 6]
list3 = [7, 8, 9]
chained = list(itertools.chain(list1, list2, list3))
print(chained)  # [1, 2, 3, 4, 5, 6, 7, 8, 9]

# combinations: 조합
items = ['A', 'B', 'C', 'D']
for combo in itertools.combinations(items, 2):
    print(combo)  # ('A', 'B'), ('A', 'C'), ('A', 'D'), ('B', 'C'), ('B', 'D'), ('C', 'D')

# permutations: 순열
for perm in itertools.permutations(['A', 'B', 'C'], 2):
    print(perm)  # ('A', 'B'), ('A', 'C'), ('B', 'A'), ('B', 'C'), ('C', 'A'), ('C', 'B')

# combinations_with_replacement: 중복 허용 조합
for combo in itertools.combinations_with_replacement(['A', 'B'], 2):
    print(combo)  # ('A', 'A'), ('A', 'B'), ('B', 'B')

# product: 데카르트 곱
for prod in itertools.product(['A', 'B'], [1, 2]):
    print(prod)  # ('A', 1), ('A', 2), ('B', 1), ('B', 2)

# groupby: 그룹화
data = [('A', 1), ('A', 2), ('B', 3), ('B', 4), ('C', 5)]
for key, group in itertools.groupby(data, key=lambda x: x[0]):
    print(f"{key}: {list(group)}")
# A: [('A', 1), ('A', 2)]
# B: [('B', 3), ('B', 4)]
# C: [('C', 5)]

# takewhile, dropwhile: 조건부 필터링
numbers = [1, 3, 5, 8, 10, 12, 7, 9]
taken = list(itertools.takewhile(lambda x: x < 8, numbers))
print(taken)  # [1, 3, 5] (조건을 만족하는 동안만)

dropped = list(itertools.dropwhile(lambda x: x < 8, numbers))
print(dropped)  # [8, 10, 12, 7, 9] (조건을 만족하지 않는 첫 번째부터)
```

#### 7.2.3 datetime 모듈
```python
from datetime import datetime, date, time, timedelta, timezone
import calendar

# 현재 날짜와 시간
now = datetime.now()
today = date.today()
current_time = datetime.now().time()

print(f"현재 날짜시간: {now}")
print(f"오늘 날짜: {today}")
print(f"현재 시간: {current_time}")

# 특정 날짜/시간 생성
specific_date = date(2024, 12, 25)
specific_datetime = datetime(2024, 12, 25, 14, 30, 0)
specific_time = time(14, 30, 0)

print(f"크리스마스: {specific_date}")
print(f"특정 시간: {specific_datetime}")

# 날짜 계산
tomorrow = today + timedelta(days=1)
week_later = today + timedelta(weeks=1)
hour_later = now + timedelta(hours=1)

print(f"내일: {tomorrow}")
print(f"일주일 후: {week_later}")
print(f"한 시간 후: {hour_later}")

# 날짜 차이 계산
birthday = date(2000, 5, 15)
age_days = today - birthday
print(f"태어난 지 {age_days.days}일 지났습니다.")

# 문자열 변환
date_string = now.strftime("%Y-%m-%d %H:%M:%S")
print(f"포맷된 날짜: {date_string}")

korean_format = now.strftime("%Y년 %m월 %d일 %H시 %M분")
print(f"한국식 포맷: {korean_format}")

# 문자열에서 날짜 파싱
date_str = "2024-03-15 14:30:00"
parsed_date = datetime.strptime(date_str, "%Y-%m-%d %H:%M:%S")
print(f"파싱된 날짜: {parsed_date}")

# 요일 정보
weekday = today.weekday()  # 0=월요일, 6=일요일
weekday_name = calendar.day_name[weekday]
print(f"오늘은 {weekday_name}입니다.")

# 월 정보
month_name = calendar.month_name[today.month]
print(f"이번 달은 {month_name}입니다.")

# 윤년 확인
print(f"2024년은 윤년인가? {calendar.isleap(2024)}")

# 타임존 처리
utc_now = datetime.now(timezone.utc)
print(f"UTC 시간: {utc_now}")

# 월 달력 출력
print(calendar.month(2024, 3))
```

#### 7.2.4 re 모듈 (정규표현식)
```python
import re

# 기본 패턴 매칭
text = "전화번호: 010-1234-5678, 이메일: user@example.com"

# search: 첫 번째 매치 찾기
phone_pattern = r'\d{3}-\d{4}-\d{4}'
phone_match = re.search(phone_pattern, text)
if phone_match:
    print(f"전화번호: {phone_match.group()}")  # 010-1234-5678

# findall: 모든 매치 찾기
email_pattern = r'\w+@\w+\.\w+'
emails = re.findall(email_pattern, text)
print(f"이메일들: {emails}")  # ['user@example.com']

# 그룹 사용
phone_pattern_groups = r'(\d{3})-(\d{4})-(\d{4})'
match = re.search(phone_pattern_groups, text)
if match:
    print(f"전체: {match.group(0)}")    # 010-1234-5678
    print(f"첫 번째: {match.group(1)}") # 010
    print(f"두 번째: {match.group(2)}") # 1234
    print(f"세 번째: {match.group(3)}") # 5678

# 이름 있는 그룹
pattern_named = r'(?P<area>\d{3})-(?P<exchange>\d{4})-(?P<number>\d{4})'
match = re.search(pattern_named, text)
if match:
    print(f"지역번호: {match.group('area')}")

# 문자열 치환
text = "안녕하세요. 제 전화번호는 010-1234-5678입니다."
masked = re.sub(r'\d{3}-\d{4}-\d{4}', 'XXX-XXXX-XXXX', text)
print(masked)  # "안녕하세요. 제 전화번호는 XXX-XXXX-XXXX입니다."

# split: 패턴으로 문자열 분리
text = "apple,banana;orange:grape"
fruits = re.split(r'[,;:]', text)
print(fruits)  # ['apple', 'banana', 'orange', 'grape']

# 컴파일된 패턴 (성능 향상)
email_regex = re.compile(r'\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Z|a-z]{2,}\b')
text = "연락처: alice@example.com, bob@test.org"
emails = email_regex.findall(text)
print(emails)  # ['alice@example.com', 'bob@test.org']

# 유용한 패턴 예시
patterns = {
    'email': r'\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Z|a-z]{2,}\b',
    'phone': r'\d{2,3}-\d{3,4}-\d{4}',
    'url': r'https?://(?:[-\w.])+(?:[:\d]+)?(?:/(?:[\w/_.])*(?:\?(?:[\w&=%.])*)?(?:#(?:\w*))?)?',
    'ip': r'\b(?:[0-9]{1,3}\.){3}[0-9]{1,3}\b',
    'korean': r'[가-힣]+',
    'number': r'-?\d+(?:\.\d+)?'
}

test_text = """
웹사이트: https://www.example.com
이메일: test@domain.co.kr
전화: 02-1234-5678
IP: 192.168.1.1
이름: 홍길동
가격: -1234.56
"""

for name, pattern in patterns.items():
    matches = re.findall(pattern, test_text)
    print(f"{name}: {matches}")
```

#### 7.2.5 random 모듈
```python
import random

# 기본 랜덤 함수들
print(random.random())           # 0.0 ~ 1.0 사이 실수
print(random.randint(1, 10))     # 1 ~ 10 사이 정수
print(random.randrange(0, 10, 2)) # 0, 2, 4, 6, 8 중 하나
print(random.uniform(1.0, 10.0)) # 1.0 ~ 10.0 사이 실수

# 시퀀스에서 선택
fruits = ['apple', 'banana', 'orange', 'grape']
print(random.choice(fruits))      # 랜덤하게 하나 선택
print(random.choices(fruits, k=3)) # 중복 허용하여 3개 선택
print(random.sample(fruits, 2))   # 중복 없이 2개 선택

# 가중치가 있는 선택
weights = [10, 5, 1, 1]  # apple이 가장 높은 확률
print(random.choices(fruits, weights=weights, k=5))

# 리스트 섞기
numbers = list(range(10))
print(f"원본: {numbers}")
random.shuffle(numbers)
print(f"섞인 후: {numbers}")

# 시드 설정 (재현 가능한 랜덤)
random.seed(42)
print(random.randint(1, 100))  # 항상 같은 값

random.seed(42)  # 같은 시드
print(random.randint(1, 100))  # 위와 같은 값

# 정규분포 랜덤
print(random.gauss(100, 15))     # 평균 100, 표준편차 15인 정규분포
print(random.normalvariate(100, 15))  # 위와 동일

# 랜덤 문자열 생성
import string

def generate_password(length=8):
    characters = string.ascii_letters + string.digits + "!@#$%^&*"
    return ''.join(random.choices(characters, k=length))

print(f"랜덤 비밀번호: {generate_password(12)}")

# 랜덤 데이터 생성
def generate_sample_data(n=10):
    names = ['Alice', 'Bob', 'Charlie', 'David', 'Eve']
    departments = ['Engineering', 'Marketing', 'Sales', 'HR']
    
    data = []
    for _ in range(n):
        person = {
            'name': random.choice(names),
            'age': random.randint(22, 65),
            'department': random.choice(departments),
            'salary': random.randint(30000, 120000)
        }
        data.append(person)
    return data

sample_data = generate_sample_data(5)
for person in sample_data:
    print(person)
```

#### 7.2.6 pathlib 모듈 (현대적 경로 처리)
```python
from pathlib import Path
import shutil

# Path 객체 생성
current_dir = Path.cwd()  # 현재 디렉토리
home_dir = Path.home()    # 홈 디렉토리
file_path = Path('data') / 'files' / 'example.txt'

print(f"현재 디렉토리: {current_dir}")
print(f"홈 디렉토리: {home_dir}")
print(f"파일 경로: {file_path}")

# 경로 정보
print(f"부모 디렉토리: {file_path.parent}")
print(f"파일명: {file_path.name}")
print(f"확장자: {file_path.suffix}")
print(f"확장자 제외 이름: {file_path.stem}")
print(f"모든 확장자: {file_path.suffixes}")

# 절대 경로와 상대 경로
abs_path = file_path.absolute()
print(f"절대 경로: {abs_path}")

# 경로 존재 여부 확인
if file_path.exists():
    print("파일이 존재합니다.")
else:
    print("파일이 존재하지 않습니다.")

# 디렉토리와 파일 구분
path = Path('.')
if path.is_dir():
    print("디렉토리입니다.")
elif path.is_file():
    print("파일입니다.")

# 디렉토리 생성
new_dir = Path('test_directory')
new_dir.mkdir(exist_ok=True)  # 이미 있어도 에러 없음

nested_dir = Path('test') / 'nested' / 'directory'
nested_dir.mkdir(parents=True, exist_ok=True)  # 부모 디렉토리도 생성

# 파일 읽기/쓰기
text_file = Path('example.txt')
text_file.write_text("안녕하세요!\nPython pathlib 예시입니다.", encoding='utf-8')
content = text_file.read_text(encoding='utf-8')
print(f"파일 내용:\n{content}")

# 바이너리 파일
binary_file = Path('example.bin')
binary_file.write_bytes(b'\x00\x01\x02\x03')
binary_content = binary_file.read_bytes()
print(f"바이너리 내용: {binary_content}")

# 파일 목록 순회
for file in Path('.').iterdir():
    if file.is_file():
        print(f"파일: {file.name}")
    elif file.is_dir():
        print(f"디렉토리: {file.name}")

# 패턴 매칭으로 파일 찾기
python_files = list(Path('.').glob('*.py'))
print(f"Python 파일들: {python_files}")

# 재귀적 검색
all_text_files = list(Path('.').rglob('*.txt'))
print(f"모든 텍스트 파일들: {all_text_files}")

# 파일 정보
if text_file.exists():
    stat = text_file.stat()
    print(f"파일 크기: {stat.st_size} 바이트")
    print(f"수정 시간: {stat.st_mtime}")
    
    # 파일 권한 (Unix/Linux)
    print(f"권한: {oct(stat.st_mode)}")

# 파일 이동과 이름 변경
old_name = Path('example.txt')
new_name = Path('renamed_example.txt')
if old_name.exists():
    old_name.rename(new_name)

# 파일 복사 (shutil 필요)
if new_name.exists():
    shutil.copy(new_name, 'copied_example.txt')

# 임시 파일/디렉토리
import tempfile

with tempfile.TemporaryDirectory() as temp_dir:
    temp_path = Path(temp_dir)
    temp_file = temp_path / 'temp.txt'
    temp_file.write_text('임시 파일입니다.')
    print(f"임시 파일 위치: {temp_file}")
    print(f"임시 파일 내용: {temp_file.read_text()}")
# with 블록을 벗어나면 임시 디렉토리 자동 삭제

# 정리
for cleanup_file in ['renamed_example.txt', 'copied_example.txt', 'example.bin']:
    Path(cleanup_file).unlink(missing_ok=True)  # 파일 삭제
    
if new_dir.exists():
    shutil.rmtree(new_dir)  # 디렉토리 삭제
```

## 8. 예외처리

### 8.1 예외의 기본 개념

#### 8.1.1 try-except 기본 구조
```python
# 기본 예외 처리
try:
    number = int(input("숫자를 입력하세요: "))
    result = 10 / number
    print(f"결과: {result}")
except ValueError:
    print("올바른 숫자를 입력해주세요.")
except ZeroDivisionError:
    print("0으로 나눌 수 없습니다.")

# 여러 예외를 한 번에 처리
try:
    number = int(input("숫자를 입력하세요: "))
    result = 10 / number
    print(f"결과: {result}")
except (ValueError, ZeroDivisionError) as e:
    print(f"오류가 발생했습니다: {e}")

# 모든 예외 처리 (권장하지 않음)
try:
    # 위험한 코드
    risky_operation()
except Exception as e:
    print(f"예상치 못한 오류: {e}")

# 예외 정보 없이 처리
try:
    risky_operation()
except:
    print("오류가 발생했습니다.")  # 어떤 오류인지 알 수 없음
```

#### 8.1.2 else와 finally 절
```python
def safe_divide(a, b):
    try:
        result = a / b
    except ZeroDivisionError:
        print("0으로 나눌 수 없습니다.")
        return None
    except TypeError:
        print("숫자만 입력 가능합니다.")
        return None
    else:
        # 예외가 발생하지 않았을 때만 실행
        print("나눗셈이 성공적으로 완료되었습니다.")
        return result
    finally:
        # 예외 발생 여부와 관계없이 항상 실행
        print("나눗셈 연산을 시도했습니다.")

print(safe_divide(10, 2))   # 정상 실행
print(safe_divide(10, 0))   # ZeroDivisionError
print(safe_divide(10, "a")) # TypeError

# 파일 처리에서의 finally 활용
def read_file(filename):
    file = None
    try:
        file = open(filename, 'r', encoding='utf-8')
        content = file.read()
        return content
    except FileNotFoundError:
        print(f"파일 '{filename}'을 찾을 수 없습니다.")
        return None
    except PermissionError:
        print(f"파일 '{filename}'에 접근 권한이 없습니다.")
        return None
    finally:
        # 파일이 열려있다면 반드시 닫기
        if file and not file.closed:
            file.close()
            print("파일을 닫았습니다.")

# with문을 사용하면 더 간단 (권장)
def read_file_better(filename):
    try:
        with open(filename, 'r', encoding='utf-8') as file:
            return file.read()
    except FileNotFoundError:
        print(f"파일 '{filename}'을 찾을 수 없습니다.")
        return None
    except PermissionError:
        print(f"파일 '{filename}'에 접근 권한이 없습니다.")
        return None
    # with문이 자동으로 파일을 닫아줌
```

### 8.2 주요 내장 예외들

#### 8.2.1 일반적인 예외들
```python
# ValueError: 타입은 맞지만 값이 부적절할 때
try:
    number = int("abc")  # 문자열을 숫자로 변환 불가
except ValueError as e:
    print(f"ValueError: {e}")

try:
    import math
    result = math.sqrt(-1)  # 음수의 제곱근
except ValueError as e:
    print(f"ValueError: {e}")

# TypeError: 타입이 맞지 않을 때
try:
    result = "hello" + 5  # 문자열과 숫자 더하기 불가
except TypeError as e:
    print(f"TypeError: {e}")

try:
    numbers = [1, 2, 3]
    numbers[1.5]  # 인덱스는 정수여야 함
except TypeError as e:
    print(f"TypeError: {e}")

# IndexError: 인덱스가 범위를 벗어났을 때
try:
    numbers = [1, 2, 3]
    print(numbers[5])  # 인덱스 5는 존재하지 않음
except IndexError as e:
    print(f"IndexError: {e}")

# KeyError: 딕셔너리에 키가 없을 때
try:
    person = {"name": "Alice", "age": 25}
    print(person["height"])  # 'height' 키가 없음
except KeyError as e:
    print(f"KeyError: {e}")

# AttributeError: 객체에 속성이나 메서드가 없을 때
try:
    number = 42
    number.append(1)  # 정수에는 append 메서드가 없음
except AttributeError as e:
    print(f"AttributeError: {e}")

# FileNotFoundError: 파일이 존재하지 않을 때
try:
    with open("nonexistent_file.txt", "r") as file:
        content = file.read()
except FileNotFoundError as e:
    print(f"FileNotFoundError: {e}")

# PermissionError: 권한이 없을 때
try:
    with open("/root/restricted_file.txt", "w") as file:
        file.write("test")
except PermissionError as e:
    print(f"PermissionError: {e}")

# ImportError/ModuleNotFoundError: 모듈을 찾을 수 없을 때
try:
    import nonexistent_module
except ImportError as e:
    print(f"ImportError: {e}")
```

#### 8.2.2 예외 계층 구조
```python
# 예외 계층을 이용한 처리
def handle_exceptions():
    try:
        # 다양한 오류가 발생할 수 있는 코드
        user_input = input("숫자를 입력하세요: ")
        number = int(user_input)
        result = 10 / number
        items = [1, 2, 3]
        print(items[number])
    except ValueError:
        print("숫자 형식이 올바르지 않습니다.")
    except ZeroDivisionError:
        print("0으로 나눌 수 없습니다.")
    except IndexError:
        print("리스트 인덱스가 범위를 벗어났습니다.")
    except ArithmeticError:  # ZeroDivisionError의 상위 클래스
        print("산술 연산 오류가 발생했습니다.")
    except LookupError:      # IndexError, KeyError의 상위 클래스
        print("조회 오류가 발생했습니다.")
    except Exception as e:   # 모든 예외의 상위 클래스
        print(f"예상치 못한 오류: {e}")

# 예외 타입 확인
def check_exception_type():
    try:
        result = 10 / 0
    except Exception as e:
        print(f"예외 타입: {type(e).__name__}")
        print(f"예외 메시지: {str(e)}")
        print(f"예외 args: {e.args}")
        
        # 특정 예외인지 확인
        if isinstance(e, ZeroDivisionError):
            print("이것은 ZeroDivisionError입니다.")

check_exception_type()
```

### 8.3 사용자 정의 예외

#### 8.3.1 커스텀 예외 클래스
```python
# 기본 커스텀 예외
class CustomError(Exception):
    """사용자 정의 예외"""
    pass

class InvalidAgeError(Exception):
    """나이가 유효하지 않을 때 발생하는 예외"""
    def __init__(self, age, message="나이가 유효하지 않습니다"):
        self.age = age
        self.message = message
        super().__init__(self.message)
    
    def __str__(self):
        return f"{self.message}: {self.age}"

class BankAccountError(Exception):
    """은행 계좌 관련 예외의 기본 클래스"""
    pass

class InsufficientFundsError(BankAccountError):
    """잔액 부족 시 발생하는 예외"""
    def __init__(self, balance, amount):
        self.balance = balance
        self.amount = amount
        message = f"잔액 부족: 현재 잔액 {balance}원, 요청 금액 {amount}원"
        super().__init__(message)

class InvalidAccountError(BankAccountError):
    """잘못된 계좌번호일 때 발생하는 예외"""
    pass

# 커스텀 예외 사용 예시
class Person:
    def __init__(self, name, age):
        self.name = name
        if not self.is_valid_age(age):
            raise InvalidAgeError(age)
        self.age = age
    
    @staticmethod
    def is_valid_age(age):
        return isinstance(age, int) and 0 <= age <= 150

class BankAccount:
    def __init__(self, account_number, initial_balance=0):
        self.account_number = account_number
        self.balance = initial_balance
    
    def withdraw(self, amount):
        if amount > self.balance:
            raise InsufficientFundsError(self.balance, amount)
        self.balance -= amount
        return self.balance
    
    def deposit(self, amount):
        if amount <= 0:
            raise ValueError("입금 금액은 0보다 커야 합니다")
        self.balance += amount
        return self.balance

# 사용 예시
try:
    person = Person("Alice", -5)
except InvalidAgeError as e:
    print(f"Person 생성 실패: {e}")

try:
    account = BankAccount("123456", 1000)
    account.withdraw(1500)
except InsufficientFundsError as e:
    print(f"출금 실패: {e}")
except BankAccountError as e:
    print(f"계좌 오류: {e}")

try:
    account.deposit(-100)
except ValueError as e:
    print(f"입금 실패: {e}")
```

#### 8.3.2 예외 체이닝
```python
# 예외 체이닝: 원래 예외를 유지하면서 새 예외 발생
class DataProcessingError(Exception):
    """데이터 처리 중 발생하는 예외"""
    pass

def process_data(data):
    try:
        # 데이터 처리 중 오류 발생
        result = int(data) / 0
        return result
    except (ValueError, ZeroDivisionError) as e:
        # 원래 예외를 체이닝하여 새 예외 발생
        raise DataProcessingError("데이터 처리 중 오류가 발생했습니다") from e

def advanced_processing(data):
    try:
        return process_data(data)
    except DataProcessingError as e:
        print(f"고급 처리 실패: {e}")
        print(f"원인: {e.__cause__}")
        print(f"원인 타입: {type(e.__cause__).__name__}")

# 예외 체이닝 테스트
try:
    advanced_processing("invalid")
except Exception as e:
    print(f"\n전체 예외 체인:")
    current = e
    while current:
        print(f"- {type(current).__name__}: {current}")
        current = current.__cause__
```

### 8.4 예외 처리 모범 사례

#### 8.4.1 구체적인 예외 처리
```python
# 나쁜 예: 너무 광범위한 예외 처리
def bad_example():
    try:
        # 여러 가지 일을 함
        user_input = input("숫자 입력: ")
        number = int(user_input)
        result = 10 / number
        with open("data.txt", "r") as f:
            data = f.read()
        return result, data
    except Exception:  # 모든 예외를 잡음 - 나쁜 방법
        print("뭔가 잘못되었습니다")
        return None

# 좋은 예: 구체적인 예외 처리
def good_example():
    try:
        user_input = input("숫자 입력: ")
        number = int(user_input)
    except ValueError:
        print("유효한 숫자를 입력해주세요.")
        return None
    
    try:
        result = 10 / number
    except ZeroDivisionError:
        print("0으로 나눌 수 없습니다.")
        return None
    
    try:
        with open("data.txt", "r") as f:
            data = f.read()
    except FileNotFoundError:
        print("data.txt 파일을 찾을 수 없습니다.")
        return None
    except PermissionError:
        print("파일 읽기 권한이 없습니다.")
        return None
    
    return result, data

# 더 좋은 예: 함수 분리
def get_user_number():
    """사용자로부터 숫자 입력 받기"""
    while True:
        try:
            user_input = input("숫자 입력: ")
            return int(user_input)
        except ValueError:
            print("유효한 숫자를 입력해주세요.")
        except KeyboardInterrupt:
            print("\n프로그램을 종료합니다.")
            return None

def safe_divide(dividend, divisor):
    """안전한 나눗셈"""
    try:
        return dividend / divisor
    except ZeroDivisionError:
        raise ValueError("0으로 나눌 수 없습니다.")

def read_data_file(filename):
    """데이터 파일 읽기"""
    try:
        with open(filename, "r", encoding="utf-8") as f:
            return f.read()
    except FileNotFoundError:
        raise FileNotFoundError(f"'{filename}' 파일을 찾을 수 없습니다.")
    except PermissionError:
        raise PermissionError(f"'{filename}' 파일 읽기 권한이 없습니다.")
```

#### 8.4.2 예외 로깅과 디버깅
```python
import logging
import traceback

# 로깅 설정
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(levelname)s - %(message)s',
    handlers=[
        logging.FileHandler('app.log'),
        logging.StreamHandler()
    ]
)

logger = logging.getLogger(__name__)

def divide_with_logging(a, b):
    """로깅을 포함한 나눗셈"""
    try:
        logger.info(f"나눗셈 시도: {a} / {b}")
        result = a / b
        logger.info(f"나눗셈 성공: {result}")
        return result
    except ZeroDivisionError as e:
        logger.error(f"0으로 나누기 시도: {a} / {b}")
        logger.error(f"예외 상세: {e}")
        raise
    except Exception as e:
        logger.critical(f"예상치 못한 오류: {e}")
        logger.critical(f"스택 트레이스:\n{traceback.format_exc()}")
        raise

def process_user_data(user_data):
    """사용자 데이터 처리"""
    try:
        # 데이터 검증
        if not isinstance(user_data, dict):
            raise TypeError("사용자 데이터는 딕셔너리여야 합니다")
        
        required_fields = ['name', 'age', 'email']
        for field in required_fields:
            if field not in user_data:
                raise ValueError(f"필수 필드 '{field}'가 없습니다")
        
        # 데이터 처리
        age = int(user_data['age'])
        if age < 0 or age > 150:
            raise ValueError(f"유효하지 않은 나이: {age}")
        
        logger.info(f"사용자 데이터 처리 완료: {user_data['name']}")
        return True
        
    except (TypeError, ValueError) as e:
        logger.warning(f"데이터 검증 실패: {e}")
        logger.warning(f"입력 데이터: {user_data}")
        return False
    except Exception as e:
        logger.error(f"예상치 못한 오류: {e}")
        logger.error(f"트레이스백:\n{traceback.format_exc()}")
        return False

# 디버깅을 위한 예외 정보 출력
def debug_exception():
    try:
        numbers = [1, 2, 3]
        print(numbers[10])
    except Exception as e:
        print("=== 예외 디버깅 정보 ===")
        print(f"예외 타입: {type(e).__name__}")
        print(f"예외 메시지: {str(e)}")
        print(f"예외 args: {e.args}")
        print("\n=== 스택 트레이스 ===")
        traceback.print_exc()
        print("\n=== 포맷된 트레이스백 ===")
        print(traceback.format_exc())

# 사용 예시
try:
    result = divide_with_logging(10, 0)
except ZeroDivisionError:
    print("나눗셈 실패를 처리했습니다.")

# 잘못된 데이터로 테스트
invalid_data = {"name": "Alice", "age": "invalid"}
process_user_data(invalid_data)

debug_exception()
```

#### 8.4.3 컨텍스트 매니저와 예외 처리
```python
# 커스텀 컨텍스트 매니저
class DatabaseConnection:
    def __init__(self, connection_string):
        self.connection_string = connection_string
        self.connection = None
    
    def __enter__(self):
        print(f"데이터베이스 연결 중: {self.connection_string}")
        # 실제로는 데이터베이스 연결 코드
        self.connection = f"Connected to {self.connection_string}"
        return self.connection
    
    def __exit__(self, exc_type, exc_value, traceback):
        print("데이터베이스 연결 해제 중...")
        if exc_type is not None:
            print(f"예외가 발생했습니다: {exc_type.__name__}: {exc_value}")
            # 예외를 로깅하거나 정리 작업 수행
            return False  # 예외를 다시 발생시킴
        print("정상적으로 연결 해제됨")
        return True

# 사용 예시
try:
    with DatabaseConnection("postgresql://localhost:5432/mydb") as conn:
        print(f"연결 상태: {conn}")
        # 데이터베이스 작업
        raise ValueError("데이터베이스 쿼리 오류")
except ValueError as e:
    print(f"처리된 예외: {e}")

# 파일 처리를 위한 안전한 컨텍스트 매니저
class SafeFileManager:
    def __init__(self, filename, mode='r', encoding='utf-8'):
        self.filename = filename
        self.mode = mode
        self.encoding = encoding
        self.file = None
    
    def __enter__(self):
        try:
            self.file = open(self.filename, self.mode, encoding=self.encoding)
            return self.file
        except FileNotFoundError:
            print(f"파일 '{self.filename}'을 찾을 수 없어 새로 생성합니다.")
            self.file = open(self.filename, 'w', encoding=self.encoding)
            return self.file
        except PermissionError:
            print(f"파일 '{self.filename}'에 대한 권한이 없습니다.")
            raise
    
    def __exit__(self, exc_type, exc_value, traceback):
        if self.file and not self.file.closed:
            self.file.close()
            print(f"파일 '{self.filename}' 닫기 완료")
        
        if exc_type is not None:
            print(f"파일 작업 중 오류 발생: {exc_type.__name__}")
        return False

# 사용 예시
with SafeFileManager('test.txt', 'w') as f:
    f.write("테스트 내용입니다.")

# 여러 예외를 동시에 처리하는 함수
def robust_file_processor(filename):
    """강건한 파일 처리기"""
    try:
        with open(filename, 'r', encoding='utf-8') as file:
            lines = file.readlines()
            
        # 각 줄을 숫자로 변환 시도
        numbers = []
        for i, line in enumerate(lines, 1):
            try:
                number = float(line.strip())
                numbers.append(number)
            except ValueError:
                logger.warning(f"줄 {i}: '{line.strip()}'은 숫자가 아닙니다. 건너뜁니다.")
                continue
        
        if not numbers:
            raise ValueError("유효한 숫자가 하나도 없습니다.")
        
        # 통계 계산
        total = sum(numbers)
        average = total / len(numbers)
        
        return {
            'count': len(numbers),
            'total': total,
            'average': average,
            'min': min(numbers),
            'max': max(numbers)
        }
        
    except FileNotFoundError:
        logger.error(f"파일 '{filename}'을 찾을 수 없습니다.")
        return None
    except PermissionError:
        logger.error(f"파일 '{filename}' 읽기 권한이 없습니다.")
        return None
    except ValueError as e:
        logger.error(f"데이터 처리 오류: {e}")
        return None
    except Exception as e:
        logger.critical(f"예상치 못한 오류: {e}")
        logger.critical(traceback.format_exc())
        return None

# 테스트 데이터 파일 생성
with open('numbers.txt', 'w') as f:
    f.write("10.5\n20.3\ninvalid\n30.7\n40.2\n")

# 파일 처리 테스트
result = robust_file_processor('numbers.txt')
if result:
    print("파일 처리 결과:")
    for key, value in result.items():
        print(f"  {key}: {value}")
```

## 9. 테스트

### 9.1 단위 테스트 (unittest)

#### 9.1.1 기본 테스트 작성
```python
import unittest

# 테스트할 함수들
def add(a, b):
    """두 수를 더합니다."""
    return a + b

def divide(a, b):
    """나눗셈을 수행합니다."""
    if b == 0:
        raise ValueError("0으로 나눌 수 없습니다.")
    return a / b

def is_even(number):
    """숫자가 짝수인지 확인합니다."""
    return number % 2 == 0

class Calculator:
    """간단한 계산기 클래스"""
    def __init__(self):
        self.history = []
    
    def add(self, a, b):
        result = a + b
        self.history.append(f"{a} + {b} = {result}")
        return result
    
    def get_history(self):
        return self.history.copy()
    
    def clear_history(self):
        self.history.clear()

# 단위 테스트 클래스
class TestMathFunctions(unittest.TestCase):
    """수학 함수들에 대한 테스트"""
    
    def test_add_positive_numbers(self):
        """양수 덧셈 테스트"""
        self.assertEqual(add(2, 3), 5)
        self.assertEqual(add(10, 15), 25)
    
    def test_add_negative_numbers(self):
        """음수 덧셈 테스트"""
        self.assertEqual(add(-2, -3), -5)
        self.assertEqual(add(-10, 5), -5)
    
    def test_add_zero(self):
        """0과의 덧셈 테스트"""
        self.assertEqual(add(5, 0), 5)
        self.assertEqual(add(0, 0), 0)
    
    def test_divide_normal(self):
        """정상적인 나눗셈 테스트"""
        self.assertEqual(divide(10, 2), 5)
        self.assertAlmostEqual(divide(10, 3), 3.333333, places=5)
    
    def test_divide_by_zero(self):
        """0으로 나누기 예외 테스트"""
        with self.assertRaises(ValueError):
            divide(10, 0)
        
        with self.assertRaises(ValueError) as context:
            divide(5, 0)
        self.assertEqual(str(context.exception), "0으로 나눌 수 없습니다.")
    
    def test_is_even(self):
        """짝수 판별 테스트"""
        self.assertTrue(is_even(2))
        self.assertTrue(is_even(0))
        self.assertTrue(is_even(-4))
        self.assertFalse(is_even(1))
        self.assertFalse(is_even(-3))

class TestCalculator(unittest.TestCase):
    """계산기 클래스 테스트"""
    
    def setUp(self):
        """각 테스트 전에 실행되는 설정"""
        self.calc = Calculator()
    
    def tearDown(self):
        """각 테스트 후에 실행되는 정리"""
        # 여기서는 특별한 정리 작업이 없음
        pass
    
    def test_calculator_add(self):
        """계산기 덧셈 테스트"""
        result = self.calc.add(5, 3)
        self.assertEqual(result, 8)
    
    def test_history_tracking(self):
        """히스토리 추적 테스트"""
        self.calc.add(2, 3)
        self.calc.add(5, 7)
        
        history = self.calc.get_history()
        self.assertEqual(len(history), 2)
        self.assertIn("2 + 3 = 5", history)
        self.assertIn("5 + 7 = 12", history)
    
    def test_clear_history(self):
        """히스토리 클리어 테스트"""
        self.calc.add(1, 1)
        self.calc.clear_history()
        self.assertEqual(len(self.calc.get_history()), 0)

class TestDataTypes(unittest.TestCase):
    """다양한 데이터 타입 테스트"""
    
    def test_list_operations(self):
        """리스트 연산 테스트"""
        my_list = [1, 2, 3]
        my_list.append(4)
        
        self.assertIn(4, my_list)
        self.assertNotIn(5, my_list)
        self.assertEqual(len(my_list), 4)
    
    def test_string_operations(self):
        """문자열 연산 테스트"""
        text = "Hello World"
        
        self.assertGreater(len(text), 5)
        self.assertLess(len(text), 20)
        self.assertRegex(text, r"Hello.*")
        self.assertNotRegex(text, r"\d+")
    
    def test_dictionary_operations(self):
        """딕셔너리 연산 테스트"""
        person = {"name": "Alice", "age": 25}
        
        self.assertDictEqual(person, {"name": "Alice", "age": 25})
        self.assertEqual(person["name"], "Alice")
        
        # 키 존재 여부 테스트
        with self.assertRaises(KeyError):
            _ = person["height"]

# 클래스 레벨 설정
class TestWithClassSetup(unittest.TestCase):
    """클래스 레벨 설정/해제를 사용하는 테스트"""
    
    @classmethod
    def setUpClass(cls):
        """모든 테스트 전에 한 번만 실행"""
        print("클래스 설정: 테스트 시작")
        cls.shared_resource = "공유 리소스"
    
    @classmethod
    def tearDownClass(cls):
        """모든 테스트 후에 한 번만 실행"""
        print("클래스 해제: 테스트 완료")
    
    def test_shared_resource(self):
        """공유 리소스 테스트"""
        self.assertEqual(self.shared_resource, "공유 리소스")

# 테스트 실행
if __name__ == '__main__':
    # 모든 테스트 실행
    unittest.main(verbosity=2)
    
    # 특정 테스트만 실행하려면:
    # suite = unittest.TestLoader().loadTestsFromTestCase(TestMathFunctions)
    # unittest.TextTestRunner(verbosity=2).run(suite)
```

#### 9.1.2 고급 테스트 기법
```python
import unittest
from unittest.mock import Mock, patch, MagicMock
import tempfile
import os

# 외부 의존성이 있는 함수들
def get_weather_data(city):
    """외부 API에서 날씨 데이터를 가져오는 함수 (시뮬레이션)"""
    import requests  # 실제로는 requests 라이브러리 사용
    response = requests.get(f"http://api.weather.com/{city}")
    return response.json()

def save_to_file(data, filename):
    """파일에 데이터 저장"""
    with open(filename, 'w') as f:
        f.write(str(data))

def read_from_file(filename):
    """파일에서 데이터 읽기"""
    with open(filename, 'r') as f:
        return f.read()

class DataProcessor:
    """데이터 처리 클래스"""
    def __init__(self, api_client):
        self.api_client = api_client
    
    def process_user_data(self, user_id):
        raw_data = self.api_client.get_user(user_id)
        return {
            'id': raw_data['id'],
            'name': raw_data['name'].upper(),
            'email_domain': raw_data['email'].split('@')[1]
        }

class TestAdvancedTechniques(unittest.TestCase):
    """고급 테스트 기법들"""
    
    def test_with_temporary_file(self):
        """임시 파일을 사용한 테스트"""
        with tempfile.NamedTemporaryFile(mode='w', delete=False) as tf:
            tf.write("테스트 데이터")
            temp_filename = tf.name
        
        try:
            # 파일 읽기 테스트
            content = read_from_file(temp_filename)
            self.assertEqual(content, "테스트 데이터")
        finally:
            # 임시 파일 정리
            os.unlink(temp_filename)
    
    @patch('requests.get')
    def test_weather_api_mock(self, mock_get):
        """외부 API 모킹 테스트"""
        # Mock 응답 설정
        mock_response = Mock()
        mock_response.json.return_value = {
            'temperature': 25,
            'humidity': 60,
            'condition': 'sunny'
        }
        mock_get.return_value = mock_response
        
        # 함수 테스트
        result = get_weather_data('Seoul')
        
        # 검증
        self.assertEqual(result['temperature'], 25)
        mock_get.assert_called_once_with("http://api.weather.com/Seoul")
    
    def test_data_processor_with_mock(self):
        """Mock 객체를 사용한 의존성 테스트"""
        # Mock API 클라이언트 생성
        mock_api_client = Mock()
        mock_api_client.get_user.return_value = {
            'id': 123,
            'name': 'alice',
            'email': 'alice@example.com'
        }
        
        # 테스트 실행
        processor = DataProcessor(mock_api_client)
        result = processor.process_user_data(123)
        
        # 검증
        expected = {
            'id': 123,
            'name': 'ALICE',
            'email_domain': 'example.com'
        }
        self.assertEqual(result, expected)
        mock_api_client.get_user.assert_called_once_with(123)
    
    def test_exception_message(self):
        """예외 메시지 상세 테스트"""
        with self.assertRaisesRegex(ValueError, r"0으로 나눌 수 없습니다"):
            divide(10, 0)
    
    def test_multiple_assertions(self):
        """여러 조건을 한 번에 테스트"""
        with self.subTest("양수 테스트"):
            self.assertGreater(10, 0)
        
        with self.subTest("음수 테스트"):
            self.assertLess(-5, 0)
        
        with self.subTest("0 테스트"):
            self.assertEqual(0, 0)
    
    @unittest.skip("아직 구현되지 않은 기능")
    def test_future_feature(self):
        """향후 구현될 기능 테스트"""
        pass
    
    @unittest.skipIf(os.name == 'nt', "Windows에서는 실행하지 않음")
    def test_unix_specific(self):
        """Unix 전용 테스트"""
        self.assertTrue(True)
    
    def test_performance(self):
        """성능 테스트 예시"""
        import time
        
        start_time = time.time()
        
        # 테스트할 코드
        result = sum(range(10000))
        
        end_time = time.time()
        execution_time = end_time - start_time
        
        # 성능 검증 (1초 이내에 완료되어야 함)
        self.assertLess(execution_time, 1.0)
        self.assertEqual(result, 49995000)

# 테스트 스위트 구성
def create_test_suite():
    """사용자 정의 테스트 스위트"""
    suite = unittest.TestSuite()
    
    # 특정 테스트만 추가
    suite.addTest(TestMathFunctions('test_add_positive_numbers'))
    suite.addTest(TestCalculator('test_calculator_add'))
    suite.addTest(TestAdvancedTechniques('test_data_processor_with_mock'))
    
    return suite

if __name__ == '__main__':
    # 일반 테스트 실행
    unittest.main(verbosity=2, exit=False)
    
    # 커스텀 테스트 스위트 실행
    print("\n=== 커스텀 테스트 스위트 ===")
    runner = unittest.TextTestRunner(verbosity=2)
    runner.run(create_test_suite())
```

### 9.2 pytest를 사용한 테스트

#### 9.2.1 pytest 기본 사용법
```python
# pytest 설치: pip install pytest

# test_with_pytest.py
import pytest

# 기본 테스트 함수들 (test_로 시작해야 함)
def test_add():
    """기본 덧셈 테스트"""
    assert add(2, 3) == 5
    assert add(-1, 1) == 0

def test_divide():
    """나눗셈 테스트"""
    assert divide(10, 2) == 5
    assert divide(9, 3) == 3

def test_divide_by_zero():
    """0으로 나누기 예외 테스트"""
    with pytest.raises(ValueError):
        divide(10, 0)
    
    with pytest.raises(ValueError, match="0으로 나눌 수 없습니다"):
        divide(5, 0)

# 픽스처 사용
@pytest.fixture
def calculator():
    """계산기 픽스처"""
    return Calculator()

@pytest.fixture
def sample_data():
    """샘플 데이터 픽스처"""
    return [1, 2, 3, 4, 5]

def test_calculator_with_fixture(calculator):
    """픽스처를 사용한 계산기 테스트"""
    result = calculator.add(5, 3)
    assert result == 8
    assert len(calculator.get_history()) == 1

def test_data_processing(sample_data):
    """샘플 데이터를 사용한 테스트"""
    assert len(sample_data) == 5
    assert sum(sample_data) == 15
    assert max(sample_data) == 5

# 파라미터화된 테스트
@pytest.mark.parametrize("a,b,expected", [
    (2, 3, 5),
    (10, 15, 25),
    (-2, -3, -5),
    (0, 5, 5),
])
def test_add_parametrized(a, b, expected):
    """파라미터화된 덧셈 테스트"""
    assert add(a, b) == expected

@pytest.mark.parametrize("number,expected", [
    (2, True),
    (3, False),
    (0, True),
    (-4, True),
    (-3, False),
])
def test_is_even_parametrized(number, expected):
    """파라미터화된 짝수 판별 테스트"""
    assert is_even(number) == expected

# 마크를 사용한 테스트 분류
@pytest.mark.slow
def test_slow_operation():
    """느린 작업 테스트"""
    import time
    time.sleep(0.1)  # 시뮬레이션
    assert True

@pytest.mark.integration
def test_integration():
    """통합 테스트"""
    assert True

@pytest.mark.unit
def test_unit():
    """단위 테스트"""
    assert True

# 스킵과 조건부 실행
@pytest.mark.skip(reason="아직 구현되지 않음")
def test_not_implemented():
    """구현되지 않은 기능"""
    pass

@pytest.mark.skipif(os.name == 'nt', reason="Windows에서는 실행하지 않음")
def test_unix_only():
    """Unix 전용 테스트"""
    assert True

# 예상 실패
@pytest.mark.xfail(reason="알려진 버그")
def test_known_bug():
    """알려진 버그가 있는 테스트"""
    assert False

# 클래스 기반 테스트
class TestCalculatorClass:
    """계산기 클래스 테스트"""
    
    @pytest.fixture(autouse=True)
    def setup(self):
        """자동으로 실행되는 설정"""
        self.calc = Calculator()
    
    def test_add(self):
        assert self.calc.add(2, 3) == 5
    
    def test_history(self):
        self.calc.add(1, 1)
        assert len(self.calc.get_history()) == 1

# conftest.py 파일에 공통 픽스처 정의 (별도 파일)
# @pytest.fixture(scope="session")
# def database():
#     """데이터베이스 연결 픽스처 (세션 전체에서 한 번만 실행)"""
#     db = create_test_database()
#     yield db
#     db.close()

# pytest 실행 방법:
# pytest test_with_pytest.py                    # 모든 테스트 실행
# pytest test_with_pytest.py::test_add          # 특정 테스트 실행
# pytest -v                                     # 상세 출력
# pytest -k "add"                               # 이름에 'add'가 포함된 테스트만
# pytest -m "slow"                              # 'slow' 마크가 있는 테스트만
# pytest --tb=short                             # 짧은 트레이스백
# pytest --cov=mymodule                         # 커버리지 측정 (pytest-cov 설치 필요)
```
# Python 기본 문법 완전 정리

## 1. 변수와 자료형

### 1.1 변수 선언과 할당
```python
# 변수 선언 (타입 지정 없이)
name = "Alice"
age = 25
height = 165.5
is_student = True

# 다중 할당
x, y, z = 1, 2, 3
a = b = c = 10

# 변수명 규칙
valid_name = "good"      # 문자, 숫자, _ 사용 가능
_private = "private"     # _로 시작 가능
number123 = "good"       # 숫자 포함 가능
# 2invalid = "bad"       # 숫자로 시작 불가
# my-var = "bad"         # - 사용 불가
```

### 1.2 기본 자료형

#### 1.2.1 숫자형 (Numbers)
```python
# 정수 (int)
integer_num = 42
big_integer = 1234567890123456789  # 임의 크기 지원

# 실수 (float)
float_num = 3.14
scientific = 1.23e-4  # 과학적 표기법

# 복소수 (complex)
complex_num = 3 + 4j

# 진법 표현
binary = 0b1010      # 2진법 (10)
octal = 0o12         # 8진법 (10)
hexadecimal = 0xa    # 16진법 (10)

# 타입 확인
print(type(integer_num))  # <class 'int'>
print(isinstance(float_num, float))  # True
```

#### 1.2.2 문자열 (String)
```python
# 문자열 생성
single_quote = 'Hello'
double_quote = "World"
triple_quote = """여러 줄
문자열
가능"""

# 문자열 연산
greeting = "Hello" + " " + "World"  # 연결
repeat = "Ha" * 3                   # 반복: "HaHaHa"

# 문자열 인덱싱과 슬라이싱
text = "Python"
print(text[0])     # 'P' (첫 번째 문자)
print(text[-1])    # 'n' (마지막 문자)
print(text[0:3])   # 'Pyt' (0부터 2까지)
print(text[2:])    # 'thon' (2부터 끝까지)
print(text[:4])    # 'Pyth' (처음부터 3까지)
print(text[::2])   # 'Pto' (2칸씩 건너뛰기)

# 문자열 메서드
name = "  Alice Bob  "
print(name.strip())           # "Alice Bob" (공백 제거)
print(name.upper())           # "  ALICE BOB  "
print(name.lower())           # "  alice bob  "
print(name.replace("Alice", "Charlie"))  # "  Charlie Bob  "
print(name.split())           # ['Alice', 'Bob']
print("o" in "Hello")         # True (포함 여부)

# 문자열 포매팅
name = "Alice"
age = 25

# 1) % 포매팅 (구식)
print("이름: %s, 나이: %d" % (name, age))

# 2) .format() 메서드
print("이름: {}, 나이: {}".format(name, age))
print("이름: {name}, 나이: {age}".format(name=name, age=age))

# 3) f-string (Python 3.6+, 추천)
print(f"이름: {name}, 나이: {age}")
print(f"계산: {2 + 3}")
```

#### 1.2.3 불린형 (Boolean)
```python
# 불린값
is_true = True
is_false = False

# 불린 연산
print(True and False)  # False
print(True or False)   # True
print(not True)        # False

# 다른 타입의 불린 변환
print(bool(1))         # True
print(bool(0))         # False
print(bool(""))        # False (빈 문자열)
print(bool("hello"))   # True
print(bool([]))        # False (빈 리스트)
print(bool([1, 2]))    # True
```

### 1.3 컬렉션 자료형

#### 1.3.1 리스트 (List)
```python
# 리스트 생성
numbers = [1, 2, 3, 4, 5]
mixed = [1, "hello", 3.14, True]
empty_list = []
nested = [[1, 2], [3, 4], [5, 6]]

# 리스트 인덱싱과 슬라이싱
print(numbers[0])      # 1
print(numbers[-1])     # 5
print(numbers[1:4])    # [2, 3, 4]

# 리스트 메서드
fruits = ["apple", "banana"]
fruits.append("orange")           # 끝에 추가
fruits.insert(1, "grape")         # 특정 위치에 삽입
fruits.remove("banana")           # 값으로 제거
popped = fruits.pop()             # 마지막 요소 제거 후 반환
fruits.extend(["kiwi", "mango"])  # 여러 요소 추가

print(fruits)  # ['apple', 'grape', 'orange', 'kiwi', 'mango']
print(len(fruits))      # 길이
print(fruits.count("apple"))  # 개수 세기
print(fruits.index("grape"))  # 인덱스 찾기

# 리스트 정렬
numbers = [3, 1, 4, 1, 5]
numbers.sort()          # 원본 수정
print(numbers)          # [1, 1, 3, 4, 5]

numbers = [3, 1, 4, 1, 5]
sorted_nums = sorted(numbers)  # 새 리스트 반환
print(sorted_nums)      # [1, 1, 3, 4, 5]
print(numbers)          # [3, 1, 4, 1, 5] (원본 유지)

# 리스트 컴프리헨션
squares = [x**2 for x in range(5)]          # [0, 1, 4, 9, 16]
evens = [x for x in range(10) if x % 2 == 0]  # [0, 2, 4, 6, 8]
```

#### 1.3.2 튜플 (Tuple)
```python
# 튜플 생성 (불변)
coordinates = (10, 20)
single_tuple = (42,)  # 단일 요소 튜플은 쉼표 필요
empty_tuple = ()

# 튜플 언패킹
x, y = coordinates
print(f"x: {x}, y: {y}")  # x: 10, y: 20

# 튜플은 수정 불가
# coordinates[0] = 30  # TypeError 발생

# 튜플 메서드
numbers = (1, 2, 3, 2, 4, 2)
print(numbers.count(2))   # 3
print(numbers.index(3))   # 2
```

#### 1.3.3 딕셔너리 (Dictionary)
```python
# 딕셔너리 생성
person = {
    "name": "Alice",
    "age": 25,
    "city": "Seoul"
}

# 빈 딕셔너리
empty_dict = {}
# 또는
empty_dict = dict()

# 딕셔너리 접근과 수정
print(person["name"])        # "Alice"
print(person.get("age"))     # 25
print(person.get("height", "Unknown"))  # "Unknown" (기본값)

person["age"] = 26           # 수정
person["height"] = 165       # 추가
del person["city"]           # 삭제

# 딕셔너리 메서드
print(person.keys())         # dict_keys(['name', 'age', 'height'])
print(person.values())       # dict_values(['Alice', 26, 165])
print(person.items())        # dict_items([('name', 'Alice'), ('age', 26), ('height', 165)])

# 딕셔너리 순회
for key in person:
    print(f"{key}: {person[key]}")

for key, value in person.items():
    print(f"{key}: {value}")

# 딕셔너리 컴프리헨션
squares = {x: x**2 for x in range(5)}  # {0: 0, 1: 1, 2: 4, 3: 9, 4: 16}
```

#### 1.3.4 집합 (Set)
```python
# 집합 생성 (중복 제거, 순서 없음)
numbers = {1, 2, 3, 4, 5}
unique_chars = set("hello")  # {'h', 'e', 'l', 'o'}

# 집합 연산
set1 = {1, 2, 3, 4}
set2 = {3, 4, 5, 6}

print(set1 | set2)    # 합집합: {1, 2, 3, 4, 5, 6}
print(set1 & set2)    # 교집합: {3, 4}
print(set1 - set2)    # 차집합: {1, 2}
print(set1 ^ set2)    # 대칭차집합: {1, 2, 5, 6}

# 집합 메서드
fruits = {"apple", "banana"}
fruits.add("orange")         # 요소 추가
fruits.update(["grape", "kiwi"])  # 여러 요소 추가
fruits.remove("banana")      # 요소 제거 (없으면 에러)
fruits.discard("mango")      # 요소 제거 (없어도 에러 없음)

print("apple" in fruits)     # True (포함 여부)
```

### 1.4 타입 변환
```python
# 명시적 타입 변환
str_num = "123"
int_num = int(str_num)       # 123
float_num = float(str_num)   # 123.0

num = 42
str_from_num = str(num)      # "42"

# 리스트, 튜플, 집합 간 변환
list_data = [1, 2, 3, 2]
tuple_data = tuple(list_data)    # (1, 2, 3, 2)
set_data = set(list_data)        # {1, 2, 3}
back_to_list = list(set_data)    # [1, 2, 3]

# 문자열을 리스트로
chars = list("hello")            # ['h', 'e', 'l', 'l', 'o']
words = "apple,banana,orange".split(",")  # ['apple', 'banana', 'orange']
```

## 2. 조건문과 반복문

### 2.1 조건문 (if, elif, else)

#### 2.1.1 기본 if문
```python
age = 18

if age >= 18:
    print("성인입니다.")
else:
    print("미성년자입니다.")

# 다중 조건
score = 85

if score >= 90:
    grade = "A"
elif score >= 80:
    grade = "B"
elif score >= 70:
    grade = "C"
else:
    grade = "F"

print(f"점수: {score}, 등급: {grade}")
```

#### 2.1.2 비교 연산자
```python
x = 10
y = 20

print(x == y)    # False (같음)
print(x != y)    # True (다름)
print(x < y)     # True (작음)
print(x <= y)    # True (작거나 같음)
print(x > y)     # False (큼)
print(x >= y)    # False (크거나 같음)

# 체인 비교
age = 25
print(18 <= age <= 65)  # True
```

#### 2.1.3 논리 연산자
```python
age = 25
has_license = True

# and: 둘 다 True여야 True
if age >= 18 and has_license:
    print("운전 가능")

# or: 하나라도 True면 True
weekend = True
holiday = False
if weekend or holiday:
    print("쉬는 날")

# not: 반대
is_working = False
if not is_working:
    print("일하지 않는 중")
```

#### 2.1.4 멤버십 연산자
```python
fruits = ["apple", "banana", "orange"]

if "apple" in fruits:
    print("사과가 있습니다.")

if "grape" not in fruits:
    print("포도가 없습니다.")

# 문자열에서도 사용 가능
text = "Python Programming"
if "Python" in text:
    print("Python이 포함되어 있습니다.")
```

#### 2.1.5 삼항 연산자 (조건부 표현식)
```python
age = 20
status = "성인" if age >= 18 else "미성년자"
print(status)  # "성인"

# 함수 호출에서도 사용
def get_abs(x):
    return x if x >= 0 else -x

print(get_abs(-5))  # 5
```

### 2.2 반복문

#### 2.2.1 for 루프
```python
# 리스트 반복
fruits = ["apple", "banana", "orange"]
for fruit in fruits:
    print(f"과일: {fruit}")

# range() 함수 사용
for i in range(5):          # 0, 1, 2, 3, 4
    print(i)

for i in range(1, 6):       # 1, 2, 3, 4, 5
    print(i)

for i in range(0, 10, 2):   # 0, 2, 4, 6, 8
    print(i)

# enumerate() 사용 (인덱스와 값)
for index, fruit in enumerate(fruits):
    print(f"{index}: {fruit}")

# 딕셔너리 반복
person = {"name": "Alice", "age": 25, "city": "Seoul"}

for key in person:
    print(f"{key}: {person[key]}")

for key, value in person.items():
    print(f"{key}: {value}")

# zip() 함수 (여러 리스트 동시 반복)
names = ["Alice", "Bob", "Charlie"]
ages = [25, 30, 35]

for name, age in zip(names, ages):
    print(f"{name}: {age}세")
```

#### 2.2.2 while 루프
```python
# 기본 while문
count = 0
while count < 5:
    print(f"카운트: {count}")
    count += 1

# 무한 루프 (조건부 탈출)
while True:
    user_input = input("종료하려면 'quit' 입력: ")
    if user_input == "quit":
        break
    print(f"입력값: {user_input}")

# while-else
num = 5
while num > 0:
    print(num)
    num -= 1
else:
    print("카운트다운 완료!")  # break로 나가지 않으면 실행
```

#### 2.2.3 반복문 제어 (break, continue)
```python
# break: 루프 완전히 종료
for i in range(10):
    if i == 5:
        break
    print(i)  # 0, 1, 2, 3, 4

# continue: 현재 반복만 건너뛰고 다음 반복 계속
for i in range(10):
    if i % 2 == 0:  # 짝수면 건너뛰기
        continue
    print(i)  # 1, 3, 5, 7, 9

# 중첩 루프에서 break
for i in range(3):
    for j in range(3):
        if j == 1:
            break  # 안쪽 루프만 종료
        print(f"i: {i}, j: {j}")
```

#### 2.2.4 리스트 컴프리헨션 (고급)
```python
# 기본 형태
numbers = [1, 2, 3, 4, 5]
squares = [x**2 for x in numbers]
print(squares)  # [1, 4, 9, 16, 25]

# 조건부 컴프리헨션
evens = [x for x in range(10) if x % 2 == 0]
print(evens)  # [0, 2, 4, 6, 8]

# 중첩 루프
matrix = [[i*j for j in range(3)] for i in range(3)]
print(matrix)  # [[0, 0, 0], [0, 1, 2], [0, 2, 4]]

# 딕셔너리 컴프리헨션
word_lengths = {word: len(word) for word in ["apple", "banana", "orange"]}
print(word_lengths)  # {'apple': 5, 'banana': 6, 'orange': 6}

# 집합 컴프리헨션
unique_lengths = {len(word) for word in ["apple", "banana", "orange", "grape"]}
print(unique_lengths)  # {5, 6}
```

## 3. 함수

### 3.1 함수 정의와 호출

#### 3.1.1 기본 함수
```python
# 기본 함수 정의
def greet():
    print("안녕하세요!")

# 함수 호출
greet()  # "안녕하세요!"

# 매개변수가 있는 함수
def greet_person(name):
    print(f"안녕하세요, {name}님!")

greet_person("Alice")  # "안녕하세요, Alice님!"

# 반환값이 있는 함수
def add(a, b):
    return a + b

result = add(3, 5)
print(result)  # 8
```

#### 3.1.2 매개변수와 인수

##### 기본 매개변수
```python
def greet(name, greeting="안녕하세요"):
    return f"{greeting}, {name}님!"

print(greet("Alice"))              # "안녕하세요, Alice님!"
print(greet("Bob", "반갑습니다"))   # "반갑습니다, Bob님!"
```

##### 키워드 인수
```python
def introduce(name, age, city="서울"):
    return f"이름: {name}, 나이: {age}, 도시: {city}"

# 위치 인수
print(introduce("Alice", 25))

# 키워드 인수
print(introduce(age=30, name="Bob", city="부산"))

# 혼합 사용 (위치 인수가 먼저)
print(introduce("Charlie", age=35, city="대구"))
```

##### 가변 인수
```python
# *args: 여러 개의 위치 인수
def sum_all(*numbers):
    return sum(numbers)

print(sum_all(1, 2, 3, 4, 5))  # 15
print(sum_all(10, 20))         # 30

# **kwargs: 여러 개의 키워드 인수
def print_info(**info):
    for key, value in info.items():
        print(f"{key}: {value}")

print_info(name="Alice", age=25, city="서울")
# name: Alice
# age: 25
# city: 서울

# 혼합 사용
def flexible_func(required, *args, **kwargs):
    print(f"필수: {required}")
    print(f"추가 위치 인수: {args}")
    print(f"키워드 인수: {kwargs}")

flexible_func("필수값", 1, 2, 3, name="Alice", age=25)
```

### 3.2 함수의 고급 기능

#### 3.2.1 람다 함수
```python
# 람다 함수 (익명 함수)
square = lambda x: x**2
print(square(5))  # 25

# 여러 매개변수
add = lambda x, y: x + y
print(add(3, 4))  # 7

# 함수의 인수로 사용
numbers = [1, 2, 3, 4, 5]
squared = list(map(lambda x: x**2, numbers))
print(squared)  # [1, 4, 9, 16, 25]

evens = list(filter(lambda x: x % 2 == 0, numbers))
print(evens)  # [2, 4]
```

#### 3.2.2 내장 함수들
```python
numbers = [1, 2, 3, 4, 5]

# map(): 각 요소에 함수 적용
def square(x):
    return x**2

squared = list(map(square, numbers))
print(squared)  # [1, 4, 9, 16, 25]

# filter(): 조건을 만족하는 요소만 필터링
def is_even(x):
    return x % 2 == 0

evens = list(filter(is_even, numbers))
print(evens)  # [2, 4]

# reduce(): 누적 연산 (functools 모듈 필요)
from functools import reduce

def add(x, y):
    return x + y

total = reduce(add, numbers)
print(total)  # 15

# sorted(): 정렬
students = [("Alice", 85), ("Bob", 92), ("Charlie", 78)]
sorted_by_grade = sorted(students, key=lambda x: x[1], reverse=True)
print(sorted_by_grade)  # [('Bob', 92), ('Alice', 85), ('Charlie', 78)]
```

#### 3.2.3 함수의 스코프
```python
# 전역 변수
global_var = "전역 변수"

def function1():
    # 지역 변수
    local_var = "지역 변수"
    print(f"함수 내부: {global_var}")
    print(f"함수 내부: {local_var}")

function1()
# print(local_var)  # NameError: 함수 외부에서 지역 변수 접근 불가

# global 키워드
counter = 0

def increment():
    global counter  # 전역 변수 수정
    counter += 1

increment()
print(counter)  # 1

# nonlocal 키워드 (중첩 함수)
def outer():
    x = 10
    
    def inner():
        nonlocal x  # 외부 함수의 변수 수정
        x += 1
        return x
    
    return inner

func = outer()
print(func())  # 11
print(func())  # 12
```

#### 3.2.4 데코레이터 (기초)
```python
# 간단한 데코레이터
def my_decorator(func):
    def wrapper():
        print("함수 실행 전")
        func()
        print("함수 실행 후")
    return wrapper

@my_decorator
def say_hello():
    print("안녕하세요!")

say_hello()
# 함수 실행 전
# 안녕하세요!
# 함수 실행 후

# 인수가 있는 함수용 데코레이터
def timer_decorator(func):
    import time
    def wrapper(*args, **kwargs):
        start = time.time()
        result = func(*args, **kwargs)
        end = time.time()
        print(f"실행 시간: {end - start:.4f}초")
        return result
    return wrapper

@timer_decorator
def slow_function():
    import time
    time.sleep(1)
    return "완료"

result = slow_function()
```

## 4. 클래스와 객체지향

### 4.1 클래스 기초

#### 4.1.1 클래스 정의와 객체 생성
```python
# 기본 클래스 정의
class Person:
    # 클래스 변수 (모든 인스턴스가 공유)
    species = "Homo sapiens"
    
    # 생성자 메서드
    def __init__(self, name, age):
        # 인스턴스 변수
        self.name = name
        self.age = age
    
    # 인스턴스 메서드
    def introduce(self):
        return f"안녕하세요, 저는 {self.name}이고 {self.age}세입니다."
    
    def have_birthday(self):
        self.age += 1
        print(f"{self.name}의 나이가 {self.age}세가 되었습니다.")

# 객체 생성
person1 = Person("Alice", 25)
person2 = Person("Bob", 30)

# 메서드 호출
print(person1.introduce())  # "안녕하세요, 저는 Alice이고 25세입니다."
person1.have_birthday()     # "Alice의 나이가 26세가 되었습니다."

# 속성 접근
print(person1.name)         # "Alice"
print(person1.age)          # 26
print(Person.species)       # "Homo sapiens"
```

#### 4.1.2 클래스 메서드와 정적 메서드
```python
class MathUtils:
    pi = 3.14159
    
    def __init__(self, name):
        self.name = name
    
    # 인스턴스 메서드
    def instance_method(self):
        return f"{self.name}에서 호출됨"
    
    # 클래스 메서드
    @classmethod
    def circle_area(cls, radius):
        return cls.pi * radius ** 2
    
    # 정적 메서드
    @staticmethod
    def add(a, b):
        return a + b

# 사용 예시
math_obj = MathUtils("계산기")

# 인스턴스 메서드 (객체를 통해 호출)
print(math_obj.instance_method())

# 클래스 메서드 (클래스를 통해 호출)
print(MathUtils.circle_area(5))  # 78.53975

# 정적 메서드 (클래스나 객체 모두를 통해 호출 가능)
print(MathUtils.add(3, 4))       # 7
print(math_obj.add(3, 4))        # 7
```

### 4.2 상속

#### 4.2.1 기본 상속
```python
# 부모 클래스
class Animal:
    def __init__(self, name):
        self.name = name
    
    def speak(self):
        pass  # 추상 메서드 (자식 클래스에서 구현)
    
    def info(self):
        return f"이름: {self.name}"

# 자식 클래스
class Dog(Animal):
    def __init__(self, name, breed):
        super().__init__(name)  # 부모 클래스 생성자 호출
        self.breed = breed
    
    def speak(self):  # 메서드 오버라이딩
        return "멍멍!"
    
    def fetch(self):  # 자식 클래스만의 메서드
        return f"{self.name}이 공을 가져왔습니다."

class Cat(Animal):
    def speak(self):
        return "야옹!"
    
    def climb(self):
        return f"{self.name}이 나무에 올라갔습니다."

# 사용 예시
dog = Dog("바둑이", "진돗개")
cat = Cat("나비")

print(dog.info())    # "이름: 바둑이"
print(dog.speak())   # "멍멍!"
print(dog.fetch())   # "바둑이이 공을 가져왔습니다."

print(cat.info())    # "이름: 나비"
print(cat.speak())   # "야옹!"
print(cat.climb())   # "나비이 나무에 올라갔습니다."

# 다형성
animals = [dog, cat]
for animal in animals:
    print(f"{animal.name}: {animal.speak()}")
```

#### 4.2.2 다중 상속
```python
class Flyable:
    def fly(self):
        return "날고 있습니다."

class Swimmable:
    def swim(self):
        return "수영하고 있습니다."

class Duck(Animal, Flyable, Swimmable):
    def speak(self):
        return "꽥꽥!"

duck = Duck("도날드")
print(duck.speak())  # "꽥꽥!"
print(duck.fly())    # "날고 있습니다."
print(duck.swim())   # "수영하고 있습니다."

# MRO (Method Resolution Order) 확인
print(Duck.__mro__)  # 메서드 검색 순서
```

### 4.3 캡슐화

#### 4.3.1 접근 제어자
```python
class BankAccount:
    def __init__(self, owner, initial_balance=0):
        self.owner = owner              # public
        self._balance = initial_balance # protected (관례상 비공개)
        self.__account_number = self._generate_account_number()  # private
    
    def _generate_account_number(self):  # protected 메서드
        import random
        return f"ACC{random.randint(100000, 999999)}"
    
    def __validate_amount(self, amount):  # private 메서드
        return amount > 0
    
    # 잔액 조회 (getter)
    def get_balance(self):
        return self._balance
    
    # 입금
    def deposit(self, amount):
        if self.__validate_amount(amount):
            self._balance += amount
            return True
        return False
    
    # 출금
    def withdraw(self, amount):
        if self.__validate_amount(amount) and amount <= self._balance:
            self._balance -= amount
            return True
        return False
    
    def get_account_info(self):
        return f"계좌주: {self.owner}, 계좌번호: {self.__account_number}"

# 사용 예시
account = BankAccount("Alice", 1000)

print(account.owner)           # "Alice" (public 접근 가능)
print(account.get_balance())   # 1000

account.deposit(500)
print(account.get_balance())   # 1500

# print(account.__account_number)  # AttributeError (private 접근 불가)
# 하지만 name mangling으로 접근 가능 (권장하지 않음)
print(account._BankAccount__account_number)  # 실제 계좌번호
```

#### 4.3.2 프로퍼티 (Property)
```python
class Temperature:
    def __init__(self):
        self._celsius = 0
    
    # getter
    @property
    def celsius(self):
        return self._celsius
    
    # setter
    @celsius.setter
    def celsius(self, value):
        if value < -273.15:
            raise ValueError("절대영도보다 낮을 수 없습니다.")
        self._celsius = value
    
    # 계산된 속성
    @property
    def fahrenheit(self):
        return (self._celsius * 9/5) + 32
    
    @fahrenheit.setter
    def fahrenheit(self, value):
        self._celsius = (value - 32) * 5/9
    
    @property
    def kelvin(self):
        return self._celsius + 273.15

# 사용 예시
temp = Temperature()
temp.celsius = 25
print(f"섭씨: {temp.celsius}°C")      # 25°C
print(f"화씨: {temp.fahrenheit}°F")   # 77.0°F
print(f"켈빈: {temp.kelvin}K")        # 298.15K

temp.fahrenheit = 100
print(f"섭씨: {temp.celsius}°C")      # 37.77777777777778°C
```

### 4.4 특수 메서드 (매직 메서드)
```python
class Vector:
    def __init__(self, x, y):
        self.x = x
        self.y = y
    
    # 문자열 표현
    def __str__(self):
        return f"Vector({self.x}, {self.y})"
    
    def __repr__(self):
        return f"Vector({self.x}, {self.y})"
    
    # 연산자 오버로딩
    def __add__(self, other):
        return Vector(self.x + other.x, self.y + other.y)
    
    def __sub__(self, other):
        return Vector(self.x - other.x, self.y - other.y)
    
    def __mul__(self, scalar):
        return Vector(self.x * scalar, self.y * scalar)
    
    # 비교 연산자
    def __eq__(self, other):
        return self.x == other.x and self.y == other.y
    
    def __lt__(self, other):
        return self.magnitude() < other.magnitude()
    
    # 길이 반환
    def __len__(self):
        return int(self.magnitude())
    
    # 인덱싱 지원
    def __getitem__(self, index):
        if index == 0:
            return self.x
        elif index == 1:
            return self.y
        else:
            raise IndexError("벡터는 0, 1 인덱스만 지원합니다.")
    
    def magnitude(self):
        return (self.x**2 + self.y**2)**0.5

# 사용 예시
v1 = Vector(3, 4)
v2 = Vector(1, 2)

print(v1)           # Vector(3, 4)
print(v1 + v2)      # Vector(4, 6)
print(v1 - v2)      # Vector(2, 2)
print(v1 * 2)       # Vector(6, 8)
print(v1 == v2)     # False
print(len(v1))      # 5
print(v1[0], v1[1]) # 3 4
```

## 5. 모듈과 패키지

### 5.1 모듈

#### 5.1.1 모듈 생성과 import
```python
# math_utils.py 파일 생성
def add(a, b):
    """두 수를 더합니다."""
    return a + b

def multiply(a, b):
    """두 수를 곱합니다."""
    return a * b

PI = 3.14159

class Calculator:
    def __init__(self):
        self.history = []
    
    def calculate(self, operation, a, b):
        if operation == "add":
            result = add(a, b)
        elif operation == "multiply":
            result = multiply(a, b)
        else:
            result = None
        
        self.history.append(f"{operation}({a}, {b}) = {result}")
        return result

# 실행될 때만 동작하는 코드
if __name__ == "__main__":
    print("math_utils 모듈이 직접 실행되었습니다.")
    print(f"PI 값: {PI}")
```

```python
# main.py 파일에서 모듈 사용

# 1. 전체 모듈 import
import math_utils
result = math_utils.add(3, 4)
print(result)  # 7

# 2. 특정 함수만 import
from math_utils import add, PI
result = add(5, 6)
print(f"결과: {result}, PI: {PI}")

# 3. 별칭 사용
import math_utils as math
result = math.multiply(3, 4)

# 4. 모든 것을 import (권장하지 않음)
from math_utils import *
calc = Calculator()
print(calc.calculate("add", 10, 20))
```

#### 5.1.2 내장 모듈 사용
```python
# datetime 모듈
import datetime
from datetime import datetime, timedelta

now = datetime.now()
print(f"현재 시간: {now}")

tomorrow = now + timedelta(days=1)
print(f"내일: {tomorrow}")

# random 모듈
import random

print(random.randint(1, 10))      # 1~10 사이 정수
print(random.choice([1, 2, 3, 4, 5]))  # 리스트에서 랜덤 선택
print(random.random())            # 0~1 사이 실수

# os 모듈
import os

print(os.getcwd())                # 현재 작업 디렉토리
print(os.listdir('.'))            # 현재 디렉토리 파일 목록

# sys 모듈
import sys

print(sys.version)                # Python 버전
print(sys.path)                   # 모듈 검색 경로

# math 모듈
import math

print(math.sqrt(16))              # 4.0
print(math.pi)                    # 3.141592653589793
print(math.ceil(4.3))             # 5 (올림)
print(math.floor(4.7))            # 4 (내림)

# json 모듈
import json

data = {"name": "Alice", "age": 25}
json_string = json.dumps(data)    # 딕셔너리를 JSON 문자열로
print(json_string)                # {"name": "Alice", "age": 25}

parsed_data = json.loads(json_string)  # JSON 문자열을 딕셔너리로
print(parsed_data)                # {'name': 'Alice', 'age': 25}
```

### 5.2 패키지

#### 5.2.1 패키지 구조 생성
```
my_package/
    __init__.py
    math_operations/
        __init__.py
        basic.py
        advanced.py
    string_operations/
        __init__.py
        formatting.py
        validation.py
```

```python
# my_package/__init__.py
"""
수학과 문자열 연산을 위한 패키지
"""
__version__ = "1.0.0"
__author__ = "Your Name"

# 패키지 수준에서 import할 수 있는 것들
from .math_operations.basic import add, subtract
from .string_operations.formatting import capitalize_words

# my_package/math_operations/__init__.py
from .basic import add, subtract, multiply, divide
from .advanced import power, sqrt

# my_package/math_operations/basic.py
def add(a, b):
    return a + b

def subtract(a, b):
    return a - b

def multiply(a, b):
    return a * b

def divide(a, b):
    if b == 0:
        raise ValueError("0으로 나눌 수 없습니다.")
    return a / b

# my_package/math_operations/advanced.py
import math

def power(base, exponent):
    return base ** exponent

def sqrt(number):
    return math.sqrt(number)

# my_package/string_operations/formatting.py
def capitalize_words(text):
    return ' '.join(word.capitalize() for word in text.split())

def remove_spaces(text):
    return text.replace(' ', '')
```

```python
# 패키지 사용 예시

# 1. 전체 패키지 import
import my_package
result = my_package.add(3, 4)

# 2. 서브패키지 import
from my_package.math_operations import basic
result = basic.multiply(3, 4)

# 3. 특정 모듈 import
from my_package.math_operations.advanced import power
result = power(2, 3)

# 4. 여러 모듈에서 import
from my_package.math_operations import add, subtract
from my_package.string_operations.formatting import capitalize_words

print(add(10, 5))
print(capitalize_words("hello world"))
```

#### 5.2.2 상대 import와 절대 import
```python
# my_package/math_operations/basic.py 내에서

# 절대 import
from my_package.string_operations.formatting import capitalize_words

# 상대 import
from ..string_operations.formatting import capitalize_words  # 상위 패키지에서
from .advanced import power  # 같은 패키지에서

# my_package/math_operations/calculator.py
from .basic import add, subtract  # 같은 디렉토리
from ..string_operations import formatting  # 상위 디렉토리의 다른 패키지

class Calculator:
    def __init__(self):
        self.result = 0
    
    def add(self, value):
        self.result = add(self.result, value)
        return self
    
    def subtract(self, value):
        self.result = subtract(self.result, value)
        return self
    
    def get_result(self):
        return self.result
```

## 6. 파일 입출력

### 6.1 파일 읽기와 쓰기

#### 6.1.1 기본 파일 조작
```python
# 파일 쓰기
with open('example.txt', 'w', encoding='utf-8') as file:
    file.write("안녕하세요!\n")
    file.write("Python 파일 입출력 예시입니다.\n")

# 파일 읽기
with open('example.txt', 'r', encoding='utf-8') as file:
    content = file.read()
    print(content)

# 줄 단위로 읽기
with open('example.txt', 'r', encoding='utf-8') as file:
    lines = file.readlines()
    for i, line in enumerate(lines, 1):
        print(f"줄 {i}: {line.strip()}")

# 한 줄씩 처리 (메모리 효율적)
with open('example.txt', 'r', encoding='utf-8') as file:
    for line in file:
        print(f"읽은 줄: {line.strip()}")

# 파일 추가 모드
with open('example.txt', 'a', encoding='utf-8') as file:
    file.write("추가된 내용입니다.\n")
```

#### 6.1.2 파일 모드와 옵션
```python
# 다양한 파일 모드
modes = {
    'r': '읽기 전용 (기본값)',
    'w': '쓰기 전용 (파일 내용 삭제)',
    'a': '추가 모드 (파일 끝에 추가)',
    'x': '배타적 생성 (파일이 이미 있으면 실패)',
    'b': '바이너리 모드 (rb, wb, ab)',
    't': '텍스트 모드 (기본값)',
    '+': '읽기+쓰기 모드'
}

# 바이너리 파일 처리
with open('image.jpg', 'rb') as file:
    binary_data = file.read()
    print(f"파일 크기: {len(binary_data)} 바이트")

# 바이너리 파일 복사
with open('image.jpg', 'rb') as src:
    with open('image_copy.jpg', 'wb') as dst:
        dst.write(src.read())

# 파일 존재 여부 확인
import os

if os.path.exists('example.txt'):
    print("파일이 존재합니다.")
    print(f"파일 크기: {os.path.getsize('example.txt')} 바이트")
```

#### 6.1.3 CSV 파일 처리
```python
import csv

# CSV 파일 쓰기
students = [
    ['이름', '나이', '성적'],
    ['Alice', 20, 85],
    ['Bob', 22, 92],
    ['Charlie', 21, 78]
]

with open('students.csv', 'w', newline='', encoding='utf-8') as file:
    writer = csv.writer(file)
    writer.writerows(students)

# CSV 파일 읽기
with open('students.csv', 'r', encoding='utf-8') as file:
    reader = csv.reader(file)
    for row in reader:
        print(row)

# 딕셔너리로 CSV 처리
with open('students.csv', 'r', encoding='utf-8') as file:
    reader = csv.DictReader(file)
    for row in reader:
        print(f"이름: {row['이름']}, 나이: {row['나이']}, 성적: {row['성적']}")

# 딕셔너리로 CSV 쓰기
students_dict = [
    {'이름': 'David', '나이': 23, '성적': 88},
    {'이름': 'Eve', '나이': 20, '성적': 95}
]

with open('students_dict.csv', 'w', newline='', encoding='utf-8') as file:
    fieldnames = ['이름', '나이', '성적']
    writer = csv.DictWriter(file, fieldnames=fieldnames)
    writer.writeheader()
    writer.writerows(students_dict)
```

#### 6.1.4 JSON 파일 처리
```python
import json

# 데이터 준비
data = {
    "students": [
        {"name": "Alice", "age": 20, "grades": [85, 92, 78]},
        {"name": "Bob", "age": 22, "grades": [92, 88, 95]},
        {"name": "Charlie", "age": 21, "grades": [78, 85, 90]}
    ],
    "course": "Python Programming",
    "semester": "2024-1"
}

# JSON 파일 쓰기
with open('students.json', 'w', encoding='utf-8') as file:
    json.dump(data, file, ensure_ascii=False, indent=2)

# JSON 파일 읽기
with open('students.json', 'r', encoding='utf-8') as file:
    loaded_data = json.load(file)
    print(f"과목: {loaded_data['course']}")
    for student in loaded_data['students']:
        avg_grade = sum(student['grades']) / len(student['grades'])
        print(f"{student['name']}: 평균 {avg_grade:.1f}점")

# JSON 문자열 처리
json_string = json.dumps(data, ensure_ascii=False, indent=2)
print("JSON 문자열:")
print(json_string)

parsed_data = json.loads(json_string)
print(f"파싱된 데이터 타입: {type(parsed_data)}")
```

### 6.2 디렉토리와 경로 조작
```python
import os
import shutil
from pathlib import Path

# os 모듈 사용
current_dir = os.getcwd()
print(f"현재 디렉토리: {current_dir}")

# 디렉토리 생성
os.makedirs('test_dir/sub_dir', exist_ok=True)

# 파일/디렉토리 목록
files = os.listdir('.')
for file in files:
    if os.path.isfile(file):
        print(f"파일: {file}")
    elif os.path.isdir(file):
        print(f"디렉토리: {file}")

# 경로 조작
file_path = os.path.join('test_dir', 'sub_dir', 'test.txt')
print(f"경로: {file_path}")
print(f"디렉토리: {os.path.dirname(file_path)}")
print(f"파일명: {os.path.basename(file_path)}")
print(f"확장자: {os.path.splitext(file_path)[1]}")

# pathlib 사용 (Python 3.4+, 더 직관적)
path = Path('test_dir') / 'sub_dir' / 'test.txt'
print(f"경로: {path}")
print(f"부모 디렉토리: {path.parent}")
print(f"파일명: {path.name}")
print(f"확장자: {path.suffix}")

# 파일 생성
path.parent.mkdir(parents=True, exist_ok=True)
path.write_text("테스트 내용", encoding='utf-8')

# 파일 정보
if path.exists():
    print(f"파일 크기: {path.stat().st_size} 바이트")
    print(f"파일 내용: {path.read_text(encoding='utf-8')}")

# 디렉토리 순회
for file_path in Path('.').glob('*.py'):
    print(f"Python 파일: {file_path}")

for file_path in Path('.').rglob('*.txt'):  # 재귀적 검색
    print(f"텍스트 파일: {file_path}")

# 파일/디렉토리 이동과 복사
shutil.copy('students.csv', 'test_dir/students_backup.csv')  # 파일 복사
shutil.move('test_dir/students_backup.csv', 'test_dir/sub_dir/')  # 파일 이동

# 디렉토리 전체 복사
shutil.copytree('test_dir', 'test_dir_copy')

# 디렉토리 삭제
shutil.rmtree('test_dir_copy')
```

## 7. 내장 함수와 표준 라이브러리

### 7.1 주요 내장 함수

#### 7.1.1 기본 내장 함수
```python
# 수학 관련
print(abs(-5))           # 5 (절댓값)
print(round(3.14159, 2)) # 3.14 (반올림)
print(pow(2, 3))         # 8 (거듭제곱)
print(divmod(17, 5))     # (3, 2) (몫과 나머지)

# 형변환
print(int("123"))        # 123
print(float("3.14"))     # 3.14
print(str(42))           # "42"
print(bool(1))           # True
print(list("hello"))     # ['h', 'e', 'l', 'l', 'o']
print(tuple([1, 2, 3]))  # (1, 2, 3)
print(set([1, 2, 2, 3])) # {1, 2, 3}

# 시퀀스 관련
numbers = [1, 2, 3, 4, 5]
print(len(numbers))      # 5 (길이)
print(max(numbers))      # 5 (최댓값)
print(min(numbers))      # 1 (최솟값)
print(sum(numbers))      # 15 (합계)
print(sorted(numbers, reverse=True))  # [5, 4, 3, 2, 1]

# 기타 유용한 함수
print(any([False, True, False]))  # True (하나라도 True면)
print(all([True, True, False]))   # False (모두 True여야)
print(zip([1, 2, 3], ['a', 'b', 'c']))  # zip 객체
print(list(zip([1, 2, 3], ['a', 'b', 'c'])))  # [(1, 'a'), (2, 'b'), (3, 'c')]

# enumerate
fruits = ['apple', 'banana', 'orange']
for index, fruit in enumerate(fruits, start=1):
    print(f"{index}. {fruit}")

# range
print(list(range(5)))         # [0, 1, 2, 3, 4]
print(list(range(2, 8)))      # [2, 3, 4, 5, 6, 7]
print(list(range(0, 10, 2)))  # [0, 2, 4, 6, 8]
```

#### 7.1.2 고급 내장 함수
```python
# map, filter, reduce 예시
numbers = [1, 2, 3, 4, 5]

# map: 각 요소에 함수 적용
squares = list(map(lambda x: x**2, numbers))
print(squares)  # [1, 4, 9, 16, 25]

# filter: 조건을 만족하는 요소만 필터링
evens = list(filter(lambda x: x % 2 == 0, numbers))
print(evens)  # [2, 4]

# reduce: 누적 연산
from functools import reduce
total = reduce(lambda x, y: x + y, numbers)
print(total)  # 15

# isinstance, hasattr, getattr
class Person:
    def __init__(self, name):
        self.name = name
    
    def greet(self):
        return f"Hello, I'm {self.name}"

person = Person("Alice")

print(isinstance(person, Person))        # True
print(hasattr(person, 'name'))          # True
print(hasattr(person, 'age'))           # False
print(getattr(person, 'name'))          # "Alice"
print(getattr(person, 'age', 'Unknown')) # "Unknown" (기본값)

# vars, dir
print(vars(person))  # {'name': 'Alice'} (객체의 __dict__)
print(dir(person))   # 객체의 모든 속성과 메서드 리스트

# id, type
print(id(person))    # 객체의 메모리 주소
print(type(person))  # <class '__main__.Person'>

# globals, locals
def test_function():
    local_var = "지역 변수"
    print("지역 변수들:", locals())

global_var = "전역 변수"
print("전역 변수들 (일부):", {k: v for k, v in globals().items() if not k.startswith('_')})
test_function()
```

### 7.2 중요한 표준 라이브러리

#### 7.2.1 collections 모듈
```python
from collections import Counter, defaultdict, deque, namedtuple, OrderedDict

# Counter: 개수 세기
text = "hello world"
counter = Counter(text)
print(counter)  # Counter({'l': 3, 'o': 2, 'h': 1, 'e': 1, ' ': 1, 'w': 1, 'r': 1, 'd': 1})
print(counter.most_common(3))  # [('l', 3), ('o', 2), ('h', 1)]

words = ['apple', 'banana', 'apple', 'orange', 'banana', 'apple']
word_count = Counter(words)
print(word_count['apple'])  # 3

# defaultdict: 기본값이 있는 딕셔너리
dd = defaultdict(list)
dd['fruits'].append('apple')
dd['fruits'].append('banana')
print(dd)  # defaultdict(<class 'list'>, {'fruits': ['apple', 'banana']})

# 그룹화 예시
students = [('Alice', 'Math'), ('Bob', 'Science'), ('Charlie', 'Math'), ('David', 'Science')]
groups = defaultdict(list)
for name, subject in students:
    groups[subject].append(name)
print(dict(groups))  # {'Math': ['Alice', 'Charlie'], 'Science': ['Bob', 'David']}

# deque: 양방향 큐
dq = deque([1, 2, 3])
dq.appendleft(0)    # 왼쪽에 추가
dq.append(4)        # 오른쪽에 추가
print(dq)           # deque([0, 1, 2, 3, 4])

print(dq.popleft()) # 0 (왼쪽에서 제거)
print(dq.pop())     # 4 (오른쪽에서 제거)
print(dq)           # deque([1, 2, 3])

# namedtuple: 이름이 있는 튜플
Point = namedtuple('Point', ['x', 'y'])
p = Point(3, 4)
print(f"x: {p.x}, y: {p.y}")  # x: 3, y: 4
print(p._asdict())             # {'x': 3, 'y': 4}

Person = namedtuple('Person', 'name age city')
person = Person('Alice', 25, 'Seoul')
print(person.name)             # Alice
```

#### 7.2.2 itertools 모듈
```python
import itertools

# count: 무한 카운터
counter = itertools.count(10, 2)  # 10부터 2씩 증가
for i, num in enumerate(counter):
    if i >= 5:
        break
    print(num)  # 10, 12, 14, 16, 18

# cycle: 무한 반복
colors = itertools.cycle(['red', 'green', 'blue'])
for i, color in enumerate(colors):
    if i >= 7:
        break
    print(color)  # red, green, blue, red, green, blue, red

# repeat: 값 반복
repeated = list(itertools.repeat('hello', 3))
print(repeated)  # ['hello', 'hello', 'hello']

# chain: 여러 이터러블 연결
list1 = [1, 2, 3]
list2 = [4, 5, 6]
list3 = [7, 8, 9]
chained = list(itertools.chain(list1, list2, list3))
print(chained)  # [1, 2, 3, 4, 5, 6, 7, 8, 9]

# combinations: 조합
items = ['A', 'B', 'C', 'D']
for combo in itertools.combinations(items, 2):
    print(combo)  # ('A', 'B'), ('A', 'C'), ('A', 'D'), ('B', 'C'), ('B', 'D'), ('C', 'D')

# permutations: 순열
for perm in itertools.permutations(['A', 'B', 'C'], 2):
    print(perm)  # ('A', 'B'), ('A', 'C'), ('B', 'A'), ('B', 'C'), ('C', 'A'), ('C', 'B')

# combinations_with_replacement: 중복 허용 조합
for combo in itertools.combinations_with_replacement(['A', 'B'], 2):
    print(combo)  # ('A', 'A'), ('A', 'B'), ('B', 'B')

# product: 데카르트 곱
for prod in itertools.product(['A', 'B'], [1, 2]):
    print(prod)  # ('A', 1), ('A', 2), ('B', 1), ('B', 2)

# groupby: 그룹화
data = [('A', 1), ('A', 2), ('B', 3), ('B', 4), ('C', 5)]
for key, group in itertools.groupby(data, key=lambda x: x[0]):
    print(f"{key}: {list(group)}")
# A: [('A', 1), ('A', 2)]
# B: [('B', 3), ('B', 4)]
# C: [('C', 5)]

# takewhile, dropwhile: 조건부 필터링
numbers = [1, 3, 5, 8, 10, 12, 7, 9]
taken = list(itertools.takewhile(lambda x: x < 8, numbers))
print(taken)  # [1, 3, 5] (조건을 만족하는 동안만)

dropped = list(itertools.dropwhile(lambda x: x < 8, numbers))
print(dropped)  # [8, 10, 12, 7, 9] (조건을 만족하지 않는 첫 번째부터)
```

#### 7.2.3 datetime 모듈
```python
from datetime import datetime, date, time, timedelta, timezone
import calendar

# 현재 날짜와 시간
now = datetime.now()
today = date.today()
current_time = datetime.now().time()

print(f"현재 날짜시간: {now}")
print(f"오늘 날짜: {today}")
print(f"현재 시간: {current_time}")

# 특정 날짜/시간 생성
specific_date = date(2024, 12, 25)
specific_datetime = datetime(2024, 12, 25, 14, 30, 0)
specific_time = time(14, 30, 0)

print(f"크리스마스: {specific_date}")
print(f"특정 시간: {specific_datetime}")

# 날짜 계산
tomorrow = today + timedelta(days=1)
week_later = today + timedelta(weeks=1)
hour_later = now + timedelta(hours=1)

print(f"내일: {tomorrow}")
print(f"일주일 후: {week_later}")
print(f"한 시간 후: {hour_later}")

# 날짜 차이 계산
birthday = date(2000, 5, 15)
age_days = today - birthday
print(f"태어난 지 {age_days.days}일 지났습니다.")

# 문자열 변환
date_string = now.strftime("%Y-%m-%d %H:%M:%S")
print(f"포맷된 날짜: {date_string}")

korean_format = now.strftime("%Y년 %m월 %d일 %H시 %M분")
print(f"한국식 포맷: {korean_format}")

# 문자열에서 날짜 파싱
date_str = "2024-03-15 14:30:00"
parsed_date = datetime.strptime(date_str, "%Y-%m-%d %H:%M:%S")
print(f"파싱된 날짜: {parsed_date}")

# 요일 정보
weekday = today.weekday()  # 0=월요일, 6=일요일
weekday_name = calendar.day_name[weekday]
print(f"오늘은 {weekday_name}입니다.")

# 월 정보
month_name = calendar.month_name[today.month]
print(f"이번 달은 {month_name}입니다.")

# 윤년 확인
print(f"2024년은 윤년인가? {calendar.isleap(2024)}")

# 타임존 처리
utc_now = datetime.now(timezone.utc)
print(f"UTC 시간: {utc_now}")

# 월 달력 출력
print(calendar.month(2024, 3))
```

#### 7.2.4 re 모듈 (정규표현식)
```python
import re

# 기본 패턴 매칭
text = "전화번호: 010-1234-5678, 이메일: user@example.com"

# search: 첫 번째 매치 찾기
phone_pattern = r'\d{3}-\d{4}-\d{4}'
phone_match = re.search(phone_pattern, text)
if phone_match:
    print(f"전화번호: {phone_match.group()}")  # 010-1234-5678

# findall: 모든 매치 찾기
email_pattern = r'\w+@\w+\.\w+'
emails = re.findall(email_pattern, text)
print(f"이메일들: {emails}")  # ['user@example.com']

# 그룹 사용
phone_pattern_groups = r'(\d{3})-(\d{4})-(\d{4})'
match = re.search(phone_pattern_groups, text)
if match:
    print(f"전체: {match.group(0)}")    # 010-1234-5678
    print(f"첫 번째: {match.group(1)}") # 010
    print(f"두 번째: {match.group(2)}") # 1234
    print(f"세 번째: {match.group(3)}") # 5678

# 이름 있는 그룹
pattern_named = r'(?P<area>\d{3})-(?P<exchange>\d{4})-(?P<number>\d{4})'
match = re.search(pattern_named, text)
if match:
    print(f"지역번호: {match.group('area')}")

# 문자열 치환
text = "안녕하세요. 제 전화번호는 010-1234-5678입니다."
masked = re.sub(r'\d{3}-\d{4}-\d{4}', 'XXX-XXXX-XXXX', text)
print(masked)  # "안녕하세요. 제 전화번호는 XXX-XXXX-XXXX입니다."

# split: 패턴으로 문자열 분리
text = "apple,banana;orange:grape"
fruits = re.split(r'[,;:]', text)
print(fruits)  # ['apple', 'banana', 'orange', 'grape']

# 컴파일된 패턴 (성능 향상)
email_regex = re.compile(r'\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Z|a-z]{2,}\b')
text = "연락처: alice@example.com, bob@test.org"
emails = email_regex.findall(text)
print(emails)  # ['alice@example.com', 'bob@test.org']

# 유용한 패턴 예시
patterns = {
    'email': r'\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Z|a-z]{2,}\b',
    'phone': r'\d{2,3}-\d{3,4}-\d{4}',
    'url': r'https?://(?:[-\w.])+(?:[:\d]+)?(?:/(?:[\w/_.])*(?:\?(?:[\w&=%.])*)?(?:#(?:\w*))?)?',
    'ip': r'\b(?:[0-9]{1,3}\.){3}[0-9]{1,3}\b',
    'korean': r'[가-힣]+',
    'number': r'-?\d+(?:\.\d+)?'
}

test_text = """
웹사이트: https://www.example.com
이메일: test@domain.co.kr
전화: 02-1234-5678
IP: 192.168.1.1
이름: 홍길동
가격: -1234.56
"""

for name, pattern in patterns.items():
    matches = re.findall(pattern, test_text)
    print(f"{name}: {matches}")
```

#### 7.2.5 random 모듈
```python
import random

# 기본 랜덤 함수들
print(random.random())           # 0.0 ~ 1.0 사이 실수
print(random.randint(1, 10))     # 1 ~ 10 사이 정수
print(random.randrange(0, 10, 2)) # 0, 2, 4, 6, 8 중 하나
print(random.uniform(1.0, 10.0)) # 1.0 ~ 10.0 사이 실수

# 시퀀스에서 선택
fruits = ['apple', 'banana', 'orange', 'grape']
print(random.choice(fruits))      # 랜덤하게 하나 선택
print(random.choices(fruits, k=3)) # 중복 허용하여 3개 선택
print(random.sample(fruits, 2))   # 중복 없이 2개 선택

# 가중치가 있는 선택
weights = [10, 5, 1, 1]  # apple이 가장 높은 확률
print(random.choices(fruits, weights=weights, k=5))

# 리스트 섞기
numbers = list(range(10))
print(f"원본: {numbers}")
random.shuffle(numbers)
print(f"섞인 후: {numbers}")

# 시드 설정 (재현 가능한 랜덤)
random.seed(42)
print(random.randint(1, 100))  # 항상 같은 값

random.seed(42)  # 같은 시드
print(random.randint(1, 100))  # 위와 같은 값

# 정규분포 랜덤
print(random.gauss(100, 15))     # 평균 100, 표준편차 15인 정규분포
print(random.normalvariate(100, 15))  # 위와 동일

# 랜덤 문자열 생성
import string

def generate_password(length=8):
    characters = string.ascii_letters + string.digits + "!@#$%^&*"
    return ''.join(random.choices(characters, k=length))

print(f"랜덤 비밀번호: {generate_password(12)}")

# 랜덤 데이터 생성
def generate_sample_data(n=10):
    names = ['Alice', 'Bob', 'Charlie', 'David', 'Eve']
    departments = ['Engineering', 'Marketing', 'Sales', 'HR']
    
    data = []
    for _ in range(n):
        person = {
            'name': random.choice(names),
            'age': random.randint(22, 65),
            'department': random.choice(departments),
            'salary': random.randint(30000, 120000)
        }
        data.append(person)
    return data

sample_data = generate_sample_data(5)
for person in sample_data:
    print(person)
```

#### 7.2.6 pathlib 모듈 (현대적 경로 처리)
```python
from pathlib import Path
import shutil

# Path 객체 생성
current_dir = Path.cwd()  # 현재 디렉토리
home_dir = Path.home()    # 홈 디렉토리
file_path = Path('data') / 'files' / 'example.txt'

print(f"현재 디렉토리: {current_dir}")
print(f"홈 디렉토리: {home_dir}")
print(f"파일 경로: {file_path}")

# 경로 정보
print(f"부모 디렉토리: {file_path.parent}")
print(f"파일명: {file_path.name}")
print(f"확장자: {file_path.suffix}")
print(f"확장자 제외 이름: {file_path.stem}")
print(f"모든 확장자: {file_path.suffixes}")

# 절대 경로와 상대 경로
abs_path = file_path.absolute()
print(f"절대 경로: {abs_path}")

# 경로 존재 여부 확인
if file_path.exists():
    print("파일이 존재합니다.")
else:
    print("파일이 존재하지 않습니다.")

# 디렉토리와 파일 구분
path = Path('.')
if path.is_dir():
    print("디렉토리입니다.")
elif path.is_file():
    print("파일입니다.")

# 디렉토리 생성
new_dir = Path('test_directory')
new_dir.mkdir(exist_ok=True)  # 이미 있어도 에러 없음

nested_dir = Path('test') / 'nested' / 'directory'
nested_dir.mkdir(parents=True, exist_ok=True)  # 부모 디렉토리도 생성

# 파일 읽기/쓰기
text_file = Path('example.txt')
text_file.write_text("안녕하세요!\nPython pathlib 예시입니다.", encoding='utf-8')
content = text_file.read_text(encoding='utf-8')
print(f"파일 내용:\n{content}")

# 바이너리 파일
binary_file = Path('example.bin')
binary_file.write_bytes(b'\x00\x01\x02\x03')
binary_content = binary_file.read_bytes()
print(f"바이너리 내용: {binary_content}")

# 파일 목록 순회
for file in Path('.').iterdir():
    if file.is_file():
        print(f"파일: {file.name}")
    elif file.is_dir():
        print(f"디렉토리: {file.name}")

# 패턴 매칭으로 파일 찾기
python_files = list(Path('.').glob('*.py'))
print(f"Python 파일들: {python_files}")

# 재귀적 검색
all_text_files = list(Path('.').rglob('*.txt'))
print(f"모든 텍스트 파일들: {all_text_files}")

# 파일 정보
if text_file.exists():
    stat = text_file.stat()
    print(f"파일 크기: {stat.st_size} 바이트")
    print(f"수정 시간: {stat.st_mtime}")
    
    # 파일 권한 (Unix/Linux)
    print(f"권한: {oct(stat.st_mode)}")

# 파일 이동과 이름 변경
old_name = Path('example.txt')
new_name = Path('renamed_example.txt')
if old_name.exists():
    old_name.rename(new_name)

# 파일 복사 (shutil 필요)
if new_name.exists():
    shutil.copy(new_name, 'copied_example.txt')

# 임시 파일/디렉토리
import tempfile

with tempfile.TemporaryDirectory() as temp_dir:
    temp_path = Path(temp_dir)
    temp_file = temp_path / 'temp.txt'
    temp_file.write_text('임시 파일입니다.')
    print(f"임시 파일 위치: {temp_file}")
    print(f"임시 파일 내용: {temp_file.read_text()}")
# with 블록을 벗어나면 임시 디렉토리 자동 삭제

# 정리
for cleanup_file in ['renamed_example.txt', 'copied_example.txt', 'example.bin']:
    Path(cleanup_file).unlink(missing_ok=True)  # 파일 삭제
    
if new_dir.exists():
    shutil.rmtree(new_dir)  # 디렉토리 삭제
```

## 8. 예외처리

### 8.1 예외의 기본 개념

#### 8.1.1 try-except 기본 구조
```python
# 기본 예외 처리
try:
    number = int(input("숫자를 입력하세요: "))
    result = 10 / number
    print(f"결과: {result}")
except ValueError:
    print("올바른 숫자를 입력해주세요.")
except ZeroDivisionError:
    print("0으로 나눌 수 없습니다.")

# 여러 예외를 한 번에 처리
try:
    number = int(input("숫자를 입력하세요: "))
    result = 10 / number
    print(f"결과: {result}")
except (ValueError, ZeroDivisionError) as e:
    print(f"오류가 발생했습니다: {e}")

# 모든 예외 처리 (권장하지 않음)
try:
    # 위험한 코드
    risky_operation()
except Exception as e:
    print(f"예상치 못한 오류: {e}")

# 예외 정보 없이 처리
try:
    risky_operation()
except:
    print("오류가 발생했습니다.")  # 어떤 오류인지 알 수 없음
```

#### 8.1.2 else와 finally 절
```python
def safe_divide(a, b):
    try:
        result = a / b
    except ZeroDivisionError:
        print("0으로 나눌 수 없습니다.")
        return None
    except TypeError:
        print("숫자만 입력 가능합니다.")
        return None
    else:
        # 예외가 발생하지 않았을 때만 실행
        print("나눗셈이 성공적으로 완료되었습니다.")
        return result
    finally:
        # 예외 발생 여부와 관계없이 항상 실행
        print("나눗셈 연산을 시도했습니다.")

print(safe_divide(10, 2))   # 정상 실행
print(safe_divide(10, 0))   # ZeroDivisionError
print(safe_divide(10, "a")) # TypeError

# 파일 처리에서의 finally 활용
def read_file(filename):
    file = None
    try:
        file = open(filename, 'r', encoding='utf-8')
        content = file.read()
        return content
    except FileNotFoundError:
        print(f"파일 '{filename}'을 찾을 수 없습니다.")
        return None
    except PermissionError:
        print(f"파일 '{filename}'에 접근 권한이 없습니다.")
        return None
    finally:
        # 파일이 열려있다면 반드시 닫기
        if file and not file.closed:
            file.close()
            print("파일을 닫았습니다.")

# with문을 사용하면 더 간단 (권장)
def read_file_better(filename):
    try:
        with open(filename, 'r', encoding='utf-8') as file:
            return file.read()
    except FileNotFoundError:
        print(f"파일 '{filename}'을 찾을 수 없습니다.")
        return None
    except PermissionError:
        print(f"파일 '{filename}'에 접근 권한이 없습니다.")
        return None
    # with문이 자동으로 파일을 닫아줌
```

### 8.2 주요 내장 예외들

#### 8.2.1 일반적인 예외들
```python
# ValueError: 타입은 맞지만 값이 부적절할 때
try:
    number = int("abc")  # 문자열을 숫자로 변환 불가
except ValueError as e:
    print(f"ValueError: {e}")

try:
    import math
    result = math.sqrt(-1)  # 음수의 제곱근
except ValueError as e:
    print(f"ValueError: {e}")

# TypeError: 타입이 맞지 않을 때
try:
    result = "hello" + 5  # 문자열과 숫자 더하기 불가
except TypeError as e:
    print(f"TypeError: {e}")

try:
    numbers = [1, 2, 3]
    numbers[1.5]  # 인덱스는 정수여야 함
except TypeError as e:
    print(f"TypeError: {e}")

# IndexError: 인덱스가 범위를 벗어났을 때
try:
    numbers = [1, 2, 3]
    print(numbers[5])  # 인덱스 5는 존재하지 않음
except IndexError as e:
    print(f"IndexError: {e}")

# KeyError: 딕셔너리에 키가 없을 때
try:
    person = {"name": "Alice", "age": 25}
    print(person["height"])  # 'height' 키가 없음
except KeyError as e:
    print(f"KeyError: {e}")

# AttributeError: 객체에 속성이나 메서드가 없을 때
try:
    number = 42
    number.append(1)  # 정수에는 append 메서드가 없음
except AttributeError as e:
    print(f"AttributeError: {e}")

# FileNotFoundError: 파일이 존재하지 않을 때
try:
    with open("nonexistent_file.txt", "r") as file:
        content = file.read()
except FileNotFoundError as e:
    print(f"FileNotFoundError: {e}")

# PermissionError: 권한이 없을 때
try:
    with open("/root/restricted_file.txt", "w") as file:
        file.write("test")
except PermissionError as e:
    print(f"PermissionError: {e}")

# ImportError/ModuleNotFoundError: 모듈을 찾을 수 없을 때
try:
    import nonexistent_module
except ImportError as e:
    print(f"ImportError: {e}")
```

#### 8.2.2 예외 계층 구조
```python
# 예외 계층을 이용한 처리
def handle_exceptions():
    try:
        # 다양한 오류가 발생할 수 있는 코드
        user_input = input("숫자를 입력하세요: ")
        number = int(user_input)
        result = 10 / number
        items = [1, 2, 3]
        print(items[number])
    except ValueError:
        print("숫자 형식이 올바르지 않습니다.")
    except ZeroDivisionError:
        print("0으로 나눌 수 없습니다.")
    except IndexError:
        print("리스트 인덱스가 범위를 벗어났습니다.")
    except ArithmeticError:  # ZeroDivisionError의 상위 클래스
        print("산술 연산 오류가 발생했습니다.")
    except LookupError:      # IndexError, KeyError의 상위 클래스
        print("조회 오류가 발생했습니다.")
    except Exception as e:   # 모든 예외의 상위 클래스
        print(f"예상치 못한 오류: {e}")

# 예외 타입 확인
def check_exception_type():
    try:
        result = 10 / 0
    except Exception as e:
        print(f"예외 타입: {type(e).__name__}")
        print(f"예외 메시지: {str(e)}")
        print(f"예외 args: {e.args}")
        
        # 특정 예외인지 확인
        if isinstance(e, ZeroDivisionError):
            print("이것은 ZeroDivisionError입니다.")

check_exception_type()
```

### 8.3 사용자 정의 예외

#### 8.3.1 커스텀 예외 클래스
```python
# 기본 커스텀 예외
class CustomError(Exception):
    """사용자 정의 예외"""
    pass

class InvalidAgeError(Exception):
    """나이가 유효하지 않을 때 발생하는 예외"""
    def __init__(self, age, message="나이가 유효하지 않습니다"):
        self.age = age
        self.message = message
        super().__init__(self.message)
    
    def __str__(self):
        return f"{self.message}: {self.age}"

class BankAccountError(Exception):
    """은행 계좌 관련 예외의 기본 클래스"""
    pass

class InsufficientFundsError(BankAccountError):
    """잔액 부족 시 발생하는 예외"""
    def __init__(self, balance, amount):
        self.balance = balance
        self.amount = amount
        message = f"잔액 부족: 현재 잔액 {balance}원, 요청 금액 {amount}원"
        super().__init__(message)

class InvalidAccountError(BankAccountError):
    """잘못된 계좌번호일 때 발생하는 예외"""
    pass

# 커스텀 예외 사용 예시
class Person:
    def __init__(self, name, age):
        self.name = name
        if not self.is_valid_age(age):
            raise InvalidAgeError(age)
        self.age = age
    
    @staticmethod
    def is_valid_age(age):
        return isinstance(age, int) and 0 <= age <= 150

class BankAccount:
    def __init__(self, account_number, initial_balance=0):
        self.account_number = account_number
        self.balance = initial_balance
    
    def withdraw(self, amount):
        if amount > self.balance:
            raise InsufficientFundsError(self.balance, amount)
        self.balance -= amount
        return self.balance
    
    def deposit(self, amount):
        if amount <= 0:
            raise ValueError("입금 금액은 0보다 커야 합니다")
        self.balance += amount
        return self.balance

# 사용 예시
try:
    person = Person("Alice", -5)
except InvalidAgeError as e:
    print(f"Person 생성 실패: {e}")

try:
    account = BankAccount("123456", 1000)
    account.withdraw(1500)
except InsufficientFundsError as e:
    print(f"출금 실패: {e}")
except BankAccountError as e:
    print(f"계좌 오류: {e}")

try:
    account.deposit(-100)
except ValueError as e:
    print(f"입금 실패: {e}")
```

#### 8.3.2 예외 체이닝
```python
# 예외 체이닝: 원래 예외를 유지하면서 새 예외 발생
class DataProcessingError(Exception):
    """데이터 처리 중 발생하는 예외"""
    pass

def process_data(data):
    try:
        # 데이터 처리 중 오류 발생
        result = int(data) / 0
        return result
    except (ValueError, ZeroDivisionError) as e:
        # 원래 예외를 체이닝하여 새 예외 발생
        raise DataProcessingError("데이터 처리 중 오류가 발생했습니다") from e

def advanced_processing(data):
    try:
        return process_data(data)
    except DataProcessingError as e:
        print(f"고급 처리 실패: {e}")
        print(f"원인: {e.__cause__}")
        print(f"원인 타입: {type(e.__cause__).__name__}")

# 예외 체이닝 테스트
try:
    advanced_processing("invalid")
except Exception as e:
    print(f"\n전체 예외 체인:")
    current = e
    while current:
        print(f"- {type(current).__name__}: {current}")
        current = current.__cause__
```

### 8.4 예외 처리 모범 사례

#### 8.4.1 구체적인 예외 처리
```python
# 나쁜 예: 너무 광범위한 예외 처리
def bad_example():
    try:
        # 여러 가지 일을 함
        user_input = input("숫자 입력: ")
        number = int(user_input)
        result = 10 / number
        with open("data.txt", "r") as f:
            data = f.read()
        return result, data
    except Exception:  # 모든 예외를 잡음 - 나쁜 방법
        print("뭔가 잘못되었습니다")
        return None

# 좋은 예: 구체적인 예외 처리
def good_example():
    try:
        user_input = input("숫자 입력: ")
        number = int(user_input)
    except ValueError:
        print("유효한 숫자를 입력해주세요.")
        return None
    
    try:
        result = 10 / number
    except ZeroDivisionError:
        print("0으로 나눌 수 없습니다.")
        return None
    
    try:
        with open("data.txt", "r") as f:
            data = f.read()
    except FileNotFoundError:
        print("data.txt 파일을 찾을 수 없습니다.")
        return None
    except PermissionError:
        print("파일 읽기 권한이 없습니다.")
        return None
    
    return result, data

# 더 좋은 예: 함수 분리
def get_user_number():
    """사용자로부터 숫자 입력 받기"""
    while True:
        try:
            user_input = input("숫자 입력: ")
            return int(user_input)
        except ValueError:
            print("유효한 숫자를 입력해주세요.")
        except KeyboardInterrupt:
            print("\n프로그램을 종료합니다.")
            return None

def safe_divide(dividend, divisor):
    """안전한 나눗셈"""
    try:
        return dividend / divisor
    except ZeroDivisionError:
        raise ValueError("0으로 나눌 수 없습니다.")

def read_data_file(filename):
    """데이터 파일 읽기"""
    try:
        with open(filename, "r", encoding="utf-8") as f:
            return f.read()
    except FileNotFoundError:
        raise FileNotFoundError(f"'{filename}' 파일을 찾을 수 없습니다.")
    except PermissionError:
        raise PermissionError(f"'{filename}' 파일 읽기 권한이 없습니다.")
```

#### 8.4.2 예외 로깅과 디버깅
```python
import logging
import traceback

# 로깅 설정
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(levelname)s - %(message)s',
    handlers=[
        logging.FileHandler('app.log'),
        logging.StreamHandler()
    ]
)

logger = logging.getLogger(__name__)

def divide_with_logging(a, b):
    """로깅을 포함한 나눗셈"""
    try:
        logger.info(f"나눗셈 시도: {a} / {b}")
        result = a / b
        logger.info(f"나눗셈 성공: {result}")
        return result
    except ZeroDivisionError as e:
        logger.error(f"0으로 나누기 시도: {a} / {b}")
        logger.error(f"예외 상세: {e}")
        raise
    except Exception as e:
        logger.critical(f"예상치 못한 오류: {e}")
        logger.critical(f"스택 트레이스:\n{traceback.format_exc()}")
        raise

def process_user_data(user_data):
    """사용자 데이터 처리"""
    try:
        # 데이터 검증
        if not isinstance(user_data, dict):
            raise TypeError("사용자 데이터는 딕셔너리여야 합니다")
        
        required_fields = ['name', 'age', 'email']
        for field in required_fields:
            if field not in user_data:
                raise ValueError(f"필수 필드 '{field}'가 없습니다")
        
        # 데이터 처리
        age = int(user_data['age'])
        if age < 0 or age > 150:
            raise ValueError(f"유효하지 않은 나이: {age}")
        
        logger.info(f"사용자 데이터 처리 완료: {user_data['name']}")
        return True
        
    except (TypeError, ValueError) as e:
        logger.warning(f"데이터 검증 실패: {e}")
        logger.warning(f"입력 데이터: {user_data}")
        return False
    except Exception as e:
        logger.error(f"예상치 못한 오류: {e}")
        logger.error(f"트레이스백:\n{traceback.format_exc()}")
        return False

# 디버깅을 위한 예외 정보 출력
def debug_exception():
    try:
        numbers = [1, 2, 3]
        print(numbers[10])
    except Exception as e:
        print("=== 예외 디버깅 정보 ===")
        print(f"예외 타입: {type(e).__name__}")
        print(f"예외 메시지: {str(e)}")
        print(f"예외 args: {e.args}")
        print("\n=== 스택 트레이스 ===")
        traceback.print_exc()
        print("\n=== 포맷된 트레이스백 ===")
        print(traceback.format_exc())

# 사용 예시
try:
    result = divide_with_logging(10, 0)
except ZeroDivisionError:
    print("나눗셈 실패를 처리했습니다.")

# 잘못된 데이터로 테스트
invalid_data = {"name": "Alice", "age": "invalid"}
process_user_data(invalid_data)

debug_exception()
```

#### 8.4.3 컨텍스트 매니저와 예외 처리
```python
# 커스텀 컨텍스트 매니저
class DatabaseConnection:
    def __init__(self, connection_string):
        self.connection_string = connection_string
        self.connection = None
    
    def __enter__(self):
        print(f"데이터베이스 연결 중: {self.connection_string}")
        # 실제로는 데이터베이스 연결 코드
        self.connection = f"Connected to {self.connection_string}"
        return self.connection
    
    def __exit__(self, exc_type, exc_value, traceback):
        print("데이터베이스 연결 해제 중...")
        if exc_type is not None:
            print(f"예외가 발생했습니다: {exc_type.__name__}: {exc_value}")
            # 예외를 로깅하거나 정리 작업 수행
            return False  # 예외를 다시 발생시킴
        print("정상적으로 연결 해제됨")
        return True

# 사용 예시
try:
    with DatabaseConnection("postgresql://localhost:5432/mydb") as conn:
        print(f"연결 상태: {conn}")
        # 데이터베이스 작업
        raise ValueError("데이터베이스 쿼리 오류")
except ValueError as e:
    print(f"처리된 예외: {e}")

# 파일 처리를 위한 안전한 컨텍스트 매니저
class SafeFileManager:
    def __init__(self, filename, mode='r', encoding='utf-8'):
        self.filename = filename
        self.mode = mode
        self.encoding = encoding
        self.file = None
    
    def __enter__(self):
        try:
            self.file = open(self.filename, self.mode, encoding=self.encoding)
            return self.file
        except FileNotFoundError:
            print(f"파일 '{self.filename}'을 찾을 수 없어 새로 생성합니다.")
            self.file = open(self.filename, 'w', encoding=self.encoding)
            return self.file
        except PermissionError:
            print(f"파일 '{self.filename}'에 대한 권한이 없습니다.")
            raise
    
    def __exit__(self, exc_type, exc_value, traceback):
        if self.file and not self.file.closed:
            self.file.close()
            print(f"파일 '{self.filename}' 닫기 완료")
        
        if exc_type is not None:
            print(f"파일 작업 중 오류 발생: {exc_type.__name__}")
        return False

# 사용 예시
with SafeFileManager('test.txt', 'w') as f:
    f.write("테스트 내용입니다.")

# 여러 예외를 동시에 처리하는 함수
def robust_file_processor(filename):
    """강건한 파일 처리기"""
    try:
        with open(filename, 'r', encoding='utf-8') as file:
            lines = file.readlines()
            
        # 각 줄을 숫자로 변환 시도
        numbers = []
        for i, line in enumerate(lines, 1):
            try:
                number = float(line.strip())
                numbers.append(number)
            except ValueError:
                logger.warning(f"줄 {i}: '{line.strip()}'은 숫자가 아닙니다. 건너뜁니다.")
                continue
        
        if not numbers:
            raise ValueError("유효한 숫자가 하나도 없습니다.")
        
        # 통계 계산
        total = sum(numbers)
        average = total / len(numbers)
        
        return {
            'count': len(numbers),
            'total': total,
            'average': average,
            'min': min(numbers),
            'max': max(numbers)
        }
        
    except FileNotFoundError:
        logger.error(f"파일 '{filename}'을 찾을 수 없습니다.")
        return None
    except PermissionError:
        logger.error(f"파일 '{filename}' 읽기 권한이 없습니다.")
        return None
    except ValueError as e:
        logger.error(f"데이터 처리 오류: {e}")
        return None
    except Exception as e:
        logger.critical(f"예상치 못한 오류: {e}")
        logger.critical(traceback.format_exc())
        return None

# 테스트 데이터 파일 생성
with open('numbers.txt', 'w') as f:
    f.write("10.5\n20.3\ninvalid\n30.7\n40.2\n")

# 파일 처리 테스트
result = robust_file_processor('numbers.txt')
if result:
    print("파일 처리 결과:")
    for key, value in result.items():
        print(f"  {key}: {value}")
```

## 9. 테스트

### 9.1 단위 테스트 (unittest)

#### 9.1.1 기본 테스트 작성
```python
import unittest

# 테스트할 함수들
def add(a, b):
    """두 수를 더합니다."""
    return a + b

def divide(a, b):
    """나눗셈을 수행합니다."""
    if b == 0:
        raise ValueError("0으로 나눌 수 없습니다.")
    return a / b

def is_even(number):
    """숫자가 짝수인지 확인합니다."""
    return number % 2 == 0

class Calculator:
    """간단한 계산기 클래스"""
    def __init__(self):
        self.history = []
    
    def add(self, a, b):
        result = a + b
        self.history.append(f"{a} + {b} = {result}")
        return result
    
    def get_history(self):
        return self.history.copy()
    
    def clear_history(self):
        self.history.clear()

# 단위 테스트 클래스
class TestMathFunctions(unittest.TestCase):
    """수학 함수들에 대한 테스트"""
    
    def test_add_positive_numbers(self):
        """양수 덧셈 테스트"""
        self.assertEqual(add(2, 3), 5)
        self.assertEqual(add(10, 15), 25)
    
    def test_add_negative_numbers(self):
        """음수 덧셈 테스트"""
        self.assertEqual(add(-2, -3), -5)
        self.assertEqual(add(-10, 5), -5)
    
    def test_add_zero(self):
        """0과의 덧셈 테스트"""
        self.assertEqual(add(5, 0), 5)
        self.assertEqual(add(0, 0), 0)
    
    def test_divide_normal(self):
        """정상적인 나눗셈 테스트"""
        self.assertEqual(divide(10, 2), 5)
        self.assertAlmostEqual(divide(10, 3), 3.333333, places=5)
    
    def test_divide_by_zero(self):
        """0으로 나누기 예외 테스트"""
        with self.assertRaises(ValueError):
            divide(10, 0)
        
        with self.assertRaises(ValueError) as context:
            divide(5, 0)
        self.assertEqual(str(context.exception), "0으로 나눌 수 없습니다.")
    
    def test_is_even(self):
        """짝수 판별 테스트"""
        self.assertTrue(is_even(2))
        self.assertTrue(is_even(0))
        self.assertTrue(is_even(-4))
        self.assertFalse(is_even(1))
        self.assertFalse(is_even(-3))

class TestCalculator(unittest.TestCase):
    """계산기 클래스 테스트"""
    
    def setUp(self):
        """각 테스트 전에 실행되는 설정"""
        self.calc = Calculator()
    
    def tearDown(self):
        """각 테스트 후에 실행되는 정리"""
        # 여기서는 특별한 정리 작업이 없음
        pass
    
    def test_calculator_add(self):
        """계산기 덧셈 테스트"""
        result = self.calc.add(5, 3)
        self.assertEqual(result, 8)
    
    def test_history_tracking(self):
        """히스토리 추적 테스트"""
        self.calc.add(2, 3)
        self.calc.add(5, 7)
        
        history = self.calc.get_history()
        self.assertEqual(len(history), 2)
        self.assertIn("2 + 3 = 5", history)
        self.assertIn("5 + 7 = 12", history)
    
    def test_clear_history(self):
        """히스토리 클리어 테스트"""
        self.calc.add(1, 1)
        self.calc.clear_history()
        self.assertEqual(len(self.calc.get_history()), 0)

class TestDataTypes(unittest.TestCase):
    """다양한 데이터 타입 테스트"""
    
    def test_list_operations(self):
        """리스트 연산 테스트"""
        my_list = [1, 2, 3]
        my_list.append(4)
        
        self.assertIn(4, my_list)
        self.assertNotIn(5, my_list)
        self.assertEqual(len(my_list), 4)
    
    def test_string_operations(self):
        """문자열 연산 테스트"""
        text = "Hello World"
        
        self.assertGreater(len(text), 5)
        self.assertLess(len(text), 20)
        self.assertRegex(text, r"Hello.*")
        self.assertNotRegex(text, r"\d+")
    
    def test_dictionary_operations(self):
        """딕셔너리 연산 테스트"""
        person = {"name": "Alice", "age": 25}
        
        self.assertDictEqual(person, {"name": "Alice", "age": 25})
        self.assertEqual(person["name"], "Alice")
        
        # 키 존재 여부 테스트
        with self.assertRaises(KeyError):
            _ = person["height"]

# 클래스 레벨 설정
class TestWithClassSetup(unittest.TestCase):
    """클래스 레벨 설정/해제를 사용하는 테스트"""
    
    @classmethod
    def setUpClass(cls):
        """모든 테스트 전에 한 번만 실행"""
        print("클래스 설정: 테스트 시작")
        cls.shared_resource = "공유 리소스"
    
    @classmethod
    def tearDownClass(cls):
        """모든 테스트 후에 한 번만 실행"""
        print("클래스 해제: 테스트 완료")
    
    def test_shared_resource(self):
        """공유 리소스 테스트"""
        self.assertEqual(self.shared_resource, "공유 리소스")

# 테스트 실행
if __name__ == '__main__':
    # 모든 테스트 실행
    unittest.main(verbosity=2)
    
    # 특정 테스트만 실행하려면:
    # suite = unittest.TestLoader().loadTestsFromTestCase(TestMathFunctions)
    # unittest.TextTestRunner(verbosity=2).run(suite)
```

#### 9.1.2 고급 테스트 기법
```python
import unittest
from unittest.mock import Mock, patch, MagicMock
import tempfile
import os

# 외부 의존성이 있는 함수들
def get_weather_data(city):
    """외부 API에서 날씨 데이터를 가져오는 함수 (시뮬레이션)"""
    import requests  # 실제로는 requests 라이브러리 사용
    response = requests.get(f"http://api.weather.com/{city}")
    return response.json()

def save_to_file(data, filename):
    """파일에 데이터 저장"""
    with open(filename, 'w') as f:
        f.write(str(data))

def read_from_file(filename):
    """파일에서 데이터 읽기"""
    with open(filename, 'r') as f:
        return f.read()

class DataProcessor:
    """데이터 처리 클래스"""
    def __init__(self, api_client):
        self.api_client = api_client
    
    def process_user_data(self, user_id):
        raw_data = self.api_client.get_user(user_id)
        return {
            'id': raw_data['id'],
            'name': raw_data['name'].upper(),
            'email_domain': raw_data['email'].split('@')[1]
        }

class TestAdvancedTechniques(unittest.TestCase):
    """고급 테스트 기법들"""
    
    def test_with_temporary_file(self):
        """임시 파일을 사용한 테스트"""
        with tempfile.NamedTemporaryFile(mode='w', delete=False) as tf:
            tf.write("테스트 데이터")
            temp_filename = tf.name
        
        try:
            # 파일 읽기 테스트
            content = read_from_file(temp_filename)
            self.assertEqual(content, "테스트 데이터")
        finally:
            # 임시 파일 정리
            os.unlink(temp_filename)
    
    @patch('requests.get')
    def test_weather_api_mock(self, mock_get):
        """외부 API 모킹 테스트"""
        # Mock 응답 설정
        mock_response = Mock()
        mock_response.json.return_value = {
            'temperature': 25,
            'humidity': 60,
            'condition': 'sunny'
        }
        mock_get.return_value = mock_response
        
        # 함수 테스트
        result = get_weather_data('Seoul')
        
        # 검증
        self.assertEqual(result['temperature'], 25)
        mock_get.assert_called_once_with("http://api.weather.com/Seoul")
    
    def test_data_processor_with_mock(self):
        """Mock 객체를 사용한 의존성 테스트"""
        # Mock API 클라이언트 생성
        mock_api_client = Mock()
        mock_api_client.get_user.return_value = {
            'id': 123,
            'name': 'alice',
            'email': 'alice@example.com'
        }
        
        # 테스트 실행
        processor = DataProcessor(mock_api_client)
        result = processor.process_user_data(123)
        
        # 검증
        expected = {
            'id': 123,
            'name': 'ALICE',
            'email_domain': 'example.com'
        }
        self.assertEqual(result, expected)
        mock_api_client.get_user.assert_called_once_with(123)
    
    def test_exception_message(self):
        """예외 메시지 상세 테스트"""
        with self.assertRaisesRegex(ValueError, r"0으로 나눌 수 없습니다"):
            divide(10, 0)
    
    def test_multiple_assertions(self):
        """여러 조건을 한 번에 테스트"""
        with self.subTest("양수 테스트"):
            self.assertGreater(10, 0)
        
        with self.subTest("음수 테스트"):
            self.assertLess(-5, 0)
        
        with self.subTest("0 테스트"):
            self.assertEqual(0, 0)
    
    @unittest.skip("아직 구현되지 않은 기능")
    def test_future_feature(self):
        """향후 구현될 기능 테스트"""
        pass
    
    @unittest.skipIf(os.name == 'nt', "Windows에서는 실행하지 않음")
    def test_unix_specific(self):
        """Unix 전용 테스트"""
        self.assertTrue(True)
    
    def test_performance(self):
        """성능 테스트 예시"""
        import time
        
        start_time = time.time()
        
        # 테스트할 코드
        result = sum(range(10000))
        
        end_time = time.time()
        execution_time = end_time - start_time
        
        # 성능 검증 (1초 이내에 완료되어야 함)
        self.assertLess(execution_time, 1.0)
        self.assertEqual(result, 49995000)

# 테스트 스위트 구성
def create_test_suite():
    """사용자 정의 테스트 스위트"""
    suite = unittest.TestSuite()
    
    # 특정 테스트만 추가
    suite.addTest(TestMathFunctions('test_add_positive_numbers'))
    suite.addTest(TestCalculator('test_calculator_add'))
    suite.addTest(TestAdvancedTechniques('test_data_processor_with_mock'))
    
    return suite

if __name__ == '__main__':
    # 일반 테스트 실행
    unittest.main(verbosity=2, exit=False)
    
    # 커스텀 테스트 스위트 실행
    print("\n=== 커스텀 테스트 스위트 ===")
    runner = unittest.TextTestRunner(verbosity=2)
    runner.run(create_test_suite())
```

### 9.2 pytest를 사용한 테스트

#### 9.2.1 pytest 기본 사용법
```python
# pytest 설치: pip install pytest

# test_with_pytest.py
import pytest

# 기본 테스트 함수들 (test_로 시작해야 함)
def test_add():
    """기본 덧셈 테스트"""
    assert add(2, 3) == 5
    assert add(-1, 1) == 0

def test_divide():
    """나눗셈 테스트"""
    assert divide(10, 2) == 5
    assert divide(9, 3) == 3

def test_divide_by_zero():
    """0으로 나누기 예외 테스트"""
    with pytest.raises(ValueError):
        divide(10, 0)
    
    with pytest.raises(ValueError, match="0으로 나눌 수 없습니다"):
        divide(5, 0)

# 픽스처 사용
@pytest.fixture
def calculator():
    """계산기 픽스처"""
    return Calculator()

@pytest.fixture
def sample_data():
    """샘플 데이터 픽스처"""
    return [1, 2, 3, 4, 5]

def test_calculator_with_fixture(calculator):
    """픽스처를 사용한 계산기 테스트"""
    result = calculator.add(5, 3)
    assert result == 8
    assert len(calculator.get_history()) == 1

def test_data_processing(sample_data):
    """샘플 데이터를 사용한 테스트"""
    assert len(sample_data) == 5
    assert sum(sample_data) == 15
    assert max(sample_data) == 5

# 파라미터화된 테스트
@pytest.mark.parametrize("a,b,expected", [
    (2, 3, 5),
    (10, 15, 25),
    (-2, -3, -5),
    (0, 5, 5),
])
def test_add_parametrized(a, b, expected):
    """파라미터화된 덧셈 테스트"""
    assert add(a, b) == expected

@pytest.mark.parametrize("number,expected", [
    (2, True),
    (3, False),
    (0, True),
    (-4, True),
    (-3, False),
])
def test_is_even_parametrized(number, expected):
    """파라미터화된 짝수 판별 테스트"""
    assert is_even(number) == expected

# 마크를 사용한 테스트 분류
@pytest.mark.slow
def test_slow_operation():
    """느린 작업 테스트"""
    import time
    time.sleep(0.1)  # 시뮬레이션
    assert True

@pytest.mark.integration
def test_integration():
    """통합 테스트"""
    assert True

@pytest.mark.unit
def test_unit():
    """단위 테스트"""
    assert True

# 스킵과 조건부 실행
@pytest.mark.skip(reason="아직 구현되지 않음")
def test_not_implemented():
    """구현되지 않은 기능"""
    pass

@pytest.mark.skipif(os.name == 'nt', reason="Windows에서는 실행하지 않음")
def test_unix_only():
    """Unix 전용 테스트"""
    assert True

# 예상 실패
@pytest.mark.xfail(reason="알려진 버그")
def test_known_bug():
    """알려진 버그가 있는 테스트"""
    assert False

# 클래스 기반 테스트
class TestCalculatorClass:
    """계산기 클래스 테스트"""
    
    @pytest.fixture(autouse=True)
    def setup(self):
        """자동으로 실행되는 설정"""
        self.calc = Calculator()
    
    def test_add(self):
        assert self.calc.add(2, 3) == 5
    
    def test_history(self):
        self.calc.add(1, 1)
        assert len(self.calc.get_history()) == 1

# conftest.py 파일에 공통 픽스처 정의 (별도 파일)
# @pytest.fixture(scope="session")
# def database():
#     """데이터베이스 연결 픽스처 (세션 전체에서 한 번만 실행)"""
#     db = create_test_database()
#     yield db
#     db.close()

# pytest 실행 방법:
# pytest test_with_pytest.py                    # 모든 테스트 실행
# pytest test_with_pytest.py::test_add          # 특정 테스트 실행
# pytest -v                                     # 상세 출력
# pytest -k "add"                               # 이름에 'add'가 포함된 테스트만
# pytest -m "slow"                              # 'slow' 마크가 있는 테스트만
# pytest --tb=short                             # 짧은 트레이스백
# pytest --cov=mymodule                         # 커버리지 측정 (pytest-cov 설치 필요)
```

#### 9.2.2 pytest 고급 기능
```python
# conftest.py (프로젝트 루트에 위치)
import pytest
import tempfile
import shutil
from pathlib import Path

# 세션 스코프 픽스처 (한 번만 실행)
@pytest.fixture(scope="session")
def test_data_dir():
    """테스트 데이터 디렉토리 생성"""
    temp_dir = tempfile.mkdtemp()
    yield Path(temp_dir)
    shutil.rmtree(temp_dir)

# 모듈 스코프 픽스처 (모듈당 한 번 실행)
@pytest.fixture(scope="module")
def database_connection():
    """데이터베이스 연결 시뮬레이션"""
    class MockDB:
        def __init__(self):
            self.data = {}
        
        def insert(self, key, value):
            self.data[key] = value
        
        def get(self, key):
            return self.data.get(key)
        
        def close(self):
            self.data.clear()
    
    db = MockDB()
    yield db
    db.close()

# 함수 스코프 픽스처 (각 테스트마다 실행)
@pytest.fixture
def user_data():
    """사용자 데이터 픽스처"""
    return {
        "name": "Test User",
        "email": "test@example.com",
        "age": 30
    }

# 파라미터화된 픽스처
@pytest.fixture(params=["sqlite", "mysql", "postgresql"])
def db_type(request):
    """다양한 데이터베이스 타입"""
    return request.param

# 조건부 픽스처
@pytest.fixture
def temp_file(tmp_path):
    """임시 파일 생성"""
    file_path = tmp_path / "test_file.txt"
    file_path.write_text("테스트 내용")
    return file_path

# test_advanced_pytest.py
import pytest
from unittest.mock import Mock, patch
import json
import requests

# 픽스처 조합 사용
def test_database_operations(database_connection, user_data):
    """데이터베이스 연산 테스트"""
    db = database_connection
    
    # 데이터 삽입
    db.insert("user1", user_data)
    
    # 데이터 조회
    retrieved = db.get("user1")
    assert retrieved == user_data
    assert retrieved["name"] == "Test User"

# 픽스처를 사용한 파일 테스트
def test_file_operations(temp_file):
    """파일 연산 테스트"""
    content = temp_file.read_text()
    assert content == "테스트 내용"
    
    # 파일 수정
    temp_file.write_text("수정된 내용")
    new_content = temp_file.read_text()
    assert new_content == "수정된 내용"

# 모킹을 사용한 테스트
@patch('requests.get')
def test_api_call_with_mock(mock_get):
    """API 호출 모킹 테스트"""
    # Mock 응답 설정
    mock_response = Mock()
    mock_response.json.return_value = {"status": "success", "data": "test"}
    mock_response.status_code = 200
    mock_get.return_value = mock_response
    
    # 테스트할 함수
    def fetch_data(url):
        response = requests.get(url)
        return response.json()
    
    # 테스트 실행
    result = fetch_data("https://api.example.com/data")
    
    # 검증
    assert result["status"] == "success"
    mock_get.assert_called_once_with("https://api.example.com/data")

# 예외 테스트의 다양한 방법
def test_exception_details():
    """예외 상세 정보 테스트"""
    with pytest.raises(ValueError) as exc_info:
        raise ValueError("상세한 오류 메시지")
    
    assert "상세한 오류 메시지" in str(exc_info.value)
    assert exc_info.type == ValueError

# 여러 케이스를 한 번에 테스트
@pytest.mark.parametrize("input_data,expected", [
    ({"name": "Alice", "age": 25}, True),
    ({"name": "", "age": 25}, False),
    ({"name": "Bob", "age": -1}, False),
    ({"name": "Charlie"}, False),  # age 키 없음
])
def test_validate_user_data(input_data, expected):
    """사용자 데이터 검증 테스트"""
    def validate_user(data):
        if not data.get("name") or not isinstance(data.get("age"), int):
            return False
        return data["age"] > 0
    
    assert validate_user(input_data) == expected

# 커스텀 마크 정의
pytestmark = pytest.mark.api  # 파일 전체에 마크 적용

@pytest.mark.slow
@pytest.mark.integration
def test_complex_integration():
    """복잡한 통합 테스트"""
    # 시간이 오래 걸리는 통합 테스트
    import time
    time.sleep(0.1)
    assert True

# 테스트 데이터 생성기
@pytest.fixture
def user_factory():
    """사용자 데이터 팩토리"""
    def create_user(name="Default", age=25, email=None):
        email = email or f"{name.lower()}@example.com"
        return {
            "name": name,
            "age": age,
            "email": email
        }
    return create_user

def test_user_factory(user_factory):
    """사용자 팩토리 테스트"""
    user1 = user_factory("Alice", 30)
    user2 = user_factory("Bob")
    
    assert user1["name"] == "Alice"
    assert user1["age"] == 30
    assert user2["email"] == "bob@example.com"

# 테스트 클래스 with 픽스처
class TestUserService:
    """사용자 서비스 테스트 클래스"""
    
    @pytest.fixture(autouse=True)
    def setup_method(self, database_connection):
        """각 테스트 메서드 전에 자동 실행"""
        self.db = database_connection
        self.service = UserService(self.db)
    
    def test_create_user(self, user_data):
        """사용자 생성 테스트"""
        user_id = self.service.create_user(user_data)
        assert user_id is not None
        
        retrieved = self.service.get_user(user_id)
        assert retrieved["name"] == user_data["name"]
    
    def test_update_user(self, user_data):
        """사용자 업데이트 테스트"""
        user_id = self.service.create_user(user_data)
        
        update_data = {"name": "Updated Name"}
        self.service.update_user(user_id, update_data)
        
        updated = self.service.get_user(user_id)
        assert updated["name"] == "Updated Name"

# UserService 클래스 (테스트 대상)
class UserService:
    def __init__(self, db):
        self.db = db
        self._counter = 0
    
    def create_user(self, user_data):
        self._counter += 1
        user_id = f"user_{self._counter}"
        self.db.insert(user_id, user_data.copy())
        return user_id
    
    def get_user(self, user_id):
        return self.db.get(user_id)
    
    def update_user(self, user_id, update_data):
        user = self.db.get(user_id)
        if user:
            user.update(update_data)
            self.db.insert(user_id, user)

# 조건부 테스트 스킵
import sys

@pytest.mark.skipif(sys.version_info < (3, 8), reason="Python 3.8+ 필요")
def test_walrus_operator():
    """바다코끼리 연산자 테스트 (Python 3.8+)"""
    data = [1, 2, 3, 4, 5]
    if (n := len(data)) > 3:
        assert n == 5

# 실패 예상 테스트
@pytest.mark.xfail(reason="알려진 버그, 다음 릴리스에서 수정 예정")
def test_known_failure():
    """알려진 실패 테스트"""
    assert 1 == 2  # 의도적으로 실패

@pytest.mark.xfail(strict=True)  # strict=True면 패스하면 실패로 처리
def test_strict_xfail():
    """엄격한 실패 예상 테스트"""
    assert False

# 테스트 데이터 파일 사용
def test_json_data(tmp_path):
    """JSON 데이터 파일 테스트"""
    # 테스트 데이터 파일 생성
    test_data = {
        "users": [
            {"name": "Alice", "age": 25},
            {"name": "Bob", "age": 30}
        ]
    }
    
    json_file = tmp_path / "test_data.json"
    json_file.write_text(json.dumps(test_data))
    
    # 파일에서 데이터 읽기 테스트
    with open(json_file) as f:
        loaded_data = json.load(f)
    
    assert len(loaded_data["users"]) == 2
    assert loaded_data["users"][0]["name"] == "Alice"

# 성능 테스트
def test_performance_benchmark(benchmark):
    """성능 벤치마크 테스트 (pytest-benchmark 설치 필요)"""
    def sort_function():
        data = list(range(1000, 0, -1))
        return sorted(data)
    
    result = benchmark(sort_function)
    assert len(result) == 1000
    assert result[0] == 1

# 병렬 테스트를 위한 설정
# pytest -n auto (pytest-xdist 설치 필요)
# pytest -n 4   (4개 프로세스로 병렬 실행)

# 커버리지 테스트
# pytest --cov=mymodule --cov-report=html

# pytest.ini 설정 파일 예시 (프로젝트 루트에 생성)
"""
[tool:pytest]
minversion = 6.0
addopts = -ra -q --tb=short
testpaths = tests
python_files = test_*.py *_test.py
python_classes = Test*
python_functions = test_*
markers =
    slow: marks tests as slow
    integration: marks tests as integration tests
    unit: marks tests as unit tests
    api: marks tests as API tests
"""

# 플러그인 추천
"""
유용한 pytest 플러그인들:

1. pytest-cov: 코드 커버리지 측정
   pip install pytest-cov
   pytest --cov=mymodule

2. pytest-xdist: 병렬 테스트 실행
   pip install pytest-xdist
   pytest -n auto

3. pytest-mock: 더 쉬운 모킹
   pip install pytest-mock
   
4. pytest-benchmark: 성능 벤치마크
   pip install pytest-benchmark

5. pytest-html: HTML 리포트 생성
   pip install pytest-html
   pytest --html=report.html

6. pytest-watch: 파일 변경 시 자동 테스트
   pip install pytest-watch
   ptw

7. pytest-sugar: 더 예쁜 출력
   pip install pytest-sugar

8. pytest-asyncio: 비동기 테스트
   pip install pytest-asyncio
"""
```

### 9.3 테스트 모범 사례

#### 9.3.1 테스트 구조와 조직
```python
# 좋은 테스트 구조 예시

# tests/conftest.py - 공통 픽스처와 설정
import pytest
from myapp.database import create_test_db
from myapp.models import User
from myapp.services import UserService

@pytest.fixture(scope="session")
def db():
    """테스트 데이터베이스"""
    database = create_test_db()
    yield database
    database.close()

@pytest.fixture
def user_service(db):
    """사용자 서비스"""
    return UserService(db)

@pytest.fixture
def sample_user():
    """샘플 사용자 데이터"""
    return {
        "username": "testuser",
        "email": "test@example.com",
        "age": 25
    }

# tests/test_models.py - 모델 테스트
import pytest
from myapp.models import User, ValidationError

class TestUser:
    """사용자 모델 테스트"""
    
    def test_user_creation_success(self, sample_user):
        """사용자 생성 성공 테스트"""
        user = User(**sample_user)
        assert user.username == "testuser"
        assert user.email == "test@example.com"
        assert user.age == 25
    
    def test_user_creation_invalid_email(self):
        """잘못된 이메일로 사용자 생성 실패 테스트"""
        with pytest.raises(ValidationError, match="Invalid email"):
            User(username="test", email="invalid-email", age=25)
    
    @pytest.mark.parametrize("age,should_raise", [
        (-1, True),    # 음수 나이
        (0, False),    # 0세 (허용)
        (150, False),  # 150세 (허용)
        (151, True),   # 151세 (불허용)
        ("25", True),  # 문자열 (불허용)
    ])
    def test_user_age_validation(self, age, should_raise):
        """나이 검증 테스트"""
        if should_raise:
            with pytest.raises(ValidationError):
                User(username="test", email="test@example.com", age=age)
        else:
            user = User(username="test", email="test@example.com", age=age)
            assert user.age == age

# tests/test_services.py - 서비스 테스트
import pytest
from unittest.mock import Mock, patch
from myapp.services import UserService, EmailService
from myapp.exceptions import UserNotFoundError, DuplicateUserError

class TestUserService:
    """사용자 서비스 테스트"""
    
    def test_create_user_success(self, user_service, sample_user):
        """사용자 생성 성공 테스트"""
        user_id = user_service.create_user(sample_user)
        assert user_id is not None
        
        created_user = user_service.get_user(user_id)
        assert created_user.username == sample_user["username"]
    
    def test_create_duplicate_user(self, user_service, sample_user):
        """중복 사용자 생성 실패 테스트"""
        user_service.create_user(sample_user)
        
        with pytest.raises(DuplicateUserError):
            user_service.create_user(sample_user)
    
    def test_get_nonexistent_user(self, user_service):
        """존재하지 않는 사용자 조회 테스트"""
        with pytest.raises(UserNotFoundError):
            user_service.get_user("nonexistent_id")
    
    @patch('myapp.services.EmailService.send_welcome_email')
    def test_create_user_sends_welcome_email(self, mock_send_email, user_service, sample_user):
        """사용자 생성 시 환영 이메일 발송 테스트"""
        user_id = user_service.create_user(sample_user)
        
        mock_send_email.assert_called_once()
        call_args = mock_send_email.call_args[1]
        assert call_args['email'] == sample_user['email']

# tests/test_integration.py - 통합 테스트
import pytest
import requests
from myapp.app import create_app

@pytest.fixture
def client():
    """테스트 클라이언트"""
    app = create_app(testing=True)
    with app.test_client() as client:
        yield client

@pytest.mark.integration
class TestUserAPI:
    """사용자 API 통합 테스트"""
    
    def test_create_user_endpoint(self, client, sample_user):
        """사용자 생성 엔드포인트 테스트"""
        response = client.post('/api/users', json=sample_user)
        
        assert response.status_code == 201
        data = response.get_json()
        assert 'id' in data
        assert data['username'] == sample_user['username']
    
    def test_get_user_endpoint(self, client, sample_user):
        """사용자 조회 엔드포인트 테스트"""
        # 사용자 생성
        create_response = client.post('/api/users', json=sample_user)
        user_id = create_response.get_json()['id']
        
        # 사용자 조회
        get_response = client.get(f'/api/users/{user_id}')
        
        assert get_response.status_code == 200
        data = get_response.get_json()
        assert data['username'] == sample_user['username']
    
    def test_invalid_user_data(self, client):
        """잘못된 사용자 데이터 테스트"""
        invalid_data = {
            "username": "",  # 빈 사용자명
            "email": "invalid-email",  # 잘못된 이메일
            "age": -1  # 잘못된 나이
        }
        
        response = client.post('/api/users', json=invalid_data)
        assert response.status_code == 400
        
        errors = response.get_json()['errors']
        assert 'username' in errors
        assert 'email' in errors
        assert 'age' in errors
```

#### 9.3.2 테스트 데이터 관리
```python
# tests/factories.py - 테스트 데이터 팩토리
import factory
from faker import Faker
from myapp.models import User, Post, Comment

fake = Faker('ko_KR')  # 한국어 로케일

class UserFactory(factory.Factory):
    """사용자 팩토리"""
    class Meta:
        model = User
    
    username = factory.LazyAttribute(lambda obj: fake.user_name())
    email = factory.LazyAttribute(lambda obj: fake.email())
    first_name = factory.LazyAttribute(lambda obj: fake.first_name())
    last_name = factory.LazyAttribute(lambda obj: fake.last_name())
    age = factory.LazyAttribute(lambda obj: fake.random_int(min=18, max=80))
    is_active = True
    created_at = factory.LazyAttribute(lambda obj: fake.date_time_this_year())

class PostFactory(factory.Factory):
    """게시글 팩토리"""
    class Meta:
        model = Post
    
    title = factory.LazyAttribute(lambda obj: fake.sentence(nb_words=6))
    content = factory.LazyAttribute(lambda obj: fake.text(max_nb_chars=500))
    author = factory.SubFactory(UserFactory)
    created_at = factory.LazyAttribute(lambda obj: fake.date_time_this_year())
    is_published = True

class CommentFactory(factory.Factory):
    """댓글 팩토리"""
    class Meta:
        model = Comment
    
    content = factory.LazyAttribute(lambda obj: fake.text(max_nb_chars=200))
    author = factory.SubFactory(UserFactory)
    post = factory.SubFactory(PostFactory)
    created_at = factory.LazyAttribute(lambda obj: fake.date_time_this_year())

# 팩토리 사용 예시
def test_with_factories():
    """팩토리를 사용한 테스트"""
    # 단일 사용자 생성
    user = UserFactory()
    assert user.username is not None
    assert '@' in user.email
    
    # 여러 사용자 생성
    users = UserFactory.create_batch(5)
    assert len(users) == 5
    
    # 특정 속성으로 생성
    admin_user = UserFactory(username='admin', is_active=True)
    assert admin_user.username == 'admin'
    
    # 관련 객체와 함께 생성
    post_with_comments = PostFactory()
    comments = CommentFactory.create_batch(3, post=post_with_comments)
    assert len(comments) == 3
    assert all(comment.post == post_with_comments for comment in comments)

# tests/fixtures.py - 복잡한 픽스처들
import pytest
from tests.factories import UserFactory, PostFactory

@pytest.fixture
def users():
    """여러 사용자 픽스처"""
    return {
        'admin': UserFactory(username='admin', is_staff=True),
        'user1': UserFactory(username='user1'),
        'user2': UserFactory(username='user2'),
        'inactive_user': UserFactory(username='inactive', is_active=False)
    }

@pytest.fixture
def posts_with_comments(users):
    """댓글이 있는 게시글들"""
    posts = []
    for i in range(3):
        post = PostFactory(author=users['user1'])
        # 각 게시글에 랜덤한 수의 댓글 추가
        CommentFactory.create_batch(
            fake.random_int(min=1, max=5),
            post=post,
            author=users['user2']
        )
        posts.append(post)
    return posts

@pytest.fixture
def api_headers():
    """API 테스트용 헤더"""
    return {
        'Content-Type': 'application/json',
        'Accept': 'application/json'
    }

@pytest.fixture
def authenticated_user(client, users):
    """인증된 사용자"""
    user = users['user1']
    # 로그인 시뮬레이션
    login_data = {
        'username': user.username,
        'password': 'testpassword'
    }
    response = client.post('/auth/login', json=login_data)
    token = response.get_json()['token']
    
    return {
        'user': user,
        'token': token,
        'headers': {'Authorization': f'Bearer {token}'}
    }
```

#### 9.3.3 테스트 성능과 최적화
```python
# 테스트 성능 최적화 기법

# 1. 적절한 픽스처 스코프 사용
@pytest.fixture(scope="session")  # 전체 세션에서 한 번만
def expensive_resource():
    """비용이 많이 드는 리소스"""
    # 데이터베이스 연결, 외부 서비스 설정 등
    resource = create_expensive_resource()
    yield resource
    resource.cleanup()

@pytest.fixture(scope="module")   # 모듈당 한 번
def module_data():
    """모듈 레벨 데이터"""
    return load_test_data()

@pytest.fixture(scope="function")  # 각 테스트마다 (기본값)
def fresh_data():
    """매번 새로운 데이터"""
    return create_fresh_data()

# 2. 병렬 테스트 실행
"""
pytest-xdist 사용:
pip install pytest-xdist

# 자동으로 CPU 코어 수만큼 병렬 실행
pytest -n auto

# 특정 개수의 프로세스로 실행
pytest -n 4

# 특정 테스트만 병렬 실행
pytest -n 2 tests/test_slow.py
"""

# 3. 느린 테스트 분리
@pytest.mark.slow
def test_heavy_computation():
    """무거운 연산 테스트"""
    # 시간이 오래 걸리는 테스트
    pass

@pytest.mark.integration
def test_external_api():
    """외부 API 테스트"""
    # 외부 의존성이 있는 테스트
    pass

# 실행 시 제외:
# pytest -m "not slow"           # 느린 테스트 제외
# pytest -m "not integration"    # 통합 테스트 제외

# 4. 메모리 효율적인 테스트
def test_large_dataset():
    """큰 데이터셋 테스트 (메모리 효율적)"""
    # 생성기 사용으로 메모리 절약
    def generate_test_data():
        for i in range(10000):
            yield {"id": i, "value": f"item_{i}"}
    
    count = 0
    for item in generate_test_data():
        if item["id"] % 1000 == 0:
            count += 1
    
    assert count == 10

# 5. 테스트 캐싱
@pytest.fixture(scope="session")
def cached_api_data():
    """API 데이터 캐시"""
    cache_file = "test_cache.json"
    
    if os.path.exists(cache_file):
        with open(cache_file) as f:
            return json.load(f)
    
    # 실제 API 호출 (비용이 큰 작업)
    data = fetch_from_api()
    
    with open(cache_file, 'w') as f:
        json.dump(data, f)
    
    return data

# 6. 조건부 테스트 실행
@pytest.mark.skipif(
    not os.getenv("RUN_SLOW_TESTS"),
    reason="느린 테스트는 환경변수가 설정된 경우만 실행"
)
def test_very_slow_operation():
    """매우 느린 연산 테스트"""
    # RUN_SLOW_TESTS=1 pytest 로 실행
    pass

# 7. 데이터베이스 테스트 최적화
@pytest.fixture(scope="module")
def db_with_data():
    """데이터가 미리 로드된 데이터베이스"""
    db = create_test_db()
    
    # 대량의 테스트 데이터를 한 번에 로드
    bulk_insert_test_data(db)
    
    yield db
    db.close()

def test_query_performance(db_with_data):
    """쿼리 성능 테스트"""
    start_time = time.time()
    
    results = db_with_data.query("SELECT * FROM users WHERE age > 25")
    
    end_time = time.time()
    execution_time = end_time - start_time
    
    assert len(results) > 0
    assert execution_time < 0.1  # 100ms 이내
```

#### 9.3.4 테스트 문서화와 리포팅
```python
# 테스트 문서화 모범 사례

class TestUserRegistration:
    """
    사용자 등록 기능 테스트
    
    이 테스트 클래스는 사용자 등록 프로세스의 모든 측면을 검증합니다.
    - 유효한 데이터로 등록 성공
    - 잘못된 데이터로 등록 실패
    - 중복 사용자 등록 방지
    - 이메일 검증
    """
    
    def test_successful_registration_with_valid_data(self, client):
        """
        유효한 데이터로 사용자 등록 성공 테스트
        
        Given: 유효한 사용자 데이터가 주어졌을 때
        When: 등록 API를 호출하면
        Then: 사용자가 성공적으로 생성되
```