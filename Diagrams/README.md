# 게임 제작 파이프라인 도식 10종

[포트폴리오 상세 페이지](https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/) | [저장소 목차](../README.md) | [작업 양식 4종](../Templates/README.md)

각 도식에 상세 페이지의 해당 구간과 실제 개발 기록을 연결했습니다. 그림은 작업 순서와 판단 기준을 설명하기 위해 다시 그렸습니다. 시험 결과는 연결된 문서에 기재된 환경과 버전에 한정됩니다.

PNG는 이미지로 저장할 때, SVG는 확대해서 볼 때, Mermaid는 작업 순서를 수정할 때 사용할 수 있습니다. Mermaid의 배치는 렌더링 환경에 따라 달라집니다.

- **01 [게임 제작 파이프라인](#diagram-01)**
  - 운영 구조 — [파이프라인 구성과 사용 방법](../Docs/01_Overview.md)
- **02 [리뷰에서 첫 콘텐츠까지](#diagram-02)**
  - 제작 절차 — [게임 리뷰에서 작품별 Unity 프로젝트까지](../Docs/02_Game_Development_Workflow.md)
- **03 [Codex 작업 요청과 검수](#diagram-03)**
  - 햄포차 사례 — [Codex 활용과 역할 분담](../Docs/03_AI_Collaboration.md)
- **04 [기획과 구현 범위 교차 검토](#diagram-04)**
  - 검토 사례 — [Codex 활용과 역할 분담](../Docs/03_AI_Collaboration.md)
- **05 [기획 변경과 중단 작업 복원](#diagram-05)**
  - 격리 시험 재구성 — [검증과 작업 인계](../Docs/07_Project_Management.md)
- **06 [Unity 자동 검사와 직접 검수](#diagram-06)**
  - Windows 실행 기록 — [환경별 검증 결과](../Docs/06_Validation.md)
- **07 [공용 도구의 중복 처리 검사](#diagram-07)**
  - 서로 다른 두 시험 — [공용 Unity 에디터 도구](../Docs/05_Unity_Editor_Tools.md)
- **08 [승인한 파일만 공개 동기화](#diagram-08)**
  - 햄포차 사례 — [반복 작업과 Git 자동화](../Docs/04_Automation.md)
- **09 [개발 환경별 역할과 권한](#diagram-09)**
  - 개인 적용과 가상 시험 — [프로젝트 확장 계획](../Docs/08_Future_Roadmap.md)
- **10 [팀 프로젝트 확장 계획](#diagram-10)**
  - 향후 계획 — [프로젝트 확장 계획](../Docs/08_Future_Roadmap.md)

<a id="diagram-01"></a>

## 01 게임 제작 파이프라인

[프로젝트 개요](https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/#overview) | 운영 구조 | [PNG](01_Pipeline.png) | [SVG](01_Pipeline.svg) | [Mermaid](01_Pipeline.mmd)

![게임 제작 파이프라인 — 리뷰에서 시작한 기획을 작품별 개발과 공용 도구에 연결합니다.](01_Pipeline.png)

개발자가 목표와 권한을 정하고 필요할 때 기획, 구현, QA 검토를 나눕니다.

도식의 캐릭터 제작과 별도로 [UI, 시각 효과와 오디오](../Docs/02_Game_Development_Workflow.md#game-assets)를 관리합니다. 작품에 사용할 버전을 정하기 전에 화면과 소리를 함께 비교하는 절차입니다.

[파이프라인 구성과 사용 방법](../Docs/01_Overview.md) | [공용 프로토타입 실행과 저장 복원](../CaseStudies/05_Prototype.md)

<a id="diagram-02"></a>

## 02 리뷰에서 첫 콘텐츠까지

[제작 과정](https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/#workflow) | 제작 절차 | [PNG](02_Workflow.png) | [SVG](02_Workflow.svg) | [Mermaid](02_Workflow.mmd)

![리뷰에서 첫 콘텐츠까지 — 한 판에서 확인할 질문을 정하고 플레이 결과에 따라 다음 작업을 선택합니다.](02_Workflow.png)

가상 예시로 시간 표시만 바꿔 경로 선택을 비교합니다. 실제 시험 결과와 구분합니다.

[게임 리뷰에서 작품별 Unity 프로젝트까지](../Docs/02_Game_Development_Workflow.md) | [공용 프로토타입 실행과 저장 복원](../CaseStudies/05_Prototype.md)

<a id="diagram-03"></a>

## 03 Codex 작업 요청과 검수

[담당 작업](https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/#contributions) | 햄포차 사례 | [PNG](03_Request.png) | [SVG](03_Request.svg) | [Mermaid](03_Request.mmd)

![Codex 작업 요청과 검수 — 손님이 보이는 위치와 주문을 받는 범위를 각각 확인했습니다.](03_Request.png)

해당 회차에서 플레이 모드와 Android 실기기 조작감은 확인하지 않았습니다.

[Codex 활용과 역할 분담](../Docs/03_AI_Collaboration.md) | [손님 배치와 주문 수락 범위 조정](../CaseStudies/01_Orders.md)

<a id="diagram-04"></a>

## 04 기획과 구현 범위 교차 검토

[담당 작업](https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/#contributions) | 검토 사례 | [PNG](04_Roles.png) | [SVG](04_Roles.svg) | [Mermaid](04_Roles.mmd)

![기획과 구현 범위 교차 검토 — 시작 시 역할 선택과 진행 중 역할 변경을 별도 기능으로 구분했습니다.](04_Roles.png)

세 역할은 독립적으로 자료를 검토했습니다. 진행 중 변경은 추가 시험이 필요합니다.

[Codex 활용과 역할 분담](../Docs/03_AI_Collaboration.md) | [기획과 구현 범위 교차 검토](../CaseStudies/06_Cross_Review.md)

<a id="diagram-05"></a>

## 05 기획 변경과 중단 작업 복원

[개발과 문제 해결](https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/#problem-solving) | 격리 시험 재구성 | [PNG](05_Handoff.png) | [SVG](05_Handoff.svg) | [Mermaid](05_Handoff.mmd)

![기획 변경과 중단 작업 복원 — 완료한 기록이 언제 다시 대기하고, 어떤 조건에서 다음 작업이 열리는지 비교합니다.](05_Handoff.png)

기획 재검토와 중단 복원은 별도 사례입니다. 인계 준비와 실제 완료를 구분합니다.

[검증과 작업 인계](../Docs/07_Project_Management.md) | [작업 상태 복원과 인계](../CaseStudies/07_Resume.md)

<a id="diagram-06"></a>

## 06 Unity 자동 검사와 직접 검수

[개발과 문제 해결](https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/#problem-solving) | Windows 실행 기록 | [PNG](06_Unity.png) | [SVG](06_Unity.svg) | [Mermaid](06_Unity.mmd)

![Unity 자동 검사와 직접 검수 — 2026년 12월 11일 공용 PoC의 한 실행에서 네 단계를 확인했습니다.](06_Unity.png)

네 단계는 통과했습니다. 경고가 있었고 당시 소스 커밋과 직접 플레이 평가는 미확인입니다.

[환경별 검증 결과](../Docs/06_Validation.md) | [공용 프로토타입 실행과 저장 복원](../CaseStudies/05_Prototype.md)

<a id="diagram-07"></a>

## 07 공용 도구의 중복 처리 검사

[핵심 시스템](https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/#systems) | 서로 다른 두 시험 | [PNG](07_Tools.png) | [SVG](07_Tools.svg) | [Mermaid](07_Tools.mmd)

![공용 도구의 중복 처리 검사 — 씬에 놓이는 프리팹과 등록되는 격자 규칙은 서로 다른 대상입니다.](07_Tools.png)

씬 배치는 공용 도구 배포본과 개발본, 격자 등록은 햄포차의 격리된 Edit Mode에서 시험했습니다.

[공용 Unity 에디터 도구](../Docs/05_Unity_Editor_Tools.md) | [프리팹 격자 일괄 등록](../CaseStudies/03_Grid.md)

<a id="diagram-08"></a>

## 08 승인한 파일만 공개 동기화

[핵심 시스템](https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/#systems) | 햄포차 사례 | [PNG](08_Sync.png) | [SVG](08_Sync.svg) | [Mermaid](08_Sync.mmd)

![승인한 파일만 공개 동기화 — 개발 기록을 한 곳에서 관리하고 공개 대상만 별도 저장소에 반영했습니다.](08_Sync.png)

햄포차 개발 브랜치의 기록입니다. 이 자료 저장소에서 공개 동기화를 실행한 결과는 아닙니다.

[반복 작업과 Git 자동화](../Docs/04_Automation.md) | [승인 파일 공개 동기화](../CaseStudies/02_Public_Sync.md)

<a id="diagram-09"></a>

## 09 개발 환경별 역할과 권한

[담당 작업](https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/#contributions) | 개인 적용과 가상 시험 | [PNG](09_Profiles.png) | [SVG](09_Profiles.svg) | [Mermaid](09_Profiles.mmd)

![개발 환경별 역할과 권한 — 프로젝트의 소유권과 승인 주체에 따라 AI가 검토할 수 있는 범위를 정합니다.](09_Profiles.png)

회사와 팀은 입력 조건과 기록 분리만 시험했습니다. 실제 조직 도입이나 권한 강제는 미검증입니다.

[프로젝트 확장 계획](../Docs/08_Future_Roadmap.md) | [역할 분담](../Docs/03_AI_Collaboration.md)

<a id="diagram-10"></a>

## 10 팀 프로젝트 확장 계획

[개발과 문제 해결](https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/#problem-solving) | 향후 계획 | [PNG](10_Roadmap.png) | [SVG](10_Roadmap.svg) | [Mermaid](10_Roadmap.mmd)

![팀 프로젝트 확장 계획 — 한 기능을 시범 적용하고 실제 병목에 따라 다음 검증 범위를 정합니다.](10_Roadmap.png)

실제 팀 정책과 코드 리뷰 절차에 맞춰 적용할 계획입니다. 현재 팀 도입 실적은 없습니다.

[프로젝트 확장 계획](../Docs/08_Future_Roadmap.md) | [현재 시험한 범위](../Docs/06_Validation.md)

[저장소 목차](../README.md)
