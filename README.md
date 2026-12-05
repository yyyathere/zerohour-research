# ZERO HOUR — 제로아워

유럽 주요 축구 리그의 **경기 전 공개 데이터를 구조화하는 리서치 채널** 소개 페이지입니다.

킥오프 전에 확인해야 할 것 — 공식 결장·징계, 예상 선발과 확인 시각, 전술 매치업, 최근 득실과 xG 흐름 — 을 한 화면에 정리합니다. 결과를 맞히는 채널이 아니라, 확인할 것을 확인하게 하는 채널입니다.

- 공개 주소: https://yyyathere.github.io/zerohour-research/
- 구성: 채널 소개 · 연재 체계(관측/분석실/상황실) · 발행 시간표 · 샘플 리포트 3편 · 데이터 원칙
- 정적 단일 페이지(`index.html`), 외부 요청 없음, GitHub Pages로 배포

## 원칙

1. 출처는 구단 공식 → 리그·대회 공식 기록 → 현지 보도 순으로 대조하고, 다르면 공식이 우선합니다.
2. 모든 수치에 확인 시각을 붙이고, 확인되지 않은 값은 `미확인`으로 남깁니다.
3. xG는 집계처 편차가 있어 기준값과 범위를 함께 적습니다.
4. 틀린 판정은 다음 글에서 먼저 씁니다. 성적표는 무료로 공개합니다.
5. 결과 예상, 특정 선택의 권유, 경기 중 실시간 중계는 다루지 않습니다.

## 다음 단계

지금은 수작업으로 모으는 경기 전 공개 데이터를, Grok API로 수집·표준화·대조까지 자동화하는 파이프라인으로 확장하고 있습니다.

We are expanding from manually collected pre-match public data into a pipeline that automates collection, standardization, and cross-checking with the Grok API.

## 로컬 확인

```bash
python3 -m http.server 8000   # http://localhost:8000
```
