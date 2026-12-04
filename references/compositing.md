# Compositing

합성은 소스 정렬, 변환, 마스크, 블렌딩, 광원, 질감 순서로 설계한다. 원본과 VFX는 같은 시간축·프레임레이트·픽셀 종횡비를 사용해야 한다. Perspective나 Depth가 필요한 경우 2D 스케일만 조정하지 말고 카메라·트래킹·소실점의 근거를 먼저 확인한다.

권장 순서는 `source alignment → transform → matte/mask → base color → shadow/contact → light wrap → grain → final glow`다. Light Wrap은 피사체 가장자리와 배경의 광원 방향이 일치할 때만 약하게 적용하고, Grain은 마지막 단계에서 전체 샷의 질감으로 통일한다. 블렌딩 모드와 opacity를 임의로 바꾸지 말고 전후 프레임으로 확인한다.

| 점검 | 기준 |
|---|---|
| 정렬 | 눈·손·윤곽 등 기준점이 원본과 일치 |
| 깊이 | 피사체 앞뒤 관계와 그림자 방향이 일관됨 |
| 광원 | 하이라이트·반사·Light Wrap 방향이 동일 |
| 질감 | 노이즈 크기와 색상이 레이어마다 따로 보이지 않음 |
| 가장자리 | halo, fringe, premultiplied 검은 테두리 없음 |

## LogC 컴프에 그린스크린 인물 + CG 세트 (실전 값)

LUT·컷 감마 조정 레이어가 맨 위에 있는 LogC 컴프에서는 그 아래 모든 효과가 LogC 코드 값을 바꾼다. 화면(Rec.709)에서 원하는 변화를 LogC 값으로 바꿔서 넣는다. 계산 방법과 스크립트는 [flareu-lut-logc](https://github.com/actorgunmin-cmd/flareu-lut-logc)의 `references/composite-in-logc.md`, 22컷 레이어 구성은 [flareu-bg3d](https://github.com/actorgunmin-cmd/flareu-bg3d)의 `references/after-effects.md`.

| 효과 | 넣는 법 | 하지 말 것 |
|---|---|---|
| Rec.709 배경 판 | LogC 되돌림 레이어를 복제해 소스만 바꾸고 조정 레이어를 끈다. 복제본의 키프레임은 원래 컴프 시간으로 다시 쓴다 | 판을 LUT 아래에 그냥 넣기 (색이 두 번 먹는다) |
| 인물 그림자 | 조정 레이어 Levels(채널별 출력 블랙·화이트, 감마) + 루마 매트, 세기 = 불투명도. 값은 선형 곱하기를 컷 되돌림 LUT로 LogC로 보내 맞춘다 | 검은 단색 + 불투명도 (LogC 블랙 아래로 눌린다) |
| 그림자·그레인 매트 | 배경 판이 렌즈 심도로 흐리면 매트도 같은 렌즈로 흐린다 | 선명한 매트를 흐린 판 위에 (밝은 선이 보인다) |
| 초록 번짐·그레인 | 차이를 담은 영상을 Linear Light로, 불투명도 = 양 | 0.5 회색 둘레로 만들기 — **16 bpc Linear Light 중립은 127/255** |
| 인물 색 | 조정 레이어(Levels + Channel Mixer), 매트 = 정리한 키. 목표는 LUT를 거친 화면에서 정한다 | Rec.709 화면을 보며 눈으로 Lumetri 맞추기 |
