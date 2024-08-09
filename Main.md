## ## # 객체 지향프로그래밍 기초
## 자바01
* 1.자바 환경설정
https://www.oracle.com/kr/java/technologies/downloads/#jdk22-windows

https://github.com/heegyun/HRD_Java

https://github.com/heegyun/24_HRD_JAVA

https://school.programmers.co.kr/learn/challenges?order=acceptance_desc&page=1

*2.  자바 
1. 패키지 선언문 필수
2. 클래스 선언문 색깔별로 구분  중괄호 같은줄에 있어야한다  중괄호 안에 들여쓰기 필수 
3. \n 제어문자라고한다 

* 첫번째 예제
[첫번째 예제](https://github.com/jeong-minjae/24_HRD_JAVA/blob/main/Hello.java)

* 두번째 예제


[두번째예제](https://github.com/jeong-minjae/24_HRD_JAVA/blob/main/VarTest1.java)

* 세번째 예제
[세번째](https://github.com/jeong-minjae/24_HRD_JAVA/blob/main/VarTest2.java)

* 네번쨰예제
[네번째](https://github.com/jeong-minjae/24_HRD_JAVA/blob/main/VarTest3.java)

* 다섯번째 예제
[다섯번째](https://github.com/jeong-minjae/24_HRD_JAVA/blob/main/VarTest4.java)

* 여섯번째 예제
[여섯번째](https://github.com/jeong-minjae/24_HRD_JAVA/blob/main/VarTest5.java)

## 자바02

조건문과 반복문

흐름 제어문: 실행흐름을 개발자가 원하는 방향으로 바꿀수있도록 해주는것 
1. if조건식이 true 이면 블록을 실행하고 false 이면 블록을 실행하지않음
2. if -else 조건식이 true 이면 블록을 실행하고 flase이면 else블록을 실행한다
3.switch문 괄호안의 변수값에 따라 해당case로 가서 실행문을 실행  break 가 없다면 다음 case가 연달아 실행  변수값고 동일한 케이스가 없으면 defualt값으로 간다 
4. 실행문을 반복하는 for문 여러번 반복 설명해주기때문에 코드를 간결하게 해준다 for(초기화식;조건식;증감식) false면 for문이 끝남
5. while true일경우에 계속해서 반복하고 faalse가 되면 반복을 멈츠고 while 문을 종료
6.do while 블록 내부를 먼저 실행시키고 실행결과에 대해 따라서 반복실행을 계속할지 결정 
비교 연산자 흐름제어문인 조건문 반복문에서 실행흐름을 제어할 때 주로사용
연산자를 활용하여 다양하게 만들수있다 

참조 타입
객체의 번지를 참조하는 타입 
배열 열거 클래스 인터페이스 타입 지금 배울건 힙 영역 
스택에는 지역변수가 쌓인다 
배열 연속된 공간에 값을 나열시키고 각 값에 인덱스를 부여해 놓은 자료구조
인덱스는 대괄호 []와 함께 사용하여 각 항목의 값을 읽거나 저장하는데 사용 
배열도 반드시 new를 써줘야함  타입[]변수; 타입 변수[]; 두개다 가능 

### 자바03

자바에서의 배열은 다르다 배열은 참조타입 배열 특별한 자료구조

객체:물리적으로 존재하거나 개념적인 것 중에서 다른 것과 식별 가능한 것
객체는 속성과 동작으로 구성 이러한 속성과 동작을 각각 필드와 메소드라고 부름
객체의 상호작용 객체는 다른객체와 서로 상호작용함
클래스 선언은 클래스명과 동일해야한다 
클래스 변수 = new 클래스 (); 

메소드 선언 객체의 동작과 실행블록으로 정의하는 것

### 자바04

캡슐화 방법 

상속 부모클래스의 필드와 메소드를 자식클래스에게 물려줄수있다
클 래스 상속 자식 클 래스를 선언할 때 어떤 부모로부터 상속 받을 것 인지 결정하고 부모클래스를 다음과 같이 extends뒤에 기술
다중상속을 허용하지않음 extends뒤에 하나의 부모 클래스만 상속  
부모 생서아는 자식 생성자의 맨 첫줄에 숨겨져있는 super()에의해 호출된다

final클래스를 선언하면 최종적인 클래스이므로 더이상 상속할수없다

강제 타입변환 
부모타입은 자식타입으로 자동변환되지 않음 대신 캐스팅 연산자로 강제타입 변환 기능 
자식개체가 부모 타입으로 자동변환 하면 부모 타입에 선언된 필드와 메소드만 사용가능 
다형성 사용방법은 동일하지만 실행 결과가 다르게나오는 성질 