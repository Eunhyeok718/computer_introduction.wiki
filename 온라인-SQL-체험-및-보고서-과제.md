# 1. 실습 환경
MySQL 5.6 사용

<img width="1300" height="530" alt="image" src="https://github.com/user-attachments/assets/48e1a220-cd5e-416e-90ea-b356b99cbe26" />

# 2. SQL 실행 결과
## A-1
<img width="1300" height="250" alt="image" src="https://github.com/user-attachments/assets/d08895e5-df37-40a8-b573-e25bf0adc2ab" />
<img width="1300" height="250" alt="image" src="https://github.com/user-attachments/assets/61613b3a-e5e6-49a1-8d57-efbf74aa2d65" />

### A-2
<img width="1300" height="250" alt="image" src="https://github.com/user-attachments/assets/d67ae969-3176-476a-8c44-c8ab513db286" />
<img width="1300" height="150" alt="image" src="https://github.com/user-attachments/assets/39403504-70f9-438b-81bc-cd5b491b7d47" />

## B-1
<img width="1300" height="250" alt="image" src="https://github.com/user-attachments/assets/f1806b16-9ed2-4130-b28e-75c66c48fe77" />
<img width="1300" height="150" alt="image" src="https://github.com/user-attachments/assets/41d94624-02d0-46a4-9bb9-b3862ed15c00" />

### B-2
<img width="1300" height="250" alt="image" src="https://github.com/user-attachments/assets/af8e8d9c-2385-4833-964b-7027a2bedb45" />
<img width="1300" height="170" alt="image" src="https://github.com/user-attachments/assets/b64bd800-2f03-4b12-96a6-e800c97f5bbe" />

### B-3
<img width="1300" height="250" alt="image" src="https://github.com/user-attachments/assets/74de39a2-f59e-4e85-9ac7-f2e6021f599c" />
<img width="1300" height="120" alt="image" src="https://github.com/user-attachments/assets/8e9794db-7bef-4aa9-ac3c-956d489db835" />

### B-4
<img width="1300" height="250" alt="image" src="https://github.com/user-attachments/assets/1f99ec77-02bf-403d-acfe-facec60c373d" />
<img width="1300" height="120" alt="image" src="https://github.com/user-attachments/assets/45214c19-ef31-4d54-9280-f649a2ed1450" />

# 3. 개념 정리

## 관계 스키마 vs 속성
* 관계 스키마: 테이블의 이름과 속성들의 집합으로 이루어진 데이터베이스의 전체적인 설계도
* 속성: 테이블의 열에 해당하며, 데이터를 구성하는 가장 작은 논리적 단위
* 차이점: 속성은 테이블을 이루는 개별적인 구성 요소이고, 관계 스키마는 이들을 포함한 전체 틀이다

## DROP vs DELETE
* DROP: 데이터 정의어(DDL)로, 저장된 데이터뿐만 아니라 테이블의 구조까지 모두 삭제하는 명령어
* DELETE: 데이터 조작어(DML)로, 테이블 구조는 그대로 남겨두고 내부의 데이터만 삭제하는 명령어
* 차이점: DELETE는 테이블 구조를 남긴 채로 데이터만 삭제하지만, DROP은 테이블 구조까지 없앤다