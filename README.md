# 팀플 빈 시간 찾기 발표자료

시간표 캡처로 팀플 공통 빈 시간을 찾는 웹앱을 소개하는 7장짜리 웹 슬라이드입니다.

- 발표자료: https://foqw1.github.io/team-free-time-deck/
- 앱 저장소: https://github.com/foqw1/team-free-time
- 대본: [발표대본.md](발표대본.md)

## 조작

| 동작 | 방법 |
|---|---|
| 다음 장 | →, Space, PageDown, Enter, 화면의 나머지 부분 클릭, 왼쪽으로 밀기 |
| 이전 장 | ←, PageUp, 화면 왼쪽 3분의 1 클릭, 오른쪽으로 밀기 |
| 원하는 장 | 숫자키 1~7, Home, End |
| 시연 다시 재생 (3장, 5장) | 그 장의 숫자키, "다시 보기" 버튼 |
| 전체 화면 | F |
| PDF 저장 | 브라우저 인쇄(Ctrl+P)에서 "PDF로 저장". 배경 그래픽을 켭니다 |

iframe 안에서 키보드가 듣지 않으면 화면을 한 번 클릭하세요. 이때 다음 장으로 넘어갑니다.

## 구성

`index.html` 하나에 글꼴과 그림이 모두 들어 있어 인터넷 없이도 열립니다. 외부 라이브러리와 빌드 과정은 없습니다.

- 색과 글꼴: 파일 맨 위 `:root`에서 바꿉니다.
- 문구: `<main id="stage">` 안에서 바꿉니다.
- 시연 순서와 시간: 스크립트의 `PLAY`에서 바꿉니다.

## 수치의 출처

- 시연의 시간표와 추천 시간: 앱 저장소의 `data/demo`를 앱에 올려 나온 결과입니다. 팀원은 모두 가상입니다.
- 11.6초: 2026-12-23에 캡처 4장을 로컬 Claude Code(Sonnet 5.6)로 처리해 한 번 잰 값입니다.
- 6장의 평가 결과: 앱 저장소의 `eval_results`에서 계산했습니다. 직접 만든 가상 시간표 24장을 모델마다 한 번씩 쟀습니다.

## 글꼴

[Pretendard](https://github.com/orioncactus/pretendard)에서 자주 쓰는 한글 2,350자와 영문·기호만 추려 넣었습니다. SIL Open Font License 1.1을 따르며, 전문은 [LICENSE-Pretendard.txt](LICENSE-Pretendard.txt)에 있습니다.
