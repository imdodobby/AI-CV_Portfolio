# [Python 함수]

## 함수
- 자주 쓰는 코드를 하나로 묶어 이름을 붙인 것
- 한 번 만들어 두면 이름만 불러서 몇 번이든 쓸 수 있음 
- 입력값을 정해진 규칙에 따라 계산하여 결과를 만드는 관계
- 입력값이 달라져도 동일한 규칙으로 결과를 계산

## 함수 정의
>> def 함수이름(매개변수):<br>
(들여쓰기)실행할 코드<br>
(들여쓰기)return 결과

def: **함수를 만들 때** 사용하는 키워드, define(정의하다)의 줄임말<br>
함수 이름: 변수 이름과 같은 규칙, 보통 어떤 일 하는지 **동사**로 시작<br>
매개변수: 함수를 실행할 때 **외부에서 전달받은 값**을 담아두는 변수<br>
return: 함수가 계산하거나 **처리한 결과를 함수 바깥으로** 돌려줌

- 함수 정의만 하면 실행 x, 호출해야 실행됨
- 함수 호출하기 전에 꼭 정의되어 있어야 함
- 괄호 없으면 실행 x

## pass
함수 본문을 아직 정하지 못했을 때 비워두면 에러가 남. 이럴 때 pass를 쓰면 "일단 아무것도 하지 않음"으로 자리를 채울 수 있음.

>>def greet():<br>
(들여쓰기)pass # 나중에 구현할 예정<br>
(들여쓰기)greet() # 에러 없이 실행됨 (아무 일도 일어나지 않음)

## 매개변수(parameter) & 인수(argument)
- 매개변수: **함수를 만들 때** 괄호 안에 쓰는 변수 이름, 함수 외부에서 전달받은 값을 내부로 끌어오는 역할
- 인수: **함수를 부를 때** 넣는 실제 값, 호출 시 넣는 실제 값

### 매개변수에 기본값 지정
- 매개변수에 기본값을 지정하면 함수 호출 시 해당 인수를 생략해도 지정된 기본값이 자동으로 사용됨. 
- 기본값이 있는 매개변수는 뒤쪽에 와야 함.
>> def greet(message="안녕하세요", name): ❌ 

### 키워드 인수
매개변수 이름을 적어서 넣으면 순서를 헷갈릴 일이 없음

- calculate_bmi(weight=70, height=1.75) 
>> calculate_bmi(height=1.75, weight=70) # 이름을 쓰면 순서가 바뀌어도 OK<br>
>> calculate_bmi(weight=70, 1.75) ❌ SyntaxError - 키워드 인수는 위치 인수 뒤에 써야 함

### 여러 개 인수 받기 - 매개변수 앞에 * 붙이기
*args - 인수를 몇 개든 받아서 **튜플**로 모음

### 인수를 딕셔너리로 받기 - 매개변수 앞에 ** 붙이기
**kwargs - 이름=값 형태의 인수를 몇 개든 받아서 딕셔너리로 모음

>>def make_record(patient_id, **info): # 별표 두 개<br>
(들여쓰기)record = {"id": patient_id}<br>
(들여쓰기)for key, value in info.items():<br>
(들여들여쓰기)record[key] = value<br>
(들여쓰기)return record<br>
>>
>>r = make_record("P001", age=45, sex="M", allergy="penicillin")<br>
print(r) # {'id': 'P001', 'age': 45, 'sex': 'M', 'allergy': 'penicillin'}

## return - 함수 결과 돌려주기
함수에서 계산한 결과를 함수를 호출한 곳(함수 바깥)으로 돌려주는 명령어

- 돌려받은 값은 변수에 저장하거나 다른 연산에 사용할 수 있음
- 함수에 return이 없으면 None(값이 없음)을 돌려줌
- return을 만나면 함수 실행(함수의 나머지 코드)이 종료됨
- 여러 값을 한 번에 돌려주기: return값을 쉼표로 쓰면 튜플로 돌려줌. 받을 때 언팩킹

### print vs return 차이 **
- print: 값을 화면에 출력. 변수에 저장하거나 다른 계산에 사용할 수 없음
- return: 값을 함수 밖으로 돌려주어 변수에 저장하거나 다른 계산에 사용할 수 있음

>>def add_print(a, b):<br>
>>(들여쓰기)print(a + b) # 결과를 화면에 출력하기만 함
>>
>>def add_return(a, b):<br>
>>(들여쓰기)return a + b # 결과를 돌려줌
>>
>>result1 = add_print(1, 1) # 2<br>
>>result2 = add_return(2, 2) # 화면에는 아무것도 출력하지 않음
>>
>>print(result1) # None<br>
>>print(result2) # 4

## 타입 힌트
매개변수와 반환값이 어떤 타입인지 적어 두는 표시, 설명일뿐 강요 x

>> def 함수이름(매개변수: 타입, 매개변수: 타입) -> 반환타입:<br>
>>
>>def calculate_bmi(weight: float, height: float) -> float<br>
def greet_patient(name: str) -> str:

### 자주 쓰는 타입
- int, float, str, bool 
- list[int] - 정수가 들어 있는 리스트 [120, 125, 130]
- dict[str, float] - 키는 문자열, 값은 실수인 딕셔너리 {"정상": 0.08, "폐렴": 0.71}
- tuple[int, int] - 정수 2개짜리 튜플 (224, 224)
- None - 돌려주는 값이 없음, print만 하는 함수

## Docstring
함수 바로 아래에 """설명""" 을 쓰면 함수의 설명서가 됨. help(함수이름)으로 볼 수 있음.

## 변수의 범위 (LEGB 규칙) **
코드에서 변수 이름을 쓰면, 안쪽에서 바깥 순서대로 찾음<br>
>> Local(지역) >> Enclosing(감싸는 함수) >> Global(전역) >> Built-in(내장)

- 가장 먼저 찾은 것을 쓰고, 끝까지 못 찾으면 NameError
- 함수 안에서는 바깥 변수를 읽을 수 있지만, 바깥에서는 함수 안 변수를 볼 수 없음 >> 지역 변수는 밖에서 못 쓰고, 전역 변수는 안에서 읽을 수 있음
- 내장 함수 이름을 변수 이름으로 쓰지 x - 전역(G)이 내장(B)보다 먼저 찾아지기 때문에 내장 함수가 가려짐, 이미 덮어썼다면 del로 지우면 됨
- 내장 함수를 전역 변수로 바꾸려고 하면? 전역 max (100)를 먼저 찾음 → 내장 함수 호출 불가
- 함수 안에서 전역 변수를 바꾸려고 하면? 함수 안에서 "새 지역 변수"로 보기 때문에 UnboundLocalError

## 함수 조합
함수 안에서 다른 함수를 부를 수 있음

>> def bmi_report(name, weight, height): # 작은 함수 두 개를 조합<br>
value = bmi(weight, height)<br>
return f"{name}: BMI {value:.1f} ({classify_bmi(value)})"

## lambda 함수
**def 없이** 한 줄로 만드는 간단한 함수, 주로 다른 함수에 **"잠깐 쓸 함수"**를 넘겨줄 때 사용
>> lambda 매개변수: 돌려줄 값

- def 로 만든 함수
>>def square(x):<br>
return x ** 2

- lambda 로 만든 같은 함수
>> square = lambda x: x ** 2

### 매개변수 여러 개인 lambda 함수
- lambda에는 return 을 쓰지 x 
- 콜론 뒤의 값이 자동으로 돌려짐. 
- 한 줄로 쓸 수 있는 간단한 계산만 가능, 함수가 복잡하다면 def를 사용

>> add = lambda a, b: a + b <br>
print(add(3, 5)) # 8

### lambda 함수로 정렬 기준 정하기
**sorted(목록, key=함수)** - key 함수가 돌려주는 값을 기준으로 정렬

- 목록: 정렬할 리스트
- key: 함수가 돌려주는 값을 기준으로 정렬을 지정
- lambda p: p["age"] 에서 p: 리스트에서 꺼낸 환자 정보 하나를 전달받는 매개변수
- p["age"]: 해당 환자의 나이를 돌려주며, sorted()는 이 값을 정렬 기준으로 사용
- sorted()가 환자 정보를 하나씩 p에 전달하고, 나이를 기준으로 정렬

>> patients = [<br>
    {"name": "김철수", "age": 67}, <br> 
    {"name": "이영희", "age": 34}, <br>
    {"name": "박민수", "age": 52}, <br>
    ] <br>
>>
>>by_age = sorted(patients, key=lambda p: p["age"]) # 나이순 (어린 순)<br>
print(by_age) <br>

>> [{'name': '이영희', 'age': 34}, {'name': '박민수', 'age': 52}, {'name': '김철수', 'age': 67}]

### lambda 함수로 최댓값, 최솟값 기준 정하기
max(목록, key=함수) , min(목록, key=함수) - 기준에 따라 가장 큰/작은 것
- 분류 AI는 각 진단의 확률을 내놓고 가장 높은 확률의 진단을 최종 예측으로 고름, 이것을 argmax라고 함

>>prediction = max(probs, key=lambda k: probs[k])

## map() & filter() - 결과 보려면 list()로 감싸기
- map(함수, 목록) - 모든 값에 함수를 적용
>> numbers = [1, 2, 3, 4, 5, 6]<br>
result = list(map(lambda n: n * 2, numbers))<br>
print(result) # [2, 4, 6, 8, 10, 12]

- filter(함수, 목록) - 함수 조건에 맞는 값만 골라내기
>> numbers = [1, 2, 3, 4, 5, 6]<br>
result = list(filter(lambda n: n % 2 == 0, numbers))<br>
print(result) # [2, 4, 6]

## 데코레이터 - 포장지
원래 함수는 그대로 두고, 앞뒤에 기능을 덧붙여 주는 함수

>>run = greet # 괄호 없음 → 함수 자체를 변수에 담기 (실행 X)<br>
run() # 괄호 있음 → 실행

>>안녕하세요!

- 먼저 꾸밀 함수를 만들고, 함수를 변수에 담아 보기
- 함수 자체를 다른 함수에 넘겨줄 수 있음