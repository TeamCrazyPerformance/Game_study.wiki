# 개요
- C# 전처리기 지시문은 많이 있지만, 해당 wiki에는 유용하거나, 유니티에서 많이 사용되는 지시문 중점적으로 정리하였습니다.

# #Const 지시문
- C#에서 #const 지시문은 컴파일 시간에 상수를 정의하는 데 사용된다. #const 지시문을 사용하여 정의된 상수는 컴파일 시간에 해당 값을 갖으며, 다른 코드에서 상수를 참조할 때 컴파일러는 해당 값을 대체한다. #const 지시문은 다음과 같은 형식으로 사용된다. #const 지시문은 컴파일러에게 상수 값을 제공하여 코드를 유연하게 구성할 수 있는 도구이다. 주로 조건부 컴파일, 플랫폼 간 코드 분기 등에 사용된다.
  - #define 심볼: 심볼을 정의하고, 해당 심볼이 정의된 상태에서 컴파일러는 해당 #if 지시문의 조건을 충족시킨다.
  - #undef 심볼: 정의된 심볼을 해제하고, 해당 심볼이 정의되지 않은 상태에서 컴파일러는 해당 #if 지시문의 조건을 충족시키지 않는다.
<pre>
<code>
#define VERBOSE

#if VERBOSE
   Console.WriteLine("Verbose output version");
#endif
</code>
</pre>

# 조건부 컴파일
- 조건부 컴파일(Conditional Compilation)은 컴파일 시간에 특정 조건에 따라 코드의 일부를 선택적으로 포함하거나 제외하는 프로그래밍 기술이다. 이를 통해 특정 플랫폼, 빌드 구성, 버전 등에 따라 다른 코드 경로를 실행하거나 특정 기능을 활성화할 수 있다. C#에서 조건부 컴파일은 #if, #else, #elif, #endif 지시문을 사용하여 수행된다. 이러한 지시문은 컴파일러에게 특정 조건을 판단하고 해당 조건이 충족될 때 코드 블록을 컴파일하도록 지시한다.
  - #if: 지정된 기호가 정의된 경우에만 코드가 컴파일되는 조건부 컴파일을 연다.
  - #elif: 앞에 있는 조건부 컴파일을 닫고 지정된 기호가 정의되었는지에 따라 새 조건부 컴파일을 연다.
  - #else: 앞에 있는 조건부 컴파일을 닫고 이전 지정된 기호가 정의되지 않은 경우 새 조건부 컴파일을 연다.
  - #endif: 앞에 있는 조건부 컴파일을 닫는다.
<pre>
<code>
#if 조건
    // 조건이 참일 때 실행되는 코드
#elif 다른_조건
    // 다른 조건이 참일 때 실행되는 코드
#else
    // 모든 조건이 거짓일 때 실행되는 코드
#endif
</code>
</pre>
- 조건은 불리언(Boolean) 값, #define으로 정의된 심볼, #undef로 정의 해제된 심볼 등을 사용하여 지정할 수 있다. #if 지시문은 조건이 참일 때 그 이후의 코드 블록을 컴파일하며, #elif는 이전 조건이 거짓이고 해당 조건이 참일 때 실행된다. #else는 모든 이전 조건이 거짓일 때 실행되는 코드 블록을 지정한다. #endif는 조건부 컴파일 블록의 끝을 나타낸다.(조건부 컴파일 또한, 논리 연산자와 비교 연산자를 이용할 수 있다.
)
- 조건부 컴파일은 특정 플랫폼 또는 빌드 구성에 따라 다른 코드 경로를 선택적으로 실행하고 싶을 때 유용하다. 이를 통해 코드의 가독성과 유지 관리성을 향상시킬 수 있다.

# 영역 정의
- #region 지시문은 C# 코드에서 코드 영역을 정의하여 가독성을 향상시키는 데 사용된다. #region과 #endregion 사이에 있는 코드는 코드 편집기에서 접을 수 있으므로, 복잡한 코드를 논리적으로 그룹화하고 필요할 때 코드 영역을 접을 수 있다. #region 지시문은 다음과 같은 형식으로 사용된다.

<pre>
<code>
#region 영역_이름
// 코드 영역
#endregion
</code>
</pre>
- 영역_이름: 영역에 대한 설명이나 식별을 나타내는 문자열이다. 이는 선택적으로 지정할 수 있다. 다음은 #region 지시문을 사용하여 코드를 영역별로 그룹화하는 예이다.
<pre>
<code>
using System;

class Program
{
    static void Main()
    {
        #region Initialization
        // 초기화 코드
        #endregion

        #region Processing
        // 처리 로직
        #endregion

        #region Cleanup
        // 정리 코드
        #endregion

        // 나머지 코드
    }
}
</code>
</pre>
- #region 블록은 #endregion 지시문으로 종료해야 한다. #region 블록은 #if 블록과 겹칠 수 없다. 그러나 #region 블록은 #if 블록에 중첩될 수 있고 #if 블록은 #region 블록에 중첩될 수 있다.
- #region 지시문은 코드의 일부를 표시하거나 숨길 때 사용되지만, 컴파일 동작에는 영향을 주지 않는다. 컴파일러는 #region과 #endregion 사이의 코드를 그대로 컴파일한다. 따라서 #region 지시문을 사용해도 코드의 동작이 변경되지 않는다. 이는 주로 코드의 구조를 시각적으로 표현하고, 코드를 논리적으로 조직화하여 유지 관리를 용이하게 하는 데 사용된다.

# 19오성혁
## 참고
- [블로그](https://jinger.tistory.com/entry/C-%EC%A0%84%EC%B2%98%EB%A6%AC%EA%B8%B0-%EC%A7%80%EC%8B%9C%EB%AC%B8)
- [마소 C# 전처리기 지시문](https://learn.microsoft.com/ko-kr/dotnet/csharp/language-reference/preprocessor-directives)
- [마소 #Const 지시문](https://learn.microsoft.com/ko-kr/dotnet/visual-basic/language-reference/directives/const-directive)
- [마소 Pragma 지시문 및 __pragma 및 _Pragma 키워드](https://learn.microsoft.com/ko-kr/cpp/preprocessor/pragma-directives-and-the-pragma-keyword?view=msvc-170)