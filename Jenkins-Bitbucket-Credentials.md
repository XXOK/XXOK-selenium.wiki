## 1. 젠킨스에 Bitbucket 플러그인 설치

![jenkins_plugin](https://user-images.githubusercontent.com/32926560/40041347-970a49ca-5858-11e8-8515-d13daae96c94.png)

#### Jenkins 페이지에 접속한 후 Jenkins 관리 -> 플러그인 관리 에 들어갑니다.
---
![bitbucket_plugin](https://user-images.githubusercontent.com/32926560/40041348-9a73c3f2-5858-11e8-9f9b-b5f76f7e668c.png)

#### 설치 가능 탭으로 이동하고 우측 상단의 필터란에 bitbucket plugin 을 입력하여 검색합니다.

#### 다음 아래 결과에서 Bitbucket Plugin의 좌측 체크박스를 체크하고 "지금 다운로드하고 재시작 후 설치하기"를 클릭합니다.
---
![bitbucket_plugin_update](https://user-images.githubusercontent.com/32926560/40041357-a3b12b94-5858-11e8-84f5-d000d3bea7e2.png)

#### 기다렸다가 설치가 끝나면 "설치가 끝나고 실행중인 작업이 없으면 jenkins 재시작"을 클릭해 Jenkins 재시작을 진행합니다.
---

## 2. 젠킨스 Item 생성

![jenkins_new_item](https://user-images.githubusercontent.com/32926560/40041359-a72f3ea0-5858-11e8-8ea6-ad16f7765cf6.png)

#### 젠킨스 메인 페이지에서 "새로운 item"을 클릭합니다.
---
![jenkins_new_item_configuration](https://user-images.githubusercontent.com/32926560/40041365-acfed610-5858-11e8-944a-952c0ca49aa9.png)

#### item의 이름을 입력하고 Freestyle project을 선택하고 하단에 OK를 누릅니다.
---
![jenkins_new_item_git_configuration](https://user-images.githubusercontent.com/32926560/40041370-b0257646-5858-11e8-8183-72064bd6a4e3.png)

#### 다음으로 설정창이 뜹니다.

#### 소스 코드 관리로 가서 Git을 체크 해주면 입력폼이 활성화가 되는데 

#### Repository URL에는 Bitbucket의 프로젝트 저장소 URL을 입력하고

#### Credentials에는 Add->Jenkins를 눌러 인증정보를 생성하고 선택해줍니다. (중요)
---
![add_credentials](https://user-images.githubusercontent.com/32926560/40041967-be94bd5c-585a-11e8-808a-ce92d97f9876.png)

_(Credentials->Add->Jenkins를 선택하면 뜨는 화면)_

#### 여러 인증방법이 있겠지만 여기서는 Bitbucket의 Username과 Password로 인증정보를 생성하겠습니다.

#### Username에는 Bitbucket의 Username(계정 id 아님) Password에는 Bitbucket의 패스워드를 입력 후 Add를 누릅니다.
---
<img width="938" alt="2018-05-16 11 24 03" src="https://user-images.githubusercontent.com/32926560/40093141-c27610be-58fb-11e8-8e7d-b60cf07da736.png">

#### Excute Shell 선택 후 아래 코드 입력 (붙혀넣기 시 쌍따옴표를 다시 적어주자)
```python
PATH=$WORKSPACE/venv/bin:/usr/local/bin:$PATH

if which pyenv > /dev/null; then eval “$(pyenv init -)“; fi

export PYTHONIOENCODING=UTF-8

pyenv shell 3.6.5

pip install -r requirements.txt

pytest -v -s
```
---
brew install pyenv

pyenv install -list

pyenv install 3.6.5

---
![build_trigger](https://user-images.githubusercontent.com/32926560/40041376-b23cf71a-5858-11e8-8300-878fb545e359.png)

#### Build When a change is pushed to Bitbucket 을 체크 합니다.

#### (위 옵션은 Bitbucket Plugin을 설치하면 나타납니다.)

출처: http://simsi6.tistory.com/14 [곰돌푸우]