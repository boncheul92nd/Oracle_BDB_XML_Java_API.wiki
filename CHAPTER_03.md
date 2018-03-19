# 3장 - Windows용 Berkeley DB XML 빌드

`Berkeley DB XML`배포판은 기본 `C++`라이브러리, 3개의 타사 라이브러리 및 `Java`, `Perl`, `Python`, `PHP`, `Tcl`과 같은 추가 언어 인터페이스를 위한 선택적 라이브러리 등 여러 라이브러리들로 구성된다. 기본 라이브러리와 `Java`, `Tcl`, `PHP` 인터페이스를 작성하는 방법은 여기에 포함되어 있다. 다른 언어 바인딩에 대한 지침은 해당 디렉토리에 나타난다.

```
dbxml-6.0.xx/dbxml/src/{perl,python}.
```

모든 바인딩에는 `C++`라이브러리와 타사 라이브러리가 필요하다.

## 3rd-Party 라이브러리

`Berkeley DB XML`은 여러 오픈 소스 라이브러리를 사용한다. 이들 각각의 패키지는 무료로 사용 가능하며 오픈 소스 라이센스하에 배포된다. `Berkeley DB XML`배포는 모든 타사 라이브러리의 호환 버전을 번들로 제공한다. 추가 다운로드는 필요하지 않다. 다른 버전의 사용은 작동하지 않을 수 있다. 확실하지 않은 경우 `Berkeley DB XML`포럼에 문의하시오. `Berkeley DB XML`에는 다음과 같은 타사 라이브러리가 필요하다.

* [**`Berkeley DB`**](http://www.oracle.com/technetwork/database/database-technologies/berkeleydb/downloads/index.html)
    
    `Berkeley DB`는 범용 데이터베이스 툴킷이다. 이번 버클리 DB XML릴리스에는 `Berkeley DB 6.1.x`릴리스가 포함되어 있으며 버클리 DB 4.3.28 릴리스 이상이 필요하다.

* [**`Xerces`**](http://xerces.apache.org/xerces-c/index.html)

    `Xerces`는 `Apache`에서 `XML`구문 분석 기술 및 `DOM`을 구현한 것이다. 빌드에는 `Xerces`의 소스 릴리스가 필요하며 바이너리 릴리스는 필요하지 않다. 이 버클리 DB XML 버전은 `Xerces-C 3.1.2`를 번들로 제공하며 `Xerces 3.0.1`이상이 필요하다.

* [**`XQilla`**](http://xqilla.sourceforge.net/HomePage)

    `XQilla`는 `XQuery 3.0` 및 `XPath 2.0`의 오픈 소스 부분 구현이다. `Berkeley DB XML`은 `XQilla 2.3`릴리스 번들로 제공한다. 최신 버전의 `XQilla`는 작동하지만 공식적으로 지원되지는 않는다.

* [**`ZLIB`**](http://www.zlib.net)
 
    `ZLIB`은 오픈 소스 압축 라이브러리이다. 이번 버클리 DB XML 릴리즈는 `ZLIB 1.2.3`의 바이너리 릴리즈를 번들로 제공한다. `Wholedoc`컨테이너 압축이 필요하지 않은 경우에는 필요하지 않다.

## Windows에서 Berkeley DB XML 사용

`Berkeley DB XML`을 사용하는 응용 프로그램은 `Berkeley DB XML`, `Berkeley DB`, `XQilla` 및 `Xerces C++`의 네 가지 라이브러리를 사용한다. 컴파일 할 때 이러한 패키지의 일부 포함 파일을 사용할 수 있어야 하며 응용프로그램을 연결할 때 라이브러리가 포함되어야 한다.

응용프로그램을 실행할 때 각 `DLL`은 `PATH`의 디렉토리에서 사용할 수 있어야 한다. `Windows/system32`와 같이 `PATH`에 이미 있는 디렉토리에 `DLL`을 복사하거나 `PATH`변수에 `DLL`중 하나를 포함하는 각 디렉토리를 추가하여 이 작업을 수행할 수 있다. `Berkeley DB XML`의 기본 빌드는 이 프로세스를 단순화하기 위해 모든 라이브러리 `DLL`을 단일 디렉토리에 배치한다.

## Berkeley DB XML include File 위치

일반적인 `Berkeley DB XML`응용 프로그램에는 `Berkeley DB XML` 및 `Berkeley DB`의 `include 파일`만 필요하다. 응용프로그램이 `Xerces C++`라이브러리의 인터페이스를 사용하는 경우에는 `Xerces 헤더파일`도 포함해야 한다.

다음은 `Berkeley DB XML`배포에 필요할 수 있는 파일들의 위치이다. `include 파일`은 빌드 중에 복사된다. 빌드가 성공적이거나 바이너리 배포본을 가지고 있다면 첫 번째 위치만 필요하다. 배포본과 일치하도록 버전 번호를 수정해야 할 수도 있다.

```
dbxml-6.0.xx/include
dbxml-6.0.xx/dbxml/include
dbxml-6.0.xx/db-6.1.26/build_windows
dbxml-6.0.xx/xerces-c-src/src
```