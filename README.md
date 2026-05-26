# 주식 데이터 수집 자동화 파이프라인

## 개요
네이버 금융에서 상한가 · 거래량 상위 종목을
매일 자동 수집하여 PostgreSQL에 저장하고
Slack으로 알림을 전송하는 자동화 시스템

## 시스템 아키텍처
[이미지 삽입]

## 기술 스택
- 워크플로우: n8n
- 데이터 수집: HTTP Request + JavaScript 파싱
- 저장: PostgreSQL + pgvector (Oracle Cloud)
- 알림: Slack API
- 인프라: Docker, Oracle Cloud A1.Flex

## 주요 기능
- 평일 15:35 자동 실행 (Schedule Trigger)
- 상한가 종목 파싱 (ETF 자동 필터링)
- 거래량 1000만주 이상 종목 파싱
- 중복 방지 (ON CONFLICT DO NOTHING)
- PostgreSQL 이력 데이터 적재
- Slack 실시간 알림

## 데이터 구조
\`\`\`sql
CREATE TABLE stock_events (
    id          SERIAL PRIMARY KEY,
    date        DATE NOT NULL,
    code        VARCHAR(10),
    name        VARCHAR(50),
    event_type  VARCHAR(20),  -- 상한가 | 거래량1000만
    price       INTEGER,
    volume      BIGINT,
    cause_type  VARCHAR(20),  -- 원인 분류 (직접 입력)
    cause_summary TEXT,
    next_day_result VARCHAR(10)
);
\`\`\`

## 실행 결과
[슬랙 메시지 스크린샷 삽입]
