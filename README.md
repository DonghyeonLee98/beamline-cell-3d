# 빔라인 시료 셀 3D · Beamline sample cell 3D

보기 / View: https://donghyeonlee98.github.io/beamline-cell-3d/

11/12부터 첫 화면은 **v8.2b r8** (발주 세트 r8, 문제점 표시; `v82r8.html`과 같은 내용)입니다. 아래 v6.2 설명은 이전 판 보기 [v62c.html](https://donghyeonlee98.github.io/beamline-cell-3d/v62c.html)에 해당합니다.
From 11/12 the front page shows **v8.2b r8** (order set r8, problems marked; same as `v82r8.html`). The v6.2 text below belongs to the earlier viewer [v62c.html](https://donghyeonlee98.github.io/beamline-cell-3d/v62c.html).

부산대 이동현. APS 2-ID-D (2026년 12월) 빔라인 시료 셀 **v6.2 (2026-11-07 초안: 2025 셀 방식 — 곧은 바늘 + 회전 클램프 블록 + 뒷면 PCB 포고, 선·납땜 없음)**의 3D 보기 (현재 **v6.2c**). 이전 판: [v6.0 rev B](https://donghyeonlee98.github.io/beamline-cell-3d/v60.html), [v4.8](https://donghyeonlee98.github.io/beamline-cell-3d/v48.html).
Donghyeon Lee, Pusan National University. 3D viewer of the beamline sample cell **v6.2 (draft 2026-11-07: 2025-cell style — straight needles + turnable clamp blocks + rear-PCB spring pins, no wires or solder)** for APS 2-ID-D (December 2026). Earlier viewers: [v6.0 rev B](https://donghyeonlee98.github.io/beamline-cell-3d/v60.html), [v4.8](https://donghyeonlee98.github.io/beamline-cell-3d/v48.html).

## v8.2 A안 rev 3c, 3D 프린트 ver (2026-11-27, 아직 출력 전) — [v82A3c.html](https://donghyeonlee98.github.io/beamline-cell-3d/v82A3c.html)

- rev 3b 대비: 검출기 쪽(+X) 창을 32 → 40 mm로 넓히고 필름을 76.7 × 34.1 mm로 키웠다(독립 검사 반영으로 필름 끝은 X 42.7). 검출기 코 광선이 77°·80°·83°에서 막히는 수가 1·3·6개에서 0·1·3개(9개 중)로 줄었다. 코 끝 거리, 거울 22.0 mm, 바늘 간격은 rev 3b와 같다.
- 검사 반영: 몸체 −X 벽 볼트 둘레 섬, 모서리 볼트 가스켓 안쪽 모서리 R2, 테이프 홈 끝, 뒷면 테이프 자리 0.4. 조립은 17단계, Grace 판 볼트는 SCB4-12 ×4 + M4 평와셔 ×4(와셔 품번 미확인).
- 첫 화면과 `v82r8.html` 오른쪽 위의 '3D 프린트 ver (A안 rev 3c, 최신)' 단추로 오간다. 이전 판 rev 3b는 `v82A3b.html`에 그대로 있고 단추로 옮겨 갈 수 있다.
- 모델: `models/v82A3c.glb` + `models/v82A3c_meta.json` (153 부품: 몸체, 뚜껑, 필름, 가스켓, 볼트·너트, PCB rev H, 팔 판 2장, 시료, 가스 피팅, Grace 판 + M4 볼트 4 + 와셔 4). 부품 묶음 켜기/끄기, 분해, 단면, 시점 버튼은 rev 3b와 같다.
- 가정·단순화: 포트 개스킷 바깥 Ø8, 나일론 M2 품번, 피팅 치수 그림, Grace 판 방향·두께 7, M4 와셔 Ø9 × 1.0. 검출기·거울 더미는 이 모델에 없다. 출력 전 검토용 초안이다.

## v8.2 A안 rev 3b, 3D 프린트 ver (2026-11-26, 이전 판) — [v82A3b.html](https://donghyeonlee98.github.io/beamline-cell-3d/v82A3b.html)

- 기존 CNC판 v8.2b r8(첫 화면)은 그대로 두고, 계단 뚜껑 A안을 PETG-CF로 출력하는 판(rev 3b)을 따로 올렸다. 첫 화면과 `v82r8.html` 오른쪽 위의 '3D 프린트 ver' 단추로 오간다.
- 한 줄: 윗영역 높이 4.0 mm (필름 2.8), 거울이 처음 닿는 거리 22.0 mm, 검출기 70°까지 열림. 검토용 초안이며 출력·발주 전이다.
- 부품 묶음 켜기/끄기, 분해, 단면, 시점 버튼이 있다. 모델: `models/v82A3b.glb` + `models/v82A3b_meta.json` (149 부품: 몸체, 뚜껑, 필름, 가스켓, 볼트·너트, PCB rev H, 팔 판 2장, 시료, 가스 피팅, Grace 판 + M4 볼트).
- 가정·단순화: 포트 개스킷 바깥 Ø8, 나일론 M2 품번, 피팅 치수 그림, Grace 판 방향·두께 7. 검출기·거울 더미는 이 모델에 없다.

## 보고용 간단 보기 (2026-11-13) — [clean.html](https://donghyeonlee98.github.io/beamline-cell-3d/clean.html)

문제점 표시와 작업 메모를 뺀 보기입니다. 같은 모델 파일(`models/`)을 쓰며 경사 필름 뚜껑과 검출기 머리가 처음부터 켜져 있습니다. 뚜껑 · 전기 경로 · 기체 흐름 · 구성 · 보기 · 분해 · 단면 버튼은 그대로입니다. 문제점 번호가 있는 보기는 위의 첫 화면(index.html)입니다.
Short viewer without problem markers or work notes (same model files; tilted-film lid and detector head on by default). The version with problem numbers is the front page.

## 경사 필름 뚜껑 (2026-11-12, 발주 전 · 검증 완료 · tilted-film lid, not ordered, verified) — [index.html?lid=tilt&det=1](https://donghyeonlee98.github.io/beamline-cell-3d/?lid=tilt&det=1)

r8 보기의 '뚜껑' 줄에서 r8 뚜껑과 경사 필름 뚜껑을 바꿔 본다. 필름 틀(PET 접착면)을 바늘 자리(X 6.45, 높이 1.8)를 축으로 검출기 쪽(+X)으로 6.7° 기울이고 창을 X ±30.5 × Z ±6으로 좁혔다. 판·몸체·인서트는 r8 그대로이고 뚜껑·필름·가스켓만 바뀌며 립 밑 캡톤 띠 2장이 붙는다(간섭 0: 3T 158 / 2T 152 부품, 바늘–립 캡톤 1.18). 검출기를 42°로 두면 D가 15.18 (r8, 39°) → 13.35 mm, 신호 약 1.29배(1/D²). 시료 중심에서 벗어난 자리를 잴 때는 검출기를 물려야 한다. '검출기 머리'(Ø20 × 40, +X)와 'Z 0 단면 · 검출기' 보기로 두 뚜껑의 거리를 비교한다. 검출기 머리 형상·축은 가정(빔라인 확인 전).

The 'Lid' row switches between the r8 lid and the tilted-film lid: the film frame is tilted 6.7° down toward the detector (+X) about the needle position (X 6.45, height 1.8) and the window narrowed to X ±30.5 × Z ±6; only the lid, film and gasket change, plus two lip Kapton strips (0 clashes). With the detector at 42°, D drops from 15.18 (r8, 39°) to 13.35 mm, about 1.29× signal. Off-centre scan points need the detector backed off. Detector head shape and axis are assumed.

## v8.2b r8 (2026-11-11, 발주 세트 r8 + 문제점 표시 · order set r8, problems marked) — [v82r8.html](https://donghyeonlee98.github.io/beamline-cell-3d/v82r8.html)

- 한 줄: 가공 부품 8종의 r8 조립. r6에서 인서트(윗면 낮춤, 누름 나사 탭, 뒷핀 자리파기 Ø2.2, NTC 구멍 Ø2.6, 방향 표시 모따기)와 3T 판 들기 탭(n 5.3)만 바뀌었다. 간섭 0 (3T 156 부품, 2T·4T 150 부품).
- 빨간 번호 = 남은 문제점 11가지, 초록 번호 = r6 → r8에서 해결된 4가지(목록 아래 회색 묶음, '해결된 곳' 단추로 끄고 켬). `v82r8.html?issue=2c`, `?issue=R1`처럼 번호를 주소에 넣으면 그 자리로 바로 연다. `?ok=0`이면 초록 번호를 끈 채로 연다.
- 11/12 전기 경로 · 기체 흐름 표시: 아래 '경로' 줄의 '전기 경로' / '기체 흐름' 단추(처음엔 꺼짐). 켜면 부품이 반투명해지고 경로 위로 점이 흐른다. 전기는 3T 6채널(CH1·CH2 위 전극 F/S, CH5·CH6 중간 전극 MF/MS, CH3·CH4 아래 전극 F/S), SHT45·NTC → J7 → 6심 선, 몸체 접지. PCB 구리는 rev H KiCad 트랙 그대로, 바늘·스탠드오프·포스트는 r8 조립 좌표. 계측기 쪽 배정(K2400 HI/LO, 3T SMU), BNC 극성, 외부 로거는 범례에 '미확인'. 기체는 N₂ 입구(X −30) → +Z 벽 M5 → 공동 → 출구(X +30); 공동 안 흐름선은 개략. `?paths=elec,gas`로 켠 채 연다.
  Electrical paths / gas flow (11/12): 'Paths' row, off by default; parts turn see-through. Copper = rev H KiCad tracks, needles/standoffs/posts = r8 assembly; instrument side, BNC polarity and logger wiring marked unconfirmed; cavity streamlines schematic. `?paths=elec,gas` opens with both on.
- 남은 문제점: 1 3T POM 판 31.6 × 12 × 5 < JLC 최소 30 × 20 × 8 (3T만) · 2 얇은 벽(몸체 탭 0.75, 뚜껑 접시머리 0.60, 인서트 자리파기–창 0.82 네 곳) · 3 손가락–스터드 끝 0.13~0.22(스터드 9.5 이하로 자름) · 4 스탠드오프 수나사 6.0 → 4.0~5.4 · 5 너트 자리 R2.875 < R3.0, 너트 절연(아노다이징 + 캡톤, 저항 확인) · 6 나일론 멈춤 나사가 놀 수 있음 · 7 바늘 테이퍼 미확인, 끝이 패드를 팜 · 8 판을 든 채로도 뚜껑이 닫힘 · 9 뒷핀은 인서트를 끼운 채 납땜 · 10 NTC 머리 Ø2.41 가정, 인서트 전에 납땜, 방향 표시 모따기 · 11 웨이퍼 누름 나사를 교체마다 2개 풂.
- 해결: R1 웨이퍼 뜸 0.39 → 0.05 이내(추정) · R2 인서트 얇은 벽 0.62 / 0.74 / 0.80, NTC 막 0.5 → 1.0 · R3 3T 들기 탭–홈 0.74 → 1.03 · R4 뒷핀 플랜지 Ø1.83 걸림 → 자리파기 Ø2.2.
- One line: r8 assembly of the eight machined parts. Red = 11 open problems, green = 4 solved since r6 (toggle 'Solved'). Models: `models/v82r8_3t.glb`, `models/v82r8_2t.glb` + `*_meta.json`.

## v8.2b r6 (2026-11-11, 발주 세트 r6 / r6a + 문제점 표시 · order set r6 / r6a, problems marked) — [v82r6.html](https://donghyeonlee98.github.io/beamline-cell-3d/v82r6.html)

- 한 줄: 가공 부품 8종(몸체·뚜껑·인서트·3T 판·팔 판 A/B·누름 띠 A/B)의 r6 조립. r6a는 도면·주문 비고 글만 고쳤고 형상은 같다. 간섭 0 (3T 150 부품, 2T·4T 144 부품).
- 빨간 번호 = 남은 문제점 9가지 (A 조립 검증·B 재검 보고, 11-11). 번호나 '문제점' 목록을 누르면 그 자리로 가고 설명이 열린다. 3T 판에만 해당하는 것(2, 3e)은 3T 구성에서만 보인다. `v82r6.html?issue=3c`처럼 번호를 주소에 넣으면 그 문제점으로 바로 연다.
- 문제점: 1 웨이퍼 뜸(뒷핀 4개 약 242 gf > 바늘 4개 84 gf, 인서트 수정 중) · 2 3T POM 판 31.6 × 12 × 5 < JLC 최소 30 × 20 × 8 · 3 얇은 벽(몸체 탭 0.75, 뚜껑 접시머리 0.60, 인서트 0.62 / 0.74 / 0.80, NTC 막 0.5, 3T 들기 탭–홈 0.74) · 4 손가락–스터드 끝 0.13~0.22(스터드 9.5 이하로 자름) · 5 스탠드오프 수나사 6.0 → 4.0~5.4로 자름 · 6 너트 자리 R2.875 < R3.0 · 7 나일론 멈춤 나사가 놀 수 있음(0.3 N 넘게 밀면 바늘이 패드 밖) · 8 바늘 테이퍼 미확인, 끝이 패드를 팜 · 9 판을 든 채로도 뚜껑이 닫힘(4.3° 전까지).
- One line: r6 assembly of the eight machined parts (r6a changes only drawing and order-note text). 0 clashes. Red numbers mark the nine open problems from verification reports A and B; tap a number or the 'Problems' list to fly there. Models: `models/v82r6_3t.glb`, `models/v82r6_2t.glb` + `*_meta.json`.

## v8.2b r2 (2026-11-10, 3단자 + 양면 수광, JLC 가공성 보완 · 3-terminal + bifacial light, machinability fixes) — [v82.html](https://donghyeonlee98.github.io/beamline-cell-3d/v82.html)

- 한 줄: v8.1에 3단자 중간 전극용 바늘 2개(MF·MS)를 더한 셀. [−X−Z] 스탠드오프의 판 B 자리에 POM 3T 판(V홈 2, 누름 띠 2)을 끼우고, 2단자·4단자 시료는 판 B를 다시 끼운다. 페이지의 '구성' 버튼으로 두 경우를 본다.
- 포스트 4 → 6: 1줄 CH2·CH1·CH3·CH4 그대로, 2줄(Y −4) CH5 (Z −43)·CH6 (Z +43), 각각 자리파기 Ø16. 접지 탭을 (Y 12.6, Z −48.5)로 옮김.
- 뒷벽 가운데 관통 Ø20 + 뒷면 얕은 자리 Ø34 × 0.4. 단면 수광은 흑색 Al 포일 + PI 테이프, 양면 수광은 PET 필름 + PI 테이프로 막는다. 인서트에는 3T 바늘이 넘는 ㄱ자 홈 0.4.
- 검사 (CAD): 간섭 0 (3T 149 부품, 2T 144 부품). 3T 바늘 10.4° / 10.2°, 바늘끼리 2.01, 인서트 테두리 0.69 / 0.43. 몸체 0.333 kg.
- 뚜껑 안 B (11/10 저녁): X 벽 41° 경사(윗면 구멍 X ±44.4), 가운데 (±48.5, 0) 나사 2개는 M3 × 10 접시머리(Ø6.8 × 90°). v8.1 뚜껑을 대체. 55°에서 검출기 거리 51.4 → 23.9 mm, 입체각 113 → 489 msr (검출기 Ø20 원통·각도 50–55°는 가정). 다시 빌드한 조립에서도 간섭 0 (3T 149, 2T 144), 뚜껑–가장 가까운 앞 바늘 0.82.
- r2 (11/10 밤, JLC 가공성 보완): 가공 STEP 6종(몸체·뚜껑·인서트·3T 판·팔 판 A/B)을 r2로 바꿈. 뚜껑 가운데 접시 Ø5.8 + DIN 7991 M3 × 10 (머리 Ø6.0, 뚜껑 윗면 위 0.1), 공동·PCB 포켓 모서리 R2.5, 납땜 릴리프 Ø7 장공, 2줄 포스트 Z ±42.2 (받침 사이 1.62 → 0.89), 인서트 릴리프·치움 홈·R0.5, 3T 판·팔 판 누름 탭을 바닥면에 수직으로 (띠·나사·링 단자도 새 탭 자리). 간섭: 3T 6쌍 / 2T 8쌍, 모두 팔 판 안쪽 M2 누름 나사 (r −3.3, n ±1)가 M3 스프링 와셔 Ø6.2·머리 Ø5.5와 겹침. 3T 판은 간섭 없음.
- r2 (Nov 10, JLC machinability fixes): the six machined parts are the r2 STEPs. Centre lid pair: countersink Ø5.8 + DIN 7991 M3 × 10 (head 0.1 above the lid top); cavity and PCB-pocket corners R2.5; second-row posts at Z ±42.2 (base gap 1.62 → 0.89); clamp taps normal to the plate bottom, strips and screws moved onto them. Clashes: 6 (3T) / 8 (2T) pairs, all the inner M2 clamp screw (r −3.3, n ±1) against the M3 spring washer and head on the brass arm plates; the 3T plate is clear.
- 남은 확인: 중간 패드 실측 위치, POM M2 탭 강도, 포스트 받침 Ø14, 테이프 막음의 밀폐, Grace 판 가운데 구멍(Ø17 제안).
- One line: v8.1 plus two needles for the 3-terminal mid contact (MF, MS) on a POM 3T plate that replaces plate B at [−X−Z]; plate B goes back for 2- and 4-terminal samples ('Config' buttons). Six binding posts (second row CH5, CH6), rear through hole Ø20 with a Ø34 × 0.4 tape recess (black Al foil or PET film + PI tape). CAD checks: 0 clashes (3T 149 parts, 2T 144 parts). Lid option B (11/10 evening): X walls sloped 41°, centre pair M3 × 10 countersunk; at 55° the detector distance goes 51.4 → 23.9 mm, solid angle 113 → 489 msr (Ø20 cylinder detector and 50–55° assumed); rebuilt assembly still 0 clashes. Models: `models/v82_3t.glb`, `models/v82_2t.glb` + `*_meta.json` (detector dummy from v8).

## v8 (2026-11-09, 검토안 8차 · review model, 8th pass) — [v8.html](https://donghyeonlee98.github.io/beamline-cell-3d/v8.html)

- 한 줄: PCB를 공동 바닥에 넣고, 바늘 팔을 스탠드오프 (±17, ±31.5) 위 황동 판 30 × 10 × 5 네 개로 바꾼 셀 (몸체 104 × 114 × 30.1, 공동 90 × 100, 필름 창 64 × 26). 발주 전 검토 모델이다.
- 2차(11/09 오후): 바늘은 굽히지 않은 직선 W, 판 윗면 V홈을 9.2° 기울여(뒤 깊이 0.4 → 앞 2.02) 바늘이 그 각으로 나간다. 스탠드오프 10 (판 5 t). 꼬리 나사 대신 판 앞쪽 들기 나사(PEEK M2, 1바퀴에 끝 +1.97). 판은 거울상 2종 A/B.
- 전기 경로: PCB 패드 → 황동 스탠드오프 → 팔 판 → W 바늘 → 앞 패드 (±6.45, ±6.45). 웨이퍼 뒷면은 뒷핀 0908-7 4개 (PCB 윗면 h −9.5, 눌림 0.71). PCB 꼬리 60 폭이 −X 벽 홈으로 나가고 (8차), 13차부터 꼬리 끝 L자 받침 패널의 바인딩 포스트 6개로 연결한다.
- 검사 (CAD): 측정 자세 간섭 0 (74 부품). 검출기 Ø20, 머리–필름 2.5 기준 D: 30° 20.3, 40° 15.6, 45° 17.8, 50° 20.5 mm (±X 같음). Xe −X 45° ±6°, X선 창 Ø5 막힘 0. 바늘 9.2°, 0.3 mm 눌림에 0.11 N. 두 판 끝 사이 3.05. 치움 18° 끝은 웨이퍼 밖 2.2 (들고 돌리면 간섭 0).
- 3차(11/09): 필름 창 64 × 26 (Z ±13)으로 줄여 바늘–필름 틀 0.82. 바늘은 홈 줄 위 M2 × 3 세트 나사 2개(r −2.2 / +2.2)로 누름. 들기 최대 0.64바퀴(끝 +1.26).
- 4차(11/09): 팔 판 30 × 10 × 5, 스탠드오프 10 (판 윗면 높이·바늘·검사 수치 그대로), M3 × 10.
- 남은 확인: 위에서 넣는 세트 나사의 판 물림 0.1 / 0.8 mm (판 두께와 무관), 2-ID-D 무대에 104 × 114가 들어가는지.
- 4th pass: plates 30 × 10 × 5 on 10 mm standoffs (same top height, needle and checks unchanged).
- 5차(11/09): 판 윗면을 9.22° 쐐기로 깎고(뒤 5.0 → 앞 3.38) V홈 0.40 일정, 바늘은 누름 띠 8 × 4 × 1.5 + M2 × 6 2개로 누름. 가운데 M3는 카운터보어 + 저두. 바늘·간격·검출기 수치 그대로.
- 6차(11/09): 전기 연결을 V62식으로 되돌림 — PCB 꼬리 60 폭이 −X 벽 홈(62 × 2)으로 나가 몸체 밖 20 (8차: V62와 같은 −X 쪽), 끝에 SMA 엣지 잭 6개(J1–J6, CH1–CH6, 피치 10) + JST-SH 6핀 J7.
- 6th pass: back to V62-style connections — a 60 mm wide PCB tail leaves through a 62 × 2 slot in the −X wall (8th pass: same side as V62), 20 mm outside the body, with six SMA edge jacks (J1–J6, 10 mm pitch) and a JST-SH 6-pin J7.
- 13차(11/09): SMA 엣지 잭 6 → 4 mm 바인딩 포스트 6 (Mueller BU-P3760, 3 열 × 2 줄, 줄 피치 19.05, 열 피치 24). 포스트는 PCB가 아니라 L자 꼬리 받침(발 + 세로 Al 패널 3 t, X −78)에 꽂고, 스터드를 패널 안쪽 10에서 자른다. PCB 꼬리 끝 −72 → −62, 선 납땜 패드 6 (X −59). BNC–이중 바나나 어댑터(가정 상자) 2개를 꽂은 상태로도 간섭 0. 받침 지름·어댑터 크기는 가정.
- 14차 v8.1(11/09): 포스트 4를 몸체 −X 벽 자리파기(18 × 76 × 1.5)에 한 줄로 직접 꽂음 (CH2·CH1·CH3·CH4, 어댑터는 가운데 CH1·CH3). PCB 꼬리·벽 홈·꼬리 받침 삭제, PCB 아래 평면, 접지 한 점, 팔 판 V홈 뒤 막힘 턱. 간섭 0.
- 14th pass v8.1: four posts in one row straight in a spot face on the −X body wall (CH2·CH1·CH3·CH4, adapter on the middle CH1·CH3); PCB tail, wall slot and tail bracket removed; flat floor under the PCB, one ground point, blind rear end on the arm-plate V groove. No clashes.
- 13c(11/09): 포스트 6 → 4 (CH1–CH4, 열 피치 19.05), BNC–이중 바나나 어댑터 1개를 줄 A (CH1 앞 F · CH3 뒤 F)에 꽂은 상태로 간섭 0. 패널 Z ±19. 꼬리 받침은 CNC에서 빼고 포스트 실물 확인 후 PLA로 출력할 예정.
- 13c: six posts → four (CH1–CH4, 19.05 pitch); one BNC–dual-banana adapter on row A (CH1 front F · CH3 rear F), no clashes; panel Z ±19; the tail bracket is dropped from the CNC order and will be printed in PLA after checking the real posts.
- 13b(11/09): 선 패드 6개를 J7 플러그 양옆 두 묶음으로 (X −59, Z −27/−19/−11 | +11/+19/+27 = CH1 CH2 CH3 | CH4 GND CH5), 받침 발 홈은 패드마다 포켓으로. 간섭 0.
- 13b: the six wire pads split into two groups beside the J7 plug (X −59, Z −27/−19/−11 and +11/+19/+27), one bracket pocket per pad. No clashes.
- 13th pass: six SMA edge jacks → six 4 mm binding posts (Mueller BU-P3760, 3 columns × 2 rows, 19.05 / 24 pitch) on the vertical Al panel of an L tail bracket (X −78), studs cut 10 mm behind the panel; PCB tail end −72 → −62 with six wire pads. No clashes with two BNC–dual-banana adapters (assumed boxes) plugged in. Post base diameter and adapter size are assumed.
- 5th pass: wedge plate (top face at 9.22°, 5.0 → 3.38 mm), constant 0.40 V groove, needle clamped by a brass strip 8 × 4 × 1.5 with two M2 × 6; centre M3 low-head in a counterbore. Needle, clearances and detector numbers unchanged.
- 3rd pass: film window 64 × 26 (needle to frame 0.82 mm); needles held by two M2 × 3 set screws on the groove line; max lift 0.64 turn (tip +1.26 mm).
- One line: PCB on the cavity floor, needle arms are four brass plates 30 × 10 × 3 on standoffs at (±17, ±31.5). 2nd pass: straight W needles in V grooves inclined 9.2° (0.4 deep at the rear, 2.02 at the front), standoffs 12, a front PEEK lift screw (1 turn lifts the tip 1.97 mm), mirror plates A/B. Checks: 0 clashes; detector D 20.3/15.6/17.8/20.5 mm at 30/40/45/50° with the head 2.5 above the film; Xe and X-ray paths clear; needle 0.11 N at 0.3 mm; plate-end gap 3.05. Review model, not ordered.
- Toggles: lid + film + gasket, arms, PCB, gas fittings, swing 18° ghost, detector dummies at 40° ±X; explode slider (lid forward, arm parts up in steps, PCB and connectors back) and X section slider. Models: `models/v8.glb`, `v8_swing.glb`, `v8_det.glb` + `*_meta.json`.

## v6.2c rev C (2026-11-07, 초안 · draft) — 지금 보이는 모델

- rev B에서 바뀐 것: ① **뒷판 땜납 홈** Ø5.5 × 깊이 3.0 (포고 10곳, 가까운 두 쌍은 긴 홈): PCB 뒷면 땜납이 뒷판에 닿지 않게. ② 시트 **POM(검정) Ø6.10 헐거운 끼움 + 에폭시**. ③ 블록·쐐기 누름판 **황동 H59**. ④ 인서트 a-w **POM**. PCB와 나머지 형상은 rev B 그대로. 포고 꼬리는 땜납 뒤 PCB 뒷면에서 1.2 mm 이하로 잘라야 홈에 들어간다.
- rev C: back-plate solder-relief pockets Ø5.5 × 3.0 deep (10 spring-pin joints, two close pairs merged into slots); seats POM Ø6.10 loose fit + epoxy; blocks and wedge plates brass H59; insert a-w POM. PCB unchanged. Pogo tails must be cut to 1.2 mm or less behind the board.

## v6.2c rev B (2026-11-07, 초안 · draft) — 이전 판 · earlier

- v6.2b에 11/07 검토 반영: ① PEEK 시트를 몸체에 **압입**(리세스 Ø6.20 H7, 시트 Ø6.23, 간섭 0.008–0.030). ② 블록의 수직 M2 당김 나사가 12° 기울어진 블록·누름판을 지나는 문제 → 블록 당김 구멍을 **긴 구멍** 2.4 × 3.0, 누름판을 윗면이 시트와 평행한 **쐐기**(뒤 1.0 → 앞 2.23, 긴 구멍 2.4 × 2.8)로. ③ 나사 구멍 벽 → 포고를 시트 중심에서 1.8 → 2.0으로, 기울기 세트스크류를 **M1.6×3**(블록 뒤 (1.8, 1.9), 당김 나사는 M2×6 그대로)으로. ④ 바늘 꼬리 1.5. ⑤ 누름 판(Al)은 한 조각.
- 블록 하나에 나사 2개: 가운데 **당김 나사 M2×6** = 회전 축이면서 잠금, 뒤 **세트스크류 M1.6×3** = 기울기 (앞 아래 R0.5 모서리가 피벗). 1회전 ≈ 5.0°, 1/4회전 = 팁 0.34 mm → 예압은 세트스크류로 준다 (바늘은 닿기 직전까지만 밀기). 바늘은 BeCu 기본.
- 블록 5.8 × 6 × 2 + 쐐기 누름판 (SUS 303), 시트는 평평한 PEEK Ø6.23 한 종류. '블록 확대'와 '회전'은 v6.2b와 같고, 회전 축은 수직 당김 나사 축이다. 초안, 발주 전.
- Two screws per block: the centre M2×6 pull screw = turn axis + lock, the rear M1.6×3 cup-point set screw = tilt about the front R0.5 pivot edge (1 turn ≈ 5.0°, 1/4 turn = 0.34 mm of tip travel; preload is set with it, the needle is only pushed to just touching). The pull-screw hole in the block is a 2.4 × 3.0 slot along the needle and the clamp plate is a 12° wedge (1.0 at the rear to 2.23 at the front) with a 2.4 × 2.8 slot, so the vertical M2 shank clears (≥ 0.1 mm at tilt ±3°, rotation ±15°) and the head seats flat. Seats: flat PEEK Ø6.23, one type, press-fit into recesses Ø6.20 H7; spring pins now 2.0 mm off the seat centre. Draft, not ordered.

### 최소 세트 / 전체 세트 비교 (11/07)

- 아래 '세트'에서 **최소 (12월 2T)** 와 **전체**를 고른다 (주소 끝 `&min` / `&full`로 기억). 두 세트는 rev B 발주 묶음(`00_발주표_PCBWay.csv`의 수량 열 둘)과 같다.
- **최소** = 12월 2T 탠덤 전용: 몸체·뚜껑·뒷판·인서트 a-w·누름 판(탠덤·3T) + 블록·쐐기 누름판·PEEK 시트 6개씩(2T 4곳 + 예비 2). 모델은 CAD 2T 빌드에서 만든 전용 GLB(`models/v62_min.glb`): 시트·블록·바늘·포고는 4곳뿐이고 나머지 리세스 6곳은 비어 있다(포고 구멍 열림). SMA는 J1–J4, 퍽·마개 없음(뒤 창 Ø15 열림).
- **전체** = CNC 14종: 3T 모델에 싱글 자리 4곳의 시트까지 넣어 자리 10곳에 시트가 다 있고(`models/v62_full.glb`), 최소 세트에 없는 부품(3T mid 블록, 싱글 자리 시트·포고, 퍽, SMA J5·J6, 어두움 마개, PL 어댑터, 인서트 b1-w·b2-w, 싱글 누름 판)은 **주황색**이다. 마개·PL 어댑터·인서트 2종·싱글 누름 판은 셀 옆(+X)에 따로 세워 두었다('추가분 (전체 세트)' 보기, '따로 놓은 추가분' 표시 단추). 주황색은 '추가분' 단추로 끄고 켠다.
- 오른쪽 위 **비교**: CNC 부품별 최소/전체 수량·재료, 구매 부품(포고, 뒷핀, SMA, JST, 나사) 수량, CNC 추정 비용(최소 ≈ $650–750 / 전체 ≈ $1,250–1,400, 견적 전)과 구매 부품 합계(₩93,566 / ₩118,349, VAT 포함, 11/07). 표의 수량은 발주 묶음 CSV와 구매 부품표에서 읽었다(`models/v62_sets.json`, `make_viewer_sets_v62c_261107.py`).
- Set toggle: **minimal** (December 2T-only order: 4 populated sites, 6 empty recesses, SMA J1–J4, no puck or plug; its own GLB from the CAD 2T build) vs **full** (all 14 CNC designs; seats in all 10 recesses; parts the minimal set lacks are orange, the loose full-set parts stand beside the cell). 'Compare' lists per-part quantities, materials and the cost lines of both sets.

### 뚜껑 B3 슬롯 · 검출기 스노트 · Xe 광 (11/08, 초안)

- '뚜껑' 줄에서 **현재 / B3 슬롯 / B3L**을 고른다 (주소 끝 `&now` / `&b3` / `&b3l`로 기억). 뚜껑 + 테이프 틀 + PET 필름만 바뀌고 나머지 셀은 그대로. B3은 2T/3T 전용이라 싱글에서는 "B3는 싱글 불가"가 뜨고 현재 뚜껑을 쓴다.
- 필름 높이(시료 위): 현재 2.80, B3 0.94, B3L 0.64 mm (랜드면; PET 면은 테이프 0.06 + 필름 0.012만큼 시료 쪽, 즉 0.87 / 0.57). 모델 `models/lid_b3.glb`, `lid_b3l.glb`는 변형 STEP의 조립 방향 STEP에서 만들었다 (`make_viewer_lid_b3_261108.py`).
- '간섭' 줄: **검출기** 20/30/40°는 +X 쪽 스노트 더미 (Ø10 면 × 12 + Ø20 몸통 × 30)를 선택한 뚜껑에서 가장 가까운 자리에 놓는다. D (시료 중심 ~ Ø10 면 중심): 현재 4.73 / 6.04 / 7.77, B3 2.75 / 3.90 / 5.34, B3L 2.43 / 3.55 / 4.95 mm (20/30/40°). **Xe 광**은 −X 45°에서 시료로 모이는 원뿔인데 반각 10°와 크기는 가정이다 (광원 실측 전).
- 스노트·Xe 원뿔은 탠덤(2T/3T) 시료면 기준이라 싱글에서는 끈다. 주소 끝 `&sn30&xe1`은 스노트 각도와 Xe 광을 기억한다.
- Lid toggle **current / B3 slot / B3L** (hash `&now|b3|b3l`): swaps only the lid, tape frame and PET film (film land face 2.80 / 0.94 / 0.64 mm above the wafer); B3 is 2T/3T only (singles keep the current lid and show a note). 'Clear' row: detector snout dummy (Ø10 face × 12 + Ø20 body) at 20/30/40° from the sample normal on +X at its closest position for the selected lid (D, sample centre to face centre: 4.73/6.04/7.77, 2.75/3.90/5.34, 2.43/3.55/4.95 mm) and the Xe light cone from −X at 45° (half angle 10° and size assumed). Draft, not ordered.

### 뚜껑 B3b rev1 (11/09, 초안, 발주 안 함)

- '뚜껑' 줄의 네 번째 버튼 **B3b (권장)**. 2T/3T를 열면 기본 뚜껑이다 (싱글은 현재 뚜껑 유지; 예전 주소 `&now` / `&b3` / `&b3l`은 그대로 열린다).
- B3 슬롯(필름 랜드면 시료 위 0.94 mm, 같은 필름 면)에서 비탈 바깥 쐐기를 없앴다: 비탈은 14.7° 경사 껍질 1.15 mm, 단차 없음, ±Z 대칭. 검출기 거리 D 20/30/40° = 2.75 / 3.90 / 5.34 mm (B3와 같음). 스노트·Xe 버튼이 그대로 동작한다.
- '보기' 줄의 **뚜껑 단면 X +6.45 (비탈 껍질)**: 뚜껑을 닫은 채 X = +6.45 면(Y–Z)으로 잘라 껍질과 바늘을 본다. '단면' 슬라이더로 위치를 바꿀 수 있다.
- 모델 `models/lid_b3b.glb` (`make_viewer_lid_b3_261108.py`가 `cnc_v62c/variant_lidB3b`의 조립 방향 STEP에서 만듦).
- Lid toggle 4th button **B3b (recommended)**, default for 2T / 3T: B3 slot film plane (0.94 mm above the wafer) with the outer wedge removed; 14.7 deg sloped shell 1.15 mm, no steps, symmetric in Z; D 2.75 / 3.90 / 5.34 mm as B3. View 'Lid section X +6.45' clips the closed lid and needles at the Y-Z plane. Draft, not ordered.

## 블록 직접 조작 / try the block — [block.html](https://donghyeonlee98.github.io/beamline-cell-3d/block.html) (v6.2b, 2026-11-07, 초안 · draft)

- v6.2b 프로브 블록 하나를 손으로 만져 보는 페이지: ① 누름판 나사 조임 + 바늘 밀기(0.3 mm 눌림 = 1.44 mm), ② 뒤 기울기 세트스크류 회전수(1회전 ≈ 5°), ③ 블록 회전 ±15° + 잠금. 팁 위치·패드 안 여부·바늘–필름 여유·예압 힘(BeCu/W)·포고 눌림이 바로 바뀝니다. 자리 10곳 선택.
- One v6.2b probe block to play with: ① clamp-plate screw + needle push (0.3 mm deflection = 1.44 mm), ② rear tilt set screw in turns (1 turn ≈ 5°), ③ block turn ±15° + lock. Tip position, on-pad check, needle–film gap, preload force (BeCu/W) and spring-pin compression update live. Same formulas as the CAD build (checked against its tilt × turn grid within 0.01 mm). Geometry drawn in the browser (no model file).

## v6.2 (2026-11-07, 초안 · draft)

- 바늘마다 블록 하나: 곧은 Ossila 바늘(W A1·B1, BeCu C1)을 SUS 303 블록 8 × 6 × 2 윗면 홈에 놓고 SUS 누름판 8 × 6 × 1과 M2 × 6 하나로 같이 누른다. 그 나사가 회전 축이다 — 풀고 손으로 ±15° 돌려 팁을 패드에 맞춘 뒤 조인다. 블록은 몸체 바닥 리세스 Ø6.2 안의 PEEK 경사 시트 Ø6.0(12° 또는 10°) 위에 앉아 Al에 닿지 않는다.
- 전기: 뒷면 PCB(FR-4 1.6)의 Mill-Max 0929-7 스프링 핀이 몸체·시트 구멍을 지나 블록 밑면을 누른다 → 블록 → 바늘 → 패드. 셀 안에 선·납땜 없음. 웨이퍼 뒷면은 Mill-Max 0908-7 4개, 출구는 SMA 6(CH1–6)과 JST-SH 6핀(I2C + NTC), SHT45는 PCB에 바로 실장(몸체 뒷면 포켓).
- 자리 10곳(2T 4 + 3T mid 2 + 싱글 4); 스프링 핀은 10개 다 심고 시트·블록·바늘만 셀 종류별로 끼운다. 보기 페이지의 '블록'·'회전'으로 각 블록을 나사 축(시트 법선) 기준으로 돌려 볼 수 있고, 검사 범위(옆 바늘·바닥 0.3 mm) 밖은 주황색으로 표시한다.
- 재질: Al 6061(몸체·뚜껑·뒷판 흑색 아노다이징), SUS 303(블록·누름판), PEEK(시트·인서트), FR-4(PCB), BeCu/W(바늘), 금 도금(스프링 핀). 발주 전 초안이다.
- One block per needle: a straight Ossila needle (W A1/B1, BeCu C1) lies in the top groove of a SUS 303 block 8 × 6 × 2 and is clamped by a SUS plate 8 × 6 × 1 and a single M2 × 6 screw, which is also the rotation axis: loosen, turn the block by hand (±15°) to put the tip on the pad, tighten. The block sits on a sloped PEEK seat Ø6.0 (12° or 10°) in a Ø6.2 recess of the cavity floor, clear of the aluminium.
- Current path: a Mill-Max 0929-7 spring pin on the rear PCB (FR-4 1.6) passes through the body and seat and presses the block bottom → block → needle → pad. No wires or solder inside the cell. Wafer rear: four Mill-Max 0908-7; outputs: six SMA (CH1–6) and JST-SH 6-pin (I2C + NTC); SHT45 soldered on the PCB (rear pocket of the body).
- Ten sites (2T 4 + 3T mid 2 + single 4); all ten spring pins stay on the PCB and only seats, blocks and needles change per cell. In the viewer, 'Block' + 'Turn' rotate a block about its screw axis (seat normal); values outside the checked range (neighbour needle or floor 0.3 mm) turn orange. Draft, not ordered.

## v6.0 rev B (2026-11-06) — 이전 판 / earlier version ([v60.html](https://donghyeonlee98.github.io/beamline-cell-3d/v60.html))

- 몸체 Al 80 × 77 × 19 (X −45…35), 뚜껑 3 → 전체 22. 바늘은 Ossila T3008 곧은 핀 Ø0.508 × 32를 PEEK 클램프 블록(구멍 Ø0.55 +0.03/0, M2 세트스크류 + 황동 패드)에 꽂아 ±Z 경사 받침(12°, M2 탭 2열 × 11, 피치 3) 위에 M2×10으로 고정한다. 블록 4종(U 1구멍, M3 3구멍, S2U/S2L 2구멍)으로 2T·3T·싱글을 다 덮는다. 예압은 바늘을 밀어 넣는 양으로 준다(0.3 mm 눌림 = 1.44 mm). 바늘 꼬리는 ±Z 벽 통로로 바깥 주머니에 나와 거기서 연결한다(통로는 진공 그리스로 밀봉 예정).
- 뚜껑은 M3×8 손나사 4 + 다월 2 + 실리콘 0.5 가스켓으로 떼어 낸다. PET 12 µm 필름은 뚜껑 창 턱 뒷면(Y −2.3, v4.8과 같은 위치)에 3M 467MP로 한 번만 붙인다. 뚜껑 +X 쪽은 검출기 스나우트 50° 포락으로 깎았다(Ø10 × 12 끝 + Ø20 몸통, 시료에서 3 mm, +X 수평 20–50°에서 겹침 0).
- SHT45(Adafruit 5665) 보드가 셀 안 −X 쪽(X −30.1)에 들어가고, 배기 블록 v2의 같은 자리에는 MS8607(압력)이 간다. N₂ 입·출구는 −X 옆면 M5(원터치 Ø4).
- 검사(json `checks`): 새 간섭 0, 가스 홍수 누설 0, 빔 9 광선·검출기 315 광선 차단 0, −X 빛 45° 열린 각 51°, 바늘–필름(테이프 포함) ≥ 0.34, 뚜껑–클램프 나사 머리 1.0, 벽 < 1 mm 없음, 가스 21.4 mL, 셀 317 g. 발주 세트 15종(V60 9 + v4.8 그대로 6). 열린 것: Grace 스나우트 각(20–40 vs 45–50)·끝 형상, N₂ 입·출구가 둘 다 −X, 텅스텐 꼬리 크림프, 가스켓 띠 재단.
- Body Al 80 × 77 × 19 (X −45…35) + 3 mm lid = 22 overall. Needles are straight Ossila T3008 pins Ø0.508 × 32 held in PEEK clamp blocks (Ø0.55 +0.03/0 hole, M2 set screw on a brass pad) that sit on ±Z inclined ledges (12°, two rows of 11 M2 taps at 3 mm pitch) with an M2×10 screw. Four block types (U one hole, M3 three holes, S2U/S2L two holes) cover 2T, 3T and single cells. Preload is set by how far the needle is pushed through the clamp (0.3 mm deflection = 1.44 mm). The needle tails leave through Ø1 passages in the ±Z walls into outer pockets, where they are connected (passages to be sealed with vacuum grease).
- The lid comes off with four M3×8 thumb screws, two dowels and a 0.5 mm silicone gasket. The PET 12 µm film is taped once (3M 467MP) to the rear face of the lid's window ledge (Y −2.3, same plane as v4.8). The +X side of the lid is cut to the 50° detector-snout envelope (Ø10 × 12 tip + Ø20 body, 3 mm from the sample, horizontal on +X, no overlap at 20–50°).
- An SHT45 board (Adafruit 5665) sits inside the cell at −X (X −30.1); the exhaust block v2 takes an MS8607 (pressure) in the same footprint. N₂ in and out through M5 push-in fittings on the −X face.
- Checks (json `checks`): no new clash, gas flood fill with 0 leaking cells, 9 beam rays and 315 detector rays unblocked, −X light at 45° open to 51°, needle–film margin ≥ 0.34 incl. tape, lid–clamp-screw-head 1.0, no wall under 1 mm, gas volume 21.4 mL, cell 317 g. Order set of 15 CNC parts (9 new V60 + 6 unchanged from v4.8). Open: Grace's snout angle (20–40 vs 45–50) and tip shape, both N₂ ports on −X, crimps for tungsten tails, gasket-strip cutting.

## v4.8 (2026-11-05) — 이전 판 / earlier version ([v48.html](https://donghyeonlee98.github.io/beamline-cell-3d/v48.html))

- 텐트 틀 Al 지붕 0.8, 틀 5.8 mm. PET 필름은 가라앉은 창 안 Y −2.3, 턱 뒤에 붙여 가스가 필름을 턱에 누른다. 검출기 20–40°, 2–3 mm 접근용. −X 우물 벽 45° 경사. 가스는 건조 N₂ (Ø4 PU 피팅 그대로, 1/4"→Ø4 어댑터 필요). 11/05 14:00 텐트 틀 +X 틈 수정(블록 + 어깨, 기밀). 가스 포트는 v4.7과 같다. 형상 확정은 주문 검토 뒤.
- Tent frame Al roof 0.8, frame 5.8 mm. The PET film sits in a sunken window at Y −2.3, glued behind the ledge so the gas presses it onto the ledge. Allows the detector snout at 20–40°, 2–3 mm. The −X well wall is cut at 45°. Gas is dry N₂ (Ø4 PU fittings unchanged; a 1/4"→Ø4 adapter is needed). 11/05 14:00: +X gap of the tent frame fixed (block + shoulders, gas-tight). Gas ports are the same as v4.7. Final geometry waits for the order review.

## v4.7 rev A

- 3T 누름 판(홈 11)·멈춤 링을 2T와 같이 쓴다. FS5용 Al 변환판 60×60×6 (M4 48×48 + M3 40×40). 배기 관 경로(엘보 → 배기 블록)는 미해결.
- 3T hold-down plate (11 grooves) and stop ring shared by 2T and 3T; Al adapter plate 60×60×6 for the FS5 (M4 48×48 + M3 40×40). Exhaust-tube route (elbow → exhaust block) still open.

## v4.6m 기준 설명 / notes from v4.6m

- **재질 표현**: 몸체 Al 6061 흑색 아노다이징, 인서트·탐침 블록·덮개·멈춤 링 PEEK 자연색, 누름 판·텐트 틀 Al, BeCu 바늘, 금 도금 스프링 핀, Ag 패드, PET 12 µm 필름 텐트. 색·질감은 재질 기준 표현이고 형상은 설계 모델(STEP 치수)이다.
- **보기**: 셀 5종 (탠덤 3T 기본 / 탠덤 2T 뒤 빛 퍽 / 2T 어두운 마개 / 싱글 ITO / 싱글 FTO), 비스듬히·정면·탐침 확대·웨이퍼 확대·단면·뒷면·판·브래킷, 분해 슬라이더, X 단면 슬라이더, 필름 텐트·Grace 판·배기 블록·커넥터 브래킷·선 켜고 끄기, 부품을 누르면 CAD 이름과 재질, 두 번 누르면 그 점을 중심으로 회전. 주소 끝 `#3t&probe`처럼 셀과 보기를 지정할 수 있다.
- **점검 (CAD)**: 검출기 315 광선 차단 0, 검출기 쪽 최소 여유 0.517 mm (누름 판).
- **Materials**: black-anodised Al 6061 body; natural PEEK insert, probe blocks, covers and stop ring; Al hold-down plate and tent frame; BeCu needles; gold-plated spring pins; Ag pads; PET 12 µm film tent. Colours follow the real materials; geometry is the design model (STEP dimensions).
- **Viewer**: 5 cells (tandem 2T with rear light puck / tandem 2T with dark plug / single ITO / single FTO / tandem 3T); 3/4, front, probe close-up, wafer close-up, section, back and plate + bracket views; explode and X-section sliders; toggles for the film tent, Grace plate, exhaust block, connector bracket and wires; tap a part for its CAD name and material, double-tap to orbit around it. URL hash such as `#3t&probe` picks cell and view.
- **Checks (CAD)**: 315 detector rays, 0 blocked; minimum detector-side clearance 0.517 mm (hold-down plate).

이전 판 (v3.3, v4.3.1 albedo, PL N₂ 셀, RBC-2EP): [v33.html](https://donghyeonlee98.github.io/beamline-cell-3d/v33.html). 아래는 그 판의 설명이다.
Earlier versions (v3.3, v4.3.1 albedo, PL N₂ cell, RBC-2EP): [v33.html](https://donghyeonlee98.github.io/beamline-cell-3d/v33.html). The notes below describe that page.

## 한국어

APS 2-ID-D 빔라인 시료 셀 v3.3 — 25 mm 셀을 자르지 않고 통째로 장착. 뒷면 스프링 핀 4 + 앞면 바늘 탐침 4 (3T: 6). 몸체 뒷면 M4 4개, 48 × 48 mm = Nextron RBC-2EP와 같은 구멍 배치 → 판 하나로 둘 다 단다. CPI/PET 필름 텐트 안에 He. PCB 없음.

- **기체·탐침**: He는 윗면 (+x)으로 들어가 아랫면 피팅으로 나가 SHT45가 든 배기 T로 간다. 텐트 11.9 mL, 50 mL/min에서 3τ = 43 s. 웨이퍼 아래 NTC. 바늘 EverBeing BC20-2000 BeCu Ø0.5 (0.5 mm에서 0.2 N).
- **v4.3.1 albedo (옵션)**: 뒤 창 Ø16 둥근 창 유지 + 940 nm LED 퍽(Grace 판 Ø33 구멍 필요). 확산판 Ø20을 웨이퍼 쪽 Y 10.5로 당기고 몸체 뒷면에 Ø20 카운터보어를 파서 같은 확산판 휘도에서 가운데 조도 +55 % (구석 균일도는 그대로). 기본은 어두운 마개이고 이제 Ø29 턱 + M2×4 두 개로 퍽과 같은 탭에 나사 고정(실리콘 패드 1.0 → 0.7 눌림, 공차 ±0.15에서도 예압 > 0). 마개 뒷면 가운데 M3 탭은 뽑는 손잡이. 퍽 탭은 r 12.0, 원판 공구 구멍 Ø3.2. 보기: “뒤 빛 퍽 ↔ 마개” 토글, “v4.3.1 뒤에서” 버튼 (탠덤 2T만).
- **PL N₂ 셀**: FS5 SC-10 자리용 56 × 62 × 8, 같은 인서트·틀·블록·DB15, N₂ 위 입구·옆 출구, 높이 85 mm. 점선 상자 = FS5형 시료 칸 개략 120 × 180 × 100 (사진 추정 ±30 %), 옆벽 타원 = 거울 자리 (가정).
- **점검 (CAD)**: 간섭 0, 검출기 315 광선 차단 0, 바늘 여유 0.51 mm, 우물 0.70 (웨이퍼 0.3–0.6 mm).
- **모델**: 탠덤 2T (KIER, 핀 4 + 바늘 4), 싱글 (유리 1.1 mm용 인서트, 핀 없음, 바늘 4), 탠덤 3T (mid 2바늘 블록 추가, 바늘 6), RBC-2EP 챔버를 같은 Grace 판·브래킷에 단 모습, 이전안 평판 셀 v2 (10/27, 회색, v3.3로 대체). v3.3 (최종): SHT45를 셀 밖 배기 T (40 mm 아래)로, 출구 홈 없앰, 웨이퍼 아래 NTC, BC20-2000 바늘 + V홈 블록·2 mm 덮개. DB15: 1–4 뒷면 핀, 5–8 앞 바늘, 9–10 NTC, 11–12 PD 예비, 13–14 mid, 15 실드.
- **흐름 시각화**: 기체 입구→출구 애니메이션, 배선 경로 색 = DB15 핀 그룹 (“흐름” 버튼, 주소 끝 #wc_3t&flows).
- **보기**: 끌어서 회전, 분해 슬라이더, 필름 텐트 / Grace 판·브래킷 켜고 끄기, 빔·빛·검출기 방향 (X선 +y 수평, 광 −x 45°, 검출기 +x 60°), He 흐름 화살표 (기체), 부품을 누르면 이름.
- **RBC-2EP 챔버**: 업체 외형의 바깥 크기만 상자로 그린 포락선이다 (몸체 62 × 62 × 34.6 mm + 위·아래 포트 자리, 뒷면 M4 탭 4개 48 × 48). 업체 STP의 내부·창·측면 관은 넣지 않았다.
- **가정·미확인**: KIER 뒷면 패드 크기·웨이퍼 두께, Grace 새 판 도면, 검출기 각도·거리, 셀 중심 높이 111 mm.
- 형상은 설계용 모델(STEP과 같은 치수)이며 제작도는 아니다.

## English

APS 2-ID-D beamline sample cell v3.3 — 25 mm cell mounted whole; rear 4 spring pins + front 4 (3T: 6) needle probes; back face 4 × M4 on 48 × 48 mm = same pattern as the Nextron RBC-2EP → one holder plate for both; CPI/PET film tent with He; no PCB.

- **Gas, probes**: He in at the top (+x), out through a bottom fitting to an exhaust tee carrying the SHT45; tent 11.9 mL, 3τ = 43 s at 50 mL/min; NTC under the wafer; needles EverBeing BC20-2000 BeCu Ø0.5 (0.2 N at 0.5 mm).
- **v4.3.1 albedo (option)**: round rear window Ø16 kept + 940 nm LED puck (needs a Ø33 hole in Grace's plate). The diffuser Ø20 is pulled toward the wafer to Y 10.5 and the body back gets a Ø20 counterbore: at equal diffuser radiance the centre irradiance is +55 % (corner uniformity unchanged). The default dark plug is now screwed on the puck's M2 taps (Ø29 lip, 2 × M2×4; the 1.0 silicone pad is squeezed to 0.7, preload stays above 0 over the ±0.15 stack). A centre M3 tap in the plug back is the pull handle. Puck taps at r 12.0, Ø3.2 tool-access holes in the puck's Al disc. Viewer: “rear puck ↔ plug” toggle and “v4.3.1 rear view” button (tandem 2T only).
- **PL N₂ cell**: 56 × 62 × 8 for the FS5 SC-10 slot; same insert, frame, probe blocks and DB15; N₂ in at the top, out at the side; 85 mm tall. Dashed box = sketch of the FS5-type compartment 120 × 180 × 100 (photo estimate ±30 %), side-wall ovals = mirror positions (assumed).
- **Checks (CAD)**: clash 0, 315 detector rays 0 blocked, needle margin 0.51 mm, well 0.70 for 0.3–0.6 mm wafers.
- **Models**: tandem 2T (KIER, 4 pins + 4 needles), single cell (insert for 1.1 mm glass, no pins, 4 needles), tandem 3T (extra two-needle mid block, 6 needles), the RBC-2EP chamber on the same Grace plate and bracket, and the earlier flat cell v2 (10/27, greyed out, superseded by v3.3). v3.3 (final): SHT45 moved out to an exhaust tee 40 mm below, no slot, NTC under the wafer, BC20-2000 needles in V-groove blocks with 2 mm covers. DB15: 1–4 rear pins, 5–8 front needles, 9–10 NTC, 11–12 PD spare, 13–14 mid, 15 shield.
- **Flow view**: animated He path from inlet to outlet; wiring routes coloured by DB15 pin group (“flows” button, or #wc_3t&flows in the URL).
- **Viewer**: drag to rotate, explode slider, film tent / Grace plate + bracket toggles, ray directions (X-ray along +y, light from −x at 45°, detector +x at 60°), He flow arrow (gas toggle), tap a part for its name.
- **RBC-2EP chamber**: drawn only as the vendor's outer envelope (body 62 × 62 × 34.6 mm plus top/bottom port zones as boxes, 4 × M4 taps on 48 × 48 at the back). No internal detail, window or side tubes from the vendor model.
- **Assumed / not yet confirmed**: KIER rear pad size and wafer thickness, Grace's new plate drawing, detector angle and distance, cell centre height 111 mm.
- The geometry is a design model (same dimensions as the STEP), not a manufacturing drawing.

### What we ask Grace

1. Reprint your vertical plate ×2 with 48 × 48 mm Ø4.5 holes, 7 mm from the top (plate top = pattern centre +31). Our body top is at +33 and the connector bracket sits above it.
2. Illumination from −x: our side is open to 73° from the normal; the spot needs ≥ 11 × 15 mm at 45°.
3. Detector assumed on +x, 45–75° from the normal, azimuth ±30°: please confirm angle and distance.
4. He supply: two 4 mm tube lines to the film tent.
5. XBIC: your chopper and grounding convention.

## 파일 / Files

- `index.html` — v8.2b r8 보기 (`v82r8.html`과 같고, 이전 판 링크만 v62c·v60·v48·v33로 이어짐, 11/12) / v8.2b r8 viewer (same as `v82r8.html`, earlier-version links point to v62c / v60 / v48 / v33)
- `v62c.html` — v6.2c 보기 (11/12까지의 index.html, three.js 0.160) / v6.2c viewer (index.html until 11/12)
- `models/v62_*.glb`, `models/v62_meta.json` — v6.2 셀 5종 GLB, 부품 재질·층, 자리별 회전 축(B0, U)과 검사 범위 (`make_viewer_meta_v62_261107.py`가 설계 폴더의 json에서 만듦) / the five v6.2 GLBs, per-part material and layer, per-site rotation axis and checked range
- `models/lid_b3b.glb` — B3b rev1 뚜껑 / B3b rev1 lid
- `models/lid_b3.glb`, `models/lid_b3l.glb`, `models/lid_b3_info.json` — B3 / B3L 슬롯 뚜껑 (뚜껑·테이프·필름 3개 노드), 필름 높이와 검출기 거리 D (`make_viewer_lid_b3_261108.py`) / B3 and B3L slot lids, film height and detector distance D
- `models/v62_min.glb`, `models/v62_full.glb`, `models/v62_sets.json` — 최소 세트 모델(2T 빌드, 빈 리세스 6곳), 전체 세트 모델(3T 빌드 + 싱글 자리 시트 + 따로 놓은 추가분), 추가분 표시와 비교 표 숫자 (`make_viewer_sets_v62c_261107.py`) / minimal- and full-set models, extra flags and comparison numbers
- `v82r8.html`, `models/v82r8_*.glb`, `models/v82r8_*_meta.json` — v8.2b r8 보기 + 문제점·해결 표시 (11/11) / v8.2b r8 viewer with open and solved problem markers
- `v82r6.html`, `models/v82r6_*.glb`, `models/v82r6_*_meta.json` — v8.2b r6 보기 + 문제점 표시 (11/11) / v8.2b r6 viewer with problem markers
- `v82.html`, `models/v82_*.glb`, `models/v82_*_meta.json` — v8.2b 보기, 3T / 2T 전환 (11/10) / v8.2b viewer with a 3T / 2T switch
- `v8.html`, `models/v8*.glb`, `models/v8*_meta.json` — v8 검토안 보기 (11/09) / v8 review viewer
- `v60.html`, `models/v60_*.glb`, `models/v60_meta.json` — 이전 v6.0 rev B 보기 / earlier v6.0 rev B viewer
- `v48.html`, `models/v48_*.glb`, `models/v48_meta.json` — 이전 v4.8 보기 / earlier v4.8 viewer
- `v33.html` — 이전 판 보기 (three.js r128) / earlier viewer (three.js r128)
- `models.js` — base64 GLB 모델 (`window.BC_GLB`). 싱글·3T·RBC-2EP는 탠덤 2T와 다른 부품만 담고 나머지는 2T에서 가져온다 / base64 GLB models; the single, 3T and RBC-2EP entries hold only the parts that differ from tandem 2T, the rest is reused from it
- `README.md` — 이 문서 / this file


## v4.8 (2026-11-05)

Grace(빔라인) 답: 검출기는 시료 법선에서 20–40°, 시료에서 2–3 mm. 그래서 필름을 가라앉혔다: 블록 위는 Al 지붕 0.8, 창 X −12.5…24.9 × Z ±17만 Y −2.3까지 파고 PET 12 µm를 턱 뒤에 양면 테이프로 붙인다(니들 생크 꼭대기 −1.86). 스나우트(원통) 최소 거리 20°에서 Ø10 5.1 / Ø20 6.9 mm(v4.7 7.9 / 9.0). He 대신 건조 N₂. 모델 `models/v48_*.glb`.

- 11/05 14:00 텐트 틀 +X 틈 수정 (필름 뒤 블록 + 어깨, 가스 누설 0; 모델 `models/v48_*.glb` 다시 만듦).
