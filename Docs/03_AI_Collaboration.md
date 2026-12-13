# Codex 활용과 역할 분담

[포트폴리오 상세 페이지 | 담당 작업](https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/#contributions)

작업의 목표와 변경 권한, 완료 조건은 직접 정합니다. 총괄 에이전트는 선행 작업을 확인하고 독립적으로 조사할 수 있는 범위만 나눕니다. 작은 수정은 한 대화에서 마칩니다.

![개발 환경별 역할과 권한 — 프로젝트의 소유권과 승인 주체에 따라 AI가 검토할 수 있는 범위를 정합니다.](../Diagrams/09_Profiles.png)

[도식 09 설명](../Diagrams/README.md#diagram-09) | [PNG](../Diagrams/09_Profiles.png) | [SVG](../Diagrams/09_Profiles.svg) | [Mermaid](../Diagrams/09_Profiles.mmd)

## 역할별 검토

| 순서 | 담당 | 확인하는 내용 |
|---|---|---|
| 작업 요청 | 개발자 | 목표, 수정할 파일과 유지할 동작, 완료 기준 |
| 독립 검토 | 기획 | 제안한 규칙과 채택한 규칙 |
| 독립 검토 | 개발 | 코드와 씬에서 실제로 연결된 동작 |
| 독립 검토 | QA | 테스트가 확인한 범위와 미실행 조건 |
| 결과 검토 | 개발자 | 자료별 차이를 대조하고 직접 플레이한 뒤 채택 여부 결정 |

직접 개발하는 작품에서는 C# 코드와 씬 구현을 개발자가 맡습니다. Codex의 역할은 읽기 전용 검토와 테스트 제안으로 제한합니다.

## 프로젝트별 스킬

리뷰를 쓸 때는 자료의 출처를, Unity에서 기능을 만들 때는 게임 안에서 실제로 동작하는지를 확인합니다. 매번 같은 작업 기준을 설명하지 않도록 반복 절차를 Codex 스킬로 묶었습니다. 변경 사항 확인과 작업 인계는 공통으로 사용합니다.

| 프로젝트 | 추가로 사용하는 기능 |
|---|---|
| 파이프라인 총괄 | 역할 배정, 필요한 스킬의 누락과 설치 상태 확인 |
| 게임 리뷰 | 플레이 기록과 조사 출처 대조, 블로그 원고 작성과 검수 |
| 게임 기획 | 핵심 선택과 한 판의 흐름 설계, 플레이 검증 조건 정의 |
| Unity PoC | 시제품 구현, 자동 플레이와 회귀 시험, 빌드 실행 |
| 캐릭터 에셋 | 설정화와 모델의 일관성 비교, Unity 등록 전 점검 |
| 에디터 도구 | 기존 기능 검색, 재사용할 도구 선정과 패키지 제작 |

## 관련 교육

### OpenAI Academy | Codex Pathway

2026년 12월 12일 OpenAI Academy의 Build with AI - Codex Pathway 과정을 수료했습니다. 아래는 학습 내용을 정리한 표입니다.

| 과정 | 학습 내용 |
|---|---|
| Get Started with Codex | 코드 구조 파악과 버그 수정, 기능 구현 |
| Extend Codex Workflows | 프로젝트별 Codex 설정과 반복 작업 자동화 |
| Scale Codex Across Teams and Systems | 팀 간 작업 조율, 권한 설정과 검토 |

[Build with AI - Codex Pathway 수료증](https://oaiacademy.credential.net/4f9a2788-a271-4d18-aa24-e113ba09553d)

[포트폴리오 교육 및 자료](https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/#resources)

[기획과 구현 범위 교차 검토](../CaseStudies/06_Cross_Review.md) | [손님 배치와 주문 수락 범위 조정](../CaseStudies/01_Orders.md) | [전체 목차](../README.md)
