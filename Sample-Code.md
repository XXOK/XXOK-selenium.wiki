### 엘리먼트 찾기
Selenium을 사용해 테스트를 할때 element를 찾을 수 있도록 Web Page가 로딩이 끝날때 까지 기다려야 한다.
<p>AJAX를 이용해 만든 Web의 경우 리소스가 로드하는데 부문별로 다를 수 있으며, 사용자 네트워크 환경과도 밀접한 관계를 갖는다.

```python
self.wait.until(EC.visibility_of_element_located((By.CLASS_NAME, "i_login")))
```
스크립트가 실행되어 class 속성이 `i_login`인 element가 리턴될때까지 대기한다. (default = 30sec)
<p>Expected-Conditions 는 여러 method 를 제공하며 아래 주소를 참고하면 element를 효과적으로 찾는데 많은 도움이 된다.
<p>[http://selenium-python.readthedocs.io/api.html#module-selenium.webdriver.support.expected_conditions]