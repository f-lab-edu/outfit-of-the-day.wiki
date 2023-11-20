## 📗 Coding Convention

updated. 23.11.21

### 1. 전체 코딩 컨벤션 적용
* [네이버 핵데이 Java Coding Convention](https://naver.github.io/hackday-conventions-java/)으로 설정했다.<br>
* [hackday-conventions-java](https://github.com/naver/hackday-conventions-java) Repository에서 다운받아서 설정하자.<br>
* [해당 블로그](https://greensky0026.tistory.com/303)를 참고해서 적용하자.

### 2. System.out.println() 사용하지 말자.

System.out.println() method를 사용해서 로깅을 하지말자.<br>
해당 메서드는 표준 출력 스트림(stdout)에서 데이터를 출력을 하는데, 이 작업은 Kernel Mode에서 진행된다.<br>
Blocking I/O 방식으로 동작하기 때문에, 실행 중이던 Thread는 콘솔에 출력이 완료될 때까지 Blocking 된다.<br>
따라서 성능적으로 현저히 느려진다.

> 한 번 요청 시 5000명의 사용자를 요청하고, 처리 과정에서 응답시간이 20초 걸리는 사이트가 있는데, 원인을 알아보니 5000명의 정보를 다 System.out.println()으로 처리하고있던 것이다. 
> 이는 System.out.println()을 줄임으로써 응답시간이 6초까지 줄었다. - 이상민, 자바 성능 튜닝이야기, 인사이트, 2013


### 3. 개행 기준

chaining 이외에는 `네이버 핵데이 자바 코딩 컨벤션`을 따른다.

### 4. @Transactional은 Class 단위에 readOnly=true 속성을 지정하고 Command성 메서드일 경우에는 따로 method에 @Transacional을 붙인다.

@Transactional(readOnly=true)를 Class단위에 가져갈 경우 DB에 데이터가 반영이 안되기 때문에 인지하기가 쉽다는 장점이 있다. 따라서 이 방식을 채택한다.

## 📗 Method Naming Convention

updated. 23.11.07

### 1. Method는 전부 동사형을 원칙으로 한다.

### 2. 조회 로직시 동사형으로 find를 사용한다.
find, get 등의 워딩으로 혼란이 있어 `find`로 일관성을 유지한다.

### 3. method 작성 시 해당 객체 네이밍은 제외하고 작성한다.

예) MemberService 내에서 Id로 조회하는 method
* findMemberById (❌)
* findById (🙆‍♀️)


### 4. Querydsl에서 BooleanExpression을 반환하는 method에 한하여 아래의 형식을 적용한다.

* eq, goe, loe 줄여쓰기 허용
* 앞에 명사 붙이기 허용
* 예시는 아래와 같다.
  * idEq(Long targetId)
  * isDeletedEqFalse()


## 📗 SQL Naming Convention

updated. 23.10.12

SQL Naming Convention은 [SQL Naming Conventions](https://brainstation.io/learn/sql/naming-conventions)를 참고했다.

### Table 

* 소문자와 '_'로만 허용한다.
* 명확성을 위해 Table 네이밍은 단수 명사만 허용한다.
* 소문자로 시작하고 소문자로 끝나야 한다.
* 예시 
  * USERS(❌)
  * USER(❌)
  * users(❌)
  * _user(❌)
  * user_(❌)
  * user(🙆‍♀️)

### Column

#### Common
* Column 은 소문자와 '_'로만 허용한다.
* 소문자로 시작하고 소문자로 끝나야 한다.
* 예시
  * USER_ID(❌)
  * _USER_ID(❌)
  * _user_id(❌)
  * userId(❌)
  * id(❌)
  * user_id(🙆‍♀️)

#### Primary Key
* Primary Key로 사용하는 id column은 `table name + _id` 로만 허용한다.
  * Join Query를 사용할 때, 중복 Column 방지 목적

#### Time
* 시간을 나타낼 때는 `과거동사 + _at`으로만 허용한다. 
* 예시
  * start_date(❌)
  * end_date(❌)
  * start_dt(❌)
  * started_dt(❌)
  * create_date(❌)
  * update_date(❌)
  * created_at(🙆‍♀️)
  * released_at(🙆‍♀️)

## 📗 Pull Request Convention

updated. 23.10.05

Pull Request를 생성 시, 아래의 템플릿을 활용한다.
[객체지향 생활 체조 9가지 원칙](https://catsbi.oopy.io/bf003ff6-2912-4714-8ac2-44eeb7becc93) 중 3가지에 대해서 지키면서 코딩을 진행한다.

```text

##  *Self CheckList*

- [ ] 한 메서드에 오직 한 단계의 들여쓰기하기
- [ ] else keyword 사용하지 않기
- [ ] 변수명, 메서드명 줄여쓰지 않기

## *[Optional] ETC*

```

## 📗 Issue Template 

updated. 23.09.29

Issue 생성 시, 아래의 템플릿을 활용한다.

```text
## 🖊️ *Description*

## ✅ *Todo*
- [ ]  unchecked
- [x] checked


## 📗 *Etc*

```

## 📗 Github Strategy

updated. 23.10.10

Github Strategy는 [Github Flow](https://docs.github.com/ko/get-started/quickstart/github-flow)를 가져가되 약간의 변형을 한다.

### 설명
* 주요 브랜치는 main, develop을 가져간다.
* main 브랜치는 운영 환경에서 사용하는 브랜치이다.
* develop 브랜치는 개발 환경에서 사용하는 브랜치이다.
* 작업을 진행 시 아래의 `작업 진행 순서`를 참고하여 진행한다.

### 작업 진행 순서
#### 1. Create a branch
작업을 진행할 때, develop 브랜치에서 새 브랜치를 생성한다. 이 때 branch Name은 아래와 같은 예시로 작성한다.


| type     | 내용            |
|----------|----------------|
| feat     | 새로운 기능           |
| fix      | 버그 수정             |
| test     | 테스트 코드 추가 및 수정 |
| docs     | 문서 변경          |
| refactor | 코드 리팩터링        |
| chore    | 기타 작업          |

* < type >/< author >/< author >
* 예) feat/jongwan/login

#### 2. Make Changes 
해당 브랜치에서 작업을 진행한다. 작업이 완료가 되면 develop 브랜치와 sync를 맞춘 이후에 origin에 push한다.

#### 3. Create a pull request/Address review comments
Pull Request(줄여서 'PR')을 생성한다. 그리고 같이 협업하는 동료들과 해당 내용에 대해서 리뷰 및 논의를 진행한다.

#### 4. Merge your pull request
리뷰와 논의가 성공적으로 마무리 되었다면 해당 내용을 develop 브랜치에 merge한다.

#### 5. Delete your branch
합쳐진 이후에 작업했던 브랜치는 삭제한다.

## 📗 Git Commit Message Convention

### 커밋 형식

[< `issue number` >] < `type` >: < `description` >
예시) [#1] feat: 로그인 기능 구현

### type 종류

| type     | 내용             |
|----------|----------------|
| feat     | 새로운 기능         |
| fix      | 버그 수정          |
| test     | 테스트 코드 추가 및 수정 |
| docs     | 문서 변경          |
| refactor | 코드 리팩터링        |
| chore    | 기타 작업          |
