# 레시피 (/recipes)
```
[인가] 로그인하면 발급받는 JWT를 헤더로 보냅니다. 권한이 있는 사용자인 경우에만 작성한 글을 관리할 수 있습니다.
```
| 기능 | method | address | description |
| --- | --- | --- | --- |
| 전체 목록 | GET | | |
| 상세 페이지 | GET | | |
| 글 작성 | POST | | file + json|
| 글 수정 | PUT | /{recipeId} | file + json |
| 글 삭제 | DELETE | /{recipeId} | |
| 검색 | POST | /search?keyword={} | 제목 기준 |
| 글 번호 전체 목록 | GET | /all-ids | |
| 글 전체 개수 | GET |   /all-count | |