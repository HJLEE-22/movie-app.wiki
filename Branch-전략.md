
## Movie-App은는 총 5가지 종류의 branch를 사용 합니다.

### Master branch

- 제품으로 출시되는 브랜치 입니다.
- 배포(Release) 이력을 관리하기 위해 사용 합니다.

### Develop branch

- 다음 출시 버전을 개발하는 브랜치 입니다.
- ‘Develop’ 브랜치를 기반으로 개발을 진행 합니다.

### Feature branch

- 신규 기능 개발을 위한 브랜치 입니다.
- ‘Develop’ 브랜치에서 분기하여 작업 후 작업이 완료되면 Develop 브랜치에 병합(merge) 후 Feature 브랜치는 삭제 합니다.
- 브랜치 네이밍은 [feature/기능요약] 형식을 사용합니다. EX) feature/login

### Release branch

- 이번에 출시할 버전을 관리하는 브랜치 입니다.
- ‘Develop’ 브랜치에서 배포할 기능이 완성되면 분기하여 배포를 위한 최종적인 버그 수정, 문서 추가 등 릴리스와 직접적으로 관련된 작업을 수행합니다.
- 브랜치 네이밍은 [release-*] 형식을 사용합니다. EX) release-3.2

### Hotfix branch

- 현재 배포된 버전의 버그픽스를 위한 브랜치 입니다.
- 급히 수정할 버그 발생시 ‘Master’ 브랜치에서 분기후 작업을 진행 합니다. 버그 수정 후 ‘Develop’, ‘Master’ 브랜치에 병합 합니다.
- 브랜치 네이밍은 [hotfix-* ] 형식을 사용합니다. EX) hotfix-3.2.1

## 기능 개발하기

### 두가지 신규 기능의 추가가 필요해 개발을 진행 합니다.

1. 형주님이 ‘Develop’ 브랜치에서 ‘feature/로그인’ 브랜치를 분기하여 작업 합니다.
2. 민구님이 ‘Develop’ 브랜치에서 ‘feature/회원가입’ 브랜치를 분기하여 작업하고 있습니다.
3. 형주님이 개발중인 feature/로그인 브랜치의 작업이 완료 되면 develop에 병합(merge) 합니다.
4. 민구님은 ‘develop’ 브랜치에 신규 기능이 추가되었으니 작업중인 ‘feature/회원가입’ 브랜치에 병합(pull)하고 conflicts들을 처리 합니다.
5. 민구님의 회원가입 기능이 완료되면 작업한 ‘feature/회원가입’ 브랜치를 ‘develop’ 브랜치에 병합(merge) 합니다.
6. 다음버전으로 배포를 위한 기능이 구현되어 ‘develop’ 브랜치에서 분기한 ‘release-1.1’ 브랜치를 생성 합니다.
7. ‘release’ 브랜치에서 배포를 위한 최종적인 버그 수정, 문서 추가 등 릴리스와 직접적으로 관련된 작업을 수행 합니다.
8. ‘master’ 브랜치에 release 브랜치를 병합(merge)하고 새로운 버전을 배포 합니다.

4번 작업을 수행하는 이유는 회원가입 기능이 완료되어 ‘develop’ 에 머지하는 시점에 conflict 들을 처리하는것보다 다른 작업을 진행중인 ‘feature/회원가입’에 먼저 병합하여 conflict를 처리하는것이 보다 안전하다고 판단했기 때문입니다.

### movie-app의 git-flow는 이 그림과 같습니다.

![git-flow_overall_graph](uploads/3b28c49cb0619aeee65f3eebb4954f4d/git-flow_overall_graph.png)