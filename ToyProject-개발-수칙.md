# Toy Project 개발 수칙

## 사전준비

* 자신의 프로필을 정확하게 입력하고, 사진을 등록합니다.

누가 PR을 올렸는지, 누가 Comment를 달은 건지 확실히 알 수 있도록 자신의 프로필을 입력하고 사진을 등록합니다.

* 어떤 걸 개발할지 충분히 상의합니다.

서로가 그리는 프로젝트가 다르지 않도록 충분히 상의한 후에 개발을 진행합니다.

## 개발 전

* Milestones을 먼저 등록합니다.

자신이 진행할 큰 주제에 대해서 기간을 정해 milestone을 등록합니다.

* 자신이 개발할 부분의 issue를 등록합니다.

Issue를 등록할 때, 형식에 맞춰 작성합니다. Wiki 참조 ( 새로운 기능, 버그 수정 )

새로운 기능 템플릿 : https://github.com/gomyk/ToyProjectApp/wiki/Develop-Issue-Template

버그 수정 템플릿 : https://github.com/gomyk/ToyProjectApp/wiki/Bug-Fix-Issue-Template

* issue를 등록한 후 이에 맞는 Label과 Milestone을 Issue에 부여합니다.

Label은 추후에 상의 후 정의 (Document, Develop, Bug, Review please, hard, easy ... )

* 모든 개발은 develop 브랜치에서 진행한다.

모든 개발은 develop 브랜치에서 개발할 브랜치를 따로 따서 진행을 한다. 브랜치 명은 Label과 같이 상의한다.

(develop-feature#4/Add-Daum-Map-API, develop-bug#2/Fix-Map-Bug ... )

* 개발할 때 진행할 명령어 순서
```
git checkout origin develop 
git pull --rebase origin develop
git checkout -b 새로운 브랜치명
```

## 개발

* 코드는 CamelCase를 따르도록 합니다.

* 함수는 동사, 변수는 명사로 너무 줄임말을 쓰지 않도록 합니다.

* 모든 코드에는 이유가 있어야 합니다. 그냥 짠 코드는 삼가해주세요.

## 개발 후 Commit 및 Pull Request

* Commit은 하나의 기능이나, 한 부분을 작성하고나서 합니다. (무조건 한개의 커밋에 때려박지 않기)

하나의 기능을 만들거나, 수정한 경우마다 Commit을 생성해야 되돌리기도 쉽고 수정한 부분을 보기에도 쉽습니다.
한방에 Commit하고 merge하면 코드 리뷰어도 힘들고, 나중에 자신도 보기 힘듭니다.

* Commit 메세지는 어느정도 포맷에 맞춰서 작성합니다.

설명은 한글로 할 수도 있지만 제목은 영어로 작성하고, 제목과 내용은 한 줄 띄어서 작성합니다.
그리고 등록된 이슈와 관련되어 Commit 메세지를 작성할 수 있습니다.

키워드 #이슈번호 -> "Close #2 - Update README.md" 와 같이 작성하면 등록되어 있던 2번 issue가 자동으로 close 됨

```
Close #4 - Add Daum Map Api

* Daum Map API의 MapView 적용
```

* Pull Request 시에 카톡에 남겨서 리뷰를 부탁합니다.

메일을 잘 안볼 수도 있으니, Pull Request한 후에 카톡에 남겨서 리뷰를 부탁합니다.

## Pull Request 코드리뷰

* 코드는 코드일 뿐 기분 나빠하지 말자.

* 다른 사람이 나의 코드에 의견을 제시하는 것은 언제나 긍정적으로 생각합시다.
