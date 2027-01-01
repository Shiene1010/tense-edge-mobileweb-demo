# Tense Edge 모바일웹 데모

타겟표현을 영상으로 상황을 보고 동시에 들리는 소리를 익힌 후, 정확한 폼을 익히게 하는 콘텐츠 개발

- 배포: https://tense-edge-mobileweb-demo.pages.dev/ (Cloudflare Pages, main 푸시 시 자동 재배포)
- 흐름: 시작 이미지 → 영상+소리 한 번 → 따라 말하기 → 폼 확인 → 다음 표현
- 말해봐요: 마이크 수락 먼저, "Draw the curtains"를 들은 것으로 치고 영상+소리 한 번
- 소리: TTS 평문 1회. SSML은 data.json 데이터로만 보관(음성 합성에 직접 넣지 않음)
- 표현: 창가 현재진행형 4개 (he is playing / she is riding / they are walking / it is raining)
