…/pages

ㄴ/user/[id].js      //[id]에 따른 각 유저 정보/프로필 페이지
ㄴ/accounts.js       //정보 수정/비밀번호 변경 페이지
ㄴ/signup.js         //회원가입 페이지, 1.약관->2.정보입력->3.완료


// 게시판별로 게시글 타입이 존재
// 일반(공지사항,FAQ,커뮤니티), 대회 정보
ㄴ/board/
--ㄴindex.js             //게시판 설명, 커뮤니티 홈. (네이버 카페 and 에타)
	--ㄴ/[board-id]/query?title=a&tags=a,b //게시글 검색 기능->제목,복무지 별 테그, 관심사 별 테그를 설정해 게시글 조회 가능

--ㄴ[board-id]
----ㄴindex.js                        //id에 따른 특정 게시판 홈페이지(해당 게시판의 게시글 목록 보기)
----ㄴ/[article-id].js           //특정 게시글 보기



ㄴ/career                       //진로 관련 페이지들
--ㄴindex.js
--ㄴ/contest/index.js                    //군 내외 참여가능한 공모전,대회 관련 목록 index(home) 페이지
--ㄴ/contest/[id].js               //군 내외 참여가능한 공모전,대회 관련 상세 내용

--ㄴ/survey.js                     //설문 페이지 @민진홍
--ㄴ/survey/result/[id].js         //설문 유형[id]별 결과 페이지
--ㄴ/survey/board.js               //유형별 게시판 페이지들
----ㄴ/[id]                     //유형[id]별 게시판 게시글 목록 보기
----ㄴ/[id]/write               //유형[id]별 게시판 게시글 작성
----ㄴ/[id]/[article-id]        //유형[id]별 게시판 게시글 보기

--ㄴ/map                        //진로설계 페이지들 -> 추후 작성
----ㄴ/...

ㄴ/popup/[id]                   //팝업 페이지
