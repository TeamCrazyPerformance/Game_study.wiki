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