# Troubleshooting

문제 해결은 `소스 → 시간축 → 매트 → 색상 → 효과 → 출력` 순서로 진행한다. 한 번에 여러 변수를 바꾸지 말고 증상을 재현하는 최소 프레임을 고정한다.

| 증상 | 진단 순서 |
|---|---|
| MCP timeout | 연결 상태와 catalog 재조회 후 작은 read operation부터 재시도 |
| unknown operation | operation을 추측하지 말고 ae_catalog에서 현재 이름 확인 |
| offline footage | Windows 경로·파일 존재·footage 해석을 확인 |
| 검은 화면 | source 연결, alpha interpretation, matte mode 확인 |
| halo/fringe | Straight/Premultiplied, choke, feather, color spill 확인 |
| timing 오류 | comp fps와 in/out, keyframe time, work area 확인 |
| 렌더 불일치 | preview가 아닌 실제 output module과 프레임 확인 |
| 품질 회귀 | 이전 통과 프레임과 동일 조건으로 재렌더 |
| 다시 만든 `.mov`가 불투명한 검정 | AE가 불러온 `.mov`를 잠그고 경로별로 색인을 캐시한다. 같은 경로에 덮어쓰지 말고 새 폴더 이름에 쓴 뒤 소스를 교체 |
| 컷 중간에 색이 튄다 | 복제한 색 변환 레이어의 `startTime`을 옮겨 키프레임(컷 감마)이 같이 밀림. 키를 원래 컴프 시간으로 다시 쓴다 |
| Linear Light 레이어가 화면을 살짝 밝힌다 | 16 bpc 중립은 127/255. 0.5 회색은 1/255 밝힌다 |
| 저장한 프레임 파일이 비어 있음 | `saveFrameToPng`는 비동기. 파일이 다 쓰일 때까지 기다린 뒤 읽는다 |
| 스크립트 뒤 AE가 경고창에 막힘 | 잡지 않은 오류. 스크립트 전체를 try/catch로 감싸고 로그 파일에 쓴다 |
| 4K 프레임을 많이 뽑자 메모리가 찬다 (60 GB) | 몇 장마다 `app.purge(PurgeTarget.ALL_CACHES)` |
| 흐린 배경 위 그림자에 선명한 밝은 선 | 매트를 선명한 렌더의 깊이로 그렸다. 배경 판과 같은 렌즈로 흐린다 |
| 인물이 갑자기 소품·블록에 잘린다 | 정리한 키 레이어가 원래 키와 다른 위치·크기로 옮겨져 있다. 짝 레이어끼리 위치·크기를 비교 |
| CG로 바꾼 소품 둘레에 배경이 비치거나 인물 조각 | 키에 진짜 소품 모양 구멍이 남았다. 구멍을 주변 인물로 채운 키를 만들고 CG 소품을 위에 얹는다 |
| `AfterFX.exe -m`으로 띄운 두 번째 AE가 조용히 실패 | `AfterFX.com -m -noui -r 스크립트`, 스크립트 첫 줄에서 열린 프로젝트가 있으면 중단 |
