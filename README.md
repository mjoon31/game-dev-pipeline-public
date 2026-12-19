<p align="center"><img src="Assets/game-production-pipeline.svg" alt="게임 제작 파이프라인" width="96"></p>

<h1 align="center">게임 제작 파이프라인 | Game Production Pipeline</h1>

<p align="center"><strong>Unity 게임 제작 과정과 AI 협업, 공용 도구와 게임 기능의 적용 사례 및 검증 기록</strong></p>

<p align="center"><kbd>Windows</kbd> <kbd>Unity 2022.3.62f3</kbd> <kbd>C#</kbd> <kbd>OpenAI Codex</kbd></p>

<p align="center"><strong>개발 기간</strong> 2026.12.12 ~ 2026.12.17</p>

<p align="center"><a href="https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/">포트폴리오 상세 페이지</a> | <a href="Docs/06_Validation.md">검증 기록</a> | <a href="Docs/05_Unity_Editor_Tools.md">공용 에디터 도구</a></p>

<p><br></p>

[게임 제작 파이프라인 상세 페이지](https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/)에서 소개한 Unity 게임 제작 과정과 AI 협업 사례를 정리한 저장소입니다.

**[이 게임을 본 제작으로 이어갈 만한가?](Docs/02_Game_Development_Workflow.md)**<br>
게임 리뷰에서 찾은 재미를 바탕으로 Unity에서 핵심 플레이를 구현합니다. 플레이어가 다시 도전할 때 어떤 선택을 바꾸는지 관찰하고, 계획한 분량까지 재미를 이어갈 수 있을지 판단합니다.

**[본 제작에서 어떤 구조를 선택하고 그 이유를 어떻게 남기는가?](Docs/13_Production_Architecture.md)**<br>
기능별로 상태를 변경할 곳과 화면에 표시할 곳을 정하고, 대안을 비교해 구조를 선택합니다. [기술 결정과 문제 해결 기록](Docs/14_Decision_Records.md)에 선택 이유와 실제 변경 내용, 시험 결과를 함께 남깁니다.

**[Codex가 요청한 범위만 수정했는가?](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Shadow-Regression)**<br>
공용 코드와 에셋을 함께 쓰는 기능을 찾고, 수정할 파일과 오브젝트, 속성을 지정합니다. 허용 범위를 벗어난 변경이 있으면 다음 작업으로 넘기지 않습니다.

**[요청한 기능과 기존 동작을 어떻게 검증하는가?](https://github.com/mjoon31/game-dev-pipeline-public/wiki/AI-Collaboration)**<br>
구현에 참여하지 않은 QA 담당자가 별도 대화에서 요청 사항과 실행 기록을 대조합니다. 수정 전후의 화면과 동작을 비교하고, 저장이나 보상처럼 오류의 영향이 큰 기능은 격리된 환경에서 다시 시험합니다.

<p><br></p>

[GitHub Wiki 전체 목차](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Contents) | [저장소에서 사례별로 보기](Wiki/Home.md)

[구성과 절차 한눈에 보기](Diagrams/README.md) | [작업 요청서](Templates/Task_Request.md) | [작업 인계서](Templates/Task_Handoff.md) | [검수 체크리스트](Templates/Review_Checklist.md) | [테스트 보고서](Templates/Test_Report.md)

<p><br></p>

[![리뷰와 기획에서 Unity 제작과 검증까지 이어지는 전체 구조](https://raw.githubusercontent.com/wiki/mjoon31/game-dev-pipeline-public/images/workflow/01_Pipeline.png)](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Diagrams#diagram-01)

<p><br></p>

캐릭터는 작품의 기획 의도에 따라 설정화, 모델, 실제 플레이 화면에서 필요한 기준을 골라 검토합니다. UI, 시각 효과, 배경음악과 효과음은 별도 공용 라이브러리에서 관리하도록 [제작과 검수 절차](Docs/02_Game_Development_Workflow.md#game-assets)를 정하고 [관련 스킬](Docs/03_AI_Collaboration.md#asset-skills)을 설치했습니다.

<p><br></p>

## 상세 페이지별 개발 기록

<p><br></p>

왼쪽 항목은 포트폴리오의 해당 구간으로, 오른쪽 자료는 구현 과정과 검증 기록으로 연결됩니다.

<p><br></p>

<table width="100%">
<thead>
<tr>
<th width="335">상세 페이지</th>
<th width="547">확인할 내용</th>
<th width="398">관련 자료</th>
</tr>
</thead>
<tbody><tr>
<td nowrap><a href="https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/#overview">01 프로젝트 개요</a></td>
<td nowrap>작업을 맡기고 이어받을 때 정한 기준,<br>새 작품에서 재사용하는 범위</td>
<td nowrap><a href="Docs/01_Overview.md">파이프라인 구성</a><br><a href="https://github.com/mjoon31/game-dev-pipeline-public/wiki/Diagrams#diagram-01">전체 구성</a></td>
</tr>
<tr>
<td nowrap><a href="https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/#workflow">02 제작 과정</a></td>
<td nowrap>리뷰와 기획, 캐릭터 제작,<br>대표 플레이 구간 구현과 테스트</td>
<td nowrap><a href="Docs/02_Game_Development_Workflow.md">제작 단계</a><br><a href="CaseStudies/05_Prototype.md">공용 PoC 실행 결과</a><br><a href="https://github.com/mjoon31/game-dev-pipeline-public/wiki/Diagrams#diagram-02">제작 절차</a></td>
</tr>
<tr>
<td nowrap><a href="https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/#contributions">03 담당 작업</a></td>
<td nowrap>직접 정한 구현 범위와 완료 기준,<br>Codex의 역할 분담과 독립 QA</td>
<td nowrap><a href="Docs/03_AI_Collaboration.md">프로젝트별 스킬</a><br><a href="https://github.com/mjoon31/game-dev-pipeline-public/wiki/AI-Collaboration">독립 QA 절차</a><br><a href="CaseStudies/06_Cross_Review.md">교차 검토 사례</a><br><a href="Diagrams/README.md#diagram-04">교차 검토</a></td>
</tr>
<tr>
<td nowrap><a href="https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/#systems">04 핵심 시스템</a></td>
<td nowrap>프로젝트 연동, AI 작업 배정,<br>검증과 인계, 공용 도구와 게임 시스템</td>
<td nowrap><a href="Docs/04_Automation.md">Git 자동화</a><br><a href="Docs/05_Unity_Editor_Tools.md">공용 도구</a><br><a href="Docs/15_Shared_Game_Systems.md">공용 게임 시스템</a><br><a href="Docs/07_Project_Management.md">작업 인계</a><br><a href="Diagrams/README.md#diagram-07">중복 처리</a></td>
</tr>
<tr>
<td nowrap><a href="https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/#problem-solving">05 개발과 문제 해결</a></td>
<td nowrap>중복 배치와 작업 복원,<br>변경 범위 통제와 회귀 검증</td>
<td nowrap><a href="Docs/06_Validation.md">검증 기록</a><br><a href="https://github.com/mjoon31/game-dev-pipeline-public/wiki/Shadow-Regression">변경 통제와 회귀 검증</a><br><a href="CaseStudies/07_Resume.md">작업 복원</a><br><a href="Diagrams/README.md#diagram-05">작업 복원</a></td>
</tr>
<tr>
<td nowrap><a href="https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/#resources">06 교육 및 자료</a></td>
<td nowrap>OpenAI Academy<br>교육 과정과 수료 이력</td>
<td nowrap><a href="https://oaiacademy.credential.net/4f9a2788-a271-4d18-aa24-e113ba09553d">Codex Pathway 수료증</a></td>
</tr>
</tbody></table>

<p><br></p>

[AI 작업 요청](Diagrams/README.md#diagram-03) | [Unity 검사](Diagrams/README.md#diagram-06) | [공개 동기화](Diagrams/README.md#diagram-08) | [개발 환경별 운영](Diagrams/README.md#diagram-09) | [팀 협업 시 고려할 점](Docs/08_Future_Roadmap.md)

<p><br></p>

## [파이프라인 검증 결과](Docs/06_Validation.md)

기획 검증부터 작업 인계와 공용 도구 재사용까지, 직접 실행한 시험과 기존 기록을 검토한 결과를 구분했습니다.

<p><br></p>

<table width="100%">
<thead><tr><th width="335">항목</th><th width="547">확인한 내용</th><th width="398">근거 자료</th></tr></thead>
<tbody><tr><td nowrap>기획과 PoC</td><td>시작 역할별 완주와 저장 복원 확인. 제작 여부는 직접 플레이 평가 후 결정</td><td><a href="CaseStudies/05_Prototype.md">공용 PoC 실행 기록</a></td></tr>
<tr><td nowrap>변경 범위 통제</td><td>별도 Unity 시험에서 지정한 그림자만 수정한 경우 통과. 주변 그림자의 누락과 형태 변화는 모두 검출</td><td><a href="https://github.com/mjoon31/game-dev-pipeline-public/wiki/Shadow-Regression">변경 범위 검증 사례</a></td></tr>
<tr><td nowrap>독립 QA</td><td>기획서와 실행 기록을 대조해 시작 역할별 완주를 확인. 진행 중 역할 변경은 후속 제안으로 구분</td><td><a href="https://github.com/mjoon31/game-dev-pipeline-public/wiki/Cross-Review">기획과 구현 교차 검토</a><br><a href="CaseStudies/06_Cross_Review.md">교차 검토 기록</a></td></tr>
<tr><td nowrap>작업 복원</td><td>이전 대화 없이 남은 QA를 마치고 인계 진행</td><td><a href="CaseStudies/07_Resume.md">복원 전후 상태 비교</a></td></tr>
<tr><td nowrap>공용 도구 재사용</td><td>새 Unity 프로젝트에서 1.0.0 배치와 1.1.0 설치 및 재설치 확인</td><td><a href="Docs/06_Validation.md">버전별 시험 범위</a></td></tr>
<tr><td nowrap>게임 기능 재사용</td><td>지역 이동을 직접 구현한 경우와 공용 기능을 쓴 경우 모두 8개 조건 통과</td><td><a href="Docs/06_Validation.md#region-test">지역 이동 비교</a></td></tr>
<tr><td nowrap>스킬 관리</td><td>개발 프로젝트 8개의 설치 52건이 관리 원본과 일치</td><td><a href="Docs/06_Validation.md">스킬 집계 기준</a></td></tr>
</tbody></table>

<p><br></p>

이 파이프라인은 개인 개발에 맞춰 구성했습니다. 팀 프로젝트에서는 회사의 개발 기준과 팀의 협업 방식을 우선하고, 작업 인계나 검수에 도움이 될 부분이 있다면 팀원들과 상의해 활용하려 합니다.

<p><br></p>

## [공용 에디터 도구 개발 사례](Docs/05_Unity_Editor_Tools.md)

햄포차는 파이프라인 구축 전에 개발했습니다. 당시 Unity 에디터에서 반복 작업을 줄이기 위해 만든 기능을 다른 작품에서도 사용할 수 있도록 공용 도구로 분리했습니다.

<p><br></p>

<table width="100%">
<thead><tr><th width="365">공용 도구</th><th width="915">줄인 반복 작업</th></tr></thead>
<tbody>
<tr><td><a href="Docs/05_Unity_Editor_Tools.md#camera-preview">카메라 프리뷰</a></td><td>애니메이션 씬에서 같은 동작을 근접, 측면, 게임 시점으로 확인합니다.</td></tr>
<tr><td><a href="Docs/05_Unity_Editor_Tools.md#shadow">소품 그림자</a></td><td>소품의 형태와 방향에 맞게 그림자를 굽고 수정한 대상만 다시 처리합니다.</td></tr>
<tr><td><a href="Docs/05_Unity_Editor_Tools.md#toon">색상과 카툰화<br>일관성 적용</a></td><td>작품의 표현 방향에 맞춰 색상과 재질을 조정합니다. 카툰 표현을 선택한 경우에는 명암이나 외곽선도 비교합니다.</td></tr>
<tr><td><a href="Docs/05_Unity_Editor_Tools.md#fade">카메라 페이드</a></td><td>카메라와 캐릭터 사이를 가리는 소품을 등록해 가려질 때만 소품이 흐려지도록 설정합니다.</td></tr>
<tr><td><a href="Docs/05_Unity_Editor_Tools.md#grid">격자 배치</a></td><td>프리팹의 점유 칸과 바닥 기준점을 지정하고 격자에 맞춰 배치하거나 이동하고 회전합니다.</td></tr>
</tbody></table>

<p><br></p>

## [공용 게임 시스템 개발 사례](Docs/15_Shared_Game_Systems.md)

공용 시스템 42종 중 작품마다 설정을 바꿔 쓸 수 있는 세 가지 사례입니다.

<p><br></p>

<table>
<thead><tr><th width="365">공용 기능</th><th width="915">작품별로 바꾸는 부분</th></tr></thead>
<tbody>
<tr><td><a href="Docs/15_Shared_Game_Systems.md#craft">조리와 제작</a></td><td>재료와 제작 시간을 바꿔 같은 순서로 완성품을 만듭니다.</td></tr>
<tr><td><a href="Docs/15_Shared_Game_Systems.md#travel">지역 이동과 복귀</a></td><td>목적지와 보상을 바꾸고 이동과 복귀 기능은 그대로 사용합니다.</td></tr>
<tr><td><a href="Docs/15_Shared_Game_Systems.md#enhance">성장과 강화</a></td><td>레벨별 필요 경험치와 단계별 강화 비용을 정합니다.</td></tr>
</tbody></table>

<p><br></p>

## 비공개 자료

<p><br></p>

핵심 기술과 프로젝트 정보를 보호하기 위해 다음 자료는 공개하지 않습니다.

<p><br></p>

- **자동화 코드** — 작업 배정, 검증, 인계를 실행하는 스크립트
- **프롬프트와 스킬 원본** — Codex 역할별 지시문과 작업 절차
- **내부 데이터 구조와 설정** — 작업 상태 저장 형식과 프로젝트 연동 설정
- **인증 정보와 비공개 자료** — 접근 키, 미공개 게임 기획서와 에셋
