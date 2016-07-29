
# 개요 

본 문서는 개발자가 ONE스토어 개발자센터에 자신이 개발한 Android Application을 등록/판매를 할 경우 해당 Application에 대한 불법 복제/유통/변조를 방지하고자 할 때, ONE스토어 개발자센터에서 제공하는 Application DRM(이하 ARM)을 적용하기 위해 필요한 가이드를 제공하고자 한다.


## <span name="download">검증툴 다운로드</span>

* <a class="c_btn"> [검증툴 다운로드 | zip](http://dev.tstore.co.kr/devpoc/reference/attach/ARM_Developer_release_apk.zip/TstoreDevCenter/Tools_ARM)</a>


# 용어 및 정의 

> 본 문서의 용어 및 정의는 [레퍼런스](./Tools_Reference)를 참고한다. 


# ONE스토어 개발자센터 2세대 2세대 ARM Overview

[[image:ARM01.gif||style="margin-right: auto; margin-left: auto; display: block;" width="440"]]


ONE스토어 개발자센터 2세대 ARM 은 ONE스토어를 통해 유통되는 Application 들에 대해서, 불법 복제 및 변조를 방지하는 ONE스토어 개발자센터의 전용 Application DRM 솔루션이다.
어
사용자가 ONE스토어 개발자센터를 통해 2세대 ARM 이 적용된 Application 을 구매한 후 해당 Application 을 실행할 경우, 해당 사용자가 실행하려는 Application을 구매했는지, 적절한 사용 권한을 가지고 있는지를 확인한 다음 암호화된 코드를 해제하여 실행한다. 
불법 유통된 Application 이나 권한을 부여 받지 못한 사용자는 해당 Application 을 실행할 수 없고, 코드가 암호화된 상태로 존재하기 때문에 이에 대한 불법 변조가 불가능하다.

2세대 ARM 이 적용된 APK(SS-APK)가 실행되면 해당 단말에 설치되어 있는 ARM Client Service 모듈과 연동을 통해서 사용자의 Application 실행 권한 여부를 체크하고, 적합한 권한을 보유한 경우 해당 Application의 실행을 허가하고 실행 가능하도록 암호화된 코드의 복호화를 수행한다. 
Device에서 2세대 ARM 처리를 위한 구성요소는 크게 다음과 같다.

* ONE스토어 개발자센터 ARM Client Loader
    * Application 내 ARM 적용 시 추가되는 ARM Module
    * ARM Service 와 연동하여 권한 체크 및 실행 여부에 따른 처리를 수행.
* ONE스토어 개발자센터 ARM Service v3.0
    *  권한에 따른 실행 제어를 관리하는 Android Service 형태의 Contents Provider
    *  2세대 ARM 이 적용된 Application 실행 시 Application 내 적용된 Client Loader 와 연동하여 권한 체크 및 실행 여부 판별.


[[image:ARM01.png||style="margin-right: auto; margin-left: auto; display: block;" width="440"]]
[그림 1-1] ONE스토어 개발자센터 2세대 ARM 동작 방식 

위 그림은 ONE스토어 개발자센터 2세대 ARM 이 Application 개발자가 상품 등록 시 어떻게 적용되며, 사용자가 Application 을 구매/실행하는 과정에서 어떻게 동작하는지를 간략하게 설명한다.

우선 Application 개발자는 판매하고자 하는 상품을 ONE스토어 개발자센터의 보안 센터에서 제공되는 ARM 적용 버튼을 통해 ARM을 적용할 수 있다. 
이 때 개발자는 Signing 여부를 선택할 수 있는데 선택하지 않은 경우는 S-APK(Secure-APK), 선택한 경우는 SS-APK(Signed Secure- APK)가 생성되어 다운 받을 수 있다. 
ARM 적용 버튼을 선택하는 시점에 Application 내 코드 암호화가 이루어지며, 코드 복호화 및 실행을 위한 ARM Client Loader 가 탑재된다. 
이 후 상품 판매를 위해 개발자가 최종 Signing 된 SS-APK 를 ONE스토어 개발자센터 상품 등록 과정에 따라 최종 Binary 로 등록 한다. 
ONE스토어 고객이 2세대 ARM 이 적용된 상품을 구매하여 설치/실행 시 해당 상품에 적용된 ARM Client Loader 가 ARM Service 와 연동하여 코드를 복호화하고 권한에 따른 실행을 제어한다.

## 실행 권한 부여 라이선스 관리 

2세대 ARM 이 적용된 상품을 실행할 때 정상 구매 여부를 확인하기 위하여 최초 1회 네트워크 연결이 필요하며, 정상적인 구매 이력이 확인된 경우 단말 내 라이선스를 저장한다. 
이 후 단말 내 라이선스가 없는 경우에만 네트워크 연결을 통해 정상 구매 여부를 확인한다.

## ONE스토어 개발자센터 ARM 요구 권장사항 및 제한사항 

**권장 및 제한사항**

1. Application 내 암호화/복호화 기반의 보안 솔루션 적용 시 ONE스토어 개발자센터 2세대 ARM 이 호환되지 않을 수 있다. (ex. HoseDex2Jar)
1. 개발자가 Signing 을 직접 수행하는 경우, SS-APK 를 등록하는 과정에서 signing & zipalign 외 추가적인 APK 변경은 권장하지 않는다)


**APK 파일 정보 변경에 따른 개발 가이드**

1. ONE스토어 개발자센터 2세대 ARM 적용 시 APK 내부 암호화 적용으로 인하여 APK 파일 정보변경이 발생한다.
1. 상품 내 위/변조 방지를 위한 APK 물리적인 파일 정보를 확인하는 기능이 적용된 경우 오동작 할 수 있다. (파일 사이즈, CRC, Code-Signing 체크 등)
1. Code-Signing 을 체크하는 로직이 Shared-Library(SO) 에 구현된 경우 아래와 같은 방식으로 적용 가능
 *  P-APK 개발 시 체크로직을 SO 에 구현
 *  P-APK 에 ARM 을 적용하여 S-APK 다운로드
 *  S-APK 를 Code-Signing, Zip-Align 하여 SS-APK 제작
 *  Code-Signing 체크 로직을 수정하여 SO 재빌드
 *  SS-APK 내에 있던 SO 파일을 재빌드된 SO 파일로 교체
 *  수정한 SS-APK 를 다시 Code-Signing, Zip-Align
 *  최종 작업이 완료된 SS-APK 를 ONE스토어 개발자센터 Server 에 상품 등록


> 체크하는 로직이 Java로 구현된 경우는 ONE스토어 개발자센터 2세대 ARM의 기술 특성 상 권장하지 않음.


# ARM 적용 절차 

[[image:ARM02.gif||style="margin-right: auto; margin-left: auto; display: block;"]]
\\[그림 2-1] ARM 적용 절차 

개발자가 자신이 개발한 Application에 ONE스토어 개발자센터 2세대 ARM 을 적용하기 위한 절차는 [그림 2-1]과 같으며 각 절차 별 상세 사항은 아래와 같다.

## 개발자 사이트 보안 센터 

개발자 사이트의 보안 센터 페이지 접속한다.

[[image:[그림 2-2] 개발자 사이트 – 보안 센터 접속.PNG||style="display: block; margin-left: auto; margin-right: auto;" width="440px"]]
[그림 2-2] 개발자 사이트 – 보안 센터 접속 

## 시스템 자동 적용 방식 선택(2세대 ARM) 

시스템 자동 적용 방식 선택 > 확인 버튼


[[image:[그림 2-3] 보안 센터 – 시스템 자동 적용 방식 선택 후 확인.png||style="display: block; margin-left: auto; margin-right: auto;" width="440px"]]
[그림 2-3] 보안 센터 – 시스템 자동 적용 방식 선택 후 확인 



## ARM 적용 및 서명 요청 

개발자는 암호화 대상 APK 파일을 등록한다.


[[image:[그림 2-4] 보안 센터 –APK 파일 등록.png||style="display: block; margin-left: auto; margin-right: auto;" width="440px"]]
[그림 2-4] 보안 센터 – APK 파일 등록 


개발자는 암호화 후 자동 서명(Signing)을 선택할 수 있으며 이를 위해 Keystore 파일을 등록해야 한다. 
(등록된 Keystore 은 서명 후 서버에서 삭제되며 보관되지 않는다.)
만약 Keystore 파일을 등록하지 않으면 서명되지 않으며 개발자가 직접 서명 작업을 해야 한다. ([[Signing & Zipaling 방법>>Tools_ARM||anchor="signing"]] 참고)

(((
[[image:[그림 2-5] 보안 센터 – APK 파일 등록 및 서명(Signing) 정보 입력.png||style="display: block; margin-left: auto; margin-right: auto;" width="440px"]]
[그림 2-5] 보안 센터 – APK 파일 등록 및 서명(Signing) 정보 입력
)))

[[image:[그림 2-6] 보안 센터 –ARM 적용 과정.PNG||style="display: block; margin-left: auto; margin-right: auto;" width="440px"]]
[그림 2-6] 보안 센터 –ARM 적용 과정

## SS-APK(Signed Secure APK) or S-APK 다운로드 

ARM 적용이 완료되면 암호화 및 서명이 적용된 SS-APK 를 다운로드 받을 수 있다. 단, 서명 정보를 입력하지 않았다면 서명이 적용되지 않은 S-APK 를 다운로드 받을 수 있다.

[[image:[그림 2-7] 보안 센터 – ARM 적용된 SS-APK 다운로드.PNG||style="display: block; margin-left: auto; margin-right: auto;" width="440px"]]
[그림 2-7] 보안 센터 – ARM 적용된 SS-APK 다운로드

## 상품 등록 절차 

* 상품현황 탭에서 상품 등록을 진행한다.

[[image:[그림 2-8] 상품 등록관리 – 상품 등록 버튼 선택.PNG||style="display: block; margin-left: auto; margin-right: auto;" width="440px"]]
[그림 2-8] 상품현황 – 상품등록 버튼 선택

* 상품등록 > 상품명 입력 > Application ID 발급 확인
AID(Application ID) : ONE스토어 개발자센터에서 개별 Application 에 부여하는 고유 식별자로써 ARM 이 적용된 Application 을 구동 시 ARM 서비스에서는 해당 ID 에 부여된 라이선스 정보를 가지고 사용자의 실행 권한 및 실행 가능 여부를 판단한다.

[[image:[그림 2-9] 상품 등록관리 – 신규 등록 및 Application ID 발급 확인.PNG||style="display: block; margin-left: auto; margin-right: auto;" width="440px"]]
[그림 2-9] 상품현황 – 신규 등록 및 Application ID 발급 확인

* 상품 등록 > 판매정보, 가격정보 입력 > 파일정보 입력
개발자는 상품 등록에 필요한 정보를 입력하고 파일정보 탭에서 ARM 적용여부를 “예”로 체크 후 실제 바이너리 파일(SS-APK) 을 등록

[[image:[그림 2-10] 상품현황 – 파일정보 입력 및 바이너리 파일 등록.PNG||style="display: block; margin-left: auto; margin-right: auto;" width="440px"]]
[그림 2-10] 상품현황 – 파일 정보 입력 및 바이너리 파일 등록

* 바이너리 등록 확인
 * 바이너리 파일을 업로드 하는 과정에서 SS-APK 의 유효성을 검증한다. 개발자는 바이너리 업로드 시에 SS-APK 가 맞는지 반드시 확인한다.

[[image:[그림 2-11] 상품현황 – 바이너리 파일 등록 확인.PNG||style="display: block; margin-left: auto; margin-right: auto;" width="440px"]]
[그림 2-11] 상품현황 – 바이너리 파일 등록 확인

# 검증 요청 

* 판매정보, 가격정보, 파일정보, In-App정보를 모두 입력하면 검증정보로 이동이 가능하다.> 검증요청

[[image:[그림 2-12] 상품현황 – 검증요청 버튼 클릭.PNG||style="display: block; margin-left: auto; margin-right: auto;" width="440px"]]
[그림 2-12] 상품현황 – 검증요청 버튼 클릭 

# 개발자 Self 검증 

* 개발자는 자신의 Self Test 단말번호 등록할 수 있다.
 * 보안센터> Test 단말 관리>정보 입력 (※ SS-APK를 생성한 계정)

[[image:[그림 2-13] Self 검증 – ARM 보안센터  ARM Test 단말 관리.PNG||style="margin-right: auto; margin-left: auto; display: block;" width="440"]]
[그림 2-13] Self 검증 – App 보안센터 > Test 단말 관리

[[image:[그림 2-14] Self 검증 - ARM Test 단말 관리.PNG||style="margin-right: auto; margin-left: auto; display: block;" width="220"]]
[그림 2-14] Self 검증 - ARM Test 단말 정보 관리

* SS-APK(Signed Secure APK) 를 Test 단말에 설치 > 설치 확인
 * Signing & Zipalign 이 수행되지 않은 S-APK 는 설치 불가능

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

[[image:ARM15.png||style="margin-right: auto; margin-left: auto; display: block;" width="440"]]
[그림 2-15] Self 검증 - adb install로 SS-APK 설치 

[[image:ARM16.png||style="margin-right: auto; margin-left: auto; display: block;" width="220"]]
[그림 2-16] Self 검증 - Test 단말 번호로 등록된 단말에서의 실행 시 성공 

[[image:ARM17.png||style="margin-right: auto; margin-left: auto; display: block;" width="220"]]
[그림 2-17] Self 검증 - Test 단말 번호로 등록되지 않은 단말에서의 실행 시 실패 

# Appendix 

## (% id="signing" %) Signing & Zipalign 가이드(%%) 

* 시스템자동적용방식적용
 * 원본 APK에 적용되었던 signing 정보가 변경되므로, 상품 판매 및 기존 상품 업데이트 제공을 위해 별도의 signing 적용이 필요
 * Signing 이후 Zipalign 을 반드시 수행
* 자동 서명을 적용하지 않는 경우 ARM 적용 안내 시 제공되었던 팝업(아래 Box)의 내용을 참조하여 Jarsigner 및 Zipalign 을 다음과 같이 수행
* 보안센터에 KeyStore 파일을 전송하여 암호화를 진행할 경우 별도의 signing & zipalign 을 수행할 필요는 없음.
￼￼
[[image:[그림 3-1] Signing & Zipalign - Jarsigner로 Signing 수행.PNG||style="display: block; margin-left: auto; margin-right: auto;" width="440px"]]
[그림 3-1] Signing & Zipalign - Jarsigner로 Signing 수행 

[[image:ARM302.png||style="display: block; margin-left: auto; margin-right: auto;" width="440px"]]
￼[그림 3-2] Signing & Zipalign - Jarsigner로 Signing 수행 

[[image:ARM303.png||style="display: block; margin-left: auto; margin-right: auto;" width="440px"]]
￼[그림 3-3] Signing & Zipalign - Zipalign 수행 3.2. Signing & Zipalign 확인 사항 

* Signing
 * JAVA JDK 설치 및 환경변수 설정이 필요

[[image:ARM304.png||style="display: block; margin-left: auto; margin-right: auto;" width="440px"]]
[그림 3-4] JDK 환경변수 설정 

[[image:ARM305.png||style="display: block; margin-left: auto; margin-right: auto;" width="440px"]]
[그림 3-5] Jarsigner, Keytool 확인 

* P-APK(원본)를 ARM 적용시킨 S-APK 는 signing 이 되지 않은 상태이며 다음과 같이 확인한다

[[image:ARM306.png||style="display: block; margin-left: auto; margin-right: auto;" width="440px"]]
[그림 3-6] S-APK sign 여부 확인 

* Signing 을 위한 Key 는 다음과 같이 확인한다.

[[image:ARM307.png||style="display: block; margin-left: auto; margin-right: auto;" width="440px"]]
[그림 3-7] Keystore 확인 

* 설치된 JDK 버전이 7 이상인 경우, Signing 시 signature, digest(-sigalg & -digestalg) Option 을 반드시 추가하도록 한다.(((
{{box}}
{{html clean="false"}}

<pre class="brush: java">
jarsigner -verbose -sigalg MD5withRSA -digestalg SHA1 -keystore [my-release- key.keystore] [my_application.apk] [alias_name]
</pre>
{{/html}} 
{{/box}}
)))

* Signing 이 정상적으로 수행되었는지 다음과 같이 확인한다.(((
[[image:ARM308.png||style="display: block; margin-left: auto; margin-right: auto;" width="440px"]]
[그림 3-8] Signing 여부 확인 
)))
 * 보다 자세한 사항은 다음 URL을 참조하도록 한다.
[http://developer.android.com/tools/publishing/app-signing.html](http://developer.android.com/tools/publishing/app-signing.html)

* Zipalign
 * [android-sdk 설치 경로]\tools 경로를 환경변수로 설정하거나 zipalign(Window 의 경우 zipalign.exe)파일을 Command 를 실행시킬 위치로 복사한다.
 
[[image:ARM309.png||style="display: block; margin-left: auto; margin-right: auto;" width="440px"]]
￼￼￼￼[그림 3-9] zipalign 파일 확인

 * Zipalign 은 반드시 Signing 이후에 수행한다. Zipalign 된 APK 를 다시 Signing 한다면 이후에 최종적으로 Zipalign 을 다시 수행해야 한다.

 
￼￼￼￼￼`zipalign -v 4 [your_project_name-unaligned.apk] [your_project_name.apk]`
￼

[[image:ARM310.png||style="display: block; margin-left: auto; margin-right: auto;" width="440px"]]
[그림 3-10] zipalign 수행 확인

* 보다 자세한 사항은 다음 URL을 참조하도록 한다
[http://developer.android.com/intl/ko/tools/help/zipalign.html](http://developer.android.com/intl/ko/tools/help/zipalign.html)