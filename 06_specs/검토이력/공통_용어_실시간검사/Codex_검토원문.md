# Codex 검토 원문 — 명칭 치환 (2026-12-18)

## 요청
```
[역할] ERUT Codex 검토 워커 — AGENTS.md · 읽기 전용 · 반영 후 재검토 1회
[건] [C-PRJ-03] 화면 · 메뉴 명칭 '종합 결과' → '실시간 검사' 전역 치환(사용자 지시 · Figma · 개발 선반영 · 12-18 승인). 치환 목록 = scratchpad/종합결과_치환목록.md(/private/tmp/claude-501/-Users-erounsoft-Desktop----------ERUT/0d4157e0-7d0f-4859-a8f7-0d9beeabaee0/scratchpad/).
[승인 규칙] ① 기본 치환(조사 그대로) ② [C-PRJ-03] 없이 이름만 쓴 문장 중 검사 1건과 헷갈리는 곳 = '실시간 검사 화면' ③ 화면 노출 문구 5종도 치환 ④ 도움말 Ⅲ-2 제목 · 소개문('수집 중인 스캔 결과를…') · 절 참조 · 캡처 출처 태그 ⑤ 과거 기록(확정 MD 본문 · 06_specs/draft · 검토이력 · 05_codex-reports · 도움말 v1.0 · 날짜 박힌 감사 문서 · 확정목록 과거 행 · Figma_수정목록 완료 항목) = 유지 ⑥ 상태 · Figma 반영 체크 유지.
[반영] Notion 화면설계서 23문서 89곳 + [C-PRJ-03] 문서 제목 · 도움말 v2.0 29곳(+ 도움말 helper 규칙으로 '~ 화면' 3곳) · 로컬 = ERUT_인수인계서_Codex.md · 03_dev_handoff/Result_Analysis_Storage_Spec_v1.0.md · 06_specs/Figma_수정목록.md(미반영 항목만) · 06_specs/고정형_기획_필요사항.md · 02_design-system(kit.css 주석 · Color guide) · .claude/skills/notion/SKILL.md.
[확인] 1) Notion 전체 검색 '종합 결과' · '종합결과' 잔존(과거 기록 제외) 2) 로컬 grep 잔존(위 ⑤ 제외) 3) 치환으로 생긴 어색한 문장 · '검사' 중의성(검사 1건 vs 화면) — 특히 개발팀 논의 · 결과 분석 · 메뉴바 4) 문서 제목 변경으로 다른 문서의 문서명 인용(텍스트 '\[C-PRJ-03\] 종합 결과')이 남았는가 · 페이지 멘션 정상 5) CLAUDE.md · AGENTS.md · .claude/rules · 인수인계서의 화면 목록 · 흐름 서술과 새 명칭 일치.
[제외] 이 사이에 진행 중인 '삭제 불가' 알럿 문구 반영(별건).
[형식] blocking / should-fix / nit · 없으면 '새 발견 없음'. 쓰기 금지. worker_done 본문 = 보고 전문.
```
## 보고
```
msg_a747fb678c51 worker_done from structworker_b8e4cd30-5de3-4794-b400-e855aa5bfed6
  명칭 치환 재검토: nit 1건
  blocking: 새 발견 없음.
  should-fix: 새 발견 없음.
  
  nit 1. ① Claude 현행 작업 메모의 “다음 작업”이 완료된 전역 명칭 치환을 여전히 예정 작업으로 가리킴. ② /Users/erounsoft/.claude/projects/-Users-erounsoft-Desktop----------ERUT/memory/project_open_decisions.md:19. ③ 같은 메모의 현재 포인터로 읽히는 줄이라 다음 작업을 중복 착수할 수 있음; 과거 기록 구간의 옛 명칭은 이번 지적에서 제외함. ④ 메모리 갱신을 별도 작업으로 예정했다면 이 줄을 완료 처리하거나 다음 실제 작업으로 교체할 것인가?
  
  검증 결과: Notion 화면설계서 38문서(치환 대상 23문서 포함)와 현행 도움말 v2.0 본문을 직접 대조했으며 “종합 결과”·“종합결과” 잔존은 0건, 대상 23문서의 “실시간 검사” 출현 수는 조사 목록의 89건과 일치함. [C-PRJ-03] 제목·문서명 속성, 도움말 Ⅲ-2 제목·소개문·절 참조·캡처 출처 태그, 화면 노출 문구 5종, ID 없는 개발팀 논의·결과 분석·메뉴바 표현을 확인했으며 문서명 옛 인용과 중의성으로 생긴 확정적 충돌은 찾지 못함. 저장소 현행 파일의 잔존은 06_specs/Figma_수정목록.md의 완료 기록 2줄뿐이고 CLAUDE.md·AGENTS.md·.claude/rules·인수인계서에는 옛 화면명이 없으며, 파일·Notion·Figma·QC는 수정하지 않았음.
  payload: taskId=task_645cfaf8ed15 dispatchId=ctx_61a02685a18f outcome=succeeded
To give this worker more work: orca orchestration send --to dispatch:ctx_61a02685a18f --subject '...' --body '...'
```
