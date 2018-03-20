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

## BDB XML 애플리케이션 디버깅

경우에 따라, `BDB XML`애플리케이션이 던진 예외에는 오류의 소스를 디버그 할 수 있는 충분한 정보가 없을 수 있다. 이러한 이유로 사용자 정의 오류 처리기를 만드는 것이 좋다.

오류 처리기를 구현하면 `EnvironmentConfig.setErrorHandler()`를 사용하여 `BDB XML`응용 프로그램에 알린다.

예를 들어, 먼저 `com.sleepycat.db.ErrorHandler`구현을 제공한다(여기서 우리는 단지 설명의 목적으로 클래스의 간단한 구현을 제공한다). 

```java

package dbxml.gettingStarted;

import com.sleepycat.db.Environment;
import com.sleepycat.db.ErrorHandler;

public class MyErrorHandler implements ErrorHandler {

    public void error(Environment env, String errpfx, String msg) {

        System.err.println(errpfx + " : " + msg);
    }
}
```

그런 다음 이 클래스 객체를 `EnvironmentConfig.setErrorHandler()`에 제공한다.

```java

package dbxml.gettingStarted;
import java.io.File;
import java.io.FileNotFoundException;

import com.sleepycat.db.Environment;
import com.sleepycat.db.EnvironmentConfig;

import com.sleepycat.dbxml.XmlManager;
import com.sleepycat.dbxml.XmlException;

class doDbXml {

    public static void main(String args[]) throws Throwable {

        Environment myEnv = null;
        XmlManager myManager = null;
        File envHome = new File("/export1/testEnv");

        // XmlManager 열기
        try {
           // 이 응용프로그램에 대한 오류 처리기 설정
           EnvironmentConfig envConf = new EnvironmentConfig();
           meh = new MyErrorHandler();
           envConf.setErrorHandler(meh);
           myEnv = new Environment(envHome, envConf);

           myManager = new XmlManager(myEnv);

        } catch (XmlException e) {
            // 오류 처리가 여기에 온다
        }
    }
} 
```

오류 처리기를 설정하면 `setLogLevel()` 및 `setLogCategory()`를 사용하여 `BDB XML`이 해당 처리기에 보고하는 정보의 양을 제어 할 수 있다.

`setLogLevel()`을 사용하면 표시 할 로깅 수준(디버그, 정보, 경고, 오류 또는 모두)을 지정할 수 있다.

`setLogCategory()`를 사용하면 로깅 메시지를 발행할 `DB XML`하위 시스템의 일부(인텍서, 쿼리 프로세서, 최적화 프로그램, 사전, 컨테이너 또는 이들 모두)를 나타낼 수 있다.

```java

package dbxml.gettingStarted;
import java.io.File;
import java.io.FileNotFoundException;

import com.sleepycat.db.Environment;
import com.sleepycat.db.EnvironmentConfig;

import com.sleepycat.dbxml.XmlManager;
import com.sleepycat.dbxml.XmlException;

class doDbXml {

    public static void main(String args[]) throws Throwable {

        Environment myEnv = null;
        XmlManager myManager = null;
        File envHome = new File("/export1/testEnv");

        // XmlManager 열기
        try {
           // 이 응용프로그램에 대한 오류 처리기 설정
           EnvironmentConfig envConf = new EnvironmentConfig();
           meh = new MyErrorHandler();
           envConf.setErrorHandler(meh);
           myEnv = new Environment(envHome, envConf);

           myManager = new XmlManager(myEnv);

           myManager.setLogLevel(LEVEL_ALL, true);
           myManager.setLogCategory(CATEGORY_ALL, true);

        } catch (XmlException e) {
            // 오류 처리가 여기에 온다
        }
    }
} 
```

