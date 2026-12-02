# SIU Penalty

브라우저 승부차기 게임. 골대를 눌러 조준하고, 공의 타격 지점을 누른 뒤 게이지를 누르고 있다가 떼면 슛. 5번 중 3골이면 다음 스테이지. 아이템(파워 2배, 공 3개)은 게임당 3개씩이며 스테이지를 넘어가도 이어짐. 파넨카 버튼은 가운데로 바로 칩슛. 한국어·영어 전환과 「?」 설명서 제공.

- 실행: https://cr7myidol.github.io/siu-penalty/
- 구성: `index.html` 한 파일 (Canvas, 외부 라이브러리 없음)
- 물리: 실제 규격(골대 7.32 × 2.44 m, 11 m)에서 중력·공기 저항·회전(마그누스)으로 공 궤적 계산, 키퍼는 반응 시간과 이동 속도로 닿는 범위 계산
- 그림: `art/` 의 배경·선수·공은 AI 이미지 생성으로 만든 것 (실존 인물 아님). `art/face.jpg` 만 팬 페이지용 보도 사진이며 저작권은 권리자에게 있음
- 참고: 공 저항·바운드 계수와 회전에 의한 휘어짐(마그누스) 공식은 [BazkieBumpercar/GameplayFootball](https://github.com/BazkieBumpercar/GameplayFootball) (Unlicense) 의 공 모델(`ball.cpp`)을 옮긴 것
