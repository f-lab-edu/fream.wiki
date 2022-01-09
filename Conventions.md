
# Git

## Branch

### 브랜칭 전략

[Github-Flow](https://guides.github.com/introduction/flow/#:~:text=GitHub%20flow%20is%20a%20lightweight,where%20deployments%20are%20made%20regularly.) 를 사용한다.

- `main` : 프로젝트의 주 브랜치로, 상시 배포할 수 있는 상태여야 한다.
- 그 외 브랜치
    - 연관된 이슈가 있을 때: `<issue_number>`-`descriptive_name` - [참고 링크](https://deepsource.io/blog/git-branch-naming-conventions/)
        - `<issue_number>` 는 작업과 직접적으로 연관된 레포지토리 내 이슈의 번호를 적는다.
        - `<descriptive_name>` 은 하이픈('-')으로 연결되고, 이슈를 짧게 표현할 수 있는 단어여야 한다. 단어 사이에 하이픈은 최대 두 개까지 사용할 수 있다.
        - 예시: `15-implement-user-service`
    - 이슈가 없는 경우: <descriptive_name> (적용되는 규칙은 위와 같다)

## Commit

[Conventional Commits 1.0.0](https://www.conventionalcommits.org/ko/v1.0.0/) 내용을 따른다.

### 구조

```
<타입>[적용 범위(선택 사항)]: <설명>

[본문(선택 사항)]

[꼬리말(선택 사항)]
```

### Commit Header Type

1. **fix:** 코드베이스에서 버그를 패치하는 `fix` *타입* 의 커밋. Semantic versioning 의 `PATCH` 와 관련이 있을 때 사용.
2. **feat:** 코드베이스에서 새 기능이 추가되는 `feat` *타입* 의 커밋. Semantic versioning 의 `MINOR` 와 관련이 있을 때 사용.
3. **BREAKING CHANGE:** `BREAKING CHANGE:`이라는 꼬리말을 가지거나 타입/스코프 뒤에 !문자열을 붙인 커밋은 단절적 API 변경(breaking API change) 있다는 것을 의미하며, Semantic versioning 의 `MAJOR` 와 연관이 있다. 어떤 커밋 타입이라도 BREAKING CHANGE는 해당 커밋의 일부가 될 수 있습니다.
4. `fix:`와 `feat:` 이외의 다른 *타입* 도 허용된다.
    1. [Angular 의 컨벤션](https://github.com/angular/angular/blob/22b96b9/CONTRIBUTING.md#type)을 따르기로 한다.  
        - **build**: Changes that affect the build system or external dependencies (example scopes: gulp, broccoli, npm)
        - **ci**: Changes to our CI configuration files and scripts (example scopes: Travis, Circle, BrowserStack, SauceLabs)
        - **docs**: Documentation only changes
        - **perf**: A code change that improves performance
        - **refactor**: A code change that neither fixes a bug nor adds a feature
        - **style**: Changes that do not affect the meaning of the code (white-space, formatting, missing semi-colons, etc)
        - **test**: Adding missing tests or correcting existing tests
        - **chore**: Changes to the build process or auxiliary tools and libraries such as documentation generation. 
5. `BREAKING CHANGE:<description>` 이외의 *꼬리말* 을 규정 할 수 있으며 다음과 비슷한 컨벤션을 따를 수 있다. **[git trailer format](https://git-scm.com/docs/git-interpret-trailers)**.

### 참고 자료

- [git-style-guide](https://github.com/ikaruce/git-style-guide) - 브랜치, 커밋, 메시지, PR merge 와 관련된 기본적인 가이드 제공
- [git branch naming conventions](https://stackoverflow.com/questions/273695/what-are-some-examples-of-commonly-used-practices-for-naming-git-branches) - stackoverflow

# Application

## Versioning

[Semantic Versioning](https://semver.org/lang/ko/) 을 따른다.

```
X.Y.Z-build.0
| | | |--------- pre-release
| | |----------- Patch Version
| |------------- Minor Version
|--------------- Major Version
```

- 기존 버전과 호환되지 않게 API가 바뀌면 `MAJOR` 버전을 올린다.
    - 커밋 중 `BREAKING CHANGE` 가 포함된 경우
- 기존 버전과 호환되면서 새로운 기능을 추가할 때는 `MINOR` 버전을 올린다.
    - 커밋 중 `feat`  타입이 포함된 경우
- 기존 버전과 호환되면서 버그를 수정한 것이라면 `PATCH` 버전을 올린다.
    - 커밋 중 `feat` 타입이 포함되지 않은 경우
- 배포전 버전을 표기할 목적으로 pre-release를 사용한다.

## linting

[Google Java Style Guide](https://google.github.io/styleguide/javaguide.html) 를 따른다. 다른 설정은 그대로 사용하며, 인덴트만 **4 space**를 사용한다.

### IntelliJ Google Style 적용 방법

[인텔리제이 code style xml](https://github.com/google/styleguide/blob/gh-pages/intellij-java-google-style.xml)
                                                       
1. IntelliJ > Preferences(MacOS 기준 `Command + ,`) > Editor > Code Style > Java 메뉴로 진입
2. 상단의 Scheme 우측 메뉴(`Show Scheme Actions`) 클릭 
3. `Import Scheme` 클릭
4. `coding-style/intellij-java-google-style.xml` 파일을 열어 스키마 추가
5. 스키마 적용 후 *Tab size* 와 *Indent* 를 4로 변경  


