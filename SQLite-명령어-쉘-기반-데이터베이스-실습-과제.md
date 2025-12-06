# 1. 실습 결과

### sqlite3.exe 실행 화면
<img width="979" height="512" alt="image" src="https://github.com/user-attachments/assets/916b51fc-2fa8-4942-838b-37638c9e2e2b" />

### CREATE TABLE 실행 및 .table 확인 화면
<img width="979" height="512" alt="image" src="https://github.com/user-attachments/assets/2959a73e-af51-4e90-966d-7c447d79ddda" />

### INSERT 실행 및 SELECT 조회 결과 화면 (오류 메시지 포함)
<img width="979" height="512" alt="image" src="https://github.com/user-attachments/assets/b45ed41f-5957-4a78-b3ef-c15a35ceca5b" />

### .save 및 .open 실행 화면
<img width="979" height="512" alt="image" src="https://github.com/user-attachments/assets/178a9762-e645-491e-9641-1b7f670cfd63" />
<img width="979" height="512" alt="image" src="https://github.com/user-attachments/assets/88d9ac56-25df-4ba7-a2ee-845454af195a" />


# 2. 실습 소감
SQLite에서 SQL 명령어를 직접 입력해 테이블을 생성해보았다. 중복 키를 입력했을 때 뜨는 오류 메시지(기본키 제약조건)를 통해 정상적인 데이터만 입력할 수 있다는 것을 알았고, 작업하던 데이터베이스를 파일로 저장한 뒤 다시 불러와 조회해보는 과정을 통해 데이터베이스의 기본 동작 원리를 조금 더 이해할 수 있었다.