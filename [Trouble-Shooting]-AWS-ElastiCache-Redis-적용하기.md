### 문제

- 메일 전송O
- Redis에 코드 저장(set) 안 됨
    - 왜 같은 EC2에 있는 코드랑 같은 EC2에 연결된 Redis가 연결이 안 될까?

### 발견

- 로컬로 실행했을 때, EC2에서 redis 연결해서 확인했는데 데이터가 없다. 그럼 로컬에서 레디스에 저장해서 가져오는(set, get) 데이터는 어디에 있는 걸까…?

```java
@Service
@RequiredArgsConstructor
public class RedisUtil {
	private final StringRedisTemplate stringRedisTemplate;

	public void setDataExpire(String key, String value, long duration) {
		ValueOperations<String, String> valueOperations = stringRedisTemplate.opsForValue();
		Duration expireDuration = Duration.ofSeconds(duration);
		valueOperations.set(key, value, expireDuration);
	}

	public String getData(String key) {
		ValueOperations<String, String> valueOperations = stringRedisTemplate.opsForValue();
		return valueOperations.get(key);
	}
}
```

### 해결

- 클라우드 Redis에 연결하는 RedisConfig.java 파일 만들기
    - 한계 : 로컬에서 테스트 못함
        - 같은 VPC에서만 접근 가능해서 EC2에 올린 스프링부트 프로젝트만 테스트 가능
    - 서버 업데이트 ⇒ 성공!


```java
/* 추가된 파일 */
package com.sweetievegan.config;

@Configuration
public class RedisConfig {
	@Value("${spring.data.redis.host}")
	private String redisHost;
	@Value("${spring.data.redis.port}")
	private int redisPort;

	@Bean
	public RedisConnectionFactory redisConnectionFactory() {
		LettuceConnectionFactory lettuceConnectionFactory = new LettuceConnectionFactory(redisHost, redisPort);
		return lettuceConnectionFactory;
	}

	@Bean
	public RedisTemplate<String, String> redisTemplate() {
		StringRedisTemplate stringRedisTemplate = new StringRedisTemplate();
		stringRedisTemplate.setConnectionFactory(redisConnectionFactory());
		return stringRedisTemplate;
	}
}
```

```java
package com.sweetievegan.util.redis;

@Service
@RequiredArgsConstructor
public class RedisUtil {
	/* 수정된 코드 */
	private final RedisTemplate<String, String> stringRedisTemplate;

	public void setDataExpire(String key, String value, long duration) {
		ValueOperations<String, String> valueOperations = stringRedisTemplate.opsForValue();
		Duration expireDuration = Duration.ofSeconds(duration);
		valueOperations.set(key, value, expireDuration);
	}

	public String getData(String key) {
		ValueOperations<String, String> valueOperations = stringRedisTemplate.opsForValue();
		return valueOperations.get(key);
	}
}
```
