# 종류
## Main Camera

## Camera

# Inspector
![image](https://user-images.githubusercontent.com/113516890/233331860-9c1fc421-ae13-4bda-b7ee-b4e6f481e4d9.png)
* Clear Flags: clear Flags : 여백을 어떻게 처리할건지 결정한다. 여백은 아무런 오브젝트가 없을 때의 공간을 의미한다.
  * Skybox: 따로 지정한 게임 맵 영역 외부의 화면
  * Soild Color: 단색
  * Depth only: 투명
  * Don't clear: 이전 프레임을 지우지 않음 (잔상이 남음)
* Background: 카메라 안의 모든 요소를 그렸고, Skybox도 다 그려서 더 이상 그릴 오브젝트가 없을 경우 여백에 적용될 색상. Skybox를 사용할 경우 Skybox의 색에 맞게 사용하는 것이 좋다.
* Projection: 원근감을 설정한다. Perspective는 원근감을 표현하여 3차원처럼 느끼게 해주고, Orthographic은 원근감이 없어 2차원 공간처럼 만들어 준다.
* Size: Orthographic
* FOV(Field of View) Axis: 시야각의 축을 선택할 수 있다. 수평 시야각과 수직 시야각 둘중 하나의 시야각을 조절할 수 있다. 
* FOV(Field of View): 시야각을 조절한다. 위에서 선택한 시야각을 조절한다.