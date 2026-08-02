# Delivery-Tool 서비스 — 디자인 핸드오프 패키지

외부(claude.ai)에서 만든 **Delivery-Tool** 서비스 UI/UX 설계를 사내 Android 앱(Kotlin/XML)에 얹기 위한 자료 모음입니다.
어제 만든 `ride_design_handoff`(Ride 서비스)와 **동일한 톤·토큰**을 공유하며, 이 폴더는 **Tool 서비스** 부분만 담습니다.

## 이렇게 쓰세요 (사내 Claude 기준)
1. `DELIVERY_TOOL_SPEC.md` — 화면·상태·흐름·인터랙션 전체 설계도. **먼저 읽기.**
2. `DATA_CONTRACT.md` — 서버에서 받아야 하는 데이터(정류장/Tool 목록/반납소 실시간 등)와 클라이언트 계산 항목.
3. `prototype/delivery_tool_flow.html` — **단독 실행되는 인터랙티브 프로토타입.** 브라우저로 열어 실제 동작·전환을 눈으로 보며 구현.
4. `INTERNAL_CLAUDE_PROMPT.md` — 사내 Claude에 그대로 붙여넣을 지시문.
5. `res/` — 바로 프로젝트에 넣을 수 있는 리소스/레이아웃 스캐폴딩.

## 폴더 구조
```
delivery_tool_handoff/
├─ README.md
├─ DELIVERY_TOOL_SPEC.md      # 화면/상태/흐름/인터랙션
├─ DATA_CONTRACT.md           # 서버 데이터 계약
├─ INTERNAL_CLAUDE_PROMPT.md  # 사내 Claude 프롬프트
├─ prototype/
│  └─ delivery_tool_flow.html # 단독 실행 인터랙티브 프로토타입
└─ res/
   ├─ values/  colors.xml · dimens.xml
   └─ layout/  activity_tool_select.xml · item_tool_card.xml
              · activity_tool_status.xml · activity_tool_map.xml
              · activity_tool_inuse.xml · view_tool_detail_sheet.xml
```

## 핵심 원칙 (Ride 패키지와 공유)
- **UI 레이어만 신규 작성** → 기존 로직/반출 이슈와 무관.
- **지도는 실제로 그리는 커스텀 뷰** — 지도 SDK가 아니라 자체 드로잉이며, **서버에서는 노드(정류장) 정보만** 받습니다. 프로토타입의 SVG 지도가 그 도식입니다.
- 디자인 톤: iOS 라이트 모드. 흰 배경, 옅은 구분선, 큰 둥근 모서리, 시스템 컬러. 삼성 One UI 대응은 `../ride_design_handoff/ANDROID_SAMSUNG_NOTES.md` 참조.
- 색·치수 토큰은 Ride와 동일(여기 `res/values`에 복제 포함).

## Ride 패키지와의 관계
- 헤더(서버명·설정·홈), 하단 시트, 지도 컨트롤, 드롭다운(검색·즐겨찾기·선택) 등 **공통 컴포넌트는 Ride 패키지와 동일**합니다.
- 색/치수/삼성 노트/모션 가이드는 `ride_design_handoff`의 것을 재사용하세요(중복 최소화를 위해 여기서는 Tool 전용만 추가).
