### 1. throw / throws
- throw : 메서드 안에서 예외를 발생시킬 때 사용
- throws : 메서드를 호출하는 쪽에서 예외 처리를 원할 때 사용

### 2. ControllerAdvice
``` 
RestControllerAdvice = ControllerAdvice + ResponseBody
```
- Controller에 대한 예외 처리
- [빵조아 예외처리 코드](https://github.com/oh5chaeyoung/bbang-joa/tree/main/src/main/java/com/sweetievegan/util/exception)

- e.g. 블로그 글이 없는 경우, 오류 처리
```
public class BlogServiceImp implements BlogService {
       ...
	@Override
	public BlogDetailResponse findBlogByBlogId(Long blogId) {
		Blog blog = blogRepository.findBlogById(blogId);
		if(blog == null) {
			throw new GlobalException(GlobalErrorCode.NOT_FOUND_INFO);
		}
		return BlogDetailResponse.of(blog);
	}
       ...
}
```