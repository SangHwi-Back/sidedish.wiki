## 0. Ground 규칙
1. 스크럼 시간 10:00
2. 회고 시간 17:40
3. 회의 시간 (때에 따라 유동적으로 조정)
- 월요일 (11:00)
- 화요일 (14:00)
- 수요일 (16:00)
- 목요일 (12:00)
- 금요일 (16:00)

## 1. 브랜치 전략
<img width="441" alt="branch" src="https://user-images.githubusercontent.com/95578975/163741471-4a9f767d-16ec-4a96-89af-ed505f7aa58a.png">


## 2. Commit Message 작성 규칙
```
[커밋 타입] 커밋 제목 (SangHwi-Back/sidedish#이슈번호)

- 세부 내용1
- 세부 내용2
    - 세부 내용 2-1
    
예시) [Feat] 기능 추가 (#1)
```

예시 : 이슈번호가 1번일 경우

```[Feat] Test Commit (SangHwi-Back/sidedish#1)```

참고링크 : [Link PR to issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/linking-a-pull-request-to-an-issue#linking-a-pull-request-to-an-issue-using-a-keyword)

## 3. Commit Convention
| 커밋 타입  | 설명                                          |
| ---------- | --------------------------------------------- |
| `FEAT`     | 새로운 기능 추가                              |
| `FIX`      | 버그 수정                                     |
| `DOCS`     | 문서 작업 수정                                |
| `REFACTOR` | 코드 리팩토링                                 |
| `STYLE`    | 코드 컨벤션 수정 (함수/변수명 변경 포함)      |
| `TEST`     | 테스트 코드 작성                              |
| `CHORE`    | 소스 코드를 건들지 않는 작업 (빌드 업무 수정) |
| `DESIGN`   | 디자인 (스토리 보드) 작업                     |

## 4. 이슈 템플릿

```
💡 issue
- 작업 내용

📝 todo
☑️ 작업 내용 1
☑️ 작업 내용 2
```

## 5. Pair Programming 규칙 ( 4/18[월] ~ 4/20[수] 까지 유지 )

* 각자 구현한 부분을 설명(상세히)하고
* 설명한 코드를 토대로 각자의 의견을 말한 뒤 코드를 같이 수정해 나가는 방식으로 진행한다.
* 추가 될 코드에 대한 상호 이해와, 놓칠 수 있는 실수를 잡아내는 것이 목표.