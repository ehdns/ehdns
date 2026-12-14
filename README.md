 나만의 캠퍼스 핫스팟

가톨릭대학교 성심교정에서 저에게 의미 있는 세 장소를 소개하는 사이트입니다.
단순한 목록 대신, 캠퍼스 지도 위에서 장소를 직접 탐험하는 방식으로 만들었습니다.

- GitHub Pages URL: https://ehdns.github.io/ehdns/

페이지별 스타일
각 페이지마다 다른 색이 적용되도록 했습니다.

프론트페이지

- 의도한 분위기: 탐험의 출발점.
  지도가 주인공이어야 해서 배경과 글자는 최소한으로 두었습니다.
- 적용한 class: `.page-home`
- 적용한 CSS

css
body.page-home { background-color: #f7fafc; }  
body.page-home h1 { color: #2b6cb0; }          
```

- 이 페이지만의 구현: 지도 위 보물찾기
  - `.campus-map-container` → `position: relative` (핀들의 기준점)
  - `.map-target` → `position: absolute` + `%` 좌표로 건물 위에 배치
  - `.treasure-box` → 평소엔 `opacity: 0`, 마우스를 올리면 나타나는 말풍선
  - `cursor: url()` → 지도 안에서는 탐험가 커서, 장소를 찾으면 만세 커서로 변경

콘서트홀 (concerthall.html)

- 의도한 분위기: 낡은 목관악기와 따뜻한 조명이 떠오르는 크림 + 딥 브라운 톤으로 잡았습니다.
- 적용한 class: `.page-concert`
- 적용한 CSS

css
body.page-concert { background-color: #FDF5E6; }  
body.page-concert h1 { color: #D2691E; }        
body.page-concert h2 {
  background-color: #F5DEB3;                      
  color: #8B4513;                                 
}
body.page-concert p, body.page-concert li { color: #5C4033; } 
body.page-concert .bottom-nav a { background-color: #D2691E; }


김수환관 (K-hall.html)

- 의도한 분위기: 하루 종일 머무는 공간이라 편안하게 볼 수 있는 톤으로 잡았습니다.
- 적용한 class: `.page-khall`
- 적용한 CSS

css
body.page-khall { background-color: #F4F9F4; }  
body.page-khall h1 { color: #2A9D8F; }          
body.page-khall h2 {
  background-color: #D1E8E2;                    
  color: #197278;                               
}
body.page-khall p, body.page-khall li { color: #2F4F4F; }
body.page-khall .bottom-nav a { background-color: #2A9D8F; }


스머프 동산 (smurfs.html)

- 의도한 분위기: 사진 속 풍경을 그대로 옮겨 배경은 하늘색, 강조 박스는 잔디색으로 대비를 주었습니다.
- 적용한 class: `.page-smurfs`
- 적용한 CSS

css
body.page-smurfs { background-color: #F0F8FF; }  
body.page-smurfs h1 { color: #0288D1; }          
body.page-smurfs h2 {
  background-color: #C8E6C9;                     
  color: #2E7D32;                                
}
body.page-smurfs p, body.page-smurfs li { color: #154360; }
body.page-smurfs .bottom-nav a { background-color: #0288D1; }


모바일 스타일

- 적용한 @media 조건: `@media (max-width: 600px)`
  (화면 가로 너비가 600px 이하일 때만 적용 = 스마트폰)

  이 조건이 작동하려면 모든 HTML의 `<head>`에 뷰포트 태그가 있어야 합니다.
  이게 없으면 스마트폰이 화면을 980px로 가정해 버려서 조건에 걸리지 않습니다.

html
<meta name="viewport" content="width=device-width, initial-scale=1">
```

- 모바일에서 특별히 바뀌는 부분과 이유

  지도 핫스팟: 투명한 영역 + 마우스를 올리면 말풍선 
  보물상자 이미지(box.png) + 터치 시 바로 이동 -> 스마트폰에는 `:hover`가 없어서 숨겨진 영역을 찾을 방법이 없음 
 `display: none` 호버가 없으니 띄울 수 없고, 250px 말풍선은 좁은 화면을 넘침 
 커스텀 커서: 탐험가 / 만세 캐릭터 해제 -> 마우스 포인터 자체가 없음 
 사진  가로 2단  세로 1단 -> 좁은 화면에서 2단은 사진이 너무 작아짐 
 하단 이동 버튼:  가로 2개 + 세로로 꽉 차게 (높이 48px 이상) => 손가락은 마우스보다 뭉툭해 터치 영역이 커야 한다고 생각했기 때문
 안내 문구: "커서로 찾아 클릭하세요" -> "보물상자를 눌러보세요" 변경 (조작 방법이 다르기 때문)
 글자·여백 변경


- 휴대전화에서 네 페이지를 확인한 결과


  - 프론트페이지: 지도 위 세 곳에 보물상자가 정확히 올라왔고, 상자를 누르면 해당 장소 페이지로 이동했습니다.
  - 콘서트홀: 의도한 바로 페이지 테마 적용이 이루어졌습니다.
  - 김수환관: 처음에는 초록 테마가 적용되지 않았습니다. `<body>` class를 `page-k-hall`로 잘못 적어 CSS의 `page-khall`과 어긋나 있었고, 오타를 고쳐 해결했습니다.
  - 스머프 동산: 사진 2장이 세로로 쌓이고 하단 버튼이 세로로 꽉 차게 표시했습니다.
  - 네 페이지 모두 가로 스크롤이 생기지 않는 것을 확인했습니다.

### 출처

- 웹폰트: Google Fonts — [Gaegu](https://fonts.google.com/specimen/Gaegu), [Gamja Flower](https://fonts.google.com/specimen/Gamja+Flower)
  (손글씨 느낌으로 '누군가가 남긴 탐험 지도' 컨셉을 살리기 위해 사용)
- 캠퍼스 지도 (`cukmap.png`): 네이버 지도의 가톨릭대학교 성심교정 화면을 캡처하여 사용
- 김수환관 사진 (`k1.png`, `k2.png`): [가톨릭대 공식 네이버 블로그](https://blog.naver.com/ilovecuk/221675864799)
- 콘서트홀 외부 사진 (`ch2.png`): [가홍이 블로그](https://m.blog.naver.com/lovecuk/220000651251)
- 레슨실 내부 (`ch1.png`), 스머프 동산 (`sm1.png`, `sm2.png`): 본인 촬영
- 커서·보물상자 이미지 (`rjeek.png`, `ckwdma.png`, `box.png`): (ai 활용 이미지)

## 4주차: JavaScript 실습

- 장소 탐험 페이지: [https://ehdns.github.io/ehdns/week4/](https://ehdns.github.io/ehdns/week4/)
- 통계 페이지: [https://ehdns.github.io/ehdns/week4/statistics.html](https://ehdns.github.io/ehdns/week4/statistics.html)
- 게임 페이지: [https://ehdns.github.io/ehdns/week4/game.html](https://ehdns.github.io/ehdns/week4/game.html)

### 실습 1

- 내가 수정한 부분: 3주차 페이지의 장소 소개를 4주차 장소 선택 화면으로 옮김
게임- 적을 놓쳤을 때 목숨이 줄도록 하고 난이도를 3단계로 변경
- 휴대전화에서 확인한 결과: 미확인 — 휴대전화에서 장소 버튼, 사진, 지도와 가로 넘침을 직접 확인한 뒤 결과를 기록해야 합니다.

### 실습 2

- 데이터 출처 URL / 내려받은 날짜: [국가데이터처 KOSIS 시도별·연령별 취업자 표](https://kosis.kr/statHtml/statHtml.do?orgId=101&tblId=DT_1DA7031S&conn_path=I2), [시도별·연령별 경제활동인구·고용률 표](https://kosis.kr/statHtml/statHtml.do?orgId=101&tblId=DT_1DA7015S&conn_path=I2). CSV 파일은 `week4/data/`에 저장했습니다.
- 데이터 선택 이유 / 대상·기간·단위: 취업을 할 수 있을지 걱정돼 정말 취업난이 심할까 궁금해서 취업 관련 표를 찾아보고, 가장 흥미있는 질문을 할 수 있는 그래프를 선택했습니다.
 취업자 수와 고용률, 지역별 취업자 수 그래프를 찾았고, 대상은 15~29세, 기간은 2026년 2분기입니다. 취업자 수는 4~6월 월별 수치의 평균(천 명), 고용률은 분기 수치(%)입니다.
- 그래프 1: 질문 / 사용한 열 / 그래프 형식과 선택 이유 / 해석:
시도별 취업자 수가 많은 곳의 고용률도 높은가? 취업자 CSV의 `2026.04`~`2026.06` 열 평균과 고용률 CSV의 `고용률(%)`을 사용한 산점도입니다. 두 숫자의 관계를 점의 위치로 비교합니다.
경기도는 취업자 수 평균이 약 964.3천 명으로 가장 많지만 고용률은 45.1%이고, 고용률이 가장 높은 충청북도는 47.9%, 취업자 수 평균은 약 118.7천 명입니다. 취업자 수가 많다고 고용률도 가장 높은 것은 아닙니다. 취업자 수는 인구 규모의 영향도 받으므로 이 비교만으로 원인이나 개인의 취업 가능성을 설명할 수 없습니다.
- 그래프 2: 질문 / 사용한 열 / 그래프 형식과 선택 이유 / 해석:
시도별 청년 취업자 수 규모는 어떻게 다른가? 같은 4~6월 평균을 사용한 가로 막대그래프입니다. 시도 이름이 길고 여러 지역의 크기를 비교하므로 가로 막대를 사용했습니다.
경기도가 약 964.3천 명으로 가장 많고 세종특별자치시가 약 20.7천 명으로 가장 적습니다. 이는 취업자 수 규모 비교이며 고용률 순위와는 다릅니다.
- 필터링·집계·결측치 처리: 연령을 `15 - 29세`로 제한하고, 취업자 자료에서 시도별 `소계`만 남겼으며 전국 합계는 제외했습니다. 4~6월 취업자 수를 산술평균해 고용률 자료의 같은 시도와 연결했습니다. 빈 값과 숫자가 아닌 값은 0으로 바꾸지 않고 해당 행을 제외해 상태 안내에 표시합니다.
- 두 탭 전환 방식: 첫 번째·두 번째 탭 버튼의 클릭과 방향키 입력을 `week4/statistics.js`에서 처리합니다. 선택한 버튼의 `aria-selected`를 갱신하고, 연결된 그래프 패널만 표시합니다.
- 휴대전화에서 두 탭을 확인한 결과: 미확인 — 실제 휴대전화에서 두 탭과 그래프 글씨·범례·화면 넘침을 확인한 뒤 결과를 기록해야 합니다.
- 빈 데이터·잘못된 CSV를 넣었을 때 결과: 통계 페이지에는 CSV 업로드 입력란이 없으며 `week4/statistics.js`가 `week4/data/`의 두 CSV를 자동으로 읽습니다. 원본 CSV는 그대로 두고 Papa Parse를 사용하는 테스트에서 빈 파일은 CSV 형식 오류, 필수 열이 다른 파일은 필요한 열 안내, 올바른 헤더만 있고 데이터 행이 없는 파일은 함께 표시할 지역이 없다는 안내를 확인했습니다. 잘못된 따옴표 형식도 CSV 형식 오류로 표시되고, 숫자가 아닌 값은 0으로 바꾸지 않고 제외되어 확인 사항에 기록됩니다. 실제 파일 교체 없이 임시 테스트 데이터로 확인했습니다.
- Copilot 활용: 장소 선택 페이지와 CSV 통계 그래프의 코드 설명 문장을 다듬는 데 활용했습니다.
대표 질문: papa parser 여는 방법 쉽고 자세히 설명해줘
### 실습 3

- 게임 이름 / 아이디어 / 조작과 규칙: **별빛 순찰대**. 오락실 슈팅 게임 「제비우스」에서 아이디어를 얻었습니다. 방향키 또는 WASD로 움직이고 스페이스바로 발사합니다. 적을 맞히면 100점을 얻고, 적 탄환에 맞거나 적 우주선을 화면 아래로 놓치면 목숨이 줄어듭니다. 피격 후 1.2초 동안은 다시 피해를 받지 않습니다.
- Copilot에게 보낸 첫 질문: “제비우스 같은 게임 만들어줘.”
- 추가 수정 요청과 개선한 점: 점수에 따라 계속 세분되던 난이도를 쉬움·중간·어려움의 3단계로 줄여 달라고 요청했습니다. 500점부터 중간, 1,000점부터 어려움이 됩니다. 적을 화면 아래로 놓쳐도 목숨이 줄지 않아 게임이 끝나지 않던 문제를 고쳐, 적을 놓쳤을 때도 목숨이 줄도록 했습니다.
- 직접 확인한 동작: 조작 / 점수 / 종료 / 재시작: 코드에서 키보드 조작과 발사 입력, 적을 맞혔을 때 100점 증가, 목숨이 0이 되면 종료 화면 표시, 재시작 초기화를 확인했습니다. 실제 플레이 확인 결과는 직접 실행한 뒤 기록해야 합니다.
- 휴대전화에서 확인한 결과: 휴대전화에서는 직접 화면에서 조작하는 경우, 하단의 방향키로 이용하는 경우가 다릅니다. 화면을 조작해 바로 자신의 우주선을 움직일 경우, 탄환이 같이 나갑니다. 하단의 방향키를 이용해 이동하는 경우 탄환키를 따로 터치해야 탄환이 나갑니다. 
- 이미지·소리 출처와 이용 조건(사용한 경우): 별도 이미지·음원 파일은 사용하지 않았습니다. 화면과 적 우주선은 Canvas 도형으로 그렸습니다. 게임 아이디어 참고: [제비우스](https://namu.wiki/w/%EC%A0%9C%EB%B9%84%EC%9A%B0%EC%8A%A4).

- ## 5주차 · 나만의 취향 밸런스 게임

- 게임 주소: [https://ehdns.github.io/ehdns/week5/]
게임 이름: 우리 같이 여행 갈 수 있을까?  

게임 소개: 테스트를 통해 같이 여행 갈 친구가 과연 나와 취향이 맞을지 알아볼 수 있습니다.

- 게임의 대상과 주제를 선택한 이유: 연말에 도쿄 여행 같이 여행 갈 친구에게 이 기회를 이용해 의견을 물어보려고
- 기본 예제에 없는 질문 최소 4개: 목적지까지 이동할때, 쇼핑vs음식. 산vs바다,  패키지vs자유, 쇼핑몰vs시장, 숙소 가성비 등
- 직접 만든 결과 이름·설명과 선택의 연결: 여유
- 나만의 표현 한 가지와 구현한 위치: 제목) 우리... 같이 여행가도 괜찮을까? -> 실제로 같이 여행 갈 친구에게 보낼 것이었기에 진심이 담겨있습니다.
- 결과 분류 규칙과 동점 처리: 여유로운 답변을 고르면 0점, 빡센 답변을 고르면 1점으로 계＼(・ω・＼)SAN値！(／・ω・)／ピンチ！ ＼(・ω・＼)SAN치! (／・ω・)／핀치도
- 각 질문에서 여유를 선택하면 `0`, 탐험을 선택하면 `1`로 기록하고, 탐험 답변을 모두 더해 점수를 냅니다. 총 8문항이라 점수 범위는 **0~8점**입니다.
- **0~2점:** `rest` → **느긋한 충전형**

- **3~5점:** `balance` → **여유와 탐험의 균형형**

- **6~8점:** `explore` → **알차게 누비는 탐험형**
탐험 답변이 3분의 1 이하이면 여유형, 3분의 2 이상이면 탐험형, 그 사이면 균형형”으로 분류합니다.

### 저장 설계
- sessionStorage에 저장한 값과 이유: `week5.balance.draft` 키에 닉네임, 현재 질문 위치, 지금까지의 답변을 저장합니다. 테스트를 하다가 페이지를 새로고침하거나 잠시 이동해도 이어서 답할 수 있게 하려는 목적이에요. 탭을 닫으면 보통 데이터가 사라집니다.
- localStorage에 저장한 값과 이유: `week5.balance.history` 키에 완료된 테스트 기록을 저장합니다. 결과와 답변을 브라우저를 닫았다가 다시 열어도 확인할 수 있도록 하기 위해서예요.
- 내 데이터 조회·개별 삭제·전체 삭제 동작: 
- **조회:** `내 저장 데이터 보기`를 누르면 진행 중인 답변(`sessionStorage`)과 완료 기록(`localStorage`)을 화면에 펼쳐 보여줍니다.

- **개별 삭제:** 완료 기록 목록에서 해당 기록의 **이 기록 삭제**를 누르면 그 결과만 지워집니다.

- **전체 삭제:** `테스트 데이터 전체 삭제`를 누르고 확인창에서 동의하면, 현재 탭의 진행 중인 답변과 이 브라우저에 저장된 완료 기록을 모두 지웁니다.
  
### 확인 결과
- 브라우저와 실험 조건:크롬
- 새로고침 / 독립적인 새 탭 / 탭 닫기 비교: 
새로고침하면 현재 탭의 진행 답변은 `sessionStorage`에서 복원되고 완료 기록은 `localStorage`에 남습니다.
별도로 연 새 탭은 보통 진행 답변이 없지만, 탭을 여는 방법에 따라 `sessionStorage`가 복사될 수도 있어요.
탭을 닫으면 진행 답변은 사라지고 완료 기록은 남습니다.
- 중복 저장 / 잘못된 데이터 / 삭제 후 재방문 확인: 완료 처리는 같은 기록 ID가 이미 있으면 다시 저장하지 않습니다. 저장값이 잘못된 JSON이면 해당 키를 지우고 기본값으로 시작합니다. 전체 삭제 후 새로고침해도 완료 기록이 다시 나타나지 않아야 합니다.
- 브라우저 저장값을 신뢰할 수 없는 이유: 사용자가 개발자 도구에서 값을 수정하거나 지울 수 있고, 오래된 버전의 데이터가 남을 수도 있기 때문입니다.
- 적용한 방어 방법: `try/catch`로 저장소 접근 오류를 처리하고, JSON 형식·질문 버전·답변 값·기록 형식을 검사합니다. 완료 기록은 ID로 중복을 막고 최대 20개만 보관합니다. 잘못된 형식의 완료 기록은 화면에 표시하지 않습니다.

### 친구에게 보여줬다면 (선택)
- 친구의 반응:
- 고친 점:

### AI 활용 (사용했다면)
- 도움받은 작업: 코드가 어떻게 동작하는지, 결과 이름
- 대표 질문 한 개: 질문 보고 각각 많이 선택한 결과에 맞는 결과 이름 추천해줘
- 직접 수정·검증한 내용: 친구에게 시켰는데 데이터 저장이 저장소에 안남았는데, 알고보니 친구가 시크릿 브라우저를 사용 중이었었습니다.

## 6주차 · Flask 서버 계산 실습

코드는 `week6/` 폴더에 있습니다. (Python 3.12, conda 환경 `wp6`)

### 실습 1 · 이미지 처리

- Render 주소: (https://ehdns.onrender.com)
  - Render 설정: Root Directory `week6` / Build `pip install -r requirements.txt` / Start `gunicorn app:app --bind 0.0.0.0:$PORT --workers 1 --threads 2 --timeout 120` / `PYTHON_VERSION=3.12.12` / Health Check `/health`
- 로컬 실행:
  ```
  cd week6
  python -m pip install -r requirements.txt
  python -m flask --app app run --debug --port 5000
  ```
- 휴대폰 확인 화면: (스크린샷 추가)
- 내가 수정한 내용:
  - 주제를 '캠퍼스 사진 실험실'로 바꾸고 성심교정 핫스팟(콘서트홀·김수환관·스머프 동산) 사진을 보내도록 안내 문구 수정
  - `/hello`의 기본 이름을 '새 친구'로 바꾸고 인사 아래에 캠퍼스 탐험 환영 문구 추가
  - 결과 화면 제목을 '내가 찍은 캠퍼스 사진(원본) / 서버가 바꾼 캠퍼스 사진(결과)'으로, 완료 문구를 '서버가 캠퍼스 사진을 바꿔 보냈습니다'로 변경
  - 이미지 화면에 TTS 페이지(`/tts`) 링크 추가. Render는 `app.py`만 실행해서 `/tts`가 없으므로(404), `tts_app`으로 실행했을 때만 링크가 보이도록 함
- 브라우저가 보내는 값 / 서버가 돌려주는 값:
  - 보내는 값: `POST /api/process`, `multipart/form-data` — `image`(사진 파일), `operation`(grayscale/blur/edge), `kernel`(3~51 홀수)
  - 돌려주는 값: `200 image/png` 결과 이미지 + header `X-Compute-Ms`(알고리즘 시간), `X-Processing-Ms`(서버 처리 시간), `X-Image-Size`
  - 잘못된 옵션·홀수가 아닌 커널은 `400`, 5 MiB 초과는 `413` JSON 오류
  - FormData 짝: `name="image"` → `request.files.get("image")`, `name="operation"`·`name="kernel"` → `request.form.get(...)`
- 세 처리 방법의 결과: Grayscale은 명암만 남고, Gaussian Blur는 경계가 부드러워지고, Edge Detection은 검은 배경에 건물 윤곽선이 나타남 (스크린샷 추가)
- 크기·커널을 바꿔 측정한 시간 표:

| 사진 크기 | 처리 방법 | 커널 | 결과 크기 | 알고리즘 ms | 서버 ms | 왕복 ms |
|---|---|---|---|---|---|---|
| 작은 사진 | Blur | 3 | | | | |
| 같은 사진 | Blur | 31 | | | | |
| 더 큰 사진 | Blur | 31 | | | | |

### 실습 2 · 서버 TTS

- 실행 명령과 로컬 주소:
  ```
  cd week6
  python -m pip install -r requirements-tts.txt
  python -m piper.download_voices en_US-lessac-low --download-dir models
  python -m flask --app tts_app run --debug --port 5000
  ```
  → http://127.0.0.1:5000/tts
- 사용한 모델 이름·언어·출처: Piper `en_US-lessac-low` (영어) — [Piper](https://github.com/OHF-Voice/piper1-gpl), [모델 카드](https://huggingface.co/rhasspy/piper-voices/blob/main/en/en_US/lessac/low/MODEL_CARD)
- 내가 정한 사용 상황과 추가한 요소: 외국인 친구에게 성심교정 핫스팟을 소개하는 영어 음성 안내. '콘서트홀 / 김수환관 / 스머프 동산' 장소 버튼 3개를 누르면 그 장소의 영어 안내 문장이 입력칸에 들어감 (`templates/tts.html`, `static/tts.js`)
- 서로 다른 문장 두 개의 파형·길이 확인:

| 문장 | 속도 | 서버 생성 시간 | 음성 길이 | WAV 크기 |
|---|---|---|---|---|
| `good luck` | 보통(1.0) | 19.1 ms | 0.77초 | 24.0 KiB |
| 김수환관 버튼 (`This is Kim Sou-hwan Hall. ...`) | 보통(1.0) | 453.4 ms | 5.94초 | 185.5 KiB |

  짧은 문장(0.77초)보다 긴 문장(5.94초)이 음성 길이와 WAV 크기가 모두 크고, 파형도 단어 덩어리가 여러 개로 나뉘어 길게 그려짐

- 생성 시간·음성 길이·WAV 크기가 보이는 결과 화면 스크린샷:

  ![TTS 결과 화면 - good luck](week6/screenshots/tts-result.png)

  ![TTS 결과 화면 - 김수환관](week6/screenshots/tts-khall.png)
- 요청·응답 확인 기록: `POST /api/tts`, `Content-Type: application/json` — `{"text": "...", "length_scale": 1.0}` → `200 audio/wav` + `X-Processing-Ms`
- 오류 안내 확인:
  - 빈칸: HTML `required`가 막아 요청을 보내지 않음 / 공백만: 서버가 `400` "1~300자의 영어 문장을 입력하세요."
  - 한국어 입력: `400` "기본 모델은 영어용입니다."
  - 모델 없음: `503` "모델과 설정 파일이 없습니다…"
  - 서버 종료: 응답이 없어 fetch가 실패 → "서버에 연결하지 못했습니다. 터미널에서 Flask가 실행 중인지 확인하세요." (원래 `Failed to fetch`만 나와서 문구 수정)
  - 모든 경우 오류 뒤 버튼이 다시 눌리는 상태로 돌아옴

### AI 활용

- 도움받은 작업과 대표 질문: Claude Code로 6주차 예제를 캠퍼스 핫스팟 주제로 바꾸고 TTS 장소 버튼 추가, Render 배포 오류 해결
  - "프론트엔드에서 FormData를 만드는 곳과 서버에서 읽는 곳을 짝지어 설명해 줘. 기존 처리 3개는 유지하고 결과 화면의 안내 문구를 내 주제로 바꾸자."
  - "빈 입력·모델 없음·서버 종료 때 화면에 어떻게 안내하는지도 확인해 줘."
- 직접 수정한 부분: (작성 — 예: 장소 안내 문장, Render 설정값 수정)
- 실행하여 확인한 내용:
  - Render 배포 오류 3번 해결: 언어가 Node로 잡힘 → Python 3, Root Directory 비어 있음 → `week6`, Start Command 기본값 → `gunicorn app:app ...`
  - (작성 — 로컬에서 세 처리 확인, 휴대폰 확인, TTS 파형 확인 등)

## 7주차 · 로그인하는 한 줄 게시판

코드는 `week7/` 폴더에 있습니다. (강의의 실습 2 완성 ZIP 기반, conda 환경 `wp6`)

- **주제:** 해외여행 국가 추천 — "겨울방학 여행지역 추천" 질문에 지친 대학생들이 가기 좋은 나라를 한 줄로 추천하는 게시판
- **Render 주소:** https://week7-c4u4.onrender.com/

### 수정한 파일
- `week7/app.py`: `BOARD_TITLE`를 '해외여행 국가 추천'으로, `BOARD_QUESTION`을 '겨울방학 여행지역 추천'으로 변경
- `week7/templates/comments.html`: 소개 문구, 예시 답변("애니메이션의 성지 아키하바라 최고"), 상단 문구(WINTER BREAK TRAVEL BOARD), 입력칸 안내, 제목 문구를 주제에 맞게 변경
- `week7/static/style.css`: 파란 계열 색을 초록 계열(`#2e7d32`, `#e8f5e9`)로 변경, 예시 답변 상자 스타일 추가
- 계정·권한·CSRF 검사와 DB 구조(`schema.sql`)는 그대로 유지

### 로컬 실행 (Anaconda Prompt)
```
conda activate wp6
cd week7
python -m pip install -r requirements.txt
python -c "import secrets; print(secrets.token_hex(32))"
set "SECRET_KEY=<위에서 출력된 64자리 값>"
python -m flask --app app init-db
python -m flask --app app run --debug --port 5000
```
관리자 지정: `admin7`로 가입 → 서버 종료 → `set "WEEK7_ADMIN_USERNAME=admin7"` → `python -m flask --app app promote-admin` → 다시 실행

### 두 계정 확인 결과
| 확인할 것 | 결과 |
|---|---|
| 가입·로그인 후 새로고침 | 로그인 유지 |
| 중복 아이디 / 틀린 비밀번호 | 가입 안내(400) / 로그인 실패(401) |
| A가 쓴 글을 B 브라우저에서 보기 | 같은 목록에 보임 |
| B 화면의 A 글 | 삭제 버튼 없음, 주소로 직접 삭제 요청 시 403 |
| 글에 `<script>` 입력 | 글자로 표시되고 실행되지 않음 |
| CSRF 값 없이 POST | 400으로 거부 |
| 서버 재시작 후 | (직접 확인 후 작성) |

### 관리 기능 시험 결과
| 확인할 것 | 결과 |
|---|---|
| 일반 계정으로 `/admin` | 403 |
| 연습 계정·글 무작위 생성 | 연습 계정 2개, 글 4개 생성 |
| `[연습]` 검색 | 4개 검색됨 |
| B로 A 글 신고 → 신고된 글만 보기 | (직접 확인 후 작성) |
| 관리자 삭제 / B 차단·해제 | (직접 확인 후 작성) |
| 연습 데이터 모두 삭제 | 연습 계정·글 0개, 직접 가입한 계정은 남음 |

### 실행 화면
(스크린샷 추가 — `SECRET_KEY`, 관리자 비밀번호, `instance/app.db`는 넣지 않음)
