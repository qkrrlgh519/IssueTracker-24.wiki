- 출처 : [https://woowabros.github.io/experience/2017/10/30/baemin-mobile-git-branch-strategy.html](https://woowabros.github.io/experience/2017/10/30/baemin-mobile-git-branch-strategy.html)
- 우아한형제들 배달의 민족 프론트 개발팀
- 브랜치 전략

<br/>

## 1. Git Repository 구성 살펴보기

### 1. 총 3부분

- Upstream Remote Repository (이하 Upstream Repository)
- Origin Remote Repository (이하 Origin Repository)
- Local Repository

### 2. Upstream Repository

- 개발자들이 공유하는 저장소
- 최신 소스코드가 저장되어 있는 원격 저장소

### 3. Origin Repository

- Upstream Repository를 Fork한 원격 개인 저장소

### 4. Local Repository

- 내 컴퓨터에 저장되어 있는 개인 저장소

### 5. 워크플로우

1. Local Repo에서 작업을 완료한 후 작업 브랜치를 Origin Repo에 push
2. GitHub에서 Origin Repo에 push한 브랜치를 Upstream Repo로 merge하는 Pull Request를 생성하고 코드리뷰를 거친 후 merge 진행
3. 다시 새로운 작업을 할 떄는 Local Repo에서 Upstream Repo를 pull한다. 

### 6. 워크플로우 구조의 이유

- 개발자들의 실험정신을 펼치기 위해서
- 모두가 공유하는 Repo에서 실험하기에는 위험이 있고, Fork한 Repo를 두면 부담없이 원하는 실험을 해볼 수 있다.
- 무엇보다 이런 구조로 가져갔을 때 개발자가 해야 할 작업들이 중앙집중식 워크플로우보다 일이 늘거나 크게 복잡해지지도 않았다.

<br/>

## 2. 작업을 할 때 지켜야할 서로 간의 약속

1. 작업을 시작하기 전에 JIRA 티켓을 생성 (이슈)
2. 하나의 티켓은 되도록 하나의 커밋으로 합니다. (이슈)
3. issue를 생성해서 그 issue의 JIRA 티켓급의 단위로 분리해서 개발을 진행한다. (우리에 맞게)
4. 커밋 그래프는 최대한 단순하게 가져갑니다.
5. 서로 공유하는 브랜치의 커밋 그래프는 함부로 변경하지 않습니다.
6. 리뷰어에게 꼭 리뷰를 받습니다.
7. 자신의 Pull Request는 스스로 merge 합니다.

<br/>

## 3. Git-Flow 전략 간단히 살펴보기

- 항상 유지되는 메인 브랜치 (master, develop)
- 일정 기간 동안만 유지되는 보조 브랜치 (feature, release, hotfix)

### 1. 총 5가지의 브랜치가 존재

- master : 제품으로 출시될 수 있는 브랜치
- develop : 다음 출시 버전을 개발하는 브랜치
- feature : 기능을 개발하는 브랜치
- release : 이번 출시 버전을 준비하는 브랜치
- hotfix : 출시 버전에서 발생한 버그를 수정하는 브랜치

### 2. 일반적인 개발 흐름

1. master와 develop 브랜치 존재 (develop 브랜치는 master에서부터 시작된 브랜치)
2. devlop 브랜치에서는 상시로 버그를 수정한 커밋들이 추가된다.
3. 새로운 기능 추가 작업이 있는 경우 develop 브랜치에서 feature 브랜치를 생성한다.
4. feature 브랜치는 언제나 develop 브랜치에서부터 시작하게 된다.
5. 기능 추가 작업이 완료되었다면 feature 브랜치는 develop 브랜치로 merge 된다.
6. develop 브랜치에 이번 버전에 포함되는 모든 기능이 merge 되었다면 QA를 하기 위해 develop 브랜치에서부터 release 브랜치를 생성한다.
7. QA를 진행하면서 발생한 버그들은 release 브랜치에 수정된다.
8. QA를 무사히 통과했다면 release 브랜치를 master, develop 브랜치로 merge 한다.
9. 마지막으로 출시된 master 브랜치에서 버전 태그를 추가한다.

### 3. 개발 흐름을 보며 떠오른 생각

- 6.의 흐름을 본다면 배포할 버전을 미리 명시하고, 그 버전에는 구현되어야 할 기능은 어떤 것인지 명시를 하고 시작하는 것 같다. 그리고 그 버전에서 구현되어야 할 기능이 다 만족이 되면 release 브랜치를 생성해서 배포 준비를 하는 것 같다.

<br/>

## 4. Git-Flow를 이렇게 하고 있어요.

- Repositories
    - Upstream (Upstream Repository)
    - Origin (Origin Repository)
- Branches
    - feature-user (사용자 관련 기능을 구현하는 feature branch)
    - bfm-100_login_layout (사용자 관련 기능 중 레이아웃 작업 branch)

### 1. 티켓 처리하기

- 관리되는 브랜치들이 늘어남에 따라 어느 브랜치에서 작업을 해야 하는지 항상 주의해야 한다.
- '하나의 티켓은 되도록 하나의 커밋으로 한다'라고 했기 때문에 기능을 구현하기 전에 여러 개의 티켓으로 작업을 먼저 나누게 된다.
- 나눠진 작업 티켓 중 '로그인 레이아웃 생성'이라는 티켓이 있고, 이 티켓을 처리한다고 가정해보자.
1. upstream/feature-user 브랜치에서 작업 브랜치(bfm-100_login_layout)를 생성한다.
    - (feature−user)] git checkout -b bfm-100_login_layout —track upstream/feature-user
2. 작업 브랜치에서 소스 코드를 수정한다.
3. 작업 브랜치에서 변경사항을 커밋한다.
    - (bfm-100_login_layout)]$ git commit -m "BFM-100 로그인 화면 레이아웃 생성"
4. 만약 커밋이 불필요하게 여러 개로 나뉘어져 있다면 squash를 한다. (커밋 2개를 합쳐야 한다면)
    - 하나의 작업을 여러번에 걸쳐서 커밋을 할 때가 있는데 하나의 커밋으로 묶어버리고 싶을때 사용한다.
    - (bfm-100_login_layout)]$ git rebase -i HEAD~2
5. 작업 브랜치를 upstream/feature-user에 rebase한다.
    - (bfm-100_login_layout)]$ git pull —rebase upstream feature-user
6. 작업 브랜치를 origin에 push한다.
    - (bfm-100_login_layout)]$ git push origin bfm-100_login_layout
7. GitHub에서 bfm-100_login_layout 브랜치를 feature-user에 merge하는 Pull Request를 생성한다.
8. 같은 feature를 개발하는 동료에게 리뷰 승인을 받은 후 자신으 Pull Request를 merge한다. 만약 혼자 feature를 개발한다면 1~2 명의 동료에게 리뷰 승인을 받은 후 Pull Request를 merge 한다. 
- 4, 5번의 작업을 수행하는 이유는 커밋 그래프를 단순하게 가져가고 의미있는 커밋들로 관리하기 위해서이다.

### 2. develop 변경사항을 feature로 가져오기 (Optional)

- 작업을 할 때 브랜치의 수명은 되도록 짧게 가져가는 게 좋지만, feature 브랜치에서 기능을 완료하는 데 해야 할 작업들이 많아서 오래 걸리는 경우들이 있다.
- 그러다 보면 develop에 추가된 기능들이 필요한 경우가 종종 생기게 된다. 그럴 때는 feature 브랜치에서 develop의 변경사항들을 가져와야 한다.
1. feature-user 브랜치에 upstream/develop 브랜치를 merge 한다.
2. upstream/develop의 변경사항이 merge된 feature-user를 upstream에 push 한다.

### 3. 완료된 기능을 이번 출시 버전에 포함시키기

- 드디어 feature-user 브랜치에서 작업하던 기능이 완료되었다. 이젠 feature 브랜치를 이번 출시 버전에 포함시키기 위해서 develop에 merge 해야 한다.'
1. develop 브랜치에 upstream/feature-user 브랜치를 merge 한다.
2. upstream/feature-user 기능이 merge된 develop를 upstream에 push 한다.

### 4. QA 시작하기

- 이번 버전에 포함되어야 할 기능들이 모두 완료되었다. 이제부터 출시 담당자가 해야 할 일이 많다.
- 출시 담당자는 QA를 시작하기 위해 먼저 release 브랜치를 생성하고, upstream에 push하여 release 브랜치를 공유한다.
1. release-1.0.0 브랜치를 생성
2. release-1.0.0 브랜치를 upstream에 push 한다.

### 5. QA 중 버그 수정하기

- 개발을 완료한 후 QA 중 버그가 발생하지 않으면 좋겠지만 항상 생각지 못한 예외 상황들이 발생하게 됩니다. 예외 상황이 발생할 때마다 버그 티켓이 하나씩 생성되는데 이 티켓들을 모두 해결해야만 앱을 출시할 수 있습니다.
- 버그 티켓들도 티켓이기 때문에 "티켓 처리하기"와 같은 방법으로 처리합니다.
1. release 브랜치에서 버그 티켓에 대한 브랜치를 생성한다.
2. 버그를 수정한다.
3. 작업 브랜치에서 버그 수정 사항을 커밋한다.
4. 작업 브랜치를 origin에 push 한다.
5. GitHub에서 bfm-101_bug_login_id_max_length 브랜치를 release-1.0.0에 merge하는 Pull Request를 생성한다.
6. 동료에게 리뷰 승인을 받은 후 자신의 Pull Request를 merge 한다.

### 6. 앱 출시

- 발생하는 버그들을 모두 수정했다면 이젠 출시를 준비해야한다.
- release 브랜치를 master 브랜치와 develop 브랜치에 merge하고 마지막으로 master 브랜치에서 버전 태그를 달아준다.
1. release 브랜치를 최신 상태로 갱신한다.
2. release 브랜치를 develop 브랜치에 merge 한다.
3. develop 브랜치를 upstream에 push 한다.
4. release 브랜치를 master 브랜치에 merge 한다.
5. 1.0.0 태그를 추가한다.
6. master 브랜치와 1.0.0 태그를 upstream에 push 한다.