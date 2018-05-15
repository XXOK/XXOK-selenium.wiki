## Traceback

Error의 발생 위치를 추적할 수 있는 Call stack을 출력해준다.

`except Exception` 동작 시 함수가 실행되도록 구현하였다.

```python
import sys, traceback

try:
    ...

except Exception:
    traceback.print_exc(file=sys.stdout)  # 에러스택 정보를 stdout으로 print
    print("에러 발생 페이지 URL : ", self.driver.current_url) # 최종 page url 적어주기
```

#### result

```python
wwwauto/test_suite.py::detail_oneroomTest::runTest <- wwwauto/www_03_detail_oneroom.py Traceback (most recent call last):
  File "/Users/yeonsin/XXOK-selenium/wwwauto/www_03_detail_oneroom.py", line 59, in runTest
    self.wait.until(EC.visibility_of_element_located((By.CLASS_NAME, 'has_d21'))).click() # 에러 발생 코드
  File "/Users/yeonsin/selenium/lib/python3.6/site-packages/selenium/webdriver/support/wait.py", line 80, in until
    raise TimeoutException(message, screen, stacktrace) # 에러 발생 원인
selenium.common.exceptions.TimeoutException: Message: 

에러 발생 페이지 URL :  https://www.zigbang.com/
```