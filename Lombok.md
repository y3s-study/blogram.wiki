# Lombok(롬복)

## Lombok이란?

Java 프로그래밍시 자주 작성하는 boilerplate 코드를 자동 생성해주는 자바 라이브러리이다.

Project Site : [Project Lombok](https://projectlombok.org/)



## Lombok 사용하기

### Gradle dependency 추가

Gradle 프로젝트에서 롬복을 사용하려면 아래 dependency를 추가한다.

```groovy
compileOnly('org.projectlombok:lombok')
```



### Intellij Lombok plugin 설치

Intellij에서 Lombok을 사용하려면 Lombok plugin을 설치해야 한다.

1. Preferences 실행 (`⌘` + `,`)

2. `Browse repositories...` 선택

   ![lombok-1](images/lombok-1.png)

3. `Lombok` 검색 후 `Lombok Plugin`설치

   ![lombok-2](images/lombok-2.png)

4. Annotation Processing 활성화

   ![lombok-3](images/lombok-3.png)
