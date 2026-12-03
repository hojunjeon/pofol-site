# 개발자 노션 포트폴리오 레퍼런스 재검증과 적용 보고서

기준일: 2026-10-29 KST

## 범위와 방법

사용자의 원래 요청은 공개 인지도·포트폴리오 확산 근거를 점수화하고, 실제 자료를 비교해 높은 점수의 자료를 더 반영한 공통 Notion 프로젝트 템플릿이다. 국내 실제 Notion·본인 미러, 공개 인지도가 확인되는 개발자 사이트, 외부 참고·소개 근거의 세 축으로 읽기 전용 조사했다. GitHub 수치는 공개 API에서 별도로 확인했다. 현재 동작을 확인하지 않은 자료의 정적 설명을 런타임 검증으로 취급하지 않았다.

## 결과

[공통 템플릿](https://app.notion.com/p/407ac975969681b594fae96974aa53a7), [KeyFin 예시](https://app.notion.com/p/60307d62dd1448b8b9ea1d11793b4f5f), [전체 근거](https://app.notion.com/p/7cf8041b2f474cd8a2d64b33d8c06e0b)를 수정했다. 큰 카드 6개 중심의 초안을 대표 이미지와 프로젝트 메타 정보 / 주요 구현 세 가지와 성과 시각화로 재구성했다. 기존 상세 페이지 세 개를 보존했다.

## 자료군별 확인

- 1차·기술 자료: 본인 사이트·Notion·GitHub 프로필과 저장소, GitHub 공개 API. 공개 숫자와 실제 콘텐츠 구조를 분리했다.
- 커뮤니티·실제 활용: 작성자의 제작기와 독립된 사례 목록으로 외부 참고 관계를 확인했다. 소개는 UX나 채용 성과의 검증이 아니다.
- 영상·소셜: 직접 읽지 못한 YouTube 수치는 점수에 사용하지 않았다. 원티드 반응 수는 색인이고 원문 403이므로 점수에서 제외했다.
- 학술·사용성: 이번 작업은 포트폴리오 표본·콘텐츠 설계 조사다. 사용자 실험 또는 합격률 효과를 수행·증명하지 않았다.

## 주장별 상태

| 주장 | 상태 | 근거와 한계 |
| --- | --- | --- |
| 후보의 팔로워·별 수 | verified | public-metrics.json의 공식 GitHub API 조회. 변동 가능하며 방문 수가 아님 |
| Brittany v4와 현재 버전은 다름 | verified | 두 실물을 각각 열었다. 소스 수치는 v4에만 연결 |
| Travis가 Notion CMS 사용을 설명 | partial | 공식 설명과 저장소의 명시. 현재 배포 내부를 독립 검사하지 않음 |
| 임수현의 내용 구조 | partial | 본인 GitHub 미러 본문을 읽음. 원본 Notion 화면 접근 실패 |
| 4개 네이티브 Notion의 본문 | verified | Wonny·유혜빈·김두창·임태현. 임태현은 이력서만 확인 |
| 포트폴리오의 실제 조회 수 | UNVERIFIED | 확보하지 못함. 소개 글 조회 수·별 수와 구분 |
| 채용 성과나 UX 효과 | UNVERIFIED | 측정하지 않음. 점수는 참고 우선순위 |
| KeyFin 수치의 원자료·성능 | UNVERIFIED | 기존 사용자 자료를 재배치. 이번 조사에서 재실험하지 않음 |

## 재현 자료

public-metrics.json은 프로필·저장소의 정수 수치와 산식 결과를 담는다. screenshots/는 실제 열람한 공개 화면이다. 각 JSON의 URL을 다시 조회하면 현재 값을 확인할 수 있으나 시간에 따라 달라질 수 있다. 점수 산식·채택 패턴·작성 절차·직접 출처는 아래와 같다.

[공통 템플릿](https://app.notion.com/p/407ac975969681b594fae96974aa53a7) · [KeyFin 적용 예시](https://app.notion.com/p/60307d62dd1448b8b9ea1d11793b4f5f)

> **공개 지표 확인 → 실물 비교 → 참고 우선순위 → 화면 반영**

앞선 초안의 불충분한 조사와 점수표를 이 문서로 대체합니다. 아래 점수는 확인한 표본의 참고 우선순위입니다. 검증된 채용 성과나 인터넷 전체의 인기 순위가 아닙니다.


## 1. 확인한 범위

조사 기준일: 2026-10-29

8개 표본은 네이티브 Notion 4개, 원본 접근이 안 된 본인 GitHub 미러 1개, 일반 웹사이트 2개, 공식 설명상 Notion CMS를 쓰는 별도 웹사이트 1개입니다. 각각의 종류와 열람 수준을 표에 표시했습니다.

현재 공개 노션 페이지의 방문 수는 확보하지 못했습니다. GitHub 팔로워, 해당 소스의 별 수, 실제 참고·소개 기록을 대리 지표로 사용했습니다. 이 지표들을 방문 수·복제 수·사용성·합격률로 바꾸지 않았습니다.

GitHub 수치는 공개 API에서 직접 조회했습니다. 프로필의 Stars 탭 수를 받은 별 수로 사용하지 않았고, forks는 설명용으로만 기록해 stars와 중복 가산하지 않았습니다.

## 2. 점수와 참고 우선순위

**N 35 + A 35 + F 20 + V 10 = 최대 100점**

| 항목 | 산정 기준 |
| --- | --- |
| N · 개발자의 공개 도달 규모 | GitHub followers 10,000 이상 35 / 1,000 이상 28 / 100 이상 18 / 1 이상 8 / 확인 자료 없음 0 |
| A · 자료의 공개 확산 | 해당 소스 stars 5,000 이상 25 / 1,000 이상 20 / 100 이상 15 / 10 이상 10 / 1 이상 5. 독립된 외부 참고 기록 1곳 5 / 2곳 이상 10을 추가 |
| A의 관련 자료 보정 | 읽은 현재 페이지와 같은 버전·같은 자료가 아닌 과거 사이트 계보나 재사용 도구는 저장소 점수의 50%만 적용하고 소수점은 버림 |
| F · 용도 적합 | 목적·기능 요약 / 본인 담당 구분 / 이미지·실행물·코드 / 상세·근거 탐색을 각각 확인하면 5점 |
| V · 열람 수준 | 실제 공개 본문 확인 10 / 본인 공개 미러만 확인 5 / 메타 정보만 확인 0 |

N은 업계 전체 평판의 측정값이 아니라, 동일하게 비교할 수 있는 공개 도달 규모의 대리 점수입니다. F는 관찰한 정보 구조에 대한 설계자의 판단입니다. 확인 자료가 없어서 점수를 주지 않은 경우를 실제 인지도가 낮거나 품질이 나쁘다는 뜻으로 해석하지 않습니다.

| 후보·실물 링크 | 자료 종류 | GitHub 팔로워 | 자료 확산 근거 | N/A/F/V | 합계 |
| --- | --- | --- | --- | --- | --- |
| [Brittany Chiang · v4](https://v4.brittanychiang.com/) | 일반 웹사이트 | 10,790 | 8,291 stars | 35/25/15/10 | **85** |
| [Lee Robinson · 현재 사이트·pixo](https://leerob.com/pixo) | 일반 웹사이트 | 16,310 | 7,576 stars (관련 도구·과거 계보, 점수 50%) | 35/12/20/10 | **77** |
| [Travis Fischer · 프로젝트 상세](https://www.transitivebullsh.it/projects/react-notion-x) | 공식 설명상 Notion CMS + 별도 웹사이트 | 4,606 | 7,035 stars (관련 도구·과거 계보, 점수 50%) | 28/12/15/10 | **65** |
| [임수현](https://github.com/tngusmiso/Portfolio-Dev.Suhyun) | Notion 원본 접근 실패 / 본인 GitHub 미러 본문 | 177 | 4 stars · 확인한 외부 참고 2곳 이상 | 18/15/20/5 | **58** |
| [Wonny](https://wonny-log.notion.site/Wonny-Public-c2f8051bfb574f349406a30d2bc71a45) | 네이티브 Notion | 451 | 포트폴리오 수량 지표 미확인 · 확인한 외부 참고 1곳 | 18/5/20/10 | **53** |
| [유혜빈](https://hyebin218.notion.site/) | 네이티브 Notion | 40 | 포트폴리오 수량 지표 미확인 | 8/0/20/10 | **38** |
| [김두창](https://duchang-dev.notion.site/1940bf80dad34d5f9cdb70e6fd6ae453/) | 네이티브 Notion | 12 | 포트폴리오 수량 지표 미확인 | 8/0/20/10 | **38** |
| [임태현](https://limtaehyun.notion.site/64b7d5ef8d2042e7b5d779718534ec39) | Notion 이력서 / 별도 포트폴리오 접근 실패 | 61 | 포트폴리오 수량 지표 미확인 | 8/0/15/10 | **33** |

### 수치의 정확한 출처

[GitHub 프로필 API 예시](https://api.github.com/users/bchiang7) · [Brittany v4 저장소 API](https://api.github.com/repos/bchiang7/v4) · [Travis 저장소 API](https://api.github.com/repos/transitive-bullshit/nextjs-notion-starter-kit) · [Lee 저장소 API](https://api.github.com/repos/leerob/next-mdx-blog) · [임수현 미러 API](https://api.github.com/repos/tngusmiso/Portfolio-Dev.Suhyun)

임수현의 외부 참고는 [이은성의 실제 제작 기록](https://programmer-eun.tistory.com/102)과 [시리얼 사례 목록](https://sireal.co/notion-website-showcase)을 근거로 잡았습니다. Wonny는 같은 사례 목록의 수록 1곳을 반영했습니다. 한 사람이 여러 문서에서 반복한 것을 각각 새 참고자로 세지 않았습니다.

## 3. 높은 점수의 자료를 어디에 반영했는가

| 참고 자료 | 실제로 확인한 구성 | 이번 템플릿에 반영한 위치 |
| --- | --- | --- |
| **Brittany v4 · 85점** | 큰 대표 이미지와 짧은 기능 설명, 기술, 실행·소스 링크를 하나의 프로젝트 묶음으로 배치 | 요약 본문을 **대표 이미지·메타 정보 / 주요 구현·결과**의 두 열로 재구성. 큰 카드 6개 대신 기여 3개를 짧은 행으로 노출 |
| **Lee · 77점** | 결과·데모를 먼저 제시하고, 판단과 검증 설명 옆에 계획·코드·PR·시험 근거를 연결 | 성과 그래프 바로 아래 원본·조건 링크. 상세 문서는 **주장 → 선택 이유 → 확인 → 근거** 순서로 작성 |
| **Travis · 65점** | 프로젝트명, 기능 한 문장, 프로젝트·소스 링크와 날짜가 상세 상단에 모임 | 요약 상단에 데모·GitHub·시연과 상세 진입 링크를 배치. 긴 문서의 목차는 상세 페이지에서 사용 |
| **임수현 · 58점 / Wonny · 53점** | 전체 프로젝트를 훑는 요약과 구체적 담당·구현·성과를 읽는 상세를 구분 | 기간·팀·내 담당·직접/공동 범위를 한곳에 모음. 기여 카드는 담당 기능을 기준으로 작성하고 긴 판단은 토글·하위 페이지로 이동 |
| **유혜빈·김두창 · 각 38점** | 실제 Notion 본문에서 메타 정보와 개인 작업, 요약과 상세가 구분됨 | 네이티브 Notion 블록으로 재사용 가능한지 확인하는 보조 사례. 유명·인기 사례라고 부르지 않음 |

Brittany v4의 겹친 이미지·설명 패널과 웹 전용 효과를 그대로 복제하지 않았습니다. Notion에서는 이미지와 읽는 순서가 유지되는 두 열로 옮겼습니다. 현재 Brittany 사이트의 간결한 프로젝트 목록도 함께 열어 보았지만, 8,291 stars를 현재 버전의 방문 실적으로 표시하지 않았습니다. [v4 실물](https://v4.brittanychiang.com/) · [현재 사이트](https://brittanychiang.com/) · [해당 v4 소스](https://github.com/bchiang7/v4)

Travis는 네이티브 Notion 공개 페이지로 분류하지 않았습니다. Notion CMS 사용은 [제작자 설명](https://www.transitivebullsh.it/nextjs-notion-starter-kit)과 [공식 저장소](https://github.com/transitive-bullshit/nextjs-notion-starter-kit)에 근거하며, 현재 배포의 내부 구현을 독립 검사했다는 뜻은 아닙니다.

## 4. 기존 초안에서 바뀐 것

| 기존 초안 | 수정한 구성 | 이유 |
| --- | --- | --- |
| 입력·내 구현·결과라는 추상 도식이 대표 이미지였음 | 실제 제품 화면·작동 장면을 대표 이미지로 사용 | 어떤 결과물을 만들었는지 먼저 확인 |
| 결과 3개와 기여 3개가 모두 큰 카드였음 | 대표 화면 옆에 짧은 기여 3개, 결과는 그래프나 짧은 표 | 전체 범위와 결과를 함께 비교 |
| 기능·개선·운영이라는 유형을 미리 고정 | 프로젝트에서 실제 맡은 세 가지로 제목을 바꿈 | 한 문제 해결 서사에 전체 경험을 가두지 않음 |
| 근거 링크가 흩어짐 | 상단에 결과물 링크, 주장 옆에 해당 근거 | 상세를 찾는 클릭과 탐색 부담을 줄임 |
| 일부 실물만 보고 광범위한 참고처럼 보고 | 종류·버전·열람 수준·점수·반영 위치를 기록 | 무엇을 참고했는지 검토 가능 |

## 5. 시각화 방식 선택

| 전달할 정보 | 사용할 표현 | 필수 문맥 |
| --- | --- | --- |
| 제품이 하는 일 | 실제 화면 1장 / 짧은 동작 장면 | 사용자의 행동과 결과 |
| 시스템과 내 역할 | 핵심 노드 3~5개의 흐름도 | 직접·공동·연동 범위를 색과 글자로 함께 표시 |
| 성능 변화 | 같은 축의 전후 막대 또는 비교표 | 단위·부하·표본·실패 처리·측정 조건 |
| 선택한 설계 | 이전 / 이후 또는 대안 비교표 | 왜 바꿨는지와 수용한 제약 |
| 정량 수치가 없음 | 완료한 동작·결과물 | 시연·로그·시험 링크 |

KeyFin 예시는 실제 결과 화면과 동시 요청 수별 응답 시간 그래프를 사용했습니다. 수치는 기존 팀 AI 평가 기록이며 이번 작업에서 재실험한 결과가 아닙니다. 공통 템플릿에는 가짜 수치를 넣지 않았습니다.

## 6. 프로젝트별 작성 순서

1. 이 페이지 전체를 하위 페이지와 함께 복제합니다.
2. 제목과 ‘누가 무엇을 할 수 있는가’를 한 문장으로 씁니다.
3. 실제 화면 또는 작동 장면을 한 장 고릅니다.
4. 기간·팀·본인 담당·직접/공동 범위를 채웁니다.
5. 실제 기여를 세 가지 이내로 고르고 기능과 결과를 짧게 씁니다.
6. 결과를 그래프·표·완료한 동작 중 맞는 방식으로 표시합니다.
7. 짧은 설명은 토글에, 코드·대안·실험 조건은 상세 문서에 씁니다.
8. 각 주장 옆의 근거 링크와 요약으로 돌아오는 경로를 확인합니다.

한 장 요약은 한 프로젝트의 요약 페이지를 뜻합니다. A4 한 페이지 분량을 보장한다는 뜻은 아닙니다. 작은 글자로 압축하지 않습니다.

## 7. 후보에서 제외하거나 제한한 자료

- 임수현은 [본인 공개 미러](https://github.com/tngusmiso/Portfolio-Dev.Suhyun)를 읽었습니다. 원본 Notion 화면을 읽었다고 표시하지 않습니다.
- 이은성은 [본인의 개편 설명](https://programmer-eun.tistory.com/133)에서 한 번 더 들어가야 했던 내용을 요약에 노출했다고 설명합니다. 원본 노션 접근이 안 돼 시각 레퍼런스 순위에는 넣지 않았습니다.
- 임태현은 공개 Notion 이력서만 읽었고 별도 포트폴리오는 접근하지 못했습니다. 핵심 프로젝트 UI의 참고로 사용하지 않았습니다.
- TakeYou 등 선행 마켓플레이스 후보는 이번 핵심 설계의 상위 참고 자료에서 제외했습니다. 기존 마켓플레이스 평점을 개발자의 유명세나 채용 효과로 사용하지 않습니다.
- 원티드 소개 글의 좋아요 28·댓글 4는 검색 색인의 게시물 반응입니다. 원문은 403이어서 이번 점수에 넣지 않았습니다. [소개 글](https://social.wanted.co.kr/community/post/1432)
- 노션인사이드의 약 2.74K는 소개 글 전체 조회 수이며 포트폴리오 자체 방문 수가 아닙니다. 이번 점수에 더하지 않았습니다. [소개 글](https://maily.so/notioninside/posts/f26186de)
- YouTube의 현재 1차 수치를 읽지 못해 제3자 구독자 집계는 점수에 사용하지 않았습니다.

## 8. 출처 목록

- [Brittany v4 실물](https://v4.brittanychiang.com/)
- [Brittany 현재 실물](https://brittanychiang.com/)
- [Brittany GitHub](https://github.com/bchiang7)
- [Brittany v4 소스](https://github.com/bchiang7/v4)
- [Lee 개인 사이트](https://leerob.com/)
- [Lee pixo 사례](https://leerob.com/pixo)
- [Lee GitHub](https://github.com/leerob)
- [Lee 과거 사이트 계보](https://github.com/leerob/next-mdx-blog)
- [Travis 프로젝트 상세](https://www.transitivebullsh.it/projects/react-notion-x)
- [Travis 사이트 설명](https://www.transitivebullsh.it/nextjs-notion-starter-kit)
- [Travis GitHub](https://github.com/transitive-bullshit)
- [Notion 사이트 스타터](https://github.com/transitive-bullshit/nextjs-notion-starter-kit)
- [임수현 본인 미러](https://github.com/tngusmiso/Portfolio-Dev.Suhyun)
- [임수현 GitHub](https://github.com/tngusmiso)
- [임수현 제작기](https://tngusmiso.tistory.com/35)
- [임수현 취업 회고](https://tngusmiso.tistory.com/81)
- [Wonny 노션](https://wonny-log.notion.site/Wonny-Public-c2f8051bfb574f349406a30d2bc71a45)
- [Wonny GitHub](https://github.com/wonny-log)
- [유혜빈 노션](https://hyebin218.notion.site/)
- [유혜빈 프로젝트 상세](https://hyebin218.notion.site/AI-3eb0f576dd6881d0b7d0e359f0891c04?pvs=21)
- [유혜빈 GitHub](https://github.com/yoohyebin)
- [김두창 노션](https://duchang-dev.notion.site/1940bf80dad34d5f9cdb70e6fd6ae453/)
- [김두창 GitHub](https://github.com/duchangkim)
- [임태현 노션 이력서](https://limtaehyun.notion.site/64b7d5ef8d2042e7b5d779718534ec39)
- [임태현 GitHub](https://github.com/noeulnight)
- [실제 참고자의 제작 기록](https://programmer-eun.tistory.com/102)
- [요약 노출로 바꾼 개편 기록](https://programmer-eun.tistory.com/133)
- [시리얼 사례 목록](https://sireal.co/notion-website-showcase)
- [원티드 커뮤니티 소개](https://social.wanted.co.kr/community/post/1432)
- [노션인사이드 소개](https://maily.so/notioninside/posts/f26186de)
- [Notion 모바일 공식 안내](https://www.notion.com/help/notion-for-mobile)

## 9. 확인 범위

공개 페이지의 내용·정보 구조와 Notion 템플릿의 화면·토글·이동 경로를 구분해 확인합니다. 사용성 실험이나 채용 반응 측정은 수행하지 않았습니다. 실제 노션 방문 수·복제 수는 미확인입니다.

휴대폰 앱의 열 접기는 [Notion 공식 안내](https://www.notion.com/help/notion-for-mobile)에 근거합니다. 작은 데스크톱 창은 실제 휴대폰 앱과 동일한 환경이 아닙니다. 실제 모바일 앱과 A4 출력은 별도 확인이 필요합니다.

## 검증 기록

수정본은 기본 데스크톱과 900px 너비에서 확인했습니다. 대표 이미지와 성과 그래프의 렌더, 기여 토글의 열기·닫기, 구현·설계 상세로 이동과 요약 복귀를 확인했습니다. 기존 하위 페이지 5개를 보존했고, 날짜 자리 표시자가 가짜 웹 링크로 바뀌는 문제도 수정했습니다.

점수 산식과 인용 링크 형식 검사를 통과했습니다. 검증 상태와 미확인 항목은 state.json에 기록했습니다. 원본 조회 수와 실제 휴대폰·PDF 결과는 확인하지 않았습니다.

