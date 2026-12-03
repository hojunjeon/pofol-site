# 개발자 Notion 포트폴리오 조사와 전호준 포트폴리오 재구성

확인일: 2026-10-13. 요청은 웹사이트 복사와 시각 유사도 평가를 중단하고, 실제 공개 사례를 참고해 전호준을 보여주는 노션 블록 포트폴리오를 만드는 것이었다. 사용자는 AI, 로보틱스, 자율주행을 같은 비중으로 제시하도록 선택했다.

## 조사 범위와 방법

한국 사례와 해외 사례를 병렬로 조사했다. 제작자 본인의 공개 Notion 본문 9개를 확인했고, 프로젝트 상세가 열리는 사례에서는 상세 구조도 읽었다. 템플릿 판매 목록은 제외했다. 본문 구조는 일차자료로 사용했지만 타인의 경력과 성과 수치가 사실인지 검증하지 않았다. 실제 화면 렌더, 모바일 배치, 링크된 서비스 실행은 조사 범위에 포함하지 않았다.

## 확인한 사례

| 사례 | 확인한 구성 | 사용한 근거 |
|---|---|---|
| 배지우 | 상단 직무·연락처, 프로젝트의 기술·유형·역할, 상세의 기술 선택 이유와 결과 | [포트폴리오](https://classic-script-a3e.notion.site/d3fadbcbb57f40c9be4788963f831a28), [굿케어 상세](https://classic-script-a3e.notion.site/ver-4fe2b14b48d64cea8cde9c2eaa27a3b5?pvs=21) |
| 설윤기 | 소개와 서비스 링크, 주요 작업, 상세의 사용 흐름·기여·구현 화면 | [포트폴리오](https://ygseol.notion.site/99c4641032444181ac2244a21d7cda80), [메뉴플러스 상세](https://ygseol.notion.site/Vue-js-QR-12c3e06ba13980b3b31dca240fb974df?pvs=21) |
| 정쿠 | 한 문장 소개와 대표 기록을 앞에 놓고 기술을 분야별로 분류 | [포트폴리오](https://cucus.notion.site/FullStack-Programmer-26ad44edea894f59b4d35442b286271d) |
| 김나영 | 이름·직무·연락 링크와 회사별 경력 요약 | [프로필](https://nanalike.notion.site/Nana-23d512605b2d4e3caccabf2c5d108347) |
| 전성우 | 기술 이름보다 담당 제품·운영 범위·업무 개선을 설명 | [프로필](https://seongxwoo.notion.site/Kyle-b49a1520f7ea4d5a86acedcf201129f6) |
| Harits Nur Fauzan | 대표 작업과 전체 작업을 구분. 상세에서 팀 규모, 개인 개발 범위, 기술 선택 이유를 설명 | [포트폴리오](https://mharitsnf.notion.site/Harits-Nur-Fauzan-10abcc75df6280679327d0b37d495da4), [Room For Sound 상세](https://mharitsnf.notion.site/Room-For-Sound-17cbcc75df6280a5b1e4d60e6aa44135?pvs=21) |
| Justin Chen | 분야별 프로젝트 목록과 단계별 동작 설명·영상 링크 | [포트폴리오](https://economic-gate-3a8.notion.site/Hello-I-m-Justin-Chen-c8601c7ca40a45eb9177b05ee4408899), [Kirby 상세](https://economic-gate-3a8.notion.site/Kirby-Super-Star-Ultra-c92242697fce4c59992a9a63bd2f7124?pvs=21) |
| Martin Lorentzon | 작업 유형·기술을 표에 표시. 상세에서 본인 역할, 구체적 문제와 우회, 도구 선택 이유를 구분 | [포트폴리오](https://lorentzon.notion.site/), [Volvo 상세](https://lorentzon.notion.site/Development-at-Volvo-Cars-in-Blender-1c5a5153d5ba8031affff0968e35f0a4) |
| Nishant Athawale | 소개·학력·경력·연락처, 경력 안에서 개발한 도구와 기술을 설명 | [프로필](https://nishantaa.notion.site/) |

대표 작업을 먼저 보여주고 전체 목록을 뒤에 두는 구성은 Harits의 사례에서 확인했다. 기술 선택과 개인 역할을 구분하는 상세는 배지우, Harits, Martin의 사례에서 확인했다. 이를 노션 갤러리와 분야별 목록으로 구현한 것은 이번 작업의 설계 판단이다. 조사 사례의 화면을 복제한 결과나 채용 효과를 측정한 결과는 아니다.

## 적용한 구성

- 메인: 프로필 사진, 두 문장 소개, 연락 링크, 대표 프로젝트 갤러리, 세 분야 탐색, 이력서.
- 대표 프로젝트: KeyFin(AI), 사과 수확·분류 로봇(Robotics), 걸음걸음(Autonomous)을 하나씩 배치.
- 분야 페이지: 짧은 설명과 필터된 목록. AI 5개, 로보틱스 2개, 자율주행 3개.
- 프로젝트 상세 10개: 목적, 개인 역할, 핵심 판단, 결과·평가 조건, 자료, 사용 기술.
- 데이터베이스 상세 상단: 분야·기간·개인 역할을 표시. 정렬 순서와 대표 여부 같은 관리 속성은 숨김.
- 이미지: 기존 프로젝트 자료를 재사용. 걸음걸음 갤러리 표지는 원본 GIF의 첫 프레임을 픽셀 변화 없이 PNG로 추출.
- 노션 MCP로 작성. HTML 임베드, 웹 화면 복사, 유전 알고리즘 점수는 새 구성에 사용하지 않음.

## 개인 사실과 결과의 근거

기준 자료는 현재 저장소의 `data.js`, `app.js`, 기존 사용자 Notion 포트폴리오와 프로젝트 기록이다. 기존 웹 문서를 복제한 JSON은 별도 사실 검증 자료로 계산하지 않았다.

KeyFin은 6인 팀에서 AI를 2명이 공동 개발한 범위로 적었다. 동시 1·4·8건의 응답 시간, 570문항의 호출 대상 수, 합성 거래 336건의 예측 비교를 각각 원래 조건과 함께 적었다. 단독 성과, 실거래 성능, 운영 응답 시간 보장으로 확대하지 않았다.

사과 로봇은 개인의 제어 알고리즘·SW/HW 통합과 팀 시스템을 구분했다. 수확 성공률이나 개선 전후 오차는 로그가 없어 수치로 만들지 않았다. [기존 개인 프로젝트 기록](https://app.notion.com/p/378ac97596968192a2aee5223fc92bfc)

걸음걸음은 HW·제어·ROS 2 통합과 주행 모드 연결을 중심으로 설명했다. 주행 GIF를 전체 손상 판독·대시보드 서비스의 성공 근거로 확대하지 않았다. 원본 GIF의 고정 GitHub URL은 앞선 작업에서 로컬 파일과 바이트 일치를 확인한 참조다.

로봇팔 강화학습은 현재 공개 저장소를 기존 프로젝트의 후속 이관 코드로 표시했다. README가 코드 이관과 실행 기록, checkpoint 기반 운영을 설명하며 학습 완료를 보장하지 않으므로 성공률을 제시하지 않았다. [RobotRL-Colab](https://github.com/hojunjeon/RobotRL-Colab)

Aegis는 로컬 전용 PoC, ROS 2 시뮬레이션은 차간거리 분기 조정 중, 주차 탐지는 야간·역광 대응을 기대 효과로 유지했다. 팀 수상과 개인 역할을 구분했다. 군 복무와 근로장학 기간이 겹치는 기록은 새 이력서에서 생략했다.

## 확인 상태

| 항목 | 상태 |
|---|---|
| 공개 사례의 본문과 연결된 상세 구조 | 확인 |
| 사용자 자료의 역할·기간·평가 수치 대조 | 확인 |
| 노션 갤러리의 대표 3개와 분야 필터 | MCP 조회로 확인 |
| 메인·이력서·분야 페이지·상세 페이지 저장 | MCP 재조회로 확인 |
| 실제 노션 화면의 시각·모바일 배치 | 미확인 |
| 프로젝트 실기 재실행·수치 재측정·증명서 확인 | 이번 작업에서 수행하지 않음 |
| 채용 효과·탐색 시간 개선 | 측정하지 않음 |

## 접근 실패와 한계

[박승한](https://clover-knot-6b2.notion.site/17aeb986b69d8054b34ee23aaaff508d), [임수현 Notion](https://www.notion.so/tngusmiso/fd824605fe6045d6928369a7d8cadcd4), [이건](https://www.notion.so/Geon-Lee-0a2ead807ec24791b5f75a5d0974fca8), [Anas Putra](https://jealous-puppet-b93.notion.site/Anas-Software-Engineering-Portfolio-7976648356744506b3f431c4254e545e)는 원본 접근 실패로 분석에서 제외했다. 김나영의 이전 경력 링크도 열리지 않아 상위 페이지에서 확인한 내용만 사용했다. 제작자의 성과를 전호준의 성과로 옮기지 않았고, 소개 문구와 이미지를 복사하지 않았다.

## 결과

[재구성한 전호준 포트폴리오](https://app.notion.com/p/3f8ac975969681eba15ce218202c5bd8)

메인과 분야 페이지는 기존 노션 블록 버전의 주소를 유지했다. 프로젝트 데이터베이스와 상세 10개는 새로 만들었다. 기존 HTML 버전과 별도의 옛 사용자 포트폴리오는 수정하지 않았다.
