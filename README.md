# Baseball Transaction & Articles Crawler

MLB 트랜잭션과 야구 관련 기사를 크롤링하여 이메일로 발송하는 자동화 스크립트.

## 크롤링 소스

| 스크립트 | 소스 | 설명 |
|---------|------|------|
| `crawl_transactions.py` | MLB.com | 최근 2일간 트랜잭션 (Trade, DFA, Waiver 등) |
| `crawl_articles.py` | Baseball Prospectus, Fangraphs, Driveline | 야구 분석 기사 |

## 환경변수

| 변수 | 설명 |
|------|------|
| `GMAIL_ADDRESS` | 발신 Gmail 주소 |
| `GMAIL_APP_PASSWORD` | Gmail 앱 비밀번호 |
| `RECIPIENT_EMAIL` | 수신자 이메일 (쉼표로 복수 가능) |

## 로컬 실행

```bash
pip install -r requirements.txt

# 환경변수 설정 후 실행
export GMAIL_ADDRESS="your@gmail.com"
export GMAIL_APP_PASSWORD="앱비밀번호"
export RECIPIENT_EMAIL="받을사람@email.com"

python3 crawl_transactions.py
python3 crawl_articles.py
```

## 자동 실행 (cron-job.org)

https://cron-job.org 에서 스케줄 등록하여 자동 실행 중.

- 사이트: https://cron-job.org
- 방식: 등록된 URL을 주기적으로 호출하여 스크립트 실행 트리거

## 참고사항

- `sent_transactions.json` / `sent_articles.json`: 이미 발송한 항목 기록 (중복 방지)
- Driveline은 현재 목록 페이지의 게시물을 수집하고 발송 기록으로 중복 제거 (BP, FG는 최근 2일)
- Driveline(Shopify 기반)은 brotli 압축 이슈로 별도 헤더 사용
