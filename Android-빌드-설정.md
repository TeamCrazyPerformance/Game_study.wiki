## 필수 요소 설치
![image](https://github.com/TeamCrazyPerformance/Game_study/assets/113516890/ee04abc2-3431-4bb0-8e9f-67e92e93eb4d)

Android Build Support를 체크 한 뒤 Continue를 눌러 설치를 해준다.

## 플랫폼 변경
![image](https://github.com/TeamCrazyPerformance/Game_study/assets/113516890/380576cf-ac8d-44bc-b433-58239a871f16)

이 게임을 안드로이드 전용으로 만들어주기 위해 Build Settings에 들어간다.

![image](https://github.com/TeamCrazyPerformance/Game_study/assets/113516890/c09af7ab-a677-411a-abd7-ef3daf600652)

PC로 선택되어있는 플랫폼을 Android로 바꾸고 Swtich 플랫폼을 클릭한다.

## 프로젝트 설정
위의 화면에서 Player Settings를 누른다.

### Resoultion and Presentation
![image](https://github.com/TeamCrazyPerformance/Game_study/assets/113516890/b180afd3-8e97-4105-9e3a-07704800a1b8)
#### Orientation
Default Orientation에서 방향을 결정할 수 있다
* Auto Roatation: 자동 회전이 가능하다.
* Portrait: 세로 모드로 고정 된다.
* Portrait Upside: 거꾸로 된 세로 모드로 고정 된다.
* Landscape (Right/Left): 가로 모드로 고정이 된다.

### Other Settings
#### Configuration
![image](https://github.com/TeamCrazyPerformance/Game_study/assets/113516890/904c15fd-bb60-462a-ab91-8160d2053351)

Scrpiting Backend는 스크립트를 컴파일하는데 사용하는 알고리즘이다. ScvMono보다 IL2CPP가 성능과 보안 측면에서 우위이므로 해당 옵션을 선택한다. 그리고 게임이 64비트 프로세서도 지원하도록 Target Architectures에 ARM64를 선택한다.

## 빌드 
먼저 앱을 테스트할 안드로이드 스마트폰에서 개발자 옵션을 활성화 해야한다. 삼성 갤럭시 기준으로, `설정 > 휴대전화 정보 > 소프트웨어 정보`에 들어가 빌드 번호를 연타하면 개발자 옵션이 활성화 된다.

그리고 설정으로 나와서 개발자 옵션으로 들어가 디버깅 카테고리에서 USB 디버깅을 활성화한다. 이제 스마트폰을 잠금 해제한 상태로 USB로 연결한 뒤 Build를 누르면 자동으로 내가 만든 앱이 스마트폰에 설치된다.