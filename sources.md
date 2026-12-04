# 출처 목록

확인 날짜는 모두 **2026-12-04**입니다. "원문 확인"은 이 세션에서 페이지 본문을 직접 받아 읽었다는 뜻입니다. "검색 요약만"은 이 환경의 네트워크에서 원문이 열리지 않아 검색 결과 요약으로만 확인했다는 뜻입니다.

| ID | 출처 | URL | 확인 방식 | 사용한 주장 |
|---|---|---|---|---|
| S1 | Apple 공개 Top Grossing RSS (한국·미국, 전체 + 20개 카테고리) | `https://itunes.apple.com/{kr,us}/rss/topgrossingapplications/limit=100/json`, 카테고리별 `…/limit=100/genre={6000…6027}/json` (사용한 URL은 각 CSV의 `source_url` 열) | 원문 확인(JSON) | 4-1·4-2절 카테고리 앱 수와 신규 진입 수, 5절 순위, 한국·미국 겹침, 출시일 |
| S2 | AppTweak 무료 App Store/Google Play Top Charts | https://www.apptweak.com/en/free-tools/app-store-top-charts (페이지가 호출하는 데이터: `https://www.apptweak.com/api/top-charts.json?platform=android&country=kr&category=0&kind=grossing`) | 페이지는 JS 렌더링이라 내용이 비어 있음. 데이터 1건만 수신. 이후 수집은 권한 정책으로 중단 | 4-3절 한국 구글 플레이 전체 순위 |
| S3 | 42matters 한국 구글 플레이 매출 상위 | https://42matters.com/top-grossing-mobile-apps-south-korea | 원문 확인(상위 10개, 페이지 갱신 표기 2025-02-16) | 0절 접속 결과(최신 데이터로는 사용하지 않음) |
| S4 | AppLaunchFlow 매출 상위 (한국·미국) | https://www.applaunchflow.com/tools/top-grossing/kr , https://www.applaunchflow.com/tools/top-grossing/us | 원문 확인(목록은 JS 렌더링, "Apple iTunes RSS 기반" 표기) | 0절 접속 결과 |
| S5 | Apple 앱 상세 조회 API | `https://itunes.apple.com/lookup?id={id}&country={kr,us}` (앱별 URL은 `raw_data/app_details_lookup_2026-12-04.csv`) | 원문 확인 | 5절 출시일, 최근 업데이트, 평점, 평점 수, 지원 언어. 6-2·6-3절 |
| S6 | Apple App Store 앱 페이지 | `https://apps.apple.com/{kr,us}/app/id{id}` (앱별 URL은 `raw_data/app_iap_prices_2026-12-04.csv`) | 원문 확인 | 5절 인앱 구매 항목과 가격 |
| S7 | Apple 고객 리뷰 RSS | `https://itunes.apple.com/{cc}/rss/customerreviews/page={1-3}/id={id}/sortBy=mostRecent/json` | 원문 확인 | 6-1절 1~3점 리뷰 분류, 5절 약점 |
| S8 | Starter Story, "I flipped 4 apps and made $500,000" (Lotts Ezeike, 2025-11-09) | https://www.starterstory.com/lotts | 원문 확인(전사문 전문) | 2·3절 Lotts 원칙 대조 |
| S9 | Sensor Tower 블로그(ko), "모바일 게임 제치고 한국 앱 수익 1위에 오른 《챗GPT》"(2026-12) | https://sensortower.com/ko/blog/chatgpt-surpasses-mobile-games-to-top-korea-app-revenue-rankings | 원문 확인 | 1절 결론 1 (ChatGPT 한국 인앱 구매 수익 1위, Claude 대비 약 8배) |
| S10 | Sensor Tower, "State of Mobile 2026"(2026-01) | https://sensortower.com/blog/state-of-mobile-2026 | 원문 확인 | 1절 결론 1 (2025 비게임 인앱 구매가 게임 추월, +21%. 생성형 AI 인앱 구매 50억 달러 초과) |
| S11 | Sensor Tower 블로그(ko), 《2026년 한국 디지털 광고 인사이트》(2026-10) | https://sensortower.com/ko/blog/state-of-digital-advertising-in-korea-2026-report-KR | 원문 확인 | 3절 원칙 6 (2026년 1~8월 한국 디지털 광고비 +26%, 약 40억 달러. 대부분 업종에서 Meta 노출 50% 초과) |
| S12 | Sensor Tower, 2025 APAC 비게임 앱 리포트 소개 페이지 | https://sensortower.com/ko/top-apac-non-gaming-apps-and-publishers-2025-report-korea | 원문 확인(소개만, 본문은 이메일 등록 필요) | 9절 미확인 항목 |
| S13 | Apple 뉴스룸(한국), 2026-08 한국 App Store 생태계 발표 | https://www.apple.com/kr/newsroom/2026/08/new-data-shows-south-korean-developers-are-thriving-on-app-store/ | 원문 확인 | 3절 원칙 7 (소규모 사업자 프로그램). 참고: 2025년 한국 생태계 디지털 상품·서비스 약 3.7조 원, 앱 내 광고 약 2.1조 원(Apple 의뢰 연구 추정치), 국내 개발자 앱이 국내 다운로드의 약 60% |
| S14 | AI 기본법 시행 관련 기사 (뉴시스 2026-01-21 등) | https://www.newsis.com/view/NISX20260121_0003485509 | **검색 요약만** | 7절 F, 8절 (생성형 AI 표시·고지 의무, 2026-01-22 시행). **전문가 확인 필요** |
| S15 | 개정 전자상거래법 다크패턴 규제 (정책브리핑, 법률신문) | https://www.korea.kr/news/policyNewsView.do?newsId=148939436 , https://www.lawtimes.co.kr/news/articleView.html?idxno=205545 | **검색 요약만** | 6-1절 (2025-02-14 시행, 무료→유료 전환 시 30일 이내 동의·고지). **전문가 확인 필요** |
| S16 | CPI 관련 검색 결과 (Semnexus 2026, Singular Q2 2026, Adjust H1 2026 보도) | https://semnexus.com/cpi-by-country-where-app-budget-goes-furthest-2026/ , https://www.singular.net/ko/quarterly-report-2026-q2/ , https://ppc.land/uk-and-ireland-app-install-costs-gain-80-to-3-85-highest-adjust-tracks/ | **검색 요약만** (ppc.land는 이 환경에서 열리지 않음) | 9절 "확인 불가" 판단. 수치는 본문 근거로 쓰지 않음 |
| S17 | Apple App Store 검색 API (한국·미국) | `https://itunes.apple.com/search?term={검색어}&country={us,kr}&entity=software&limit=50` (검색어별 URL은 `raw_data/tool_replacement_search_2026-12-04.csv`) | 원문 확인(JSON) | `tool_replacement_research.md` 2·3절 도구 후보별 경쟁 앱 수, 평점 수, 출시 연도 |

## 원자료 파일 (`raw_data/`)

| 파일 | 내용 | 출처 |
|---|---|---|
| `{kr,us}_appstore_grossing_{all,카테고리}_2026-12-04.csv` (42개) | 순위, 앱 ID, 이름, 개발사, 카테고리, 출시일 | S1 |
| `kr_googleplay_grossing_all_2026-12-04.csv` | 한국 구글 플레이 전체 매출 192위 | S2 |
| `category_stats_appstore_2026-12-04.csv` | 카테고리별 전체 Top 100 포함 수, 신규 진입 수 | S1에서 계산 |
| `app_details_lookup_2026-12-04.csv` | 후보 유형 앱 약 60개 × 한국·미국 스토어 상세 | S5 |
| `app_iap_prices_2026-12-04.csv` | 인앱 구매 항목·가격(App Store 페이지 표시분) | S6 |
| `tool_replacement_search_2026-12-04.csv` | 도구 후보 36개 × 한국·미국 검색 결과 요약 | S17 |
| `tool_apps_in_charts_details_2026-12-04.csv` | 차트에 든 도구 대체형 앱 상세 | S1, S5 |
| `app_reviews_1to3star_2026-12-04.csv` | 23개 앱의 최근 리뷰 중 1~3점(본문은 200자로 자름) | S7 |
