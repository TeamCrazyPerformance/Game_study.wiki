# 유니티 프로젝트를 위한 Github&Git 기본 설정
## 리포지토리
- 파일이 너무 크면 Git에 안 올라가기도 하니 "Add .gitignore" Unity 추가
- ![image](https://user-images.githubusercontent.com/50050003/228509899-938ee467-74be-46d8-a4a0-df651ec4e7b4.png)

## 원격에 올리기

## gitignore
- Unity에서 필수로 필요한 폴더는 Assets, Packages, ProjectSettings 3개
  - 나머지는 유니티 프로젝트 열면 자동으로 생성되는 파일들
  - 고로 삭제해도 되고 github에도 올릴 필요가 없다
  - github에 올리지 않도록 하는 것이 .gitingore파일

- .gitignore에 작성 할 목록
>Library/
>Logs/
>UserSettings/
>Temp/
>.vs/
>obj/
>.csproj
>.sln
>.vsconfig

- 필요 시 Test폴더도 push 후 추가
>Test/

## 프로젝트 관리
- Issues
  - Setting > General > Features > Issues 체크
  - ![image](https://user-images.githubusercontent.com/50050003/228512099-e7ed0f3b-1960-4f97-a220-4d2f6a1ac6a4.png)
  - 프로젝트 내 이슈를 올리는 곳
  - ![image](https://user-images.githubusercontent.com/50050003/228512860-eca88e4f-2926-4628-a1b2-766d53a93c03.png)

- Projects
  - Setting > General > Features > Project 체크
  -![image](https://user-images.githubusercontent.com/50050003/228511772-8c6ddb90-0eb6-46e7-8c89-f41134026d30.png)
  - ToDo리스트로 프로젝트 관리 하는 곳
  - ![image](https://user-images.githubusercontent.com/50050003/228513026-0c40964e-00f2-47f8-a7e7-19a2193b30e6.png)

- Discussions
  - Setting > General > Features > Discussions 체크
  - ![image](https://user-images.githubusercontent.com/50050003/228511821-831013fa-49af-46ea-b094-2a82b695bbb8.png)
  - 프로젝트 논의 사항 올리는 곳
  - ![image](https://user-images.githubusercontent.com/50050003/228513242-141b61d9-cc15-4b85-bfd8-9cf489d9bf0b.png)


- Wikis
  - Setting > General > Features > wiki 체크
  - ![image](https://user-images.githubusercontent.com/50050003/228511862-7eb1349f-a7ed-4e1b-9198-bfedde8a1531.png)
  - 회의록, 기획서, Reference 등 프로젝트 관련 문서 등을 올리는 곳
  - ![image](https://user-images.githubusercontent.com/50050003/228513452-0fb82006-4235-4fef-b6de-1ab93fcfb60a.png)

## 그외
- 유니티 버전 통일
- 다른 언어를 하는 사람도 있으니 문법 통일
- 브랜치 및 커밋 전략
- 머지 및 Branch protection rules
  - Setting > Code and automation > Branches > Branch protection rules로 main의 브랜치 보호
  - ![image](https://user-images.githubusercontent.com/50050003/228514441-027298c3-6e4f-406d-8fbe-b1cb2ebbac87.png)
- 저장, 패치, 커밋, 푸시 생활화

## 참고자료
- [gitignore 하는 방법](https://kotlinworld.com/269)
- [unity gitignore](https://velog.io/@honeyoung_0117/UnityFactory02)

## 19오성혁