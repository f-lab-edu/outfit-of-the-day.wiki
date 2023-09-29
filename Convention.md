# Convention

## SQL Naming Convention

updated. 23.09.29

SQL Naming  Convention은 [SQL Naming Conventions](https://brainstation.io/learn/sql/naming-conventions)를 참고했습니다.

### 1. Table 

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

### 2. Column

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

#### Time Column
* 시간을 나타낼 때는 `동사 + date` 만 허용한다. 
* 예시
  * start_date(🙆‍♀️)
  * end_date(🙆‍♀️)
  * start_dt(❌)
  * started_dt(❌)
  * create_date(🙆‍♀️)
  * update_date(🙆‍♀️)

