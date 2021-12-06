# 상품 리스트 페이지 구현과 각 상품별 조회수 및 찜 기능 구현 및 시간별 트렌드 차트 구현
## Overall Description
* ### 쇼핑 앱 기본 구조 구현
  DB와 연동하여 DB 내의 상품을 확인할 수 있는 페이지와 차트 페이지의 기본 구조
* ### 상품 리스트 추가 조회 구현
  infinite scroll를 통해 사용자가 원할 시 추가 렌더링하는 방식 사용
* ### 상품 리스트 내의 상품 조회수, 찜 기능 구현
  조회수: 사용자가 상품 카드를 클릭 했을 때 해당 상품의 조회수가 올라가도록 설정, 5초마다 화면에 보여지는 상품의 조회수가 올라가도록 설정

  찜: 클릭 했을 때 시간별 트렌드 차트를 볼 수 있도록 링크 연결
* ### 상품 카드 및 각 상품의 시간별 트렌드 차트 구현
  billboard.js 라이브러리를 통한 시간별 데이터 시각화한다.
  각 상품별 전체 사용자의 조회수와 찜 횟수를 표기한다.
* ### 네이버 로그인 API 연동
  네이버 로그인 API를 통하여 네이버 아이디로 로그인 가능

## Code
### read me 참조

## Interface Requirements
### Software Interface
* Operating System: Windows, MacOS, Linux 등 웹 브라우저를 실행할 수 있는 모든 OS 
* DataBase: MongoDB, Mongoose:v6.0.12
* React:v17.0.2
* typescript: v4.1.2 
* react-router-dom: v5.3.0
* axios: v0.24.0
* antd:v4.16.13
* node: v16.2.0
* nestjs:v8.0.0
* typescript: v4.3.5 
* nestjs/mongoose:v9.0.1
* Web Browser: Chrome에서 가장 user-friendly한 서비스를 이용할 수 있음
***
