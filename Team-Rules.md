## Pull Request 형식

#### [Client] / nickname / CRUD: 내용 <br>
ex) [Client] / quokka / update: Readme

<br>

**Merge는 평일 오전 10시, 오후 6시 하루 두번 규칙적으로 실행 --> 발생 할 수 있는 conflict 최소화**<br/>
단, 필요에 의해 팀 내 공지 후 원하는 시간에 merge 가능

<br>

## Commit Message 형식

1. Fix
> Fix A <br>
: A를 수정합니다.

<br>

> Fix A in B <br>
: B의 A를 수정합니다. 

<br>

> Fix A to B <br>
: B를 위해 A를 수정합니다. 

<br>

2. Add
> Add A <br>
: A를 추가합니다. 

<br>

> Add A for B <br>
: B를 위해 A를 추가합니다. 

<br>

> Add A to B <br>
: B에 A를 추가합니다.

<br>

3. Remove
> Remove A <br>
: A를 삭제합니다.

<br>

> Remove A from B <br>
: B에서 A를 삭제합니다.

<br>

4. Use
> Use A <br> 
: A를 사용합니다.

<br>

5. Refactor
> Refactor A <br>
: A를 전면 수정합니다.

<br>

6. Simplify
> Simplify A <br>
: A를 단순화 합니다.

<br>

7. Update
> Update A to B <br>
: A를 B로 업데이트 합니다.

<br>

** 추가 설명 필요시 여러 라인으로 줄바꿈하여 작성 ** <br/>
** 한국어 / 영어 혼용 가능 ** <br/>
** Remote dev branch에도 꼭 푸쉬하기 (백업용) ** <br/>
<a href="https://blog.ull.im/engineering/2019/03/10/logs-on-git.html">참고사이트</a> <br/>

<br>

## Issue 형식
[사전조건]
Issue 해결에 필요한 사전 요건 기재
 [절차]
해당 issue가 발현되기 전까지의 flow 기재 

Ex) 
1. 관리자 로그인
2. 대시보드 > 가상리소스 현황 > 작업명 선택
3. 가상화 서비스 > 가상 서버 > 보안그룹 화면 진입
4. 보안그룹명 선택
5. 규칙 수정가능 여부 확인

 [수행결과]
Issue 해결을 위한 실질적인 해결책 기재 

[기대사항]
Issue 해결 후 기대되는 사항 기재

<br>

## branch 이름 형식
- feat / login
- fix / readme

<br>

## 변수 (camelCase)
- ex) clientLogin, userLogout ...

<br>

## 폴더 이름 (LowerCase)
- ex) components, reducers, actions...

<br>

## 파일 & 생성자 이름 (PascalCase)
- ex) SuperFood, RealBBang ...

<br>

## Node & Npm Version
- `node: v14.17.1`
- `npm: v6.14.13`

<br>

## Code style synchronization
- Prettier
- ESLint(예정)

<br>

## 그 외 규칙
- 평일 10시, 18시 두 차례에 걸쳐 Merge 진행
- 다른 팀원에게 요청 사항이 있는 경우, 디스코드 / 이슈카드 등을 통하여 전달
- 저녁 시간은 18시 ~ 20시로 설정
- 50분 코딩, 10분 휴식 권장