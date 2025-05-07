## 25/05/07

### BE - tamnara/backend/news flow 분석

#### 전체 통신 구조 문서: 프런트 → 백엔드 → AI 서버

---

##### 1. 전체 요청 흐름 요약표

| 요청 방향        | 출발지         | 도착지           | HTTP | Endpoint (API)                   | 요청 DTO / 파라미터           | 처리 설명 |
|------------------|----------------|------------------|------|----------------------------------|-------------------------------|-----------|
| 프런트 → 백엔드  | 프론트         | NewsController   | POST | `/news`                          | `NewsCreateRequest` (form-data) | 뉴스 생성 요청, AI 3종 호출 후 DB 저장 |
| 백엔드 → AI 서버 | NewsServiceImpl| AI 서버          | POST | `/timeline`                      | `AINewsRequest`               | 키워드 기반 요약 및 타임라인 생성 |
| 백엔드 → AI 서버 | NewsServiceImpl| AI 서버          | POST | `/merge`                         | `AITimelineMergeRequest`      | 타임라인 카드 병합 |
| 백엔드 → AI 서버 | NewsServiceImpl| AI 서버          | POST | `/comment`                       | `AIStatisticsRequest`         | 여론 통계 생성 |
| 프런트 → 백엔드  | 프론트         | NewsController   | GET  | `/news` (offset=0)               | 쿼리 파라미터                 | 뉴스 최초 목록 요청 |
| 프런트 → 백엔드  | 프론트         | NewsController   | GET  | `/news?category=IT&offset=20`    | 쿼리 파라미터                 | 추가 목록 요청 |
| 프런트 → 백엔드  | 프론트         | NewsController   | GET  | `/news/hotissue`                 | 없음                          | Hot 이슈 조회 |
| 프런트 → 백엔드  | 프론트         | NewsController   | GET  | `/news/{id}`                     | PathVariable (newsId)         | 뉴스 상세 조회 |
| 프런트 → 백엔드  | 프론트         | NewsController   | PATCH| `/news/{id}`                     | PathVariable (newsId)         | 뉴스 갱신 요청, AI 재호출 |
| 프런트 → 백엔드  | 프론트         | NewsController   | DELETE | `/news/{id}`                   | PathVariable (newsId)         | 뉴스 삭제 (관리자 권한) |

---

##### 2. 백엔드 → AI 서버 요청 예시

###### `/timeline` 요청 (뉴스 생성)

```json
{
  "query": ["윤석열", "정책", "한국은행"],
  "startAt": "2024-01-01",
  "endAt": "2024-04-30"
}
```

`/merge` 요청 (타임라인 병합)

```json
{
  "timeline": [
    {
      "title": "금리 인상 발표",
      "content": "한국은행은 기준금리를 3.5%로 인상했다.",
      "source": ["https://news1", "https://news2"],
      "duration": "DAY",
      "startAt": "2024-04-01",
      "endAt": "2024-04-01"
    },
    {
      "title": "경제 위기 경고",
      "content": "여러 기관에서 경기침체 경고를 내놓았다.",
      "source": ["https://news3"],
      "duration": "DAY",
      "startAt": "2024-04-02",
      "endAt": "2024-04-02"
    }
  ]
}
```

###### `/comment` 요청 (여론 통계)

```json
{
  "query": ["금리", "경제", "정책"],
  "num": 100
}
```

---

##### 3. DTO 역할 분류

| DTO 이름 | 사용 위치 | 사용 방향 | 분류 | 설명 |
|----------|-----------|------------|--------|------|
| `NewsCreateRequest` | Controller → Service | 프런트 → 백엔드 | 요청 DTO | 키워드 기반 뉴스 생성 요청 |
| `NewsDetailResponse` | Service → Controller | 백엔드 → 프런트 | 응답 DTO | 뉴스 상세 반환 |
| `NewsCardDTO` | Service 내부에서 생성 | 백엔드 → 프런트 | 응답 DTO | 뉴스 목록 카드 |
| `StatisticsDTO` | AI 응답 + 프런트 응답 | AI → 백엔드, 백엔드 → 프런트 | 복합 DTO | 긍/중/부 여론 통계 |
| `TimelineCardDTO` | AI 응답 + 프런트 응답 | AI → 백엔드, 백엔드 → 프런트 | 응답 DTO | 타임라인 카드 |
| `AINewsRequest` | Service에서 생성 | 백엔드 → AI | 요청 DTO | 키워드 기반 요약 요청 |
| `AINewsResponse` | Service에서 수신 | AI → 백엔드 | 응답 DTO | 요약 + 타임라인 포함 응답 |
| `AITimelineMergeRequest` | Service에서 생성 | 백엔드 → AI | 요청 DTO | 카드 병합 요청 |
| `AIStatisticsRequest` | Service에서 생성 | 백엔드 → AI | 요청 DTO | 여론 통계 요청 |

---

##### 4. 흐름 개념도

```
[프런트]
   │
   └── POST /news ──────┐
                        ▼
                 [NewsController]
                        │
                ┌───────┴────────┐
                ▼                ▼
         POST /timeline      POST /merge
                │                │
                └── AI 서버 ◄────┘
                        │
                POST /comment
```


