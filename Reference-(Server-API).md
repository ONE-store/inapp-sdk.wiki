# Server API (App2Server)
ONE스토어 IAP는 SDK를 통해서 `APP to IAP Server` 로 사용자가 정당하게 해당 Item을 구매했는지 여부를 조회할 수 있는 2가지 API를 제공한다.

**TID 구매이력 조회 API**

구매 요청 시점에 개발사가 발급한 `TID`를 활용해서 사용자의 인앱상품 구매 이력을 조회하기 위한 API 이다. 

**전자영수증 검증 API**

구매 완료 시점에 ONE스토어가 발급한 `TxID`와 `receipt` 을 활용해서 검증 Server를 통해 실제 IAP Server에서 발급된 것인지를 검증하고 동시에 구매 이력이 존재하는지 확인 가능하다.


## TID 구매이력 조회 API

구매요청(sendPaymentRequest)시 개발사가 생성해서 넘겨주는 TID 를 key로 구매내역을 조회한다. 

```sequence
App->App server: 구매 요청
Note left of App server: TID 발행

```

> **주의 사항** 
> 
* App 서버를 운영하지 않는 경우, 전자영수증 검증API를 이용하는 것을 권장한다.
* 개발사는 TID 값을 유니크 값으로 관리해야 한다. 
* 만약 중복된 TID로 구매 요청을 하는 경우, 맨 마지막에 요청된 request에 해당 TID가 할당되며 이전 구매한 내역은 조회가 불가능하다.

