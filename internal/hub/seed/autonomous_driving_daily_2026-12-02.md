---
theme: default
title: "자율주행 데일리 리포트 2026-12-02"
info: "Zoox 샌프란시스코 무인 승차 확대·Waymo AMD 제휴"
fonts:
  sans: Noto Sans CJK KR
---

# Executive Summary
## 2026-12-02 · Zoox 샌프란시스코 무인 승차 확대·Waymo AMD 제휴

- **[신규·무인/무료 파일럿 확대] Zoox**: 12월 1일 샌프란시스코 승차 가능 구역을 동부 중심에서 도시 대부분으로 넓히고 운행시간을 매일 07:00~다음 날 02:00로 확대했다. [R1][R2][R3] 신형 목적형 로보택시를 추가했지만 대수는 공개하지 않았고, 일반 유상 상용서비스가 아니라 Zoox Explorers 대기명단 기반 무료 driverless pilot이다. [R2][R3][R4][R5]
- **[신규·공급망] Waymo·AMD**: 12월 1일 다년 전략적 파트너십을 발표했고 AMD x86 임베디드 프로세서가 Waymo 자율주행 컴퓨팅 플랫폼의 인지·경로계획·실시간 제어를 지원한다. [R7][R8] 계약금액·프로세서 SKU·공급량·적용 차량 세대·전환 일정은 공개되지 않았다. [R7][R8]
- **[신규·규제 시행] 슬로바키아**: 완전자동 여객·화물 운송을 위한 법률 248/2026과 시행령 290/2026이 12월 1일 발효됐다. [R9][R10] 이는 운영자 허가와 ADS·ODD·도로구역 승인을 위한 제도 경로이며 특정 기업의 허가나 상용서비스 개시를 뜻하지 않는다. [R9][R10][R11]
- **[유료 기사·신규 확인] XPENG**: 12월 1일 *Wall Street Journal*은 광저우 시험차가 현재 수십 대이고 수백 대로 늘릴 계획이며, XPENG이 플랫폼·차량운영사와 기술 판매 및 운임 수익배분을 협의 중이라고 보도했다. [R12] 구체 기업·계약·도시·시행일은 공개되지 않았고, 하드웨어·서비스·수수료 공유라는 사업모델 자체는 10월 공식 발표와 중복된다. [R12][R13]
- **지정 6개사**: Uber·Avride·Bolt·Mobileye·카카오모빌리티·쏘카 모두 12월 1일 보고 이후 실제 무인 전환, 신규 허가, 운영지역·차량 규모 또는 L4 제휴 실행의 실질적 변화가 확인되지 않았다. [R17][R18][R19][R20][R21][R22][R23][R24][R25]
- **May Mobility**: **[중복·추가 확인] 이전 보고 2026-12-01 · 신규 상용·거래 상태 변화 없음 · Ann Arbor 초대 전용 무인운행 범위 공식 추가 확인**. 회사 공식 페이지에서 Ann Arbor의 2024년 이후 driverless 운행과 초대 전용 승차 범위를 추가 확인했지만, 공개 상용서비스 전환이나 SPAC 거래 종결은 확인되지 않았다. [R27][R28][R37][R38]

확인 기준: 2026-12-02 07:30 한국시간. 공개 저장소의 2026-12-01 보고와 비교해 May Mobility를 제외한 동일 사건·수치의 재보도를 제외했다. [R39]

---

# 주요 신규 업데이트
## [신규] Zoox 샌프란시스코 driverless pilot 확대

- **발표·시행일**: 2026-12-01 현지시간. **당사자·지역**: Zoox·미국 캘리포니아주 샌프란시스코. [R1][R2]
- 승차 가능 구역은 기존 동부 중심에서 Parkmerced·Bayview·Sunset·Richmond·West Portal·Presidio·Haight·Bernal Heights 등을 포함한 도시 대부분으로 확대됐다. [R1][R2]
- 운행시간은 매일 07:00~다음 날 02:00이며, Zoox는 최신 목적형 로보택시를 추가했다고 밝혔지만 차량 수는 공개하지 않았다. [R1][R2][R3]
- **단계 구분**: 차내 안전운전자는 없으나 CPUC의 Driverless Pilot 체계 아래 무료·초대 전용 승차로 운영된다. [R3][R4][R5] CPUC 공개 목록에서 Zoox는 Drivered Pilot과 Driverless Pilot만 보유하며 유상 승객운송 허가는 확인되지 않았다. [R4][R5]
- **안전·원격지원**: Driverless Pilot은 승객이 운행 중 원격 운영자와 항상 통신할 수 있어야 한다. [R5] 공개자료에서 원격지원자의 개입 범위·차량당 비율은 확인되지 않았다. [R3][R5]
- Zoox 공식 X 원문은 직접 접근하지 못해 **[원문 미확인]**으로 표시하며, 공개 서비스 페이지·CPUC·DMV 자료와 보완 보도로 운영 범위와 허가 단계를 교차 확인했다. [R1][R2][R3][R4][R5][R6]

---

# 주요 신규 업데이트
## Waymo–AMD 공급망 · 슬로바키아 규제 시행

- **Waymo·AMD · 발표일 2026-12-01 · 공급망**: 다년 전략적 파트너십에 따라 AMD x86 임베디드 프로세서가 Waymo 자율주행 컴퓨팅 플랫폼의 인지·경로계획·실시간 차량제어를 지원한다. [R7][R8]
- Waymo는 AMD 기술이 이미 해당 워크로드를 지원한다고 설명했지만 계약금액·SKU·최소 공급량·차량 세대·양산 전환 일정은 공개하지 않았다. [R7][R8] 이번 발표는 신규 도시 개시·운행허가·차량 증차 확인이 아니다. [R7]
- **슬로바키아 · 시행일 2026-12-01 · 규제**: 법률 248/2026과 시행령 290/2026이 완전자동 여객·화물 운송의 운영자 허가, 차량·ADS·ODD·도로구역 승인, 경찰 의견 및 운행 감독 절차를 마련했다. [R9][R10][R11]
- 인용 조항은 차내 안전요원을 일률적으로 의무화하지 않지만 슬로바키아 내 기술감독센터와 개입 능력을 요구하며, 원격운전 인수 시 감독자는 차량 한 대만 담당한다. [R9][R10]
- 법 시행은 제도 경로의 개시이며 특정 기업의 허가·차량 승인·유상 운송 개시가 확인된 것은 아니다. [R9][R10][R11]

---

# 기업/지역별 상세 내용
## [유료 기사] XPENG 광저우 시험차·사업모델 확인

- **원문 확인 범위**: 12월 1일 *Wall Street Journal* 원문에서 광저우 시험차가 현재 수십 대이고 수백 대로 늘릴 계획이라는 수치, 플랫폼·택시·차량운영사와의 협의 및 운임 수익배분 구상을 확인했다. [R12]
- **새로 확인된 부분**: 현재 시험차 규모의 범위와 여러 도시·글로벌 모빌리티 사업자를 상대로 한 협의 사실이다. [R12] 협의 상대·도시·계약금액·차량 공급량·상용 시행일은 공개되지 않았다. [R12]
- **기존 내용과 분리**: XPENG은 10월 공식 발표에서 차량 하드웨어 판매, 자율주행 서비스, 수수료 공유와 현지 파트너의 오프라인 운영을 이미 제시했다. [R13] 따라서 기사에 나온 수익모델 자체는 신규 계약 체결로 해석하지 않는다. [R12][R13]
- **단계 구분**: 현재 확인된 상태는 광저우 시험과 사업협의이며, driver-out 유상서비스·플랫폼 계약 실행·대규모 차량 인도는 확인되지 않았다. [R12][R13]

---

# 기업/지역별 상세 내용
## 일본 L2 승객 실증 · TIER IV 개발공정

- **Sodegaura · 시행일 2026-12-01**: TIER IV Minibus 2.2 한 대가 15인승·약 2.6km 노선에서 하루 5왕복 무료 승객 실증을 시작했고 2027년 2월 26일까지 운행할 예정이다. [R15] 운전자가 필요 시 개입하는 Level 2로, L4·driver-out 서비스가 아니다. [R15]
- **Koshien · 시행일 2026-12-01**: Nishinomiya의 두 노선에서 Minibus 2.0 두 대가 14석·노선별 하루 4회 승객 실증을 시작했고 2027년 1월 30일까지 운행할 예정이다. [R16] 안전운전자가 탑승하며 L4 승인은 2027년 목표다. [R16]
- **TIER IV · 발표일 2026-12-01 · 개발기술**: Co-MLOps에 NVIDIA Cosmos·GPU 인프라·DRIVE AGX 평가를 결합해 데이터 선택·라벨링·학습·합성데이터·온칩 평가·최적화를 AI 에이전트가 지원하는 공정을 공개했다. [R14]
- 개발전략·시스템 요구사항·최종 승인은 엔지니어가 담당하고, 실제 차량 검증과 양산 적용·성능개선 수치는 아직 확인되지 않았다. [R14]

---

# 지정 6개사 L4 점검

| 기업 | 이전 보고 이후 확인 결과 | 확인 출처 |
|---|---|---|
| Uber | 신규 확인 사항 없음. 일반 승객 driver-out 개시, 신규 허가, 운영지역·차량 규모 또는 L4 제휴 실행 변화가 확인되지 않았다. [R17] | Uber 공식 |
| Avride | 신규 확인 사항 없음. Dallas·Austin의 driver-out 승인, 안전요원 상태, 운영지역·차량 규모 또는 Uber 서비스 단계 변화가 확인되지 않았다. [R18][R19] | Uber·Texas DPS 공식 |
| Bolt | 신규 확인 사항 없음. Luxembourg L4 시험 이후 안전요원 제거, 일반 승객 상용 개시, 신규 허가·지역·차량 변화가 확인되지 않았다. [R20] | Bolt 공식 |
| Mobileye | 신규 확인 사항 없음. robotaxi 실제 배치, driver-out, 신규 허가, 운영지역·차량 규모 변화가 확인되지 않았다. [R21] | Mobileye 공식 |
| 카카오모빌리티 | 신규 확인 사항 없음. 강남의 자율주행 매니저 동승 상태에서 무인 전환, 추가 허가, 운영지역·차량 규모 또는 L4 제휴 실행 변화가 확인되지 않았다. [R22][R23] | 카카오모빌리티 공식 |
| 쏘카 | 신규 확인 사항 없음. 실제 L4 도로 운행 개시, 안전요원 제거, 신규 허가, 운영지역·차량 규모 또는 MOU 실행 변화가 확인되지 않았다. [R24] | 쏘카 공식 |

---

# May Mobility 심층 점검
## [중복·추가 확인] 이전 보고 2026-12-01 · 신규 상용·거래 상태 변화 없음 · Ann Arbor 초대 전용 무인운행 범위 공식 추가 확인

- **실제 서비스 지역 [중복]**: 미국 공개 승차지역은 Atlanta·Grand Rapids·Eden Prairie이고 Ann Arbor는 전체 승차 페이지에서 invite-only로 구분된다. [R26]
- **Ann Arbor [중복·추가 확인]**: 회사 지역 페이지는 MCity·자사 시험장·공공도로의 supervised와 unsupervised 검증, Driver-out Route, 2024년 이후 Ann Arbor driverless 운행을 설명한다. [R27] 승차는 연락·초대 방식이며 공개 유상서비스 전환은 확인되지 않았다. [R26][R27]
- **Nagoya [중복]**: Sienna 3대가 승하차 지점 5곳·20개 경로·약 33km에서 Level 2 무료 실증을 진행한다. [R31]
- **Arlington [중복·계획]**: Uber 현행 페이지는 자율주행 승차가 아직 제공되지 않는다고 안내하며, 2027년 개시는 계획이다. [R32]
- **신규 확인 결과**: 신규 공개 상용지역이나 일반 승객 driver-out 전환은 확인되지 않았다. [R26][R27][R31][R32]

---

# May Mobility 심층 점검
## 안전요원·무인 수준 · 차량·운영 실적

- **Atlanta [중복]**: 모든 승차에 운전석 standby operator가 탑승해 필요 시 운전대를 인수한다. [R28]
- **Grand Rapids [중복]**: goMARTI는 supervised service이며 모든 차량에 onboard operator가 탑승한다. [R29]
- **Eden Prairie [중복]**: SouthWest Prime은 supervised autonomous service이고 차량 내 operator가 탑승한다. [R30]
- **Remote Assistance [중복]**: Agent는 경로·속도 변경을 제안할 수 있지만 속도·제동·조향·차량 경로 제어에 직접 접근하지 못하며 ADS가 제안을 검증한다. [R33] 이를 원격운전이나 teledriving으로 분류하지 않는다. [R33]
- **회사 실적 [중복]**: 최신 회사 공개치는 상업 승차 60만 회 초과·110만 마일·누적 driver-out 배치 3건이며 더 높은 누계는 확인되지 않았다. [R34]
- **goMARTI [중복]**: 공식 페이지는 AV 6대 중 휠체어 이용 가능 AV 4대와 프로그램 누적 437,538마일 초과·승객 이동 74,194명 초과·휠체어 승차 2,851회 초과를 표시하지만 기준일이 없다. [R29]

---

# May Mobility 심층 점검
## 차량 계획 · 투자·SPAC 일정 · 현대자동차 연관성

- **ID. Buzz [중복·계획]**: 2027년 초 미국 도로시험, 2028년 첫 양산차 인도, 2031년까지 1만 대 초과 배치와 현 세대 대비 50% 이상 비용 절감은 목표다. [R34] 실차 시험·생산·확정 주문은 확인되지 않았다. [R34]
- **투자·SPAC [중복]**: 최신 공식 단계는 11월 24일 Form S-4 제출이다. [R37][R38] 등록서 효력·양사 주주 승인·Nasdaq 조건부 승인·거래 종결은 확인되지 않았으며 계약상 Outside Date는 2027년 5월 26일이다. [R37][R38]
- **현대자동차 연관성**: 최신 파트너·S-4·회사 뉴스 자료에서 현대자동차의 직접 투자·계약·차량 공급·기술 통합 근거는 확인되지 않았다. [R35][R38]
- **판정**: **[중복·추가 확인] 이전 보고 2026-12-01 · 신규 상용·거래 상태 변화 없음 · Ann Arbor 초대 전용 무인운행 범위 공식 추가 확인**. [R27][R37][R38]

---

# 규제·안전
## 무료 무인 파일럿과 법적 운영 경로 구분

- **Zoox·캘리포니아**: 확대된 승차는 차내 안전운전자 없는 Driverless Pilot이지만 무료·초대 전용이며, CPUC 유상 승객운송 허가는 확인되지 않았다. [R3][R4][R5]
- **슬로바키아**: 12월 1일 발효된 제도는 운영자·차량·ADS·ODD·도로구역 승인과 기술감독 체계를 마련했지만 개별 기업 허가나 서비스 개시는 확인하지 않는다. [R9][R10][R11]
- **일본**: Sodegaura와 Koshien의 신규 승객 실증은 안전운전자가 개입 가능한 Level 2이고 L4·driver-out 운행이 아니다. [R15][R16]
- 오늘 확인 범위에서 지정 6개사의 신규 driverless permit, L4 사고·리콜·조사 또는 안전요원 제거는 확인되지 않았다. [R17][R18][R20][R21][R22][R24]

---

# 기술·공급망
## AMD 차량 컴퓨팅 · 에이전틱 개발공정

- **Waymo·AMD · 발표일 2026-12-01**: AMD x86 임베디드 프로세서가 Waymo 플랫폼의 인지·경로계획·실시간 제어를 지원하는 다년 전략적 파트너십이 체결됐다. [R7][R8]
- 미공개 조건은 계약금액·SKU·공급량·적용 차량 세대·전환 일정이며, 특정 차량의 신규 운행 개시나 증차 근거는 아니다. [R7][R8]
- **TIER IV · 발표일 2026-12-01**: AI 에이전트가 Co-MLOps의 데이터·학습·합성·온칩 평가를 지원하되 최종 승인과 전략 결정은 엔지니어가 맡는다. [R14]
- 차량시험·양산 적용·안전인증·개발기간 단축률은 확인되지 않아 개발공정 공개 단계로 분류한다. [R14]

---

# Reference
## R1–R10

- [R1] Zoox, San Francisco service expansion post **[원문 미확인]**, 2026-12-01: https://x.com/zoox/status/2127794480455827842
- [R2] Self Drive News, Zoox Expands San Francisco Robotaxi Service, 2026-12-01: https://selfdrivenews.com/zoox-san-francisco-robotaxi-service-expansion/
- [R3] Zoox, Ride in San Francisco, 2026-12-02 확인: https://zoox.com/san-francisco
- [R4] California Public Utilities Commission, Autonomous Vehicle Program Permits Issued, 2026-12-02 확인: https://webproda.cpuc.ca.gov/regulatory-services/licensing/transportation-licensing-and-analysis-branch/autonomous-vehicle-programs/autonomous-vehicle-program-permits-issued
- [R5] California Public Utilities Commission, Autonomous Vehicle Programs, 2026-12-02 확인: https://www.cpuc.ca.gov/regulatory-services/licensing/transportation-licensing-and-analysis-branch/autonomous-vehicle-programs
- [R6] California DMV, Zoox Approved Areas of Operation for Driverless Testing and Deployment, 2026-12-02 확인: https://www.dmv.ca.gov/portal/vehicle-industry-services/autonomous-vehicles/autonomous-vehicle-testing-permit-holders/zoox-approved-areas-of-operation-for-driverless-testing-and-deployment/
- [R7] Waymo, Waymo × AMD: Powering the Next Generation of Autonomous Driving Compute, 2026-12-01: https://waymo.com/blog/2026/12/waymoxamd/
- [R8] AMD, Waymo Selects AMD to Help Power Autonomous Driving Compute at Scale, 2026-12-01: https://newsroom.amd.com/
- [R9] Slov-Lex, Act No. 248/2026 Coll., 2026-10-09: https://www.slov-lex.sk/ezbierky/pravne-predpisy/SK/ZZ/2026/248/vyhlasene_znenie.html
- [R10] Slov-Lex, Decree No. 290/2026 Coll., 2026-11-27: https://static.slov-lex.sk/pdf/SK/ZZ/2026/290/ZZ_2026_290.pdf

---

# Reference
## R11–R20

- [R11] ROAT, Testing and operation of automated vehicles in Slovakia, 2026-12-02 확인: https://roat.sk/en/topics/testing-and-operation/
- [R12] The Wall Street Journal, XPENG Seeks to Monetize Self-Driving Technology With Robotaxi Partnerships **[유료 기사]**, 2026-12-01: https://www.wsj.com/business/autos/xpeng-seeks-to-monetize-self-driving-technology-with-robotaxi-partnerships-524d1267
- [R13] XPENG, XPENG Maps Out Its “Physical AI” Vision with Robotaxi, VLA 2.0, and New Generation Iron, 2026-10-08: https://www.xpeng.com/pressroom/news/01a11addc34ca0e70a9e8a0282360128
- [R14] TIER IV, TIER IV Unveils Agentic AI-Driven Development, 2026-12-01: https://tier4.co.jp/en/updates/press-release/20261201-tieriv-unveils-agentic-ai-driven-development
- [R15] Sodegaura City, 自動運転バス通常運行, 2026-12-01: https://www.city.sodegaura.lg.jp/site/autonomousbus/autonomousbusnormaloperation.html
- [R16] Hanshin Electric Railway, Hanshin Smart Eco Line Koshien, 2026-12-02 확인: https://www.hanshin.co.jp/smartecoline/
- [R17] Uber, Autonomous Mobility, 2026-12-02 확인: https://www.uber.com/us/en/newsroom/autonomous/
- [R18] Uber, Self-driving cars in Dallas, TX, 2026-12-02 확인: https://www.uber.com/us/en/r/autonomous/dallas-tx-us/
- [R19] Texas Department of Public Safety, Avride First Responder Interaction Plan, 2026-12-02 확인: https://www.dps.texas.gov/sites/default/files/documents/highwaypatrol/cav/plans/avride.pdf
- [R20] Bolt, Autonomous Vehicles and Technology, 2026-12-02 확인: https://bolt.eu/en/blog/category/autonomous-solutions/

---

# Reference
## R21–R30

- [R21] Mobileye, News, 2026-12-02 확인: https://www.mobileye.com/news/
- [R22] 카카오모빌리티, Autonomous Mobility, 2026-12-02 확인: https://www.kakaomobility.com/autonomous
- [R23] 카카오모빌리티, Newsroom, 2026-12-02 확인: https://www.kakaomobility.com/newsroom/news
- [R24] 쏘카, 쏘카·에이펙스·현대자동차와 자율주행 사업 MOU 체결, 2026-11-13: https://www.socarcorp.kr/blog/783
- [R25] DailyReportAnalysis, 자율주행 데일리 리포트 2026-12-01, 2026-12-01: https://github.com/graycoral/DailyReportAnalysis/blob/main/data/reports/2026-12-01/autonomous_driving_daily_2026-12-01.md
- [R26] May Mobility, Ride with May, 2026-12-02 확인: https://maymobility.com/ride
- [R27] May Mobility, Ann Arbor Service, 2026-12-02 확인: https://maymobility.com/get-a-may/ann-arbor
- [R28] Lyft, May Mobility in Atlanta, 2026-12-02 확인: https://www.lyft.com/autonomous/maymobility
- [R29] goMARTI, About goMARTI, 2026-12-02 확인: https://gomarti.com/about/
- [R30] SouthWest Transit, SW Prime, 2026-12-02 확인: https://swtransit.org/sw-prime/

---

# Reference
## R31–R39

- [R31] Aichi Prefecture, 名古屋市都心部での自動運転車両の運行について, 2026-08-17: https://www.pref.aichi.jp/press-release/jidounten/toshin-2026.html
- [R32] Uber, Self-driving robotaxis in Arlington, TX, 2026-12-02 확인: https://www.uber.com/us/en/r/autonomous/arlington-tx-us/
- [R33] May Mobility, What May Mobility Remote Assistance Does—and Doesn't Do, 2026-04-29: https://maymobility.com/en/news/what-may-mobility-remote-assistance-does-and-doesnt-do
- [R34] May Mobility, May Mobility Plans to Bring Autonomous Volkswagen ID. Buzz Vehicles to Global Robotaxi Platforms, 2026-11-12: https://maymobility.com/en/news/may-mobility-plans-to-bring-autonomous-volkswagen-id-buzz-vehicles-to-global-robotaxi-platforms/
- [R35] May Mobility, Partnerships, 2026-12-02 확인: https://maymobility.com/en/partners
- [R36] U.S. SEC, May Mobility EDGAR company filings, 2026-12-02 확인: https://www.sec.gov/edgar/browse/?CIK=0002100802
- [R37] U.S. SEC, EDGAR Filing Documents for Form S-4, Accession No. 0001213900-26-123321, 2026-11-24: https://www.sec.gov/Archives/edgar/data/2111542/000121390026123321/0001213900-26-123321-index.htm
- [R38] U.S. SEC, ACP Holdings Acquisition Corp. and May Mobility Form S-4, 2026-11-24: https://www.sec.gov/Archives/edgar/data/2111542/000121390026123321/ea0307637-02.htm
- [R39] DailyReportAnalysis, 자율주행 데일리 리포트 2026-12-01, 2026-12-01: https://github.com/graycoral/DailyReportAnalysis/blob/main/data/reports/2026-12-01/autonomous_driving_daily_2026-12-01.md

[R1]: https://x.com/zoox/status/2127794480455827842
[R2]: https://selfdrivenews.com/zoox-san-francisco-robotaxi-service-expansion/
[R3]: https://zoox.com/san-francisco
[R4]: https://webproda.cpuc.ca.gov/regulatory-services/licensing/transportation-licensing-and-analysis-branch/autonomous-vehicle-programs/autonomous-vehicle-program-permits-issued
[R5]: https://www.cpuc.ca.gov/regulatory-services/licensing/transportation-licensing-and-analysis-branch/autonomous-vehicle-programs
[R6]: https://www.dmv.ca.gov/portal/vehicle-industry-services/autonomous-vehicles/autonomous-vehicle-testing-permit-holders/zoox-approved-areas-of-operation-for-driverless-testing-and-deployment/
[R7]: https://waymo.com/blog/2026/12/waymoxamd/
[R8]: https://newsroom.amd.com/
[R9]: https://www.slov-lex.sk/ezbierky/pravne-predpisy/SK/ZZ/2026/248/vyhlasene_znenie.html
[R10]: https://static.slov-lex.sk/pdf/SK/ZZ/2026/290/ZZ_2026_290.pdf
[R11]: https://roat.sk/en/topics/testing-and-operation/
[R12]: https://www.wsj.com/business/autos/xpeng-seeks-to-monetize-self-driving-technology-with-robotaxi-partnerships-524d1267
[R13]: https://www.xpeng.com/pressroom/news/01a11addc34ca0e70a9e8a0282360128
[R14]: https://tier4.co.jp/en/updates/press-release/20261201-tieriv-unveils-agentic-ai-driven-development
[R15]: https://www.city.sodegaura.lg.jp/site/autonomousbus/autonomousbusnormaloperation.html
[R16]: https://www.hanshin.co.jp/smartecoline/
[R17]: https://www.uber.com/us/en/newsroom/autonomous/
[R18]: https://www.uber.com/us/en/r/autonomous/dallas-tx-us/
[R19]: https://www.dps.texas.gov/sites/default/files/documents/highwaypatrol/cav/plans/avride.pdf
[R20]: https://bolt.eu/en/blog/category/autonomous-solutions/
[R21]: https://www.mobileye.com/news/
[R22]: https://www.kakaomobility.com/autonomous
[R23]: https://www.kakaomobility.com/newsroom/news
[R24]: https://www.socarcorp.kr/blog/783
[R25]: https://github.com/graycoral/DailyReportAnalysis/blob/main/data/reports/2026-12-01/autonomous_driving_daily_2026-12-01.md
[R26]: https://maymobility.com/ride
[R27]: https://maymobility.com/get-a-may/ann-arbor
[R28]: https://www.lyft.com/autonomous/maymobility
[R29]: https://gomarti.com/about/
[R30]: https://swtransit.org/sw-prime/
[R31]: https://www.pref.aichi.jp/press-release/jidounten/toshin-2026.html
[R32]: https://www.uber.com/us/en/r/autonomous/arlington-tx-us/
[R33]: https://maymobility.com/en/news/what-may-mobility-remote-assistance-does-and-doesnt-do
[R34]: https://maymobility.com/en/news/may-mobility-plans-to-bring-autonomous-volkswagen-id-buzz-vehicles-to-global-robotaxi-platforms/
[R35]: https://maymobility.com/en/partners
[R36]: https://www.sec.gov/edgar/browse/?CIK=0002100802
[R37]: https://www.sec.gov/Archives/edgar/data/2111542/000121390026123321/0001213900-26-123321-index.htm
[R38]: https://www.sec.gov/Archives/edgar/data/2111542/000121390026123321/ea0307637-02.htm
[R39]: https://github.com/graycoral/DailyReportAnalysis/blob/main/data/reports/2026-12-01/autonomous_driving_daily_2026-12-01.md
