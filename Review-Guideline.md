# 개요 

본 문서는 ONE store의 상픔 검증의 기준과 관련 내용을 설명 합니다. 
검증 기준에 부합하지 않는 경우 상품은 반려될 수 있으니 __**반드시 준수**__ 해주시기 바랍니다.

# System 검증 

## Application은 Private Key로 Signing 되었는가? 

## Application 변경 등록(검증요청)시 VersionCode(manifest file)값이 상위 값으로 업데이트 되었는가? 

* VersionCode는 binary 별로 Checking
* 이전 검증결과가 승인(합격)인 경우, VersionCode 값이 이전 값 보다 상위 값으로 지정되어야 함
 * 기준가이드: [[Android Signing시 유의사항 안내>>FAQ_Tools||anchor="androidsigning"]]

# 유해성 검증 Android Signing시 유의사항 안내 

## 외부 심의기관의 심의를 통과하였는가? 

* 영상물, 간행물, (청소년 이용불가 등급)게임물 등은 각 법률에서 정하는 사전심의기관의 심의를 득해야 함
 * 기준가이드: [T store 게임물 자율 심의 시행 안내](http://dev.tstore.co.kr/devpoc/support/news/noticeView.omp?noticeId=6836)


## 허용불가 Application으로 개발되지 않았는가? 

* 사용자에게 불편을 초래하거나 심각한 Network 장애를 발생시키는 대용량 서비스 제공불가
* ONE store를 제외한 타 마켓으로 이동 또는 이동을 유도하는 링크 및 이미지/텍스트 제공불가

## 불건전한 내용이 포함되지 않았는가? 

* 반국가/반사회적/인종차별적인 내용이 없어야 함
* 국제관계 훼손 내용이 없어야 함
* 사행성, 폭력 및 범죄행위 묘사 내용이 없어야 함
* 사회질서. 미풍양속 훼손 내용이 없어야 함
* 선정성, 청소년 유해 내용이 없어야 함
 * 방송통신위원회 [인터넷내용등급 기준 Level 2 (15세 이용가)](http://www.safenet.ne.kr/rstan.do)에 준하여 서비스 가능

# 동작 검증 

## Installation은 정상 처리되었는가? 

* 바로가기 아이콘이 정상적으로 설치되어야 함

## 실행부터 종료까지 전반적인 Application 구동이 정상적인가? 

* 실행 시 Application 초기화면으로 이동되어야 함
* Application 내 모든 기능에 대한 동작이 정상적으로 실행되어야 함
* 종료 시 단말의 홈 화면으로 이동 되어야 함
* Application 실행 중 일반적인 진행이 아닌 개발자 의도에 의한 동작일 경우는 반드시 해당내용을 '검증 시나리오' 파일에 기재하여야 함
 * 해당내용으로 고객 VOC 및 문제발생시 품질에 대한 책임은 개발사에 있음

## 연속적, 복합적인 Key 입력 및 터치 시 정상 동작 되는가? 


## 실행 중 Call, SMS Alarm시 정상 동작되는가? 

* Call, SMS 수신 시 사용자가 수신정보를 인지할 수 있어야 함
* Call 수신 시 Application 배경음이 종료되어 정상적인 통화가 가능하여야 함
* Call 종료 후 Application으로 복귀 되어야 함

## 실행 중 UI Mode Switch시 정상 동작되는가? 

* UI Mode 변경 지원되는 단말에 한하며 Mode 변경 시 정상 동작되어야 함

## Application내 ARM 기능이 정상 적용되었는가? 

* Plug-in 형식의 ARM 의 경우 최신버전의 ARM Plugin이 적용되어야 함.
 * [[ARM Library 및 가이드 다운로드>>Tools_ARM||anchor="download"]]
*   T store 등록정보(ARM사용여부)와 Application ARM 적용 정보가 일치하여야 함
*   Application의 AID 정보와 ARM에 적용 된 AID 정보가 일치하여야 함

## (% name="policy" %) 개인정보 및 위치정보 수집과 활용에 대하여 고객에게 확인 고지의무를 준수하고, 동의 메뉴를 구현 하였는가? 

* 위치정보를 서버에 저장 및 제 3자에게 제공하는 서비스의 경우는 ‘위치기반서비스 사업자 신고필증’을 첨부하여야 함
* Application 실행 시 첫 화면(서비스 이용 전, 정보 수집 전)에 개인정보 수집에 대한 고지 및 동의절차를 구현하여야 함
* 동의는 별도의 버튼 등을 통해 사용자가 선택 할 수 있는 UI로 구현하여야 함
* 개인정보 수집 동의 시 수집하는 정보 목록 및 그 목적을 포함하여야 함 
개인정보를 제공받는 자 / 개인정보 이용목적 / 개인정보의 항목(성명, 주민등록번호, 전화번호, 휴대폰번호, E-mail 등) / 개인정보 보유 및 이용기간 등
 * 기준가이드: [[공지] 위치기반 Application 위치정보 수집 상품등록/검증 안내](http://dev.tstore.co.kr/devpoc/support/news/noticeView.omp?page.no=1&orderValue=&orderType=&noticeId=6392)

## 청소년 이용불가 게임물의 경우 Application 실행 시 첫 화면에 이용등급 및 내용 정보가 표시되었는가? 

* ONE store에 등록된 이용등급기준 정보와 Application 내 이용등급이 일치하여야 함

## 인앱결제 API가 정상적으로 적용되었는가? 

* 최신 버전의 API가 적용되어야 함
* 인앱결제 API 외 자체 결제 기능 제공불가(단, 실물거래, T store B2B2C 서비스는 허용)
* 등록된 인앱결제 상품 정보와 Application에 구현된 메뉴 정보가 일치하여야 함
* 등록된 과금액과 실제 발생한 과금 로그의 정보가 일치하여야 함
* 인앱 결제(인앱결제 API에서 제공화면) 전 금액 안내 및 고객확인 절차 팝업이 구현되어야 함
ex) 방패 아이템 구매는 3,000원이 결제됩니다. 결제하시겠습니까? (확인 / 취소)
Cash 10,000점 충전하시겠습니까? 현금 3,000원이 결제됩니다. (확인 / 취소)
* 인앱 상품유형(소멸성, 영구성, 기간성 등) 등록 시 용도에 맞지 않게 구현되어 고객에게 과도한 요금 부과 의도가 있는 경우 제공불가
 * [In-app결제 API 및 가이드](./IAP-Developer-Guide)

## Application 내에 바이러스 또는 악성코드가 포함되어 있는가? 

* 모바일 시큐리티 솔루션(AMS)을 통한 바이러스 검출여부 확인