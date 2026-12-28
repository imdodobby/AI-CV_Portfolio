# [Python 자료형 III: 불리언(비교·논리 연산자) / Python 제어문: if문]

## 불리언 (Boolean)
True / False
- 첫글자만 대문자 - python은 true, TRUE 알아듣지 못함
- int로 형변환하면 True는 1, False는 0

### Truthy / Falsy
값을 bool() 함수로 변환해 T/F값 확인
- Truthy - 조건문에서 True로 평가되는 값
- Falsy - 조건문에서 False로 평가되는 값
- 0 , 0.0, "" (빈 문자열), [] , () , {} , set() (빈 자료형), None >> False Falsy
- 그 밖의 모든 값 ( 1 ,"abc", [0] 등) >> True Truthy
- 💡 빈 자료형이 아닌 "[ ]" 형태의 문자열은 True, 0이 아닌 숫자는 음수여도 True

## 비교 연산자 - 결과값은 항상 불리언
- == 같다 / 38.2 == 38.2 >> True
- != 다르다 / "A+" != "O+" >> True
- \> 크다 / 38.2 > 38.0 >> True
- < 작다 / 90 < 60 >> False
- \>= 크거나 같다 / 140 >= 140 >> True
- <= 작거나 같다 / 95 <= 94 >> False

## 논리 연산자
- A and B - A와 B가 둘 다 참일 때
- A or B - A와 B 중 하나라도 참일 때
- not A - A가 거짓일 때
- 💡 비교 연산자가 논리 연산자( and , or >> not )보다 먼저 계산

## 객체 복사
- 불변 객체는 복사하고 값을 더했을 때 원본은 그대로고 새로운 객체가 생겨남<br> 
a = 10, b = a <br>
a, b -> 10<br>
b += 1 / a -> 10, b -> 11(새로운 객체)

- 가변 객체는 복사하면 이름표가 하나 더 붙는 것, 값을 더했을 때는 원본의 값이 변함<br> 
a =  ["A", "B", "C"], b = a <br>
b.append("D")<br>
a, b -> ["A", "B", "C", "D"]

- .copy() - 진짜 복사본(값이 같은 새로운 객체) >> 얕은 복사, 원본 변경<br>
- ex. ['물병', ['연필', '지우개']] / 바깥 [ ] - 가방, 안쪽 [ ] - 필통<br>
가방만 새로 사고, 필통은 같이 씀 >> 영희 = 철수.copy()<br>
영희에게 새 가방이 생겼지만, 필통은 새로 사지 않아서 필통 하나를 둘이 같이 씀.<br> 
영희가 필통에 지우개를 넣으면 영희[1].append("지우개")<br>
print(영희)  # ['물병', ['연필', '지우개']]<br>
print(철수)  # ['물병', ['연필', '지우개']]  ← 철수 것도 바뀜

- .copy.deepcopy() - 바깥, 안에 든 리스트·딕셔너리까지 모두 새로 만듦 >> 깊은 복사, 원본 안전<br>
- ex. 가방과 필통 다 똑같이 새로 삼 >> 영희 = copy.deepcopy(철수)<br>
영희가 필통에 지우개를 넣어도 영희 필통 속만 바뀜.<br>
영희[1].append("지우개")<br>
print(영희)  # ['물병', ['연필', '지우개']]<br>
print(철수)  # ['물병', ['연필', ]]

## 제어문 - if문
조건에 따라 골라서 실행<br>

조건문:(콜론)<br>
(들여쓰기)조건이 참일 때 실행할 코드<br>
- 조건이 거짓이면 if 블록 바깥으로 빠져나옴
- 조건문 뒤에는 꼭 콜론을 붙여야 함 - SyntaxError
- if 블록 들여쓰기 해야 함 - IndentationError
- if 블록끼리 들여쓰기 칸 수 같아야 함 - IndentationError

### 조건 자리에 값을 그대로 쓰기
- symptoms = ["기침", "발열"]<br>
if symptoms: # 비어 있지 않은 리스트 → True처럼 동작<br>
(들여쓰기)print("증상 있음:", symptoms)
- memo = ""<br>
if memo: # 빈 문자열 → False처럼 동작<br>
(들여쓰기)print("전달 사항:", memo)
    
### if - else
if 조건문:<br>
실행문1<br>
else:<br>
실행문2 (조건문x)

- 조건이 참이면 실행문1, 거짓이면 실행문2
- 기본값을 먼저 정해 두면(실행문) else 없이 if 만으로도 "아니면"의 결과가 만들어짐. 조건이 참일 때만 값을 바꿈

### if - elif - else
조건이 3개 이상이면 elif로 여러 갈래 나눔<br>

if 조건문1:<br>
실행문1<br>
elif 조건문2:<br>
실행문2<br>
elif 조건문3:<br>
실행문3<br>
else:<br>
실행문4 (조건문x)

- 조건을 만족하면 해당 실행문을 실행하고 끝, 만족하는 조건이 없으면 else 실행
- elif까지 내려왔다는 것은 위의 조건이 모두 False였다는 뜻

### if 여러개 vs if - else
- if 여러개 각각 따로 검사
- if - else 하나만 선택

### 조건문 안에 조건문 (중첩 if)
중첩 if - 특정 조건이 참일 때, 그 안에서 추가 조건을 확인할 때 사용<br>

if temp >= 38.0:<br>
(들여쓰기)if age_months < 3:<br>
(들여들여쓰기)action = "생후 3개월 미만 발열 → 응급"<br>
(들여쓰기)else:<br>
(들여들여쓰기)action = "해열제 투여 후 경과 관찰"<br>
else:<br>
(들여쓰기)action = "정상 체온"<br>

print(action) 

### in / not in 활용 조건
- if complaint in red_flags: - 안에 있으면 참
- if item not in measured_items: - 안에 없으면 참

### 자주 하는 실수: == "흉통" or "호흡곤란"
== "흉통" (False) / "호흡곤란" (True) >> 항상 실행됨(False or True >> True)
- == "흉통" or == "호흡곤란" - 따로 써야 함 

### 조건부 표현식 (한 줄 if)
값1 if 조건 else 값2 >> 조건이 참이면 값1, 거짓이면 값2<br>
ex. status = "발열" if temp >= 38.0 else "정상"

- 간단한 if - else는 한 줄로 쓸 수 있음

### 기준값 (threshold)
AI는 확률을 내놓고, 어디서부터 "의심"으로 볼지는 조건문의 기준값이 정함. 기준값에 따라 결과가 달라짐.
