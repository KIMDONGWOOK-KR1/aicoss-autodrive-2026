# aicoss-autodrive-2026

AICOSS 자율주행 경진대회(2027-01-06 ~ 01-08, 대구) 참가 팀 "아따 잘가네"(전남대학교)의 작업 저장소다.
실물 차량 AutoCar3G로 배달 과제를 수행하는 주행 모델, 객체 인식 모델, 통합 실행 코드를 여기에 모은다.
코드뿐 아니라 대회 중에 들어오는 정보, 할 일, 진행 상황도 여기에 적는다.

## 먼저 볼 것

| 알고 싶은 것 | 문서 |
|---|---|
| 지금 팀이 어떤 상태인지 | [docs/status.md](docs/status.md) |
| 내가 할 일이 무엇인지 | [docs/todo.md](docs/todo.md) |
| 주최 측이 뭐라고 했는지 | [docs/info/](docs/info/) |
| 왜 이렇게 정했는지 | [docs/decisions.md](docs/decisions.md) |
| 지금까지 무슨 일을 했는지 | [docs/log/](docs/log/) |
| 실차 주행 결과 | [docs/run-log.md](docs/run-log.md) |

## 대회 요약

| 항목 | 내용 |
|---|---|
| 주최 | 경북대학교 인공지능혁신융합대학사업단 |
| 일시 | 2027-01-06(수) ~ 01-08(금), 2박 3일 |
| 장소 | 호텔라온제나 르미에르홀 (대구 수성구) |
| 장비 | AutoCar3G (한백전자), 팀당 1대 |
| 과제 | Autonomous Delivery 타임어택 |
| 평가 | 3일차 오전. 2일차 22시까지 최종 모델과 코드를 정해야 한다 |

과제는 출발 지점에서 출발해 Delivery를 3회 완료하고, free run 구간을 지나 도착 지점까지 걸린 시간을 재는 것이다.
트랙 라인을 벗어나거나 delivery에 실패하면 페널티가 붙는다. 세부 과제와 트랙은 1일차에 공개된다.

자세한 내용은 [docs/competition-guide.md](docs/competition-guide.md)에 있다.

## 폴더 구조

```
aicoss-autodrive-2026/
├─ docs/            팀 기록 (아래 "기록하는 방법" 참고)
│  ├─ status.md     지금 상태 한 장
│  ├─ todo.md       할 일
│  ├─ decisions.md  결정 사항과 이유
│  ├─ info/         들어온 정보 (건마다 파일 하나)
│  ├─ log/          날짜별 진행 기록
│  ├─ run-log.md    실차 주행 기록
│  └─ competition-guide.md  대회 전 안내 정리
├─ driving/         주행 데이터 수집·라벨링·모델 학습
├─ detection/       Pickup zone·Delivery zone 표지 인식(YOLO) 데이터 준비·학습
├─ integration/     두 모델 통합 실행, 정지 제어, 상태 관리
├─ notebooks/       Colab 학습 노트북
├─ tools/           여러 역할이 함께 쓰는 스크립트
├─ data/            데이터 (내용은 git에 올리지 않음)
└─ models/          학습된 모델 파일 (내용은 git에 올리지 않음)
```

## 역할

| 역할 | 인원 | 폴더 | 하는 일 |
|---|---|---|---|
| 자율 주행 | 2명 | `driving/` | 주행 데이터 수집과 라벨링, 주행 모델 학습, 실차 주행 테스트 |
| 객체 탐지 | 1명 | `detection/` | 표지 이미지 수집과 라벨링, 객체 인식 모델 학습 |
| 통합·정지 제어 | 1명 | `integration/` | 두 모델의 통합 실행 코드, 정지 제어, 주행 속도 조정 |

데이터 라벨링은 분량이 많아 역할과 관계없이 4명이 함께 한다.

## 시작 방법

Python 3.12 기준이다.

```bash
git clone https://github.com/KIMDONGWOOK-KR1/aicoss-autodrive-2026.git
cd aicoss-autodrive-2026
python -m venv .venv
```

가상환경을 켠다.

```bash
# Windows (PowerShell)
.venv\Scripts\Activate.ps1

# macOS / Linux
source .venv/bin/activate
```

패키지를 설치한다.

```bash
pip install -r requirements.txt
```

`requirements.txt`는 개인 노트북용이다. 차량에는 제어 라이브러리 `autocar3g`가 미리 설치되어 있다.
모델 학습은 Colab에서 해도 되며, 그 경우 노트북은 `notebooks/`에 둔다.

## 작업 규칙

- 각자 자기 역할 폴더 안에서 작업하고 `main`에 바로 올린다. PR은 쓰지 않는다.
- 올리기 전에 `git pull --rebase`로 최신 상태를 먼저 받는다.
- 다른 역할 폴더의 파일을 고쳐야 하면 담당자에게 먼저 말한다.
- 커밋은 작게 자주 하고, 메시지는 한국어로 무엇을 바꿨는지 쓴다. 예: `integration: 정지 후 재출발 대기 시간 추가`
- 한 번에 한 가지만 바꾸고, 실차 주행 결과는 [docs/run-log.md](docs/run-log.md)에 기록한다.

## 기록하는 방법

무엇을 어디에 적는지는 아래 표를 따른다.

| 이런 일이 생기면 | 적는 곳 | 방법 |
|---|---|---|
| 주최 측 공지, 문제 공개, 교육 내용, 받은 답변 | `docs/info/` | 건마다 새 파일. [적는 방법](docs/info/README.md) |
| 내가 무언가를 했다 | `docs/log/` 그날 파일 | 맨 아래에 덧붙임. [적는 방법](docs/log/README.md) |
| 실차로 주행했다 | `docs/run-log.md` | 표에 한 줄 추가 |
| 팀이 무언가를 정했다 | `docs/decisions.md` | 표에 한 줄 추가 |
| 할 일이 생겼거나 끝났다 | `docs/todo.md` | 자기 역할 칸만 고침 |
| 점검 회의를 했다 | `docs/status.md` | 한 사람이 지금 상태로 덮어씀 |

- 확인된 사실과 추측을 구분해서 적는다. `docs/info/`에서는 문장마다 [주최], [확인], [추측]을 붙인다.
- `docs/log/`, `docs/run-log.md`, `docs/decisions.md`는 맨 아래에 덧붙이기만 한다. 이미 적은 줄을 고치지 않으면 여러 명이 동시에 올려도 git이 알아서 합친다.
- `docs/status.md`는 여러 명이 동시에 고치면 충돌한다. 점검 회의 때 한 사람만 고친다.

## AI 코딩 도구를 쓸 때

[AGENTS.md](AGENTS.md)에 이 저장소에서 지킬 규칙과 먼저 읽을 문서를 적어 두었다. Claude Code는 `CLAUDE.md`를 통해 같은 내용을 읽는다.

## git에 올리지 않는 것

- **데이터와 모델 파일.** 이미지, 영상, 가중치(`.pt`, `.keras`, `.h5` 등)는 용량이 커서 올리지 않는다. `data/`와 `models/`는 `.gitignore`로 막혀 있다. 공유 방법은 [data/README.md](data/README.md)를 본다.
- **개인정보.** 공개 저장소이므로 연락처, 학번, 신청 서류, 사람 얼굴이 나온 사진·영상은 올리지 않는다.
- **접속 정보.** 차량 IP와 비밀번호, Wi-Fi 비밀번호, API 키는 올리지 않는다.
- **주최 측 자료 원본.** 현장에서 나눠 주는 문제지, 발표 자료, 사진은 그대로 올리지 않고 내용을 요약해 `docs/info/`에 적는다.

## 참고 자료

- 장비 제조사 공개 자료: https://github.com/hanback-lab/Autocar3G
  - `02. Control the Autocar`: 차량 제어 방법
  - `03. Track Follow`: 주행 모델 예제
  - `04. Object Detect`: 객체 인식 예제
  - `tools/annotator.zip`: 주행 데이터 라벨링 도구
