# MongoDB란?
MongoDB는 오픈 소스 NoSQL 데이터베이스 시스템으로, 전통적인 관계형 데이터베이스와는 다른 방식으로 데이터를 관리한다.<br>MongoDB는 문서 지향(document-oriented) 데이터베이스로, 데이터를 JSON과 유사한 형식인 BSON(Binary JSON)으로 저장한다.<br>이로 인해 데이터 구조가 유연하며, 스키마를 미리 정의하지 않고도 다양한 형식의 데이터를 저장할 수 있다.
![image](https://github.com/user-attachments/assets/e270aadc-1a8f-446a-bf7f-6b74d73a6531)

<br><br><br>

## 기본 명령어
- `mongod` - MongoDB 서버 실행
- `mongosh` - MongoDB 쉘 실행(MongoDB Shell)<br>과거의 mongo 명령어를 대체한 것
- `use <DB 이름>` - 데이터베이스 선택 또는 생성
- `show dbs` - 현재 MongoDB 서버에 존재하는 모든 데이터베이스 목록을 보여주기
- `db` - 현재 사용 중인 db
- `show collections` - 현재 선택된 데이터베이스 내에 있는 모든 컬렉션의 목록을 표시
- `db.<collections>.find()` - 특정 컬렉션에 저장된 문서들을 조회
- `db.<collections>.deleteMany({})` - 특정 조건을 만족하는 모든 문서를 삭제합니다.