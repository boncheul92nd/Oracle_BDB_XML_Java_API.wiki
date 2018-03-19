# 1장 - Berkeley DB XML 소개

Berkeley DB XML(DBD XML)은 고유한 형식으로 XML 데이터를 저장하고 관리하도록 특별히 고안된 프로그래밍 방식의 툴킷이다. DBD XML은 기본은 Berkeley DB 데이터베이스의 제품 위에 구축되었으며, 빠르고 안적적이며 확장 가능하며 중요한 데이터베이스 자원을 제공한다. 응용프로그램 개발자는 Berkeley DB 데이터 저장소, Berkeley DB 동시 데이터 저장소, Berkeley DB 트랜잭션 데이터 저장소 또는 Berkeley DB 고가용성 같이 특정 응용 프로그램에 가장 적합한 버전의 Berkeley DB 를 선택할 수 있다.

`BDB XML`은 `XQuery 3.0`과 `XPath 2.0`을 통한 도큐먼트 쿼리 지원을 제공한다. `XQuery`는 `W3C`권장을 따른다. `BDB XML`은 또한 도큐먼트 내용 수정을 위한 `XQuery` 업데이트를 지원한다. 또한 `BDB XML`은 `XQuery Test Suite, ver 1.0`에 대해 테스트되었으며 결과는 `W3C`에 게시되었다.

이 문서는 `BDB XML`에 대한 매우 높은 수준의 명세를 제공한다. 이 문서의 독자와 `BDB XML`사용자는 `XML`, `XQuery`, `XPath`, `C++` 또는 `Java` 및 `Berkeley DB`에 대한 기초 지식이 있다고 가정한다.

또한 이 문서에서는 라이브러리를 작성하는 방법과 라이브러리를 컴파일하고 응용 프로그램과 링크하는 방법에 대한 지침을 제공한다.

`Berkeley DB XML`에 대한 간단한 둘러보기는 [`Berkeley DB XML 소개`](https://docs.oracle.com/cd/E17276_01/html/intro_xml/index.html) 를 참조하시오. `BDB XML`에 대한 전체 소개는 `Berkeley DB XML Getting Started Guide`의 [`C++`](https://docs.oracle.com/cd/E17276_01/html/gsg_xml/cxx/introduction.html) 또는 [`Java`](https://docs.oracle.com/cd/E17276_01/html/gsg_xml/java/introduction.html)버전을 참조하시오. `BDB XML API`에 대한 자세한 설명은 `C++ api reference` 또는 [`javadoc`](https://docs.oracle.com/cd/E17276_01/html/java/index.html)을 참조하시오.

## 아키택쳐

![xml_fig_1](https://github.com/boncheul92nd/Oracle_BDB_XML_Java_API/blob/master/img/xml_fig_1.gif)
 
Berkeley DB XML은 Berkeley DB 위에 `C++`라이브러리로 구현된다. `BDB XML`은 클라이언트 응용 프로그램에 내장된 공유 라이브러리로 배포된다. `BDB XML`라이브러리는 `C++` 및 `Java`응용 프로그램이 `XML`데이터 컨테이너와 상호 작용할 수 있도록 하는 `API`를 제공한다. 위의 그림은 Berkeley DB XML 시스템 `아키텍쳐`를 보여준다.

`BDB XML`은 데이터 저장 및 트랜잭션 관리를 위해 `Berkeley DB`를 사용한다. 클라이언트 응용 프로그램은 `Berkeley DB`의 내부 사용을 많이 숨기고 있지만 일부 `BDB XML API` 메소드는 `Berkeley DB`객체 핸들을 매개 변수로 허용하기 때문에 기본 `Berkeley DB API`에 대한 이해가 필요하다. 특히 트랜잭션 애플리케이션은 백업 및 복원, 아카이브, 데이터베이스 복구 등과 같은 작업을 위해 `Berkeley DB`데이터베이스 관리 인터페이스를 완전히 이해해야 한다.

`BDB XML`라이브러리는 도큐먼트 스토리지, `XML`인덱싱 및 관리, 쿼리 최적화 및 쿼리 실행과 같은 몇 가지 주요 구성 요소로 이루어졌다.

## 도큐먼트 스토리지

`Berkeley DB XML`에서 도큐먼트는 컨테이너에 저장된다. 컨테이너는 명명되며 도큐먼트 색인 및 색인 통계, 데이터 사전 및 기타 시스템 메타 데이터와 같은 정보를 위한 여러 `Berkeley DB`데이터베이스가 포함 된 파일이다. 컨테이너는 인덱스, 도큐먼트 이름, 컨테이너 유형 및 기타 컨테이너 별 정보의 범위이다. 클라이언트 응용프로그램은 여러 컨테이너에서 동시에 작업할 수 있으며 컨테이너 내의 도큐먼트 배치를 제어한다. 클라이언트 응용 프로그램은 `Berkeley DB`데이터베이스에 데이터를 저장할 수도 있다. 클라이언트 응용프로그램은 컨테이너에 대해 다음 작업을 수행 가능하다.

* 컨테이너 생성 및 제거
* 컨테이너에 인덱스 추가 및 인덱스 삭제
* 응용프로그램 내에서 사용할 컨테이너 열기
* 컨테이너에 도큐먼트를 삽입하거나 삭제
* 컨테이너에서 도큐먼트 가져오기
* 기존 도큐먼트의 전부 또는 일부를 업데이트
* 도큐먼트 메타데이터를 설정, 수정 또는 제거
* `XQuery`또는 `XPath`식을 사용하여 컨테이너 쿼리
* 컨테이너 닫기
* 도큐먼트 및 컨테이너의 이름 변경
* 컨테이너를 텍스트 파일로 덤프
* 컨테이너 덤프가 생성한 텍스트 파일에서 컨테이너를 로드
* 컨테이너가 내부적으로 일관성이 있는지 확인