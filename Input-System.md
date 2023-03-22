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