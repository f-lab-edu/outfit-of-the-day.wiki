## SQL Naming Convention

updated. 23.09.29

SQL Naming Convention은 [SQL Naming Conventions](https://brainstation.io/learn/sql/naming-conventions)를 참고했습니다.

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
* 시간을 나타낼 때는 `동사 + date` 만 허용한다. 
* 예시
  * start_date(🙆‍♀️)
  * end_date(🙆‍♀️)
  * start_dt(❌)
  * started_dt(❌)
  * create_date(🙆‍♀️)
  * update_date(🙆‍♀️)

## Pull Request Convention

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

##  Issue Template 

updated. 23.09.29

Issue 생성 시, 아래의 템플릿을 활용한다.

```text
## 🖊️ *Description*

## ✅ *Todo*
- [ ]  unchecked
- [x] checked


## 📗 *Etc*

```

## Git Strategy

Git Strategy는 [Github Flow](https://docs.github.com/ko/get-started/quickstart/github-flow)를 가져가되 약간의 변형을 한다.

* 주요 브랜치는 main, develop을 가져간다.
  * main 브랜치는 운영 환경에서 사용하는 브랜치이다.
  * develop 브랜치는 개발 환경에서 사용하는 브랜치이다.
* 


