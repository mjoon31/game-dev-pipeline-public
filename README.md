<p align="center"><img src="Assets/game-production-pipeline.svg" alt="게임 제작 파이프라인" width="96"></p>

<h1 align="center">게임 제작 파이프라인 | Game Production Pipeline</h1>

<p align="center"><strong>Unity 게임 제작 과정과 AI 협업, 공용 도구의 적용 사례 및 검증 기록</strong></p>

<p align="center"><kbd>Windows</kbd> <kbd>Unity 2022.3.62f3</kbd> <kbd>C#</kbd> <kbd>OpenAI Codex</kbd></p>

<p align="center"><a href="https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/">포트폴리오 상세 페이지</a> | <a href="Docs/06_Validation.md">검증 기록</a> | <a href="https://github.com/mjoon31/ham-pocha">햄포차</a></p>

<p><br></p>

[게임 제작 파이프라인 상세 페이지](https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/)에서 소개한 기능의 **적용 사례와 검증 결과**를 정리한 저장소입니다.<br>
게임 리뷰를 기획에 연결하는 과정부터 Codex와 나눈 작업, Unity에서 직접 확인한 범위, 재사용할 수 있도록 분리한 공용 도구까지 살펴볼 수 있습니다.

<p><br></p>

[모바일에서 개발 기록과 사례를 목록으로 보기](Wiki/Home.md)

[전체 도식 10종](Diagrams/README.md) | [작업 요청서](Templates/Task_Request.md) | [작업 인계서](Templates/Task_Handoff.md) | [검수 체크리스트](Templates/Review_Checklist.md) | [테스트 보고서](Templates/Test_Report.md)

<p><br></p>

[![리뷰와 기획에서 Unity 제작과 검증까지 이어지는 전체 구조](Diagrams/01_Pipeline.png)](Diagrams/README.md#diagram-01)

<p><br></p>

캐릭터는 설정화와 3D 모델을 기준으로 검토합니다. UI, 시각 효과, 배경음악과 효과음은 별도 공용 라이브러리에서 관리하도록 [제작과 검수 절차](Docs/02_Game_Development_Workflow.md#game-assets)를 정하고 [관련 스킬](Docs/03_AI_Collaboration.md#asset-skills)을 설치했습니다.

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
<td nowrap><a href="Docs/01_Overview.md">파이프라인 구성</a><br><a href="Diagrams/README.md#diagram-01">도식 01</a></td>
</tr>
<tr>
<td nowrap><a href="https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/#workflow">02 제작 과정</a></td>
<td nowrap>리뷰와 기획, 캐릭터 제작,<br>대표 한 판의 구현과 테스트</td>
<td nowrap><a href="Docs/02_Game_Development_Workflow.md">제작 단계</a><br><a href="CaseStudies/05_Prototype.md">공용 PoC 실행 결과</a><br><a href="Diagrams/README.md#diagram-02">도식 02</a></td>
</tr>
<tr>
<td nowrap><a href="https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/#contributions">03 담당 작업</a></td>
<td nowrap>직접 결정한 범위와 Codex에 맡긴<br>기획, 개발, QA 검토</td>
<td nowrap><a href="Docs/03_AI_Collaboration.md">프로젝트별 스킬</a><br><a href="CaseStudies/06_Cross_Review.md">교차 검토 사례</a><br><a href="Diagrams/README.md#diagram-04">도식 04</a></td>
</tr>
<tr>
<td nowrap><a href="https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/#systems">04 핵심 시스템</a></td>
<td nowrap>프로젝트 연동, AI 작업 배정,<br>검증과 인계, 공용 도구 관리</td>
<td nowrap><a href="Docs/04_Automation.md">Git 자동화</a><br><a href="Docs/05_Unity_Editor_Tools.md">공용 도구</a><br><a href="Docs/07_Project_Management.md">작업 인계</a><br><a href="Diagrams/README.md#diagram-07">도식 07</a></td>
</tr>
<tr>
<td nowrap><a href="https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/#problem-solving">05 개발과 문제 해결</a></td>
<td nowrap>기획 변경, 중복 배치,<br>작업 중단에 대한 시험 조건과 결과</td>
<td nowrap><a href="Docs/06_Validation.md">검증 기록</a><br><a href="CaseStudies/07_Resume.md">작업 복원</a><br><a href="Docs/08_Future_Roadmap.md">팀 확장 계획</a><br><a href="Diagrams/README.md#diagram-05">도식 05</a></td>
</tr>
<tr>
<td nowrap><a href="https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/#resources">06 교육 및 자료</a></td>
<td nowrap>OpenAI Academy<br>교육 과정과 수료 이력</td>
<td nowrap><a href="https://oaiacademy.credential.net/4f9a2788-a271-4d18-aa24-e113ba09553d">Codex Pathway 수료증</a></td>
</tr>
</tbody></table>

<p><br></p>

[AI 작업 요청](Diagrams/README.md#diagram-03) | [Unity 검사](Diagrams/README.md#diagram-06) | [공개 동기화](Diagrams/README.md#diagram-08) | [개발 환경별 운영](Diagrams/README.md#diagram-09) | [팀 확장 계획](Diagrams/README.md#diagram-10)

<p><br></p>

## 주요 검증 사례

<p><br></p>

<table width="100%">
<thead>
<tr>
<th width="335">검증 항목</th>
<th width="547">확인한 결과</th>
<th width="398">시험 조건과 근거</th>
</tr>
</thead>
<tbody><tr>
<td nowrap>기획 변경 후<br>이전 결과 처리</td>
<td nowrap>기획 재검토 시 구현과 검증이<br>함께 대기로 전환되고<br>이전 결과는 이력에 보존</td>
<td nowrap><a href="Docs/07_Project_Management.md">선행 조건 변경 시험</a></td>
</tr>
<tr>
<td nowrap>씬 배치 도구 재실행</td>
<td nowrap>첫 실행에서 프리팹 1개 배치,<br>재실행 시 추가 0개.<br>씬을 다시 열어도<br>조정한 위치와 참조 유지</td>
<td nowrap><a href="Docs/05_Unity_Editor_Tools.md">배포본과 개발본 비교</a></td>
</tr>
<tr>
<td nowrap>대화 중단 후 작업 복원</td>
<td nowrap>남은 QA를 확인하고<br>시험 결과를 기록한 뒤<br>인계가 착수 가능 상태로 전환</td>
<td nowrap><a href="CaseStudies/07_Resume.md">복원 전후 상태 비교</a></td>
</tr>
</tbody></table>

<p><br></p>

위 세 사례는 내부 시험 기록을 요약한 자료입니다. 기획 변경 사례는 격리 시험을 게임 제작 단계로 재구성했습니다. 회사와 팀의 협업 방식은 가상 자료로 확인한 범위와 향후 적용 계획을 구분했습니다.

<p><br></p>

## 햄포차에 적용한 사례

<p><br></p>

<table width="100%">
<thead>
<tr>
<th width="335">작업</th>
<th width="547">이 저장소의 사례</th>
<th width="398">햄포차 공개 자료</th>
</tr>
</thead>
<tbody><tr>
<td nowrap>작업 분담</td>
<td nowrap><a href="CaseStudies/01_Orders.md">손님 배치와 주문 수락 범위 조정</a></td>
<td nowrap><a href="https://github.com/mjoon31/ham-pocha/wiki/AI-Workflow">AI 작업 분담과 검수</a></td>
</tr>
<tr>
<td nowrap>GitHub Actions</td>
<td nowrap><a href="CaseStudies/02_Public_Sync.md">승인 파일 31개 비교</a></td>
<td nowrap><a href="https://github.com/mjoon31/ham-pocha/wiki/AI-Automation">공개 동기화 과정</a></td>
</tr>
<tr>
<td nowrap>Unity 에디터</td>
<td nowrap><a href="CaseStudies/03_Grid.md">격자 규칙 일괄 등록과 Undo</a></td>
<td nowrap><a href="https://github.com/mjoon31/ham-pocha/wiki/AI-Editor-Tools">에디터 도구</a><br><a href="https://github.com/mjoon31/ham-pocha/blob/main/Docs/Test/Logs/2026-11-21_grid-registration.md">격자 등록 시험 기록</a></td>
</tr>
<tr>
<td nowrap>Android 업데이트</td>
<td nowrap><a href="CaseStudies/04_Android.md">포차 실내 끼임 수정과 실기기 검수</a></td>
<td nowrap><a href="https://github.com/mjoon31/ham-pocha/blob/main/Docs/Test/Android_Test_Plan.md">기존 Android 테스트 계획</a></td>
</tr>
</tbody></table>

<p><br></p>

Android 테스트 계획은 검수 항목을 설명하는 참고 자료입니다. 업데이트 당시 직접 확인한 결과는 해당 사례에 따로 기록했습니다.

<p><br></p>

## 비공개 자료

<p><br></p>

핵심 기술과 프로젝트 정보를 보호하기 위해 다음 자료는 공개하지 않습니다.

<p><br></p>

- **자동화 코드** — 작업 배정, 검증, 인계를 실행하는 스크립트
- **프롬프트와 스킬 원본** — Codex 역할별 지시문과 작업 절차
- **내부 데이터 구조와 설정** — 작업 상태 저장 형식과 프로젝트 연동 설정
- **인증 정보와 비공개 자료** — 접근 키, 미공개 게임 기획서와 에셋
