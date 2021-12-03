## Overview
클라이언트-서버 디자인 패턴을 채용하였다.

서비스는 크게 로그인 페이지, 상품 페이지, 차트 페이지 세 페이지로 나눌 수 있다.
### 로그인 페이지
* naveridlogin sdk내부의 loginWithNaverId 함수를 통해 네이버 아이디로 로그인(네아로) API와 연동하여 네이버 아이디를 통해 로그인한다. 이 때, 로그인 버튼은 같은 sdk 내에 선언된 버튼 모양을 사용한다.
* 로그인 후 해당 유저가 DB에 회원으로 등록되어 있는지 확인한다.
* 회원 등록되어 있지 않은 유저에 대해 DB에 새로운 element 추가한다. 이 때, 해당 유저에 대한 찜 상품은 empty list로 설정된다.
* 로그인을 성공하면 상품 페이지로 react-router-dom을 통해 redirect한다.

### 상품 페이지
* react-router-dom의 Link기능을 사용하여 Channel을 클릭하면 해당 channel의 페이지 이동한다.
* 상품 페이지에서 차트 페이지로의 이동 역시 Link를  사용했다. 해당 product의 id를 사용해 상품의 차트 페이지로 이동한다.
* axios get method로 server에서 channel / menu/ product들을 가져온다.
* axios post method로 server로 찜,조회수의 시간별 데이터를 보낸다.
* css를 활용하여 product card를 디자인했다.
* user 의 찜목록에 있는 product들을 표시한다.
* 메뉴를 누르면 해당 메뉴에 속하는 product만을 보여준다.

### 차트 페이지
* billboard library 사용하여 차트를 구현하였다.
* 체크박스를 통해 기간을 설정할 수 있도록 하였다.

