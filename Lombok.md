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

### Eclipse Lombok 설치

Eclipse에서 Lombok을 사용하려면 Lombok plugin을 설치해야 한다.

1. [다운로드](https://projectlombok.org/download)에서 최신 버전을 다운받는다.

2. 명령어창(cmd + r)에 java -jar lombok.jar 입력

    ![lombok-4](images/lombok_install_1.png)

3. installer 화면이 나오면
- Specify location... 을 클릭

    ![lombok-5](images/lombok_install.png)

- eclipse 폴더에서 실행 파일 선택

- Install / Update 클릭