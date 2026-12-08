# AI 에이전트 피클(Pickle) — 소개와 사용법

> 조사 기준일: 2026-12-09
> 방법: 일반 웹 검색 (한국어·영어 병행, extended 모드)
> 주의: 가격·기능 등 변동 가능 정보는 공식 페이지에서 최신 내용을 확인할 것.

---

## 1. 핵심 개요 / 배경

### 피클이란?
피클(Pickle)은 사용자의 일상 업무를 대신 처리해 주는 **개인용 AI 에이전트 앱**이다. 웹 탐색, 전화 걸기, 예약, 주문, 가격 비교 등을 사용자 대신 수행하는 것이 핵심 기능이다. ([TILNOTE](https://tilnote.io/en/pages/6aef8c9b5f81b6d13c613dbe))

### 개발사
- **회사명**: Pickle, Inc. (미국 델라웨어 C-Corporation)
- **본사**: 미국 샌프란시스코 (실리콘밸리)
- **대표(CEO)**: 박채근(Daniel Park) — 경희대 의대 출신, 22세에 연매출 20억 원 규모 신선식품 브랜드 창업 후 4년간 운영. 1997년생(만 28세). ([한국경제](https://www.hankyung.com/article/202611135652i))
- **공동창업자**: 유호진 — AI/ML 총괄, 한국과학영재학교 출신, KAIST 졸업 ([foxcg](https://foxcg.com/pickle-ai-company-profile))
- **팀 규모**: 약 6명 (엔지니어 3명 포함) ([foxcg](https://foxcg.com/pickle-ai-company-profile))

### 창업 과정
- 2024년 9월 실리콘밸리에서 창업. 초기 제품은 화상회의용 AI 아바타(실시간 립싱크 클론 서비스)였으나, 이후 AR 안경 등을 거쳐 일상 업무 대행 AI 에이전트로 사업 방향을 전환했다. ([X @hmmmmmm1458](https://x.com/hmmmmmm1458/status/2119706069756965216))

### 투자
- 초기 시드 투자: 국내외 VC로부터 총 약 60억 원 규모. Y Combinator(YC) 투자 포함. ([foxcg](https://foxcg.com/pickle-ai-company-profile), [한국경제](https://www.hankyung.com/article/202611135652i))
- 시리즈A 1,000억 원 추진 보도가 있으나 출처 불분명. 확인 필요. ([기관투자연구소](https://www.xn--z92b13lg5f73m.com/bbs/board.php?bo_table=news&wr_id=2784))

### 이용자 규모 (2026년 12월 기준)
- 2026년 10월: MAU 약 3만 4천 명 (IGAWorks 집계) ([bd-notes2155](https://bd-notes2155.com/pickle-ai-agent-platform-risk-2026/))
- 2026년 11월: MAU 약 57만 7천 명 ([bd-notes2155](https://bd-notes2155.com/pickle-ai-agent-platform-risk-2026/))
- 2026년 12월 첫째 주: 주간 사용자 117만 명 돌파, MAU 70만 명 이상 ([이투데이](https://www.etoday.co.kr/news/view/2658297), [재경일보](https://news.jkn.co.kr/post/1145504))
- 앱 신규 설치에서 클로드(Claude), 제미나이(Gemini)를 추격하며 국내 AI 앱 3위권 진입 ([뉴시스](https://www.newsis.com/view/NISX20261203_0003894015))

### 작동 방식
가상 브라우저에서 사람처럼 화면을 보고 클릭하는 **컴퓨터 유즈(Computer Use) 에이전트** 방식이다. 이용자별로 브라우저 환경을 격리해 AWS에서 운영한다. ([happybeeny](https://www.happybeeny.com/2026/11/Pickle.html))

---

## 2. 주요 기능과 특징

### 핵심 기능
| 기능 | 설명 |
|---|---|
| **전화 대행** | 식당 예약, 병원 접수, 유치원 문의 등 사용자 대신 전화를 걸어 용건 처리 ([thecore](https://thecore.media/briefing_pickle_agent_reviews/)) |
| **웹 탐색·주문** | 가상 브라우저로 쇼핑몰 접속, 가격 비교, 장바구니 담기, 결제 대행 ([TILNOTE](https://tilnote.io/en/pages/6aef8c9b5f81b6d13c613dbe)) |
| **예약·예매** | KTX 예매, 호텔 예약, 식당 예약 등 ([문과공돌이](https://mungongdol.com/pickle-ai-agent-guide/)) |
| **일정 관리** | 캘린더 연동, 약속 조율 ([TILNOTE](https://tilnote.io/en/pages/6aef8c9b5f81b6d13c613dbe)) |
| **이메일 분석** | 수신 이메일 요약 및 정리 ([TILNOTE](https://tilnote.io/en/pages/6aef8c9b5f81b6d13c613dbe)) |
| **미니앱 제작** | 자연어로 설명하면 앱 안에서 바로 쓸 수 있는 미니앱 생성 (2026.12.02 업데이트) ([네이트뉴스](https://m.news.nate.com/view/20261203n06709)) |

### 미니앱 기능 (2026년 12월 2일 출시)
- 대화창에 원하는 기능을 설명하면 피클이 앱 내에서 작동하는 미니앱을 만들어 준다.
- 가계부 그래프, 영어 단어장, 습관 트래커 등 프로그래밍 지식 없이 제작 가능.
- 하단 메뉴에 최대 5개까지 표시 가능.
- 제작한 미니앱은 친구·가족과 공유 가능. ([AI매터스](https://aimatters.co.kr/ai-tool/63841/?ckattempt=3), [네이트뉴스](https://m.news.nate.com/view/20261203n06709))

### 에이전트 간 연동 (구상 단계)
- 친구의 AI 비서와 일정을 조율해 약속 장소·시간 결정 기능이 소개된 바 있음.
- 개인별 AI 에이전트가 서로 연결돼 정보를 교환하는 생태계를 목표로 한다고 밝힘. 다만 현재는 구상/초기 단계. ([헤럴드경제](https://biz.heraldcorp.com/article/10959590))

### 보안 구조 (앱 측 안내)
- 로그인 카드에 입력한 비밀번호와 카드 번호는 휴대폰에서 암호화되어 "금고"에 저장되며, AI에게는 전달되지 않는다고 안내. ([wikidocs](https://wikidocs.net/blog/@insightbridge/39455/))
- 이용자별 가상 브라우저 환경이 격리되어 운영된다고 설명. ([happybeeny](https://www.happybeeny.com/2026/11/Pickle.html))
- 다만 이는 앱 측 안내이므로 독립적 보안 감사 결과는 아직 공개되지 않았음.

---

## 3. 사용법

### 설치
1. **앱 이름**: '피클: 나만의 AI 에이전트'
2. **다운로드**: iPhone은 App Store, Android는 Google Play 스토어
3. **제공자 확인**: Pickle, Inc. (또는 Pickle Company)인지 확인 — 비슷한 이름의 앱 있음 주의
4. **요구 사항**: iPhone은 iOS 17 이상 필요
5. **PC 버전**: 없음. 모바일 전용 (2026년 12월 기준) ([wikidocs](https://wikidocs.net/blog/@insightbridge/39455/))

### 가입 방법
1. **가입 수단**: 애플 계정, 구글 계정, 카카오 계정, 또는 휴대폰 번호
2. **초대 시스템**: 초대 기반 베타로 운영. 기존 사용자의 초대 링크로 들어가면 바로 가입 가능. 링크 없이 신청하면 대기 명단(웨이팅리스트)에 등록됨. ([foxcg](https://foxcg.com/pickle-ai-invite-guide/))
3. **초대 링크 주의**: pickle.com 도메인인지 반드시 확인 (피싱 주의)
4. **연령 제한**: 자료마다 상이 — 만 18세 이상이라는 안내가 있으나 단정 불가 ([wikidocs](https://wikidocs.net/blog/@insightbridge/39455/))

### 처음 설정 / 기본 사용 흐름
1. **계정 확인**: '나의 피클' 탭 > '내 계정'에서 이름과 피클 ID 확인
2. **서비스 연결**: 캘린더 등 1~2개부터 시작하는 것을 권장. 한 번에 여러 계정 연결은 비추천 ([wikidocs](https://wikidocs.net/blog/@insightbridge/39455/))
3. **로그인 카드**: 연동할 서비스의 로그인 정보를 로그인 카드에 등록 (비밀번호는 암호화 저장된다고 안내)
4. **요청하기**: 채팅창에 자연어로 원하는 작업을 입력 (예: "내일 강남역 근처 이탈리안 레스토랑 2명 저녁 7시 예약해줘")
5. **처리 과정 확인**: 피클이 가상 브라우저에서 작업하는 과정을 화면으로 볼 수 있음
6. **결과 확인**: 작업 완료 후 결과 알림 수신

### 주요 사용 시나리오
- **식당 예약**: "○○ 식당 내일 저녁 7시 2명 예약해줘" → 피클이 전화로 예약 ([thecore](https://thecore.media/briefing_pickle_agent_reviews/))
- **쇼핑**: "쿠팡에서 ○○ 재주문해줘" → 가상 브라우저로 접속하여 장바구니·결제 처리
- **KTX 예매**: "서울→부산 금요일 오후 KTX 예매해줘" → 코레일 사이트 접속하여 예매 시도 (다만 로그인/좌석 확인 단계에서 실패 사례 보고됨) ([aib.vote](https://www.aib.vote/class/pickle-korean-agent-team-pricing))
- **미니앱**: "가계부 앱 만들어줘" → 대화만으로 맞춤형 미니앱 생성

---

## 4. 요금제

### 한국 계정 (2026년 12월 기준)
| 항목 | 내용 |
|---|---|
| **기본 요금** | 무료 (별도 유료 요금제 없음) |
| **일일 사용량** | 무료 한도 존재, 매일 새벽 4시(KST) 초기화 |
| **무료 한도 횟수** | 정확한 횟수 미공개 |
| **한도 초과 시** | 초기화 티켓 구매 가능 |
| **절반 초기화 티켓** | 약 2,900원 (앱스토어 기준, 시점에 따라 변동) |
| **전체 초기화 티켓** | 약 4,600~5,800원 (시점·출처에 따라 상이) |

출처: [foxcg](https://foxcg.com/pickle-ai-pricing-guide), [ainewground](https://ainewground.com/ko/tools/pickle/), [문과공돌이](https://mungongdol.com/pickle-ai-agent-guide/)

> **주의**: 티켓 가격은 시점과 프로모션에 따라 변동됨. 결제 전 앱스토어에서 직접 확인할 것.

### 미국 계정
| 플랜 | 월 요금 | 비고 |
|---|---|---|
| Plus | $20 | 주간 사용량 한도 있음 |
| Pro | $50 | 주간 사용량 한도 있음 |
| Max | $100 | 주간 사용량 한도 있음 |
| Ultra | $200 | 주간 사용량 한도 있음 |

출처: [usecarly](https://www.usecarly.com/blog/pickle-ai/)

> 과거에는 Pickle Plus($8.99/월 또는 $59.99/년)라는 구독제가 있었으나 현재는 판매 중단된 것으로 보임. ([runtimewire](https://runtimewire.com/article/pickle-personal-ai-agent-social-app))

---

## 5. 장단점

### 장점
| 항목 | 설명 |
|---|---|
| **실제 행동 수행** | 단순 정보 제공이 아닌 전화·예약·주문을 직접 처리 — 기존 챗봇과 차별화 |
| **한국 서비스 최적화** | 한국 플랫폼(네이버, 쿠팡, 코레일 등) 연동에 특화 |
| **한국 무료 운영** | 기본 사용이 무료이고 일일 한도 내 비용 없음 |
| **직관적 UX** | 채팅으로 자연어 요청만 하면 됨, 별도 학습 불필요 |
| **미니앱 기능** | 코딩 없이 나만의 앱 제작 가능 (2026년 12월 신기능) |
| **빠른 성장과 커뮤니티** | 단기간 대규모 사용자 확보, 활발한 사용자 피드백 |

### 단점
| 항목 | 설명 |
|---|---|
| **플랫폼 차단 리스크** | 네이버·쿠팡·무신사·코레일 등이 접근 제한. 핵심 기능 사용 불가 가능성 ([한국경제](https://www.hankyung.com/article/2026120406361)) |
| **보안 우려** | 로그인 정보를 AI에 맡기는 구조에 대한 사용자 불안. 독립적 보안 감사 미공개 ([디지털마케터](https://www.digitalmarketer.co.kr/insights/pickle-ai-agent-guide)) |
| **성공률 불확실** | 작업 성공률에 대한 공식 통계 미공개. 복잡한 작업(KTX 예매 등)에서 실패 사례 보고 ([aib.vote](https://www.aib.vote/class/pickle-korean-agent-team-pricing)) |
| **PC 미지원** | 모바일 전용, 웹 버전·PC 프로그램 없음 |
| **법적 모호함** | AI 에이전트의 법적 지위·책임 소재 미확립. 무단 전화 논란 등 ([ZDNet](https://zdnet.co.kr/view/?no=20261125140053)) |
| **작업 소요 시간** | 가상 브라우저 기반이라 사람이 직접 하는 것보다 시간이 더 걸릴 수 있음 |

---

## 6. 경쟁 서비스 비교

### 피클 vs 주요 AI 에이전트/서비스

| 비교 항목 | 피클(Pickle) | ChatGPT Dots/Work | Grok Bot | 메타 Muse |
|---|---|---|---|---|
| **유형** | 행동 수행형 AI 에이전트 | 대화+행동 수행형 | 대화+행동형 | 개인화 AI 비서 |
| **핵심 강점** | 전화 대행, 한국 서비스 연동 | 복잡한 과업 처리, 광범위 생태계 | X(트위터) 연동 | 소셜 미디어 콘텐츠 생성 |
| **한국 최적화** | 강함 (한국 플랫폼 중심) | 보통 | 약함 | 약함 |
| **전화 기능** | 있음 | 있음 (Dots) | 일부 | 없음 |
| **가격(한국)** | 무료 (한도 초과 시 티켓) | ChatGPT Plus $20/월 | X Premium 필요 | 무료 (인스타그램 내) |

출처: [TILNOTE](https://tilnote.io/en/pages/6aef8c9b5f81b6d13c613dbe), [emotionte](https://emotionte.com/pickle-ai-chatgpt-difference-use-cases/)

> 한 비교에서는 ChatGPT Work가 복잡한 과업 한 번을 끝내는 데 맞고, 피클은 생활 속 반복 업무를 짧은 대화로 맡기는 데 적합하다고 평가했다. ([emotionte](https://emotionte.com/pickle-ai-chatgpt-difference-use-cases/))

### 피클 vs AI 에이전트 빌더 플랫폼 (GPTs, Dify, Coze)

피클은 **완성형 AI 비서 앱**이고, GPTs·Dify·Coze는 **에이전트를 직접 만들 수 있는 플랫폼**이다. 용도가 다르므로 직접 비교보다는 성격 차이를 이해하는 것이 중요하다.

| 비교 항목 | 피클(Pickle) | GPTs (OpenAI) | Dify | Coze (ByteDance) |
|---|---|---|---|---|
| **성격** | 완성형 개인 AI 비서 앱 | ChatGPT 안의 맞춤 봇 빌더 | 오픈소스 AI 에이전트 프레임워크 | 노코드 AI 봇 빌더 |
| **대상** | 일반 소비자 | 개인·개발자 | 기업·개발자 | 개인·소규모 팀 |
| **코딩 필요** | 불필요 | 불필요 | 일부 필요 (셀프호스팅 시) | 불필요 |
| **커스터마이징** | 낮음 (정해진 기능 사용) | 중간 (프롬프트·도구 설정) | 높음 (워크플로 자유 설계) | 중간 (플러그인·워크플로) |
| **전화 기능** | 있음 | 없음 | 없음 | 없음 |
| **한국어 지원** | 네이티브 | 지원 | 지원 | 지원 |
| **가격** | 무료 (한국) | ChatGPT Plus $20/월 | 오픈소스 무료 / 클라우드 유료 | 무료 플랜 있음 |

출처: [how-toai](https://www.how-toai.com/blog/ai-agent-how-to-build-guide-2026), [aiho.net](https://aiho.net/review/coze-vs-dify.html)

### 무료 AI 에이전트 앱 비교 (한국 시장)
AI매터스에서 무료 AI 에이전트 5종(피클, 하크, 보바, 인스팅트, 부이)을 비교한 기사가 있다. 피클은 전화·예약 대행에 강점, 나머지는 각각 다른 영역(문서 작성, 데이터 분석 등)에 특화. ([AI매터스](https://aimatters.co.kr/news-report/63136/?ckattempt=1))

---

## 7. 활용 사례

### 일상생활
- **식당 예약**: "○○ 식당 내일 저녁 7시 2명 예약" → 전화로 예약 완료 ([thecore](https://thecore.media/briefing_pickle_agent_reviews/))
- **쇼핑 재주문**: 쿠팡 등에서 이전 주문 재구매 처리 ([brunch](https://brunch.co.kr/@teumlab/122))
- **취소표 대기**: KTX 등 매진 좌석의 취소표를 감시하고 확보 시도
- **가격 비교**: 여러 쇼핑몰의 가격을 비교하여 최저가 안내

### 업무
- **정비소 예약**: 자동차 정비 예약을 대신 전화로 처리 ([maily](https://maily.so/goodjob/posts/x1zg6pw3rqg))
- **고객센터 대리 문의**: 통신사·서비스 고객센터에 대신 전화 (단, 본인인증 필요 시 제한)
- **이메일 정리**: 수신 메일 요약 및 카테고리 분류
- **일정 조율**: 캘린더 연동하여 미팅 시간 조율

### 교육
- **유치원/학원 문의**: 유치원 15곳 전화로 입학 상담 문의 대행 — 실측 결과 피클과 ChatGPT Dots는 모두 성공, Grok Bot은 일부만 완료 ([지피티쌤](https://gptssam.com/guides/pickle-ai-guide/))
- **미니앱 활용**: 영어 단어장, 습관 트래커 등 학습 도구 제작

### 마케팅 (잠재 활용)
- 경쟁사 가격 모니터링 자동화
- 리뷰 수집·분석 보조
- 고객 응대 전화 대행 (단, 현재 개인용 중심)

> **주의**: 쿠팡 리뷰 작성 대행 등 일부 활용은 플랫폼 이용약관 위반 가능성이 있으므로 주의 필요.

---

## 8. 주요 논란과 이슈

### 플랫폼 차단 사태 (2026년 12월)
- **네이버**: 2026년 12월 2일부터 피클을 통한 네이버 계정 로그인 차단 ([한국경제](https://www.hankyung.com/article/2026120406361))
- **쿠팡**: 12월 4일부터 사전 서면 승인 없는 외부 AI 접근 제한 ([한국경제](https://www.hankyung.com/article/2026120406361))
- **무신사**: 자동화 서비스를 통한 대리 활동 제한 선언 ([byline.network](https://byline.network/2026/11/27_2918273/))
- **코레일**: 일부 기능 제한 ([아시아경제](https://view.asiae.co.kr/article/2026120417401517132))
- **통신 3사**: AI의 고객센터 대리 상담 제한 (가입자 본인 확인 문제) ([더원방송](https://www.theonetv.kr/news/articleView.html?idxno=256743))

### 차단 배경
1. **보안·개인정보**: AI에 로그인 정보를 맡기는 구조에 대한 우려
2. **본인 확인**: AI 대리 행위 시 신원 확인 문제
3. **책임 소재**: 사고 발생 시 책임 귀속 불명확
4. **시장 주도권**: AI가 검색·구매를 대신하면 플랫폼의 소비자 영향력 약화 우려 ([더원방송](https://www.theonetv.kr/news/articleView.html?idxno=256743))

### 무단 전화 논란 (2026년 10월)
- 사용자 의도와 무관하게 호텔에 무단 전화가 걸린 사례 보고
- 박채근 대표 사과, 발신 전 확인 절차 강화 약속 ([지피티쌤](https://gptssam.com/guides/pickle-ai-guide/))

### 정부 대응
- 과기정통부: 2026년 12월 4일 OpenAI·구글·피클·네이버·카카오 등 참석 간담회 개최
- AI 에이전트의 신원 확인·책임 소재 공통 기준 마련 논의 ([아시아경제](https://view.asiae.co.kr/article/2026120417401517132))
- AI 기본법 개정을 통해 AI 에이전트의 법적 정의와 규율 방안 검토 중 ([ZDNet](https://zdnet.co.kr/view/?no=20261125140053))

---

## 9. 검증이 필요한 정보

| 항목 | 내용 | 이유 |
|---|---|---|
| **시리즈A 투자** | 1,000억 원 추진 보도 | 출처 불분명, 공식 확인 불가 |
| **정확한 무료 한도** | 일일 무료 사용 횟수 | 공식 미공개, 자료마다 상이 |
| **티켓 가격** | 2,900원 / 4,600원 / 5,800원 혼재 | 시점·프로모션에 따라 변동 |
| **연령 제한** | 만 18세 이상 여부 | 자료마다 불일치 |
| **보안 구조** | 암호화 저장, AI 미전달 주장 | 독립적 보안 감사 미공개 |
| **미국 요금제** | Plus $20 ~ Ultra $200 | 출처별 가격 상이, 변경 가능성 |
| **에이전트 간 연동** | 정식 출시 여부 | 구상/초기 단계로 추정 |

---

## 주요 출처 목록

- [TILNOTE — 피클(Pickle) AI 에이전트 사용법 총정리 2026](https://tilnote.io/en/pages/6aef8c9b5f81b6d13c613dbe)
- [한국경제 — 의대 자퇴한 28세 일냈다](https://www.hankyung.com/article/202611135652i)
- [한국경제 — 한 달 만에 57만명 몰린 앱](https://www.hankyung.com/article/2026120406361)
- [foxcg — 피클 AI 기업정보](https://foxcg.com/pickle-ai-company-profile)
- [foxcg — 피클 AI 요금제](https://foxcg.com/pickle-ai-pricing-guide)
- [foxcg — 피클 AI 초대장 받는 법](https://foxcg.com/pickle-ai-invite-guide/)
- [문과공돌이 — 피클 AI 사용법](https://mungongdol.com/pickle-ai-agent-guide/)
- [wikidocs AI 인사이트 브리지 — 피클 AI 비서 사용법](https://wikidocs.net/blog/@insightbridge/39455/)
- [thecore — 피클(Pickle) 직접 써보니](https://thecore.media/briefing_pickle_agent_reviews/)
- [디지털마케터 — 피클 AI 사용법과 후기](https://www.digitalmarketer.co.kr/insights/pickle-ai-agent-guide)
- [지피티쌤 — 피클 AI 사용법 총정리](https://gptssam.com/guides/pickle-ai-guide/)
- [ainewground — 피클 AI 요금·무료 한도](https://ainewground.com/ko/tools/pickle/)
- [byline.network — 한 달 새 40만명 쓴 AI 에이전트 '피클'](https://byline.network/2026/11/27_2918273/)
- [bd-notes2155 — 피클 AI 에이전트 57만 MAU](https://bd-notes2155.com/pickle-ai-agent-platform-risk-2026/)
- [ZDNet — '피클'이 촉발한 AI 비서 규율 논의](https://zdnet.co.kr/view/?no=20261125140053)
- [아시아경제 — AI 에이전트 '피클' 차단 논란 확산](https://view.asiae.co.kr/article/2026120417401517132)
- [뉴시스 — AI 비서 '피클' 돌풍](https://www.newsis.com/view/NISX20261203_0003894015)
- [이투데이 — 주간 사용자 117만 명 돌파](https://www.etoday.co.kr/news/view/2658297)
- [AI매터스 — 무료 AI 에이전트 5종 비교](https://aimatters.co.kr/news-report/63136/?ckattempt=1)
- [AI매터스 — 피클 미니앱](https://aimatters.co.kr/ai-tool/63841/?ckattempt=3)
- [happybeeny — 국산 AI 에이전트 피클, 메타 Muse와 무엇이 다를까?](https://www.happybeeny.com/2026/11/Pickle.html)
- [usecarly — Pickle AI: The Personal Agent](https://www.usecarly.com/blog/pickle-ai/)
- [datapopcorn — How to Use the Pickle AI Agent](https://datapopcorn.ai/blog/en/pickle-ai-agent-guide)
- [emotionte — 피클 AI 후기, ChatGPT 차이와 실제 활용법](https://emotionte.com/pickle-ai-chatgpt-difference-use-cases/)
- [brunch — 피클(Pickle) 사용 후기](https://brunch.co.kr/@teumlab/122)
- [maily — AI 비서 '피클 AI' 한 달 사용 사례](https://maily.so/goodjob/posts/x1zg6pw3rqg)
- [how-toai — AI 에이전트 만들기](https://www.how-toai.com/blog/ai-agent-how-to-build-guide-2026)
