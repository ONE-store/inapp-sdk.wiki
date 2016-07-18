[toc]

# AndroidManifest.xml 샘플

```xml
<manifest xmlns:android=http://schemas.android.com/apk/res/android ...... > 
<!-- 기타 설정 -->
<uses-sdk
	android:minSdkVersion="8"
	android:targetSdkVersion="16" />
	
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.RECEIVE_SMS" /> 
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" /> 
<uses-permission android:name="android.permission.READ_PHONE_STATE" /> 
<uses-permission
	android:name="android.permission.WRITE_EXTERNAL_STORAGE"/> 
<uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
 
	<application ...... >
		<meta-data
			android:name="iap:api_version" android:value="3" />
		<activity android:name="com.skplanet.dodo.IapWeb"
				android:configChanges="
				orientation|screenSize|keyboardHidden|locale|LayoutDirection"
				android:excludeFromRecents="true"
				android:windowSoftInputMode="stateHidden" />
				<!-- 기타 설정 -->
    </application>
</manifest>
```

# SendPaymentRequest 샘플

```java
// 개발모드로 설정
@Override
public void onAttach(Activity activity) { super.onAttach(activity);
mPlugin = IapPlugin.getPlugin(activity, "development");
}

// 플러그인 인스턴스 릴리즈
@Override
public void onDetach() { super.onDetach();
mPlugin.exit(); }


private boolean requestPayment() {
	String parameter = makeRequest(); 
	mUiHandler.obtainMessage(100, parameter).sendToTarget(); 
	
	// 구매요청 번들
	Bundle req = mPlugin.sendPaymentRequest(parameter,
		
		// 콜백 인스턴스
		new IapPlugin.RequestCallback() {
			
			@Override
			public void onResponse(IapResponse data) {
				if (data == null || data.getContentLength() <= 0) {
				
					// TODO Unusual error
					mUiHandler.obtainMessage(100, "onResponse() response data is null")
					.sendToTarget();
					return;
				}
			
				//1. JSON 데이터 변환 
				Response response = ConverterFactory.getConverter(
					ConverterFactory.JSON_SIMPLE).fromJson(
					data.getContentToString());
					
				if (response == null) {
					// TODO invalid response data
					mUiHandler.obtainMessage(100, "onResponse() invalid response data")
					.sendToTarget();
					return;
				}
				// TODO for logging
				StringBuffer sb = new StringBuffer("onResponse() \n");
				sb.append("From:" + data.getContentToString())
					.append("\n")
					.append("To:" + response.toString());
				mUiHandler.obtainMessage(100, sb.toString())
					.sendToTarget();

			// TODO 구매 완료 후 처리 예 - 성공 
			// C1. 결과 코드 체크 (response.result.code)
			// S1.구매완료의 경우 발급된 전자영수증을 통한 구매 확인체크 (강력권고) 
			// response.result.txid, response.result.receipt
			// S2.구매상품타입에따른 상품발급처리 

			// TODO 구매 완료 후 처리 예- 실패
			// C1. 결과 코드 체크 // response.result.code
			// F1. 결과 코드가 긴급 공지인 경우 사용자가 인지할 수 있는 방법으로 알림


				// 2. JSON 데이터 그대로 사용 예
				// TODO 구매 완료 후 처리 예 - 성공 / 실패
				
				/**
				// C1. 결과 코드 체크
				try{
					JSONObject jsonMain = new JSONObject(data.getContentToString()); 
					JSONObject jsonResult = jsonMain.getJSONObject("result");
					String code = jsonResult.getString("code");
					if(code.equals("0000")){
						//S1.구매완료의 경우 발급된 전자영수증을 통한 구매확인(권장)
						final String receipt = jsonResult.getString("receipt"); 
						final String txid = jsonResult.getString("txid");
						
						//S2.구매 상품타입에 따른 상품발급처리
					} else {
						//F1. 결과 코드가 긴급 공지인 경우 사용자가 인지할 수 있는 방법으로 알림(팝업 등) 
					}
					
				}
				catch( JSONException e ){
					e.printStackTrace();
				}
				
				**/
			}
			@Override
			public void onError(String reqid, String errcode, 
					String errmsg) {
				// TODO Error occurred 
				mUiHandler.obtainMessage(
					100,
					"onError() identifier:" + reqid + " code:" 
						+ errcode + " msg:" + errmsg)
					.sendToTarget();
			} 
	});

	if (req == null) {
		// TODO request failure return false;
	}

	mRequestId = req.getString(IapPlugin.EXTRA_REQUEST_ID); 
	if (mRequestId == null || mRequestId.length() == 0) {
		// TODO request failure
		return false; 
	}
	return true; 
}
		
```

# SendCommendRequest 샘플

```java
@Override
public void onAttach(Activity activity) {
	super.onAttach(activity);
	// 개발/상용 서버중 원하는 서버를 선택하여 생성한다.
	mPlugin = IapPlugin.getPlugin(activity, "development");
}
 
@Override
public void onDetach() {
	super.onDetach();
	mPlugin.exit();
}
 
private boolean requestCommand() {
	String json = makeRequest();
	mUiHandler.obtainMessage(100, json).sendToTarget();

	Bundle req = mPlugin.sendCommandRequest(json,
		new IapPlugin.RequestCallback() {

			@Override
			public void onResponse(IapResponse data) {
				if (data == null || data.getContentLength() == 0) {
					// TODO Unusual error
					return;
				}
 
				 // TODO convert json string to object
				 Response response = 
					 ConverterFactory.getConverter().fromJson(
					 data.getContentToString());
				
				StringBuffer sb = new StringBuffer("onResponse() \n");
				sb.append("From:" + data.getContentToString())
					.append("\n")
					.append("To:" + response.toString());
				mUiHandler.obtainMessage(100, sb.toString())
					.sendToTarget();
			}
			
			@Override
			public void onError(String reqid, String errcode,
					String errmsg) {
			// TODO Error occurred
			mUiHandler.obtainMessage(
				100,
				"onError() identifier:" + reqid + " code:"
					+ errcode + " msg:" + errmsg)
				.sendToTarget();
			}
		});
		
	if (req == null) {
		// TODO request failure
		return false;
	}

	String id = req.getString(IapPlugin.EXTRA_REQUEST_ID);
	if (id == null || id.length() == 0) {
		// TODO request failure
		return false;
	}
	
	return true;
}

```

## Command 명세
### request_product_info

**Request**
애플리케이션 ID "OA12345678"가 판매 중인 모든 인앱상품 조회
```json
{
	"method" : "request_product_info", 
	"param" : {
		"appid" : "OA12345678", 
		"product_id" : []
	}
}
```

**성공 Response**

* 상품 조회 성공
* 판매 중인 상품 개수 1개
* 상품 아이디: 0000000020
* 상품 타입: 아이템 건당-소멸성 
* 상품 가격: 1100원

```json
{
	"api_version" : "4",
	"identifier" : "1234567890", 
	"method" : "check_purchasability", 
	"result" : {
		"code" : "0000",
		"count" : 1,
		"product" : [ {
			"id" : "0000000020",
			"name": "개발자센터 인앱 상품명", 
			"type": "one-time", 
			"kind": "consumable", 
			"price": 1100
		} ]
	} 
}
```

**실패 Response**

```json
{
	"api_version" : "4",
	"identifier" : "1234567890", 
	"method" : "request_product_info",
	"result" : {
		"code" : "3004",
		"message" : "요청에 실패하였습니다."
	} 
}
```
### request_purchase_history

**Request**

예시: 단일 상품 조회

	애플리케이션 ID가 "OA12345678"이고 구매한 상품 ID가 "0000000020"인 상품 유효성 조회 요 청

```json
{
	"method" : "request_purchase_history", 
	"param" : {
		"appid" : "OA12345678", 
		"product_id" : ["0000000020"] 
	}
}
```

예시: 다중 상품 조회

	애플리케이션 ID가 "OA12345678"이고 구매한 상품 ID가 "0000000020", "0000000021"인 상품 유효성 조회 요청

```json
{
	"method" : "request_purchase_history", 
	"param" : {
		"appid" : "OA12345678",
		"product_id" : [
			"0000000020", 
			"0000000021" ]
	} 
}
```

예시: 모든 상품 조회

	애플리케이션 ID가 "OA12345678"인 상품의 모든 구매내역 조회

```json
{
	"method" : "request_purchase_history",
	"param" : {
		"appid" : "OA12345678"
	} 
}
```



**성공  Response**

* 조회 요청 성공
* 구매한 상품 상품 개수: 2개
* 상품 아이디: 0000000020
	* 상품 타입: 아이템 건당-소멸성 상품
	* 사용 가능한 상품 개수: 0개
	* 구매 일: 2012년 12월 1일 (종료 일은 의미 없음)
	* 조회 상태: 0000000020 구매 상품 유효성 조회 – 기간 만료
* 상품 아이디: 0000000021
	* 상품 타입: 월정액 상품
	* 사용 가능한 상품 개수: 365  (월정액은 의미 없음)
	* 구매 일: 2015년 12월 1일
	* 종료 일: 2015년 12월 31일
	* 조회 상태: 0000000021 구매 상품 유효성 조회 – 인증 성공

```json
{
	"api_version" : "4",
	"identifier" : "1234567890",
	"result" : {
		"code" : "0000",
		"message" : "요청이 성공적으로 처리되었습니다.", 
		"count" : 2,
		"product" : [ {
			"id" : "0000000020",
			"name": "2011 프로야구 아이템 1000원", 
			"type": "one-time",
			"kind": "consumable",
			"validity": 0,
			"price": 1100,
			"startDate": "20121201173841",
			"endDate": "20121201173841",
			"status": {
				"code" : "PH02", 
				"message": "사용 기간이 만료되었습니다. 계속 이용을 원하시는 경우 재구매가 필요합니다."
			}
		},{
			"id" : "0000000021",
			"name": "자동 결제 상품",
			"type": "auto-renewal-month ",
			"validity": 365,
			"price": 1100,
			"startDate": "20151201173841",
			"endDate": "20151231235959",
			"status": {
				"code" : "PH00", 
				"message": "아이템 인증에 성공하였습니다."
			} 
		}]
	}
}
```

**실패 Response**

```json
{
	"api_version" : "4", 
	"identifier" : "1234567890",
	"method" : "request_purchase_history", 
	"result" : {
		"code" : "3004",
		"message" : "요청에 실패하였습니다." 
	}
}
```

### check_purchasability

**Request**

	애플리케이션 ID가 "OA12345678"이고 구매한 상품 ID가 "0000000020"인 상품 구매 가능 여부 조회 요청
	
```json
{
	"method" : "check_purchasability", 
	"param" : {
		"appid" : "OA12345678", 
		"product_id" : ["0000000020"] 
	}
}   

```

**성공  Response**

	상품 ID "0000000020" 은 추가 구매 불가능

```json
{
	"api_version" : "4",
	"identifier" : "1234567890", 
	"method" : "check_purchasability", 
	"result" : {
		"code" : "0000",
		"message" : "요청이 성공적으로 처리되었습니다.", 
		"count" : 1,
		"product" : [ {
			"id" : "0000000020", 
			"purchasability": false 
		}]
	} 
}   
```

**실패  Response**

```json
{
	"api_version" : "4",
	"identifier" : "1234567890", 
	"method" : "check_purchasability", 
	"result" : {
		"code" : "3004",
		"message" : "요청에 실패하였습니다." 
	}
}   
```

### change_product_properties

**Request**

	애플리케이션 ID 가 "OA12345678" 이고 가입한 월정액 상품 ID 가 "0000000021" 인 월정액 가입 해지 요청

```json
{
	"method" : "change_product_properties", 
	"param" : {
		"appid" : "OA12345678", 
		"product_id" : ["0000000021"], 
		"action" : "cancel_subscription" 
	} 
}   
```

**성공  Response**

- 가입 해지 요청 성공
- 상품 아이디: 0000000021
- 상품 상태: 0000000021 상품 – 해지 성공

```json
{
	"api_version" : "4",
	"identifier" : "1234567890",
	"method" : "change_product_properties", 
	"result" : {
		"code" : "0000",
		"message" : "요청이 성공적으로 처리되었습니다.", 
		"count" : 1,
		"product" : [ {
			"id" : "0000000020",
			"status" : {
				"code": "CS00",
				"message" : "월별 자동결제 상품 해지가 정상처리 되었습니다."
			} 
		}]
	}
}   
```

**실패  Response**

```json
{
	"api_version" : "4",
	"identifier" : "1234567890",
	"method" : " change_product_properties",
	"result" : {
		"code" : "3004",
		"message" : "요청에 실패하였습니다."
	} 
}   
```

# TID 구매이력 조회 sample

**Request**

	20160715에 OA00027256 상품에서 구매한 12313와 12324 번 결제 건에 대한 조회

```http
http://iap.tstore.co.kr:8090/billIntf/billinglog/billloginquiry.action?DATE=20160715&APPID=OA00027256&TIDCNT=2&TID=12313|12324

```

**성공  Response**

	T데이터쿠폰5G 상품 2개 구매

```xml
<GXG_RES type="BillingLog">
	<result>
		<status>0</status>
		<detail>0000</detail>
		<message>정상적으로 조회 됐습니다.</message>
		<appid>OA00285882</appid>
		<count>2</count>
		<billing_log>
			<item>
				<tid>20160709191552028174</tid
				<product_id>0901247195</product_id>
				<log_time>20160709191641</log_time>
				<charging_id>11111111111</charging_id>
				<charge_amount>33,000</charge_amount>
				<detail_pname>T데이터쿠폰 5GB</detail_pname>
				<bp_info/>
				<tcash_flag>N</tcash_flag>
			</item>
			<item>
				<tid>20160709191649869595</tid>
				<product_id>0901247195</product_id>
				<log_time>20160709191733</log_time>
				<charging_id>11111111111</charging_id>
				<charge_amount>33,000</charge_amount>
				<detail_pname>T데이터쿠폰 5GB</detail_pname>
				<bp_info/>
				<tcash_flag>N</tcash_flag>
			</item>
		</billing_log>
	</result>
</GXG_RES>
```

**실패  Response**

```xml
<GXG_RES type="BillingLog">
	<result>
		<status>9</status>
		<detail>9100</detail>
		<message>요청하신 조건과 일치하는 정보가 없습니다.</message>
		<appid>OA00285882</appid>
		<count>0</count>
	</result>
</GXG_RES>
```

# 전자 영수증 검증 API

**Request**

	10분전에 OA00012345 상품에서 구매한 TSTORE0004_20150515102510XXXXXXXXXXXXXXX 번 결제 건에 대한 조회

```json
{
	"txid":"TSTORE0004_20150515102510XXXXXXXXXXXXXXX",
	"appid":"OA00012345",
	"signdata":"MIIH7QYJKoZIhvcNAQcCoIIH3jCCB9oCAQExDzANBglghkgBZQMEAMIIH7QYJKdDFDFFEFEFEFoZIhvcNAQcCoIIH3jCCB9oCAQExDzANBglghkgBZQMEA" 
}  
```

**성공  Response**

```json
{
	"status" : 0,
	"detail" : "0000",
	"message" : "정상검증완료", 
	"count" : 1,
	"product" : [{
		"log_time" : "20120321154451", 
		"appid" : "OA12345678", 
		"product_id" : "0900012345", 
		"charge_amount" : 1000,
		"tid" : "201012226_01047637315_00000239",
		"detail_pname" : "커스텀 상품명",
		"bp_info" : "X"}]
}

```

**실패  Response**

```json
{
	"message":"전자 영수증 데이터가 유효하지 않습니다.", 
	"detail":"9113",
	"status":9
}

```
