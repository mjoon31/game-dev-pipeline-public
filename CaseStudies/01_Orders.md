# 손님 배치와 주문 수락 범위 조정

[포트폴리오 상세 페이지 | 담당 작업](https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/#contributions)

햄포차의 실내 손님 배치와 주문 수락 범위를 각각 조정한 사례입니다. 손님이 화면에 보이는 위치와 플레이어가 주문을 받을 수 있는 거리를 별도로 설정했습니다.

![Codex 작업 요청과 검수 — 손님이 보이는 위치와 주문을 받는 범위를 각각 확인했습니다.](../Diagrams/03_Request.png)

[도식 03 설명](../Diagrams/README.md#diagram-03) | [PNG](../Diagrams/03_Request.png) | [SVG](../Diagrams/03_Request.svg) | [Mermaid](../Diagrams/03_Request.mmd)

[관련 양식 및 작성 예시 | 작업 요청서](../Templates/Task_Request.md)

## 배치와 주문 판정

화면 왼쪽 손님이 절반 이상 보이도록 배치 기준을 정했습니다. 주문 수락 범위는 좌우 폭을 유지하고 통로 방향으로만 넓혔습니다.

Codex는 손님 세 명의 정차 지점과 간격을 조정하고, 손님 모델과 별개로 주문 수락 거리를 수정했습니다.

## 검증 결과

C# 컴파일, 화면에 투영된 손님 위치, 주문 수락 범위 안팎의 판정 검사를 통과했습니다. 해당 회차에서는 플레이 모드 실행, Android 실기기 조작감, 개발자의 최종 승인 여부를 확인하지 못했습니다.

[햄포차 영업 개선 기록에서 손님 배치 변경 보기](https://github.com/mjoon31/ham-pocha/blob/main/Docs/Issue_Records/Records/IR-20261117-004_business-rework.md)

---

[개발 사례 전체 보기](../Wiki/Home.md) | 다음 사례 [승인 파일 공개 동기화](../CaseStudies/02_Public_Sync.md)
