# 한계 기록서 — Personal Knowledge System (PKS)

나는 필수 기능을 구현한 뒤 개인 지식 관리 시스템을 실제로 사용한다면 추가로 필요한 기능을 검토했다. 이미 해결한 RSS URL 매핑, Timeout, 시트 ID 오류, 중복 검사, Gmail 권한 오류는 한계 목록에서 제외했다. 다음 세 가지는 현재 구성에서 해결되지 않은 기능이다.

## 1. 영상 정보와 개별 지식의 원자적 저장 및 자동 복구

### 구현하려던 기능

Videos에 영상 정보를 저장하고 Knowledge에 해당 지식을 모두 저장하는 작업을 하나의 단위로 처리하고 싶었다. 중간에 하나라도 실패한다면 앞서 저장된 행까지 자동으로 되돌리고, 어느 쪽에도 불완전한 데이터가 남지 않게 하고 싶었다.

### 내가 막힌 이유

나는 저장된 지식을 나중에 신뢰하고 활용하고 싶다. 영상 정보만 저장되고 지식은 일부 또는 전부 빠져 있다면 지식 관리 시스템의 신뢰도가 떨어진다. 구현 초기의 카카오톡 관련 영상은 Videos에 예상 지식 4개로 저장됐지만 Knowledge에는 0개가 있었다. 당시에는 지식별 저장 모듈이 완성되기 전이었으므로 이 사례 자체를 트랜잭션 실패 재현으로 볼 수는 없지만, 두 시트 간 불일치 가능성을 확인할 수 있었다.

Make의 Google Sheets 모듈에서 Add a Row, Update a Row, Bulk Add Rows 등의 개별 작업은 확인했다. 현재 Videos → Iterator → Knowledge 구조에서는 각 저장 단계가 별개로 실행된다. 실패할 경우 여러 저장을 자동으로 동일한 트랜잭션으로 되돌리는 동작을 기본 블록에서 구현하지 못했다. 먼저 기록된 영상 ID가 이후 중복 검사에 걸릴 수도 있어 단순 재실행만으로는 완전한 복구를 보장할 수 없다.

![초기 Videos: 예상 지식 수 4/2/3/4](evidence/old2.png)
![초기 Knowledge: 총 9개 지식](evidence/old1.png)
![Google Sheets 모듈 확인](evidence/acid.png)

불완전한 카카오톡 영상 행은 수동으로 삭제했다. 이는 당시 데이터 정리일 뿐 자동 원자적 저장 기능을 구현한 것이 아니다. 향후 트랜잭션을 지원하는 DB 또는 상태를 따로 관리하고 실패 시 보상 작업을 하는 구조를 검토할 필요가 있다. 이번에는 구축하지 않았다.

## 2. 표현이 다른 관련 지식의 의미 기반 자동 연결

### 구현하려던 기능

신규 지식이 저장될 때 기존 지식과 의미의 유사성을 비교하고 일정 기준을 충족하는 관련 지식을 자동으로 연결하고 싶었다.

### 내가 막힌 이유

단순 키워드 검색은 내가 직접 할 수 있다. 검색어가 정확히 일치하지 않더라도 의미상 관련된 여러 지식이 자동으로 연결되는 것이 개인 지식 관리 시스템에서 더 가치 있다고 생각했다.

Gemini 임베딩 기능은 확인했지만, 임베딩 벡터 두 개를 비교하는 코사인 유사도 계산 자체가 필요했다. 나는 Make의 수학 함수 목록을 살펴봤으나 코사인 유사도를 직접 계산해 관련 지식 ID까지 반환하는 전용 기능은 발견하지 못했다. 기본 함수 조합으로 가능한지까지 완전하게 검증하지는 않았으며, 이번에 사용한 블록만으로는 벡터 반복 계산·예외 처리·정렬을 구성하지 못했다. Make Code Run code 모듈을 사용하려 했지만 유료 플랜에서만 잠금 해제가 가능하다는 안내가 나왔다.

![Gemini 임베딩 기능 탐색](evidence/embedding.png)
![Make 수학 함수 확인](evidence/functions.png)
![Make Code 유료 제한](evidence/paywall.png)

결국 의미 기반 자동 연결 기능은 현재 시스템에 추가하지 못했다. 아래 4절에서 코드를 요청한 과정과 적용할 수 없었던 이유를 기록했다.

## 3. 채널 전체의 과거 영상 자동 수집

### 구현하려던 기능

신규 영상뿐만 아니라 채널에 과거부터 축적된 모든 영상을 순차적으로 가져와 기존 지식으로 저장하고 싶었다.

### 내가 막힌 이유

현재 RSS 트리거의 All RSS feed items 설정은 피드가 제공하는 항목을 대상으로 할 뿐 채널 전체의 영상 목록을 의미하지 않는다. 또한 RSS의 과거 영상 범위를 페이지 단위로 계속 가져오는 기능을 현재 RSS 모듈에서 구현하지 못했다. 따라서 신규 수집 흐름이 정상 동작하더라도 기존 영상 전체가 정리됐다고 볼 수 없다.

YouTube Data API를 통해 채널 업로드 재생목록 및 페이지 토큰을 활용하는 방법은 별도로 검토할 수 있지만, 인증 및 페이지 반복 처리, 중복·사용량 관리가 필요하다. 이번에는 해당 방식으로 전환하거나 우회 구현하지 않았다. 채널 전체 영상 수를 대조하거나 RSS에서 정확히 몇 개까지 제공되는지 별도 실험으로 확인하지 않았으므로 이는 현재 RSS 기반 구현 범위의 한계로 기록한다.

참고: [YouTube Data API 샘플 요청](https://developers.google.com/youtube/data/sample_requests).

## 4. 코드 시도 기록 — 한계 2 대상

### 4.1 AI에게 요청한 내용 (실제 사용 프롬프트)

카테고리: 자동화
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

### 4.2 받은 코드

AI가 제안한 JavaScript는 신규 벡터 및 기존 지식 배열을 입력으로 받아 각 코사인 유사도를 계산한다. 유효하지 않은 벡터, 차원 불일치, 영벡터를 제외하고 유사도 0.8 이상인 결과만 내림차순으로 반환하는 방식이다.

```javascript
const { newVector, existingKnowledge } = input;
const threshold = 0.8;
// 벡터 유효성 검사
function isValidVector(vector) {
  return Array.isArray(vector) &&
    vector.length > 0 &&
    vector.every(value =>
      typeof value === "number" &&
      Number.isFinite(value)
    );
}
// 코사인 유사도 계산
function cosineSimilarity(a, b) {
  if (!isValidVector(a) || !isValidVector(b)) {
    return null;
  }
  if (a.length !== b.length) {
    return null;
  }
  let dotProduct = 0;
  let normA = 0;
  let normB = 0;
  for (let i = 0; i < a.length; i++) {
    dotProduct += a[i] * b[i];
    normA += a[i] ** 2;
    normB += b[i] ** 2;
  }
  if (normA === 0 || normB === 0) {
    return null;
  }
  const score =
    dotProduct / (Math.sqrt(normA) * Math.sqrt(normB));
  return Math.max(-1, Math.min(1, score));
}
// 관련 지식 검색
const relatedKnowledge = [];
const skippedKnowledge = [];
if (!isValidVector(newVector)) {
  throw new Error("신규 지식 벡터가 유효하지 않습니다.");
}
if (!Array.isArray(existingKnowledge)) {
  throw new Error("기존 지식 목록은 배열이어야 합니다.");
}
for (const knowledge of existingKnowledge) {
  const similarity = cosineSimilarity(
    newVector,
    knowledge.vector
  );
  if (similarity === null) {
    skippedKnowledge.push({
      knowledge_id: knowledge.knowledge_id,
      reason: "잘못된 벡터, 차원 불일치 또는 영벡터"
    });
    continue;
  }
  if (similarity >= threshold) {
    relatedKnowledge.push({
      knowledge_id: knowledge.knowledge_id,
      similarity: similarity
    });
  }
}
// 유사도 내림차순 정렬
relatedKnowledge.sort(
  (a, b) => b.similarity - a.similarity
);
// 계산 결과 반환
return {
  threshold: threshold,
  compared_count: existingKnowledge.length,
  matched_count: relatedKnowledge.length,
  related_knowledge: relatedKnowledge,
  skipped_knowledge: skippedKnowledge
};
```

### 4.3 코드를 넣으려던 위치와 입력 설정

나는 기존 운영 시나리오를 훼손하지 않도록 별도 `TEST_03_NoCode_Limitations`에서 Make Code의 Run code 모듈을 확인했다. 실제 적용한다면 Iterator 다음에 신규 지식 임베딩 생성, 기존 지식 벡터 조회 및 배열 취합을 거쳐 코드를 실행하고, 반환값을 Knowledge 저장 단계로 넘기는 흐름을 설계할 수 있다고 보았다.

```text
Iterator → Gemini 임베딩 → 기존 지식 조회 → Array Aggregator
→ Make Code: Run code → 관련 지식 ID/점수 저장
```

예시 입력(실제 Gemini 벡터가 아닌 가상의 테스트 값):

```json
{
  "newVector": [1, 0, 0],
  "existingKnowledge": [
    {"knowledge_id": "K001", "vector": [1, 0, 0]},
    {"knowledge_id": "K002", "vector": [0.8, 0.6, 0]},
    {"knowledge_id": "K003", "vector": [0, 1, 0]},
    {"knowledge_id": "K004", "vector": [0, 0, 0]},
    {"knowledge_id": "K005", "vector": [1, 0]}
  ]
}
```

예상: K001(1.0), K002(0.8) 연결, K003은 기준 미달, K004·K005 제외. 이는 실제 Make 실행 결과가 아니다.

### 4.4 붙여 본 결과

Make Code를 검색하고 Run code를 선택하려고 했지만 “Unlock Make Code on paid plans” 안내가 나타나 코드 입력 화면에 접근하지 못했다. 따라서 실제 코드를 붙여 넣거나 실행한 것은 아니며, 결과도 출력되지 않았다. 무료 학습 환경을 유지하기 위해 결제하지 않고 이 단계에서 중단했다. 화면에 코드 입력란을 확보할 수 없었던 사실을 그대로 남긴다.

![코드 삽입 시도 중 실제 유료 플랜 제한 화면](evidence/paywall.png)

코드의 수학적 설계와 실제 Make 환경에서의 동작 여부는 별개이므로 정상 작동을 주장하지 않는다. 이번 과제는 코드 응용의 성공 자체보다 필요한 코드를 AI에게 요청하고 적용을 시도하는 과정을 익히는 것이 목적이었다.

## 5. 내가 내린 판단

기본 노코드 모듈만으로 신규 공개 영상 수집, AI 분석, 반복 저장까지는 구성할 수 있었다. 그러나 여러 시트의 데이터 정합성, 의미 유사도 계산, 과거 전체 영상 수집 같은 기능은 별도의 데이터 처리 설계나 코드/API 접근이 필요하다는 점을 확인했다. 이후 시스템을 확장할 때는 기능이 실행되었다는 사실뿐 아니라 저장 데이터가 신뢰할 수 있는지 확인하는 방식을 함께 설계하고 싶다. 아직 확인하지 못한 기능을 완료로 표시하지 않았다.
