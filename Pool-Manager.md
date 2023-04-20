## Object Pooling
- Object를 필요할 때마다 Pool이라는 공간에서 꺼내와서 사용하는 기법입니다.
- Object를 생성/삭제할 때 마다 GC(Garbage Collection)가 발생하는데, 이는 CPU에 부담을 주게 됩니다.
- 초기 메모리를 미리 지정해두고 그 안에서 Object를 관리함으로써 게임 성능을 향상시킬 수 있습니다.

## Pool Manager