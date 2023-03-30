# 종류
## Canvas
새 UI 오브젝트를 만들 때 반드시 UI의 부모 오브젝트에 이 Canvas가 있어야한다. 캔버스 없이 그림 없듯 UI도 마찬가지이다.
따라서 Rect Transform은 Scene 기준이 아닌 Canvas의 중앙이 좌표의 기준이 된다.

## Text 
흔히 알고 있는 로 제목이나 내용, 설명, 등을 쓸 때 사용한다. 처음에 Import TMP를 해야 텍스트가 표시된다.

### Inspector


## Image
png, jpg 등 우리가 흔히 알고 있는 이미지로 스프라이트를 담고 있어서 Texture2D를 사용한다면 스프라이트 변환 과정이 필요하다. 
프로젝트 안에 이미지를 넣었다면 Texture Type을 스프라이트로 변환 후 사용해야한다.

## Raw Image
위와 같이 표시는 이미지로 표시되지만, 안에 담고 있는 내용은 스프라이트가 아닌 Texture를 담고 있어서 변환 과정이 따로 필요 없다.
따라서 웹에서 이미지를 받아오는 스크립트를 사용하더라도 바로 Raw Image 텍스처에 넣어 표시할 수 있다.

## Button 
### Inspector

## Toggle 
![image](https://user-images.githubusercontent.com/113516890/227696662-8e3757c0-6eff-4856-926c-189a69c94113.png)

클릭시 체크 혹은 체크 해제를 하는 토글 Object다. 토글 체크/체크 해제시 일어날 이벤트를 스크립트로 연결할 수 있다.

### Inspector

## Slider
![image](https://user-images.githubusercontent.com/113516890/227697551-311f07a6-455c-4961-ae33-91b5699f095d.png)
슬라이더는 값에 따라 길이가 변하는 특성을 가지 Object로 볼륨, 등 수치로 된 값을 조절하거나 HP, 경험치 등을 표시하는데 유용하게 사용할 수 있다.

## Scrollbar
![image](https://user-images.githubusercontent.com/113516890/228739914-9cd19630-b683-40c2-8cce-35c2033bda4c.png)
마우스 휠키를 굴리거나 스크롤바를 사용해서 화면을 이동시킬 수 있다. 상위 계층 Object를 만든 다음 Scroll Rect를 추가한 뒤, 다른 UI를 이 계층에 속하도록 하여 스크롤이 되도록 만들 수 있다. 혹은 후술할 Scroll View를 사용하여 손쉽게 스크롤 바에 연결된 UI를 만들 수도 있다.

### Inspector
* Interactable: 체크를 하면 스크롤바가 외부 입력(마우스 스크롤, 클릭 후 끌어내리기, 키보드 방향키 등)과 상호 작용이 가능하다.
* Transition: 시각적으로 어떻게 반응하는지 색을 결정한다. 
* Navigation: 컨트롤 순서를 결정한다. 어떤 Object에 커서가 있을 때, 혹은 클릭했을 때 어떤 스크롤 바를 조절할지 결정한다. 보통 Automatic을 사용한다.
* Fill Rect: 컨트롤 배경 영역에 사용하는 그래픽 에셋을 지정할 수 있다.
* Handle Rect: 컨트롤의 슬라이딩 핸들(움직이는 부분) 부분에 사용하는 그래픽 에셋을 지정할 수 있다.
* Direction: 핸들을 드래그할 때 스크롤바의 값이 증가하는 방향이다. Left To Right, Right To Left, Bottom To Top, Top To Bottom 옵션이 있다.
* Value: 스크롤바의 초기 포지션 값으로, 범위는 0.0 ~ 1.0이다. 스크롤을 하면 이 값이 조절된다.
* Size: 스크롤바 핸들의 상대적 크기로 범위는 0.0 ~ 1.0이다. 
* Number Of Steps: 스크롤바가 허용하는 스크롤 포지션을 나타내는 정수 값이다. 이 값이 0이면 제한이 없이 부드럽게 이동이 가능하고 0을 초과할 경우 스크롤바가 존재할 수 있는 칸이 나뉘게 된다.

## Scroll View
일반적으로 스크롤 사각 영역은 마스크와 함께 사용하여 스크롤 가능한 콘텐츠가 보이는 스크롤 뷰를 생성한다.

## Scroll Rect Inspector
* Content: 스크롤될 UI 요소의 트랜스폼을 선택할 수 있다.

* Horizontal: 수평 스크롤링을 활성화한다.
* Vertical: 수직 스크롤링을 활성화한다.
* Movement Type: Unrestricted, Elastic이나 Clamped 옵션을 사용하면 콘텐츠가 스크롤 사각 영역 범위 내에서 머물게 됩니다. Elastic 모드를 사용하면 콘텐츠가 스크롤 사각 영역 가장자리에 닿으면 튕긴다.(오버스크롤 효과)
* Elasticity: Elastic 모드에서 사용할 탄성 정도다. 높을 수록 더욱 통통 튕긴다.
* Inertia: 이 관성 옵션이 체크되면 드래그 후 포인터를 떼더라도 콘텐츠가 계속 움직이게 된다. 이를 사용하지 않은 경우, 드래그해야만 콘텐츠가 움직이게 된다.
* Deceleration Rate: 관성이 설정되면 감속률은 콘텐츠가 얼마나 빠르게 정지하는지 결정한다. 이 값이 0이면 스크롤 하지 않을 경우 바로 멈추고, 1이면 콘텐츠는 느려지지 않고 계속 움직이게 된다(등속 운동).
* Scroll Sensitivity: 스크롤 휠과 트랙 패드 스크롤의 민감도
* Viewport: Content의 부모인 Viewport Rect Transform을 선택할
* Horizontal Scrollbar: 수평 스크롤바 요소에 대한 선택 참조입니다.
* Visibility: 스크롤바를 사용하지 않는 경우 자동으로 숨길지, 선택적으로 뷰포트도 확장할지 결정합니다.
* Spacing: 스크롤바와 뷰포트 간 공간입니다.
Vertical Scrollbar | 수직 스크롤바 요소에 대한 선택 참조입니다.
Visibility | 스크롤바를 사용하지 않는 경우 자동으로 숨길지, 선택적으로 뷰포트도 확장할지 결정합니다.
Spacing | 스크롤바와 뷰포트 간 공간입니다.



## Dropdown
![image](https://user-images.githubusercontent.com/113516890/228748647-7b221944-11c4-4e30-8fb7-3daa82b68256.png)
화면에 다 담을 수없어서 평상시에는 숨겨뒀다가 누르면 목록이 쫙 나와서 선택할 수 있게 해주는 UI다. 드롭다운 내용(Template)에 대해 스크롤이 가능하도록 기본적으로 Scroll Rect가 추가되어있어 이에 관한 건 위의 Scrollbar의 내용과 동일하다.

### Inspector
* Interactable: 체크를 하면 드롭다운 박스가 외부 입력(클릭, 스크롤, 키보드 방향키로 선택 등)과 상호 작용이 가능하다.
* Transition: 시각적으로 어떻게 반응하는지 색을 결정한다. 
* Navigation: 컨트롤 순서를 결정한다. 어떤 Object에 커서가 있을 때, 혹은 클릭했을 때 드롭다운을 펼칠지/접을지 등을 결정한다. 보통 Automatic을 사용한다.
* Template: 드롭다운 리스트 탬플릿의 Object 컴포넌트다. 보통 초기에 생성된 Template가 들어가있다.
* Caption Text: 현재 선택된 옵션의 텍스트를 보여줄 Text 컴포넌트다.
* Caption Image: 현재 선택된 옵션의 이미지를 보여줄 Image 컴포넌트다.
* Item Text: 항목 텍스트를 보여줄 Text 컴포넌트다.
* Item Image: 항목 이미지를 유지하는 Image 컴포넌트다.
* Value: 현재 선택된 옵션의 식별 번호다. 0은 첫 번째 옵션이고, 1은 두 번째, 이런 식...
* Options: 사용 가능한 옵션의 리스트다. 각 옵션별로 텍스트 문자열과 이미지를 지정할 수 있다.
* On Value Changed: Value에 변화가 있을 때 호출할 UnityEvent 형식 스크립트를 지정 가능하다.