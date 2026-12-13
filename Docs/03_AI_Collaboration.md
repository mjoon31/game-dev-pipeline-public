# Codex 활용과 역할 분담

[포트폴리오 상세 페이지 | 담당 작업](https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/#contributions)

작업의 목표와 변경 권한, 완료 조건은 직접 정합니다. 총괄 에이전트는 선행 작업을 확인하고 독립적으로 조사할 수 있는 범위만 나눕니다. 작은 수정은 한 대화에서 마칩니다.

![개발 환경별 역할과 권한 — 프로젝트의 소유권과 승인 주체에 따라 AI가 검토할 수 있는 범위를 정합니다.](../Diagrams/09_Profiles.png)

[도식 09 설명](../Diagrams/README.md#diagram-09) | [PNG](../Diagrams/09_Profiles.png) | [SVG](../Diagrams/09_Profiles.svg) | [Mermaid](../Diagrams/09_Profiles.mmd)

## 역할별 검토

- **작업 요청 (개발자)** — 목표, 수정할 파일과 유지할 동작, 완료 기준
- **독립 검토 (기획)** — 제안한 규칙과 채택한 규칙
- **독립 검토 (개발)** — 코드와 씬에서 실제로 연결된 동작
- **독립 검토 (QA)** — 테스트가 확인한 범위와 미실행 조건
- **결과 검토 (개발자)** — 자료별 차이를 대조하고 직접 플레이한 뒤 채택 여부 결정

직접 개발하는 작품에서는 C# 코드와 씬 구현을 개발자가 맡습니다. Codex의 역할은 읽기 전용 검토와 테스트 제안으로 제한합니다.

## 프로젝트별 스킬

리뷰를 쓸 때는 자료의 출처를, Unity에서 기능을 만들 때는 게임 안에서 실제로 동작하는지를 확인합니다. 매번 같은 작업 기준을 설명하지 않도록 반복 절차를 Codex 스킬로 묶었습니다. 변경 사항 확인과 작업 인계는 공통으로 사용합니다.

- **파이프라인 총괄** — 역할 배정, 필요한 스킬의 누락과 설치 상태 확인
- **게임 리뷰** — 플레이 기록과 조사 출처 대조, 블로그 원고 작성과 검수
- **게임 기획** — 핵심 선택과 한 판의 흐름 설계, 플레이 검증 조건 정의
- **Unity PoC** — 시제품 구현, 자동 플레이와 회귀 시험, 빌드 실행
- **캐릭터 에셋** — 설정화와 모델의 일관성 비교, Unity 등록 전 점검
- **공용 게임 에셋** — UI와 시각 효과, 오디오 제작 및 통합 검수와 배포 준비
- **에디터 도구** — 기존 기능 검색, 재사용할 도구 선정과 패키지 제작

<a id="asset-skills"></a>

## 공용 에셋 제작과 검수 스킬

공용 에셋 프로젝트에는 전용 스킬 6개와 공통 스킬 3개를 설치했습니다.

- **제작 4개** — UI, 시각 효과, 배경음악, 효과음별로 필요한 자료와 제작 기준을 정리합니다.
- **통합 검수 1개** — 같은 플레이 장면에서 화면과 소리가 어울리는지 비교하고 확인하지 못한 조건을 남깁니다.
- **배포 준비 1개** — 승인된 버전의 구성과 적용 대상을 확인하고 요청받은 범위에서 패키지 준비를 돕습니다.
- **공통 3개** — Git 변경 점검, 작업 인계, Unity 검증에 사용합니다.

[아이템 획득 예시](02_Game_Development_Workflow.md#game-assets)에서 각 스킬의 용도를 설명합니다. [설치 확인 범위](06_Validation.md#skill-check)와 개별 에셋의 품질 평가는 따로 기록합니다.

## 관련 교육

### OpenAI Academy | Codex Pathway

2026년 12월 12일 OpenAI Academy의 Build with AI - Codex Pathway 과정을 수료했습니다.

- **Get Started with Codex** — 코드 구조 파악과 버그 수정, 기능 구현
- **Extend Codex Workflows** — 프로젝트별 Codex 설정과 반복 작업 자동화
- **Scale Codex Across Teams and Systems** — 팀 간 작업 조율, 권한 설정과 검토

[Build with AI - Codex Pathway 수료증](https://oaiacademy.credential.net/4f9a2788-a271-4d18-aa24-e113ba09553d)

[포트폴리오 교육 및 자료](https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/#resources)

[기획과 구현 범위 교차 검토](../CaseStudies/06_Cross_Review.md) | [손님 배치와 주문 수락 범위 조정](../CaseStudies/01_Orders.md) | [전체 목차](../Wiki/Home.md)
