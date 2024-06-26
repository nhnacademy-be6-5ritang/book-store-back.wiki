# JsonWebToken의 검증 이유
사용자의 권한을 확인할 때, 현재 요청을 보낸 사용자가 누구인지를 파악할 때 JWT를 사용한다.
이러한 JWT가 우리가 발급한 JWT인지, 위조된 건 아닌지, 유통기한(만료)이 지난 건 아닌지, 등의 검증을 해야한다.

# 우리의 아키텍처
<div align="center">
![architecture](https://github.com/nhnacademy-be6-5ritang/book-store-back/assets/111658806/f9034d04-ff31-4740-b06e-788acaf88654)
</div>
