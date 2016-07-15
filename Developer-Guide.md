[toc]

# 사전 준비


## SDK 다운로드  

IAP SDK 라이브러리와 샘플 코드, 가이드 문서는 아래에서 다운로드할 수 있다. 

> * [ONE스토어 개발자센터](http://dev.onestore.co.kr/) > Support > 인앱결제 개발하기 > 다운로드 
* [ONE스토어 깃허브](https://github.com/ONE-store/inapp-sdk)

IAP 라이브러리는 서비스 정책의 변경, 기능의 추가 또는 버그 패치를 목적으로 비 정기적으로 업데이트될 수 있다. IAP 라이브러리가 업데이트되면 ONE스토어 개발자센터에 공지사항으로 안내 되고, ONE스토어 개발자센터에 등록한 개발자들에게 e-mail 을 통해 공지한다.

Application을 개발하는 시점에 ONE스토어 개발자센터에 등록되어 있는 최신의 라이브러리를 사용 하여 개발해야 한다. 그렇지 않으면, Application 내에서의 In-App Product 구매가 비정상적으로 동작할 수 있고, ONE스토어 개발자센터에 Application 등록이 불가할 수 있다.


## 인앱 상품 등록

In-App Purchase 를 사용하기 위해서는 상품의 `AID`와 `인앱상품ID`가 반드시 필요하며, 따라서 사전에 개발자센터에 판매할 상품과 In-App 상품을 등록해야 한다. 

> 상품ID만 발급하면 되므로 APK파일을 미리 업로드 할 필요는 없다.

ONE스토어 결제는 구글 IAB와 달리 인앱상품 Type 을 미리 구분해야 하며 개발사가 직접 consume 처리 개념이 따로 없다. 인앱상품의 종류는 아래와 같다.

* 소멸성 상품: 상시 재구매/반복구매가 가능한 상품타입, 구글과 달리 구매한 상품을 소모시키지 않아도 반복 재구매가 가능함. 
* 영구성 상품: 한 번 구매한 뒤 재구매가 불가능한 상품 타입
* 기간제 상품: 한 번 구매한 뒤 특정 기간 동안 재구매가 불가능한 상품 타입 (잔여기간은 SDK에서 query로 확인 가능함)
* 월자동결제 상품: 최대 1년까지 매월 일정 금액이 자동결제가 되는 상품타입 (월정액 해지는 SDK에서 query로 상태변경 가능) 


### 등록 방법

인앱상품을 등록은 일괄등록과 개별등록 2가지 방법이 있다.

#### 인앱 상품 일괄 등록하기
 
 구글 플레이 개발자 콘솔, 네이버 앱스토어 개발자센터 등에서 다운로드 받은 인앱상품 목록(CSV)를 간단한 편집 후 한번에 등록할 수 있다.  

> 1. 타사 개발자콘솔에서 인앱 상품 목록을 csv 로 다운로드 
1. ONE스토어 개발자센터 업로드 양식 다운로드 
	* 또는 [링크 클릭](http://dev.onestore.co.kr/devpoc/reference/attach/inapp-excel-sample-kr.xlsx/TstoreDevCenter/FAQ_googlePlay2ONEstore) 
1. 타사에서 받은 CSV파일을 양식에 복사/붙여넣기
1. 완성된 양식 파일(xls)를 ONE스토어 개발자센터에 업로드
1. 등록된 인앱상품을 확인하여 `AID`와 `product_id`를 확인한다.


![enter image description here](https://lh3.googleusercontent.com/-nq-lYbEzUJg/V4SciGV2nJI/AAAAAAAAe28/ptO9Wuomts0xFkEI3POzv32TXzhSuhZGwCKgB/s0/uploadIAPlist.png "uploadIAPlist.png")

#### 인앱 상품 개별 등록하기 
*  ONE스토어 개발자센터에 로그인 한 후 Apps 메뉴에 들어가서 상품등록 버튼을 누른 후 상품을 등록한다.

![enter image description here](https://lh3.googleusercontent.com/ZsCJTDxDAtsAnvH_4PB_I47W9PjyAUG7UXmkInEyYdoBmgJFqQNfoCaNaHFUB-1H0eOFGw7v=s0 "addNewIAP-1.png")

* [상품현황]()페이지에서 등록한 Application을 선택하면 해당 AID를 확인할 수 있다.

![enter image description here](https://lh3.googleusercontent.com/uwng3QB_8zC7KpRGkhVroi3lIhuxzzDwaqqAZpQ5vEVJ4c7rENkUuE8ycliLs9GpTnakBrws=s0 "addNewIAP-2.png")

* [In-App상품 정보]()에서 를 통합 개발자센터에 등록한다.
 * 등록한 어플리케이션을 선택하고, In-App 정보 메뉴를 선택한다.
 * 만약 정산정보가 등록되어있지 않은 경우 정산정보를 등록하여야 한다.

![enter image description here](https://lh3.googleusercontent.com/UI7QQk2BgNZuq2heR6E5CKSTve1mGJGISldLPYlmLMrTI9G89GvvyPGhU3OP1TZd-rNhmenN=s0 "addNewIAP-3.png")

* 상품등록을 클릭하여 어플리케이션에서 판매할 상품 정보를 등록한다.
 * 상품제목은 판매할 상품의 제목을 입력하고, 해당 상품의 종류를 선택하여 입력한다.
 * 인앱 상품경로는 추후 통합 개발자센터 검증시 이용되는 정보이므로 해당 상품이 위치한 경로를 입력한다.
 * 상품가격은 부가세 포함 금액을 입력한다.
 * 모든 입력이 완료되었으면 저장 버튼을 클릭한다.

![enter image description here](https://lh3.googleusercontent.com/ZyMhkXsZQqIwmYcsFeijrBodPSgNloYqR1k7G86Yn0ufY3eAeoFhBg7zDAmSRRiIRti7XLHG=s0 "addNewIAP-4.png")

* 등록된 인앱상품을 확인하여 `AID`와 `product_id`를 확인한다.

## ONE스토어 및 서비스 앱 다운로드
ONE스토어 IAP 4버전은 사용자의 단말기에 최신 버전의 ONE스토어 앱과 서비스모듈이 설치되어 있어야 정상적으로 동작한다. 

ONE스토어 앱을 실행하면 자동으로 서비스 모듈을 다운로드한다. 


# 인앱결제 구현

IAP SDK는 애플리케이션에서 ONE스토어 IAP를 사용할 수 있도록 지원하는 개발 도구로서 Android용 Java 라이브러리 형태로 제공되며 아래와 같은 구조로 되어 있다.

```java
Onestore_IAP_API
L release
	L libs
	L iap-plugin-[version].jar
L sample
L license.txt
```


# IAP SDK 적용

IAP SDK에 포함되어 있는 `iap-plugin-[version].jar` 를 Application Project에 적용한다. IAP SDK는 4개의 Java 클래스(또는 인터페이스)들을 제공하며 API의 요청 결과를 이벤트 리스너를 통해서 전달받는 비동기 방식을 사용하고 있다. 

IAP Plugin 객체를 얻은 후, In-App 상품 구매 요청 호출/응답 결과에 따라 적합한 처리는 개발자가 Application 내부에 정의하여 구현해야 한다. 
> 자세한 함수 및 메서드 설명과 샘플 코드는 [레퍼런스]()를 참조한다.


|컴포넌트 |설명 |API 버전|
|-----|-----|-----|
|IapPlugin |IAP 서버와의 상호작용을 위한 기본 IAP Plugin 클래스 |1|
|RequestCallback |요청 결과를 받기 위한 콜백 인터페이스 |1|
|IapResponse |응답 데이터 인터페이스 |1|
|IapWeb |구매를 위한 WebView 생성과 구매 처리를 위한 로직이 구현된 클래스 |1|

com.skplanet.dodo 패키지


## <span id= id="androidmanifest"> AndroidManifest.xml 설정</span>


IAP 모듈이 정상 동작하기 위해 `AndroidManifest.xml` 파일에 `IAP 버전 정보`와 `런타임 퍼미션`을 반드시 설정되어야 한다. 아래의 내용이 설정되지 않으면, 정상적인 동작이 어려울 뿐만 아니라 Application의 상품 등록이 실패할 수 있다. 

### <span id="permission"> Permission 설정 </span>

다음은 In-App Purchase 라이브러리에서 필요로 하는 권한을 나열한 것이다. 정상적인 In-App Purchase 서비스를 이용하기 위해서는 아래에 나열된 5개의 권한을 설정해야 하며, targetSDK를 23(6.0) 이상으로 설정하는 경우에는 Runtime Permission 을 사용자가 설정할 수 있으므로 해당 권한들을 요청하고 획득하는 로직을 구현해야 합니다. 
>  상세 내용은 [FAQ]() 를 참고하시기 바랍니다.

|권한|획득 로직|
|-----|-----|
|android.permission.INTERNET |앱 설치시 권한 획득|
| android.permission.ACCESS_NETWORK_STATE| 앱 설치시 권한 획득|
| android.permission.ACCESS_WIFI_STATE|앱 설치시 권한 획득|
| android.permission.READ_PHONE_STATE |권한 체크 및 확인 필요|
| android.permission.RECEIVE_SMS|권한 체크 및 확인 필요|



### iap:api_version 설정 
 
In-App Purchase 라이브러리를 사용하는 Application은 반드시 나열된 meta-data를 모두 설정 해야 한다.
> 상세 내용은 [레퍼런스]()를 확인한다.

```xml
<application ...... >
   <meta-data
      android:name="iap:api_version" 
      android:value="3" />

```
### 모바일 웹 구매 화면(Activity) 선언 

모바일 웹 구매 Activity 는 로케일, 화면 전환 설정(configuration) 변환을 감지해야 하므로 AndroidManifest.xml에 설정하는 아래 나열된 configuration 항목을 설정해야 한다.

```xml
<activity
android:name="com.skplanet.dodo.IapWeb"
android:configChanges="orientation|screenSize|keyboardHidden|locale|LayoutDirection"
android:excludeFromRecents="true"
android:windowSoftInputMode="stateHidden" />
```
> targetSdkVersion 14 이하에서는 아래와 같이 작업한다. 
```xml
<activity
android:name="com.skplanet.dodo.IapWeb"
android:configChanges="orientation|keyboardHidden|locale|LayoutDirection"
android:excludeFromRecents="true"
android:windowSoftInputMode="stateHidden" />
```

### 샘플
> AndroidManifest.xml 샘플 및 상세내용은 [샘플코드]()를 참고한다. 


## IAP 구현 방법

IAP를 개발하는 형태는 Application 내에서 구매한 In-App Product를 사용하기 위한 권한을 얻는 방식에 따라 Built-in Model 과 Server Model로 구분할 수 있다.

### Built-in Model

Application 내에 In-App Product가 내장되어 있고, 결제가 완료되면 Application내에서 구매한 In-App Product의 사용 잠금을 해제하는 방식이다. 

본 방식은 Application Server와의 접속 없이 Smart Phone에 설치된 Application에서 단독으로 In-App Product를 즉시 제공하고자 할 경우에 사용된다.

![enter image description here](https://lh3.googleusercontent.com/VrtIMYLeKmad22GZ0yBBLcDA2p5kEQsDm-deeAK3kAF8FlrBoJctud-4Zjbi_t1E9hsO3V4W=s0 "Built-in Model.png")

**Flow**
> 1.  Application은 IAP API를 호출하여 결제 요청한다.
1.  IAP Plug-in은 IAP Server에 결제 요청을 송신하고 IAP Server는 결제 요청 처리 후 결제 결과를 전달한다.
1. IAP Plug-in 은 결제 결과를 Application에게 전달한다.
1.  구매한 In-App Product의 사용을 승인한다.
>> [강력 권고 흐름(Flow)]
>3-1, 3-2 애플리케이션은 결제 결과 수신 후, IAP 서버에 [구매 재확인 요청]() 후 In-App Product의 사용을 승인한다.

### Server Model

In-App Product의 결제 완료 후, Application에서 개발사의  Application Server로 접속하여 In-App Product에 대한 사용 권한을 요청하고 허가를 받거나 해당 상품을 다운로드 할 필요성이 있을 때 사용하는 방식이다. 

ONE스토어에서는 Application Server에서 사용 권한 확인을 위해 실시간으로 IAP Server에 구매 이력 조회를 할 수 있도록 [구매이력 조회 Interface](Tools_IAP#HAD6CB9E4C774B825C870D68CInterface)를 제공한다. 

![enter image description here](https://lh3.googleusercontent.com/t-20KLVODEpobQE1e6KYFozl9V6ewxrhQyGsUqg4TUKZyRoEA7DS0BcgujEaXwEDhmMOX4sv=s0 "Server Model.png")

**Flow**
> 1.  Application은 IAP API를 호출하여 결제 요청한다.
1.  IAP Plug-in은 IAP Server에 결제 요청을 송신하고 IAP Server는 결제 요청 처리 후 결제 결과를 전달한다.
1.  IAP Plug-in 은 결제 결과를 Application에게 전달한다.
1.  Application은 Application Server에 구매한 In-App Product의 권한 확인을 요청한다.
1. Application Server에서 사용 권한을 확인한다.
1. Application Server의 권한 확인 결과에 따라 In-App Product의 사용을 승인한다.
>> [강력 권고 흐름(Flow)]
5-1 Application Server는 IAP 서버에 구매 재확인 요청 후 In-App Product의 사용을 승인한다.

## 함수 및 메서드 

자세한 함수 및 메서드 설명과 샘플 코드는 [레퍼런스]()를 참조한다.

* 초기화 : ONE스토어 연동 및 초기값 설정
`IapPlugin.getPlugin` 

* 상품 정보 조회

```java
public native Bundle sendCommandRequest(String json, RequestCallback cb)

// json 양식

{
	"method" : "request_product_info",
	"param" : {
		"appid" : "OA12345678",
		"product_id" : [] }
}

``` 

* 결제 요청

```java

public Bundle sendPaymentRequest(String param, RequestCallback cb)

//param 양식 
{
appid=OA12345678&
product_id=000000012&
product_name=회복물약500&
tid=tx20160712_0000000012
}

```
* 단일/다중 구매 정보 조회

```java
public native Bundle sendCommandRequest(String json, RequestCallback cb)

// 단일 상품 조회 json 양식
{
	"method" : "request_product_info",
	"param" : {
		"appid" : "[필수값]",
		"product_id" : [필수값] 
	}
}

// 다중 상품 조회 양식
{
	"method" : "request_purchase_history", 
	"param" : {
		"appid" : "[필수값]",
		"product_id" : [
			"[필수값1]", 
			"[필수값2]"
			] 
	}
}
```
## 에러 로그

```java
public void onError(String requestid, String errcode, String errmsg)
```

RequestCallback 인터페이스의 `onError()` 메서드로 에러 코드와 에러 메시지가 전달된다. 

> onError 에러 코드, 메시지 정의는 [레퍼런스]()를 참고한다.
 - requestid 요청 아이디
- errcode 실패 코드
- errmsg 실패 메시지


# 인앱결제 테스트

Application에 In-App SDK 적용이 완료되었으면 검증을 요청하기 전에 반드시 Self Test 과정을 거쳐야한다.
정상적인 테스트 결과로 생성된 과금 로그와 구매 내역이 있어야 개발자센터에서의 검수 절차를 거쳐 상품 판매를 개시할 수 있다.


## Test 단말 등록

[상품현황]페이지에서 [In-App]탭을 선택하여 [테스트]버튼을 클릭한다.

![enter image description here](https://lh3.googleusercontent.com/I67of8sFK6kq3TmzQLDc92g7IP36OybDwSag5cSc7XbpQX4ywYkVAfwwSmJSWocaBWtZ2Yxx=s0 "Tools_IAP-0.png")

[테스트]버튼을 클릭하면, 아래와 같은 Self Test Pop-up 창이 나타난다. [테스트단말]탭에서 테스트에 사용할 단말들의 MDN과 시험용 T stroe Cash 등을 등록한다. 테스트 단말에 등록된 테스트번호를 사용해야 테스트가 가능하다.

![enter image description here](https://lh3.googleusercontent.com/bMH5qmao5tTsONg2vaZIlXLnvRl7AbX2okHwx3O-75vbAKEdgD2A7-hv-Xl5_0dRQ8G-9TVa=s0 "Tools_IAP-1.png")

> **selfTest 강제 설정** 
> 
selfTest 를 하기 어려운 해외개발사 또는 ONE스토어 미지원 단말기를 사용하는 분들은 "IAP Setting App" 을 사용하시면 정상적으로 테스트를 할 수 있습니다. 위의 APP을 다운받고 아래 설명에 따라서 설정을 하기시 바랍니다. 
>
<a class="c_btn" id="MDMsetting" style="color:#ffebee;"> [IAP설정 앱 다운로드](http://dev.onestore.co.kr/devpoc/reference/attach/iap_mdn_setting.apk/TstoreDevCenter/Tools_IAP")</a>
>
>>1. "Enable Setting" 을 체크하세요.
2. "통신사(Carrier)"를 설정하고 "핸드폰번호(MDN)"를 입력하세요.
3. "Save" 버튼을 눌러서 설정을 저장하세요. 
4. "Setup State"에 "Foreign dev mode" 를 "true"로 설정하세요. 
5. 설정 앱을 끄고, 앱을 테스트 하세요.

## 인앱상품 테스트 설정

Self Test Pop-Up 창의 [상품별 설정] 탭에서는 테스트하고자 하는 Application의 In-App Product 리스트가 표로 나타난다. 리스트에서 시험하고자 하는 임의의 In-App Product를 선택하여 개별 In-App Product 시험 환경 설정 페이지로 이동한다. 이동 방법은 인앱 상품의 제목을 선택하여 클릭하면 된다.

![enter image description here](https://lh3.googleusercontent.com/3wS09mqbDeONT9-VVc_E25CubpX2OiY4lXvYe08QT5zXJ_YQqcTm1p41wIpqDNkKov68kUnY=s0 "Tools_IAP-2.png")

In-App Product 시험 환경 설정 페이지에서는 다양한 결제 상황을 선택하면서 시험해 볼 수 있다. [결과설정]에 제시된 값들 중 하나를 선택하여 [저장] 버튼을 누르면 앞서의 In-App Product 목록 화면으로 이동한다.

[결과설정]에서 "정상"을 선택했을 때만 과금이 이루어지고, 나머지 값을 선택하면 과금이 이루어 지지 않아야 한다.

![enter image description here](https://lh3.googleusercontent.com/dBFBfFTMLXeWsNDYeIWWIaCUkha0VHlr9LUVEnStxpVxcIWvA9wdfzYQmiBFgp0NMivgIMhw=s0 "Tools_IAP-3.png")

## 테스트 진행

개발 완료한 Application을 실행한 뒤 결과설정을 완료한 In-App상품을 구매하여 테스트한다.  결제가 성공하면 해당 In-App상품의 테스트 결과가 아래와 같이 Y로 변경된다.

![enter image description here](https://lh3.googleusercontent.com/RugIQ6__jI9BaeF8LkyY4qRHaKfBT5dztPkTyzCt48q0yk4QEWMVpUBjp0mglV0z-ux3A2e7=s0 "Tools_IAP-4.png")

## 과금 조회

Self Test Pop-up 창의 [과금 로그 조회] 탭에서는 이전 단계에서 설정한 시험 환경에 맞추어 시험한 결과를 확인한다.
[결과설정 과금결과]열에는 이전 단계에서 설정한 "결과설정" 값과 과금의 정상 여부가 "성공" 또는 "실패"로 표시된다. 

![enter image description here](https://lh3.googleusercontent.com/miaeYxOiSwAS5qETbil6DokRonWHi2OjL-OJX8JA7DTqlZFd03-tTKiAJ6bsj-sV1-7HnX24=s0 "Tools_IAP-5.png")

과금 결과가 "실패"인 과금 로그를 선택하면 아래와 같이 과금 로그 상세 페이지로 바뀌면서, 실패 원인에 대한 설명을 볼 수 있다.

![enter image description here](https://lh3.googleusercontent.com/avW1XXg25JTP59QoYmW_Ae35RPGZMwtxXAMkGH2FzOdeuETpqPkzAHsTvtG8jmA0Sgh5h_mx=s0 "Tools_IAP-6.png")


# 검증 요청 

IAP 상품은 ONE개발자센터의 App 검증을 통해서 상용 결제 테스트를 완료해야만 배포 및 판매가 가능하다. Self Test가 완료되면, 개발자는 Application에 적용된 **개발용 서버 세팅을 상용 서버 세팅으로 변경**하여 빌드한 다음 검증을 요청한다. 

> 인앱 상품의 테스트 결과가 `Y`가 아닌 상품이  하나라도 있으면 검증 요청 버튼이 활성화 되지 않는다. 
> > 보다 상세한 내용은 [상품 등록 가이드]() 를 참고

```java
@Override
public void onAttach(Activity activity) {
	super.onAttach(activity);
	mPlugin = IapPlugin.getPlugin(activity, "release");
}
```

# 인앱결제 환불


이용자가 구매한 인앱상품에 대해서 아이템 미지급 등의 이유로 구매취소를 요청할 경우, 취소 절차는 다음과 같다.

1. 이용자가 개발사 또는 ONE스토어 고객센터에 구매취소 요청
1. 개발사가 개발자센터에서 결제이력 확인 후 구매취소 요청
1. ONE스토어 담당부서에서 확인 후 구매취소 처리 


> 고객의 구매이력을 확일할 수 있는 방법은 아래와 같다.  
> 
1. 개발자센터 > 고객지원 > TxID 구매이력 관리
2. 개발자센터 > 직접 문의하기 > 고객VOC > 상세보기(팝업)

보다 상세한 내용은 [고객관리]()가이드를 참고한다. 

