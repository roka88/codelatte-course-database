# Table of contents

* [데이터베이스](README.md)

## 1. 데이터베이스 개요 <a href="#section1" id="section1"></a>

* [데이터베이스를 왜 배워야 하는가?](section1/1.md)
* [데이터베이스란?](section1/2.md)

## 2. 릴레이션 - 워밍업 <a href="#section2" id="section2"></a>

* [릴레이션](section2/1.md)
* [키(key)](section2/2.md)
* [무결성(integrity) 제약조건](section2/3.md)

## 3. 관계형 데이터베이스 설계 <a href="#section3" id="section3"></a>

* [관계형 모델 설계 과정과 요구사항](section3/1.md)
* [ERD의 엔티티와 속성](section3/2.md)
* [└ \[실전 문제\] 엔티티와 속성 그리기](section3/2.1.md)
* [ERD의 관계와 카디날리티](section3/3.md)
* [ERD의 관계와 참여](section3/4.md)
* [└ \[실전 문제\] 엔티티의 관계와 참여](section3/4.1.md)
* [ERD와 스키마 사상](section3/5.md)
* [└ \[실전 문제\] 엔티티의 사상](section3/5.1.md)
* [Crow's Foot Notation](section3/6.md)

## 4. SQL Dive <a href="#section4" id="section4"></a>

* [SQL 개요](section4/1.md)
* [테이블의 생성과 수정과 삭제](section4/2.md)
* [└ \[SQLite3\] 테이블의 생성과 수정과 삭제](section4/2.1.md)
* [└ \[MySQL\] 테이블의 생성과 수정과 삭제](section4/2.2.md)
* [키와 무결성 참조 조건](section4/3.md)
* [└ \[SQLite3\] 키와 참조 무결성 제약조건](section4/3.1.md)
* [└ \[MySQL\] 키와 참조 무결성 제약조건](section4/3.2.md)
* [\[문제\] 스키마를 테이블로 만들기](section4/4.md)
* [데이터의 삽입, 수정, 삭제](section4/5.md)
* [데이터의 검색(SELECT)](section4/6.md)
* [└ 조건식의 시작(WHERE)](section4/6.1.md)
* [└ 패턴으로 찾는 법 (LIKE)](section4/6.2.md)
* [└ 두 개 이상의 조건식으로 찾는법(논리 연산자)](section4/6.3.md)
* [└ 집계를 도와주는 집계 함수](section4/6.4.md)
* [└ 데이터 그룹화(GROUP BY)](section4/6.5.md)
* [└ 두 개 이상의 테이블의 정보를 결합(JOIN)](section4/6.6.md)
* [└ SELECT 구문 내의 SELECT 구문(서브 쿼리)](section4/6.7.md)

## 5. 관계 대수 <a href="#section5" id="section5"></a>

* [\[중요!\] 관계 대수(relational algebra)](section5/1.md)

## 6. 릴레이션의 악취를 맡는법(정규화) <a href="#section6" id="section6"></a>

* [릴레이션 분석 지침](section6/1.md)
* [정규화와 함수적 종속성](section6/2.md)
* [1NF](section6/3.md)
* [2NF](section6/4.md)
* [3NF](section6/5.md)
* [BCNF](section6/6.md)

## 7. 인덱스(index) <a href="#section7" id="section7"></a>

* [기억장치와 DBMS](section7/1.md)
* [인덱스의 기본 이해](section7/2.md)
* [인덱스의 기본 이론](section7/3.md)
* [DBMS의 인덱스](section7/4.md)
* [인덱스와 옵티마이저 실행 계획 1](section7/5.md)
* [인덱스와 옵티마이저 실행 계획 2](section7/6.md)
* [\[문제\] 인덱스와 인덱스로 해결하기 어려운 문제](section7/7.md)

## 8. 트랜잭션 <a href="#section8" id="section8"></a>

* [트랜잭션 개요](section8/1.md)
* [트랜잭션의 네 가지 성질](section8/2.md)
* [트랜잭션의 동시성과 LOCK 1](section8/3.md)
* [트랜잭션의 동시성과 LOCK 2](section8/4.md)
* [트랜잭션의 동시성과 고립성](section8/5.md)

## 9. JDBC(클라이언트와 DBMS 소통) <a href="#section9" id="section9"></a>

* [JDBC 개요와 튜토리얼](section9/1.md)
* [메모장 프로그램과 DBMS 연결](section9/2.md)
