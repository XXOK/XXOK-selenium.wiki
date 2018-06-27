## Python Unittest

#### webdriver import

```python
from selenium import webdriver
```

#### 테스트 케이스가 작성될 class 정의
- 테스트를 실행하기 위한 클래스는 unittest 패키지의 TestCase 클래스를 상속받는다.

```python
import unittest

class mainTest(unittest.TestCase):
```

#### runTest(self), setUp(self), tearDown(self) 이렇게 세 개의 메소드를 오버라이드한다.

```python
from selenium import webdriver
import unittest

class mainTest(unittest.TestCase):

    def setUp(self): 
        # 테스트 하기 전에 필요한 설정으로 여러 테스트 케이스가 공유하는 설정을 위해 사용되며, 여러 테스트 케이스가 상속하는 베이스 클래스에 정의된다.
        
    def runTest(self):
        # assertion, exception 등이 발생하면 테스트 실패 return.
        
    def tearDown(self):
        # setUp이 성공했다면, runTest 결과에 상관없이 tearDown이 실행된다.

```


#### driver 라는 이름의 webdriver 객체 생성

```python
def setUp(self):
    self.chromeDriver = PATH('../drivers/mac/chromedriver') # chromedriver 위치 경로
    self.driver = webdriver.Chrome(executable_path=self.chromeDriver)
```

## Reference
http://springs-thursday.iptime.org/?p=130