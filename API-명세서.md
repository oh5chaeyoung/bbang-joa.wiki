
# API
|기본 | 사용자 | 레시피 | 블로그 |
| --- | --- | --- | --- |
| auth | members | recipes | blogs |

# 사용자
### 1.1 기본 요청

| 기능 | method | address | description |
| --- | --- | --- | --- |
| 이메일 확인 코드 전송 | POST | /email | {email(String)} |
| 이메일 확인 코드 대조 | POST | /email/valid-code | { email(String), validCode(String) } |
| 이메일 중복 확인 | POST | /auth/email | { email(String) } |
| 회원가입 | POST | /auth/signup | { email(String) } |
| 로그인 | POST | /auth/login | { email(String), password(Stirng) } |
| 로그아웃 | GET | /auth/logout |  |

### 1.2. Social Login
| 기능 | method | address | description |
| --- | --- | --- | --- |
| 구글 로그인 | | | |

### 1.3. My Page (/members/me)
```
[인가] 로그인하면 발급받는 JWT를 헤더로 보냅니다. 권한이 있는 사용자인 경우에만 접근할 수 있도록 하였습니다.
```
| 기능 | method | address | description |
| --- | --- | --- | --- |
| 회원정보 확인 | GET | | |
| 회원탈퇴 | PUT | | |
| 회원정보 수정(닉네임) | PUT | /nickname | { email(String), nickname(String) |
| 회원정보 수정(비밀번호) | PUT | /password | { exPassword(String), newPassword(String) |
| 회원정보 수정(프로필 사진) | PUT | /profile | file |
| 회원정보 수정(자기소개) | PUT | /summary | { summary(String) } |
| 내가 쓴 레시피 목록 | GET | /recipes | |
| 내가 쓴 블로그 목록 | GET | /blogs | |

### 1.4. 관리자 (/admin)
```
[인가] 관리자가 아닌 사용자가 접근하는 경우, 권한 오류로 응답을 받지 못하도록 하였습니다.
```
| 기능 | method | address | description |
| --- | --- | --- | --- |
| 모든 사용자 목록 | GET | /members | |
| 레시피 글 삭제 | PUT | /recipes/{recipeId} | block 처리 |
| 블로그 글 삭제 | PUT | /blogs/{blogId} | block 처리 |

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


# 블로그 (/blogs)
```
[인가] 로그인하면 발급받는 JWT를 헤더로 보냅니다. 권한이 있는 사용자인 경우에만 작성한 글을 관리할 수 있습니다.
```
| 기능 | method | address | description |
| --- | --- | --- | --- |
| 전체 목록 | GET | | |
| 상세 페이지 | GET | | |
| 글 작성 | POST | | file + json|
| 글 수정 | PUT | /{blogId} | file + json |
| 글 삭제 | DELETE | /{blogId} | |
| 검색 | POST | /search?keyword={} | 제목 기준 |
| 글 번호 전체 목록 | GET | /all-ids | |
| 글 전체 개수 | GET |   /all-count | |
