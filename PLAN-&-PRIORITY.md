### 1. 뷰 만들기 (동작하는 & 디자인 고려)
   1. 상품 목록 화면 구성 & Mock-up data
   2. 상품 상세 화면 구성 & Mock-up data
   3. 로그인 페이지 (이후)
### 2. Asset (Image Set, Color Set) 미리 정의하기
   1. 색상 업데이트
   2. 이미지 업데이트
### 3. Caching Image 저장하는 유틸리티 만들기
   1. FileManager를 사용합니다.
   2. 모든 핵심 기능은 Service 클래스를 사용합니다.
   3. Repository를 통해 Service에 접근할 수 있습니다.
   4. Repository에 접근할 수 있는 객체는 Model들로 한정합니다. 레포지토리와의 접점이라는 의미로 MiddleWare라는 이름으로 부릅니다.
   5. ViewModel은 Model의 추상타입에만 접근합니다.
### 4. Swift Lint 설정을 업데이트 한다.
   1. 모든 기본 설정을 그대로 따라갈 수 있도록 합니다.
   2. 아래의 룰은 예외로 하고 제외합니다.
     - trailing_whitespace
### 5. 네트워크 프로그래밍 (URLSession)
   1. 깃헙 OAuth 로그인 (UserDefaults) - 수요일 수업..
   2. AppleId 로그인 (UserDefaults)
   3. 데이터 받아오기 (GET)
      1. base end-point
      2. 상세 상품 구조
### 6. 동시성 프로그래밍
### 7. 상품 상세화면 전환
   1. 주문 동작 (POST)
### 8. 메인 페이지, 상세 페이지 간 Model 구조 정의
   1. Decodable, decode 메소드 구현
   2. Encodable, encode 메소드 구현