# 비교 분석 보고서 — 유튜브 기반 개인 지식 관리 시스템

- 과제: 코딩 없이 내 일을 대신해 주는 AI Agent 만들기 (필수, 40시간)
- 비교 대상: Make Free / n8n Cloud 무료 체험판
- 실습 기간: 2026년 12월 9~19일
- 최종 선정: Make

## 1. 비교 목적 및 공통 설계

나는 평소 유튜브에서 접한 정보를 개인 지식으로 정리하고 싶었지만, 영상을 매번 시청하고 내용을 하나씩 기록하는 과정은 번거롭다고 느꼈다. 이를 해결하기 위해 '1분미만' 채널의 신규 영상을 자동으로 수집하고, Gemini로 영상에 담긴 개별 지식을 추출하여 Google Sheets에 저장하는 흐름을 두 도구에서 각각 구현했다. 실제 개인·업무 자료 대신 공개 영상으로 실습했다.

두 도구의 핵심 조건은 동일하게 유지했다. 같은 채널의 RSS 신규 항목을 시작 이벤트로 하고, 영상 ID 중복 확인, Gemini 영상 분석, JSON 구조화, 분석 성공 여부에 따른 분기, 개별 지식 저장을 적용했다. 테스트 데이터가 섞이지 않게 별도 시트를 사용했다.

| 항목 | 공통 기준 |
|---|---|
| 트리거 | YouTube RSS 신규 영상, 6시간 간격으로 확인 |
| AI 액션 | Gemini API로 영상 직접 분석 (gemini-3.5-flash-lite), 동일 JSON 스키마 및 상세 프롬프트 |
| 분기 1 | Videos에서 영상 ID가 발견되면 중복 로그 작성, AI 호출 생략 |
| 분기 2 | analysis_success가 true면 저장, false면 실패 로그 작성 |
| 최종 결과 | Videos 영상 정보 1행, Knowledge 개별 지식별 1행, Logs 예외 기록 |
| 외부 서비스 | YouTube RSS, Google AI Studio/Gemini API, Google Sheets |

## 2. Make 구현

시나리오: `TEST_02_YouTube_RSS`. 초기 Gemini API 연동은 `TEST_01_Gemini_YouTube_API`에서 먼저 테스트했다.

1. RSS Watch RSS feed items로 영상 URL·ID·제목을 가져왔다.
2. Google Sheets Search Rows에서 영상 ID를 검색하고 Router의 두 경로를 설정했다.
3. 신규 영상에만 HTTP POST를 실행하여 Gemini의 응답을 JSON Parse에 넘겼다.
4. Router로 분석 성공/실패를 분리했다.
5. 성공 시 Videos에 1행을 추가하고 Iterator로 knowledge 배열을 분리해 Knowledge에 여러 행을 추가했다. 중복·실패 시 Logs로 보냈다.
6. 별도 오류 경로에는 오류 로그와 Retry를 추가했으며, 이후 Gmail 발송 모듈도 넣었다.

**구성 화면 (Gmail 추가 전 핵심 워크플로우)**

![Make 구성](evidence/make_graph.png)

**실행 결과 — 2026-12-19 18:41:22 예약 실행, 7초, 10 credits / 10 operations**

![Make 실제 자동 실행](evidence/make_run.png)

새 영상 경로 1건 → HTTP → JSON → 분석 성공 경로 1건 → Videos → Iterator → Knowledge 4행 추가가 실행된 것을 확인했다. 아래는 12월 9일 구현 초기의 실제 기록이다(12월 19일 결과와 동일 실행의 시트 화면은 아니다).

![Make Videos 초기 저장](evidence/old2.png)
![Make Knowledge 초기 저장](evidence/old1.png)
![Make Logs 초기 기록](evidence/old0.png)

## 3. n8n 구현

워크플로우: `TEST_02_YouTube_RSS_n8n`.

1. RSS Feed Trigger를 설정하고 Google Sheets Get row(s) in sheet에서 video_id를 검색했다.
2. 검색 결과가 없을 때도 다음 단계에서 분기할 수 있도록 Always Output Data를 설정했다.
3. If에서 video_id가 비어 있는지 검사하고 신규 영상이면 HTTP Request, 중복이면 Log Duplicate로 보냈다.
4. HTTP Response의 candidates/content/parts/text를 Edit Fields에서 JSON.parse로 파싱했다.
5. Analysis Success If에서 true/false를 구분했다.
6. 성공 경로는 Save Videos → Restore Knowledge → Split Out → Save Knowledge로 구성했다. 실패 경로는 Log Analysis Failure를 연결했다.

**구성 화면 (일부 노드 이름을 정리하기 전)**

![n8n 구성](evidence/n8n_graph.png)

**실행 결과 — 지식 2개 분리 및 시트 저장**

![n8n Split Out 결과](evidence/n8n_split.png)
![n8n Videos 저장](evidence/n8n_videos.png)
![n8n Knowledge 저장](evidence/n8n_knowledge.png)

![n8n 중복 로그](evidence/n8n_dup.png)
![n8n 실패 모의 테스트 로그](evidence/n8n_fail.png)

실제 분석에서는 겨울철 운전 관련 내비게이션과 타이어 가격 확인에 관한 2개의 지식이 분리되어 저장됐다. 중복 로그와 실패 분기 로그도 확인했다. 실패 분기는 의도적으로 false 값을 넣어 확인한 모의 테스트이며 Gemini가 실제 false를 반환한 사례로 해석하지 않는다.

![n8n 배포 후 실행 이력 및 HTTP 오류](evidence/n8n_error.png)

12월 11일 HTTP 노드에서 서비스 일시 불가 오류가 발생했다. 이후 12월 12일과 14일 성공 이력도 있지만 해당 실행의 저장 행까지 별도로 대조하지는 않았다.

## 4. 비교 항목

| 비교 항목 | Make | n8n Cloud |
|---|---|---|
| 화면 구성 | 원형 모듈을 연결하는 방식. Router에서 여러 경로를 한눈에 구분할 수 있었다. | 사각 노드를 좌우로 연결. If의 true/false 출력과 개별 노드 실행을 명확히 볼 수 있었다. |
| 조건 분기 | Router + 연결선 Filter에서 검색 번들 수와 Boolean을 비교했다. | If 노드에서 필드를 검사했다. 검색 결과 0건이 다음 노드까지 전달되게 Always Output Data를 설정했다. |
| 데이터 매핑 | 앞 모듈의 변수 토큰을 클릭하여 시트 열에 연결했다. | 표현식으로 이전 노드의 데이터를 참조했고, JSON 구조와 참조 경로를 이해해야 했다. |
| AI 연동 | HTTP 모듈, Gemini API 키 헤더 인증, Parse JSON 사용. | HTTP Request 및 Header Auth, Edit Fields에서 JSON.parse 사용. 동일 AI 응답 구조 처리 가능. |
| 배열 처리 | Iterator로 knowledge 배열을 개별 번들로 분리했다. | Split Out으로 분리했다. Videos 저장 후 앞 노드의 AI 결과를 Restore Knowledge로 복원했다. |
| 실행 기록 | 모듈별 입력/출력, 분기 통과 건수 및 credits 확인이 가능했다. | Executions에서 노드별 성공/실패 지점과 데이터 확인이 가능했다. |
| 무료 이용 및 과금 단위 | 실습 당시 Free 월 1,000 credits 기준. 실행 모듈·번들마다 사용량이 달라졌다. 실제 4개 지식 저장에 10 credits 소비. | 실습 개시 화면에서 14일, 1,000 trial executions 제공. 워크플로우 실행 단위로 관리되지만 체험 기간 종료 후 Cloud 장기 사용 조건은 별도 확인 필요. |
| 오류 대응 | Error Handler에 로그, Gmail, Retry를 연결할 수 있었다. | HTTP 오류 위치를 명확히 확인했다. 자동 재시도 설정 가능성은 확인했으나 이번 n8n 구현에서는 재시도 자동 복구를 검증하지 않았다. |
| 운영 편의 | 브라우저에서 Free 시나리오를 활성화하고 여러 날 자동 실행을 확인했다. | Cloud에서 설치 없이 Publish 가능. 무료 체험 기간과 복잡한 표현식이 장기 사용 시 고려 사항이다. |
| 확장성 | 기본 서비스 연동과 분기에 편리하지만 JavaScript 실행용 Make Code가 실습 당시 유료 기능이었다. | 표현식 및 노드 기반 확장에 유리해 복잡한 데이터 가공을 시도하기 적합하다고 판단했다. |

![n8n 무료 체험 초기 화면](evidence/n8n_trial.png)

## 5. 장단점 및 최종 도구 선정

Make는 화면에서 데이터 흐름과 필터를 확인하기 쉽고, AI 결과를 Iterator로 분리한 뒤 Google Sheets에 연결하는 작업이 직관적이었다. 반면 모듈별 데이터 매핑이 많아지면 수정할 부분이 늘어나고, 지식 개수가 많을수록 크레딧이 많이 소비된다. 기본적인 개인 자동 수집이나 여러 SaaS를 연결하는 업무에 적합하다고 판단했다.

n8n은 각 노드의 입출력과 표현식으로 데이터 구조를 직접 다루기 편리했다. 반면 구현 과정에서 JSON 파싱, 이전 노드 참조, 데이터 복원 등을 이해해야 했고, 체험판 이후의 비용과 운영 방식을 고려해야 했다. 복잡한 데이터 변환이나 개발자 중심의 자동화에 더 적합하다고 생각한다.

**나는 이번 시스템의 운영 도구로 Make를 선택했다.** 이유는 (1) 무료 구간에서 브라우저만으로 장기 예약 운영을 할 수 있었고, (2) Router, Iterator 및 시트 매핑을 통해 핵심 흐름을 구성하는 방식이 내 목적에 충분했으며, (3) 실행 이력에서 실제 무인 실행 및 크레딧 소비량을 확인할 수 있었기 때문이다. 두 도구 모두 핵심 흐름 자체는 구현할 수 있었으나 이번 과제에서는 복잡한 개발보다 반복 수집과 저장의 안정적인 운영을 우선했다.

## 6. 연결 계정·비용·보안

| 서비스 | Make | n8n |
|---|---|---|
| 자동화 계정 | 개인 학습 계정 (이메일 비공개) | 개인 학습 계정 (이메일 비공개) |
| Google Sheets | 개인 Google 계정 `11***@gmail.com`, Personal_Knowledge_System | 개인 Google 계정 `11***@gmail.com`, Personal_Knowledge_System_n8n |
| Gemini API | Google AI Studio API 키 (값 비공개), Header 인증 | 동일 Google AI Studio 계정의 키를 Header Auth credential로 연결 (값 비공개) |
| YouTube | 공개 RSS; 별도 YouTube 인증 불필요 | 동일 |
| Gmail | 최종 보너스 단계에서 발송 권한 연결 | 미연결 |

실습에서 유료 결제를 사용하지 않았다. Code 모듈은 유료 제한으로 실제 실행하지 못했다. 권한은 필요한 범위를 중심으로 연결했고 Gmail 발송 권한 부족 시 재연결했다. 제출용 캡처에서 계정 이메일, 인증 정보가 포함될 수 있는 주소창 등을 가렸다.

참고: [Make 요금제](https://www.make.com/pricing), [Make 크레딧 사용 방식](https://help.make.com/how-features-use-credits), [n8n 요금제](https://n8n.io/pricing/). 요금제 수치는 실습 당시 기준으로 기록하며 이후 변경될 수 있다.
