# 본 프로젝트 핵심 목표

## 0. 구현 관련 협의사항

1. Storyboard based View
2. MVVM Design Pattern
3. 프로그래밍 요구사항의 다음 항목들을 중점적으로 다룰 예정
  - Swift Lint
  - Network Login OAuth
  - Concurrency Programming

## 1. 필수적인 라이브러리에 관한 내용

* CocoaPods
  - CocoaPods 설치/제거하는 방법을 알아본다.
  - CocoaPods 로 의존성 관리를 하고 있는 프로젝트에 라이브러리 설치/제거 하는 방법을 알아본다.
  - CocoaPods 라이브러리가 설치된 프로젝트를 초기화 하는 방법을 알아본다.
* Swift Lint
  - Lint 관련 스크립트 파일 문법에 대해 학습합니다.
* Toaster
  - 사용방법을 알아본다.

## 2. Network

* Login ViewController 를 생성한다.
  - 자동 로그인 기능을 포함하여 1시간 동안 가능하도록 설정한다.
* HTTP 프로토콜 방식을 이용하여 REST-API를 Request/Response 한다.
  - 서버의 JSON 데이터를 받아오는 모델을 따로 만든다. 구성요소는 다음과 같다.
    - (GET) 메인반찬 JSON 요청
    - (GET) 국물요리 JSON 요청
    - (GET) 밑반찬 JSON 요청
    - (공통) JSON 응답을 받으면 각 세션 Collection View만 업데이트 하고 Toaster를 이용하여 메시지를 호출한다.
  - 모든 데이터는 각각(한꺼번에 X) 요청하여 응답받는다.
  - *URLSession 관련 프레임워크를 사용한다.*
  - 상세화면 요청은 상세화면 표시 직전에 요청한다.
* 로그인은 *OAuth* 혹은 *AppleId* 인증 방식을 적용한다.
  - OAuth의 경우 토큰을 저장하여 HTTP 요청에 보내는 방식을 적용한다.

```
서버 API

> 주의사항 : 백엔드가 있는 팀은 설계시 참고만 하고, 반드시 직접 API를 구현하세요. 동일하게 만들지 마세요

base end-point : https://api.codesquad.kr/onban/
메인반찬 : https://api.codesquad.kr/onban/main
국물요리 : https://api.codesquad.kr/onban/soup
밑반찬 : https://api.codesquad.kr/onban/side
상세 상품 구조 : https://api.codesquad.kr/onban/main/{detail_hash}
상세 상품 예시 : https://api.codesquad.kr/onban/main/HBDEF
```

## 3. Concurrency Programming

* *Image Download/Caching* 방식에 대해 조사하고 구현방법을 결정한다.
* JSON Data를 Request한 뒤 Image URL 부분만 분리해서 Image 파일을 다운로드 받는다.
  - *Image 파일 다운로드를 병렬처리로 한꺼번에 다운로드*할 수 있도록 구현한다. 아래 3개 중 하나를 선택한다.
    - GCD Queue
    - Download Task
    - Operation Queue
  - 다운로드 이후에 Application Support 용 디렉토리를 만들어서 Cache 디렉토리에 파일명으로 저장한다.
  - 이미 다운로드 된 이미지는 Cache에서 가져다 쓴다.
  - 다운로드가 필요할 경우 해당 이미지를 테이블 뷰 셀에 lazy하게 표시한다.
  - 다운로드/화면처리 스레드를 GCD Queue(혹은 Operation Queue)를 구분하여 처리한다.
  - Image 다운로드 중 다운로드 되고 있다는 표시를 할 수 있도록 한다.