## 1. 사전 준비

#### Homebrew 설치
```python
$ /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```


#### Java8 설치 (9버전에서는 젠킨스 설치 안됨)
```python
$ brew tap caskroom/versions
```
```python
$ brew cask install java8
```


---



## 2. 설치
```python
$ brew install jenkins
```


#### 백그라운드 서비스로 등록
```python
$ brew services start jenkins
```


#### 접속
`http://localhost:8080/`



#### 언락
어드민 패스워드 입력 (아래 명령어로 확인)
```python
$ cat /Users/[계정명]/.jenkins/secrets/initialAdminPassword
```

#### 플러그인 설치
`Install Suggested Plugins` 선택 (플러그인 설치 실패 시 retry)

#### 어드민 계정 생성

#### 내부 로컬 URL 설정 (default: http://0.0.0.0:8080)
 

---



## 3. 외부 접속 허용
```python
$ cd /usr/local/opt/jenkins
```
```python
$ vi homebrew.mxcl.jenkins.plist
```

#### httpListenAddress 주소를 0.0.0.0 으로 변경
```python
$ brew services restart jenkins
```


출처: http://myinbox.tistory.com/121 [나의 인박스]