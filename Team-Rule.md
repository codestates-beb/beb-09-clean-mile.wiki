### [그라운드 룰]

1. 10시 스탠드 업 미팅 (전날 작성한 코드 설명, 오늘 목표)
2. 5시 진행도 공유 (카메라 ON)
3. 바른 말 고운 말 사용하기
4. 개인사정이 생길 경우, 팀원들에게 미리(오전 중으로) 알리기
5. 질문이 있는 경우, 디스코드 또는 줌에서 바로 호출
6. 오류 발생 시, 일단 해결하려고 노력해보고 30분 이상 붙들고 있지 말 것. 그리고 오류 제보 채널에 오류 로그를 복사 붙여넣기 또는 화면 캡쳐하여 올리고 줌으로 호출

### [깃허브 브랜치 관리 규칙]

1. main, dev 브랜치는 팀장이 직접 관리 (팀장 허가 필요)
2. pull request를 작성하면 디스코드 또는 줌으로 팀장 호출
3. 브랜치 merge가 완료되면 팀장은 팀원들에게 공지
4. 브랜치 자동 생성 설명
    1. 브랜치를 생성하기 위해서 먼저 리포지토리 상단에 있는 `Issues` 탭을 선택
    2. New Issue → Issue Task Card (Get Started) 선택
    3. Task 카드를 작성하고 오른쪽에 있는 labels 칸에서 enhancement를 선택 (나머지도 적당히 채워줍시다)
    4. Submit new issue → `feat/[이슈 번호]`이름으로 새로운 브랜치 자동 생성

### [커밋 메시지 규칙]

```
Fix: 올바르지 않은 동작을 고친 경우
Add: 파일 또는 새로운 기능 추가가 있을 때
Remove: 코드나 파일의 삭제가 있을 때
Update: 기존의 코드를 수정, 추가, 보완
Refactor: 전면 수정
Rename: 이름 변경 (디렉토리, 파일, 함수, 변수 등)
```

> `git commit -m "Add 영어로 제목 적기"`
> 

### [커밋 순서]

1. git add .
2. git commit "커밋 메시지"
3. git fetch origin dev
4. git rebase origin/dev
5. git push origin 작업중인 브랜치
6. 브랜치에서 작업을 마친 경우, pull request 생성

### .gitignore 기본 설정

```
node_modules
.env
config.json
package-lock.json
.DS_Store
```

> .env를 ignore하는 대신 .env.example로 어떤 값이 필요한지 명시
> 

### 필수 기술 스택 및 버전 정보

```
1. node - v16.14.0
2. npm - v9.6.4
3. docker, docker compose
4. discord, zoom
```

### Linter

```
- VSCode Prettier extension 사용
- 1 tab = 공백 4칸
```