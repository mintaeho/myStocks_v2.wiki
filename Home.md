Welcome to the myStocks_v2 wiki!

# 프로젝트 개요
- 미국 주식 포트폴리오를 관리하는 App

# 주요기능
1. 관심 주식을 관리하고, IEX Cloud API와 Yahoo Finance 스크랩핑을 통해 가격 정보와 배당 정보를 수집하여 제공
2. 포트폴리오를 관리하고 매수목표가를 설정하고 매수가 도달 시 알림 제공
3. 포트폴리오의 수익률 및 배당 정보를 차트형태로 제공

# 개발목표
1. Spring JPA 적용
2. View는 SP → Vue → Angular 를 차례대로 적용
3. 설계 및 개발결과를 레퍼런스로 활용할 수 있도록 정리

※ 전자정부프레임웍 기반에 MyBatis, JSP에 익숙해져 있는 스킬을 레벨업 하기 위해 스프링부트 기반에 JPA를 적용한 App을 개발하고 설계를 문서화한다.<br/>
※ View단은 JSP에서 벗어나 SPA 구현을 위해 Vue와 Angular를 적용. myStocks_v1은 JSP, myStocks_v2는 Vue, myStocks_v3는 Angular로 개발한다.<br/>

# 설계
1. [화면설계](https://github.com/mintaeho/myStocks_v2/wiki/%ED%99%94%EB%A9%B4%EC%84%A4%EA%B3%84)
2. [컴포넌트 및 이벤트 설계](https://github.com/mintaeho/myStocks_v2/wiki/%EC%BB%B4%ED%8F%AC%EB%84%8C%ED%8A%B8-%EB%B0%8F-%EC%9D%B4%EB%B2%A4%ED%8A%B8-%EC%84%A4%EA%B3%84)
3. [도메인 설계](https://github.com/mintaeho/myStocks_v2/wiki/%EB%8F%84%EB%A9%94%EC%9D%B8-%EC%84%A4%EA%B3%84)

※ JPA에서 스키마 자동 생성 하므로 별도 DB설계 없음.
※ 클래스 설계도 없음

# 구현
1. [구현결과 화면](https://github.com/mintaeho/myStocks_v2/wiki/%EA%B5%AC%ED%98%84%EA%B2%B0%EA%B3%BC-%ED%99%94%EB%A9%B4)
