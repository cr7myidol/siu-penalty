# SIU Penalty

브라우저 승부차기 게임. 조준 → 공 타격 지점 → 누르고 있으면 차오르는 파워(떼면 슛) 순서, 예상 궤적 점선 표시, 5번 중 3골이면 다음 스테이지 (스테이지마다 키퍼 예측률·선방 범위·게이지 속도 상승).

- 실행: https://cr7myidol.github.io/siu-penalty/
- 구성: `index.html` 한 파일 (Canvas, 외부 라이브러리 없음)
- 물리: 실제 규격(골대 7.32 × 2.44 m, 11 m)에서 중력·공기 저항·회전(마그누스)으로 공 궤적 계산, 키퍼는 반응 시간과 이동 속도로 닿는 범위 계산
- 사진: `keeper.jpg` — Wikimedia Commons 「Iker Casillas (2007) (cropped).JPG」, Florian K, CC BY-SA 3.0. `kicker.jpg` — 팬 페이지용 보도 사진, 저작권은 권리자에게 있음
- 참고: 공 저항·바운드 계수는 [BazkieBumpercar/GameplayFootball](https://github.com/BazkieBumpercar/GameplayFootball) (Unlicense) 의 공 모델 값 사용
