# 사내 Claude에 붙여넣을 프롬프트 (Delivery-Tool)

아래를 사내 코드에 접근 가능한 Claude에 그대로 전달하세요. 같은 폴더의 문서/프로토타입을 함께 첨부합니다.

---

```
우리 사내 Android 앱(Kotlin, XML View 시스템)에 Delivery-Tool 서비스 UI를 새로 얹으려고 해.
첨부: DELIVERY_TOOL_SPEC.md(설계도), DATA_CONTRACT.md(데이터 계약),
      prototype/delivery_tool_flow.html(단독 실행 인터랙티브 프로토타입),
      res/ (colors/dimens/layout 스캐폴딩).
프로토타입은 동작·비주얼 참고용이고, 우리 실제 코드 구조에 맞춰 구현해줘.

지켜야 할 원칙:
1. 기존 로직(ViewModel/Repository/네트워크/DI)은 최대한 건드리지 말고, UI 레이어(레이아웃/리소스/애니메이션)만 신규로 추가·수정해.
2. 지도는 SDK가 아니라 우리가 쓰던 방식대로 "커스텀 드로잉"이야. 서버에서는 노드(정류장) 정보만 받고, 경로/마커/크레이트/로봇/핀은 직접 그려. DATA_CONTRACT.md 참고.
3. 디자인 토큰(colors.xml/dimens.xml)을 먼저 프로젝트에 머지하고, 화면 레이아웃이 이 토큰을 참조하게 해. (Ride 패키지와 동일 토큰)
4. 문자열은 우리 strings.xml 컨벤션으로 추출, id는 우리 네이밍 규칙을 따라.

작업 순서:
(1) prototype/delivery_tool_flow.html 을 브라우저로 열어 전체 흐름과 인터랙션을 먼저 눈으로 확인해.
(2) colors/dimens 를 우리 리소스에 머지(충돌 시 기존값 우선 확인).
(3) 아래 화면부터 순서대로 구현하되, 각 화면을 기존 어느 Activity/Fragment에 넣을지 먼저 제안하고 우리 확인 후 진행:
    - Tool 선택(그리드 + 상태별 CTA)
    - Tool 사용 현황(지도/리스트 토글 + 필터 + 마커 탭 시 하단 상세 패널)
    - 배송지 선택 / 예약중(가지러) / 배송중 / 배송완료→수령 / 사용중 / 반납지 선택 / 반납 확인 / 완료
(4) 그리드=RecyclerView(Grid span3), 토글=MaterialButtonToggleGroup, 필터=ChipGroup,
    하단 시트=BottomSheetBehavior, 상세 패널/확인=BottomSheetDialog/MaterialAlertDialog.
(5) 상태 전환(예약중→배송중→배송완료 등)은 서버 push/polling으로 화면을 갱신. 프로토타입의 "다음 상태 미리보기"가 그 전환에 해당.
(6) 구현 후 각 화면 스크린샷/프리뷰로 SPEC과 대조.

먼저 우리 프로젝트의 화면 구조(관련 Activity/Fragment/네비게이션)를 스캔해서, 어디에 어떻게 붙일지 계획부터 제안해줘. 바로 코드 작성하지 말고 계획 먼저.
```

---

## 첨부 체크리스트
- [ ] `DELIVERY_TOOL_SPEC.md`
- [ ] `DATA_CONTRACT.md`
- [ ] `prototype/delivery_tool_flow.html`
- [ ] `res/values/colors.xml`, `dimens.xml`
- [ ] `res/layout/*` (activity_tool_select · item_tool_card · activity_tool_status · activity_tool_map · activity_tool_inuse · view_tool_detail_sheet)
- [ ] (공통) `../ride_design_handoff/ANDROID_SAMSUNG_NOTES.md`, `MOTION_GUIDE.md` — 삼성 One UI/모션 규칙
- [ ] 우리가 쓰는 커스텀 지도 뷰/드로잉 관련 기존 코드 위치
- [ ] Tool 요청/취소/수령/반납 API 스펙(실제 엔드포인트)
