# Aerial–Satellite Vision Research

> 박사 지원용 연구계획서 탐색 — 항공·위성 영상의 cross-view alignment, temporal change, reliable localization

이 저장소는 **커리큘럼이나 학습 로드맵이 아니라**, 지원자의 선행 이력과 최신 연구 지형을 바탕으로 “어떤 박사 연구주제가 가장 설득력 있는가”를 검증·정리하는 연구계획서 공간입니다.

## Current recommendation

**Change-Aware Cross-View Alignment for Reliable UAV-to-Map Localization**  
**시점 차이를 인지하는 항공–위성 크로스뷰 정합과 신뢰도 기반 위치추정**

핵심은 단순히 드론 영상에서 위성 지도를 검색하는 것이 아닙니다. 정합 실패가 발생했을 때 그것이 잘못된 위치 때문인지, 지도·영상의 시간 차이로 인한 실제 변화 때문인지, 혹은 시점 차이 때문인지를 구분하고, 불확실할 때는 신뢰도와 변화 근거를 함께 제시하는 비전 시스템을 연구합니다.

2026-11-16 근거 점검: **주제는 유지하되, 안정 구조·변화·보류의 결합 자체를 신규성으로 주장하지 않습니다.** SASGeo 등 선행연구와 구분하려면 실제 다중시기 UAV–지도에서 위치 오류와 지도 변화를 구분하고, 변화 증거에 따른 신뢰도 보정·선택적 위험 개선을 검증해야 합니다. 이 교집합의 신규성은 아직 가설입니다. [주간 근거와 데이터·랩 제한](weekly/2026-11-16.md)을 함께 확인합니다.

2026-11-23 근거 보강: metric pose 자체도 차별화가 아니며, SatFix의 제공 지도 영역·렌더링 데이터 조건과 실제 변화 GT를 구분합니다. Kyoto 공식 분야 안내의 IST-10 그룹 식별 근거 및 이번 주 EAGLE/GAV와의 과제 차이는 [이번 주 검토](weekly/2026-11-23.md)에 정리합니다. 추천 주제와 가설은 유지합니다.

2026-12-14 근거 보강: LT-1652/AGKD는 장기 temporal drift를 직접 다루므로 temporal robustness 자체도 신규성으로 주장하지 않습니다. 정사영상 stale-map belief localization과 StructGeo까지 포함한 [이번 주 검토](weekly/2026-12-14.md)를 기준으로, 실제 cross-view 변화 조건별 calibration·선택적 위험 가설을 유지합니다.

## Research narrative

```mermaid
flowchart LR
  A["Sentinel-2<br/>해재질 세그멘테이션"] --> D["조건 변화가 있는<br/>지리공간 시각 인식"]
  B["저고도 항공<br/>객체탐지"] --> D
  C["KHOA 해양·연안<br/>응용 경험"] --> D
  D --> E["시점 차이를 인지하는<br/>항공–위성 정합"]
  E --> F["신뢰도 기반<br/>위치추정 · 보류 판단"]
```

이 흐름은 “위성 연구를 하다가 나중에 항공으로 전환”하는 계획이 아닙니다. 처음부터 항공 영상과 위성 지도 사이의 시점·시야·센서 차이를 다루는 하나의 박사 연구축을 세웁니다.

## Why this direction

- **연속성:** Sentinel-2 해재질 세그멘테이션, 저고도 항공 객체탐지, 해양 프로젝트 경험을 하나의 “항공·지리공간 영상에서의 조건 변화와 인지” 축으로 연결합니다.
- **진로 적합성:** CV와 항공전자/자율비행 문제를 함께 다루되, 위성·원격탐사 랩에도 연구 언어가 통합니다.
- **차별성:** 단순 cross-view retrieval은 이미 경쟁이 치열하므로, 시간적 지도 불일치와 정합 불확실성의 분리·보정을 연구 공백으로 삼습니다.
- **지원 전략:** 교토대 Ken Sakurada 교수의 change detection / 3D modelling / remote sensing 접점이 가장 가깝지만, 실제 박사 지도 가능 여부와 소속 그룹 구조는 지원 전에 반드시 직접 확인해야 합니다.

## Repository map

- [PhD research-plan assessment](reports/2026-11-11-phd-research-plan.md) — 후보 주제 비교, 최종 주제, 연구 질문, 지원 전략, 근거 출처
- [Weekly radar — 2026-11-16](weekly/2026-11-16.md) — 주제 유지, SASGeo·PAUL·ReLATE·Slice-Loc 중복 위험과 OrthoLoC·MovingDrone·VistaLoc-Set 데이터 근거 보강.

- [Weekly radar — 2026-11-23](weekly/2026-11-23.md) — EAGLE/GAV 최신 인접 근거, SatFix metric-pose·공개 상태 제한, Kyoto IST-10 공식 그룹 근거 보강.

- [Weekly radar — 2026-11-30](weekly/2026-11-30.md) — RigidAnchor의 local-block·렌더링 평가와 코드 공개 제한, UAV-OMVCD 변화 데이터 후보의 접근·면허 제한.

- [Weekly radar — 2026-12-07](weekly/2026-12-07.md) — ObliqueLoc 연속 정합·출력 coverage, GeoLIFT score 보정, ProbInfoNCE/CAV-Geo 합성 appearance·승인형 접근 제한.

- [Weekly radar — 2026-12-14](weekly/2026-12-14.md) — LT-1652/AGKD 공개 자료·날짜 제한, stale-map belief navigation의 정사영상 조건, StructGeo 구조 표현 비교 근거.

## Evidence standard

사실, 저자 주장, 지원자 맞춤 해석을 구분합니다. 공식 논문·프로젝트·대학 페이지를 우선으로 하며, 확인하지 못한 지도 가능 여부·모집 가능성·성능 수치는 사실처럼 기록하지 않습니다.
