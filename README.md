# 오산디에스치과 스레드 자동화 (GitHub Actions)

**화·목·토 저녁 19~20시(KST), 하루 1건, 텍스트만(이미지 카드 없음).**
미리 작성해둔 큐에서 1건씩 꺼내 Threads에 자동 게시합니다. Anthropic 크레딧 0으로 동작하며, 내 맥이 꺼져 있어도 돌아갑니다.

- 리포지토리: `scalemaker-ship-it/osan-threads`
- 트랙(요일로 결정)

| 요일 | 트랙 | 큐 파일 | 내용 |
|---|---|---|---|
| 화 | `info` 정보성 | `info_queue.json` | 생활 치아관리 꿀팁 |
| 목·토 | `daily` 일상·소통 | `daily_queue.json` | 오산/동탄/평택/수원 이웃 타겟 소통글. 월수금 야간진료·토요일 진료, 병원 분위기, 동네 맛집 질문 등 |
| 그 외 | 발행 없음 | | |

- 발행 시각: **크론 시각을 믿지 않는다.** GitHub 크론은 3~4시간까지 밀린다(9/15·17·19 실측 → 19시 타겟이 22~23시에 발행됨). 워크플로는 KST 15~21시대에 15분 간격으로 깔고, `post.py` 가 **실제 KST 시각이 19:00~20:30 인가** + **오늘 이미 발행했는가**(`posted_log.json`)로 판단해 한 번만 발행한다
- 글 형식: 본문(`main`) + 선택 답글(`reply`, 마무리 질문·부연). 해시태그 없음, 이모지 최대 1개, 부드러운 존댓말

## 구조

| 경로 | 역할 |
|---|---|
| `post.py` | 발행 창·중복 확인 → 요일로 트랙 결정 → 해당 큐 맨 앞 1건 게시(본문→답글) → 큐 소진 |
| `posted_log.json` | 발행 기록. 창 안에 여러 실행이 몰려도 하루 1건만 나가게 막는다 |
| `insights.py` | 성과 수집 — 글별 조회·좋아요·댓글 + 팔로워 도시 분포 → `insights.json` / `insights_report.md` |
| `.github/workflows/insights.yml` | 성과 수집(수동 + 매주 월요일) |
| `info_queue.json` | 정보성 큐 `{"items":[{"date","topic","main","reply"}]}` |
| `daily_queue.json` | 일상·소통 큐 (같은 형식) |
| `pinned_posts.json` | **날짜 예약글**(명절 등, 요일 무관). `date == 오늘` 항목을 그 날짜 전용 크론(예: `"23 10 25 9 *"` = 9/25 19:23)에서 발행. 예약글 추가 시 워크플로에 전용 크론도 함께 추가 |
| `.github/workflows/threads-weekly.yml` | 화·목·토 19시대 6슬롯 크론 + 수동 실행(드라이런·트랙 강제) |
| `archive/` | 이전 트랙(매일 17~19시 `threads_post.py`+`queue.json`, 20~22시 꿀팁 `tips/`) 보관. 워크플로 없음 = 실행 안 됨 |

## 환경변수 (= GitHub Secrets)

| 이름 | 값 | 필수 |
|---|---|---|
| `THREADS_ACCESS_TOKEN` | Threads 장기 액세스 토큰(약 60일 만료) | 실제 발행 시 |
| `THREADS_USER_ID` | Threads 사용자 ID (없으면 `me`) | ⬜ |
| `DRY_RUN` | `1`이면 출력만 하고 발행 안 함 | ⬜ |
| `TRACK_OVERRIDE` | `info`/`daily` 로 요일 판단 덮어쓰기(수동 실행용) | ⬜ |

## 테스트 / 수동 실행

```bash
# 로컬 드라이런 (자격증명 불필요)
python3 post.py --dry-run --track info
python3 post.py --dry-run --track daily

# Actions 드라이런 / 실제 발행
gh workflow run "오산 스레드 게시 (화·목·토 19시)" --repo scalemaker-ship-it/osan-threads -f dry_run=true -f track=info
gh workflow run "오산 스레드 게시 (화·목·토 19시)" --repo scalemaker-ship-it/osan-threads -f track=daily
gh run list --repo scalemaker-ship-it/osan-threads --limit 3
```
수동 실행은 슬롯 검사 없이 즉시 발행합니다. `track`을 비우면 오늘 요일로 판단하며 화·목·토가 아니면 발행하지 않습니다.

## 큐 채우기 규칙

- `date`는 표시용(발행은 항상 맨 앞부터). 화·토 날짜만 `info_queue.json`에, 목 날짜만 `daily_queue.json`에 넣어 순서가 어긋나지 않게 유지
- **`list` 형식은 폐기했다.** 본문에 정보를 안 넣고 "댓글에 3가지 적어둘게요" 로 예고하는 형식인데, 2026-09-19 임신 중 치아관리 글이 **조회 2,717에 좋아요 1·댓글 1(참여율 0.1%)** 로 역대 최저를 찍었다. 스쳐가는 사람에게 본문이 빈 글로 보인다. 전부 `deep` 으로 재작성했다.
- `deep` = 실측으로 확인된 승리 구조 (참여율 상위 글 6.5% / 5.1% / 5.0% 의 공통점)
  1. **공감·경험 훅** — "치과 가야지 하다가 반차 아까워서 미루신 경험 있으실 거예요" 처럼 사실이 아니라 경험으로 연다
  2. **결론을 본문 안에** — 답글로 미루지 않는다. 본문만 읽어도 하나는 건지게
  3. **답글은 부연 + 대답하기 쉬운 질문** — "칫솔 몇 개월째 쓰세요?" 처럼 한 단어로 답할 수 있는 것. 객관식도 잘 먹힌다(9/07 ①~⑤ 글 댓글 10개)
- 공통: 의학적 단정("100%", "완치") 금지, 필요 시 "상담받아 보세요"로 마무리
- **금지 소재 — 반박 들어오는 통념 뒤집기.** 특히 "양치 후 헹구지 마라 / 거품만 뱉어라"(불소 잔류) 계열은 절대 쓰지 않는다. 2026-09-22 발행분이 댓글로 크게 반발을 샀다. 상식과 정면으로 부딪히는 습관 지시는 참여가 아니라 시비를 부른다. 같은 계열로 취급할 것: "먹고 바로 양치하지 마라", "가글 쓰지 마라", "치실보다 ○○" 등 독자의 기존 습관을 틀렸다고 규정하는 글.
  → 대신 **더하는 정보**로 쓴다. 뺄셈("하지 마세요") 말고 덧셈("이것도 같이 해보세요").
- 일상 트랙: 치과 정보 넣지 않음. 지역명(오산·동탄·평택·수원)·계절·질문으로 댓글 유도. 병원 사실은 **월수금 야간진료·토요일 진료·교정 전문 원장** 범위 안에서만
- `date` 는 표시용. 정보 큐는 화요일 날짜, 일상 큐는 목·토 날짜로 유지
- 잔량 확인: `python3 -c "import json;[print(f,len(json.load(open(f))['items'])) for f in ('info_queue.json','daily_queue.json')]"`

## 성과 (2026-09-21 기준)

| 지표 | 값 |
|---|---|
| 팔로워 | 758명 |
| 본문 평균 조회 | 692 (상위 2,400~3,400) |
| 팔로워 중 오산 | 213명 (29.9%) |
| 타겟 상권(오산·화성/동탄·평택·수원) | **54.6%** (389명) |

**도달·지역 타겟팅은 이미 성공했다. 문제는 참여율(1.5%)이다.**
참여율 상위 4편이 전부 일상·감정글(댓글 24·13·8·7)이고, 치과 정보글은 조회가 아무리 높아도 0.1~2.6%에서 정체한다. 그래서 주 3회 중 2회를 일상 트랙으로 돌렸다.

리포트 갱신: `gh workflow run "스레드 성과 수집" --repo scalemaker-ship-it/osan-threads` (매주 월요일 자동)
- 큐가 비면 워크플로가 실패로 표시됨(알림 겸용). 현재 큐: 2026-09-15 ~ 12-05 (12주) + 예약글 9/25 추석

## 참고

- 시간대·슬롯 변경은 `threads-weekly.yml`의 `cron`과 `post.py`의 `SLOT_CRONS`를 **같이** 수정(문자열이 정확히 일치해야 함, UTC 기준)
- Threads 토큰 만료 시 `THREADS_ACCESS_TOKEN` Secret 갱신(재발급 절차는 메모리 `osan-threads-token` 참고)

## 발행 누락 보완: 이 맥 launchd 트리거 (2026-10-26 추가)

GitHub 크론은 15분 간격으로 깔아도 하루 2번 정도만 실행되고 19:00~20:30 창을 비껴가 10월 발행률이 5/12였다.
그래서 이 맥(launchd `com.osan.threads-dispatch`)이 **매일 19:00, 19:40 KST** 에 `tools/dispatch.sh` 를 돌려
원격 `posted_log.json` 에 오늘 발행이 없고 발행일(화목토 또는 pinned 날짜)이면 `gh workflow run threads-weekly.yml` 로 워크플로우를 깨운다.
`post.py` 는 예약/수동 구분 없이 "오늘 이미 발행"이면 종료하므로(`FORCE=1` 로만 우회) 이중 발행은 나지 않는다.
**launchd 는 `~/bin/osan-threads-dispatch.sh`(tools/dispatch.sh 의 복사본)를 실행한다.** Desktop 아래 경로를 plist 에 넣으면 macOS 가 백그라운드 접근을 막아 exit 127 로 죽는다(2026-10-27 실측). tools/dispatch.sh 를 고치면 `cp tools/dispatch.sh ~/bin/osan-threads-dispatch.sh` 로 복사해야 반영된다.
로그: `~/Library/Logs/osan-threads-dispatch.log`. 맥이 꺼져 있으면 GitHub 크론만으로 돌아간다(기존과 동일).

## 2026-11-30 발행 경로 변경: 업리카 예약
- 11/30~2027-01-31 글 29건(본문+답글)을 업리카 워크스페이스 「오산디에스치과」(ws_960684fdfb00a823)의 스레드 @ds_dental_osan(conn_8d8e624bd3c1c6bb)에 예약했다. batchId `ds-threads-0131`, 19:00~19:40 KST.
- 중복 게시를 막으려고 GitHub 워크플로우 「오산 스레드 게시」를 비활성(disabled_manually)하고, 맥 launchd `com.osan.threads-dispatch` 를 내리고 plist 를 `.disabled-20261130` 으로 바꿨다. 성과 수집 워크플로우는 그대로.
- 큐 파일(info/daily/pinned)은 원고 보관용. 2월분부터 다시 쓸 때는 업리카 예약 또는 워크플로우 재활성 중 하나만 쓴다.
- 업리카 스레드 연결 토큰 만료 2027-01-29.
