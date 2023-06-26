[[3 Ways Of Doing Inter-Script Communication In Unity/C# | by Mina Pêcheux | CodeX | Medium](https://medium.com/codex/3-ways-of-doing-inter-script-communication-in-unity-c-9b08a763cae6)](https://medium.com/codex/3-ways-of-doing-inter-script-communication-in-unity-c-9b08a763cae6)

# Script간 Communication: GetComponent vs UnityEvent

Script간 Communication 하는 방법에는 2가지가 있습니다.

- GetComponent()
- UnityEvent

이 둘의 사용법 + 특징 및 장단에 대해 설명해보겠습니다.

# GetComponent

다른 script에 접근하는 가장 기본적인 방법입니다.

유니티가 제공하는 `GetComponent()` 함수를 사용하면, 다른 script에 직접적으로 접근할 수 있습니다.

사용 예시는 다음과 같습니다. 

다른 스크립트에서 UIManger의 OpenWindow()와 UpdateScores(int score)를 사용하고 싶은 경우입니다.

```cpp
using UnityEngine;

public class UIManager : MonoBehaviour {
	  public void OpenWindow() {...}
    public void UpdateScores(int score) {...}
}
```

1. 우선 UIManger 스크립트가 붙어있는 GameObject를 가져옵니다.
2. GameObject에 GetComponent를 통해 UIManager를 선언합니다.
3. uiManger를 통해 직접적으로 uiManager의 매서드를 사용할 수 있습니다.

```cpp
GameObject managerObject = GameObject.Find("Manager");
UIManager uiManager = managerObject.GetComponent<UIManager>();

uiManager.OpenWindow();
uiManager.UpdateScores(int score); // input Parameter가 있어도 사용할 수 있습니다.
```

*`GetComponent()` 는 제한이 없어 편하지만…*

- 최적화 문제가 생길 수 있습니다.
    - 일반적인 경우, GetComponent를 쓰는 건 퍼포먼스에 큰 영향을 끼지진 않습니다. 하지만 Update()와 같이 너무 자주 call되는 매서드에 사용하거나, GetComponent를 하는 수가 아주 많은 경우 퍼모먼스에 영향을 줄 수 있습니다.
        - GetComponent()는 GameObject의 Component를 탐색하여 찾습니다. 탐색 operation은 비교적 비싼편에 속합니다. (시간, 리소스 - garbage cache가 발생하고 그에 따라 garbage collection도 발동할 수 있음)
        - 고로 GetComponent를 사용한다면 Start(), Awake()와 같이 initialize 할 수 있는 곳에서 레퍼런스를 받아 저장을 해놓는 것이 좋습니다.
- 객체간의 독립성을 해칠 수 있습니다.
    - GetCoponent를 쓴 다고 해서 무조건 독립성이 해쳐지는 것은 아닙니다.
    - 하지만 GetComponent는 제한이 적기 때문에, 적절하지 않게 - 과도히 많이 쓴다면 객체의 독립성이 해쳐질 수 있습니다.

GetComponent()의 대안으로 Unity Event 를 쓸 수 있습니다.

# UnityEvents

1. Static event 생성
2. Awake()나 Start()에 Listener를 설정
3. 다른 스크립트에서 Event Invoke

```cpp
using UnityEngine;
using UnityEngine.Events;

public class UIManager : MonoBehaviour {

    public static UnityEvent scoresChanged;

    private void Awake() {
        scoresChanged = new UnityEvent();
        scoresChanged.AddListener(_OnScoresChanged);
    }    

    private void _OnScoresChanged() {
        _UpdatePlayer1Score();
        _UpdatePlayer2Score();
    }

}
```

```cpp
using UnityEngine;

public class BallManager : MonoBehaviour {

    public void ExitsBoard() {
        UIManager.scoresChanged.Invoke();
    }

}
```

좋은 점

- 정확한 객체를 지정하지 않아도 됨 - Invoke를 통해 이벤트 접근
- 이벤트 이름을 정할 수 있음

주의: 이벤트를 사용하려면, 씬에서 해당 script가 생성이 되어야함

- 인풋 파라미터 전달도 가능

```cpp
using UnityEngine;
using UnityEngine.Events;

public class UIManager : MonoBehaviour {

    public static UnityEvent<int, int> scoresChanged;

    private void Awake() {
        scoresChanged = new UnityEvent<int, int>();
        scoresChanged.AddListener(_OnScoresChanged);
    }    

    private void _OnScoresChanged(int player1Score, int player2Score) {
        _UpdatePlayer1Score(player1Score);
        _UpdatePlayer2Score(player2Score);
    }

}
```

```cpp
using UnityEngine;

public class BallManager : MonoBehaviour {

    private int _player1Score = 5;
    private int _player2Score = 5;

    public void ExitsBoard() {
        UIManager.scoresChanged.Invoke(_player1Score, _player2Score);
    }

}
```

나쁜 점

- UnityEvent 하나씩 셋업 하는 것 자체가 귀찮을 수도 —
- - 만약 이벤트 수가 많아진다면, 관리하기 어려울 거임
- 스크립트들간 복잡한 communication 시, 문제 생김
- 이벤트를 사용하려면, 씬에서 해당 script가 생성이 되어야함
    - GetComponent보단 독립적이지만 여전히 의존성 생김 -

그래서 Global Event Manager라는 pattern이 생김

# Global Event Manager

이벤트를 해당 스크립트에 바로 세팅하는 것이 아닌, EventManager를 만들어 관리

1. 이벤트 딕셔너리 생성.  Key (string)를 이벤트 이름으로

```cpp
using UnityEngine;
using UnityEngine.Events;
using System.Collections.Generic;

public class EventManager : MonoBehaviour
{
    private Dictionary<string, UnityEvent> _events;
}
```

1. 오직 1개의 딕셔너리만 생성되도록 설정 - 여러 개 생성시, 이벤트가 중복해서 발생할 수 있음.

```cpp
public class EventManager : MonoBehaviour
{
    private Dictionary<string, UnityEvent> _events;

    private static EventManager _eventManager;
    public static EventManager instance {
        get {
            if (!_eventManager) {
                _eventManager = FindObjectOfType(typeof(EventManager)) as EventManager;

                if (!_eventManager)
                    Debug.LogError("There needs to be one active EventManager script on a GameObject in your scene.");
                else
                    _eventManager.Init();
            }
            return _eventManager;
        }
    }

    void Init() {
        if (_events == null)
            _events = new Dictionary<string, UnityEvent>();
    }
}
```

1. 이벤트를 세팅/삭제 시켜주는 AddListener(), RemoveListener() 매서드 생성

```cpp
public class EventManager : MonoBehaviour
{
    private Dictionary<string, UnityEvent> _events;

    private static EventManager _eventManager;
    public static EventManager instance { ... }

    void Init() { ... }

    public static void AddListener(string evtName, UnityAction listener) {
        UnityEvent evt = null;
        if (instance._events.TryGetValue(evtName, out evt)) {
            evt.AddListener(listener);
        }
        else {
            evt = new UnityEvent();
            evt.AddListener(listener);
            instance._events.Add(evtName, evt);
        }
    }

    public static void RemoveListener(string evtName, UnityAction listener) {
        if (_eventManager == null) return;
        UnityEvent evt = null;
        if (instance._events.TryGetValue(evtName, out evt))
            evt.RemoveListener(listener);
    }
}
```

1. 이벤트를 발동시켜주는 Trigger() 매서드 생성

```cpp
public class EventManager : MonoBehaviour
{
    private Dictionary<string, UnityEvent> _events;

    private static EventManager _eventManager;
    public static EventManager instance { ... }

    void Init() { ... }

    public static void AddListener(string evtName, UnityAction listener)
    { ... }

    public static void RemoveListener(string evtName, UnityAction listener)
    { ... }

    public static void Trigger(string evtName) {
        UnityEvent evt = null;
        if (instance._events.TryGetValue(evtName, out evt))
            evt.Invoke();
    }
}
```

1. 각 스크립트에서 등록 및 사용

```cpp
using UnityEngine;
using UnityEngine.Events;

public class UIManager : MonoBehaviour {

    private void Awake() {
        EventManager.AddListener("scores_changed", _OnScoresChanged);
    }    

    private void _OnScoresChanged() {
        _UpdatePlayer1Score();
        _UpdatePlayer2Score();
    }

}
```

```cpp
using UnityEngine;

public class BallManager : MonoBehaviour {

    public void ExitsBoard() {
        EventManager.Trigger("scores_changed");
    }

}
```

+ 인풋 파라미터를 받는 경우, input을 받을 수 있게 UnityEvent<object>로 설정을 해야한다.

```cpp
[System.Serializable]
public class TypedEvent : UnityEvent<object> { }

public class EventManager : MonoBehaviour
{
    private Dictionary<string, UnityEvent> _events;
    private Dictionary<string, TypedEvent> _typedEvents;

    private static EventManager _eventManager;
    public static EventManager instance { ... }

    void Init() {
        if (_events == null)
            _events = new Dictionary<string, UnityEvent>();
        if (_typedEvents == null)
            _typedEvents = new Dictionary<string, TypedEvent>();
    }

    public static void AddListener(string evtName, UnityAction listener)
    { ... }
    public static void RemoveListener(string evtName, UnityAction listener)
    { ... }
    public static void Trigger(string evtName) { ... }

    public static void AddListener(string evtName,
                                   UnityAction<object> listener)
    {
        TypedEvent evt = null;
        if (instance._typedEvents.TryGetValue(evtName, out evt)) {
            evt.AddListener(listener);
        }
        else {
            evt = new TypedEvent();
            evt.AddListener(listener);
            instance._typedEvents.Add(evtName, evt);
        }
    }
    public static void RemoveListener(string evtName,
                                      UnityAction<object> listener)
    {
        if (_eventManager == null) return;
        TypedEvent evt = null;
        if (instance._typedEvents.TryGetValue(evtName, out evt))
            evt.RemoveListener(listener);
    }
    public static void Trigger(string evtName, object data)
    {
        TypedEvent evt = null;
        if (instance._typedEvents.TryGetValue(evtName, out evt))
            evt.Invoke(data);
    }
}
```

```cpp
using UnityEngine;
using UnityEngine.Events;

public class UIManager : MonoBehaviour {

    private void Awake() {
        EventManager.AddListener("scores_changed", _OnScoresChanged);
    }    

    private void _OnScoresChanged(object data) {
        int[] scores = (int[])data;
        _UpdatePlayer1Score(scores[0]);
        _UpdatePlayer2Score(scores[1]);
    }

}
```

```cpp
using UnityEngine;

public class BallManager : MonoBehaviour {

    private int _player1Score;
    private int _player2Score;

    public void ExitsBoard() {
        EventManager.Trigger("scores_changed", new int[] {
            _player1Score, _player2Score
        });
    }

}
```