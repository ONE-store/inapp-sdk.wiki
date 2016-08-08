[toc]

# 용어정리

|필수 용어|설명|
|-----|-----|
|AID|Application ID의 줄임말로, 통합 개발자센터에 Application을 등록하면 그 Application에 발급되는 고유한 ID 값이다.|
|PID|Product ID의 줄임말로, 등록한 Application에서 판매할 In-App상품을 추가하면 발급되는 고유한 In-App상품 ID 값이다.|
|MDN|Mobile Device Number의 줄임말로, 휴대전화 번호를 의미한다.|
|TID|TID 는 IAP API 를 이용해 생성하지 않고 App 내에서 자체적으로 생성 해야 하며 TID 조회 API 를 사용할 경우, Uniqueness 를 보장해야 한다.|
|TxID|IAP에서 생성하여 전자영수증과 함께 전달되는 식별자|


> 기타 주요 용어는 '[FAQ > 용어정의](./FAQ_Terminology)'를 참고하시기 바랍니다.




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

IAP SDK는 7개의 Java 클래스(또는 인터페이스)들을 제공한다.

|컴포넌트 |설명 |비고|
|-------|-------|-------|
|IapPlugin |IAP 서버와의 상호작용을 위한 기본 IAP Plugin 클래스 |
|IapResultCallback |요청 결과를 받기 위한 콜백 추상클래스 |신규|
|Response | 응답 데이터 클래스 |신규|
|ProcessType |요청을 처리하는 방식 정의  |신규|
|VerifyReceiptResult |영수증 검증 결과를 받기 위한 콜백 인터페이스 |신규|
|RequestCallback |요청 결과를 받기 위한 콜백 인터페이스 |
|IapResponse |응답 데이터 인터페이스 |


[표] com.skplanet.dodo 패키지

## IapPlugin Class

###기본
|Methods|Return| Note
|-----|
|getPlugin(Context context, String pluginmMode) |IapPlugin |
|exit() |void |
|-----|




###Explicit 요청 방식

>함수 호출 시에, 값들을 파라미터로 넘겨서 요청을 한다. 
>직접 요청전문을 String으로 만들지 않도록 해준다.

|Methods|Return| Note
|-----|
|sendPaymentRequest(IapResultCallback requestCallback, PaymentParams params) |String |신규 |
|sendCommandPurchaseHistory(IapResultCallback requestCallback, ProcessType type, String appId, String... productIds) |String |신규 |
|sendCommandProductInfo(IapResultCallback requestCallback, ProcessType type, String appId) |String |신규 |
|sendCommandCheckPurchasability(IapResultCallback requestCallback, ProcessType type, String appId, String... productIds) |String |신규 |
|sendCommandChnageProductProperties(IapResultCallback requestCallback, ProcessType type, String appId, String action, String... productIds)|String |신규 |
|sendVerifyReceiptRequest(VerifyReceiptResult callback, String txId, String appId, String signData)|void |신규 |
|-----|


###Implicit 요청 방식

>직접 요청전문을 String으로 만들어서 요청을 한다.

|Methods|Return| Note
|-----|
|sendCommandRequest(String param, RequestCallback requestCallback, ProcessType type) |Bundle |신규 |
|sendCommandRequest(String param, RequestCallback requestCallback) |Bundle |(종류)<br>request_product_info<br>request_purchase_history<br>check_purchasability<br>change_product_properties <br>|
|sendPaymentRequest(String param, RequestCallback requestCallback) |Bundle | |
|-----|


## 주요함수 설명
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
> 요청/응답 메시지 구성은 [requestcallback interface](#requestcallback-interface)에서 상세하게 설명한다.


**Syntax**

```java
public Bundle sendPaymentRequest(String param, RequestCallback cb)

```

**Parameters**

_param_

- http post, In-App Product 구매를 위한 HTTP Post 파라미터 포맷 문자열

_cb_

- 요청 처리 결과를 전달받기 위한 RequestCallback 인스턴스

> 상세 내용은 [sendPaymentRequest 샘플코드](./Sample-Code)을 참고


**Callback**

> [RequestCallback Interface](#requestcallback-interface)를 참고한다.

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

> 전체 내용은 [샘플코드](./Sample-Code)를 참고

```http

appid=OA12345678&product_id=0000000011&product_name=커스텀 인앱 상품명&tid=20150301_purchase_1110112&utm_source=onestore&utm_medium=iap&utm_campaign=20160325_promotion

```

#### response  (json)

IAP 서버는 구매 요청에 대한 결과를 JSON 형태의 응답 데이터를 생성하여 전송한다. 구매 처리에 대한 응답 데이터 형식은 다음과 같다.

> 결과 및 에러코드는  [레퍼런스(에러코드)](./Reference-(ErrorCode)) 참조한다

|Parameter|Type|Mandatory|Limit |sample|Description|	
|-----|-----|-----|-----|-----|-----|
|api_version|String|M|1|4|IAP API버전|
|identifier|String|M|10|`1234567890`|요청 식별자|
|method|String|M|-|`purchase`|요청 메소드<br />구매 요청에 대한 메소드는 항상 `purchase` 임|
|result|Object|M|-||요청 메소드에 따른 결과 Object|
|code|String|M|4|`1000`|결과 코드 ([결과 코드 및 메시지](./Reference-(ErrorCode)) 참조)|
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
> 전체 내용은 [샘플코드](./Sample-Code)를 참고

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

> 요청/응답 메시지 구성은 [아래](#RequestCallback-Interface)에서 상세하게 설명한다.


**Syntax**

```java
public native Bundle sendCommandRequest(String json, RequestCallback cb)

```

**Parameters**

_json_ 

- In-App Product 구매를 위한 HTTP Post 파라미터 포맷 문자열 

_cb_ 

- 요청 처리 결과를 전달받기 위한 RequestCallback 인스턴스

> 상세한 sendCommandRequest 및  Query 처리 구현은 샘플코드(./Sample-Code)을 참고



**Callback**
  
> [RequestCallback Interface](#requestcallback-interface)를 참고한다.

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
> 전체 내용은 [샘플코드](./Sample-Code)를 참고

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

> 결과 및 에러코드는  [결과 코드 및 메시지](./Reference-(ErrorCode)) 참조한다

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
> 전체 내용은 [샘플코드](./Sample-Code)를 참고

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

> onError 에러 코드, 메시지 정의는 [아래 항목을 참고](./Reference-(ErrorCode))한다.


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
 
> onResponse 결과 코드, 메시지 정의는 [아래 항목을 참고](#onresponse)한다.


**Syntax**

```java
public void onResponse(IapResponse response)

```

**Parameters**

response
[IapResponse](iapresponse-interface) 구현한 응답 데이터 인스턴스로 목록은 아래와 같다. 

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

> 전체 내용은 [샘플코드](./Sample-Code)를 참고한다.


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