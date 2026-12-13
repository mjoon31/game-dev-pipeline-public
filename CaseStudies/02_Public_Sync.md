# 승인 파일 공개 동기화

[포트폴리오 상세 페이지 | 핵심 시스템](https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/#systems)

햄포차 개발 저장소에서 공개를 승인한 파일만 GitHub Actions로 공개 저장소에 반영하는 방식입니다. 개발 기록은 한 곳에서 관리하고 공개할 때 원본의 작업 단위와 커밋 메시지를 유지합니다.

![승인한 파일만 공개 동기화 — 개발 기록을 한 곳에서 관리하고 공개 대상만 별도 저장소에 반영했습니다.](../Diagrams/08_Sync.png)

[도식 08 설명](../Diagrams/README.md#diagram-08) | [PNG](../Diagrams/08_Sync.png) | [SVG](../Diagrams/08_Sync.svg) | [Mermaid](../Diagrams/08_Sync.mmd)

## 공개 기준과 자동화

공개할 파일과 제외할 변경을 직접 정하고 초기 원격 권한 설정과 첫 푸시를 진행했습니다. Codex는 파일을 동기화하고 반영 결과를 비교하는 작업을 구현했습니다.

첫 실행 실패 후 권한 설정을 보완하고 다시 실행했습니다. 내부 자동화만 변경한 커밋은 공개 대상에서 제외했습니다.

## 검증 결과

공개 저장소의 개발 브랜치에 반영한 **승인 파일 31개**가 모두 비공개 내용을 가린 원본과 일치했습니다. 해당 회차에는 기본 브랜치 병합을 진행하지 않았습니다.

[햄포차 공개 동기화 작업 기록](https://github.com/mjoon31/ham-pocha/blob/main/Docs/Issue_Records/Records/IR-20261106-003_public-sync.md)

---

[개발 사례 전체 보기](../Wiki/Home.md) | 다음 사례 [프리팹 격자 일괄 등록](../CaseStudies/03_Grid.md)
