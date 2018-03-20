# 2장 - 예외 처리 및 디버깅

진행하기 앞서 전에 `BDB XML API`에서 예외 처리 및 디버깅 도구를 살펴 보는 것이 도움이 된다.

모든 `BDB XML`연산은 예외를 던질 수 있기 때문에 `try`블록 내부에 있어야 한다. 그렇지 않으면 포괄적인 메소드가 `throw`가능한 예외를 선언해야 한다.

`BDB XML`연산은 `XmlException`객체를 던진다. `XmlException`은 일반적은 `Java Exception`클래스에서 상속받은 `Berkeley DB DbException`클래스에서 상속된다. 따라서 `BDB XML`클래스에 의해 던져진 모든 예외를 잡아서 `Exception`을 잡아낼 수 있다. 하지만 보고의 목적을 명확하게하기 위해 각 예외 유형을 개별적으로 `catch`하려고 할 수도 있다.

다음 예제는 `BDB XML`예외 처리를 설명한다.

```java
package dbxml.gettingStarted;
import com.sleepycat.dbxml.XmlContainer;
import com.sleepycat.dbxml.XmlException;
import com.sleepycat.dbxml.XmlManager;

class doDbXml {
    public static void main(String args[]) throws Throwable {
        XmlContainer myContainer = null;
        XmlManager myManager = null;
        String theContainer = "container.dbxml";

        // XmlManager 및 XmlContainer 오픈
        try {
            myManager = new XmlManager();
            myContainer = myManager.openContainer(theContainer);

        } catch (XmlException e) {
            // 오류 처리가 여기에 온다
        }
    }
} 
```

기본 오류 코드를 검사하여 `XmlException`의 원인에 대한 자세한 정보를 얻을 수 있다. `XmlException.getErrorCode()` 메소드를 사용하여 이 작업을 수행한다. 이 클래스에서 사용할 수 있는 예외 코드에 대한 자세한 내용은 `Berkeley DB xML Javadoc`을 참조하시오.