# 결과 분석 저장 구조 사양 (v1.0)

> 대상 화면: `[C-PRJ-06]` 결과 분석
> 작성일: 2026-09-23

---

## 1. 배경

`[C-PRJ-06]`은 완료된 검사를 불러와 **Gain·Gate·DGS Curve·Offset만 사후 조정**하는 화면이다. **TCG는 교정 시 적용값을 readonly로 표시**한다(§5-6). raw A-scan은 어떤 경우에도 변경되지 않으며, C-scan은 raw에서 게이트 구간을 집계해 매번 계산하는 파생물이다.

따라서 **수정본을 저장할 때 raw를 복사해서는 안 된다.** 복사하면 검사 1건마다 대용량 바이너리가 2배가 되고, 그렇게 만든 두 벌의 내용은 항상 동일하다.

---

## 2. 저장 대상 분리

| 대상 | 저장 위치 | 개수 | 쓰기 정책 |
|---|---|---|---|
| raw A-scan | `.bin` 파일 | **1** | **write-once** · 절대 재기록 금지 |
| 교정 설정값 `origin` | DB (JSON) | 1행 | 검사 완료 시 1회 생성 후 **불변** |
| 교정 설정값 `current` | DB (JSON) | 1행 | `[저장]`마다 **덮어씀** |
| C-scan | **저장 안 함** | 0 | raw + `current` 게이트로 매번 계산 |
| 마킹 목록 `markings[]` | DB (JSON 또는 테이블) | 검사당 N행 | 목록은 헤더 공통 `[저장]` 때 반영 · `status`는 자동화 장비 제어 페이지가 갱신 (§3-1) |

저장 경로 = `[C-SET-01]` 기본 설정의 `프로젝트 저장 경로`. DB에는 메타데이터·JSON·파일 경로만 두고 바이너리는 파일로 분리한다(BLOB 금지 — 프로젝트 저장 원칙).

### 2-1. raw A-scan의 진폭 기준 (★개발 확인 완료)

**raw는 수집 시점의 `Digital Gain`·`TCG`가 적용된 상태로 저장된다.** 미적용 원본을 따로 저장하지 않는다.

사후 조정은 다음 순서로 처리한다.

```
저장값  =  원신호 × 10^((Digital Gain + TCG(t)) / 20)
복원    =  저장값 ÷ 10^((적용 Digital Gain + 적용 TCG(t)) / 20)     ← origin 설정값으로 역산
표시    =  복원값 × 10^((새 Digital Gain + 새 TCG(t)) / 20)
```

> **TCG는 사후 변경하지 않으므로 `새 TCG(t)` = `적용 TCG(t)`** — 실질 조정 대상은 `Digital Gain`뿐이다. 식은 TCG 항을 남겨 둔 일반형이다.

dB 가감은 선형 연산이고 적용값이 `origin`에 남아 있으므로 **가역**이다. 그래서 "적용 상태로 저장"과 "사후 조정 가능"이 양립한다.

**예외 — 포화 구간은 비가역.** 100 %로 clip된 샘플은 잘린 정보가 없어 역산해도 복원되지 않는다. 사후 감도 조정은 **어둡게 → 밝게 방향만 신뢰 가능**하다(§5-3).

**DGS의 `Transfer Corr.` · `Ampl Corr.`는 raw에 적용하지 않는다** — 장비로 보내지 않고 곡선 · ERS 평가 때만 쓴다(개발 확인 2026-12-08). 따라서 위 저장 · 복원식에 DGS 분기는 필요 없다.

`Analog Gain`은 디지털화 이전의 수신단 증폭이며 **수신단 장비 설정 기록**이다. 표시 효과가 `Digital Gain`과 동일해 중복 컨트롤이 되므로 `[C-PRJ-06]`에서 **readonly**로 노출한다.

---

## 3. 설정값 세트 구성

채널별로 아래를 담는다.

```json
{
  "setType": "origin",            // origin | current
  "channels": [
    {
      "channelId": "CH 02",
      "probeId": "PRB-0007",       // §3-0 · 같은 CH를 다른 홀더 탐촉자가 공유하므로 탐촉자 식별은 probeId
      "holderId": "H-01",
      "gain": { "digitalDb": 12.0, "analogDb": 20.0, "type": "reference" },   // type = 게인 종류 · reference = 기준 게인 · scan = 검색 게인([C-RPT-02] 동결 항목)
      "selectedGate": "A",         // 채널 1 : 게이트 1
      "gate": { "startUs": 12.3, "widthUs": 5.0, "thresholdPct": 26, "mode": "Amp" },
      "tcgPoints": [ { "tofUs": 20, "gainDb": 5 } ]
    },
    {
      "channelId": "CH 03",
      "probeId": "PRB-0008",
      "holderId": "H-01",
      "gain": { "digitalDb": 14.0, "analogDb": 20.0, "type": "scan" },
      "selectedGate": "A",
      "gate": { "startUs": 12.3, "widthUs": 5.0, "thresholdPct": 26, "mode": "Amp" },
      "dgs": {
        "curveMm": 3.00, "offsetsDb": [ -6.0, 6.0 ],            // current에서 바뀔 수 있는 2개
        "frequencyMHz": 5.0, "elementShape": "rectangle", "elementDiameterMm": null, "elementWidthMm": 9.6, "elementHeightMm": 9.6, "delayVelocityMps": 2500,   // 승계 3종 · 탐촉자 레벨 필드명 그대로 · 진동자 = 원형 직경 / 사각형 가로·세로
        "refType": "FBH", "refSizeMm": 3.0,
        "record": { "gate": "A", "soundPathMm": 100.0, "gainDb": 32.0, "recordedAt": "2026-12-10T13:31:00" },  // 기준점 3종 + 기록 일시(recordedAt · 없는 이전 데이터 = 일시 미표시)
        "refAttenDbPerM": 0.0, "amplCorrectDb": 0.0, "testAttenDbPerM": 0.0, "transferCorrDb": 0.0,
        "refIsTestObjectBackwall": false                                           // 값 정의 · 이전 데이터 읽기 규칙 = Probe_Registration_Spec §4
      }
    }
  ]
}
```

- **`tcgPoints`와 `dgs`는 채널의 보정 방식에 따라 둘 중 하나만 채운다** — 위 예시의 `CH 02`는 TCG 채널, `CH 03`은 DGS 채널이다. 한 채널에 둘을 함께 두지 않는다. 방식은 채널 단위로 고정되며 `current`에서 바뀌지 않는다(§5-4).
- **`current.dgs`는 `curveMm`·`offsetsDb`만 다를 수 있고 나머지 필드는 `origin.dgs`와 항상 같다**(§5-5). 승계 3종은 탐촉자 레벨 필드명 그대로(`frequencyMHz`·`elementShape`·`elementDiameterMm`·`elementWidthMm`·`elementHeightMm`·`delayVelocityMps` — `CalibrationHistoryEntry.probeSnapshot`과 동일), 나머지는 `Probe_Registration_Spec` §4 `sensitivity.dgs`와 동일.
- `dgs.offsetsDb`는 **행 순서를 그대로 보존**한다. 최대 4행이며 빈 배열이면 보조 곡선 없음.
- **`origin`에는 DGS 패널 전 항목을 함께 보관한다** — 승계 3종(`XTAL Frequency`·`EFF. Diameter`·`Delay Velocity`) · `Ref Type` · `Ref Size` · 보정값 4종 · **기준점 3종**(기준 게이트 · 기준 음로 · 기준 Gain). `[C-PRJ-06]`의 `교정 시점 값 ⓘ` 접이식이 이 값을 읽기 전용으로 표시하므로, 교정 세션 참조만으로는 부족하다.

- `SW` 게인은 화면에서 제외되었으므로 저장하지 않는다.
- **읽기 전용 교정값**(음속 · 영점(Zero/Delay) · 굴절각 · 보정 방식 TCG/DGS)은 교정 세션에서 승계하며 이 화면의 변경 대상이 아니다. 세트에는 **참조(교정 세션 ID)** 로만 둔다.
- 게이트 `Mode`는 검사 시점 설정을 그대로 사용한다(사후 변경 불가).

---

### 3-0. 탐촉자·홀더 식별자 동결 — 채널 공유 대응

홀더는 여러 개 등록되고 **홀더를 바꿔 달면 같은 데이터 수집 장비 채널 번호에 다시 꽂힌다**(`[C-SET-02]` 데이터 수집 장비-홀더 설정 `탐촉자 구성` 탭의 자리별 배선 · 같은 탐촉자도 홀더마다 CH가 다를 수 있음). 따라서 **`channelId`(CH 번호)만으로는 탐촉자를 식별할 수 없다.**

- **검사 메타**에 `holderId` · `probeMap[]`(`channelId` ↔ `probeId` · 기록 당시 탐촉자 표시명 · 홀더명)을 저장한다. 매핑 확정 시점 = `[C-PRJ-03]` ▶ 측정 준비 시점의 **검사 대상 홀더**(`[C-SET-05]` 배치 기준). 이후 배치·홀더·탐촉자 설정이 바뀌어도 이 값은 바꾸지 않는다.
- 위 `channels[]` 항목과 §3-1 `markings[].channel`·교정 세션 참조에도 `probeId`를 함께 둔다(`channelId`는 표시·수신 경로용으로 유지). **캡처는 채널 여러 개를 담으므로 포함 채널마다** `probeId`를 둔다(§6 `captures[].channels[]`).
- **교정값 보관 키 = `probeId`** — `[C-PRJ-05]` 측정 및 교정-사이드바의 저장·보존 단위는 탐촉자별. 같은 채널의 다른 홀더 탐촉자 교정값과 섞이지 않는다.
- **보고서 발행 이력 레코드**(`[C-RPT-03]`)에도 포함 캡처의 모재 · 데이터 수집 장비와 **포함 캡처들의 채널 전부**의 `holderId` · `probeId` · 기록 당시 표시명을 함께 저장한다 — 이력 필터(삭제된 항목 포함)의 키 · 탐촉자 필터는 캡처 포함 채널 중 하나라도 일치하면 표시 · '채널 수' = 보고서에 든 캡처들의 (장비 · 탐촉자 · 수신 CH) 고유 조합 수.
- **표시명은 기록 당시 스냅샷을 보여 준다** — 교정 이력 · 알림 · 캡처 · 보고서(`Report_Export_Spec`)는 현재 표시명으로 다시 그리지 않는다.

### 3-1. 마킹 목록 `markings[]` — `[C-PRJ-06]` 결과 분석-사이드바(마킹)

검사에 귀속된 **별도 레코드**. 교정 설정값 세트(`origin`·`current`)에 넣지 않는다.
**쓰는 쪽이 둘이다** — 결과 분석은 목록(추가·마킹 사유·삭제)을, **자동화 장비 제어 페이지(기획 전)는 `status`·`failReason`만** 쓴다.

```jsonc
{
  "no": 3,                         // 화면 표시 M-03 · 검사 단위 연번 · 저장된 번호는 삭제해도 재사용 안 함 (검사 메타 nextMarkingNo)
  "rect": { "x1": 1200, "y1": 340, "x2": 1260, "y2": 395 },  // mm · 모재 전체 기준 · 정수 · 추가 시점에 확정
  "channel": "CH 02",
  "probeId": "PRB-0007",          // §3-0 · 표시는 검사 메타 probeMap의 기록 당시 표시명
  "depthMm": 18.4,                 // 마킹 채널의 선택 게이트 피크 중 영역 안 최대값 · 동률이면 더 얕은 지점 · 피크 없으면 추가 불가
  "echoPct": 86.0,                 // %FSH · 같은 지점
  "frozen": {                      // 추가 시점 그 채널의 설정값 (미저장 상태였어도 그 값)
    "gainDigitalDb": 42.0, "gainAnalogDb": 20.0,
    "gate": { "name": "Gate A", "startUs": 5.2, "widthUs": 3.0, "thresholdPct": 50 }
  },
  "reason": "...",                 // 마킹 사유 · 필수 · 최대 100자 · status = pending일 때만 수정
  "status": "pending",             // pending | running | done | failed — 자동화 장비 제어 페이지가 씀 · 결과 분석은 읽기만
  "failReason": null,              // failed일 때 툴팁 문구 (문구 목록은 [검토 필요] — 로봇 회신 형식 확정 후)
  "createdAt": "2026-11-06T14:02:11.000"
}
```

| 규칙 | 내용 |
|---|---|
| 저장 시점 | 결과 분석의 추가·마킹 사유·삭제는 **헤더 공통 `[저장]` 때만** DB에 반영 (교정 값 변경과 한 번에) · 그 전에는 화면 상태 |
| 행 식별 | **`inspection_id` + `no`** — 번호는 검사 단위 연번이라 `no`만으로는 유일하지 않음 · 테이블·JSON 어느 형태로 저장해도 모든 조건부 작업은 이 두 값으로 행을 특정 |
| 번호 카운터 | **검사 메타 레코드**의 `nextMarkingNo`(정수 · 초기 1) · 행 목록 최대값으로 계산하지 않음 · `[저장]` 때 행 INSERT와 **한 트랜잭션**으로 확정 |
| 필수값 | `reason`이 빈 `pending` 행이 있으면 저장 전체 거부 |
| 삭제 | `pending`만 · 그 외 상태는 삭제 불가 (모재에 표시가 있거나 있을 수 있음) |
| 수정 | `reason`만 · `pending`일 때만 · 나머지 필드 불변 |
| 동시 변경 | `[저장]` 트랜잭션 **안에서** 조건부로 처리 — 삭제 = `DELETE … WHERE inspection_id = ? AND no = ? AND status = 'pending'` · 사유 수정 = `UPDATE … SET reason = ? WHERE inspection_id = ? AND no = ? AND status = 'pending'` · 영향 0행 = 이미 시작된 건 → 그 건만 제외하고 번호를 화면에 알림 · 나머지 변경은 같은 트랜잭션으로 확정 |
| 시작과 저장의 경합 | 자동화 장비 제어 페이지의 시작도 조건부(`UPDATE … SET status = 'running' WHERE inspection_id = ? AND no = ? AND status = 'pending'`) · 같은 행은 **먼저 커밋된 쪽 우선** — 결과 분석의 삭제가 먼저면 그 건은 시작되지 않음(행 없음) / 시작이 먼저면 결과 분석의 삭제·수정이 0행으로 제외됨 |
| 상태 반영 | 자동화 장비 제어 페이지가 `status`·`failReason`을 갱신하면 결과 분석 화면에 즉시 반영 |
| 저장 전 변경과 겹침 | 화면에서 삭제했거나 `reason`을 고치던 행의 `status`가 `pending`이 아니게 되면 **즉시** 화면을 DB 값으로 되돌림(카드 다시 표시 · 사유 복원 · readonly) + 토스트 · **토스트는 그 행에 저장하지 않은 변경이 남아 있을 때만** |
| 저장 시 제외된 행의 화면 | `[저장]`에서 0행으로 제외된 행은 번호 팝업과 함께 **그 자리에서** 화면을 DB 값으로 되돌림 → 이후 같은 행의 상태 알림은 배지만 갱신 · 토스트 없음(중복 방지) |
| 알림 1회 원칙 | 같은 행에 대한 알림(토스트·저장 팝업)은 **먼저 도착한 쪽 한 번만** — 저장 중 상태 알림이 먼저 와서 토스트로 처리된 행은 저장 결과의 번호 팝업에서 제외 · 팝업 대상이 모두 이미 처리됐으면 팝업 생략 |
| 검사 삭제(`[🗑]`) | `running` 행이 있으면 거부 · 그 외에는 마킹 행도 함께 삭제(자동화 장비 제어 목록에서도 제거) |
| 판정 필드 | 유형·등급·합격 여부 **없음** — 판정은 웹 책임 |

- 실행 순서·실행 조건·재시작 복구·표시 확인 등 **실행 쪽 규칙은 자동화 장비 제어 페이지 기획 때 이 절에 추가**한다.

### 3-2. 검사 데이터 내보내기 파일 — `[C-PRJ-06]` 결과 분석-파형 영역 [내보내기]

오프라인 현장에서 검사 데이터를 Cloud 웹에 직접 업로드하기 위한 **검사 1건 = 파일 1개** 묶음. 확장자·압축 방식은 개발팀 결정.

| 포함 | 내용 |
|---|---|
| raw A-scan | `.bin` 원본 그대로 |
| 교정 설정값 | `origin`·`current` 2세트 |
| 수정 정보 | 수정자·수정 일시·수정 사유 |
| 측정값 | 검사에 귀속된 측정 전부 |
| 마킹 목록 | `markings[]` 전 필드 · `status`는 내보내는 시점 값 |
| 검사 정보 | 모재 · 데이터 수집 장비 · 탐촉자 · 교정 이력 |

- **저장된 상태만** 내보냄 — 화면에 저장하지 않은 변경이 있으면 결과 분석이 공통 `[저장]`을 먼저 실행하고, 저장이 성공한 경우에만 내보냄. 저장 중 이미 시작된 마킹 행이 제외되면 번호 팝업 확인 후 자동으로 이어서 내보냄 · 알림 1회 원칙으로 팝업이 생략되면 저장 성공 직후 바로 내보냄.
- **스냅샷 시점** = 내보내기를 시작한 순간 — 모든 포함 데이터를 그 시점에 한 번에 읽어 고정(일관된 읽기) · 진행 중 자동화 장비 제어 페이지가 바꾼 `status`·`failReason`은 파일에 넣지 않음.
- 진행 중에는 프로그램 창 전체 조작 불가(메뉴바·문서 탭 포함).
- 파일 구조·버전·검증·Cloud 수신 계약 = **개발 확인 대기**(Notion 개발팀 논의).
- 내보내기는 DB·파일을 바꾸지 않음(읽기 전용) · 쓰기 실패 시 덜 쓰인 파일을 남기지 않음.
- 인터넷·연동 환경의 Cloud 직접 전송은 `[C-SET-01]` 모니터링 서버 설정 기획 시 정의.

## 4. 트리거별 처리

| 트리거 | DB | 파일 |
|---|---|---|
| 검사 완료(`[C-PRJ-03]`) | `origin` 생성 · `current` = `origin` 복제 | `.bin` 생성 |
| `[저장]` — 교정 값 변경 | `current` 덮어쓰기 + 수정 정보(수정자·수정 일시·수정 사유) 갱신 | 변화 없음 |
| `[↻]` 초기화 | **없음** — 화면 상태만 `origin` 값으로 되돌림 | 없음 |
| `[↻]` → `[저장]` | `current` = `origin` 값으로 덮어씀 · 수정 정보는 **갱신** | 없음 |
| `[🗑]` 삭제 | `origin`·`current`·메타·`markings[]` 삭제 | `.bin` 삭제 |
| `[저장]` — 마킹만 변경 | `markings[]` INSERT·UPDATE(`reason`)·DELETE + 검사 메타 `nextMarkingNo`를 한 트랜잭션으로 · 수정 정보 모달 없음 · `origin`·`current`·수정 정보 **변화 없음** | 없음 |
| `[저장]` — 교정 + 마킹 | 위 두 행을 **한 트랜잭션**으로 처리(둘 다 성공 또는 둘 다 롤백) · 수정 정보 갱신 · 실패 시 화면 입력값·수정 정보 입력값 유지 · 이미 시작된 마킹 행은 트랜잭션 안의 조건부 처리로 제외(실패 아님) | 없음 |
| 자동화 장비 제어 상태 회신 | `markings[].status`·`failReason`만 갱신 | 없음 |

`[↻]`는 **전 채널 일괄**이며 클릭 시 확인 팝업을 띄운다. 저장하지 않고 화면을 벗어나면 `current`는 직전 상태 그대로 유지된다.

---

## 5. 불변 규칙

1. **`origin`은 write-once** — 어떤 경로로도 갱신하지 않는다. 이 규칙이 깨지면 `[↻]`가 복귀할 기준이 사라진다.
2. **중간 버전 미보관** — `current`는 항상 1행이며 n번 저장해도 누적하지 않는다.
3. **raw 불변** — 사후 조정은 설정값만 바꾼다. 수집 시 100 %로 포화된 픽셀은 raw에 이미 잘려 저장되므로 dB를 올려도 복구되지 않는다.
4. **보정 방식(TCG/DGS) 전환 금지** — `origin`의 방식을 `current`에서 바꾸지 않는다. DGS 기준 에코는 시편에 탐촉자를 대는 물리 작업이라 사후 기록이 불가능하고, TCG 포인트는 시편 기준 반사체 실측이 필요한데 raw에는 모재 파형만 있다. 방식은 **채널 단위**로 저장한다.
5. **DGS 채널의 `current` 변경 범위** — **DGS 패널 항목 중에서는** `DGS Curve`·`Offset`만 바꿀 수 있고, 나머지 DGS 패널 항목은 `origin` 값을 읽기 전용으로 노출한다.
   - **채널 공통 항목인 `Digital` Gain·Gate는 이 제한의 대상이 아니다** — DGS 채널에서도 조정 가능하다. 곡선이 **기준 Gain과의 차 Δ만큼 평행 이동**해 ERS 평가가 유지된다.
   - `Analog` Gain은 방식과 무관하게 readonly(수신단 장비 설정 기록).
6. **TCG 포인트 변경 금지** — `current.tcgPoints`는 항상 `origin.tcgPoints`와 같다. 자동 산출·수동 편집 모두 없음. TCG의 기준은 시편 기준 반사체인데 raw에는 모재 파형만 있어 사후 산출 근거가 없고, 모재 에코로 다시 맞추면 감쇠 구간이 정상으로 평탄화될 수 있다.

---

## 6. 다른 사양과의 경계

**`[C-RPT-02]` 캡처 동결값은 별개 스냅샷**이다. 마킹 목록(§3-1)과도 서로 참조하지 않는다 — 캡처 이미지에 마킹 오버레이를 넣지 않는다. 캡처 레코드에 **참조가 아니라 값으로 복사**해 저장한다 — `current`가 이후 변경되어도 캡처는 불변이어야 한다. 화면 정본 = Notion `[C-RPT-02]` 검사 결과 보고서(`Report_Export_Spec`은 고정형 A-scan 채널 보고서 사양이라 이 캡처와 무관). 캡처 정본 = Notion `[C-RPT-02]` 검사 결과 보고서 · 명칭 · 표기 정본 = Notion `[공통] 명칭·표기 규칙`.

**캡처 단위** = 캡처 순간 그 창에 표시된 **(채널, 게이트) 조합 전부**(겹쳐 그리기 포함 · `[C-PRJ-03]` · `[C-PRJ-06]` 공통). 채널 단위 값은 채널마다 1세트, 게이트 값은 (채널, 게이트)마다 1세트를 동결한다.

```jsonc
{
  "captureId": "CAP-0012",
  "inspectionId": "INS-0003",      // 검사 1건 = 홀더 1 = 장비 1대 · 모재·장비는 검사 메타 기준
  "capturedAt": "2026-11-26T10:12:03.000",
  "defectRatioPct": 0.42,          // 캡처 순간 산출 · 발행 후 불변 (아래 표)
  "palette": {                     // 캡처 시점 C-scan 컬러 팔레트 · 값 복사 · 이후 불변 (정의 = [C-SET-01] 프로그램 설정)
    "name": "진폭",
    "colors": ["#FFFFFF", "...", "#8C031D"],   // 256칸 · 0% → 100% · 인덱스 = round-half-up(진폭% × 255 ÷ 100) · 100% 초과 = 255
    "noData": "#DFE4ED",           // 미검사 · 사선 빗금은 렌더 규칙(색만 저장)
    "noDetection": "#FFFFFF"       // 미검출 = 게이트 구간에 게이트 Threshold를 넘은 신호 없음
  },
  "displayFilter": {               // 캡처 시점 결과 분석 표시 필터 · 값 복사 · 표시 정보(동결 7종과 별개) · 이 기능 이전 캡처 = 필드 없음
    "autoDetect": true,            // 결함 자동 식별 ON/OFF
    "ampRange": [0, 50],           // 결함 기준 하한·상한 · autoDetect=false면 null
    "areaRange": [20, 100],        // 결함 면적 하한·상한(%) · 상한 최댓값 = 화면 표기 `전체`(제한 없음) · % 분모 = 개발 확인 · autoDetect=false면 null
    "recordLevelFilter": true,     // 기록 기준 초과 필터 ON/OFF
    "recordLevelLabel": "임계값 초과만" // 캡처 당시 결과 분석 헤더 라벨 그대로(검사 구성 기준 — 캡처 channels[]만으로는 복원 불가) · `임계값 초과만` / `DGS Curve 초과만` / `기록 기준 초과만` · recordLevelFilter=false면 null([C-PRJ-03] 종합 결과 캡처 포함)
  },
  "channels": [                    // 캡처에 포함된 채널 전부 · 표시 순번 오름차순 · 1개도 유효
    {
      "channelId": "CH 02",
      "probeId": "PRB-0007",       // §3-0 · 채널마다
      "holderId": "H-01",          // 고정형 = null
      "probeName": "상단-1",        // 기록 당시 탐촉자 표시명
      "holderName": "Holder-01",   // 기록 당시 홀더명 · 고정형 = null
      "calibrationSessionId": "CAL-0041",
      "gain": { "digitalDb": 42.0, "analogDb": 20.0, "type": "scan" },   // type = 게인 종류(reference = 기준 게인 · scan = 검색 게인) · §3 current 값 복사
      "tcgPoints": [ { "tofUs": 20, "gainDb": 5 } ],                    // §3과 같음 · tcgPoints / dgs 중 하나만
      "velocityMps": 3230,
      "probeDelayUs": 1.25,
      "refractionAngleDeg": 45.0,
      "gates": [                   // 이 채널에서 표시된 게이트마다 1세트
        { "gate": "A", "startUs": 12.3, "widthUs": 5.0, "thresholdPct": 26, "mode": "Amp" }
      ]
    },
    {
      "channelId": "CH 03",
      "probeId": "PRB-0008",
      "holderId": "H-01",
      "probeName": "상단-2",
      "holderName": "Holder-01",
      "calibrationSessionId": "CAL-0042",
      "gain": { "digitalDb": 44.0, "analogDb": 20.0, "type": "scan" },
      "dgs": { /* §3 dgs 구조 그대로 */ },
      "velocityMps": 3230,
      "probeDelayUs": 1.30,
      "refractionAngleDeg": 60.0,
      "gates": [
        { "gate": "A", "startUs": 12.3, "widthUs": 5.0, "thresholdPct": 26, "mode": "Amp" },
        { "gate": "B", "startUs": 20.0, "widthUs": 4.0, "thresholdPct": 30, "mode": "Amp" }
      ]
    }
  ]
}
```

| 항목 | 규칙 |
|---|---|
| 채널 단위 동결 6종 | 교정 세션 ID · Gain(Digital · Analog · 게인 종류) · TCG/DGS · 음속 · Probe Delay · 굴절각θ — `channels[]` 항목마다 |
| 게이트 동결 | Start · Width · Threshold · Mode — `channels[].gates[]` 항목마다 |
| 식별·표기 | 채널마다 `probeId` · `holderId` · `channelId` · 기록 당시 표시명(이름 변경·삭제 뒤에도 불변) |
| 결함 비율 | 분자 = 포함 채널 각각의 **그 채널 게이트 초과 영역의 합집합 면적**(여러 탐촉자가 같은 영역을 봐도 중복 합산 안 함 · 결함 표시 필터는 비율에 영향 없음) · 분모 = 모재 전체 면적 · `[C-PRJ-06]` 헤더와 같은 수식(표시 채널 기준) |
| 순번 | 스캔형 = 홀더명 → CH 번호 · 고정형 = 표시명 → CH 번호 오름차순 |
| 발행 팝업 표시 | 선택 목록 = 모재 · 데이터 수집 장비 · 홀더 · 연결 채널(캡처에 저장된 기록 당시 표시명) · Gain 미표시 — Gain은 채널 단위 동결 6종으로 보고서 본문에만 기재 · 정본 = `[C-RPT-02]` |
| 기존 캡처 | 채널 1개로 만든 캡처 = `channels[]` 1개짜리 캡처로 그대로 유효 |
| 표시 정보(팔레트) | `palette` — 캡처마다 1개 · 동결 7종과 별개(교정값 아님) · 이름만이 아니라 **이름 + 256색 + 상태 색 2개를 모두 값으로 복사**(내장 색이 나중에 바뀌어도 과거 캡처 재현 · 보고서·범례의 팔레트 이름도 캡처 시점 값) · 캡처 이미지·카드 썸네일·캡처 상세 모달(3D 포함)·보고서 컬러바 렌더 기준 · `palette` 없는 기존 캡처 = 개발 확인 |
| 표시 정보(표시 필터) | `displayFilter` — 캡처마다 1개 · 동결 7종과 별개(교정값 아님) · 새 캡처는 항상 객체 저장(`[C-PRJ-06]` = 캡처 시점 값 · `[C-PRJ-03]` 종합 결과 = `autoDetect: false` · `recordLevelFilter: false` · `recordLevelLabel: null`) · `recordLevelLabel`은 `recordLevelFilter: true`일 때만 문자열 · 흐림 · 결함 영역 사각형은 캡처 이미지에 포함되어 저장(재렌더 아님) · 필드 없음 = 이 기능 이전 캡처(화면 표시 `-`) · `미적용` · `-` · `전체`는 화면 문자열(저장값 아님) · 표기 정본 = `[C-RPT-02]` 캡처 상세 식별 정보 3행 |

---

## 7. 미해결 / 후속

- **수정 이력 N건 보관 여부** — 현재 1건(마지막 저장분)만 유지. 누적 시 `[이 시점으로 되돌리기]` 제공 가능하나 화면·스키마 확장 필요
- `origin`과 `current`가 동일해졌을 때 ⓘ 수정 정보 배지 표시 정책 — 화면설계서는 **유지**(되돌린 것도 수정 행위로 기록)
- 파일 보존 기간·프로젝트(.erut) 귀속 여부 — 개발팀 지정 설계에 따름

---

## 변경 이력

| 버전 | 일자 | 내용 |
|---|---|---|
| 1.0 | 2026-09-23 | 최초 작성 — raw 1벌 불변 + 설정값 2세트 구조 확정 |
| 1.0 | 2026-11-06 | §3-1 마킹 목록 `markings[]` 추가 |
| 1.0 | 2026-11-10 | §3-1 재작성 — 실행을 자동화 장비 제어 페이지로 분리 · 공통 `[저장]` · `reason` 필수 · 삭제 `pending`만 |
| 1.0 | 2026-11-26 | §3-0 · §6 캡처 단위 — 캡처 1장 = (채널, 게이트) 조합 전부 · 채널별 식별자·동결값 · 결함 비율 합집합 면적 · 발행 이력 채널 수 (`[공통] 탐촉자 표기 규칙`) |
| 1.0 | 2026-11-26 | §6 캡처 레코드 `palette` 추가 — C-scan 컬러 팔레트 값 복사(256색 + 미검사·미검출 색) |
| 1.0 | 2026-11-27 | Flow v2 1묶음 — §3-0 채널 공유 근거 출처 = `[C-SET-02]` 홀더 설정 `탐촉자 구성` 탭 자리별 배선 · 채널별 탐촉자 SN 회신 미확정 문장 삭제(장비는 탐촉자 SN을 모름) · §6 표기 정본 문서명 `[공통] 명칭·표기 규칙` |
| 1.0 | 2026-12-08 | §6 캡처 레코드 `displayFilter` 추가 — 결과 분석 결함 표시 필터(기준 밖 흐림) 값 · 헤더 라벨 스냅샷 `recordLevelLabel` |
| 1.0 | 2026-12-08 | §2-1 DGS `Transfer Corr.` · `Ampl Corr.` = raw 미적용(평가 때만) 명시 · §3 `dgs.refIsTestObjectBackwall` 추가 |
| 1.0 | 2026-12-10 | §3 DGS `record`에 `recordedAt`(기준점 기록 일시) 추가 — [C-PRJ-05] ④ `[기록]` 분리 |
