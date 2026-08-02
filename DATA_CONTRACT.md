# Delivery-Tool — 데이터 계약 (참고용 예시 스키마)

> 지도는 **커스텀 드로잉**이고, 서버에서는 **노드(정류장) 정보만** 받는 게 원칙입니다.
> 아래는 화면 구현에 필요한 데이터를 정리한 **예시 스키마**입니다. 실제 필드명/구조는 사내 API에 맞게 조정하세요.

## 1. 노드(정류장) 목록  — 지도 드로잉 기준
```json
{
  "nodes": [
    { "id": "n1", "name": "로비",    "x": 60,  "y": 95  },
    { "id": "n2", "name": "R&D동",   "x": 160, "y": 80  }
  ],
  "edges": [ ["n1","n2"], ["n2","n3"] ]   // 최단경로 계산용 간선(선택)
}
```
- `x,y`는 커스텀 지도 좌표계 기준. 실좌표를 쓸 경우 클라이언트에서 화면 좌표로 매핑.
- `edges`가 없으면 경로선은 생략하거나 서버가 경로 폴리라인을 직접 제공.

## 2. Tool 목록 (사용 현황/선택 그리드 공용)
```json
{
  "tools": [
    {
      "id": "tool-001",
      "name": "국소배기 a",
      "category": "국소배기",           // 국소배기 | 툴박스 | RF cal ...
      "status": "avail",               // avail|reserved|ready|inuse|returning
      "usedStartAt": "2026-08-02T12:00:00+09:00", // 사용중/예약 이후
      "locationNodeId": "n3",          // 현재 위치(지도 마커용, 선택)
      "isMine": false                  // 내가 요청/보유(예약중·수령대기 강조용)
    }
  ],
  "availableRobotCount": 3             // 요청 가능 로봇(AGV) 대수
}
```
- `isMine`은 **예약중·수령대기에서만** UI 강조에 사용(사용중부터는 미표시).
- 그리드 카드 CTA는 `status`로 결정(SPEC §2).

## 3. 반납소(반납 가능 장소) — 실시간
```json
{
  "returnStations": [
    { "nodeId": "n1", "available": true  },
    { "nodeId": "n3", "available": false }   // 다른 사용자가 사용 중 → 선택 불가
  ]
}
```
- 매번 바뀌므로 **반납지 화면 진입/새로고침 시 재조회**. `available=false`는 잠금 표시.

## 4. 액션(요청) API — 예시
| 액션 | 요청 | 성공 후 상태 |
|---|---|---|
| 배송 요청 | `POST /tools/{id}/deliver { destNodeId }` | reserved → (자동) ready |
| 요청 취소 | `POST /tools/{id}/cancel` | avail |
| 수령 확인 | `POST /tools/{id}/pickup` | inuse |
| 반납 요청 | `POST /tools/{id}/return { returnNodeId }` | returning (사용자 관여 종료) |

- 요청 전 검증: **요청은 1회 1개**, **availableRobotCount ≥ 1**.
- 상태 전환(reserved→delivering→arrived 등)은 서버 push/polling으로 수신 → 화면 갱신.

## 5. 클라이언트 계산 항목
- 노드 그래프 위 **최단경로**(Dijkstra) — 서버가 경로를 안 줄 때.
- 지도 팬/줌, 마커/핀/크레이트/로봇 드로잉.
- "내 Tool" 강조 범위 필터(reserved·ready).
