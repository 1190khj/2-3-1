# Personal Knowledge System (PKS) — 노코드 AI Agent

## 프로젝트 소개

유튜브 채널 '1분미만'의 신규 영상을 자동 수집하고 Gemini로 개별 지식을 추출하여 Google Sheets에 구조화하는 개인 지식 관리 시스템이다. 동일한 핵심 흐름을 Make와 n8n에서 구현해 비교했으며, 최종 운영 도구로 Make를 선정했다.

## 제출 문서

| 산출물 | 링크 | 내용 |
|---|---|---|
| 비교분석보고서 | [comparison-report.md](comparison-report.md) | Make·n8n 구성과 실행 결과, 10개 비교 항목, 도구 선정 근거 |
| 설계문서 | [system-design.md](system-design.md) | 워크플로우, 실행 및 분기 검증, 작업 기록, 실제 프롬프트, 보너스 과제 |
| 한계기록서 | [limitations.md](limitations.md) | 미구현 기능 세 가지, AI 코드 요청 및 적용 시도 |

## 핵심 자동화 흐름

RSS 신규 영상 확인 → 영상 ID 중복 검사 → Gemini 영상 분석 → JSON 파싱 → 분석 성공 여부 분기 → Videos 및 Knowledge 시트 저장. 중복·분석 실패·HTTP 오류는 Logs에 기록한다.

- 자동 실행: 6시간마다 확인하도록 구성했으며 2026년 12월 19일 예약 실행에서 신규 영상 1건 및 지식 4개 저장을 확인했다.
- 증빙: [evidence](evidence/) 폴더에 실제 구성·실행·오류·배포 화면 33개를 저장했으며 각 문서에서 해당 증빙을 참조한다.
- 한계: 원자적 저장·자동 복구, 의미 기반 지식 자동 연결, 전체 과거 영상 수집은 미구현 상태이다. Make Code는 유료 제한으로 코드 입력 화면에 접근하지 못했다.
- 보너스: 프롬프트 비교, Gmail 단독 오류 알림 발송, Apps Script 웹 앱 배포를 수행했다. 최종 오류 처리 경로 전체 및 자동 재시도 성공은 별도 검증하지 못했다.
- 계정 이메일과 인증 정보는 마스킹했다. 테스트에는 공개 영상만 사용했다.

## 저장소 구성

```text
README.md
comparison-report.md
system-design.md
limitations.md
evidence/
```
