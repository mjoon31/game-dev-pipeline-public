# 게임 제작 파이프라인 문서 목차

[저장소 소개](../README.md) | [구성과 절차](../Diagrams/README.md) | [작업 양식](../Templates/README.md)

## 상세 페이지별 개발 기록

각 제목은 [포트폴리오 상세 페이지](https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/)의 해당 구간으로 연결됩니다.

### [01 프로젝트 개요](https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/#overview)

작업 요청과 인계 기준, 새 작품에서 재사용하는 범위

- [파이프라인 구성](../Docs/01_Overview.md)
- [01 전체 구조](../Diagrams/README.md#diagram-01)

### [02 제작 과정](https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/#workflow)

리뷰와 기획, 캐릭터와 공용 에셋 제작 절차, 대표 한 판의 구현과 테스트

- [제작 단계](../Docs/02_Game_Development_Workflow.md)
- [Unity 본 제작 개발 기준과 아키텍처 선정](../Docs/13_Production_Architecture.md)
- [프로젝트별 캐릭터 스타일 비교 계획](../Docs/09_Character_Style.md)
- [UI, 시각 효과, 배경음악과 효과음](../Docs/02_Game_Development_Workflow.md#game-assets)
- [공용 PoC 실행 결과](../CaseStudies/05_Prototype.md)
- [02 제작 흐름](../Diagrams/README.md#diagram-02)
- [Unity 검사](../Diagrams/README.md#diagram-06)

### [03 담당 작업](https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/#contributions)

직접 결정한 범위와 Codex에 맡긴 기획, 개발, QA 검토

- [공용 에셋 제작과 검수 스킬](../Docs/03_AI_Collaboration.md#asset-skills)
- [스킬 설치 확인 범위](../Docs/06_Validation.md#skill-check)
- [프로젝트별 스킬](../Docs/03_AI_Collaboration.md)
- [교차 검토 사례](../CaseStudies/06_Cross_Review.md)
- [04 교차 검토](../Diagrams/README.md#diagram-04)
- [AI 작업 요청](../Diagrams/README.md#diagram-03)

### [04 핵심 시스템](https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/#systems)

프로젝트 연동과 AI 작업 배정, 검증과 인계, 공용 도구 관리

- [Git 자동화](../Docs/04_Automation.md)
- [공용 도구](../Docs/05_Unity_Editor_Tools.md)
- [공용 게임 시스템](../Docs/15_Shared_Game_Systems.md)
- [외부 SDK 연동 도구 설계](../Docs/10_SDK_Integration.md)
- [Unity 클라이언트와 백엔드, DB 협업 설계](../Docs/11_Client_Backend_DB.md)
- [작업 인계](../Docs/07_Project_Management.md)
- [기술 결정과 문제 해결 이력 관리](../Docs/14_Decision_Records.md)
- [07 중복 처리](../Diagrams/README.md#diagram-07)
- [공개 동기화](../Diagrams/README.md#diagram-08)

### [05 개발과 문제 해결](https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/#problem-solving)

중복 배치와 작업 중단에 대한 시험 조건과 결과

- [검증 기록](../Docs/06_Validation.md)
- [작업 복원](../CaseStudies/07_Resume.md)
- [팀 확장 계획](../Docs/08_Future_Roadmap.md)
- [팀 개발 확장과 지속 관리 계획](../Docs/12_Team_Operations.md)
- [05 작업 복원](../Diagrams/README.md#diagram-05)
- [개발 환경별 운영](../Diagrams/README.md#diagram-09)
- [팀 확장 계획](../Diagrams/README.md#diagram-10)

### [06 교육 및 자료](https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/#resources)

OpenAI Academy 교육 과정과 수료 이력

- [Codex Pathway 수료증](https://oaiacademy.credential.net/4f9a2788-a271-4d18-aa24-e113ba09553d)

<a id="checks"></a>

## [파이프라인 검증 결과](../Docs/06_Validation.md)

기획을 시험하고 구현 범위를 검토한 뒤 다음 작업으로 넘기는 과정과 프로젝트 간 재사용을 확인했습니다.

- **[기획과 PoC](../CaseStudies/05_Prototype.md)** — 시작 역할별 완주와 저장 복원 확인. 제작 여부는 직접 플레이 평가 후 결정
- **[독립 QA](../CaseStudies/06_Cross_Review.md)** — 시작 역할 선택과 진행 중 변경을 구분해 완료 범위 확정. 기존 기록을 대조한 사례
- **[작업 복원](../CaseStudies/07_Resume.md)** — 이전 대화 없이 남은 QA를 마치고 인계 진행
- **[공용 도구 재사용](../Docs/06_Validation.md)** — 새 Unity 프로젝트에서 1.0.0 배치와 1.1.0 설치 및 재설치 확인
- **[게임 기능 재사용](../Docs/06_Validation.md#region-test)** — 지역 이동과 복귀를 두 방식으로 구현해 같은 8개 조건 확인
- **[스킬 관리](../Docs/06_Validation.md)** — 개발 프로젝트 8개의 설치 52건이 관리 원본과 일치

## [공용 에디터 도구 개발 사례](../Docs/05_Unity_Editor_Tools.md)

햄포차는 파이프라인 구축 전에 개발했습니다. 당시 Unity 에디터에서 반복 작업을 줄이기 위해 만든 기능을 다른 작품에서도 사용할 수 있도록 공용 도구로 분리했습니다.

- **[카메라 프리뷰](../Docs/05_Unity_Editor_Tools.md#camera-preview)** — 애니메이션 씬에서 같은 동작을 근접, 측면, 게임 시점으로 확인합니다.
- **[소품 그림자](../Docs/05_Unity_Editor_Tools.md#shadow)** — 소품의 형태와 방향에 맞게 그림자를 굽고 수정한 대상만 다시 처리합니다.
- **[색상과 카툰화 일관성 적용](../Docs/05_Unity_Editor_Tools.md#toon)** — 작품의 표현 방향에 맞춰 색상과 재질을 조정합니다. 카툰 표현을 선택한 경우에는 명암이나 외곽선도 비교합니다.
- **[카메라 페이드](../Docs/05_Unity_Editor_Tools.md#fade)** — 카메라와 캐릭터 사이를 가리는 소품을 등록해 가려질 때만 소품이 흐려지도록 설정합니다.
- **[격자 배치](../Docs/05_Unity_Editor_Tools.md#grid)** — 프리팹의 점유 칸과 바닥 기준점을 지정하고 격자에 맞춰 배치하거나 이동하고 회전합니다.

## [공용 게임 시스템 개발 사례](../Docs/15_Shared_Game_Systems.md)

공용 시스템 42종 중 작품마다 설정을 바꿔 쓸 수 있는 세 가지 사례입니다.

- **[조리와 제작](../Docs/15_Shared_Game_Systems.md#craft)** — 재료와 제작 시간을 바꿔 같은 순서로 완성품을 만듭니다.
- **[지역 이동과 복귀](../Docs/15_Shared_Game_Systems.md#travel)** — 목적지와 보상을 바꾸고 이동과 복귀 기능은 그대로 사용합니다.
- **[성장과 강화](../Docs/15_Shared_Game_Systems.md#enhance)** — 레벨별 필요 경험치와 단계별 강화 비용을 정합니다.

## 작업 양식

- [작업 요청서](../Templates/Task_Request.md)
- [작업 인계서](../Templates/Task_Handoff.md)
- [검수 체크리스트](../Templates/Review_Checklist.md)
- [테스트 보고서](../Templates/Test_Report.md)
