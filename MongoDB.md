# 기본 명령어
- `mongod` - MongoDB 서버 실행
- `mongosh` - MongoDB 쉘 실행(MongoDB Shell)<br>과거의 mongo 명령어를 대체한 것
- `use <DB 이름>` - 데이터베이스 선택 또는 생성
- `show dbs` - 현재 MongoDB 서버에 존재하는 모든 데이터베이스 목록을 보여주기
- `db` - 현재 사용 중인 db
- `show collections` - 현재 선택된 데이터베이스 내에 있는 모든 컬렉션의 목록을 표시
- `db.<collections>.find()` - 특정 컬렉션에 저장된 문서들을 조회