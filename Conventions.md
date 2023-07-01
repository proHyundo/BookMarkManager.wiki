# Branch Stragety

## git-flow 3 branches

- type : master, develop, feature
- master : 배포
- develop : 완료된 작업
- feature : 기능 단위 작업

---

# Issue Convention

## Label types

|Label Name|Explain|
|----|----|
|💻 BackEnd|Related to BackEnd|
|🚨 Bug|Something isn't working|
|🔗 Chore|Updating grunt tasks etc(build, dependencies, config...); no production code change|
|🎨 Design|UI design development|
|✏️ Documentation|Improvements or additions to documentation|
|➖ Duplicate|This issue or pull request already exists|
|🛠 Feature|Functional development(Add, Update, Modify, Remove)|
|💻 FrontEnd|Related to FrontEnd|
|❤ Help wanted|Extra attention is needed|
|💻 Infra|Related to Infra like Database|
|⚠ Invalid|This doesn't seem right|
|❓ Question|Further information is requested|
|♻ Refactoring|Refactoring|
|🚀 Release|New release|
|💡 Suggestion|Suggest new feature or request|
|💊 Test|Related to Test (Add, Refactor...etc)|

## Issue Title

```
<Type><Scope>: <행위><서술>
```

- Type : Label 중 대표성을 띄는 것 하나를 선택
- Scope : 선택사항으로, 해당 이슈가 속한 (클래스, 메서드, 패키지 등) 범위를 선택
- 행위 : Add, Update, Delete, Create, FIx 등 행위로 문장을 시작하며, 첫 글자는 대문자.

## Issue Body Template

```
## 📌 목적 / 이슈 내용

> 내용

## 📝 상세 내용

- 내용

## ✔ 체크 리스트
- [ ] 내용

## 💡 비고

- (참고 사항 및 레퍼런스)
- 내용
```

---

# Commit Convention

## Commit Title

```
<type><scope>: <Subject>
```

- 제목에는 변경한 내용과 이유 설명 (어떻게보다는 무엇 & 왜를 설명)
- 제목 첫 글자는 대문자
- 한 커밋에는 한 가지 문제만!

### Type

type 유형 | 의미
-- | --
feat | 새로운 기능 추가
fix | 버그/에러 수정
docs | 문서 수정
style | 코드 formatting, 세미콜론 누락, 코드 유의미한 변경이 없는 수정.
refactor | 프로덕션 코드 리팩토링
test | 테스트 코드, 리팩토링 테스트 코드 추가
chore | 빌드 테스크 수정, 패키지 매니저 설정 그 외 기타 수정 ex) .gitignore
design | CSS 등 사용자 UI 디자인 변경
comment | 필요한 주석 추가 및 변경
rename | 파일 또는 폴더 명을 수정하거나 옮기는 작업 만인 경우
remove | 파일을 삭제하는 작업만 수행한 경우
!HOTFIX | 급하게 치명적인 버그를 고쳐야 하는 경우



## Commit Body Template

```
## 📌 목적 / 이슈 내용

> 내용

## 📝 상세 내용

- 내용1
- 내용2
- 내용3

## ✔ 체크 리스트
- [ ] 체크1
- [ ] 체크2
- [ ] 체크3

## 💡 비고

- (참고 사항 및 레퍼런스)
- 내용
```

---

# PR Convention

## PR Title
- 하나의 커밋일 경우 해당 커밋 메시지와 동일하게 작성한다.
- 여러 커밋이 포함된 경우 요약되어야 한다.
- 단일 이슈일 경우 <Subject> ‘공백’ (#이슈번호), 복수 이슈일 경우 쉼표로 구분하여 이슈 번호를 적는다.

## PR Range
- 작은 단위의 PR 을 생성하자.
- 300~400 줄 이하를 권장하며 최대 1000 줄을 넘어가지 않도록 한다.

## PR Body Template

```
Resolves #{이슈-번호}
<!--
e.g. Resolves #10 / Resolves #123,#345,#456 / Resolves #없음
-->

## Issue Define
<!-- 해당 이슈를 정의/설명해 주세요 -->
- 

## Summary of resolutions or improvements
<!-- 해결/개선 사항을 요약해 주세요. 이미지를 첨부해도 좋습니다. -->
- 

## Request for Reviews
<!-- 어떤 부분을 중점으로 리뷰해 주었으면 하나요? -->
- 

### Reference

<!-- 참고 자료 -->
- 

---

### RCA Rule

r: 꼭 반영해 주세요. 적극적으로 고려해 주세요. (Request changes)  
c: 웬만하면 반영해 주세요. (Comment)  
a: 반영해도 좋고 넘어가도 좋습니다. 그냥 사소한 의견입니다. (Approve)


<!-- Title Convention
- 하나의 커밋일 경우 해당 커밋 메시지와 동일하게 작성한다.
- 여러 커밋이 포함된 경우 요약되어야 한다.
- 단일 이슈일 경우 <Subject> ‘공백’ (#이슈번호), 복수 이슈일 경우 쉼표로 구분하여 여러 이슈번호를 적는다.
-->
```
