### 1. throw / throws
- throw : 메서드 안에서 예외를 발생시킬 때 사용
- throws : 메서드를 호출하는 쪽에서 예외 처리를 원할 때 사용

### 2. ControllerAdvice
``` 
RestControllerAdvice = ControllerAdvice + ResponseBody
```
- Controller에 대한 예외 처리
- [빵조아 예외처리 코드](https://github.com/oh5chaeyoung/bbang-joa/tree/main/src/main/java/com/sweetievegan/util/exception)


출처 : [스프링 부트로 배우는 자바 웹 개발, 윤석진, 제이펍(2018)](https://product.kyobobook.co.kr/detail/S000001916900)