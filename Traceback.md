## Traceback

error 발생 시 최종 page url을 반환 시켜주는 용도로 활용한다.
except Exception 동작 시 함수가 실행되도록 구현하였다.

```python
import sys, traceback

try:
    ...

except Exception:
    traceback.print_exc(file=sys.stdout)
    print("에러 발생 페이지 URL : ", self.driver.current_url)
```