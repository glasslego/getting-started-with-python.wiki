## 🤔 왜 이터레이터와 제너레이터가 필요할까?

**문제 상황:**
```python
# 100만 개의 숫자를 모두 메모리에 저장 - 메모리 낭비!
big_list = [x**2 for x in range(1000000)]  # 메모리를 많이 사용
print(big_list[0])  # 첫 번째 값만 필요한데...
```

**해결책:**
```python
# 필요할 때만 하나씩 생성 - 메모리 효율적!
big_generator = (x**2 for x in range(1000000))  # 메모리를 조금만 사용
print(next(big_generator))  # 필요할 때만 계산
```

## 1. 이터레이터 (Iterator) 이해하기

### 1.1 이터레이터란?

**이터레이터**는 데이터를 하나씩 순서대로 꺼낼 수 있는 객체입니다. 마치 책을 한 페이지씩 넘기는 것과 같습니다.

**이터러블(Iterable)**과 **이터레이터(Iterator)**의 차이:
- **이터러블**: `for` 문에서 사용할 수 있는 객체 (리스트, 문자열, 딕셔너리 등)
- **이터레이터**: 실제로 값을 하나씩 반환하는 객체

```python
# 이터러블 객체들
numbers = [1, 2, 3, 4, 5]  # 리스트는 이터러블
text = "Python"            # 문자열도 이터러블

# 이터레이터 생성
numbers_iter = iter(numbers)  # 이터러블에서 이터레이터 생성

# 이터레이터 사용
print(next(numbers_iter))  # 1
print(next(numbers_iter))  # 2
print(next(numbers_iter))  # 3

# for문은 내부적으로 이터레이터를 사용
for num in numbers:  # 자동으로 iter()와 next() 사용
    print(num)
```

### 1.2 이터레이터 프로토콜

이터레이터가 되려면 두 가지 메서드가 필요합니다:
- `__iter__()`: 자기 자신을 반환
- `__next__()`: 다음 값을 반환, 더 이상 값이 없으면 `StopIteration` 예외 발생

### 1.3 커스텀 이터레이터 만들기

**간단한 숫자 범위 이터레이터:**
```python
class NumberRange:
    def __init__(self, start, end, step=1):
        self.start = start
        self.end = end 
        self.step = step
        self.current = start
    
    def __iter__(self):
        return self
    
    def __next__(self):
        if self.current >= self.end:
            raise StopIteration  # 더 이상 값이 없음을 알림
        
        value = self.current
        self.current += self.step
        return value

# 사용 예제
for num in NumberRange(1, 10, 2):
    print(num)  # 1, 3, 5, 7, 9
```

**피보나치 수열 이터레이터:**
```python
class Fibonacci:
    def __init__(self, max_count):
        self.max_count = max_count
        self.count = 0
        self.a, self.b = 0, 1
    
    def __iter__(self):
        return self
    
    def __next__(self):
        if self.count >= self.max_count:
            raise StopIteration
            
        if self.count == 0:
            self.count += 1
            return self.a
        elif self.count == 1:
            self.count += 1
            return self.b
        else:
            self.a, self.b = self.b, self.a + self.b
            self.count += 1
            return self.b

# 사용
fib = Fibonacci(8)
for num in fib:
    print(num)  # 0, 1, 1, 2, 3, 5, 8, 13
```

## 2. 제너레이터 (Generator) 이해하기

### 2.1 제너레이터란?

**제너레이터**는 이터레이터를 쉽게 만드는 방법입니다. `yield` 키워드를 사용해서 값을 하나씩 "생성"합니다.

**이터레이터 vs 제너레이터:**
- **이터레이터**: 클래스로 구현, 복잡함
- **제너레이터**: 함수로 구현, 간단함

### 2.2 제너레이터 함수

```python
def simple_generator():
    print("제너레이터 시작!")
    yield 1           # 첫 번째 값 반환하고 일시정지
    print("첫 번째 yield 이후")
    yield 2           # 두 번째 값 반환하고 일시정지  
    print("두 번째 yield 이후")
    yield 3           # 세 번째 값 반환하고 일시정지
    print("제너레이터 종료!")

# 사용
gen = simple_generator()
print(next(gen))  # "제너레이터 시작!" -> 1
print(next(gen))  # "첫 번째 yield 이후" -> 2
print(next(gen))  # "두 번째 yield 이후" -> 3
print(next(gen))  # "제너레이터 종료!" -> StopIteration 예외
```

**무한 제너레이터:**
```python
def infinite_counter(start=0):
    current = start
    while True:  # 무한 루프!
        yield current
        current += 1

# 사용 (무한하므로 조심해서 사용)
counter = infinite_counter(10)
for _ in range(5):  # 5개만 가져오기
    print(next(counter))  # 10, 11, 12, 13, 14
```

**피보나치 제너레이터 (더 간단!):**
```python
def fibonacci_generator(max_count):
    a, b = 0, 1
    count = 0
    while count < max_count:
        yield a
        a, b = b, a + b
        count += 1

# 사용
fib_gen = fibonacci_generator(8)
fib_list = list(fib_gen)  # 제너레이터를 리스트로 변환
print(fib_list)  # [0, 1, 1, 2, 3, 5, 8, 13]
```

### 2.3 제너레이터 표현식

리스트 컴프리헨션과 비슷하지만 `[]` 대신 `()`를 사용합니다.

```python
# 리스트 컴프리헨션 - 모든 값을 메모리에 저장
squares_list = [x**2 for x in range(10)]
print(squares_list)  # [0, 1, 4, 9, 16, 25, 36, 49, 64, 81]

# 제너레이터 표현식 - 필요할 때만 계산
squares_gen = (x**2 for x in range(10))
print(squares_gen)   # <generator object>
print(list(squares_gen))  # [0, 1, 4, 9, 16, 25, 36, 49, 64, 81]

# 조건부 제너레이터
even_squares = (x**2 for x in range(10) if x % 2 == 0)
print(list(even_squares))  # [0, 4, 16, 36, 64]
```

### 2.4 메모리 효율성 비교

```python
import sys

# 큰 데이터셋 가정
n = 1000000

# 리스트 - 모든 값을 메모리에 저장
big_list = [x**2 for x in range(n)]
print(f"리스트 메모리 사용량: {sys.getsizeof(big_list):,} bytes")

# 제너레이터 - 계산 방법만 저장
big_gen = (x**2 for x in range(n))
print(f"제너레이터 메모리 사용량: {sys.getsizeof(big_gen):,} bytes")

# 결과: 제너레이터가 훨씬 메모리 효율적!
```

## 3. 제너레이터 고급 기능

### 3.1 `send()` 메서드

제너레이터에 값을 보낼 수 있습니다.

```python
def accumulator():
    total = 0
    while True:
        # 외부에서 값을 받아서 누적
        value = yield total
        if value is not None:
            total += value

# 사용
acc = accumulator()
print(next(acc))        # 0 (제너레이터 시작)
print(acc.send(5))      # 5 (5를 더함)
print(acc.send(10))     # 15 (10을 더함)
print(acc.send(3))      # 18 (3을 더함)
```

### 3.2 `yield from`

다른 제너레이터의 값을 그대로 전달할 때 사용합니다.

```python
def numbers_1_to_3():
    yield 1
    yield 2
    yield 3

def numbers_4_to_5():
    yield 4
    yield 5

def all_numbers():
    yield from numbers_1_to_3()  # 1, 2, 3을 순서대로 yield
    yield from numbers_4_to_5()  # 4, 5를 순서대로 yield

print(list(all_numbers()))  # [1, 2, 3, 4, 5]
```

### 3.3 제너레이터 체인

여러 제너레이터를 연결해서 데이터 파이프라인을 만들 수 있습니다.

```python
def numbers(n):
    """0부터 n-1까지 숫자 생성"""
    for i in range(n):
        yield i

def squares(numbers):
    """숫자들을 제곱"""
    for num in numbers:
        yield num ** 2

def evens_only(numbers):
    """짝수만 필터링"""
    for num in numbers:
        if num % 2 == 0:
            yield num

# 체인 구성: 숫자 생성 → 제곱 → 짝수 필터링
pipeline = evens_only(squares(numbers(10)))
print(list(pipeline))  # [0, 4, 16, 36, 64]
```

## 4. itertools 모듈 - 이터레이터의 강력한 도구

Python의 `itertools` 모듈은 이터레이터와 관련된 유용한 함수들을 제공합니다.

### 4.1 무한 이터레이터

```python
import itertools

# count() - 무한 카운터
counter = itertools.count(start=10, step=2)
for _ in range(5):
    print(next(counter))  # 10, 12, 14, 16, 18

# cycle() - 순환 반복
colors = ['red', 'green', 'blue']
color_cycle = itertools.cycle(colors)
for _ in range(7):
    print(next(color_cycle))  # red, green, blue, red, green, blue, red

# repeat() - 값 반복
repeated = itertools.repeat('Hello', 3)
print(list(repeated))  # ['Hello', 'Hello', 'Hello']
```

### 4.2 조합 이터레이터

```python
items = ['A', 'B', 'C', 'D']

# 조합 (순서 상관없음)
combinations = list(itertools.combinations(items, 2))
print(f"2개 조합: {combinations}")
# [('A', 'B'), ('A', 'C'), ('A', 'D'), ('B', 'C'), ('B', 'D'), ('C', 'D')]

# 순열 (순서 중요)
permutations = list(itertools.permutations(items[:3], 2))
print(f"2개 순열: {permutations}")
# [('A', 'B'), ('A', 'C'), ('B', 'A'), ('B', 'C'), ('C', 'A'), ('C', 'B')]

# 중복 조합
combinations_rep = list(itertools.combinations_with_replacement(['A', 'B'], 2))
print(f"중복 조합: {combinations_rep}")
# [('A', 'A'), ('A', 'B'), ('B', 'B')]
```

### 4.3 필터링 이터레이터

```python
numbers = range(1, 11)  # 1~10

# takewhile - 조건이 참인 동안 가져오기
take_while_5 = list(itertools.takewhile(lambda x: x < 5, numbers))
print(f"5 미만까지: {take_while_5}")  # [1, 2, 3, 4]

# dropwhile - 조건이 참인 동안 건너뛰기
drop_while_5 = list(itertools.dropwhile(lambda x: x < 5, numbers))
print(f"5 이상부터: {drop_while_5}")  # [5, 6, 7, 8, 9, 10]

# filterfalse - filter의 반대 (조건이 거짓인 것들)
odd_numbers = list(itertools.filterfalse(lambda x: x % 2 == 0, numbers))
print(f"홀수들: {odd_numbers}")  # [1, 3, 5, 7, 9]
```

## 5. 실제 활용 예제

### 5.1 대용량 파일 처리

메모리에 모든 내용을 올리지 않고 한 줄씩 처리:

```python
def read_large_file(filename):
    """대용량 파일을 한 줄씩 읽는 제너레이터"""
    with open(filename, 'r', encoding='utf-8') as file:
        for line in file:
            yield line.strip()

def process_log_lines(lines):
    """로그 라인을 처리하는 제너레이터"""
    for line in lines:
        if 'ERROR' in line:  # 에러 라인만 처리
            yield line.upper()

# 사용 (파일이 아무리 커도 메모리 효율적)
# file_lines = read_large_file('huge_log.txt')
# error_lines = process_log_lines(file_lines)
# 
# for error in error_lines:
#     print(error)
```

### 5.2 배치 처리

대량의 데이터를 작은 묶음으로 나누어 처리:

```python
def batch_processor(data, batch_size):
    """데이터를 배치 단위로 나누는 제너레이터"""
    iterator = iter(data)
    while True:
        batch = list(itertools.islice(iterator, batch_size))
        if not batch:
            break
        yield batch

# 사용
large_dataset = range(1, 23)  # 22개 데이터

for batch_num, batch in enumerate(batch_processor(large_dataset, 5), 1):
    print(f"배치 {batch_num}: {batch}")
# 배치 1: [1, 2, 3, 4, 5]
# 배치 2: [6, 7, 8, 9, 10]
# 배치 3: [11, 12, 13, 14, 15]
# 배치 4: [16, 17, 18, 19, 20]
# 배치 5: [21, 22]
```

### 5.3 슬라이딩 윈도우

시계열 데이터 분석에 유용한 패턴:

```python
def sliding_window(data, window_size):
    """슬라이딩 윈도우 제너레이터"""
    iterator = iter(data)
    window = list(itertools.islice(iterator, window_size))
    
    if len(window) == window_size:
        yield window
    
    for item in iterator:
        window = window[1:] + [item]  # 첫 번째 제거, 마지막에 새 항목 추가
        yield window

# 사용
data = [1, 2, 3, 4, 5, 6, 7, 8]
for window in sliding_window(data, 3):
    print(f"윈도우: {window}")
# 윈도우: [1, 2, 3]
# 윈도우: [2, 3, 4]
# 윈도우: [3, 4, 5]
# 윈도우: [4, 5, 6]
# 윈도우: [5, 6, 7]
# 윈도우: [6, 7, 8]
```

### 5.4 실시간 데이터 처리 시뮬레이션

```python
import time
import random

def sensor_data_generator():
    """센서 데이터를 실시간으로 생성하는 제너레이터"""
    while True:
        temperature = random.uniform(20, 30)
        humidity = random.uniform(40, 70)
        yield {
            'timestamp': time.time(),
            'temperature': round(temperature, 1),
            'humidity': round(humidity, 1)
        }
        time.sleep(0.1)  # 0.1초마다 데이터 생성

def temperature_filter(sensor_stream):
    """온도가 25도 이상인 데이터만 필터링"""
    for data in sensor_stream:
        if data['temperature'] >= 25.0:
            yield data

# 사용 (실제로는 무한 루프이므로 주의)
# sensors = sensor_data_generator()
# hot_data = temperature_filter(sensors)
# 
# for i, data in enumerate(hot_data):
#     if i >= 10:  # 10개만 출력
#         break
#     print(f"고온 감지: {data}")
```

## 6. 성능과 메모리 비교

### 6.1 메모리 사용량 비교

```python
import sys

def memory_comparison():
    n = 100000
    
    # 리스트 컴프리헨션
    list_comp = [x**2 for x in range(n)]
    list_size = sys.getsizeof(list_comp)
    
    # 제너레이터 표현식  
    gen_exp = (x**2 for x in range(n))
    gen_size = sys.getsizeof(gen_exp)
    
    print(f"리스트 메모리: {list_size:,} bytes")
    print(f"제너레이터 메모리: {gen_size:,} bytes")
    print(f"메모리 절약: {list_size / gen_size:.1f}배")

memory_comparison()
# 리스트 메모리: 856,720 bytes
# 제너레이터 메모리: 104 bytes  
# 메모리 절약: 8237.7배
```

### 6.2 처리 시간 비교

```python
import time

def performance_comparison():
    n = 1000000
    
    # 리스트 컴프리헨션 - 모든 값을 미리 계산
    start_time = time.time()
    list_comp = [x**2 for x in range(n)]
    first_item = list_comp[0]
    list_time = time.time() - start_time
    
    # 제너레이터 표현식 - 필요한 값만 계산
    start_time = time.time()
    gen_exp = (x**2 for x in range(n))
    first_item = next(gen_exp)
    gen_time = time.time() - start_time
    
    print(f"리스트 첫 번째 값 가져오기: {list_time:.4f}초")
    print(f"제너레이터 첫 번째 값 가져오기: {gen_time:.4f}초")
    print(f"속도 향상: {list_time / gen_time:.1f}배")

performance_comparison()
```

## 7. 언제 사용해야 할까?

### 📊 **이터레이터/제너레이터를 사용해야 하는 경우:**

✅ **대용량 데이터 처리**
- 큰 파일을 읽을 때
- 데이터베이스에서 많은 레코드를 처리할 때
- 메모리가 부족한 환경에서 작업할 때

✅ **실시간/스트리밍 데이터**
- 센서 데이터 처리
- 로그 분석
- 네트워크 스트림 처리

✅ **계산 비용이 큰 작업**
- 복잡한 수학 계산
- 머신러닝 데이터 전처리
- 이미지/비디오 처리

### ❌ **이터레이터/제너레이터를 피해야 하는 경우:**

❌ **작은 데이터셋**
- 몇 개 안되는 데이터라면 리스트가 더 간단

❌ **랜덤 액세스가 필요한 경우**
- 인덱스로 특정 위치에 접근해야 할 때
- 데이터를 여러 번 반복해서 사용할 때

❌ **모든 데이터가 한 번에 필요한 경우**
- 정렬, 그룹핑 등의 작업

## 8. 요약 및 정리

| 개념 | 설명 | 언제 사용? | 예시 |
|------|------|-----------|------|
| **이터레이터** | `__iter__()`와 `__next__()` 구현한 객체 | 복잡한 반복 로직이 필요할 때 | 커스텀 데이터 구조 |
| **제너레이터 함수** | `yield`를 사용하는 함수 | 간단한 값 생성이 필요할 때 | 수열, 데이터 변환 |
| **제너레이터 표현식** | `(x for x in data)` 형태 | 간단한 필터링/변환 | 리스트 컴프리헨션 대체 |
| **itertools** | 이터레이터 관련 유틸리티 | 복잡한 이터레이션 패턴 | 조합, 순열, 체인 |

### 🎯 **핵심 포인트:**

1. **메모리 효율성**: 필요할 때만 계산하므로 메모리를 절약
2. **지연 평가**: 값이 실제로 필요할 때까지 계산을 미룸
3. **스트리밍**: 무한한 데이터나 실시간 데이터 처리 가능
4. **컴포지션**: 여러 제너레이터를 연결하여 데이터 파이프라인 구성