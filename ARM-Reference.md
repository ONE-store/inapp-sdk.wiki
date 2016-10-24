## 용어정리

|필수 용어|설명|비고|
|-----|-----|-----|
|P-APK|ARM이 적용되지 않은 일반 APK 파일|Plain APK|
|S-APK|ARM 암호화를 적용한 APK|Secure-APK|
|SS-APK|S-APK를 배포가 가능하도록 private key signing 한 APK |Signed Secure-APK|
|PID|Product ID의 줄임말로, 등록한 Application에서 판매할 In-App상품을 추가하면 발급되는 고유한 In-App상품 ID 값이다.|AID와 혼동을 유의한다.|

<br>

# ARM Reference

## ARM 구성요소

2세대 ARM 이 적용된 APK(SS-APK)가 실행되면 해당 단말에 설치되어 있는 ARM Client Service 모듈과 연동을 통해서 사용자의 Application 실행 권한 여부를 체크하고, 적합한 권한을 보유한 경우 해당 Application의 실행을 허가하고 실행 가능하도록 암호화된 코드의 복호화를 수행한다. 
Device에서 2세대 ARM 처리를 위한 구성요소는 크게 다음과 같다.

* ONE스토어 개발자센터 ARM Client Loader
    * Application 내 ARM 적용 시 추가되는 ARM Module
    * ARM Service 와 연동하여 권한 체크 및 실행 여부에 따른 처리를 수행.
* ONE스토어 개발자센터 ARM Service v3.0
    *  권한에 따른 실행 제어를 관리하는 Android Service 형태의 Contents Provider
    *  2세대 ARM 이 적용된 Application 실행 시 Application 내 적용된 Client Loader 와 연동하여 권한 체크 및 실행 여부 판별.

![ONE스토어 2세대 ARM 동작 방식 ](https://github.com/ONE-store/inapp-sdk/wiki/images/ARM01.png)

<br>

## ARM 테스트 체크리스트 

* Application 을 실행하여 정상 작동하는지 확인
* Application 최초 실행 시(1회)에는 Network 접속이 가능해야 한다.
* SS-APK 를 생성한 개발자 계정의 “ARM Test 단말 관리”에 포함된 단말일 경우에만 정상 작동한다.
* 정상적으로 실행 되지 않는 경우
    * ARM Test 단말 관리에 번호가 등록되었는지 확인
    * ARM 적용 및 서명 작업까지 수행한 APK가 맞는지 확인
    * 상품 등록되어 “판매 중” 상품 인지, 단말 관리 번호가 “상용” 인지 확인
    * 이외 가이드 문서에 따라 수행되지 않은 작업이 있는지 확인 하여 이상이 없을 시 Q&A를 통해 문의
* 검증 시 주의사항.
    * 개발자는 ARM Test 단말 번호 등록, 저장 후 설치한 Application 의 정상 동작 여부만 확인하면 된다. (성공 여부만 확인, 실패 Case 검증 불필요)
    * ARM Test 번호로 등록된 단말에서는 SS-APK 실행 시 매번 라이선스를 발급한다.
    * ARM Test 번호로 등록된 정보는 검증 용도로만 사용하며 누출되거나 오남용 되지 않도록 주의한다.

<br>

## ARM 요구 권장사항 및 제한사항 

1. Application 내 암호화/복호화 기반의 보안 솔루션 적용 시 ONE스토어 개발자센터 2세대 ARM 이 호환되지 않을 수 있다. (ex. HoseDex2Jar)
1. 개발자가 Signing 을 직접 수행하는 경우, SS-APK 를 등록하는 과정에서 signing & zipalign 외 추가적인 APK 변경은 권장하지 않는다.
1. ARM 적용 시 APK 내부 암호화 적용으로 인하여 APK 파일 정보변경이 발생하므로 상품 내 위/변조 방지를 위한 APK 물리적인 파일 정보를 확인하는 기능이 적용된 경우 오동작 할 수 있다. (파일 사이즈, CRC, Code-Signing 체크 등)
1. Code-Signing 을 체크하는 로직이 Shared-Library(SO) 에 구현된 경우 아래와 같은 방식으로 적용 가능
 *  P-APK 개발 시 체크로직을 SO 에 구현
 *  P-APK 에 ARM 을 적용하여 S-APK 다운로드
 *  S-APK 를 Code-Signing, Zip-Align 하여 SS-APK 제작
 *  Code-Signing 체크 로직을 수정하여 SO 재빌드
 *  SS-APK 내에 있던 SO 파일을 재빌드된 SO 파일로 교체
 *  수정한 SS-APK 를 다시 Code-Signing, Zip-Align
 *  최종 작업이 완료된 SS-APK 를 ONE스토어 개발자센터에 상품 등록

<br>

# URL scheme 연동 Reference

## 지원 클라이언트 버전

|스토어 버전|비고|패키지네임|지원버전|
|-----|-----|-----|-----|
|T store| - |com.skt.skaf.A000Z00040 | Versionname : 4.54 versioncode : 121 이상|
|olleh마켓 | 프리로드 버전 |com.kt.olleh.storefront |버전 코드: 4101, 버전 네임: 4.1.01 이상|
|olleh마켓 | 인스톨 버전 | com.kt.olleh.istore |버전 코드: 4001, 버전 네임: 4.0.01 이상|
|U+스토어 | LTE 단말 | com.lguplus.appstore | Version Name = 02.00.00 / Version Code = 20000 이상 |
|U+스토어 |3G 단말 | android.lgt.appstore | Version Name = 02.00.00 / Version Code = 20000 이상|

<br>

## 스토어 지정

```{http}
onestore://{스토어 선택}/product/{상품PID}?view_type={값}

```


|구분 | Case  |   동작|
|-----|-----|-----|
|Common  |스토어 Client가 하나만 설치된 경우  | 해당 스토어로 바로 연동 |
|Common |스토어가 2개이상 설치된 경우   |  앱 선택창, 사용자가 원하는 스토어를 선택|
|tstore<br /><br />ollehmarket<br /><br />uplusstore  |스토어 Client가 하나만 설치된 경우|T store가 설치되어 있으면 '앱 선택자' 없이 바로 연동 <br /><br />T store가 설치되어 있지 않으면 작동 중지 (응답없음)|
|tstore<br /><br />ollehmarket<br /><br />uplusstore  |스토어 Client가 2개이상 설치된 경우|T store가 설치되어 있으면 '앱 선택자' 없이 바로 연동 <br /><br />T store가 설치되어 있지 않으면 작동 중지 (응답없음)|


```{http}

onestore://tstore/product/{product id}?view_type={view_type}
onestore://ollehmarket/product/{product id}?view_type={view_type}
onestore://uplusstore/product/{product id}?view_type={view_type}

```

<br>

## 상품 상세뷰 Reference

> 명령어 `common/product/{product id}?[view_type={view_type}]`

|Parameter|Type|Mandatory|Limit |sample|Description|    
|-----|-----|-----|-----|-----|-----|
|product id|String|M|숫자 10자|`0000252337`|상품의 PID (숫자형)|
|view_type|integer|O|1|`1`|view_type=1 : 사용후기로 이동<br />view_type=2 : 연관상품으로 이동<br />view_type=3 : 자동설치|

> 자동 설칫 상세페이지 이동한 뒤, 사용자 확인 후 진행됩니다. ( A를 설치하시겠습니까? )
> (1) 기구매 상품인 경우 자동설치 (기존에 설치되어 있어도 재설치)
> (2) 무료 상품이고, 구매이력이 없는 경우 구매 이력 자동 생성 후 자동설치
> (3) 유료인 경우, 결제페이지로 이동 ( 자동 설치 미진행이므로, 사용자 확인 창은 불필요 )

<br>

## 상품 검색뷰 Reference

> 명령어 `common/search/{검색어}`

|Parameter|Type|Mandatory|Limit |sample|Description|    
|-----|-----|-----|-----|-----|-----|
|검색어|String|M|20 byte|`네이버앱`|검색어 입력|

<br>

## 업데이트 요청 및 단축URL Reference

> 명령어 `common/product/bg_update/{product id}`

|Parameter|Type|Mandatory|Limit |sample|Description|    
|-----|-----|-----|-----|-----|-----|
|product id|String|M|숫자 10자|`0000252337`|상품의 PID (숫자형)|

<br>

## referrer 통계 조회하기

> 명령어 `onestore://common/{개별 연동 명령어}?refType=(Int)&referrer=(STRING)&callerType=(INT)`

|refType|referrer|callerType|비고|
|-----|-----|-----|-----|
|1|package name|7: Android app<br />8: 웹브라우저<br />9: 문자메시지(SMS)<br />10: 푸시메시지(GCM 등)<br />11: 광고 네트워크 (T-AD 등)|App에서 호출시에는 PKG네임, 그외의 경우에는 URL (UTF-8) 타입으로 호출하기를 권장함.|
|2|URL|상동|상동|
|3|제휴사명 + PID|15|별도로 제휴사 마케팅을 하는 경우, 사용하기를 권장함.|

<br>

# Server side API

## packageName 으로 PID 및 버전명 확인하기 

> 명령어 `http://m.onestore.co.kr/mobilepoc/api/getAppVersion.omp?pkgNm={패키지네임}&deviceModelCd={모델명}&osVer={OS버전}`

**Request Parameters**

|Parameter|Type|Mandatory|Limit |sample|Description|    
|-----|-----|-----|-----|-----|-----|
|pkgNm|String|M|`??100`|`com.nhn.android.search` |  App의 Package name|
|deviceModelCd|String|`O|`??100`|`SM-N920S` |단말의 모델명|
|osVer|String|O|5|`6.0.1`| 단말의 OS버전|

**Response Parameters**

|Parameter|Type|Mandatory |sample|Description|    
|-----|-----|-----|-----|-----|
|menuId|String|M|`DP04202`|상세 카테고리 코드|
|menuNm|String|M|`정보/상식`|상세 카테고리 네임|
|game|T/F|M|`false`|게임 카테고리 인지 아닌지 여부|
|result| - | M | - | - |
|desc|String|M|`success`|결과 메시지|
|code|String|M|`000`|결과 코드 (하단 참고)|
|prodId|String|M|`0000252337`|상품 PID 아이디|
|title|String|M|`네이버 - NAVER`|상품명|
|verNm|String|O|`7.3.2`|Version Name, 디바이스 이름, OS버전을 등록해야만 나옴|
|verCd|String|O|`732`|Version Code, 디바이스 이름, OS버전을 등록해야만 나옴|
|topMenuId|String|M|`DP30`|최상위 카테고리 코드|
|topMenuNm|String|M|`앱`|최상위 카테고리 네임|
|sellerNm|String|M|`NAVER Corp.`|판매자 명|

**모델명을 넣지 않았을 떄, Response**

```{json}
{
    "menuId": "DP04202",
    "game": false,
    "result": {
        "desc": "success",
        "code": "000"
    },
    "verNm": "",
    "verCd": "",
    "topMenuId": "DP30",
    "topMenuNm": "앱",
    "menuNm": "정보/상식",
    "sellerNm": "NAVER Corp.",
    "prodId": "0000030320",
    "title": "네이버 - NAVER"
}
```


**모델명을 넣었을 떄, Response**

```{json}
{
    "menuId": "DP04202",
    "game": false,
    "result": {
        "desc": "success",
        "code": "000"
    },
    "verNm": "7.3.2",
    "verCd": "732",
    "topMenuId": "DP30",
    "topMenuNm": "앱",
    "menuNm": "정보/상식",
    "sellerNm": "NAVER Corp.",
    "prodId": "0000030320",
    "title": "네이버 - NAVER"
}
```
