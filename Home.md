# 내 택배는 어디에? 간단한 배송내역 스크래핑
Spring Boot 연습 프로그램

## 사용한 기술
Java, Spring Boot

## 제공되는 기능
로젠, 한진, CJ, 롯데, 우체국 택배 스크래핑

## 주소
 - Condition Check : 127.0.0.1:10171/api/Condition (Get 통신)
 - 조회시 : 127.0.0.1:10171/api/SearchDelivery (Post 통신)

## 조회시 데이터 설정
 - serviceName : 조회할 택배사 이름
 - inVoiceNumber : 조회할 운송장 번호

## 데이터 구조(Json)
{
 "serviceName":"택배사이름",
 "invoiceNumber":"운송장번호"
}

## 택배사 코드
1. rozen==> 로젠택배
2. hanjin==> 한진택배
3. cj==> CJ대한통운
4. lotte==> 롯데택배
5. postoffice==> 우체국택배


