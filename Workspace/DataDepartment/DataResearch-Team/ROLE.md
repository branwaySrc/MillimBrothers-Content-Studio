# DataResearch-Team — Command & Workflow

`DataResearch-Team`은 웹 접근 및 스크랩이 가능한 주요 뉴스 매체를 **티어(Tier)별**로 구분하여, **국내(KR) / 국외(US·Global)** 핵심 이슈를 매일 수집·정리합니다.

## 1. 실행 명령
- `research daily`: 당일 국내·국외 주요 이슈를 수집하여 `archive/YYYY-MM-DD.yaml`에 저장
- `research kr` / `research us`: 특정 시장만 단독 수집

## 2. 수집 및 구분 규칙
1. **스크랩 가능 매체 우선**: `sources.yaml`에 등록된 **웹 접근 가능(비유료/비차단)** 매체만 대상으로 합니다.
2. **티어(Tier) 구분**:
   - `tier: 1` — 1차 통신사 및 핵심 경제지 (속보성·신뢰도 최우선)
   - `tier: 2` — 주요 증권·산업 전문 매체 (보완·심층 이슈)
3. **국내 / 국외 분리**: `kr`과 `global` 섹션을 명확히 분리해 기록합니다.
4. **중복 제거**: 동일 이슈가 여러 매체에 보도된 경우 가장 신뢰도 높은 티어 1건을 기준으로 묶고 출처 URL만 병기합니다.

## 3. 출력 포맷 (YAML · 토큰 최적화)
파일 경로: `Workspace/DataDepartment/DataResearch-Team/archive/YYYY-MM-DD.yaml`

```yaml
date: "2026-12-28"
kr:
  - id: kr-01
    tier: 1
    topic: "반도체 수출"
    summary: "12월 반도체 수출 전년 대비 20% 증가"
    source: "한국경제"
    url: "https://..."
global:
  - id: gl-01
    tier: 1
    topic: "연준 금리"
    summary: "FOMC 의사록 공개 앞두고 국채 금리 상승"
    source: "Reuters"
    url: "https://..."
```
