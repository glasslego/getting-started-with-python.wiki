## 🤔 비동기 프로그래밍이란?

**동기 방식 (일반적인 방식)**
```
작업1 실행 → 완료 대기 → 작업2 실행 → 완료 대기 → 작업3 실행
총 소요 시간: 3초 + 2초 + 1초 = 6초
```

**비동기 방식**
```
작업1, 작업2, 작업3을 동시에 실행
총 소요 시간: max(3초, 2초, 1초) = 3초
```

**언제 사용하나요?**
- 네트워크 요청 (API 호출, 웹 스크래핑)
- 파일 입출력
- 데이터베이스 쿼리
- 시간이 오래 걸리는 작업들을 동시에 처리할 때

## 1. 비동기 프로그래밍 기초

### 1.1 기본 구조

```python
import asyncio

# 비동기 함수 정의 (async def 사용)
async def my_async_function():
    # 비동기 작업 대기 (await 사용)
    await asyncio.sleep(1)
    return "완료!"

# 비동기 함수 실행
asyncio.run(my_async_function())
```

**핵심 키워드**
- `async def`: 비동기 함수 정의
- `await`: 비동기 작업 완료까지 대기
- `asyncio.run()`: 비동기 함수 실행

### 1.2 순차 실행 vs 동시 실행

```python
import asyncio
import time

async def say_hello(name: str, delay: float):
    await asyncio.sleep(delay)
    print(f"안녕하세요, {name}!")
    return f"Hello {name}"

async def sequential_example():
    """순차 실행 - 비효율적"""
    start_time = time.time()
    
    await say_hello("Alice", 2)
    await say_hello("Bob", 2) 
    await say_hello("Charlie", 2)
    
    print(f"순차 실행 시간: {time.time() - start_time:.1f}초")  # 약 6초

async def concurrent_example():
    """동시 실행 - 효율적"""
    start_time = time.time()
    
    # 여러 작업을 동시에 실행
    tasks = [
        say_hello("Alice", 2),
        say_hello("Bob", 2),
        say_hello("Charlie", 2)
    ]
    
    results = await asyncio.gather(*tasks)
    print(f"동시 실행 시간: {time.time() - start_time:.1f}초")  # 약 2초
    return results
```

## 2. 주요 asyncio 함수들

### 2.1 asyncio.gather() - 여러 작업 동시 실행

```python
async def main():
    # 여러 비동기 함수를 동시에 실행하고 모든 결과 기다리기
    results = await asyncio.gather(
        fetch_data("api1"),
        fetch_data("api2"),
        fetch_data("api3")
    )
    print(results)
```

### 2.2 asyncio.wait_for() - 타임아웃 설정

```python
async def slow_operation():
    await asyncio.sleep(5)  # 5초 걸리는 작업
    return "완료!"

async def timeout_example():
    try:
        # 3초 안에 완료되지 않으면 타임아웃
        result = await asyncio.wait_for(slow_operation(), timeout=3)
        print(result)
    except asyncio.TimeoutError:
        print("작업이 너무 오래 걸려서 취소했습니다!")
```

### 2.3 asyncio.as_completed() - 완료되는 순서대로 처리

```python
async def task_with_delay(name: str, delay: float):
    await asyncio.sleep(delay)
    return f"작업 {name} 완료!"

async def as_completed_example():
    tasks = [
        task_with_delay("A", 3),  # 3초 후 완료
        task_with_delay("B", 1),  # 1초 후 완료  
        task_with_delay("C", 2),  # 2초 후 완료
    ]
    
    # 완료되는 순서: B → C → A
    for completed_task in asyncio.as_completed(tasks):
        result = await completed_task
        print(result)
```

## 3. 고급 패턴

### 3.1 Producer-Consumer 패턴

**언제 사용하나요?** 
데이터를 생성하는 부분과 처리하는 부분을 분리하고 싶을 때

```python
async def producer(queue: asyncio.Queue, name: str):
    """데이터 생성자"""
    for i in range(5):
        item = f"데이터-{i}"
        await queue.put(item)  # 큐에 데이터 추가
        print(f"생산자 {name}: {item} 생성")
        await asyncio.sleep(0.5)
    
    await queue.put(None)  # 작업 종료 신호

async def consumer(queue: asyncio.Queue, name: str):
    """데이터 처리자"""
    while True:
        item = await queue.get()  # 큐에서 데이터 가져오기
        if item is None:  # 종료 신호 확인
            break
        
        print(f"소비자 {name}: {item} 처리 중...")
        await asyncio.sleep(1)  # 처리 시간 시뮬레이션
        queue.task_done()

async def producer_consumer_example():
    queue = asyncio.Queue(maxsize=3)  # 최대 3개까지 저장
    
    # 생산자와 소비자를 동시에 실행
    await asyncio.gather(
        producer(queue, "P1"),
        consumer(queue, "C1")
    )
```

### 3.2 비동기 컨텍스트 매니저

**언제 사용하나요?** 
리소스를 안전하게 관리하고 싶을 때 (DB 연결, 파일 등)

```python
class AsyncDatabase:
    def __init__(self, name: str):
        self.name = name
        self.connected = False
    
    async def __aenter__(self):
        """비동기 컨텍스트 진입 시"""
        print(f"{self.name} 데이터베이스 연결 중...")
        await asyncio.sleep(0.5)  # 연결 시간
        self.connected = True
        print(f"{self.name} 연결 완료!")
        return self
    
    async def __aexit__(self, exc_type, exc_val, exc_tb):
        """비동기 컨텍스트 종료 시"""
        print(f"{self.name} 연결 해제 중...")
        await asyncio.sleep(0.3)  # 해제 시간
        self.connected = False
        print(f"{self.name} 연결 해제 완료!")
    
    async def query(self, sql: str):
        if not self.connected:
            raise Exception("데이터베이스가 연결되지 않았습니다!")
        
        print(f"쿼리 실행: {sql}")
        await asyncio.sleep(1)  # 쿼리 실행 시간
        return f"쿼리 결과: {sql}"

async def database_example():
    # with 문과 비슷하지만 async with 사용
    async with AsyncDatabase("MySQL") as db:
        result = await db.query("SELECT * FROM users")
        print(result)
    # 여기서 자동으로 연결이 해제됩니다
```

### 3.3 비동기 이터레이터

**언때 사용하나요?** 
대량의 데이터를 하나씩 비동기적으로 처리하고 싶을 때

```python
class AsyncNumberGenerator:
    def __init__(self, start: int, end: int):
        self.current = start
        self.end = end
    
    def __aiter__(self):
        return self
    
    async def __anext__(self):
        if self.current >= self.end:
            raise StopAsyncIteration
        
        # 각 숫자 생성에 시간이 걸린다고 가정
        await asyncio.sleep(0.1)
        
        number = self.current
        self.current += 1
        return number

async def async_iterator_example():
    print("비동기 이터레이터 사용:")
    async for number in AsyncNumberGenerator(1, 6):
        print(f"생성된 숫자: {number}")

# 비동기 제너레이터 (더 간단한 방법)
async def async_fibonacci(n: int):
    """비동기 피보나치 수열 생성기"""
    a, b = 0, 1
    for _ in range(n):
        yield a
        await asyncio.sleep(0.1)  # 각 계산에 시간이 걸린다고 가정
        a, b = b, a + b

async def async_generator_example():
    print("비동기 제너레이터:")
    async for fib in async_fibonacci(8):
        print(f"피보나치: {fib}")
```

## 4. 실제 활용 예제

### 4.1 여러 API 동시 호출

```python
async def fetch_api_data(api_name: str, delay: float):
    """API 호출 시뮬레이션"""
    print(f"{api_name} API 호출 시작...")
    await asyncio.sleep(delay)  # 네트워크 지연
    
    return {
        "api": api_name,
        "data": f"{api_name}에서 받은 데이터",
        "status": "success"
    }

async def multiple_api_calls():
    """여러 API를 동시에 호출"""
    start_time = time.time()
    
    # 여러 API 동시 호출
    apis = [
        ("사용자정보API", 1.2),
        ("상품정보API", 0.8),
        ("주문정보API", 1.5),
        ("리뷰API", 1.0)
    ]
    
    tasks = [fetch_api_data(name, delay) for name, delay in apis]
    results = await asyncio.gather(*tasks)
    
    end_time = time.time()
    
    print("API 호출 결과:")
    for result in results:
        print(f"- {result['api']}: {result['status']}")
    
    print(f"총 소요 시간: {end_time - start_time:.1f}초")
    # 순차 호출: 1.2 + 0.8 + 1.5 + 1.0 = 4.5초
    # 동시 호출: max(1.2, 0.8, 1.5, 1.0) = 1.5초
```

### 4.2 웹 스크래핑 예제

```python
async def scrape_website(url: str, delay: float):
    """웹사이트 스크래핑 시뮬레이션"""
    print(f"{url} 스크래핑 시작...")
    await asyncio.sleep(delay)  # 스크래핑 시간
    
    # 실제로는 여기서 requests 대신 aiohttp를 사용합니다
    return {
        "url": url,
        "title": f"{url}의 제목",
        "content": f"{url}의 내용"
    }

async def bulk_scraping():
    """여러 웹사이트 동시 스크래핑"""
    websites = [
        ("https://example1.com", 2.0),
        ("https://example2.com", 1.5), 
        ("https://example3.com", 1.8),
        ("https://example4.com", 1.2)
    ]
    
    start_time = time.time()
    
    tasks = [scrape_website(url, delay) for url, delay in websites]
    results = await asyncio.gather(*tasks, return_exceptions=True)
    
    print(f"스크래핑 완료! 소요 시간: {time.time() - start_time:.1f}초")
    
    for result in results:
        if isinstance(result, Exception):
            print(f"에러 발생: {result}")
        else:
            print(f"성공: {result['url']}")
```

## 5. 자주 하는 실수와 해결법

### ❌ 실수 1: await 빠트리기
```python
# 잘못된 예
async def wrong_way():
    result = asyncio.sleep(1)  # await가 없음!
    print(result)  # <coroutine object sleep at 0x...>

# 올바른 예  
async def correct_way():
    result = await asyncio.sleep(1)
    print("1초 후 실행됩니다!")
```

### ❌ 실수 2: 동기 함수에서 비동기 함수 호출
```python
# 잘못된 예
def sync_function():
    result = await async_function()  # 에러! 동기 함수에서 await 사용 불가

# 올바른 예
def sync_function():
    result = asyncio.run(async_function())  # asyncio.run() 사용
```

### ❌ 실수 3: 블로킹 함수 사용
```python
# 잘못된 예 - 다른 비동기 작업을 막음
async def bad_example():
    time.sleep(2)  # 블로킹! 다른 작업이 멈춤

# 올바른 예
async def good_example():
    await asyncio.sleep(2)  # 논블로킹! 다른 작업 계속 진행
```

## 6. 성능 비교

```python
import asyncio
import time

async def simulate_io_task(task_id: int, duration: float):
    """IO 작업 시뮬레이션"""
    print(f"작업 {task_id} 시작")
    await asyncio.sleep(duration)
    print(f"작업 {task_id} 완료")
    return f"결과{task_id}"

async def performance_comparison():
    tasks_data = [(i, 1.0) for i in range(5)]  # 5개 작업, 각각 1초
    
    # 순차 실행
    print("=== 순차 실행 ===")
    start = time.time()
    sequential_results = []
    for task_id, duration in tasks_data:
        result = await simulate_io_task(task_id, duration)
        sequential_results.append(result)
    sequential_time = time.time() - start
    
    print(f"순차 실행 시간: {sequential_time:.1f}초\n")
    
    # 병렬 실행
    print("=== 병렬 실행 ===")
    start = time.time()
    tasks = [simulate_io_task(task_id, duration) for task_id, duration in tasks_data]
    parallel_results = await asyncio.gather(*tasks)
    parallel_time = time.time() - start
    
    print(f"병렬 실행 시간: {parallel_time:.1f}초")
    print(f"성능 향상: {sequential_time / parallel_time:.1f}배 빠름")

# 실행
asyncio.run(performance_comparison())
```

## 7. 실전 팁

### 💡 팁 1: 에러 처리
```python
async def safe_api_call(url: str):
    try:
        result = await fetch_data(url)
        return result
    except asyncio.TimeoutError:
        print(f"{url}: 타임아웃 발생")
        return None
    except Exception as e:
        print(f"{url}: 에러 발생 - {e}")
        return None

async def robust_multiple_calls():
    urls = ["api1", "api2", "api3"]
    tasks = [safe_api_call(url) for url in urls]
    results = await asyncio.gather(*tasks, return_exceptions=True)
    
    # 성공한 결과만 필터링
    successful_results = [r for r in results if r is not None]
    return successful_results
```

### 💡 팁 2: 동시 실행 수 제한 (Semaphore)
```python
async def limited_concurrent_requests():
    semaphore = asyncio.Semaphore(3)  # 최대 3개까지만 동시 실행
    
    async def limited_request(url: str):
        async with semaphore:  # 세마포어 획득
            return await fetch_data(url)
    
    urls = [f"api{i}" for i in range(10)]
    tasks = [limited_request(url) for url in urls]
    results = await asyncio.gather(*tasks)
    return results
```

## 8. 요약

| 개념 | 설명 | 예시 |
|------|------|------|
| `async def` | 비동기 함수 정의 | `async def my_func():` |
| `await` | 비동기 작업 대기 | `await asyncio.sleep(1)` |
| `asyncio.run()` | 비동기 함수 실행 | `asyncio.run(main())` |
| `asyncio.gather()` | 여러 작업 동시 실행 | `await asyncio.gather(*tasks)` |
| `asyncio.wait_for()` | 타임아웃 설정 | `await asyncio.wait_for(task, timeout=5)` |
| `async with` | 비동기 컨텍스트 매니저 | `async with AsyncResource():` |
| `async for` | 비동기 이터레이션 | `async for item in async_iter:` |

**비동기 프로그래밍의 핵심**
1. **IO 작업에 효과적**: 네트워크, 파일, DB 작업
2. **CPU 집약적 작업에는 부적합**: 수학 계산 등
3. **메모리 효율적**: 스레드보다 가벼움
4. **단일 스레드**: 동시성은 있지만 병렬성은 없음

비동기 프로그래밍을 마스터하면 네트워크 애플리케이션의 성능을 획기적으로 개선할 수 있습니다! 🚀