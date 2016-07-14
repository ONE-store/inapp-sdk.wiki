
**In-App 결제 v15 라이브러리 업데이트 공지**
- Android 6.0 Marshmallow 변경사항 적용
	- Android 6.0 에서 정상결제가 가능하도록 변경된 보안 정책을 반영 하였습니다. 
	- Android 6.0 퍼미션 정책에 따라 결제 요청시 필요한 권한이 없는 경우 권한을 요청할 수 있습니다.
- 라이브러리 수정 및 개선
	- 경량화: 더 가벼워진 라이브러리를 사용하실 수 있습니다.
	- 결제/쿼리 요청을 만들 수 있는 utility 클래스가 추가 되었습니다.|
	- 결제 화면에서 백버튼 이벤트시 발생하던 문제가 해결됐습니다
	

**권고 사항**
> 1. 인앱결제 라이브러리의 api version 이 3 으로 변경 되었습니다.이전 api version 을 사용하지 않도록 확인 부탁 드립니다.
> 2. 더 많은 히스토리를 보시려면 [History](#history)를 클릭하세요.


# ONE스토어 인앱결제란?

ONE스토어 인앱결제(이하 IAP)는 ONE스토어 이용자들이 앱 내에서 구입할 수 있는 별도 인앱상품을 구매하기 위한 인증 및 결제 시스템이다.

개발사 앱에 IAP 모듈을 적용하면 인앱상품 이용 권한 및 결제 요청 시 ONE스토어 서비스 앱에서 해당 상품을 확인하여 결제를 수행한다. 또한 ONE스토어 앱를 통해 인앱상품을 관리하고 결제 내역을 확인할 수 있다.

다음은 네이버 앱스토어 인앱결제의 서비스 구조를 나타낸 것이다.

![enter image description here](https://lh3.googleusercontent.com/-3cXqpbmAXrI/V4Sxzil98qI/AAAAAAAAe5A/E7b5TIV55WIKkduLAP8qWBYTtnBmie_4gCKgB/s0/iapOverview.png "iapOverview.png")

IAP 모듈은 IAP SDK(In-App Purchase Software Development Kit)라는 java 개발 라이브러리 형태로 제공된다. 개발사 앱에 SDK를 적용한 후 인앱결제 관련 함수를 호출하면 IAP서버로 요청이 전달된다. IAP 서버는 구매 요청에 대한 결과를 JSON 형태의 응답 데이터를 생성하여 개발자 앱으로 전송한다. 


# 권장 개발 환경

안드로이드용 애플리케이션에 IAP SDK를 적용하려면 다음과 같은 개발 환경이 필요하다.

* Android 2.3 이상 버전(API 버전 9 이상)
* [Java SDK 1.6 버전](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
* [Android studio 2.0 이상 버전](https://developer.android.com/studio/index.html)

>* Eclipse 에서는 아래 개발환경을 권장합니다.
	* [Eclipse IDE for Java Developers](http://www.eclipse.org/downloads)
	* [ADT Plug-in for Eclipse 15 버전 이상](http://developer.android.com/sdk/eclipse-adt.html)


