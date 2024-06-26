# JsonWebToken의 검증 이유
사용자의 권한을 확인할 때, 현재 요청을 보낸 사용자가 누구인지를 파악할 때 JWT를 사용한다.
이러한 JWT가 우리가 발급한 JWT인지, 위조된 건 아닌지, 유통기한(만료)이 지난 건 아닌지, 등의 검증을 해야한다.

# 우리의 아키텍처
<div align="center">
  <img src="https://github.com/nhnacademy-be6-5ritang/book-store-back/assets/111658806/f9034d04-ff31-4740-b06e-788acaf88654"/>
</div>

<br/>

'오리탕 온라인 서점 프로젝트'에서는 JWT를 발급하는 인증 서버(AUTH SERVER), 쿠폰 관련 데이터를 다루는 쿠폰 서버(COUPON SERVER), 나머지 도서, 주문, 결제 등을 관리하는 서버(API SERVER)로 구성되어 있고, 클라이언트(FRONT SERVER)에서 오는 요청을 스프링 클라우드 게이트웨이(GATEWAY)가 알맞는 서버로 라우팅 한다.

JWT는 인증 서버에서 발급한다면, 그럼 어디서 검증 하는 것이 좋을까?

다음은 3가지의 가능한 경우들이다:
- AUTH SERVER
- API SERVER, COUPON SERVER
- CLOUD GATEWAY