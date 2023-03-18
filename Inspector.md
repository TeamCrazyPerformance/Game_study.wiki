# Inspector(인스펙터)란?
각종 게임 오브젝트, 에셋, 스크립트 변수 등의 값을 조절할 수 있는 창이다. 거의 모든 Unity 요소들의 설정과 요소들을 확인, 편집할 수 있다.

## 창의 위치와 닫혔을 때 여는 방법
![image](https://user-images.githubusercontent.com/113516890/226093985-97655a43-25f2-4e42-aa8b-745ea6c5f92a.png)
* 유니티를 설치 후 프로젝트를 만들어서 첫 물체를 생성, 선택하면 위 그림과 같이 오른쪽에 Inspector 탭이 뜬다.

* 상단 메뉴에서 Windows > General > Inspector를 선택
* 아무 창의 More 항목 메뉴(⋮)에서 Add Tab > Inspector를 선택

## Inspector 창 소개
![image](https://user-images.githubusercontent.com/113516890/226097598-84661132-d91b-4ba0-ac7d-5d3276eeec04.png)

Inspector에 뜨는 Component는 게임 오브젝트마다 상이하다. 위에 있는 Component들은 Cube의 Component들이다. 각 Component들은 삭제, 서로 간의 순서 변경, 추가 등이 가능하다. 원하는 Component를 끌거나 각 Property의 점 3개(...) 버튼을 눌러 순서를 조정할 수 있다. 삭제는 점 3개(...) 버튼을 눌러 삭제할 수 있다.

![image](https://user-images.githubusercontent.com/113516890/226098251-3c9b492f-84a8-44c7-ba85-b0362f43b309.png)

Inspector 창을 맨 밑으로 스크롤하여 Add Component를 눌러 Component를 추가할 수 있다. 스크립트의 경우 검색창에서 스크립트 명을 직접 입력해 검색할 수 있다.

# Script와 Inspector
## public 변수
![image](https://user-images.githubusercontent.com/113516890/226101678-687a868c-2c38-4f78-93cf-71c8c658d348.png)
![image](https://user-images.githubusercontent.com/113516890/226101953-5604892c-9238-40d3-862b-d2e1af7edca6.png)

Script의 Class 안에서 public 멤버 변수를 선언한 뒤 어떤 Object에 적용하면 위의 그림과 같이 Inspector 창에서 변수를 조절할 수 있게 된다. 조절한 변수는 해당 Object에서만 적용되며, 기본값을 수정하려면 Script 내에서 적용해야한다.

![image](https://user-images.githubusercontent.com/113516890/226104766-40d21964-049c-4099-b412-fffb357fc85c.png)
![image](https://user-images.githubusercontent.com/113516890/226104769-7df4df33-bcd4-4933-a7cb-6417bea13d80.png)

변수를 public으로 설정하고 싶지만 굳이 인스펙터에서 값을 수정해줄 필요가 없을 경우 해당 변수 위에 [HideInInspector]를 삽입하여 준다.

## private 변수

![image](https://user-images.githubusercontent.com/113516890/226104413-1cbeeacb-567b-442b-a76a-675c3a110a9f.png)
변수를 private로 설정하고 싶지만 보기 쉽게 Inspector 창에 표시하고 싶은 경우 private 키워드 대신 [SerializeField]를 삽입하여 준다.

## 특수한 Attribute
![image](https://user-images.githubusercontent.com/113516890/226103475-e4a006b0-3669-439d-9e67-b56d0fa11cab.png)

위의 사진처럼 스크립트에서 public 변수가 많아지면 내가 원하는 변수를 찾기 힘들고 조작도 귀찮아진다. 이런 불편함을 해소하기 위해 Script에서 특수한 Class를 사용하여 변수들을 보기 좋게 구분해줄 수 있다. 이러한 모든 Class는 브래킷 [] 내에 함수처럼 사용할 수 있다. 

### [Header (string)]
![image](https://user-images.githubusercontent.com/113516890/226103574-096750ff-8e75-42d3-b1ae-21ec06a09406.png)
![image](https://mblogthumb-phinf.pstatic.net/MjAxODEyMjdfMjU0/MDAxNTQ1ODgwNzgyMDcx.oNFCHX1XB2R_tKJYK0BCdDOMbLRCVJN9tJHpX0gFb30g.XUNQ8nXxZFgmb7AquJShrkFJCSkxbi78bqH9mb_k6iIg.PNG.2983934/3.PNG?type=w2)

Header Attribute을 사용하면 위 처럼 Header 속성을 기준으로 영역이 분할되고 타이틀이 달린다.

### [Space (float)]
![image](https://user-images.githubusercontent.com/113516890/226103696-9b060acd-c39e-4d1c-b9a7-f64a64da1b13.png)
![image](https://user-images.githubusercontent.com/113516890/226103700-56382a4a-e94e-4eff-993d-95613f42d8eb.png)

float에 적힌만큼 간격을 띄워주는 Attribute다.

### [Range (float, float)]
![image](https://user-images.githubusercontent.com/113516890/226104018-cd25d2a1-3a3a-4795-917d-54acbcc112be.png)
![image](https://user-images.githubusercontent.com/113516890/226104034-633426b6-fa04-492a-b1fa-d185d1b0a49b.png)

변수의 값을 슬라이더 형식으로 표시하고, 최소 및 최대 값을 정해주는 Attribute다.

### [Multiline (int)]
![image](https://user-images.githubusercontent.com/113516890/226104379-08831b52-d489-4b3f-89d5-7742c25d197b.png)
![image](https://user-images.githubusercontent.com/113516890/226104365-8643d021-2480-448d-9bfe-422536b73600.png)

문자열을 작성하기 편하도록 라인의 수를 늘려주는 Attribute다.

### [ToolTip (string)]
![image](https://user-images.githubusercontent.com/113516890/226104740-5c534669-b5d2-4b34-bbff-a5adca8caeb6.png)
![image](https://user-images.githubusercontent.com/113516890/226104747-a7923a53-d57f-4bc5-922e-72d2c6762e9c.png)

해당 변수 위에 커서를 올릴 경우 나타나는 툴팁을 설정하는 Attribute다.

### [System.Serializable]
![image](https://user-images.githubusercontent.com/113516890/226104877-7694546b-8db3-4cbb-8a6a-2c9925c52c3e.png)
![image](https://user-images.githubusercontent.com/113516890/226104880-a461f50b-8ffa-4b52-a613-68c29cc8d8cb.png)

클래스나 구조체 위에 이 Attribute를 쓰면 Inspector에 표시될 때 변수 왼편에 접고 펼 수 있는 삼각형 아이콘이 만들어진다. 펼치면 안에 있는 내용이 보여지며, 다시 접을 수 있다.