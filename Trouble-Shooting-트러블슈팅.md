# 1. AWS ElastiCache Redis 적용하기
### 문제

- 메일 전송O
- Redis에 인증코드 저장(set) 안 됨
   
### 발견

- 로컬로 실행했을 때, EC2에서 redis 연결해서 확인했는데 데이터가 없다. 그럼 로컬에서 레디스에 저장해서 가져오는(set, get) 데이터는 어디에 있는 걸까?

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
        ...
}
```
