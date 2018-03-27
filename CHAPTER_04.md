# 4장 - 컨테이너에 XML 도큐먼트 추가

`BDB XML`에서 `XML`문서를 관리하려면 컨테이너에 `XML`문서를 로드해야 한다. 일반적으로 `XmlContainer`핸들을 직접 사용하여 이 작업을 수행한다. `XmlDocument`인스턴스에 문서를 로드한 다음 `XmlContainer`핸들을 사용하여 해당 인스턴스를 컨테이너에 로드 할 수도 있다. 이 문서는 주로 가장 직접적인 첫 번째 방법을 사용한다.

## 입력 스트림 및 문자열

컨테이너에 문서를 추가 할 때 문서가 있는 위치를 식별해야 한다. 다음을 사용하여 이 작업을 수행할 수 있다.

* 전체 문서를 보유하는 문자열 객체.

* 파일명으로부터 작성된 입력 스트림. `XmlManager.createLocalFileInputStream()`을 사용하여 입력 스트림을 만든다.

* `URL`로부터 작성된 입력 스트림. 이 경우 `URL`은 유효한 모든 `URL`이 될 수 있다. 그러나 식별된 컨텐츠(예: `HTTP URL`을 제공할 때 필요)에 엑세스하기 위해 `URL`에 네트워크 활동이 필요한 경우, 소켓 자원으로 `Xerces`를 컴파일 한 경우에만 입력 스트림이 유효함.

    `XmlManager.createURLInputStream()`을 사용하여 입력 스트림을 만든다.

* 메모리 버퍼를 참조하는 입력스트림.

    `XmlManager.createMemBufInputStream()`을 사용하여 입력 스트림을 만든다.

* 표준 입력(`Windows` 시스템의 콘솔)을 참조하는 입력 스트림.

    `XmlManager.createStdInInputStream()`을 사용하여 입력 스트림을 만든다.

`BDB XML`은 사용자가 실제로 컨테이너에 도큐먼트를 넣을 때까지 입력 스트림의 유효성을 검사하지 않는다. 즉, 유요하지 않은 위치나 유효하지 않은 내용에 대한 입력 스트림을 생성할 수 있으며 `BDB XML`은 실제로 해당 위치에서 데이터를 로드하려고 시도 할 때까지 예외를 `throw`하지 않는다.

다음 섹션에서는 입력 스트림을 만드는 예제를 제공한다.

## 도큐먼트 추가

컨테이너에 도큐먼트를 추가하려면 `XmlContainer.putDocument()`를 사용한다. 이 방법을 사용할 때 다음을 수행해야 한다.

1. 어떻게든 컨테이너에 얻을 도큐먼트를 얻는다. 이렇게 하려면 내용에 대한 입력 스트림을 만들거나 `XML`도큐먼트를 문자열 객체로 로드할 수 있다. 또는 도큐먼트를 `XmlDocument`개체로 로드 한 다음 `XmlContainer.putDocument()`에 `XmlDocument`개체를 제공할 수 있다. 이렇게 하면 입력 스트림이나 문자열을 사용하여 `XmlDocument`개체에 문서를 제공하거나 이벤트 작성기를 사용하여 문서를 구성할 수 있다.

2. 문서의 이름을 제공한다. 이 이름은 고유해야 한다. 그렇지 않으면 `BDB XML`이 `XmlException.UNIQUE_ERROR`를 발생시킨다.

   `XmlDocument`개체를 사용하여 문서를 추가하는 경우 `XmlDocmuent.setName()`을 사용하여 문서의 이름을 설정한다. 그렇지 않으면 `XmlContainer.putDocument()`를 호출할 때 직접 이름을 설정할 수 있다.

    명시적으로 문서의 이름을 설정하지 않으려면 `XmlDocumentConfig.setGeneratedName()`을 `true`로 설정한 다음 해당 객체를 `XmlContainer.putDocument()`에 전달할 수 있다. 이렇게 하면 `BDB XML`이 고유한 이름을 생성한다. 생성하는 이름은 고유한 값, 밑줄 및 문서의 이름(있는 경우)에 제공한 값을 연결한 것이다.

    예를 들면:

    ```
    myDocName_a
    ```

    여기서 `myDocName`은 문서에 설정한 이름이고 `a`는 `BDB XML`에 의해 생성된 고유의 값이다.

    문서의 이름을 설정하지 않고 고유한 이름을 생성하도록 지정하면 `dbxml`이 이름의 접두사로 사용된다.

    ```
    dbxml_b
    ```

    문서의 이름을 설정하지 않고 `XmlDocumentConfig.setGenerateName(true)`을 사용하지 않으면 `BDB XML`은 `XmlException.UNIQUE_ERROR`를 발생시킨다.

`XmlContainer.putDocument()`에 제공한 내용을 읽고 유효성을 검사한다. 기본적으로 이것은 문서가 참조할 수 있는 스키마 또는 `DTD`를 포함한다. 이로 인해 성능 문제가 발생할 수 있으므로 `BDB XML`에서 `XmlDocumentConfig.setWellFormedOnly()`를 `true`로 설정하여 문서 본문 자체를 검사한 다음 해당 객체를 `XmlContainer.putDocument()`에 전달할 수 있다. 그러나 이 옵션을 사용하면 문서가 스키마 또는 `DTD`에서 온 정보를 참조할 경우 구문 분석 오류가 발생한다.

또한 문서가 있는 경우 공유 텍스트 엔티티가 있는 컨테이너에 저장되는 동안 기본 `XML`파서는 인덱싱 목적으로 확장하려고 시도한다. 따라서 로드 타임에 문서에 포함된 엔티티를 확인할 수 있어야 한다.

예를 들어 문자열에 보관된 문서를 추가하려면 다음과 같이 하시오:

```java
package dbxml.gettingStarted;

import com.sleepycat.dbxml.XmlContainer;
import com.sleepycat.dbxml.XmlException;
import com.sleepycat.dbxml.XmlManager;

...

XmlManager myManager = null;
XmlContainer myContainer = null;

// 도큐먼트
String docString = "<a_node><b_node>Some text</b_node></a_node>";

// 도큐먼트의 이름
String docName = "testDoc1";

try {
    myManager = new XmlManager();

    // 컨테이너가 현재 존재한다고 가정한다
    myContainer = myManager.openContainer("container.bdbxml");

    // 실제 put을 실행
    myContainer.putDocument(docName,     // 도큐먼트의 이름
                            docString,   // 실제 도큐먼트의 문자열
                            null);       // XmlDocumentConfig 객체

} catch (XmlException e) {
    // 오류 처리가 여기에 옴
    // 해당 이름의 문서가 컨테이너에 이미 있는 경우 발생하는 
    // XmlException.UNIQUE_ERROR를 확인할 수 있다
    // 이 예외가 thorw되면 다른 이름으로 다시 put을 시도하시오
} finally {
    try {
        if (myContainer != null) {
            myContainer.close();
        }

        if (myManager != null) {
            myManager.close();
        }
    } catch (XmlException ce) {
        // Exception handling goes here
    }
} 
```

입력 스트림에서 문서를 로드하기 위해 코드는 `XmlManager`에서 적절한 메소드를 사용하여 스트림을 가져오는 것을 제외하고는 동일하다. 예를 들어, 디스크 파일에서 직접 `XmlDocument`를 로드하려면:

```java

package dbxml.gettingStarted;

import com.sleepycat.dbxml.XmlContainer;
import com.sleepycat.dbxml.XmlException;
import com.sleepycat.dbxml.XmlInputStream;
import com.sleepycat.dbxml.XmlManager;

...

XmlManager myManager = null;
XmlContainer myContainer = null;

// 도큐먼트
String docString = "/export/testdoc1.xml";

// 도큐먼트 이름
String docName = "testDoc1";

try {
    myManager = new XmlManager();
    
// 컨테이너가 현재 존재한다고 가정한다
    myContainer = myManager.openContainer("container.bdbxml");

    // 입력스트림을 가져옴
    XmlInputStream theStream = myManager.createLocalFileInputStream(fileName);

    // 실제 put을 실행
    myContainer.putDocument(docName,     // 도큐먼트의 이름
                            docString,   // 실제 도큐먼트의 문자열
                            null);       // XmlDocumentConfig 객체
} catch (XmlException e) {
    // 오류 처리가 여기에 옴
    // 해당 이름의 문서가 컨테이너에 이미 있는 경우 발생하는 
    // XmlException.UNIQUE_ERROR를 확인할 수 있다
    // 이 예외가 thorw되면 다른 이름으로 다시 put을 시도하시오
} finally {
    try {
        if (myContainer != null) {
            myContainer.close();
        }

        if (myManager != null) {
            myManager.close();
        }
    } catch (XmlException ce) {
        // Exception handling goes here
    }
} 
```