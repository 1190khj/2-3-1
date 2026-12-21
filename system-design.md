# 설계 문서 — Personal Knowledge System (PKS)

## 1. 자동화 대상 업무

나는 유튜브 채널 '1분미만'의 새 영상을 주기적으로 확인하고, 영상에서 전달하는 지식을 생성형 AI로 추출해 개별 지식 단위로 Google Sheets에 저장하는 반복 업무를 자동화했다.

기존에는 영상을 직접 확인해 핵심 내용을 메모해야 했다. 앞으로는 영상 제목이나 키워드뿐 아니라 원본을 다시 보지 않아도 이해할 수 있는 설명을 축적하고, 필요한 경우 원본 영상과 해당 시각으로 돌아갈 수 있는 지식 관리 시스템으로 발전시키고 싶다. 다만 지금은 자동 수집·분석·분기·저장을 구현 범위로 삼았으며, AI가 추출한 내용의 사실 검증이나 의미 기반 연결은 완료하지 않았다.

### 도구 선택

비교 분석 보고서에서 확인한 무료 운영 방식, 데이터 매핑/분기 구성 편의, 실행 기록 확인이라는 기준으로 Make를 최종 선택했다. n8n Cloud에서도 동일한 핵심 흐름을 구현했지만 장기적인 무료 운영을 우선했다.

## 2. 설계도 및 모듈

시나리오: `TEST_02_YouTube_RSS`

```mermaid
flowchart TD
    A["RSS 1: 신규 영상 확인 (6시간)"] --> B["Sheets 11: 영상 ID 중복 검색"]
    B --> C{"Router 12: 기존 영상인가?"}
    C -->|검색 0건| D["HTTP 2: Gemini 영상 분석"]
    C -->|검색 1건 이상| L["Sheets 13: 중복 Logs"]
    D -->|HTTP 정상| E["JSON 3: 응답 파싱"]
    D -->|HTTP 오류| M["Sheets 14: 오류 Logs"]
    M --> N["Gmail 16: 오류 메일"]
    N --> O["Retry 15: 최대 2회, 5분 간격"]
    E --> F{"Router 8: analysis_success"}
    F -->|true| G["Sheets 5: Videos 1행"]
    G --> H["Iterator 4: knowledge 배열 분리"]
    H --> I["Sheets 7: Knowledge에 각 지식 저장"]
    F -->|false| J["Sheets 9: 분석 실패 Logs"]
```

![Make 핵심 구성 및 Active 설정](evidence/make_graph.png)

| 구분 | 설정/역할 |
|---|---|
| 트리거 | RSS Watch RSS feed items, 채널 신규 영상 확인, 6시간 간격, 최대 5개/회 |
| 액션 1 | Search Rows, Videos의 video_id(A) = RSS id, Limit 1 |
| 조건 분기 1 | Router 12, Total number of bundles가 0이면 신규, 0보다 크면 중복 |
| 액션 2 (생성형 AI) | HTTP POST로 Gemini에게 공개 YouTube 영상과 분석 지시 전달 |
| 액션 3 | JSON Parse, candidates → content → parts → text |
| 조건 분기 2 | Router 8, analysis_success Boolean true/false |
| 액션 4 | Videos에 영상 메타데이터, AI topic, 지식 수 기록 |
| 액션 5 | Iterator, knowledge[] 배열을 개별 번들로 분리 |
| 액션 6 | Knowledge에 각 지식 저장 |
| 예외 | 중복·분석 실패·HTTP 오류 Logs 기록, HTTP 오류 시 이메일 및 재시도 경로 |

RSS 주소: `https://www.youtube.com/feeds/videos.xml?channel_id=UC2xkO7XCiStWfR3fKbzkbqw`

Gemini 설정: POST `https://generativelanguage.googleapis.com/v1beta/models/gemini-3.5-flash-lite:generateContent`, Header `x-goog-api-key` (키 비공개), JSON 본문, 응답 파싱 Yes, Timeout 120초, HTTP 실패 시 오류 반환 Yes. 영상 주소는 RSS의 URL을 동적으로 매핑했다.

### AI 요청 및 출력 구조

아래는 실제 사용한 JSON 본문 구조와 상세 프롬프트이다. `{{1.url}}`은 Make RSS 모듈에서 전달되는 값이다.
```json
{
  "contents": [
    {
      "parts": [
        {
          "file_data": {
            "file_uri": "{{1.url}}"
          }
        },
        {
          "text": "첨부된 유튜브 영상을 직접 분석하라. 목적은 영상에서 전달하는 지식을 개인 지식 관리 시스템에 저장하는 것이다. 영상의 핵심 주제와 개별 사실, 개념, 원리를 추출하라. 각 지식의 설명은 원본 영상을 시청하지 않아도 이해할 수 있는 독립적이고 완결된 문장으로 작성하라. 단순히 제목과 키워드만 나열하지 마라. 영상에서 전달하지 않은 외부 지식은 추가하지 마라. 확인할 수 없는 내용은 추측하지 마라. 영상 내용에 접근할 수 없다면 analysis_success를 false로 설정하고 knowledge는 빈 배열로 반환하라. 한국어로 출력하라."
        }
      ]
    }
  ],
  "generationConfig": {
    "responseMimeType": "application/json",
    "responseJsonSchema": {
      "type": "object",
      "properties": {
        "analysis_success": {
          "type": "boolean"
        },
        "topic": {
          "type": "string"
        },
        "knowledge": {
          "type": "array",
          "items": {
            "type": "object",
            "properties": {
              "title": {
                "type": "string"
              },
              "description": {
                "type": "string"
              },
              "keywords": {
                "type": "array",
                "items": {
                  "type": "string"
                }
              },
              "start_time": {
                "type": "string",
                "description": "MM:SS 형식의 시작 시각"
              },
              "end_time": {
                "type": "string",
                "description": "MM:SS 형식의 종료 시각"
              }
            },
            "required": [
              "title",
              "description",
              "keywords",
              "start_time",
              "end_time"
            ]
          }
        }
      },
      "required": [
        "analysis_success",
        "topic",
        "knowledge"
      ]
    }
  }
}
```

## 3. 저장 구조 및 연결 계정

스프레드시트: `Personal_Knowledge_System`. 연결 계정: 개인 Google 계정(11***@gmail.com), Make 개인 학습 계정, Google AI Studio의 Gemini API(인증 키 비공개), 공개 YouTube RSS, Gmail 오류 알림용 개인 Google 계정. 비교 도구 n8n은 별도 `Personal_Knowledge_System_n8n`을 사용했다.

| 시트 | 필드와 매핑 |
|---|---|
| Videos | video_id=RSS ID, video_title=RSS 제목, channel_name=작성자, video_url=RSS URL, published_at=게시 시각, collected_at=now, topic=AI topic, analysis_status=analysis_success, knowledge_count=배열 길이 |
| Knowledge | knowledge_id=영상 ID + '_' + Iterator 순번, video_id, title, description, keywords=쉼표로 연결, start_time, end_time, category_id=공란, created_at=now, updated_at=now, review_status=pending |
| Logs | log_id=영상 ID + 시각, video_id, video_title, video_url, stage, status, message, created_at, resolution_status |

나는 AI가 생성한 결과를 바로 검증된 사실로 간주하지 않도록 review_status를 pending으로 설정했다. 영상의 시작/종료 시각과 URL을 남겨 나중에 원본 내용을 확인할 수 있도록 했다. API 키, 토큰, 이메일은 제출 자료에 노출하지 않았다. 실제 업무 기록 및 개인정보는 처리 대상에서 제외했다.

## 4. 실행 및 검증 결과

### 4.1 신규 영상 및 AI 결과 후속 전달

2026년 12월 19일 18:41:22 자동 예약 실행에서 새 영상 1건을 처리했다. 실제 실행 이력은 7초, 10 operations, 10 credits로 표시됐다. HTTP(1회) → JSON(1회) → Videos(1회) → Iterator(1회) → Knowledge(4회)가 이어졌고, 신규 영상/분석 성공 필터는 모두 1건이 통과했다. 생성형 AI의 결과가 후속 단계에 사용됐음을 확인했다.

![자동 실행 성공 및 지식 4건 기록 단계](evidence/make_run.png)

아래는 구현 초기(12월 9일) 시트에 저장한 개별 지식의 실제 결과이다. 이는 위 12월 19일 실행과 같은 건의 결과로 제시하는 것은 아니다.

![개별 지식 실제 저장 화면](evidence/old1.png)

### 4.2 분기별 검증

| 분기 | 시험 방법 및 확인 결과 |
|---|---|
| New Video | 신규 영상에서 ID 검색 0건, AI 호출 후 저장 성공. 12/19 예약 실행 결과로 확인. |
| Duplicate Video | 기존 ID와 같은 영상으로 실행, AI 호출 생략 및 duplicate_check / skipped 로그 확인. |
| Analysis Success | 실제 Gemini가 true를 반환, 영상·지식 저장. |
| Analysis Failure | false 모의 응답을 입력하여 analysis 경로로 로그를 남겼다. 실제 Gemini의 false 응답이 아니라 의도적인 분기 시험이다. |
| HTTP Error | Timeout을 1초로 변경하여 오류 유도, 로그와 미완료 실행 보관 확인. 정상 운영 시 120초 복원. |

![중복 및 분석 실패 모의 테스트, HTTP 오류 로그 (초기 성공 기록 포함)](evidence/old0.png)

![HTTP 1초 Timeout 및 미완료 실행 보관](evidence/old8.png)

![실제 Gemini 503 오류](evidence/old4.png)

### 4.3 무인 실행 증빙

나는 12월 10일 오전 00:41경 시나리오를 Active로 전환하고 매 6시간마다 실행되도록 했다. 12월 19일까지 활성화해 둔 결과, 예약 실행 이력과 실제 신규 영상 처리 성공을 확인할 수 있었다.

![수동 실행과 구분되는 Schedule 이력](evidence/history.png)

![12월 19일 06:41:23 새 항목이 없어 RSS 확인만 수행한 실행](evidence/empty.png)

실습 자료가 충분히 확보되어 12월 19일 23:29경 스스로 시나리오를 Inactive로 전환했다. 이는 자동화 실패가 아니라 테스트 종료에 따른 일시 중지이다. 향후 다시 Active로 설정하면 예약 수집을 재개할 수 있다. 12월 19일 18:41 실행은 Gmail 추가 전 버전의 성공 기록이다.

## 5. 작업 기록

| 날짜/기간 | 작업 | 내가 수행한 내용 및 결과 |
|---|---|---|
| 12/9 | 업무 정의 | 공개 유튜브 채널의 지식을 자동 수집하고 구조화하는 PKS를 주제로 정했다. |
| 12/9 | API 구성 | AI Studio에서 Gemini 요청을 시험하고 Make HTTP에서 영상 URL과 JSON 입력을 연결했다. |
| 12/9 | 프롬프트 설계 | 단순 요약이 아니라 설명·키워드·시작/종료 시각을 갖춘 독립적인 지식이 나오도록 지시했다. |
| 12/9 | RSS 연결 | 채널 RSS를 연결하고 이미지 URL이 아닌 실제 영상 URL을 AI에 넘겼다. |
| 12/9 | JSON 파싱 | 후보 응답의 text를 Parse JSON에서 구조화했다. |
| 12/9 | 시트 설계 | Videos, Knowledge, Logs 시트로 영상·개별 지식·예외 기록을 분리했다. |
| 12/9 | Iterator 구성 | knowledge 배열을 여러 번들로 분리해 각 지식이 한 행씩 저장되도록 설정했다. |
| 12/9 | 분석 조건 분기 | analysis_success의 true/false에 따른 저장 및 실패 로그 경로를 만들었다. |
| 12/9 | 중복 검사 | Search Rows로 영상 ID를 조회하고 Router에 신규/중복 필터를 추가했다. |
| 12/9 | 수정 1: Timeout | 40초 설정에서 시간 초과가 발생해 120초로 변경하고 정상 응답을 확인했다. |
| 12/9 | 수정 2: 오류 로그 | 오류 기록용 Sheets 모듈에서 404가 발생해 Spreadsheet ID를 수정하고 로그 저장을 확인했다. |
| 12/9 | 오류 처리 | HTTP Error Handler에 Logs 및 Retry를 추가하고 1초 Timeout으로 의도적인 실패를 시험했다. |
| 12/9 | 복구 시험 | 미완료 실행 복구를 시도했으나 Gemini 503으로 최종 영상 분석 복구는 완료하지 못했다. |
| 12/9 | 데이터 정합성 점검 | Videos와 Knowledge의 건수를 대조하고 Knowledge 기록이 없는 초기 카카오톡 영상 행을 수동 삭제했다. |
| 12/10 | 예약 운영 | RSS 시작 위치를 All RSS feed items로 설정하고 6시간 주기의 시나리오를 Active로 전환했다. |
| 12/10 | n8n 비교 구현 | 별도 Google Sheets를 만들고 Make와 같은 RSS·중복 검사·Gemini·저장 흐름을 구현했다. |
| 12/10 | n8n 수정 | 검색 결과 없음도 다음 단계로 전달하도록 Always Output Data를 설정하고 이전 AI 결과를 복원했다. |
| 12/10 | n8n 분기 시험 | 실제 성공, 기존 ID 중복, false 모의 분석 실패를 확인하고 Publish했다. |
| 12/15 | n8n 실행 확인 | 12/11의 HTTP 오류와 12/12·14 성공 이력을 확인했다. |
| 12/15 | 한계 탐색 | 별도 TEST_03_NoCode_Limitations에서 Sheets·Gemini 임베딩·함수·Make Code 모듈을 살펴봤다. |
| 12/19 | 프롬프트 비교 | TEST_02를 TEST_04_Prompt_Comparison으로 복제해 동일 영상과 Gemini HTTP 모듈로 상세형 및 간단형 프롬프트를 실행했다. |
| 12/19 | 오류 알림 | HTTP 오류 경로에서 Logs와 Retry 사이에 Gmail Send an email을 연결했다. |
| 12/19 | 권한 수정 | Gmail 단독 시험에서 403 권한 오류를 확인하고 필요한 발송 권한 연결을 다시 한 뒤 성공했다. |
| 12/19 | 실행 증빙 | 실제 받은 테스트 알림 메일, 자동 실행 이력과 사용량을 확보했다. |
| 12/19 | 웹 앱 배포 | Apps Script doGet을 작성하고 v1.0 배포, 화면 문구 수정 후 v1.1 결과를 확인했다. |
| 12/19 | 운영 중지 | 필요한 자동 수집 기록을 확보하여 23:29경 운영 시나리오를 Inactive로 전환했다. 이후에는 수동 모듈 시험을 진행했다. |

## 6. 실제 사용한 프롬프트

아래 세 건은 이번 자동화 과정에서 실제로 AI에 입력한 문구이다. 1·2는 Gemini 모듈에, 3은 ChatGPT에 입력했다.

### 프롬프트 1 — 상세 지식 추출 (카테고리: 자동화)
> 첨부된 유튜브 영상을 직접 분석하라. 목적은 영상에서 전달하는 지식을 개인 지식 관리 시스템에 저장하는 것이다. 영상의 핵심 주제와 개별 사실, 개념, 원리를 추출하라. 각 지식의 설명은 원본 영상을 시청하지 않아도 이해할 수 있는 독립적이고 완결된 문장으로 작성하라. 단순히 제목과 키워드만 나열하지 마라. 영상에서 전달하지 않은 외부 지식은 추가하지 마라. 확인할 수 없는 내용은 추측하지 마라. 영상 내용에 접근할 수 없다면 analysis_success를 false로 설정하고 knowledge는 빈 배열로 반환하라. 한국어로 출력하라.

### 프롬프트 2 — 비교 시험용 간단 지시 (카테고리: 자동화)
> 첨부된 유튜브 영상을 분석하여 핵심 주제와 주요 지식을 추출하라. 한국어로 출력하라.

### 프롬프트 3 — 의미 기반 연관 지식 연결 코드 요청 (카테고리: 자동화)
Make에서 구축한 유튜브 기반 개인 지식 관리 시스템에 의미 기반 관련 지식 자동 연결 기능을 추가하려고 한다.

Gemini에서 생성한 신규 지식의 임베딩 벡터와 기존 지식들의 임베딩 벡터를 비교하여 코사인 유사도를 계산하는 JavaScript 코드를 작성해 줘.

요구사항:

- 신규 지식 벡터와 기존 지식의 ID 및 벡터를 입력받는다.
- 각 기존 지식과의 코사인 유사도를 계산한다.
- 유사도가 0.8 이상인 지식만 선별한다.
- 유사도가 높은 순서대로 정렬한다.
- 관련 지식 ID와 유사도 점수를 반환한다.
- 벡터 길이가 다르거나 영벡터인 경우를 처리한다.
- 외부 라이브러리 없이 Make Code의 Run code 모듈에서 사용할 수 있도록 작성한다.
- 코드와 입력값 설정 방법을 함께 설명한다.

## 7. 보너스 1 — 프롬프트 비교

나는 실제 운영 흐름 TEST_02를 복제한 TEST_04_Prompt_Comparison에서 동일 영상(온라인 위조상품 확인·대응 관련), 동일 모델 및 JSON 스키마를 유지하고 HTTP 모듈만 단독 실행했다. 운영 프롬프트(상세형)를 먼저 실행한 뒤 간단형으로 수정했다. 비교 편의상 간단형을 V1, 상세형을 V2로 표기했다. JSON 스키마는 변경하지 않았다.

| 비교 | V1 간단형 | V2 상세형 |
|---|---|---|
| 실제 실행 시각 | 12/19 23:24경 | 12/19 22:35경 |
| HTTP | 200 | 200 |
| analysis_success | true | true |
| 지식 개수 | 3 | 2 |
| 내용 | 위조상품 문제, 신청 방법, 확인 결과 및 대응 | 허술한 보상 정책·가격 관련 구체적 설명, 확인 신청 방법 |
| 시각 | 00:00~00:27, 00:27~00:45, 00:45~01:22 | 00:00~00:27, 00:27~01:10 |
| 입력 토큰 | 7,486 | 7,605 |
| 출력 토큰 | 474 | 381 |
| 총 토큰 | 7,960 | 7,986 |
| Make 사용량 | 1 credit | 1 credit |

![상세형 V2 실제 응답](evidence/v2.png)
![상세형 V2 토큰 및 HTTP 성공](evidence/v2tokens.png)
![간단형 V1 변경된 프롬프트](evidence/v1prompt.png)
![간단형 V1 실제 응답](evidence/v1.png)
![간단형 V1 토큰 및 HTTP 성공](evidence/v1tokens.png)

상세형에서 설명을 독립적이고 완결되게 작성하고 추측하지 말라는 지시를 추가했지만 오히려 분리된 지식 수는 줄었다. 간단형은 환불·대응 내용을 별도 지식으로 분리했으며, 상세형은 가격·보상 정책 설명이 구체적이었다. 나는 지식 개수만으로 품질을 평가하기 어렵고, 상세한 제약이 항상 누락을 막아주지도 않는다고 판단했다. 영상 원문과 일일이 대조하지 않았고 각 판을 한 번씩만 실행했으므로 어느 쪽이 사실 정확도가 더 높다고 단정하지 않는다. 또한 상세형에서 cachedContentTokenCount가 나타나므로 비용 비교는 토큰 수만으로 단정하지 않았다. 운영 시나리오의 상세형 프롬프트는 변경하지 않았다.

## 8. 보너스 2 — 오류 처리, 중복 방지, 무료 한도

### 오류 처리 및 알림

HTTP 오류 처리 경로에 Google Sheets Logs → Gmail Send an email → Retry를 연결했다. Retry는 자동 재시도 Yes, 최대 2회, 5분 간격으로 설정하고 Store incomplete executions를 활성화했다.

Gmail 모듈 단독 시험에서 처음에는 403 insufficient authentication scopes 오류가 발생했다. 권한을 재연결한 뒤 동일 테스트 메시지를 보냈고, 성공 화면과 받은 메일을 확인했다.

![Gmail 권한 오류](evidence/gmail403.png)
![Gmail 재연결 후 모듈 단독 실행 성공](evidence/gmailsuccess.png)
![내가 실제로 받은 테스트 알림 메일](evidence/gmailreceived.png)

이 시험은 알림 모듈의 발송 기능을 검증한 것이다. 최종 Gmail 추가 이후 HTTP 오류 → 로그 → Gmail → Retry 전체 경로를 실제 오류로 한 번에 재시험하지 않았으며, 503 오류의 재시도 성공도 확인하지 못했다.

### 중복 방지

기존 영상 ID로 재시험하여 Duplicate Video 경로가 동작하고 Gemini 호출 없이 skipped 로그가 남는 것을 확인했다. Videos 및 Knowledge에 동일 영상이 다시 저장되는 것을 방지했다. 중복 발생 시 Logs는 의도적으로 새 로그 행을 남긴다. 동시성에 따른 중복 또는 부분 저장 후 재처리까지 보장하지는 않는다.

### 무료 실행량

30일 기준 6시간마다 확인하면 4회/일 × 30일 = 120회의 RSS 확인 일정이다. 대기 중 확인만 한 12/19 06:41 실행은 1 operation, 0 credits로 표시됐다. 12/19 18:41에는 신규 영상 1개와 지식 4개가 저장되어 10 credits를 소비했다.

| 기준 | 계산 |
|---|---|
| 월 무료 크레딧 | 1,000 credits (실습 당시 Make Free 기준) |
| 신규 1건·지식 4개 처리 비용 | 실제 10 credits |
| 이와 같은 영상의 처리 가능량 | 1,000 ÷ 10 = 최대 100건/월(단순 추산) |
| 1일 1건 신규 영상 가정 | 30건 × 10 = 300 credits |

빈 RSS 확인이 관찰대로 0 credits이고, 다른 시나리오·오류·중복·재시도 사용량이 없다는 가정이다. 실제 한도는 Make 계정 내 다른 시나리오 사용량, 영상마다 다른 지식 수, Gemini API 별도 한도 등에 따라 달라진다.

## 9. 보너스 3 — Google Apps Script 웹 앱

프로젝트 이름: PKS_Web_App. 나는 실제 웹 앱 배포 절차를 익히기 위해 개인 지식 관리 시스템 이름을 반환하는 최소 스크립트를 구현했다. 기존 Google Sheets 데이터를 조회하는 기능까지 개발한 것은 아니다.

최초 코드:
```javascript
function doGet() {
  return ContentService.createTextOutput(
    "Personal Knowledge System - Web App v1.0"
  );
}
```

- 실행 사용자: 나(개인 Google 계정)
- 액세스 권한: 나만 (공개 배포하지 않음)
- 배포 주소: 최초 배포 화면에서 URL 및 전체 배포 ID 생성 확인. 화면에 표시된 배포 ID를 기준으로 적은 주소는 `https://script.google.com/macros/s/AKfycbxxkwZX9fi7f4xNiOzREOTQJrTUX7UNbb5xf54ioSNlkaeZLQ9g7Oxes7SiRNZRBocd/exec`이다. 원본 URL은 화면에서 줄여 표시되므로 제출 전 배포 관리에서 복사한 주소와 대조할 필요가 있다. 웹 앱의 v1.0과 v1.1 출력 화면은 실제로 열어 확인했다.
- 최초 배포: 2026년 12월 19일 23:43, v1.0
- 수정 후 재배포: 2026년 12월 19일 23:45, v1.1 (문구 및 성공 메시지 추가)
- 배포판 2개 확인, 수정 후 재배포 1회, 이전 판으로 되돌리기 0회(실습 기록 기준)

![접근 권한 나만 설정](evidence/appaccess.png)
![첫 배포 완료 및 URL 생성](evidence/appdeploy.png)
![v1.0 실행 화면](evidence/appv1.png)
![v1.1 실행 화면](evidence/appv11.png)

## 10. 결론 및 남은 검증

나는 수동으로 하던 공개 영상의 정보 수집·정리·저장을 자동화하고, 영상 ID 분기 및 AI 분석 결과 분기를 활용했다. 자동 실행 이력과 시트 저장 결과로 핵심 워크플로우가 작동함을 확인했다. 다만 개별 지식의 사실 검증, 원자적 저장, 의미 기반 연관 지식 연결, 오래된 영상 전체 수집은 완료하지 않았다. 한계의 세부 내용과 코드 적용 시도는 [한계 기록서](limitations.md)에 기록했다.
