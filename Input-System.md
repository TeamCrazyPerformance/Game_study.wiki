## Unity Input System
- Unity에서 키보드,마우스, 콘솔 등 다양한 플랫폼을 통해 입력을 받을 수 있게 지원하는 시스템입니다.
- 유니티가 기본적으로 지원하는 Input Manager의 단점을 보완합니다.

### Input Manager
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

### Input Manager
- Scheme 만 변경해주면 플랫폼에 따른 코드를 쉽게 작성할 수 있습니다.
![image](https://user-images.githubusercontent.com/62633602/226954503-ed02d47a-8554-4b5d-89ec-d9c3aed2e4e0.png)

## 적용법

