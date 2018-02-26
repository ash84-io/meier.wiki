
## DB 설계 
- 어떤 데이터베이스로 할것인가? 
  - 서버 : mysql, maria
  - 파일 : sqlite 

- 테이블
  - user 
  - post
    - title, contents, in_date, mo_date
    - status : 상태(draft, publish)
    - access : 접근권한(private, public)
  - tag 


## 화면 설계 

- 로그인 화면 
- 회원가입 화면 : 이메일/패스워드 
- 블로그 화면 
  - 리스트 템플릿
  - 포스트 템플릿 
  - 사이드바 
  - 댓글 : disqus 
- 관리자 화면 
  - contents
    - 리스팅/수정/삭제 
  - writer(글쓰기)
    - markdown : summernote, toast 에디터, preview 기능 필수 
    - 이미지 연동 : flikr 계정을 settings 에서 넣어서 이미지를 사이드/팝업에서 보여줄수 있게. 
  - settings(설정)
    - 각종 SNS, 플리커, disqus 등 연동정보 설정
    - navigation(메뉴노출 설정)

## 기타 

- 블로그 호스팅 서비스, docker 혹은 쉽게 연동할 수 있는 기능 필요 
- 쉽게 github.io 에 올릴수 있는 기능 필요 
- 백업기능 
- ATOM/RSS 지원 `/rss`
- 팀 블로깅 지원?
- static page 기능 지원 