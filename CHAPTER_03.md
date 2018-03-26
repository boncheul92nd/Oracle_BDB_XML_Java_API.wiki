# 3장 - XmlManager 및 Containers

컨테이너는 `XML`문서를 저장하고 관리하는데 사용되는 메커니즘이지만 `XmlManager`개체를 사용하여 `XmlContainer`개체를 만들고 열 수 있다. 그러므로 우리는 `XmlManager`로 시작한다.

## XmlManager

`XmlManager`는 `BDB XML`응용 프로그램에서 사용하는 많은 개체를 관리하는 데 사용되는 상위 수준 클래스이다. 다음은 `XmlManager`객체로 수행할 수 있는 몇 가지 작업이다.

* 컨테이너 관리. 이 관리에는 컨테이너 작성, 열기, 삭제 및 이름 변경이 포함된다.

* `XML`문서를 컨테이너에 로드하는데 사용되는 입력 스트림을 만든다.

* `XmlDocument` 및 `XmlQueryContext`개체를 만든다.

* `XQuery`쿼리를 준비하고 실행.

* 트랜잭션 객체 생성.

중요한 `BDB XML`객체를 구성하는 유일한 방법은 `XmlManager`이므로 `BDB XML`응용프로그램의 핵심이다.

## Berkeley DB Environments

`XmlManager`객체를 인스턴스화하기 전에 `Berkeley DB`환경에 대한 결정을 내려야 한다. `BDB XML`을 사용하려면 데이터베이스 환경을 사용해야 한다. 환경을 명시적으로 사용하거나 `XmlManger`생성자가 환경을 관리하도록 허용할 수 있다.

명시적으로 환경을 생성하면 로깅, 트랜잭션 지원 및 다중 쓰레드 및 다중 프로세스 응용 프로그램 지원과 같은 `BDB XML`의 중요한 기능을 사용할 수 있다. 또한 모든 응용프로그램의 컨테이너를 저장할 수 있는 디스크상의 위치를 제공한다.

`XmlManager`생성자가 암시적으로 환경을 만들거나 열고자 하는 경우, 환경은 환경 및 기본 데이터베이스(DB_PRIVATE가 사용됨)의 다중 쓰레드 공유를 허용하도록 구성된다. 다른 모든 기능은 환경에 사용할 수 없다.

다음 몇 섹션에서는 명시적으로 환경을 만들고 열려면 알아야 할 사항을 설명한다. 우리는 가장 먼저 `BDB XML`응용프로그램을 제외한 나머지 모든 작업을 수행하는 첫 번째 작업이 될 가능성이 있기 때문에 먼저 이 작업부터 시작한다.

## Environment configuration properties

환경을 사용하려면 먼저 환경을 열어야 한다. 이렇게 하면 선택적으로 지정할 수 있는 일련의 구성 등록 정보가 있다. 이는 중요한 하위 시스템(트랜잭션 지원과 같은)을 활성화시키는 효과가 있다.

매우 많은 환경 구성 속성이 있으며 `Berkeley DB` 설명서에 설명되어 있다. 그러나 `BDB XML`애플리케이션과 함께 사용하기를 원하는 몇 가지가 있으므로 여기서 설명한다.

* `EnvironmentConfig.setAllowCreate()`

    `true`이고 환경이 열린 시점에 존재하지 않으면 환경을 생성한다. 작성되지 않은 데이터베이스의 환경을 열려고 하면 오류가 발생한다.

* `EnvironmentConfig.setInitializeLocking()`

    `true`이면 잠금 하위 시스템을 초기화한다. 이 하위 시스템은 응용 프로그램이 `Berkeley DB`데이터베이스를 동시에 읽고 쓰는 다중 쓰레드 또는 프로세스를 사용하는 경우에 사용된다. 이 상황에서 `deadlock detector`와 하위 잠금 시스템은 동시 판독기/기록기가 서로 간섭하지 않도록 도와준다.

    `BDB XML`컨테이너는 `Berkeley DB`데이터베이스를 사용하므로 여러 쓰레드 및/또는 여러 프로세스가 컨테이너에 액세스 할 수 있게 하려면 이 하위 시스템을 활성화해야 한다.

* `EnvironmentConfig.setInitializeLogging()`

    `true`의 경우, 로깅 서브 시스템을 초기화한다. 이 서브 시스템은 응용프로그램 또는 시스템 장애로부터 데이터베이스를 복구하는데 사용된다. 정상 및 치명적인 복구에 대한 자세한 내용은 `Berkeley DB XML`트랜잭션 처리 시작 설명서를 참조하시오.

* `EnvironmentConfig.setInitializeCache()`

    `true`인 경우 공유 메모리 풀 하위 시스템을 초기화한다. 이 서브 시스템은 다중 쓰레드 `BDB XML`애플리케이션에 필요하며 이 환경에 참여하는 모든 쓰레드와 프로세스가 공유할 수 있는 메모리 내 캐시를 제공한다.

* `EnvironmentConfig.setTransactional()`

    `true`인 경우 트랜잭션 하위 시스템을 초기화한다. 이 서브 시스템은 다중 데이터베이스 액세스 조작에 `원자성`을 제공한다. 트랜잭션이 사용중일 때, 트랜잭션 내에서 주어진 조작에 대해 오류 조건이 발생하면 복구가 가능하다. 이 서브 시스템이 켜져 있으면 로깅 서브 시스템도 켜야 한다.

    `Berkeley DB XML`트랜잭션 처리 시작 안내서에서 트랜잭션 응용프로그램 작성에 대해 설명한다.

* `EnvironmentConfig.setRunRecovery()`

    `true`이면 기본 데이터베이스에 대해 정상 복구를 실행한다. 정상 복구는 로그 파일에 기록 된 작업과 관련하여 데이터베이스 파일의 일관성을 유지한다. 이는 예를 들어 응용프로그램이 비정상적으로 종료되어 일부 쓰기 작업이 디스크로 플러시 되지 않을 가능성이 있는 경우 유용하다.

    로깅 서브 시스템이 켜져있는 경우에만 복구를 실행할 수 있다. 또한 복구는 단일 제어 쓰레드에 의해서만 실행되어야 하며 일반적으로 다른 데이터베이스 작업이 수행되기 전에 응용프로그램의 마스터 쓰레드에 의해 실행된다.

생성시 설정할 속성과 상관없이 이후의 모든 환경을 열 때 동일한 속성을 사용하는 것이 중요하다(예외적으로 `EnvironmentConfig.setAllowCreate()`는 환경을 만드는 데만 필요함). 특히, 작성시 사용되지 않은 환경을 열기 위해 특성을 사용하지 마시오. 이는 서로 다른 하위 시스템이 디스크에 다른 데이터 구조를 요구하기 때문에 환경을 처음 만들 때 초기화되지 않은 하위 시스템을 사용하려고 시도하는 것은 위법사항이다.

## Opening and Closing Environments

환경을 사용하려면 먼저 환경을 열어야 한다. 오픈시에는 디렉토리가 상주하는 디렉토리를 식별해야 하며 열려는 시도 이전에 이 디렉토리가 존재해야 한다. 오픈시에는 환경에 사용할 오픈(있는 경우)을 지정한다.

환경을 다 마쳤으면 환경이 닫혀 있는지 확인해야 한다. 이 작업을 명시적으로 수행하거나 `XmlManager`객체로 수행할 수 있다.

명시적으로 환경을 닫는 경우 환경을 닫기 전에 환경에서 열린 컨테이너가 모두 닫혔는지 확인해야 한다. 또한 이 경우 응용프로그램에서 환경을 닫으려면 응용프로그램의 최상위 `try`블록의 `finally`블록에서 이 작업을 수행해야 한다.

```java

package dbxml.gettingStarted;

import com.sleepycat.db.DatabaseException;
import com.sleepycat.db.Environment;
import com.sleepycat.db.EnvironmentConfig;

import java.io.File;
import java.io.FileNotFoundException;

...

Environment myEnv = null;
File envHome = new File("/export1/testEnv");
try {
    EnvironmentConfig envConf = new EnvironmentConfig();
    envConf.setAllowCreate(true);         // 만약 환경이 존재하지 않으면
                                          // 작성함
    envConf.setInitializeCache(true);     // 공유 메모리 영역을 켠다
    envConf.setInitializeLocking(true);   // 잠금 하위 시스템을 켠다
    envConf.setInitializeLogging(true);   // 로깅 하위 시스템을 켠다
    envConf.setTransactional(true);       // 트랜잭션 하위 시스템을 켠다

    myEnv = new Environment(envHome, envConf);

    // BDB XML 작업

} catch (DatabaseException de) {
    // 예외처리가 여기에 온다
} catch (FileNotFoundException fnfe) {
    // 예외처리가 여기에 온다
} finally {
    try {
        if (myEnv != null) {
            myEnv.close();
        }
    } catch (DatabaseException de) {
        // 예외처리가 여기에 온다
    }
} 
```

## XmlManager 인스턴스화 및 파기

생성자를 호출하여 `XmlManager`를 만든다. `close()`메소드를 호출하여 `XmlManager`객체를 파기한다. 개체에 대한 마지막 열린 핸들이 닫힐 때 `XmlManager`가 닫히고 모든 리소스가 해제된다.

`XmlManager`객체를 생성하려면 생성자에게 열려있는 `Environment`객체를 제공할 수도 있고 제공하지 않을 수도 있다. 열린 환경 핸들을 사용하여 `XmlManager`를 인스턴스화하면 `XmlManagerConfig::setAdoptEnvironment()`를 `true`로 설정했을 때 `XmlManager`가 해당 환경 객체를 닫고 파괴한다.

`Environment`객체를 생성자에 제공하면 해당 객체를 사용하여 응용프로그램에서 필요로 하는 하위 시스템을 사용할 수 있다.

환경 객체를 제공하지 않으면 `XmlManager`는 환경을 암묵적으로 생성한다. 이 경우 환경은 하위 시스템을 사용하도록 구성되지 않으며, 동일한 프로세스 내에서 여러 쓰레드에서만 공유 할 수 있다. 또한 이 경우 다음 메커니즘 중 하나를 사용하여 컨테이너가 상주 할 디스크상의 위치를 선택적으로 식별할 수 있다.

* 컨테이너 이름에 디스크상의 위치에 대한 경로를 지정

* `DB_HOME`환경 변수를 사용하여 환경의 데이터 위치를 지정

두 경우 모두 `XmlManager`생성자에 기본 컨테이너와 관련하여 해당 객체의 동작을 제어하는 `XmlManagerConfig`객체를 전달할 수 있다. 이 속성은 기본 환경이나 데이터베이스에 직적 전달되지 않는다. 구성 방법은 다음과 같다.

* `XmlManagerConfig.setAllowAutoOpen()`

    `true`로 설정하면 생성되었지만 열지 않은 컨테이너를 참조하는 `XQuery`쿼리는 쿼리기간동안 자동으로 컨테이너를 열게한다.

* `XmlManagerConfig.setAdoptEnvironment()`

    `true`로 설정하면 `XmlManager`가 닫힐 때 인스턴스화 된 환경 개체가 닫힌다.

* `XmlManagerConfig.setAllowExternalAccess()`

    `true`로 설정하면 `BDB XML`내부에서 실행되는 `XQuery`쿼리가 외부 소스(url, 파일 등)에 엑세스 할 수 있다.

예를 들어, 기본 환경에서 `XmlManager`를 인스턴스화하려면 다음을 수행해야 한다:

```java

package dbxml.gettingStarted;

import com.sleepycat.dbxml.XmlException;
import com.sleepycat.dbxml.XmlManager;

...

XmlManager myManager = null;
try {
    myManager = new XmlManager();
} catch(XmlException e) {
    // Exception handling goes here
} finally() {
    try {
        if(myManager != null) {
            myManager.close();
        }
    } catch(XmlException ce) {
        // Exception handling goes here
    }
]
```
명시적 환경 객체를 사용하여 `XmlManager`를 인스턴스화하려면 다음을 수행해야 한다:

```java

package dbxml.gettingStarted;

import com.sleepycat.db.DatabaseException;
import com.sleepycat.db.Environment;
import com.sleepycat.db.EnvironmentConfig;

import com.sleepycat.dbxml.XmlException;
import com.sleepycat.dbxml.XmlManager;
import com.sleepycat.dbxml.XmlManagerConfig;

import java.io.File;
import java.io.FileNotFoundException;

...

Environment myEnv = null;
File envHome = new File("/export1/testEnv");
XmlManager myManager = null;

try {
    EnvironmentConfig envConf = new EnvironmentConfig();
    envConf.setAllowCreate(true);         // 환경이 존재하지 않으면 작성
    envConf.setInitializeCache(true);     // 공유 메모리 영역을 켬
    envConf.setInitializeLocking(true);   // 잠금 하위 시스템을 켬
    envConf.setInitializeLogging(true);   // 로깅 하위 시스템을 켬
    envConf.setTransactional(true);       // 트랜잭션 하위 시스템을 켬
    myEnv = new Environment(envHome, envConf);

    XmlManagerConfig managerConfig = new XmlManagerConfig();
    managerConfig.setAdoptEnvironment(true);
    myManager = new XmlManager(myEnv, managerConfig);

} catch (DatabaseException de) {
    // 예외처리가 여기에 옴
} catch (FileNotFoundException fnfe) {
    // 예외처리가 여기에 옴
} catch (XmlException e) {
    // 예외처리가 여기에 옴
} finally {
    try {
        if (myManager != null) {
            myManager.close();
        }
    } catch (XmlException ce) {
        // 예외처리가 여기에 옴
    } catch (DatabaseException de) {
        // 예외처리가 여기에 옴
    }
} 
```

## 컨테이너 관리

`BDB XML`에서는 `XML`문서를 컨테이너에 저장한다. 컨테이너는 메타 데이터와 색인을 포함하여 문서와 관련된 모든 데이터를 포함하는 디스크상의 파일이다.

컨테이너를 만들고 열려면 `XmlManager.createContainer()`를 사용한다. 컨테이너가 생성되면 다시 컨테이너에 `createContainer()`를 사용할 수 없다. 대신 `XmlManager.openContainer()`를 사용하여 간단하게 연다.

`XmlManager.existsContainer()`메서드를 사용하여 컨테이너의 존재 여부를 테스트할 수 있다. 이 메소드는 닫힌 컨테이너에서 사용해야 한다. 명명된 파일이 `BDB XML`컨테이너가 아니면 `0`을 반환한다. 그렇지 않으면 기본 데이터베이스 형식 번호를 반환한다.

또는 `openContainer()`를 호출하여 컨테이너를 만들고 열도록 하고 컨테이너를 만들 수 있도록 필요한 속성을 전달할 수 있다(컨테이너 열기 속성에 대한 정보는 다음 섹션 참조).

컨테이너를 여러 번 열 수 있다. 컨테이너를 열 때마다 해당 컨테이너에 대한 참조 카운트 핸들을 받는다.

`XmlContainer.close()`를 호출하여 컨테이너를 닫는다. 컨테이너의 마지막 핸들이 닫힐 때까지 컨테이너가 실제로 닫히지 않는다.

예를 들어 :

```java

package dbxml.gettingStarted;

import com.sleepycat.dbxml.XmlContainer;
import com.sleepycat.dbxml.XmlException;
import com.sleepycat.dbxml.XmlManager;

...

XmlManager myManager = null;
XmlContainer myContainer = null;
XmlContainer myContainer2 = null;

try {

    myManager = new XmlManager();

    // 컨테이너를 연다. 현재 존재하지 않으면 생성하시오.
    myContainer = myManager.createContainer("/export/xml/myContainer.bdbxml");

    // 컨테이너의 두 번째 핸들을 얻는다. 이 컨테이너는 마지막 핸들이 닫힐 때 닫히게 된다.
     myContainer2 = myManager.openContainer("/export/xml/myContainer.bdbxml");
} catch (XmlException e) {
    // 예외처리가 여기에 옴
} finally {
    try {
        if (myContainer != null) {
            myContainer.close();
        }
        if (myContainer2 != null) {
            myContainer2.close();
        }
        if (myManager != null) {
            myManager.close();
        }
    } catch (XmlException ce) {
        // 예외처리가 여기에 옴
    }
} 
```

## 컨테이너 속성

컨테이너를 만들거나 열 때 컨테이너의 다양한 동작을 제어할 수 있는 많은 속성이 있다. 다음은 `BDB XML`어플리케이션에서 일반적으로 사용되는 속성이다. 사용가능한 속성의 전체 목록은 Javadoc을 참조하시오.

* `XmlContainerConfig.setAllowCreate()`

    컨테이너 및 모든 기본 데이터베이스를 작성하게 한다. `XmlManager.createContainer()`호출시 이 속성을 지정할 필요는 없다. 또한 컨테이너가 아직 작서되지 않은 경우에 `XmlManager.openContainer()`에 대해 지정해야 한다. 

* `XmlContainer.setExclusiveCreate()`

    컨테이너가 이미 존재하면 컨테이너 작성이 실패한다. `XmlManager.createContainer()`호출 시 이 속성을 지정할 필요는 없다. `XmlConfainerConfig.setAllowCreate()`도 사용되지 않는 한 이 속성은 의미가 없다.

* `XmlContainerConfig.setReadOnly()`

    컨테이너는 읽기 전용으로 열린다.

* `XmlContainerConfig.setAllowValidation()`

    문서를 컨테이너에 로드 할 때 유효성 검사를 한다. 기본 동작은 문서의 유효성을 검사하지 않는다.

* `XmlContainerConfig.setIndexNodes()`

    컨테이너의 인덱스가 노드(이 속성이 `on`으로 설정된 경우)또는 도큐먼트(이 속성이 `off`으로 설정된 경우)를 반환할지 여부를 결정한다.

    기본 인덱싱 유형은 작성중인 컨테이너의 유형에 따라 결정된다. `NodeContainer`타입의 컨테이너를 만드는 경우 이 속성은 기본적으로 `on`으로 설정된다. `WholedocContainer`타입의 컨테이너의 경우 이 특성은 기본적으로 `off`로 설정된다.

    기존 컨테이너에서 이 등록 정보를 변경하려면 새 색인 유형이 적용되기 위해 컨테이너를 재 인덱싱해야 한다.

* `XmlContainerConfig.setTransactional()`

    컨테이너는 트랜잭션을 지원한다. 자세한 `Berkeley DB XML`트랜잭션 처리 시작 설명서를 참조하시오.

## 컨테이너 타입

생성시 모든 컨테이너에는 정의된 유형이 있어야 한다. 이 컨테이너 유형은 `XML`문서가 컨테이너에 저장되는 방법을 식별한다. 따라서 컨테이너 유형은 컨테이너 작성시에만 결정될 수 있다. 따라서 컨테이너 유형은 컨테이너 작성시에만 결정될 수 있다. 이후의 컨테이너가 열리면 변경할 수 없다.

컨테이너는 다음 유형중 하나를 지정할 수 있다:

* Wholedoc Containers

    컨테이너에는 전체 도큐먼트가 포함된다. 문서는 줄 바꿈 또는 공백을 조작하지 않고 `있는 그대로` 저장된다. 컨테이너에 전체 문서를 보관 유지하려면 `XmlContainerConfig.setNodeContainer()`를 `false`로 설정한다.

* Node containers

    `XmlDocuments`는 컨테이너에게 개별 노드로 저장된다. 즉, 기본 데이터베이스의 각 레코드에는 단일 리프 노드, 속성 및 속성 값(있는 경우) 및 텍스트 노드(있는 경우)가 들어있다. `BDB XML`은 또한 기본 데이터베이스에 저장된 개별 노드의 문서를 재구성하는데 필요한 정보를 유지한다.

    이것이 기본 컨테이너 유형이다.

    문서를 개별 노드로 저장하려면 `XmlContainerConfig.setNodeContainer()`를 `true`로 설정하시오.

* Default container type

    기본 컨테이너 유형이 사용된다. `XmlManager.setDefaultContainerType()`을 사용하여 기본 컨테이너 유형을 설정할 수 있다. 기본 컨테이너 유형을 설정하지 않으면 컨테이너는 노드 레벨 저장 영역을 사용한다.

`NodeContainer`는 일반적으로 `WholedocContainer`보다 쿼리가 빠르다. 반면 `WholedocContainer`는 `BDB XML`이 개별 리프노드로 문서를 분해할 필요가 없으므로 `NodeContainer`보다 컨테이너에 문서 로딩 시간을 더 빠르게 수행할 수 있다. 같은 이유로 `WholedocContainer`는 동일한 이유로 전체 문서를 빠르게 검색할 수 있다. 문서를 다시 어셈블할 필요가 없다.

이 때문에 다음 조건 중 하나가 참인 경우를 제외하고는 `NodeContainer`를 사용해야 한다.

* 쿼리 성능보다 로드 성능이 중요할 때

* 문서의 일부분이 아닌 전체 `XML`문서를 자주 검색하려고 한다.

* 문서 크기가 너무 작어서 `NodeContainer`에서 제공하는 쿼리 이점이 무시할 만하거나 완전히 사라질 때. 이 임계 값에 도달하는 크기는 응용프로그램에서 사용할 수 있는 실제 리소스(메모리, CPU, 디스크속도)에 따라 달라진다.

문서 크기가 메가바이트보다 큰 경향이 있는 경우 `WholedocContainer`를 사용하지 마시오. `WholedocContainer`는 작은 문서에 맞춰 조정되므로 문서가 커질수록 성능 저하가 심해진다.

예를 들어:

```java

package dbxml.gettingStarted;

import com.sleepycat.dbxml.XmlContainer;
import com.sleepycat.dbxml.XmlException;
import com.sleepycat.dbxml.XmlManager;

...

XmlManager myManager = null;
XmlContainer myContainer = null;
try {
    myManager = new XmlManager();
    myManager.setDefaultContainerType(XmlContainer.WholedocContainer);
    
    // 컨테이너를 만들고 연다
    myContainer = 
        myManager.createContainer("/export/xml/myContainer.bdbxml");

} catch (XmlException e) {
    // 예외처리가 여기에 온다
} finally {
    try {
        if (myContainer != null) {
            myContainer.close();
        }

        if (myManager != null) {
            myManager.close();
        }
    } catch (XmlException ce) {
        // 예외처리가 여기에 온다
    }
} 
```

## 컨테이너 삭제 및 이름 바꾸기

`XmlManager.removeContainer()`를 사용하여 컨테이너를 삭제할 수 있다. 열린 컨테이너를 제거하려고하면 오류가 발생한다.

`XmlManager.renameContainer()`를 사용하여 컨테이너의 이름을 바꿀 수 있다. 열린 컨테이너의 이름을 바꾸려 들면 오류가 발생한다.

예를 들면:

```java

package dbxml.gettingStarted;

import com.sleepycat.dbxml.XmlException;
import com.sleepycat.dbxml.XmlManager;

...

XmlManager myManager = null;
try {
    myManager = new XmlManager();

    String currentName = "/export/xml/myContainer.bdbxml";
    String newName = "/export2/xml/myContainer.bdbxml";

    myManager.renameContainer(currentName, newName);

    myManager.removeContainer(newName);

} catch (XmlException e) {
    // 예외처리가 여기에 온다
} finally {
    try {
        if (myManager != null) {
            myManager.close();
        }
    } catch (XmlException ce) {
        // 예외처리가 여기에 온다
    }
} 
```
