#RDF-Object-Mapper 소개
  RDF(Resource Description Framework)-Object-Mapper는 SPARQL 쿼리 결과를 Java 객체에 매핑해주는 라이브러리이다. 정의된 XML을 통해 설정을 하고 SPARQL을 관리해서 소스코드로부터 SPARQL을 독립시킨다. 또한 쿼리 결과를 지정한 클래스나 ResultMap 설정에 따라서 매핑을 하여 클래스 객체를 제공한다.(RDF-Object-Mapper라는 이름은 아직 임시로 사용되는 이름이고 추후에 이 라이브러리만의 이름을 지어줄 것이다)

  SQL은 JDBC라는 Java 표준이 있어 별 무리없이 데이터베이스에 질의할 수 있으며 이를 더 편하고 효율적이게 해주는 많은 라이브러리 또는 프레임워크가 존재한다. 하지만 SPARQL은 아직 이렇다할 Java 표준이 존재하지 않으며 라이브러리나 프레임워크도 많이 존재하지 않는다. 존재하는 라이브러리와 프레임워크도 그 사용법에 모두 다르며 SPARQL을 통해 질의를 할때 JDBC에 비해 매우 복잡한 모습을 보여준다.

  RDF-Object-Mapper를 사용하면 복잡한 절차없이 SPARQL 쿼리 결과를 사용할 수 있다. 

#설치하기
  배포 후 업데이트 예정...