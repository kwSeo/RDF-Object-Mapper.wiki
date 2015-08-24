#RtOM(알톰, RDF to Object Mapper) 소개
  RtOM(RDF to Object Mapper)는 RDF(Resource Description Framework)의 SPARQL 쿼리 결과를 Java 객체에 매핑해주는 라이브러리이다. 정의된 XML을 통해 설정을 하고 SPARQL을 관리해서 소스코드로부터 SPARQL을 독립시킨다. 또한 쿼리 결과를 지정한 클래스나 ResultMap 설정에 따라서 매핑을 하여 클래스 객체를 제공한다.

  SQL은 JDBC라는 Java 표준이 있어 별 무리없이 데이터베이스에 질의할 수 있으며 이를 더 편하고 효율적이게 해주는 많은 라이브러리 또는 프레임워크가 존재한다. 하지만 SPARQL은 아직 이렇다할 Java 표준이 존재하지 않으며 라이브러리나 프레임워크도 많이 존재하지 않는다. 존재하는 라이브러리와 프레임워크도 그 사용법에 모두 다르며 SPARQL을 통해 질의를 할때 JDBC에 비해 매우 복잡한 모습을 보여준다.

  RtOM을 사용한다면 복잡한 절차없이 보다 쉽게 SPARQL 쿼리 결과를 사용할 수 있다. 

#Installation
RtOM을 사용하기 위해서는 클래스패스 상에 RDF-object-mapper-x.y.z.jar가 존재해야 한다. 직접 jar파일을 다운받아 사용하거나 Maven을 통해 빌드할 수 있다.

##Download Jar File
[Github](https://github.com/kwSeo/RDF-Object-Mapper)의 릴리스 목록을 확인해보면 jar파일을 다운받을 수 있다. 
RDF-object-mapper-1.0.0.jar와 lib폴더의 필요 라이브러리들을 클래스패스(또는 Java 빌드 패스)에 추가해준다. [다운로드 페이지](https://github.com/kwSeo/RDF-Object-Mapper/releases)

##Maven
준비 중입니다...

##Gradle
준비 중입니다...