# [Python 자료형 II: 리스트·튜플·딕셔너리·집합]

## 객체 - 실제 데이터
우리가 사용하는 데이터 하나 하나 / ex. 숫자, 문자열
- 객체 안의 내용을 바꿀 수 있는지 - 불변, 가변 객체

### 불변 객체 - 값이 바뀌면 새 객체가 만들어짐
내부 내용 수정 불가능
- int, float, str, bool, tuple

### 가변 객체 - 같은 객체 안의 내용이 바뀜
내부 내용 수정 가능
- list, dict, set

## 리스트 (List) - 가변 객체
- [ , ] 대괄호로 감싸고 쉼표로 구분
- 어떤 자료형이든, 섞어서 담을 수 있음

### 리스트 매서드 - [2, 5, 8, 9, 3]
- append(x) 맨 뒤에 추가 / [2, 5, 8, 9, 3, x]
- insert(i, x) i번 위치에 끼워 넣기 / (0, x) → [x, 2, 5, 8, 9, 3]
- remove(x) 값 x를 찾아 삭제 (첫 번째 x 삭제) / (9) → [2, 5, 8, 3]
- pop() 맨 뒤 값을 꺼내면서 삭제 / [2, 5, 8, 9]
- pop(i) i번 값을 꺼내면서 삭제 / (2) → [2, 5, 9, 3]
- sort() 작은 값부터 정렬 / [2, 3, 5, 8, 9]
- sort(reverse=True) 큰 값부터 정렬 / [9, 8, 5, 3, 2]
- reverse() 순서 뒤집기 / [3, 9, 8, 5, 2]
- index(x) 값 x의 위치 (첫 번째로 해당) / (9) → 3
- count(x) 값 x의 개수 / (2) → 1

## 내장 함수
- len(a) 개수 
- sum(a) 합계 
- max(a) 가장 큰 값 
- min(a) 가장 작은 값 
- sorted(a) 정렬된 새 리스트 (원본 유지) 

## sort() vs sorted()
a = [3, 1, 2, 1] <br>
a1 = a.sort() <br>
print(a) <br>
print(a1) <br>
a가 가변 객체(리스트)이기 때문에 정렬하고 나서 끝, none 값을 할당
<hr>
b = [3, 1, 2, 1] <br>
b1 = sorted(b) <br>
print(b) <br>
print(b1) <br>
sorted()는 복사본을 만들어서 정렬

## 중첩 리스트 - [행][열] / [가로][세로]
리스트 안에 리스트를 넣을 수 있음, 2차원, 표

## 튜플 (Tuple) - 불변 객체
- (5,) 소괄호로 감싸고 쉼표로 구분, 값 하나일 때도 쉼표 필요
- 이미 만들어진 튜플 내부 값을 변경할 수 없음 / image_shape[0] = 256 (x)
- 전체 재할당은 가능, 특정 값만 변경하는 건 안 됨
- print에서는 튜플끼리 +로 합치는 것도 가능, 원본은 바뀌지 않음
- 변경하면 안 되는 데이터의 구조나 크기 정보 저장에 잘 쓰임

### 튜플 매서드
- index(x) 값 x의 위치 (첫 번째 일치 항목) a.index(1) 1
- count(x) 값 x의 개수 a.count(1) 2
- 내장 함수도 사용 가능

### 튜플 언패킹 **
튜플의 값을 여러 변수에 한 번에 나눠 담는 것, 개수 맞아야 함 <br>
person = ("철수", 20) <br>
name, age = person

## 딕셔너리 (Dict) - 가변 객체
- 값마다 이름표(Key)를 붙여서 저장, 인덱스 대신 key로 value를 찾음
- { } 중괄호 안에 키: 값, 쉼표로 구분
- 키는 중복 x, 주로 문자열이나 숫자
- 추가, 수정, 삭제 가능
- 키가 반드시 있어야 하는 경우 [ ], 없을 수도 있는 경우 get()
- 딕셔너리 안에 리스트, 딕셔너리 넣을 수 있음
<hr>
patient = { <br>
    "name": "김철수", <br>
    "age": 45, <br>
} <br>
print(patient["name"]) <br>
print(patient.get("weight")) # 키가 없을 때 None 반환 <br>
print(patient.get("weight", 0)) # 키 없을 때 원하는 값(0) 반환 <br>

### 딕셔너리 매서드
- keys() 키 목록 / dict_keys(['name', 'age'])
- values() 값 목록 / dict_values(['김철수', 45])
- items() (키, 값) 쌍 목록 / dict_items([('name', '김철수'), ('age', 45)])
- get(키, 기본값) 키의 값 꺼내기 (없으면 기본값, 생략 시 None) / patient.get("weight", 0) → 0
- update(딕셔너리) 여러 항목을 한 번에 추가·수정 / patient.update({"age": 46}) → {'name': '김철수', 'age': 46}

## 집합 (Set) - 가변 객체
- 중복을 허용하지 않고 순서가 없는 자료형
- { } 중괄호로 만듦
- 빈 집합은 {}(빈 딕셔너리)이 아니라 set()으로 만듦
- 순서가 없어서 인덱싱 못함

### 중복 삭제 예시
diagnoses = ["폐렴", "고혈압", "폐렴", "위염", "당뇨", "폐렴"] <br>
unique = set(diagnoses) # 중복 제거됨

### 교집합 - 둘 다 있는 것
a & b / a.intersection(b) 

### 합집합 - 하나라도 있는 것
a | b / a.union(b)

### 차집합 - a에만 있는 것
a - b / a.difference(b)

### 집합 매서드
- add 추가 / medicines.add("게보린") 
- update 여러개 추가 / medicines.update(["후시딘", "마데카솔"])
- remove 삭제 / medicines.remove("마데카솔") # 없으면 KeyError