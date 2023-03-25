## 준비
* 빌드 세팅을 안드로이드로 설정
* ![image](https://user-images.githubusercontent.com/50050003/226513795-d3bf846f-cd0e-47ed-9625-546466d3880c.png)
* 모바일 해상도 조사 및 선정(2160 * 1080 Landscape)
* canvas 설정
* ![image](https://user-images.githubusercontent.com/50050003/226514423-26d40f86-a6d5-494e-a7c0-9091b96ae206.png)
* ProjectSetting에서 화면 회전 설정
* ![image](https://user-images.githubusercontent.com/50050003/226515436-f5bc1076-5d7e-428a-9b0d-4206bd85ea2b.png)
## CameraResolution
* 모든 씬 카메라에 적용
<pre>
<code>
public class CameraResolution : MonoBehaviour
{
    void Awake()
    {
        Camera camera = GetComponent<Camera>();
        Rect rect = camera.rect;
        float scaleheight = ((float)Screen.width / Screen.height) / ((float)16 / 9); // (세로 / 가로)
        float scalewidth = 1f / scaleheight;
        if (scaleheight < 1)
        {
            rect.height = scaleheight;
            rect.y = (1f - scaleheight) / 2f;
        }
        else
        {
            rect.width = scalewidth;
            rect.x = (1f - scalewidth) / 2f;
        }
        camera.rect = rect;
    }

    void OnPreCull() => GL.Clear(true, true, Color.black);
}
</code>
</pre>
## 참고
* [현재 해상도 비울](https://zetawiki.com/wiki/%EC%8A%A4%EB%A7%88%ED%8A%B8%ED%8F%B0_%ED%95%B4%EC%83%81%EB%8F%84,_%ED%99%94%EB%A9%B4%EB%B9%84%EC%9C%A8)
* [유니티 안드로이드 모바일 해상도 유튜브](https://www.youtube.com/watch?v=uQZFawccnNg&ab_channel=%EA%B3%A0%EB%9D%BC%EB%8B%88TV-%EA%B2%8C%EC%9E%84%EA%B0%9C%EB%B0%9C%EC%B1%84%EB%84%90)
* [유니티 안드로이드 및 ios 모바일 빌드](https://www.youtube.com/watch?v=lSJwqfc9imU&ab_channel=%EA%B0%9C%EB%B0%9C%EC%9E%90%EC%98%86%EB%94%94%EC%9E%90%EC%9D%B4%EB%84%88)
## 19오성혁