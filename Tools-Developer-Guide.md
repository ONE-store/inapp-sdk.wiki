
# 개요 

본 문서는 ONE스토어 앱의 URL Scheme 연동 및 각종 API를 설명을 한다. 

<br>

# ONE스토어 앱 URL Scheme 연동

모바일 애플리케이션 및 브라우저에서 ONE스토어 앱을 실행시키는 custom URL scheme을 사용해보세요. `http://`, `ftp://`, `market://` 과 같은 문자열을 url scheme이라 부릅니다. url scheme을 통해 앱이 실행되는 방식은 다음과 같습니다.

- 앱이나 웹페이지에서 하이퍼링크 클릭 시 url scheme이 system에 전달됨
- system에서 전달된 url scheme을 보고 실행 가능한 앱이 있는지 확인
- 해당 url scheme을 받을 수 있는 앱이 있다면 앱을 실행시키며 이 url을 함께 전달
- 앱이 실행되면서 url에 포함된 내용을 참조해서 특정 기능을 수행함

> 웹 페이지에서 url scheme을 이용해 ONE스토어 앱을 실행하는 경우, 앱이 미설치된 경우의 예외 처리를 구현해야 합니다.

<br>

## URL 스킴 구성

### 앱/게임 상세호출   

상품뷰는 각 이통사스토어 Client가 해당 product ID의 대한 상세보기 화면으로 이동합니다. (단일 상품의 상세 보기 화면)

> 상세 내용은 [레퍼런스](./Tools-Reference)를 참고한다. 

**규격**
```{http}
onestore://common/product/{상품PID}?view_type={값}

```

**샘플**
```{http}
onestore://common/product/0000252337?view_type=1

```


#### Common 또는 특정 스토어 지정

ONE스토어 연동규격은 기본적으로 이통 3사를 모든 클라이언트를 지원하는 Common 규격을 권장합니다. Common 규격을 사용하는 경우, Store가 2개 이상 설치된 경우 [앱 선택창(Activity Chooser)](http://developer.android.com/guide/components/intents-filters.html#ForceChooser) 를 통해서 사용자가 선택하는 스토어로 연동됩니다. 


> 단, 각 스토어를 명시적으로 지정할 필요가 있는 경우는 `common` 대신 이통사 코드를 넣는다.
> 
> ```{http}
> onestore://[tstore|ollehmarket|uplusstore]/product/{상품PID}?view_type={값}
> ```

<br>

### 검색호출

검색뷰는 ONE스토어 앱이 해당 검색어에 대한 검색결과 화면으로 보여진다.

**규격**
```{http}
onestore://common/search/{검색어}

```

**샘플**
```{http}
onestore://common/search/네이버앱

```

<br>

### 업데이트 요청(자동설치)

앱/게임 상품의 업데이트 요청을 받아, 해당 상품이 최신 버전이 아닌 경우 자동으로 업데이트 버전을 다운로드 및 설치한다. 업데이트 요청을 하는 상품의 PKG명과 다운로드 할 상품의 PKG명이 동일한 경우에 동작한다.

> 유료앱은 구매이력이 이미 있는 경우에 동작한다. 
> 무료앱은 자동으로 구매처리를 하고 다운로드를 한다.

**규격**
```{http}
onestore://common/product/bg_update/{상품PID}

```

**샘플**
```{http}
onestore://common/product/bg_update/0000252337

```

<br>

### Shorten URL로 연동하기

ProductID를 활용해서 간단하게 앱 상세페이지 연동 주소를 생성할 수 있습니다. 

**규격**
```{http}
http://onesto.re/{productID}

```

**샘플**
```{http}
http://onesto.re/0000252337

```

> **기존 규격의 Redirects 처리**
> 
> 기존에 각 Store에서 개별적으로 사용하던 연동 규격은 자동으로 리다이렉트 처리됩니다. 
> 따라서 기존에 판매중인 상품의 경우, 별도로 추가 개발을 할 필요가 없습니다. 
> 
> |기존규격|리 다이랙트|신규규격|
> |-----|-----|-----|
> |![기존연동규격](https://github.com/ONE-store/inapp-sdk/wiki/images/OneStore004.png)|![리다이렉트](https://github.com/ONE-store/inapp-sdk/wiki/images/OneStore006.png)|![신규 규격](https://github.com/ONE-store/inapp-sdk/wiki/images/OneStore005.png)|
> 

<br>

### referrer 통계 조회하기

intent의 통계값이 필요한 경우, 아래 기준에 맞추어 명령어 뒤에 아래 항목을 공통으로 입력합니다.

> 상세 내용은 [레퍼런스](./Tools-Reference)를 참고한다. 


**규격**
```{http}
onestore://common/{개별 연동 명령어}?refType=(Int)&referrer=(STRING)&callerType=(INT) 

```

**샘플**

파이널판타지1(com.square_enix.android.finalfantasy_sp)에서 파이널판타지6(0000652407)다운로드 페이지를 연결하는 경우,

```{http}
onestore://common/product/0000652407?refType=1&referrer=com.square_enix.android.finalfantasy_sp&callerType=7

```


이벤트 웹페이지에서 파이널판타지6(0000652407)다운로드 페이지를 연결하는 경우, 

```{http}
onestore://common/product/0000652407?refType=2&referrer=http://goo.gl/tQu1mP&callerType=8
```

헝그리앱(0000309884)과 제휴를 통해서 파이널판타지6(0000652407)다운로드 페이지를 연결하는 경우,

```{http}
onestore://common/product/0000652407?refType=3&referrer=헝그리앱+0000309884&callerType=15
```

<br>

## 모바일 웹페이지에서 URL scheme 호출

html hyperlink reference로 위에서 정의된 custom url을 입력합니다. 사용자가 해당 link 선택시 아래와 같이 분기할 수 있도록 html page를 구성합니다.

### 앱 미설치 시 처리 방법 구현

앱이 있을 때는 바로 실행 가능하지만, 없을 때는 javascript timer를 사용해  `setTimeout`이 발생하는 경우, 모바일 웹 페이지나 구글플레이 등 다른 스토어로 분기시키는 방법을 사용합니다. (앱 미설치시, 페이지 이동 전에 잠시 오류 팝업이 보일 수 있습니다.)  아래는 스크립트 구성 예 입니다.

> 시스템 에러 메시지를 숨기기 위한 iframe 처리 등이 필요할 수 있습니다. intent scheme을 이용하면 좀 더 단순한 처리가 가능합니다. 

```{javascript}

var url = "onestore://common/product/0000252337?view_type=1"; 
var ONEstoreUrl = "http://onesto.re/0000252337" 

function onClickApp(url) { 
    var clickedAt = +new Date; 
                                               
    AppCheckTimer = setTimeout(function() { 
    if (+new Date - clickedAt < 2000){ 
        if (window.confirm("ONE스토어 앱 최신 버전이 설치되어 있지 않습니다. \n모바일웹 페이지로 이동합니다.")) 
        { location.href = ONEstoreUrl; } 
            }
    }, 1500);
}
    location.href = url; 

```

<br>

# Server side API

## packageName 으로 PID 및 버전명 확인하기 

이미 상품을 출시한 상태라면 패키지네임 `openAPI`를 통해서 PID와 각종 를 확인할 수 있습니다. 

> 상세 내용은 [레퍼런스](./Tools-Reference)를 참고한다. 

**Request 규격**
```{http}
http://m.onestore.co.kr/mobilepoc/api/getAppVersion.omp?pkgNm={패키지네임}&deviceModelCd={모델명}&osVer={OS버전}
```

**Request 샘플**
```{http}
http://m.onestore.co.kr/mobilepoc/api/getAppVersion.omp?pkgNm=com.nhn.android.search&deviceModelCd=SM-N920S&osVer=6.0
```

**Response 샘플**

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

