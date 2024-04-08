### 의존성 주입 방법 3가지

**1. 필드 주입 방법**
```java
@Autowired
```
**2. 생성자 주입 방법**
```java
@RequiredArgsConstructor
```
**3. 수정자 주입 방법**
<br/>

---

**스프링은 ```2.생성자 주입 방법```을 권고한다.**
- 순환 참조를 방지한다.
- 테스트 코드를 쓰기 편하다.
- 의존성이 명시적으로 드러난다.
- final로 선언할 수 있기 때문에 런타임에서 의존성을 주입받는 객체가 변할 일이 없다(불변성).
<br/>

참고 : [생성자 주입을 @Autowired를 사용하는 필드 주입보다 권장하는 하는 이유](https://madplay.github.io/post/why-constructor-injection-is-better-than-field-injection)