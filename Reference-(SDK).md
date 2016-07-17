# <span id="Terminology">용어정리</span>

|필수 용어|설명|
|-----|-----|
|AID|Application ID의 줄임말로, 통합 개발자센터에 Application을 등록하면 그 Application에 발급되는 고유한 ID 값이다.|
|PID|Product ID의 줄임말로, 등록한 Application에서 판매할 In-App상품을 추가하면 발급되는 고유한 In-App상품 ID 값이다.|
|MDN|Mobile Device Number의 줄임말로, 휴대전화 번호를 의미한다.|
|TID|TID 는 IAP API 를 이용해 생성하지 않고 App 내에서 자체적으로 생성 해야 하며 TID 조회 API 를 사용할 경우, Uniqueness 를 보장해야 한다.|
|TxID|IAP에서 생성하여 전자영수증과 함께 전달되는 식별자|


> 필수 용어 외 IAP 개발관련 주요 용어는 '[FAQ > 용어정의](http://dev.onestore.co.kr/devpoc/reference/view/FAQ_Terminology)'를 참고하시기 바랍니다.




# AndroidManifest.xml 설정 

* In-app Purchase 라이브러리 메타데이터 목록

|Name|Value type|Description|
|------|------|------|
|iap:api_version|Integer|In-App Purchase API Version|

> In-App Purchase 서비스에서 제공되는 API 레벨을 의미하며 정수 타입의 값을 가진다.

* SDK API Version 안내

|SDK version|API version|Description|Note|
|------|------|------|------|
|14.01.00 미만 | 1 ||Legacy|
|14.01.01 | 2 | Android 5.0 Lollipop 대응 버전|Legacy|
|15.01.00 | 3 | Android 6.0 Marshmallow 대응 버전|업데이트 가능|

In-app Purchase 라이브러리 SDK 메타데이터 목록

# <span id="InAppProductTypes"> In-App Product (인앱 상품)의 종류 </span>

통합 개발자센터 IAP 내에서 판매할 수 있는 In-App Product(인앱 상품)의 유형은 건당 상품, 기간 상품, 정식판 전환 상품 등이 있으며, Application 기획 단계에서 Application이 제공하고자 하는 서비스의 특성을 고려하여 적합한 In-App Product의 유형을 선택해야 한다.

## 건당 상품 
구매 후 사용할 수 있는 상품을 건당 상품이라고 하며, 구매한 상품의 영구 유지 여부에 따라 영구성 상품과 소멸성 상품으로 나뉜다. 

|구분 |설명|
|------|------|
|영구성 상품(non-consumable)|사용자가 한 번 구매하면 영구적으로 사용할 수 있는 상품 <br />단말 번호(MDN)를 기준으로 중복 구매가 불가능|
|소멸성 상품(consumable) |사용자가 사용할 수 있는 회수(혹은 개수)정보를 가지고 있는 상품<br /><br />예시적으로, 별100개, 물약 1000개 등으로 애플리케이션 내에서 해당 Item의 수량을 차감하면서 사용하는 상품 유형<br />중복 구매가 가능하며, 차감의 방법과 관리는 Application 혹은 Application Server에서자체적으로 처리해야 하며 통합 개발자센터 IAP에서는 관련 기능을 미 제공|


## 기간성 상품 

* 구매 후 지정된 기간 동안만 사용 가능한 상품을 기간성 상품이라 하며, 상품의 이용 기간에 따라 아래 표와 같이 나뉜다. 
* 해당 모든 상품은 단말 번호(MDN)를 기준으로 중복 구매가 불가능하다. 
* 단, 구매한 상품의 기간이 만료되는 경우 해당 상품을 다시 구매할 수 있다. 

|구분 |설명|
|-------|-------|
|일간 상품 (one-day-pass) |이용 가능한 기간이 구매한 시점부터 24시간인 상품|
|주간 상품 (one-week-pass) |이용 가능한 기간이 구매한 시점부터 7일(168시간)인 상품|
|월간 상품 (one-month-pass) |이용 가능한 기간이 구매한 시점부터 30일인 상품|
|월정액 상품 (auto-renewal-month) |매월 정기적으로 결제되는 상품<br /><br />사용자에 의해 해지 요청이 없는 한,1년 동안 월 단위로 자동으로 결제됨|


## 정식판 전환 상품 

무료로 배포되는 체험판 Application 내에서 In-App 결제를 하면, 유료의 정식판 Application으로 Lock 해제를 통해 전환할 수 있는 상품
> Legacy 상품 타입 입니다. 사용을 권하지 않습니다. 

# IAP SDK 레퍼런스

IAP SDK는 4개의 Java 클래스(또는 인터페이스)들을 제공한다.

|컴포넌트 |설명 |API 버전|
|-------|-------|-------|
|IapPlugin |IAP 서버와의 상호작용을 위한 기본 IAP Plugin 클래스 |1|
|RequestCallback |요청 결과를 받기 위한 콜백 인터페이스 |1|
|IapResponse |응답 데이터 인터페이스 |1|
|IapWeb |구매를 위한 WebView 생성과 구매 처리를 위한 로직이 구현된 클래스 |1|

[표] com.skplanet.dodo 패키지

## IapPlugin Class Methods

IapPlugin 는 인앱상품 결제 및 관련 처리를 하기 위해 다음과 같은 메서드를 제공한다.

|Methods|Description |Note|
|-----|-----|-----|
|getPlugin |초기화 ||
|sendPaymentRequest|결제 요청||
|sendCommendRequest|쿼리 요청|request_product_info<br />request_purchase_history<br />check_purchasability<br />change_product_properties <br />|
|exit|종료||

각 함수는 다음과 같은 항목으로 설명한다.

|column name|Description|
|-----|-----|
|Description |함수의 설명|
|Syntax|함수의 코드 Signature|
|Parameters|함수에 사용되는 파라미터 설명|
|Callback|응답 시 호출되는 메서드|

### getPlugin 
- - - 
**Description**

결제가 가능하도록 만들어주는 메서드로, 애플리케이션에서 결제를 사용하기 위해 필수로 호출해야 한다. 이 메서드를 호출하면 새로운 IapPlugin 객체를 생성하여 반환한다. 

호출시 필수 파라미터로 pluginmode 문자열을 넘겨줘야 한다. 넘겨주지 않을 경우 강제로 상용 서버(release) 모드로 셋팅된다.

> 한 번 생성된 IAP Plugin 객체는 변경이 불가능하다. 
> 따라서 상용/개발 서버 재설정이 필요한 경우 어플리케이션을 다시 빌드해야 한다.

**Syntax**

```java
public static final IapPlugin getPlugin(Context context, String pluginmode)

```

**Parameters**

_context_

- Android Context, 해당 context의 경우 안드로이드 어플리케이션의 Activity를 사용하므로 activity를 통해 초기화 한다.

_pluginmode_

- String, 상용/개발 서버 설정용 문자열

- development : 개발 서버
- release : 상용 서버


**Callback**
`IapPlugin Instance`


- - - 


### sendPaymentRequest 

- - - 

**Description**

결제를 요청한다. 

이 메서드를 통한 요청이 성공하면 모바일 웹 페이지가 열리며 페이지 내에서 구매 절차를 수행할 수 있다.  요청 메시지 형식은 HTTP Post 파라미터 구성을 따르며 응답 메시지는 JSON 포맷을 따른다. 
> 요청/응답 메시지 구성은 [아래]()에서 상세하게 설명한다.


**Syntax**

```java
public Bundle sendPaymentRequest(String param, RequestCallback cb)

```

**Parameters**

_param_

- http post, In-App Product 구매를 위한 HTTP Post 파라미터 포맷 문자열

_cb_

- 요청 처리 결과를 전달받기 위한 RequestCallback 인스턴스

> 상세 내용은 [sendPaymentRequest 결제처리 구현]()을 참고


**Callback**

> [RequestCallback Interface]()를 참고한다.

- - - 


### sendPaymentRequest 결제처리 구현

#### request  (http post)

* 구매 요청은 http post 파라미터로 전달된다. 
* 각 파라미터는 키-값(key=value) 쌍으로 간주하며 각 파라미터는 `&` 를 이용하여 구분한다. 
* 파라미터 간의 순서는 중요하지 않으며 동일한 이름의 파라미터를 중복해서 선언할 수 없다. 
* Application은 다음의 Syntax에 맞게 파라미터를 구성하여 요청 메소드를 호출해야 한다. 
* 필수 항목으로 표시된 key는 반드시 포함되어야 한다.


|Parameter|Type|Mandatory|Limit |sample|Description|	
|-----|-----|-----|-----|-----|-----|
|appid|String|M|10|appid=`OA12345678`|Application 아이디 (AID), 영문자 OA와 숫자를 포함한 10글자| 
|product_id|String|M|10|product_id=`0000000011`|인앱 상품ID, 10자리 숫자|
|product_name|String|O|50|product_name=`커스텀 인앱 상품명`|인앱 상품명|
|tid|String|O|100|tid=`20150301_purchase_1110112`|개발사 생성하는 ID값|
|bp_info|String|O|1024|`utm_source=onestore&utm_medium=iap&utm_campaign=20160325_promotion`|캠페인 통계 등을 위해서 개발사가 자유롭게 사용하는 태그|

> * `product_name` 은 한글은 50자, 영문은 100자까지 가능하나, 50자 이하를 권장함
* `tid`, `product_name`에서   쌍따옴표( ", double quotation ) 는 사용 불가 
* `tid` 에서 띄어쓰기 불가 


#### req Format

> 전체 내용은 [샘플코드]()를 참고

```http

appid=OA12345678&product_id=0000000011&product_name=커스텀 인앱 상품명&tid=20150301_purchase_1110112&utm_source=onestore&utm_medium=iap&utm_campaign=20160325_promotion

```

#### response  (json)

IAP 서버는 구매 요청에 대한 결과를 JSON 형태의 응답 데이터를 생성하여 전송한다. 구매 처리에 대한 응답 데이터 형식은 다음과 같다.

> 결과 및 에러코드는  [결과 코드 및 메시지]() 참조한다

|Parameter|Type|Mandatory|Limit |sample|Description|	
|-----|-----|-----|-----|-----|-----|
|api_version|String|M|1|4|IAP API버전|
|identifier|String|M|10|`1234567890`|요청 식별자|
|method|String|M|-|`purchase`|요청 메소드<br />구매 요청에 대한 메소드는 항상 `purchase` 임|
|result|Object|M|-||요청 메소드에 따른 결과 Object|
|code|String|M|4|`1000`|결과 코드 ([결과 코드 및 메시지]() 참조)|
|message|String|M|-|필수 파라미터가 부족합니다. 	|결과 코드에 따른 메시지|
|txid|String|O|40|`TSTOREXXXX_20160515102510XXXXXXXXXXXXXXX`|전자영수증 ID|
|receipt|String|O|최대 5kbyte|-|전자 영수증, 구매 유효성에 대한 사이닝값|
|count|Number|O|1|`1`|구매 성공 상품 수|
|tid|String|O|1024|`20150301_purchase_1110112`|개발사가 발급한 TID|
|product|Array|O|||상품 정보 Array|
|id|String|O|10|`0000000011` |인앱상품 ID|
|name|String|O|200|`커스텀 인앱 상품명`| 인앱	상품명 |
|kind|String|O|-|`consumable`<br /><br />- non-consumable: 영구성 건당상품<br />- consumable: 소멸성 건당상품<br />- one-day-pass: 일기간 상품<br />- one-week-pass: 주기간 상품<br />- one-month-pass: 월기간 상품|상품 종류|
|price|Number|O|6|`300000`|인앱상품 가격 	필수 (최대 30만)|

> 인앱 상품명은 request 시점에 전달한 값을 리턴함 (없으면 개발자센터 등록명 사용)
> `bp_info` 는 `json` 응답으로는 리턴하지 않음`??`


>**[통신사별 TXID 부여 Sample]**
>
|구분|양식|비고|
|-----|-----|-----|
|SKT|TSTOREXXXX_20150515102510XXXXXXXXXXXXXXX|TSTORE+4자리의 식별자|
|KT|KTXXXXXXXX_20150515102510XXXXXXXXXXXXXXX|KT+8자리의 식별자|
|LG|LGXXXXXXXX_20150515102510XXXXXXXXXXXXXXX|LG+8자리의 식별자|


#### Res Format
> 전체 내용은 [샘플코드]()를 참고

```json
{
	"api_version" : "(api version)", 
	"identifier" : "(request id)", 
	"method" : "purchase", 
	"result" : {
		"code" : "(result code)",
		"message" : "(result message)",
		"txid" : "(id)",
		"receipt" : "(encode receipt using Base64)", 
		"count" : "(count of product)",
		"product" : [ { "(product information)" } ]
		}
}

```

- - - 

### sendCommandRequest 

- - - 

**Description**

Application내에서 구매한 상품 목록 조회, 상세 조회, 상태 변경 등의 명령을 IAP Server에 요청하는 메서드이다. 요청과 응답의 메시지 형식은 JSON 포맷을 따른다.  

> 요청/응답 메시지 구성은 [아래]()에서 상세하게 설명한다.


**Syntax**

```java
public native Bundle sendCommandRequest(String json, RequestCallback cb)

```

**Parameters**

_json_ 

- In-App Product 구매를 위한 HTTP Post 파라미터 포맷 문자열 

_cb_ 

- 요청 처리 결과를 전달받기 위한 RequestCallback 인스턴스

> 상세 내용은 [sendCommandRequest 및  Query 처리 구현]()을 참고



**Callback**
  
> [RequestCallback Interface]()를 참고한다.

- - - 


### sendCommandRequest 및  Query 처리 구현

#### request  (json)

|Parameter|Type|Mandatory|Limit |sample|Description|	
|-----|-----|-----|-----|-----|-----|
|method 	|String 	|M|-|`request_purchase_history`|정의된 기능 메소드 이름|
|param 	|Object 	|M|-||메소드에서 요구되는 파라미터 정보|
|appid|String|M|10|`"appid" : "OA12345678",`|Application ID(AID)|
|product_id|Array|O|-|`"product_id" : ["0000000020", "0000000021"] }`| 인앱상품ID, Array로 복수 등록 가능|
|action|String|O|-|`cancel_subscription` 또는 `subtract_points`|`change_product_properties`메소드의 서브 액션|
|filter|Object|O|-|-|결과에 대한 filter 설정(타입, 종류, 날짜)|

**Method 종류**

|Method|Description|Req Parameters|
|-----|-----|-----|
|request_product_info 	|AID에 등록된 모든 인앱상품 정보 조회|appid|
|request_purchase_history 	|구매 이력 조회(단일, 다중, 모든 상품)|appid, product_id|
|check_purchasability 	|구매 가능한 상품 조회|appid, product_id |
|change_product_properties 	|구매한 상품 상태 변경 요청 	|appid, product_id, **action**|

> * action: cancel_subscription 	정액 가입 해지 요청 액션
* action: subtract_points 	가용 포인트 차감 요청 액션	


> **하위 호환용 method**
> 
> 아래 method는 구버전 IAP에서 사용한 규격으로 사용을 권장하지 않음
> 
> |Method|Description|Req Parameters|
|-----|-----|-----|
|auth_item	|구매한 단일/다중 상품 조회 요청|appid, product_id|
|whole_auth_item |구매한 모든 상품 조회 요청 	|appid|
|monthly_withdraw |월 정액 해지 요청 |appid, product_id|
|item_use |소멸성 상품 포인트 차감 요청 |appid, product_id|


#### Req Format
> 전체 내용은 [샘플코드]()를 참고

```json
{
	"method" : "(method name)", 
	"param" : {
		"appid" : "(application id)", 
		"product_id" : ["(product id)"], 
		"action" : "(sub action of method)" 
		}
}
```


#### response  (json)

> 결과 및 에러코드는  [결과 코드 및 메시지]() 참조한다

|Parameter|Type|Mandatory|Limit |sample|Description|	
|-----|-----|-----|-----|-----|-----|
|api_version |String |M|1|`4`|IAP API 버전|
|identifier|String|M|10|`1234567890`|요청 식별자|
|method|String|M|-|`request_product_info`|요청 메소드|
|result|Object|M|-||요청 메소드에 따른 결과 Object|
|code|String|M|4|`0000`|결과 코드|
|message|String|M|-|아이템 조회에 성공하였습니다. |결과 코드에 따른 메시지|
|count|Number|O|1|`3`|조회에 성공한 상품갯수|
|product|Array|O|||상품 정보 Array|
|appid|String|O|10|`OA00012345`|AID|
|id|String|M|10|`0000000020` |인앱상품 ID|
|name|String|O|200|`커스텀 상품명` |인앱 상품명|
|type|String|O|-|one-time: 건당상품<br />subscription: 기간상품<br /> entitlement: 정식판 전환 상품<br />auto-renewal-month: 월정액 상품|상품 타입|
|kind|String|O|-|non-consumable: 영구성 상품<br />consumable: 소멸성 상품<br />one-day-pass: 일기간 상품<br />one-week-pass: 주기간 상품<br />one-month-pass: 월기간 상품|상품 종류|
|validity|Number|O|-|영구성 상품: `1` (유효)<br />기간제 상품: `7` (7일 남음)<br />월정액 상품: `365` (1년 남음)|영구성 상품의 유효성 또는<br /><br /> 기간제 상품의 사용 가능한 일수|
|price|Number|O|6|`300000`|상품 가격 (최대 30만원)|
|startDate|String|O|14|`20160714104950`<br />(Format: YYYYMMDDhhmmss)|상품 구매일 |
|endDate|String|O|14|`20170714104950`|상품 종료일 <br />(기간제 혹은 정액제 상품의 만료 날짜를 의미)|
|purchasability|Boolean|O|-|`true` / `false`|상품 구매 가능 여부 |
|status|Object|O|-|특정 메소드 응답일 경우 status 필드 필수 포함|request_purchase_history<br />change_product_properties<br /><br />- - - <br />auth_item<br />item_use<br />monthly_withdraw
|code|String|M|4|`PH00`|(Hex)결과 코드|
|message|String|M|-|`아이템 인증에 성공하였습니다.`|결과 메시지 |



> **주의사항**
> 
- 월정액 상품[auto-renewal-month] 인 경우 사용 가능한 일수로 사용하지 말아야 하며 endDate 기준으로 Application 에서 확인후 사용한다.
- `status` 는 아래 메소드 응답일 경우에만 필수로 결과코드와 메시지를 리턴한다.
	- request_purchase_history
	- change_product_properties<br /><br />
	- auth_item
	- item_use
	- monthly_withdraw

#### Res Format
> 전체 내용은 [샘플코드]()를 참고

**응답 데이터 기본 형식**

```json
{
	"api_version" : "(api version)", 
	"identifier" : "(request id)", 
	"method" : "purchase", 
	"result" : { 
		"code" : "(result code)", 
		"message" : "(result message)" 
   }
}

```

**조회성 qurey의 응답 데이터 형식**
조회성 커맨드 요청일 경우 응답 데이터 result 필드 안에 product 필드가 포함되며 product 필드 안에 포함되는 필드 정보는 각 기능 메소드 별로 상이하다

```json
{
	"api_version" : "(api version)", 
	"identifier" : "(request id)", 
	"method" : "purchase", 
	"result" : {
		"code" : "(result code)",
		"message" : "(result message)",
		"count" : "(count of product)",
		"product" : [ { "(product information)" } ] 
	}
} 
 
```

## RequestCallback Interface

IapPlugin의 `sendCommandRequest`, `sendPaymentRequest` 호출을 통한 요청 처리 결과를 받기 위한 `Callback` 인터페이스이다. 

요청 메서드 호출 시, 구현된 RequestCallback 인스턴스를 파라미터로 전달함으로 콜백이 설정되며 요청 처리 실패, 성공에 따라 해당하는 인터페이스 메서드가 호출 된다.

RequestCallback 은 아래와 같은 메서드를 제공한다.

|Methods|Description|
|------|------|
|onError|요청 처리 중 실패하면 호출되는 콜백 함수|
|onResponse|정상적으로 요청 처리결과를 응답 받은 경우 호출되는 콜백 함수|



### onError

- - - 

**Description**

요청 처리 중 실패하면 호출되는 콜백

> onError 에러 코드, 메시지 정의는 [아래 항목을 참고]()한다.


**Syntax**

```java
public void onError(String requestid, String errcode, String errmsg)

```

**Parameters**

- requestid 요청 아이디
- errcode 실패 코드
- errmsg 실패 메시지


**Callback**
  
없음

- - - 

### onResponse

- - - 

**Description**

 정상적으로 요청 처리결과를 응답 받은 경우 호출되는 콜백
 
> onResponse 결과 코드, 메시지 정의는 [아래 항목을 참고]()한다.


**Syntax**

```java
public void onResponse(IapResponse response)

```

**Parameters**

response
[IapResponse]() 구현한 응답 데이터 인스턴스로 목록은 아래와 같다. 

|Methods|Descreption|
|------|------|
|getContentLength|응답 데이터 길이를 반환한다.|
|getContent|응답 데이터를 InputStream로 반환한다.|
|getContentToString|응답 데이터를 String으로 반환한다. |
|getContentEncoding|문자 데이터 인코딩 타입을 반환한다|


**Callback**
  
없음

- - - 

## IapResponse Interface

서버 응답 데이터에 대한 인터페이스로 메서드 목록은 아래와 같다. 

|Methods|Descreption|
|------|------|
|getContentLength|응답 데이터 길이를 반환한다.|
|getContent|응답 데이터를 InputStream로 반환한다.|
|getContentToString|응답 데이터를 String으로 반환한다. |
|getContentEncoding|문자 데이터 인코딩 타입을 반환한다|

> 전체 내용은 [샘플코드]()를 참고한다.


### getContentLength

- - - 

**Description**

응답 데이터 길이를 반환한다.
 

**Syntax**

```java
long getContentLength())

```

**Parameters**
없음


**Callback**
  
응답 데이터 길이

- - - 

### getContent

- - - 

**Description**

응답 데이터를 InputStream로 반환한다.
 

**Syntax**

```java
InputStream getContent() throws IOException 

```

**Parameters**
없음


**Callback**
  
InputStream

- - - 

### getContentToString
- - - 
**Description**

응답 데이터를 String으로 반환한다. 문자열은 getContentEncoding 반환되는 인코딩 방식으로 변환된다. (기본 인코딩 방식은 utf-8 이 사용된다.) 

**Syntax**

```java
String getContentToString()

```

**Parameters**
없음


**Callback**
  
String

- - - 

### getContentEncoding
- - - 
**Description**

문자 데이터 인코딩 타입을 반환한다. (기본 인코딩 방식은 utf-8이 사용된다.)


**Syntax**

```java
String getContentEncoding()

```

**Parameters**
없음


**Callback**
  
String
- - - 


# 오류 코드 및 메시지

## 요청 메소드 반환 Bundle 결과 코드 및 메시지

|결과 코드|결과 메시지|비고|
|-----|-----|-----|
|0   |Request success| |요청 성공|
|-1  |Request failed : Internal error     |라이브러리 내부 에러 발생|
|-2  |Request failed : Please add IapWeb activity in AndroidManifest.xml | IapWeb 액티비티 설정이 잘못된 경우 발생|
|-3  |Request failed : Please add meta-data in Androidmanifest.xml    |라이브러리에서 정의한 meta-data 설정이 누락된 경우 발생|
|-4  |Request failed : Network is unavailable please configure the network first  |네트워크가 비활성 상태일 경우 발생|
|-5  |Request failed : Validation error   |Payment/Command 요청 데이터가 규격과 맞지 않을 경우 발생|
|-6  |Request failed : Please check essential permissions in AndroidManifest.xml  |라이브러리에서 요구하는 퍼미션 설정이 누락된 경우 발생|

## onError 에러 코드 및 메시지

에러 발생 시 호출되는 RequestCallback.onError 콜백 파라미터로 전달되는 에러 코드 및 메시지 정의이다.

|에러 코드   |에러 메시지  |비고|
|-----|-----|-----|
|-1|Request failed : Internal error|   라이브러리 내부 오류 발생
-100|  Webview 관련 에러 (네트워크 오류 등)| 웹뷰 관련 에러 발생
-101  |User has requested the cancellation of the operation  |구매 요청 중 사용자가 명 시적으로 취소한 경우 발생

## onResponse 결과 코드 및 메시지

IAP 서버로부터 전달되는 결과 코드 및 메시지 정의이다.

**성공** 

|결과 코드|결과 메시지|비고|
|-----|-----|-----|
|0000|아이템 조회에 성공하였습니다.request_product_info|
|0000|아이템 인증 요청에 성공하였습니다.|request_purchase_history|
|0000|구매 가능 여부 확인 요청에 성공하였습니다.|check_purchasability|
|0000|월별 자동결제 상품 해지 요청이 정상처리 되었습니다.|change_product_properties - cancel_subscription|
|0000|아이템 차감 요청에 성공하였습니다.|change_product_properties - subtract_points|

**유효성 에러코드**

|결과 코드|결과 메시지|
|-----|-----|
|1000|필수 파라미터가 부족합니다.|
|1001|정의되지 않은 요청입니다.|
|1002|필수 파라미터 APPID 없습니다.|
|1003|필수 파라미터 PRODUCTID 없습니다.|
|1004|필수 파라미터 API_VERSION 없습니다.|   
|1005|필수 파라미터 IDENTIFIER 없습니다.|
|1006|필수 파라미터 MDN 없습니다.|
|1007|필수 파라미터 CARRIER 없습니다.|
|1008|필수 파라미터 NETWORK_TYPE 없습니다.|
|1009|필수 파라미터 UACD 없습니다.|
|1010|필수 파라미터 IMEI 없습니다.|
|1011|필수 파라미터 PARAM ACTION 없습니다.|
|1012|필수 파라미터 MODEL 없음|
|1013|Filter req_date의 길이가 유효하지 않습니다.|
|1014|Filter req_date 데이터가 유효하지 않습니다.|
|1015|Filter product_price의 길이가 유효하지 않습니다.|
|1016|Filter product_price 데이터가 유효하지 않습니다.|
|1017|요청 JSON 포맷이 유효하지 않습니다.|
|1027|필수 파라미터 T-멤버쉽 카드 번호가 없습니다.|
|1028|유효하지 않은 MDN 입니다.|
|1029|유효하지 않은 MONTH 입니다.|

**사용자 인증 에러코드**

|결과 코드|결과 메시지|
|-----|-----|
|2001|고객님은 SK Teleecom 회원이 아닙니다. 가입 후 이용해 주세요.|
|2002|선불이동전화(PPS)를 사용하시는 고객님은 정보이용료 결제가 불가능합니다.|
|2003|고객님은 단말정지 상태입니다.|
|2004|고객님은 T-Store 회원이 아닙니다. 가입 후 이용해주세요.|
|2005|개인정보수집에 동의하지 않으셨습니다.|
|2006|개발자 POC에 등록된 테스트 단말이 아닙니다. 등록 후 이용해 주세요.|
|2007|개인정보수집 동의 여부를 저장하였습니다.|
|2008|개인정보수집 동의에 실패했습니다. 관리자에게 문의해 주세요.|
|2009|이미 개인정보수집을 동의하였습니다.|
|2010|T-Store 회원인증이 실패했습니다.| 
|2011|해당 상품은 19세미만 이용 불가 상품입니다.|
|2012|실명인증 후 이용가능합니다.|
|2013|법정대리인 동의 후 이용 가능합니다.|
|2014|지원이 불가능한 단말입니다.|
|2100|이미 서비스에 등록한 고객입니다.|
|2101|가가입 상태인 고객입니다.|
|2102|등록할 수 없는 단말입니다.|
|2013|구매 불가능한 회선 상태 입니다.|
|2016|SKT 고객 인증에 실패했습니다.|
|2107|티스토어 회원가입이 실패했습니다. 관리자에게 문의하세요.|

**구매 체크 실패 에러**

|결과 코드|결과 메시지|
|-----|-----|
|3001|아이템 구매 내역이 없습니다|
|3002|조회된 상품이 없습니다.|
|3003|상품 구매 이력이 없습니다.|
|3101|현재 부분유료화 버전으로는 구매를 할 수 없습 니다. 버전 업그레이드 후 이용해 주세요.|
|3102|고객님은 구매차단 상태입니다.|
|3103|고객님의 단말 정보가 유효하지 않습니다.(IMEI 불일치)|
|3104|고객님의 단말 정보가 유효하지 않습니다.(SIM 불일치)|
|3105|ICAS 회원 정보 조회에 실패했습니다.|
|3106|고객님의 단말 정보가 유효하지 않습니다.(UACD 불일치)|
|3107|티스토어 회원상태 조회 도중에 오류가 발생했습니다. 잠시 후 다시 시도해 주세요.|
|3108|해당 상품은 판매 중인 상품이 아니므로 결제가 불가합니다.|
|3109|판매상태 조회 도중에 오류가 발생했습니다. 잠시 후 다시 시도해 주세요.|
|3110|부분유료화를 지원하지 않는 단말입니다.|
|3111|고객님은 현재 영구 건당상품을 이용중에 있습 니다. 사용기간 만료 후 다시 구매해 주세요.|
|3112|고객님은 현재 기간상품을 이용중에 있습니다. 사용기간 만료 후 다시 구매해 주세요.|
|3113|고객님은 정식판 전환상품 구매내역이 존재합니다.|
|3114|정식판 구매여부 조회 도중에 오류가 발생했습 니다. 잠시 후 다시 시도해 주세요.|
|3115|본 월별 자동결제 상품은 SKT 자사 고객님만 이용 가능한 상품입니다.|
|3116|동일한 어플에서 두개 이상의 월별 자동결제 상품을 구매하실 수 없습니다.|
|3117|고객님은 현재 자동결제 상품을 이용 중에 있습 니다. 사용기간 만료 후 다시 구매해 주세요.|
|3118|본 상품은 고객님께서 해지하신 상품으로 재구매는 해지 당월 기준으로 익월부터 가능합니다.|
|3119|상품당 이용 한도금액인 50만원이 초과되었습니다. 다음달에 이용해 주세요.|
|3120|어플 당 월간 이용 한도금액인 50만원이 초과되었습니다. 다음달에 이용해 주세요.|
|3121|월간 이용 한도금액인 50만원이 초과되었습니다. 다음달에 이용해 주세요.|
|3122|요금제에 따른 이용 한도가 초과되었습니다. 자 세한 문의는 고객센터로 문의주시기 바랍니다.|
|3123|해당 상품은 검증중입니다.|
|3124|상품미설정으로 테스트가 불가능합니다.|
|3125|고객님께서 이용 중이신 월별 자동결제 상품 서비스 기간이 만료 예정임을 알립니다. 이용해 주셔서 감사합니다.|
|3126|시험폰은 결제가 불가능합니다.|
|3127|구매하신 월별 자동결제 상품이 해지 완료 되었습니다.|
|3132|휴대폰 결제가 불가합니다. T store의 다른 결제수단을 이용해 주십시오.|
|3133|휴대폰 결제가 불가합니다. 자세한 내용은 MVNO 고객센터(114)로 문의하시기 바랍니다.|
|3201|후불 결제 금액이 유효하지 않습니다.|
|3202|유효하지 않은 결제입니다. 다시 시도해주세요.|
|3203|개인고객 외에는 월별 자동결제 상품을 구매할 수 없습니다.|
|3204|T-CASH 결제 금액이 유효하지 않습니다.|
|3205|도토리 결제 금액이 유효하지 않습니다.|
|3206|OK캐쉬백 결제 금액이 유효하지 않습니다.|
|3207|컬쳐랜드 결제 금액이 유효하지 않습니다.|
|3208|컬쳐랜드 결제 금액이 유효하지 않습니다.|
|3209|페이핀 금액이 유효하지 않습니다.|
|3210|거래TID가 존재하지 않습니다. 결제를 새로 시도해주세요.|
|3211|이미 완료된 거래입니다.|

**외부 연동 시스템 관련 에러**

|결과 코드|결과 메시지|
|-----|-----|
|4100|UAPS 연결 결과 실패입니다.|
|4199|UAPS 연결이 실패했습니다.|
|4200|IDP 연동 결과 실패입니다.|
|4299|IDP 연결이 실패했습니다.|
|4300|T-Store 연동 결과 실패입니다. 관리자에게 문의 하세요.|
|4301|[T-STORE]캐쉬취소 실패하였습니다.|
|4302|[T-STORE]캐쉬사용이력이 없습니다.|
|4303|[T-STORE]이미 취소되었습니다.|
|4304|[T-STORE]취소 요청 포인트 오류입니다.|
|4305|[T-STORE]인증실패(인증코드오류) 하였습니다.|
|4306|[T-STORE]잔액이 부족합니다.|
|4307|[T-STORE]캐시 차감 실패하였습니다.|
|4308|[T-STORE]고객님의 SK텔레콤 통신과금서비스 이용동의 조회가 불가합니다.|
|4309|[T-STORE]고객님의 SK텔레콤 통신과금서비스 이용동의 가입이 불가합니다.|
|4310|CMS연동이 실패하였습니다.|
|4398|[T-STORE] 연결중 타임아웃이 발생하였습니다.|
|4399|[T-STORE]T-STORE 연결이 실패하였습니다.|
|4499|ICAS 연동 결과 실패입니다.|
|4500|[다날] 다날 연동 결과 실패입니다.|
|4501|[다날] 이동통신사, 휴대폰번호, 주민등록번호를 다시 정확히 입력하여 주십시오.|
|4502|[다날] 주민등록 번호가 일치하지 않습니다. 휴대폰 가입자 주민등록번호인지 확인하십시오.|
|4503|[다날] 사용정지 등록된 휴대폰번호 입니다.|
|4504|[다날] 해지된 휴대폰번호 입니다.|
|4505|[다날] 법인용 휴대폰은 이용하실 수 없습니다.|
|4506|[다날] 통신요금 미납으로 이용하실 수 없습니다.|
|4507|[다날] 결제 금액이 초과 되었습니다. 귀하의 사용 가능 금액은 :{xxxxx}원입니다. (사용금액을 확인 해 주십시오).|
|4508|[다날] 이동통신사에 일시 사용정지가 등록된 휴대폰번호 입니다.|
|4509|[다날] 이동통신사에 소액결제차단을 요청하신 번호입니다. 해당 이동통신사로 문의하십시오.|
|4510|[다날] 1회 결제 금액 한도를 초과하였습니다. [다날고객센터 1566-3355]|
|4511|[다날] 미성년자(만20세미만)는 이용하실 수 없 습니다.(단, 19세이상 20세미만 고객은 법적보호 자 동의하에 이용가능합니다)|
|4512|[다날] 선불요금제 이용 휴대폰은 이용하실 수 없습니다.|
|4513|[다날] 가입이후 60일 미경과. 이용한도: 1만원/ 월.|
|4514|[다날] 불법복제가 가능한 단말기로, 통신사에서 본인확인 후 이용가능합니다. 이동통신사로 문의 하여 주시기 바랍니다.|
|4515|[다날] 본 사이트에서는 휴대폰 결제를 사용하실 수 없는 고객입니다. 문의, 다날 고객센터 1566- 3355.|
|4516|[다날] 가입이후 180일 미경과.|
|4517|[다날] 고객님의 요청에 의해 소액결제차단상태 입니다. 차단해지는 해당 통신사로 문의해 주시기 바랍니다.|
|4518|[다날] 이번달 휴대폰결제 한도가 초과되었습니 다. 고객센터(1566-3355)로 문의하십시오.|
|4519|[다날] 가입(명의자변경)이후 3일 미경과 가입자 는 소액결제가 불가합니다.|
|4520|[다날] 자동결제 차단을 요청하신 휴대폰번호입 니다. 이동통신사로 문의하여 주십시오.|
|4521|[다날] 이번달 휴대폰결제 한도가 초과되었습니 다. 고객센터(1566-3355)로 문의하십시오.|
|4522|[다날] 이동통신사 정책에 의하여 자동결제를 이용하실 수 없습니다.|
|4523|[다날] 이동통신사 정책에 의하여 소액결제를 이 용하실 수 없습니다.|
|4524|[다날] 입력하신 휴대폰번호의 가입자 주민등록 번호를 다시 입력하여 주십시오.|
|4525|[다날] 당월 한도 초과로 결제 할 수 없습니다. [다날고객센터 1566-3355]|
|4526|[다날] 인증 오류: 승인 번호가 올바르지 않습니다. 문자 메세지를 다시 확인 해 주십시오.|
|4527|[다날] 나이 제한 오류 : 미성년 가입자들은 다날 소액결제 서비스를 이용하실 수 없습니다.|
|4596|[다날] 인증정보와 결제정보가 일치하지 않습니다. 다시 확인해주세요.|
|4597|[다날] 환불이 실패했습니다. 관리자에게 문의하세요.|
|4598|[다날] 승인번호가 올바르지 않습니다. 다시 확 인해주세요.|
|4599|[다날] 다날 연결이 실패하였습니다.|
|4600|[컬쳐랜드] 컬쳐랜드 연동 결과 실패입니다.|
|4601|[컬쳐랜드] 로그인 제한된 아이디로, 이용할 수 없습니다. 문의:1577-2111|
|4602|[컬쳐랜드] 로그인이 제한된 IP입니다. 다른 컴퓨 터로 이용해 주세요. 문의: 1577-2111|
|4603|[컬쳐랜드] 해당 IP에서 다수의 로그인 실패로 이용할 수 없습니다. 문의: 1577-5211|
|4604|[컬쳐랜드] 해당 컴퓨터에서 다수의 로그인이 있 어 이용할 수 없습니다. 문의: 1577-2111|
|4605|[컬쳐랜드] 여러 개의 컬쳐랜드 ID 사용으로, 이 용이 제한되었습니다. 문의: 1577-2111|
|4606|[컬쳐랜드] ID 또는 비밀번호를 잘못 입력하셨습니다. 컬쳐랜드에서 확인하여 주시기 바랍니다.|
|4607|[컬쳐랜드] 컬쳐캐쉬가 컬쳐랜드 안심금고에 보 4607 관되어 있습니다. 안심금고에서 컬쳐캐쉬를 찾아 이용해 주세요.|
|4608|[컬쳐랜드] 로그인에 실패하셨습니다. 잠시 후 다시 이용해 주세요. 고객센터 : 1577-2111|
|4609|[컬쳐랜드] 지정된 IP가 아닙니다. 컬쳐랜드 보안 4609 센터에서 지정한 IP를 확인하여 주시기 바랍니다.|
|4610|[컬쳐랜드] 로그인에 실패하였습니다. 다시 한 번 로그인 해 주세요.|
|4611|[컬쳐랜드] 결제 인증번호가 없습니다. 컬쳐랜드에서 결제 인증번호 생성 후 결제를 진행하여 주시기 바랍니다.|
|4612|[컬쳐랜드] 컬쳐랜드 로그인에 실패하습니다. 인 증수단을 확인한 뒤, 이용해 주시기 바랍니다.|
|4613|[컬쳐랜드] 등록되지 않은 상품권 번호입니다. 올바른 상품권 번호를 입력해 주세요. [문의: 1577-2111]|
|4614|[컬쳐랜드] 이미 사용된 상품권입니다. 컬쳐랜드 홈페이지에서 사용여부를 확인해 주세요. [문의: 1577-2111]|
|4615|[컬쳐랜드] 상품권 등록 실패 횟수를 초과하였습 니다. 컬쳐랜드 고객센터(1577-2111)로 문의해 주세요.|
|4616|[컬쳐랜드] 1일 문화상품권 사용한도를 초과하였 습니다. 내일 다시 사용하여 주시기 바랍니다.|
|4617|[컬쳐랜드] 보유하고 있는 컬쳐캐쉬 잔액이 부족 합니다. 컬쳐캐쉬 충전 후 이용해 주세요.|
|4618|[컬쳐랜드] 고객님 정보가 올바르지 않습니다. 다시 로그인 하신 후 결제를 진행하여 주시기 바랍니다.|
|4619|[컬쳐랜드] 결제 금액이 부족합니다. 컬쳐랜드 컬쳐캐쉬 충전 후 사용하여 주시기 바랍니다.|
|4620|[컬쳐랜드] 컬쳐랜드 홈페이지에서 본인인증 후 사용하여 주시기 바랍니다.|
|4621|[컬쳐랜드] 입력하신 결제 인증번호가 올바르지 않습니다. 다시 확인 후 결제를 진행하여 주시기 바랍니다.|
|4622|[컬쳐랜드] 회원정보가 올바르지 않습니다. 다시 로그인 하신 후 결제를 진행하여 주시기 바랍니다.|
|4623|[컬쳐랜드] 휴대폰 번호가 올바르지 않습니다. 컬쳐랜드 홈페이지에서 휴대폰 번호를 확인하여 주시기 바랍니다.|
|4624|[컬쳐랜드] 결제 인증번호가 없습니다. 컬쳐랜드 에서 결제 인증번호 생성 후 결제를 진행하여 주시기 바랍니다.|
|4798|[컬쳐랜드] 연결 중 타임아웃이 발생했습니다.|
|4699|[컬쳐랜드] 컬쳐랜드 연결이 실패했습니다.|
|4700|[OK캐쉬백] OK캐쉬백 연동 결과 실패입니다.|
|4701|[OK캐쉬백] 전환요청포인트가 등록되지 않았습니다.|
|4702|[OK캐쉬백] 전환포인트가 등록되지 않았습니다.|
|4703|[OK캐쉬백] 회원 전환한도가 초과되었습니다.| 
|4704|[OK캐쉬백] 가맹점 전환한도가 초과되었습니다.|
|4705|[OK캐쉬백] 서비스대상카드가 아닙니다.|
|4706|[OK캐쉬백] 회원포인트가 존재하지 않습니다.|
|4707|[OK캐쉬백] 할인가능금액이 초과되었습니다.|
|4708|[OK캐쉬백] 일일 최대 실패횟수를 초과하였습니다.|
|4709|[OK캐쉬백] 사용가능한 쿠폰이 아닙니다.|
|4710|[OK캐쉬백] 월한도 초과입니다.|
|4711|[OK캐쉬백] 사용한도횟수가 초과하였습니다.|
|4712|[OK캐쉬백] 사용한도포인트가 초과하였습니다.|
|4713|[OK캐쉬백] 회원한도기준이 등록되지 않았습니다.|
|4714|[OK캐쉬백] 차감제한횟수 초과입니다.|
|4715|[OK캐쉬백] 탈퇴확정회원입니다.|
|4716|[OK캐쉬백] 회원상태가 정상이 아닙니다.|
|4717|[OK캐쉬백] 탈회회원입니다.|
|4718|[OK캐쉬백] 매출금액이 500,000원 이상이면 처리할 수 없습니다.|
|4719|[OK캐쉬백] 매출금액 한도 이상으로 처리할 수 없습니다.|
|4720|[OK캐쉬백] 할인회원이 아닙니다.|
|4721|[OK캐쉬백] 할인대상이 아닙니다.|
|4722|[OK캐쉬백] 비밀번호 3회 이상 오류입니다.|
|4723|[OK캐쉬백] 비밀번호가 일치하지 않습니다.|
|4724|[OK캐쉬백] 가용포인트가 5,000점 미만이면 사용할 수 없습니다.|
|4725|[OK캐쉬백] 가용포인트가 50,000점 미만이면 현 금환급할 수 없습니다.|
|4726|[OK캐쉬백] 비밀번호가 생일이면 포인트를 사용 할 수 없습니다.|
|4727|[OK캐쉬백] 포인트가 부족하여 사용할 수 없습니다.|
|4728|[OK캐쉬백] 사용유효기간이 지난 카드이므로 사 용할수 없습니다.|
|4729|[OK캐쉬백] 사용처 제한 가맹점이므로 사용할 수 없습니다.|
|4730|[OK캐쉬백] 비밀번호/인증번호 오류|
|4731|[OK캐쉬백] 비밀번호 오류 10회 누적입니다.|
|4732|[OK캐쉬백] 사용승인 전이므로 사용할 수 없습니다.| 
|4733|[OK캐쉬백] 구매금액을 초과하여 처리할 수 없습니다.|
|4734|[OK캐쉬백] 비밀번호 유형 미입력 오류입니다.|
|4735|[OK캐쉬백] 비밀번호와 생월일이 일치합니다.|
|4736|[OK캐쉬백] 온라인 비밀번호 자리수 오류입니다.|
|4737|[OK캐쉬백] 연속된 숫자 4자리 오류입니다.|
|4738|[OK캐쉬백] 온라인 비밀번호가 일치하지 않습니다.|
|4739|[OK캐쉬백] 온라인 비밀번호가 존재하지 않습니다.|
|4794|OK캐쉬백 연결 중 타임아웃이 발생했습니다.|
|4795|[OK캐쉬백] 해당 카드는 사용불가능한 카드 입니다.   
|4796|[OK캐쉬백] 변경 등록을 할수 없는 카드 입니다.|
|4797|[OK캐쉬백] 삭제할 수 없는 카드 입니다.|
|4798|[OK캐쉬백] 등록할 수 없는 카드 입니다.|
|4799|[OK캐쉬백] OK캐쉬백 연결이 실패했습니다.|
|4800|[도토리] 도토리 연동 결과 실패입니다.|
|4801|[도토리] 회원 정보 오류가 발생하였습니다. 회 원 가입상태를 확인해 보시기 바랍니다.|
|4802|[도토리] 사용 가능한 도토리 금액이 부족 합니다.|
|4803|[도토리] 도토리 결제 한도 허용범위를 초과하였습니다.|
|4804|[도토리] 지불 금액이 예약 금액보다 더 큽니다. 다시 결제 하시기 바랍니다.|
|4805|[도토리] 지불 금액이 마이너스 상태 입니다.|
|4806|[도토리] 허용된 IP주소가 아닙니다. 웹사이트에 서 IP허용 유무를 확인하시기 바랍니다.|
|4807   [도토리] 이미 예약된 TID 입니다. 관리자에게 문의 하시기 바랍니다.|
|4808|[도토리] 해외 IP차단 등록된 서비스 ID 입니다. 관리자에게 문의 하시기 바랍니다.|
|4809|[도토리] 휴대폰이 도용 의심됩니다. 관리자에게 문의 하시기 바랍니다.|
|4810|[도토리] 도토리 선물 도용이 의심됩니다. 관리 자에게 문의 하시기 바랍니다.|
|4897|[도토리] 도토리 서버 연결 중 타임아웃이 발생했습니다.|
|4898|[도토리] SMS 발송이 실패했습니다. 관리자에게 문의하세요.|
|4899|[도토리] 도토리 연결이 실패했습니다.|
|4900|ECG 연동 결과 실패입니다.|
|4999|ECG 연결이 실패했습니다.|
|5000|[티머니] 티머니 연동 결과 실패입니다.|
|5001|[티머니] 단말에 삽입되어 있는 USIM칩은 모바일 티머니를 사용할 수 없는 USIM 입니다.|
|5002|[티머니] 지속적으로 티머니 잔액이 조회 안 될 시 모바일티머니 서비스를 통해 확인 해주시기 바랍니다.|
|5003|[티머니] 네트워크 장애 등으로 인해 결제에 실패하였습니다. 다시 한번 결제 진행을 부탁 드립니다.|
|5004|[티머니] 설치된 모바일 티머니 버전이 낮아 결제를 하실 수 없습니다. 모바일 티머니 App을 업그레이드 해주세요.|
|5005|[티머니] 사용하시려는 모바일 티머니 금액이 부족합니다. 다시 한번 조회 후 결제해주세요.|
|5006|[티머니] 거래내역이 존재하지 않습니다.|
|5007|[티머니] 결제 실패하였습니다.|
|5098|[티머니] 연결중 타임아웃이 발생했습니다.|
|5099|[티머니] 티머니 연결이 실패했습니다.|
|5199|OCG 연결이 실패했습니다.|
|5200|페이핀 결제가 실패하였습니다.|
|5300|T 멤버십 포인트가 조회되지 않습니다. 114 고객센터로 문의 바랍니다.|
|5301|T 멤버십 카드 유효기간이 초과되었습니다. 114 고객센터로 문의 바랍니다.|
|5302|T 멤버십 포인트 한도가 추가되어 사용하실 수 없습니다.|
|5303|T 멤버십 포인트 사용 횟수가 초과되어 사용하실 수 없습니다|
|5304|입력하신 생년월일 및 성별이 멤버십 가입 회원의 정보와 일치하지 않습니다.|
|5397|T 멤버쉽 연결 중 타임아웃이 발생하였습니다.|
|5398|T 멤버쉽 결제 금액이 유효하지 않습니다.|
|5401|이니시스 사용자 인증이 실패하였습니다.|
|5402|이니시스 결제 정보 저장이 실패하였습니다.|
|5403|ISP 빌링키 발급이 실패하였습니다.|
|5404|카드결제 TID가 유효하지 않습니다.|
|5405|신용카드 결제 금액이 유효하지 않습니다.|
|5406|신용카드 결제가 실패하였습니다.|
|5407|이니시스 연동이 실패하였습니다.|  

**긴급 공지 관련 메시지**

|결과 코드|결과 메시지|
|-----|-----|
|9001|긴급 공지 관련 메시지가 전달(예시: 12시까지 서버 점검 시간입니다. 잠시 후 이용해주세요.)|

**사용자 취소 및 기타**

|결과 코드|결과 메시지|
|-----|-----|
|9000|암호화 데이터가 올바르지 않습니다. |
|9100| 구매 취소하였습니다. |
|9113| 전자 영수증 데이터가 유효하지 않습니다.  |
|9114| 전자영수증 데이터 생성이 실패했습니다.|
|9115| 영수증 데이터 원문 생성 실패|
|9116| 구매된 상품 정보와 일치하지 않는 영수증입니다.|

## sendCommandRequest 응답의 Status 오류


**request_purchase_history 메소드 **


|결과 코드|결과 메시지|비고|
|-----|-----|-----|
|PH00|아이템 인증에 성공하였습니다.|성공|
|PH01|아이템 구매 내역이 없습니다.|실패|
|PH02|사용 기간이 만료되었습니다. 계속 이용을 원하시는 경우 재 구매가 필요합니다.|실패|
|PH03|상품 미설정으로 테스트가 불가능합니다.|실패|

 
**change_product_properties - cancel_subscription 메소드**

|결과 코드|결과 메시지|비고|
|-----|-----|-----|
|CS00|월별 자동결제 상품 해지가 정상처리 되었습니다.|성공|
|CS01|자동결제 부가 서비스 해지에 실패했습니다.|실패|
|CS02|월별 자동결제 구매내역 해지에 실패했습니다.|실패|
|CS03|월별 자동결제 구매내역 해지정보 전송에 실패했습니다.|실패|
|CS04|이미 해지 처리가 됐습니다.|실패|
|CS05|자동결제 서비스 구매내역이 없습니다.|실패|
|CS06|환불처리가 실패했습니다. 관리자에게 문의하세요.|실패|
|CS07|이미 환불처리 된 상품입니다.|실패|


**change_product_properties - subtract_points 메소드**

|결과 코드|결과 메시지|비고|
|-----|-----|-----|
|SP00|아이템 차감 요청에 성공하였습니다.|성공|
|SP01|상품의 잔여개수가 0개입니다.|실패|
|SP02|아이템 구매내역이 없습니다.|실패|