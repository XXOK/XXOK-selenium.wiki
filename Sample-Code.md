## Simple Usage
```python
from selenium import webdriver

zigbangUrl = "https://www.zigbang.com/"
self.driver.get(zigbangUrl)
```

`get` 인자 값으로 접속하고자 하는 url 전달

## Expected-Conditions
Selenium을 사용해 테스트를 할때 element를 찾을 수 있도록 Web Page가 로딩이 끝날때 까지 기다려야 한다.
<p>AJAX를 이용해 만든 Web의 경우 리소스가 로드하는데 부문별로 다를 수 있으며, 사용자 네트워크 환경과도 밀접한 관계를 갖는다.

```python
from selenium.webdriver.support import expected_conditions as EC

self.wait.until(EC.visibility_of_element_located((By.CLASS_NAME, "i_login")))
```
스크립트가 실행되어 class 속성이 `i_login`인 element가 리턴될때까지 대기한다. (default = 30sec)
<p>Expected-Conditions는 여러 method를 제공하며 element를 효과적으로 찾는데 많은 도움이 된다.
