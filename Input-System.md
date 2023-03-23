## Unity Input System
- Unity에서 키보드,마우스, 콘솔 등 다양한 플랫폼을 통해 입력을 받을 수 있게 지원하는 시스템입니다.
- 유니티가 기본적으로 지원하는 Input Manager의 단점을 보완합니다.

### Input Manager의 특징
- GetKey(), "Horizontal" 과 같은 축 입력을 통해 쉽게 입력값을 받을 수 있습니다.
- 다른 플랫폼으로 게임을 만드는 경우, 위 코드를 일일이 수정해야 합니다.
<pre>
<code> 
public class Move : MonoBehavior
{
  Rigidbody rigid;
  void Start ()
  {
    rigid = GetComponent<Rigidbody>();
  }

  void Update() 
  {
    float x = Input.GetAxis("Horizontal");
    float y = Input.getAxis("Vertical");

    rigid.velocity = new Vector2(x,y);
  }
}
</code>
</pre>
- Input System의 경우, Scheme 만 변경해주면 플랫폼에 따른 코드를 쉽게 작성할 수 있습니다.
![image](https://user-images.githubusercontent.com/62633602/226954503-ed02d47a-8554-4b5d-89ec-d9c3aed2e4e0.png)

## 적용법
1. Unity에서 Window -> Package Manager를 클릭합니다.
2. Packages:In Project 를 Packages:Unity Registry 로 변경, Input System을 검색합니다.
3. Install 버튼을 누른 후 프로젝트를 재시작합니다.
4. Edit -> Project Setting -> Player -> Active Input Handling 를 찾습니다.
5. Input System Package(New)을 선택합니다. Input Manager도 쓰고 싶다면 Both를 선택합니다.
- 이후 Project -> Create 에서 Input Action Asset를 생성하여 Input System을 사용할 수 있습니다.

## 기능 및 요소
- 

