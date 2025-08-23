## 1. collections 모듈

`collections` 모듈은 파이썬의 기본 자료형을 확장한 특별한 컨테이너 자료형들을 제공합니다.

### 1.1 Counter - 개수 세기의 달인

**무엇인가요?** 
요소들의 개수를 자동으로 세어주는 딕셔너리입니다.

**언제 사용하나요?**
- 문자열에서 각 문자가 몇 번 나왔는지 알고 싶을 때
- 리스트에서 각 값의 빈도를 확인하고 싶을 때

```python
from collections import Counter

# 문자 개수 세기
text = "hello world"
char_count = Counter(text)
print(char_count)  # Counter({'l': 3, 'o': 2, 'h': 1, 'e': 1, ' ': 1, 'w': 1, 'r': 1, 'd': 1})

# 숫자 개수 세기
numbers = [1, 2, 3, 1, 2, 1, 1, 4, 5, 2]
num_count = Counter(numbers)
print(num_count.most_common(2))  # [(1, 4), (2, 3)] - 가장 많이 나온 2개
```

### 1.2 defaultdict - 기본값이 있는 딕셔너리

**무엇인가요?** 
존재하지 않는 키에 접근할 때 미리 정해진 기본값을 자동으로 생성해주는 딕셔너리입니다.

**언제 사용하나요?**
- 딕셔너리에 리스트나 숫자를 값으로 저장할 때 KeyError 걱정 없이 사용하고 싶을 때
- 데이터를 그룹별로 분류할 때

```python
from collections import defaultdict

# 기본값이 빈 리스트인 딕셔너리
dd = defaultdict(list)
dd['fruits'].append('apple')  # KeyError 없이 바로 추가 가능
dd['fruits'].append('banana')
print(dict(dd))  # {'fruits': ['apple', 'banana']}

# 학생별 과목 그룹화
students = [('Alice', 'Math'), ('Bob', 'Science'), ('Alice', 'English'), ('Bob', 'Math')]
grouped = defaultdict(list)
for name, subject in students:
    grouped[name].append(subject)
print(dict(grouped))  # {'Alice': ['Math', 'English'], 'Bob': ['Science', 'Math']}
```

### 1.3 deque - 양방향 큐

**무엇인가요?** 
양쪽 끝에서 빠르게 요소를 추가하거나 제거할 수 있는 자료구조입니다.

**언제 사용하나요?**
- 큐(Queue)나 스택(Stack)을 구현할 때
- 슬라이딩 윈도우 알고리즘을 구현할 때

```python
from collections import deque

dq = deque([1, 2, 3])
dq.appendleft(0)  # 왼쪽 끝에 추가: [0, 1, 2, 3]
dq.append(4)      # 오른쪽 끝에 추가: [0, 1, 2, 3, 4]

left_item = dq.popleft()   # 왼쪽에서 제거: 0
right_item = dq.pop()      # 오른쪽에서 제거: 4
print(dq)  # deque([1, 2, 3])
```

### 1.4 namedtuple - 이름있는 튜플

**무엇인가요?** 
각 위치에 이름을 부여한 튜플입니다. 구조체와 비슷합니다.

**언제 사용하나요?**
- 간단한 클래스 대신 사용할 때
- 코드의 가독성을 높이고 싶을 때

```python
from collections import namedtuple

# 점 좌표 정의
Point = namedtuple('Point', ['x', 'y'])
p1 = Point(3, 4)
print(f"점: ({p1.x}, {p1.y})")  # 점: (3, 4)

# 사람 정보 정의
Person = namedtuple('Person', ['name', 'age', 'city'])
alice = Person('Alice', 25, 'Seoul')
print(f"이름: {alice.name}, 나이: {alice.age}")  # 이름: Alice, 나이: 25
```

### 1.5 OrderedDict - 순서가 보장되는 딕셔너리

**무엇인가요?** 
삽입 순서를 기억하는 딕셔너리입니다. (Python 3.7+에서는 일반 dict도 순서를 보장합니다)

**언제 사용하나요?**
- 순서가 중요한 딕셔너리 연산을 할 때
- LRU 캐시 같은 특별한 기능이 필요할 때

```python
from collections import OrderedDict

od = OrderedDict()
od['first'] = 1
od['second'] = 2
od['third'] = 3
print(od)  # OrderedDict([('first', 1), ('second', 2), ('third', 3)])
```

### 1.6 ChainMap - 여러 딕셔너리 연결

**무엇인가요?** 
여러 딕셔너리를 하나의 뷰로 연결해주는 자료구조입니다.

**언때 사용하나요?**
- 설정 파일의 기본값과 사용자 설정을 합칠 때
- 여러 딕셔너리를 순서대로 검색하고 싶을 때

```python
from collections import ChainMap

dict1 = {'a': 1, 'b': 2}
dict2 = {'c': 3, 'd': 4}
dict3 = {'e': 5, 'a': 10}  # 'a'는 중복

chain = ChainMap(dict1, dict2, dict3)
print(chain['a'])  # 1 (첫 번째 딕셔너리의 값이 우선)
```

## 2. heapq 모듈 - 힙 자료구조

**무엇인가요?** 
항상 가장 작은 값이 첫 번째에 오도록 정렬된 이진트리 구조입니다.

**언제 사용하나요?**
- 우선순위 큐를 구현할 때
- 가장 작은/큰 값들을 효율적으로 찾아야 할 때

```python
import heapq

# 최소 힙 사용
heap = []
numbers = [5, 3, 8, 1, 9, 2, 7]

# 힙에 값 추가
for num in numbers:
    heapq.heappush(heap, num)
print(heap)  # [1, 3, 2, 5, 9, 8, 7] - 항상 가장 작은 값이 맨 앞

# 가장 작은 값들 추출
smallest = []
for _ in range(3):
    smallest.append(heapq.heappop(heap))
print(smallest)  # [1, 2, 3]

# 최대 힙 구현 (음수 사용하는 트릭)
max_heap = []
for num in numbers:
    heapq.heappush(max_heap, -num)  # 음수로 변환

largest = []
for _ in range(3):
    largest.append(-heapq.heappop(max_heap))  # 다시 양수로 변환
print(largest)  # [9, 8, 7]
```

## 3. 실전 활용 예제

### 3.1 LRU 캐시 구현

**LRU(Least Recently Used)** 는 가장 오래 사용되지 않은 데이터를 제거하는 캐시 알고리즘입니다.

- LRU 캐시는 "가장 오랫동안 사용되지 않은" 데이터를 가장 먼저 내보내는 메모리 관리 규칙(알고리즘)
  - 데이터 사용 (GET): 캐시에 있는 데이터를 사용하면, 그 데이터는 "가장 최근에 사용된 것"으로 표시
  - 새 데이터 추가 (PUT):
    * 공간이 있을 때: 새 데이터를 "가장 최근에 사용된" 위치에 저장
    * 공간이 없을 때: 가장 오랫동안 한 번도 쓰이지 않은 데이터를 찾아 삭제하고, 그 자리에 새 데이터를 저장


```python
from collections import OrderedDict
from typing import Optional

class LRUCache:
    def __init__(self, capacity: int):
        self.capacity = capacity
        self.cache = OrderedDict()
    
    def get(self, key: str) -> Optional[int]:
        if key in self.cache:
            # 최근 사용한 항목을 맨 끝으로 이동
            self.cache.move_to_end(key)
            return self.cache[key]
        return None
    
    def put(self, key: str, value: int) -> None:
        if key in self.cache:
            self.cache.move_to_end(key)
        self.cache[key] = value
        
        if len(self.cache) > self.capacity:
            # 가장 오래된 항목 제거
            self.cache.popitem(last=False)

# 사용 예제
cache = LRUCache(3)
cache.put('a', 1)
cache.put('b', 2)
cache.put('c', 3)
cache.put('d', 4)  # 'a'가 제거됨
```

### 3.2 그래프의 BFS 구현

```python
from collections import defaultdict, deque
from typing import List

class Graph:
    def __init__(self):
        self.graph = defaultdict(list)
    
    def add_edge(self, u: str, v: str):
        self.graph[u].append(v)
        self.graph[v].append(u)  # 무방향 그래프
    
    def bfs(self, start: str) -> List[str]:
        visited = set()
        queue = deque([start])
        result = []
        
        while queue:
            vertex = queue.popleft()
            if vertex not in visited:
                visited.add(vertex)
                result.append(vertex)
                
                for neighbor in self.graph[vertex]:
                    if neighbor not in visited:
                        queue.append(neighbor)
        
        return result

# 사용 예제
g = Graph()
edges = [('A', 'B'), ('A', 'C'), ('B', 'D'), ('C', 'D'), ('D', 'E')]
for u, v in edges:
    g.add_edge(u, v)

print(g.bfs('A'))  # ['A', 'B', 'C', 'D', 'E']
```

## 정리

| 자료구조 | 특징 | 주요 용도 |
|---------|------|---------|
| `Counter` | 요소 개수 자동 계산 | 빈도 분석, 통계 |
| `defaultdict` | 기본값 자동 생성 | 그룹화, 분류 |
| `deque` | 양방향 빠른 추가/제거 | 큐, 스택, 슬라이딩 윈도우 |
| `namedtuple` | 이름있는 튜플 | 간단한 데이터 구조 |
| `OrderedDict` | 순서 보장 딕셔너리 | LRU 캐시, 순서 중요한 작업 |
| `ChainMap` | 여러 딕셔너리 연결 | 설정 관리, 스코프 체인 |
| `heapq` | 힙 자료구조 | 우선순위 큐, 최솟값/최댓값 찾기 |
