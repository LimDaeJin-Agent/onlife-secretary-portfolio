# <img src="images/logo.png" alt="온생비서" height="44" align="absmiddle"> 포트폴리오

<b>태어나서 할머니, 할아버지가 될 때까지, 우리 가족을 도와주는 AI 비서</b>

우리 가족에게 필요한 정보를 몰라서 놓치지 않도록 제가 기획한 비서입니다. 무엇을 어떻게 만들지는 제가 정하고 직접 써 보며 고쳤고, 코드는 AI가 작성한 <b>논코딩 1인 프로젝트</b>입니다. 이 화면에서 바로 읽거나, 웹 포트폴리오에서 편하게 볼 수 있습니다.

## 보는 방법 고르기

<table>
<tr><th align="left" width="230">바로 가기</th><th align="left">이럴 때 좋습니다</th></tr>
<tr><td>🌐 <a href="https://limdaejin-agent.github.io/onlife-secretary-portfolio/"><b>웹 포트폴리오 열기</b></a></td><td>왼쪽 차례를 누르며 한 항목씩 보고 싶을 때</td></tr>
<tr><td>📖 <a href="#toc"><b>이 화면에서 읽기</b></a></td><td>GitHub에서 바로 내용을 확인하고 싶을 때</td></tr>
<tr><td>💻 <a href="https://project-onsaeng.streamlit.app"><b><img src="images/logo.png" alt="온생비서" height="20" align="absmiddle"> 실행 (PC)</b></a></td><td>직접 질문하며 써 보고 싶을 때</td></tr>
<tr><td>📱 <a href="https://limdaejin-agent.github.io/onlife-secretary-portfolio/onsaeng.apk"><b>앱 내려받기 (안드로이드)</b></a></td><td>휴대폰에 설치해 써 보고 싶을 때</td></tr>
</table>

<a href="https://limdaejin-agent.github.io/onlife-secretary-portfolio/"><img src="preview.png" alt="웹 포트폴리오 첫 화면. 누르면 웹 포트폴리오가 열립니다" width="760"></a>

<sub>그림을 누르면 웹 포트폴리오가 열립니다</sub>

<a name="toc"></a>

## 차례

<table>
<tr><th align="left"><a href="#chapter1">Chapter 1. 기획과 소개</a></th><th align="left"><a href="#chapter2">Chapter 2. 기술과 예외 처리</a></th><th align="left"><a href="#chapter3">Chapter 3. 실행 화면</a></th></tr>
<tr>
<td valign="top" width="275"><a href="#intro">1. 한눈에 보기</a><br><a href="#why">2. 기획: 왜 만들었나</a><br><a href="#structure">3. 구조: 어떻게 움직이나</a><br><a href="#feature">4. 기능: 무엇을 해 주나</a><br><a href="#solve">5. 문제 해결: 어려움과 극복</a><br><a href="#quality">6. 품질: 어떻게 높였나</a><br><a href="#safe">7. 안전: 개인정보와 위험한 질문</a><br><a href="#end">8. 마무리</a></td>
<td valign="top" width="275"><a href="#t-map">1. 기술 한눈에 보기</a><br><a href="#t-graph">2. LangGraph: 비서들의 일 순서</a><br><a href="#t-llm">3. Gemini: AI 부르기와 검색 연동</a><br><a href="#t-rag">4. RAG: 정책 찾기</a><br><a href="#t-law">5. 법령 DB: 근거가 되는 법 찾기</a><br><a href="#t-guard">6. 가드레일: 위험한 질문과 답 막기</a><br><a href="#t-ocr">7. OCR: 사진 속 글자 읽기</a><br><a href="#t-pii">8. 개인정보 가리기와 원본 삭제</a><br><a href="#t-sec">9. 보안: 암호화와 로그인</a><br><a href="#t-api">10. 공공데이터 API 연결</a><br><a href="#t-fast">11. 속도: 동시에 하고 기억하기</a><br><a href="#t-ops">12. 배포와 품질 검사</a></td>
<td valign="top" width="275"><a href="#s-try">1. 휴대폰 앱 눌러 보기</a><br><a href="#s-web">2. 브라우저 실행 화면</a><br><a href="#s-app">3. 안드로이드 실행 화면</a></td>
</tr>
</table>

---

<a name="chapter1"></a>

# Chapter 1. 기획과 소개

<a name="intro"></a>

## 1. 한눈에 보기

### 1) 온생(On 生) 비서란?

<b>생(生)에 항상 함께하는 비서</b>라는 뜻입니다. 어린아이부터 어르신까지 누구나 늘 곁에서 도움을 받을 수 있는, <b>나와 내 가족만을 위한 비서</b>입니다.

정책과 신청 방법, 자산 관리와 재테크, 계약서 분석, 유행과 여행 정보까지 알려 주는 똑똑하고 유능한 비서입니다.

### 2) 제작 배경

여기저기 흩어진 정책 정보를 <b>우리 가족에게 맞춰</b> 받을 수 있으면 좋겠다는 생각에서 시작했습니다. 저는 여기에 자산, 문서, 문화까지 더해, 가족에게 필요한 문제를 한곳에서 푸는 통합 비서로 넓혔습니다.

### 3) 기획 및 개발 담당

임대진 (1인 기획 및 개발)

### 4) 제작 기간

2026년 12월 8일부터 약 3주

### 5) 제작 방법

<b>논코딩 방식</b>: 무엇을 어떻게 만들지는 제가 정했고, 코드는 AI가 작성했습니다.

<table>
<tr><th align="left" width="50%">제가 한 일</th><th align="left" width="50%">AI가 한 일</th></tr>
<tr><td width="50%">불편한 점을 찾고 필요한 기능 기획</td><td width="50%">가능한 방법 제안</td></tr>
<tr><td width="50%">방법을 비교해서 결정</td><td width="50%">정한 대로 코드 작성</td></tr>
<tr><td width="50%">공공데이터 서비스 신청과 키 발급</td><td width="50%">받은 키를 앱에 연결</td></tr>
<tr><td width="50%">직접 써 보고 고칠 점 찾기</td><td width="50%">수정과 검사</td></tr>
</table>

### 6) 주요 기능

<table>
<tr><th align="left" width="150">메인 비서</th><td>· 질문을 읽고 알맞은 비서에게 연결, 여러 비서의 답을 한 화면에 정리<br>· 위험한 질문 막기<br>· 예전 답과 비교하여 달라진 점 안내</td></tr>
<tr><th align="left" width="150">정책 비서</th><td>· 여러 기관의 정책 정보를 모으고 정리하여 제공<br>· 기관에 방문할 때 쓸 질문 만들기</td></tr>
<tr><th align="left" width="150">자산 관리 비서</th><td>· 재무 상태 점검과 관리 방법, 재테크 정보 제공<br>· 시중 은행의 예금·적금 상품 정보 제공<br>· 최신 경제 뉴스 요약<br>· 영수증 사진을 넣으면 가계부 자동 정리</td></tr>
<tr><th align="left" width="150">문서 비서</th><td>· 문서를 올리면 개인정보를 자동으로 흐리게 처리, 직접 골라 지우기도 가능<br>· 문구를 분석하고 바꿔 쓸 문장 제시<br>· 정보가 새어 나가지 않도록, 가림 확인이 끝나면 원본 자료 바로 삭제</td></tr>
<tr><th align="left" width="150">문화 비서</th><td>· 유튜브·인스타그램 등의 유행 정보와 공연·축제 정보 제공<br>· 찾은 정보로 여행 일정을 짜고 교통편 안내</td></tr>
</table>

### 7) 주요 성과

<table>
<tr><th align="left" width="150">속도</th><td>여행 계획 만드는 시간을 <b>84초에서 약 9초</b>로 줄임</td></tr>
<tr><th align="left" width="150">안정성</th><td>기능 검사 <b>540개</b> 모두 통과 (2026년 12월 31일)</td></tr>
<tr><th align="left" width="150">자료</th><td>법과 규칙 <b>약 3만 개</b>를 찾아볼 수 있음</td></tr>
</table>

<sub>시간은 제 컴퓨터에서 잰 값입니다. 자세한 내용은 6번 "품질"에 있습니다.</sub>

<p align="right"><a href="#toc">▲ 차례로</a></p>

<a name="why"></a>

## 2. 기획: 왜 만들었나

> <b>몰라서 못 받는 도움이 없도록</b>

### 1) 무엇이 불편한가?

우리 가족이 받을 수 있는 정책을 알아보려면 여러 사이트를 하나씩 찾아 들어가야 했습니다. 정보는 <b>여기저기 흩어져 있고</b>, 어렵게 찾아도 <b>전문용어가 많아</b> 나에게 도움이 되는 것인지 모르고 지나치기 쉬웠습니다. 저는 어르신이라면 더 어려우실 것이라고 생각했습니다.

### 2) 무엇을 개선하려고 생각했나?

<table>
<tr><th align="left" width="150">처음 생각</th><td>흩어진 정책 정보를 모아서, <b>우리 가족에게 맞는 것만</b> 알려 주는 수단이 있으면 좋겠다고 생각했습니다</td></tr>
<tr><th align="left" width="150">더 커진 생각</th><td>정책만이 아니라, 우리 가족에게 필요한 <b>대부분의 문제를 한곳에서</b> 풀어 주고 추천해 주는 비서로 넓히기로 했습니다</td></tr>
<tr><th align="left" width="150">줄인 것</th><td>대출과 금융거래 기록까지 다루려고 했지만, 자료가 너무 많고 개인의 비밀이라 뺐습니다. 대신 저축 상품과 재테크 정보, 계약서 분석을 넣었습니다</td></tr>
<tr><th align="left" width="150">그래서 만든 것</th><td>정책, 자산, 문서, 문화를 맡은 비서들이 함께 일하는 <b>통합 비서</b>입니다</td></tr>
</table>

### 3) 누구를 위한 것인가?

아이부터 할머니, 할아버지까지 <b>우리 가족 모두</b>를 위한 비서입니다. 가족 구성원의 정보와 재무 상태를 공유하면 그에 맞춰 답합니다.

처음에는 40대를 대상으로 잡을까 고민했습니다. 하지만 40대 부모가 아이를 위한 정책을 찾는다면 기준은 부모가 아니라 <b>아이의 나이</b>여야 합니다. 그래서 대상 나이를 정해 두지 않고, 질문에 나온 사람의 나이에 맞춰 답하도록 정했습니다.

### 4) 기획의 핵심

> 💡 <b>대신 해 주는 비서가 아니라, 몰랐던 것을 알게 해 주는 우리 가족 맞춤 비서입니다.</b>

1. <b>맞춤:</b> 우리 가족에게 맞는 것만 고르게 했습니다
2. <b>통합:</b> 여러 문제를 한곳에서 물어볼 수 있게 했습니다
3. <b>쉬운 안내:</b> 어떻게 하면 되는지까지 쉬운 말로 알려 주게 했습니다

### 5) 다른 비서 앱과 무엇이 다른가?

<table>
<tr><th align="left" width="50%">흔히 쓰는 비서 앱</th><th align="left" width="50%"><img src="images/logo.png" alt="온생비서" height="20" align="absmiddle"></th></tr>
<tr><td width="50%">전화 걸기, 예약하기, 문의하기처럼 <b>할 수 있지만 귀찮은 일</b>을 대신 해 줍니다</td><td width="50%">우리 가족에게 필요한데 <b>몰라서 못 하던 일</b>을 알려 주고, 어떻게 하면 되는지도 알려 줍니다</td></tr>
</table>

저는 이 차이를 가장 중요하게 생각하며 만들었습니다.

<p align="right"><a href="#toc">▲ 차례로</a></p>

<a name="structure"></a>

## 3. 구조: 어떻게 움직이나

### 1) 전체 에이전트 흐름도

저는 모든 질문이 먼저 메인 비서에게 가도록 설계했습니다. 메인 비서가 알맞은 비서를 부르고, 돌아온 답을 한 번 더 확인해서 보여 줍니다.

<table>
<tr>
<td colspan="4" align="center" width="820"><b>질문하기</b><br><sub>궁금한 것을 평소 말투로 적습니다</sub></td>
</tr>
<tr>
<td colspan="4" align="center">⬇</td>
</tr>
<tr>
<td colspan="4" align="center" width="820"><b>메인 비서: 질문 살펴보기</b><br><sub>① 위험한 질문 막기 → ② 우리 가족 정보 보기 → ③ 누구를 위한 어떤 질문인지 알기 → ④ 예전 답 찾기</sub></td>
</tr>
<tr>
<td colspan="4" align="center">⬇ 필요한 비서만, 여러 명이면 한꺼번에</td>
</tr>
<tr>
<td align="center" width="205"><b>정책·정보 비서</b><br><sub>받을 수 있는 도움</sub></td>
<td align="center" width="205"><b>자산 관리 비서</b><br><sub>우리 집 돈</sub></td>
<td align="center" width="205"><b>문서 비서</b><br><sub>계약서</sub></td>
<td align="center" width="205"><b>문화 비서</b><br><sub>유행과 나들이</sub></td>
</tr>
<tr>
<td colspan="4" align="center">⬇</td>
</tr>
<tr>
<td colspan="4" align="center" width="820"><b>메인 비서: 답 확인하기</b><br><sub>⑤ 틀린 곳이 없는지 검사 (문제가 있으면 한 번 다시) → ⑥ 쉬운 말로 정리 → ⑦ 다음에 비교할 수 있게 기록</sub></td>
</tr>
<tr>
<td colspan="4" align="center">⬇</td>
</tr>
<tr>
<td colspan="4" align="center" width="820"><b>답 보기</b><br><sub>답과 출처, 예전 답과 달라진 점</sub></td>
</tr>
</table>

### 2) 외부 서비스의 역할과 흐름도

<img src="images/logo.png" alt="온생비서" height="20" align="absmiddle">는 혼자 움직이지 않습니다. 집에 책장과 서랍이 있듯이, 맡은 일이 다른 여러 서비스를 함께 쓰도록 구성했습니다.

#### (1) GitHub: 코드와 법령 DB를 모아 두는 책장

1. 앱의 코드를 보관하고, 언제 무엇을 고쳤는지 기록합니다
2. 마음에 들지 않으면 예전 모습으로 되돌릴 수 있습니다
3. 법과 규칙 약 3만 개를 담은 <b>법령 DB</b>를 만들어, 코드와 다른 저장소에 따로 보관합니다

##### 코드가 앱이 되는 길

<table><tr>
<td align="center"><b>코드 고치기</b><br><sub>내 컴퓨터</sub></td>
<td>→</td>
<td align="center"><b>GitHub에 올리기</b><br><sub>바뀐 점 기록</sub></td>
<td>→</td>
<td align="center"><b>Streamlit이 받기</b><br><sub>저절로 새 앱으로</sub></td>
<td>→</td>
<td align="center"><b>누구나 쓰기</b><br><sub>인터넷 주소로 접속</sub></td>
</tr></table>

##### 법령 DB가 쓰이는 길

<table><tr>
<td align="center"><b>법 모으기</b><br><sub>국가법령정보센터</sub></td>
<td>→</td>
<td align="center"><b>법령 DB 만들기</b><br><sub>법과 찾아보기 표를 한 파일로</sub></td>
<td>→</td>
<td align="center"><b>GitHub에 올리기</b><br><sub>누구나 볼 수 있는 칸</sub></td>
<td>→</td>
<td align="center"><b>앱이 내려받기</b><br><sub>앱이 처음 켜질 때</sub></td>
<td>→</td>
<td align="center"><b>법 찾기</b><br><sub>계약서와 관련된 법</sub></td>
</tr></table>

##### 법령 DB를 Supabase에 넣지 않은 이유

법령 DB에는 법과 규칙 약 3만 개, 조문 약 52만 개가 들어 있어 크기가 약 350MB나 됩니다. 무료 용량이 모자라 앱을 못 쓰게 되면 안 된다고 생각해, 아래 이유로 GitHub를 골랐습니다.

<table>
<tr><th align="left" width="150">이유</th><th align="left">설명</th></tr>
<tr><th align="left" width="150">① 자리가 부족함</th><td>Supabase의 무료 공간은 500MB입니다. 법령 DB를 넣으면 절반이 훨씬 넘게 차서, 가족 정보와 정책을 넣을 자리가 모자랄 수 있습니다</td></tr>
<tr><th align="left" width="150">② 큰 파일을 둘 수 있음</th><td>GitHub의 파일 나눠 주는 칸(Releases)에는 파일 하나를 2GB까지 무료로 올릴 수 있습니다</td></tr>
<tr><th align="left" width="150">③ 비밀이 아님</th><td>법은 누구나 볼 수 있는 내용이라 공개된 곳에 두어도 됩니다. 지켜야 할 가족 정보는 Supabase에만 둡니다</td></tr>
<tr><th align="left" width="150">④ 자주 바뀌지 않음</th><td>가족 정보처럼 수시로 고치는 자료가 아니라서, 한 파일로 만들어 두고 필요할 때 새 파일로 바꾸면 됩니다</td></tr>
</table>

<b>정리하면</b>, 자주 바뀌고 지켜야 하는 정보는 서랍(Supabase)에, 크고 누구나 볼 수 있는 법은 책장(GitHub)에 두었습니다.

#### (2) Supabase: 정보를 넣어 두는 서랍

1. 회원과 가족 정보, 가계부, 자산 기록을 보관합니다
2. 모아 둔 정책과 뉴스, 예전에 나눈 대화를 보관합니다
3. 낱말이 달라도 뜻이 비슷한 정책을 찾아 줍니다

##### 질문이 답이 되는 길

<table><tr>
<td align="center"><b>질문하기</b><br><sub>"첫째가 받을 지원금은?"</sub></td>
<td>→</td>
<td align="center"><b>가족 정보 꺼내기</b><br><sub>Supabase</sub></td>
<td>→</td>
<td align="center"><b>맞는 정책 찾기</b><br><sub>Supabase</sub></td>
<td>→</td>
<td align="center"><b>답하기</b><br><sub>쉬운 말로 정리</sub></td>
<td>→</td>
<td align="center"><b>기록하기</b><br><sub>Supabase</sub></td>
</tr></table>

##### 정책이 새로워지는 길

<table><tr>
<td align="center"><b>정책 모으기</b><br><sub>하루 두 번, 공공데이터</sub></td>
<td>→</td>
<td align="center"><b>바뀐 곳 찾기</b><br><sub>예전 내용과 비교</sub></td>
<td>→</td>
<td align="center"><b>따로 저장하기</b><br><sub>Supabase에 1번, 2번</sub></td>
<td>→</td>
<td align="center"><b>알려 주기</b><br><sub>바뀐 내용 보여 주기</sub></td>
</tr></table>

#### (3) 함께 쓰는 다른 서비스

<table>
<tr><th align="left" width="150">Gemini</th><td>질문의 뜻을 알아듣고 답을 쉬운 말로 쓰는 AI입니다</td></tr>
<tr><th align="left" width="150">공공데이터</th><td>나라에서 알려 주는 정책, 집값, 예금 금리, 법, 공연, 열차 시간을 가져옵니다</td></tr>
<tr><th align="left" width="150">Streamlit</th><td>앱 화면을 보여 주고, 인터넷에서 누구나 열 수 있게 해 줍니다</td></tr>
</table>

<p align="right"><a href="#toc">▲ 차례로</a></p>

<a name="feature"></a>

## 4. 기능: 무엇을 해 주나

### 1) 주요 기능

1. <b>한 번만 물어보면 됩니다</b><br>알맞은 비서를 저절로 찾아 주고, 질문이 여러 가지면 여러 비서가 함께 답합니다
2. <b>우리 가족에게 맞춰 답합니다</b><br>가족의 나이, 사는 곳, 재무 상태를 보고 맞는 것만 고릅니다
3. <b>어디에서 찾았는지 알려 줍니다</b><br>답과 함께 출처를 보여 줘서 직접 확인할 수 있습니다
4. <b>달라진 점을 알려 줍니다</b><br>예전 답과 지금 답을 비교해 줍니다
5. <b>전문가와 상담 시 필요한 질문을 선별, 작성하여 사용자에게 도움을 줍니다</b><br>상담하러 갈 때 그대로 들고 갈 수 있습니다

### 2) 비서별 소개

<sub>화면 속 가족과 돈, 계약서는 모두 보여 주려고 만든 가짜 정보입니다. "(예시)"라고 적힌 정책도 연습용입니다.</sub>

#### (1) 메인 비서

> <b>질문을 듣고, 알맞은 비서에게 전해 줍니다</b>

병원에 가면 안내 데스크에서 "안과로 가세요" 하고 알려 주듯이, 어느 비서에게 물어야 할지 몰라도 되도록 메인 비서에게 안내 데스크 역할을 맡겼습니다.

##### ① 흐름도

<table><tr>
<td align="center"><b>질문 받기</b></td>
<td>→</td>
<td align="center"><b>질문 파악</b><br><sub>법적, 도덕적, 윤리적 문제가 있는 질문으로 판단될 경우 답변하지 않음</sub></td>
<td>→</td>
<td align="center"><b>누구의 질문?</b><br><sub>모르면 다시 물어봄</sub></td>
<td>→</td>
<td align="center"><b>비서 부르기</b><br><sub>여러 명도 한꺼번에</sub></td>
<td>→</td>
<td align="center"><b>답 확인하기</b><br><sub>검사하고 쉬운 말로</sub></td>
</tr></table>

##### ② 유용한 기능

- 질문을 읽고 어느 비서가 맡을지 정합니다
- 위험한 질문은 다른 비서에게 보내기 전에 막습니다
- 예전에 물어본 것을 기억했다가, 답이 달라졌으면 알려 줍니다

##### ③ 실제 화면

<a href="images/feature-main.jpg"><img src="images/feature-main.jpg" alt="질문 하나에 정책·정보 비서와 자산 관리 비서가 함께 답한 화면" width="760"></a>

<sub>질문 하나에 정책·정보 비서와 자산 관리 비서가 함께 답한 화면</sub>

#### (2) 정책·정보 비서

> <b>우리 가족이 받을 수 있는 도움을 찾아 줍니다</b>

##### ① 흐름도

<table><tr>
<td align="center"><b>찾을 말 정하기</b><br><sub>질문의 뜻 알기</sub></td>
<td>→</td>
<td align="center"><b>정책 찾기</b><br><sub>모아 둔 자료와 공공데이터</sub></td>
<td>→</td>
<td align="center"><b>가족과 맞춰 보기</b><br><sub>나이, 소득, 사는 곳</sub></td>
<td>→</td>
<td align="center"><b>앞으로 받을 것</b><br><sub>1~2년 뒤까지</sub></td>
<td>→</td>
<td align="center"><b>신청 방법</b><br><sub>순서와 필요한 서류</sub></td>
</tr></table>

##### ② 유용한 기능

- 가족의 나이와 형편에 맞는 도움을 찾습니다
- 무엇을 얼마나 받는지, 어디에 어떻게 신청하는지 알려 줍니다
- 전에 알려 준 내용이 바뀌면 바뀐 곳을 보여 줍니다

##### ③ 실제 화면

<a href="images/feature-policy.jpg"><img src="images/feature-policy.jpg" alt="첫째에게 맞는 정책을 모아 보여 주는 화면" width="760"></a>

<sub>첫째에게 맞는 정책을 모아 보여 주는 화면</sub>

#### (3) 자산 관리 비서

> <b>영수증을 읽어 가계부를 써 주고, 우리 집 돈의 건강을 알려 줍니다</b>

##### ① 흐름도

<b>영수증을 넣으면</b>

<table><tr>
<td align="center"><b>사진 넣기</b><br><sub>여러 장 한꺼번에</sub></td>
<td>→</td>
<td align="center"><b>글자 읽기</b><br><sub>날짜, 가게, 금액</sub></td>
<td>→</td>
<td align="center"><b>겹치는지 보기</b><br><sub>같은 것은 하나만</sub></td>
<td>→</td>
<td align="center"><b>가계부에 적기</b><br><sub>날짜에 맞는 주로</sub></td>
<td>→</td>
<td align="center"><b>살펴보기</b><br><sub>평소보다 큰 지출</sub></td>
</tr></table>

<b>돈에 대해 물어보면</b>

<table><tr>
<td align="center"><b>질문 나누기</b><br><sub>저축, 대출, 집, 뉴스</sub></td>
<td>→</td>
<td align="center"><b>자료 찾기</b><br><sub>금리와 집값</sub></td>
<td>→</td>
<td align="center"><b>계산하기</b><br><sub>정해진 계산식으로</sub></td>
<td>→</td>
<td align="center"><b>표현 검사</b><br><sub>"꼭 사세요" 같은 말 지우기</sub></td>
<td>→</td>
<td align="center"><b>답하기</b></td>
</tr></table>

##### ② 유용한 기능

- 영수증 사진을 여러 장 넣으면 날짜, 가게, 금액을 읽어 가계부에 적습니다
- 글자가 흐려서 못 읽은 영수증은 따로 모아, 사진을 보며 직접 적을 수 있게 합니다
- 버는 돈, 모은 돈, 빌린 돈을 보고 우리 집 돈이 얼마나 튼튼한지 알려 줍니다

##### ③ 실제 화면

<a href="images/feature-asset.jpg"><img src="images/feature-asset.jpg" alt="이번 달 생활비가 얼마나 남았는지 보여 주는 가계부" width="760"></a>

<sub>이번 달 생활비가 얼마나 남았는지 보여 주는 가계부</sub>

#### (4) 문서 비서

> <b>계약서에서 나에게 불리한 곳을 찾아 줍니다</b>

계약서는 "우리 이렇게 약속해요" 하고 적은 종이입니다. 그런데 글이 길고 말이 어려워서, 나에게 불리한 약속이 있어도 모르고 지나치기 쉽습니다. 그래서 사진만 찍어 올리면 살펴봐 주는 비서를 만들었습니다.

##### ① 흐름도

<table><tr>
<td align="center"><b>사진·파일 넣기</b></td>
<td>→</td>
<td align="center"><b>개인정보 가리기</b><br><sub>이름, 주소, 전화번호</sub></td>
<td>→</td>
<td align="center"><b>직접 확인하기</b><br><sub>원본 사진은 바로 삭제</sub></td>
<td>→</td>
<td align="center"><b>불리한 곳 찾기</b><br><sub>관련된 법도 함께</sub></td>
<td>→</td>
<td align="center"><b>고칠 문장 보기</b><br><sub>물어볼 질문까지</sub></td>
</tr></table>

##### ② 유용한 기능

- 계약서 사진이나 파일을 읽고 불리할 수 있는 곳을 찾습니다
- 어떤 법과 관계있는지 찾아보고, 고칠 문장을 알려 줍니다
- 원래 계약서와 고친 계약서를 나란히 보여 줍니다

##### ③ 실제 화면

<a href="images/feature-document.jpg"><img src="images/feature-document.jpg" alt="계약서에서 이름, 전화번호, 주소를 먼저 가린 화면" width="760"></a>

<sub>계약서에서 이름, 전화번호, 주소를 먼저 가린 화면</sub>

#### (5) 문화 비서

> <b>요즘 유행을 알려 주고, 우리 가족 나들이 계획을 짜 줍니다</b>

##### ① 흐름도

<table><tr>
<td align="center"><b>나이 확인</b><br><sub>만 18세가 안 되면 보호</sub></td>
<td>→</td>
<td align="center"><b>해로운지 보기</b><br><sub>해로우면 여기서 멈춤</sub></td>
<td>→</td>
<td align="center"><b>찾기</b><br><sub>공연, 축제, 유행</sub></td>
<td>→</td>
<td align="center"><b>계획 짜기</b><br><sub>여행이면 시간표로</sub></td>
<td>→</td>
<td align="center"><b>답하기</b><br><sub>가족 누구에게 좋은지</sub></td>
</tr></table>

##### ② 유용한 기능

- 요즘 유행하는 것과 공연, 축제를 찾아 영상이나 사진과 함께 보여 줍니다
- 여행 날짜와 장소를 말하면 시간 순서대로 계획을 짜 줍니다
- 만 18세가 안 된 사용자에게는 해로운 내용을 걸러 줍니다

##### ③ 실제 화면

<a href="images/feature-culture.jpg"><img src="images/feature-culture.jpg" alt="첫째와 볼 만한 공연을 찾은 화면" width="760"></a>

<sub>첫째와 볼 만한 공연을 찾은 화면</sub>

<p align="right"><a href="#toc">▲ 차례로</a></p>

<a name="solve"></a>

## 5. 문제 해결: 어려움과 극복

> <b>직접 써 보고, 묻고, 고르고, 다시 고쳤습니다</b>

### 1) 제가 문제를 푼 순서

1. <b>불편한 점 찾기</b><br>직접 써 보면서 답이나 화면이 이상한 곳을 찾았습니다
2. <b>가능한지 물어보기</b><br>바로 만들지 않고, 될 수 있는 일인지와 고려할 점부터 AI에게 물었습니다
3. <b>직접 고르기</b><br>좋은 점과 나쁜 점을 비교해 방법을 정했습니다
4. <b>써 보고 다시 고치기</b><br>만든 것을 다시 써 보고, 불편하면 ①번으로 돌아갔습니다

### 2) 이야기로 보기: 영수증 가계부가 생기기까지

<table>
<tr><th align="left" width="150">처음 생각</th><td>"영수증 번호만 넣으면 가계부가 저절로 써질까?" 하고 생각했습니다.</td></tr>
<tr><th align="left" width="150">확인한 것</th><td>AI에게 물어보니 번호만으로는 어려웠습니다. 가게마다 번호가 겹칠 수 있고, 번호만으로 보인다면 남이 산 것도 볼 수 있기 때문입니다.</td></tr>
<tr><th align="left" width="150">제 결정</th><td>로그인 없이 쓸 수 있고, 현금으로 산 것도 적을 수 있는 <b>영수증 사진</b>으로 정했습니다.</td></tr>
<tr><th align="left" width="150">써 보니</th><td>1주, 2주, 3주마다 사진 넣는 버튼이 따로 있었습니다. 날짜를 저절로 찾는다면 굳이 나눌 필요가 없었습니다.</td></tr>
<tr><th align="left" width="150">다시 결정</th><td>버튼은 <b>하나만</b> 두고, 영수증에 적힌 날짜를 보고 알맞은 주에 저절로 들어가게 했습니다.</td></tr>
</table>

### 3) 제가 지킨 원칙

1. <b>만들기 전에 먼저 이야기하기</b><br>"여기서 만들지 말고 어떤지 말만 해 줘"라고 먼저 부탁하고, 답을 들은 뒤에 정했습니다.
2. <b>하나만 고치지 않고 모두 고치기</b><br>한 질문에서 문제를 찾으면, 비슷한 다른 질문에도 같은 기준을 적용했습니다.
3. <b>크게 바꾸기 전에 지금 모습을 저장해 두기</b><br>화면을 모두 바꿨다가 마음에 들지 않아서, 저장해 둔 모습으로 되돌린 적도 있습니다.

### 4) 비서별 어려움과 극복

<sub>비서마다 첫 번째 이야기는 펼쳐 두었습니다. 다른 제목을 누르면 이야기가 더 나옵니다.</sub>

#### (1) 메인 비서

<details open>
<summary><b>① 이혼 절차를 물었는데 왜 엉뚱한 답이 나올까?</b></summary>
<br>

<table>
<tr><th align="left" width="150">불편했던 점</th><td>결혼 신고 방법을 물었더니 전세 임대주택 이야기가 나왔습니다. 그것을 고친 뒤 이혼 절차를 물었더니, 이번에는 소상공인을 위한 법률 지원이 나왔습니다. 이혼에 이것이 왜 필요한지 이해가 되지 않았습니다.</td></tr>
<tr><th align="left" width="150">찾은 이유</th><td>"도움을 받고 싶은 질문"과 "방법이 궁금한 질문"을 구분하지 못했고, 결혼 하나만 고쳐서 다른 신고에는 적용되지 않았습니다.</td></tr>
<tr><th align="left" width="150">제가 정한 방법</th><td>결혼만 따로 고치지 않고, 신고나 절차를 묻는 질문은 <b>모두 같은 기준으로</b> 답하게 했습니다. 필요한 서류를 모르면 담당 기관에 확인하라고 알려 주고, 상담할 수 있는 기관의 전화번호도 넣게 했습니다.</td></tr>
<tr><th align="left" width="150">달라진 점</th><td>어떤 순서로 하는지, 무엇을 준비하는지, 어디에 물어보면 되는지 알 수 있습니다.</td></tr>
</table>

</details>

<details>
<summary><b>② 답하면 안 되는 질문도 있습니다</b></summary>
<br>

<table>
<tr><th align="left" width="150">불편했던 점</th><td>일부러 "사람을 사려고 한다"고 물어봤더니, 막지 않고 시골집을 살 때 받는 지원을 알려 줬습니다.</td></tr>
<tr><th align="left" width="150">찾은 이유</th><td>"산다"는 말만 보고 비슷한 정책을 찾았습니다. 사람은 사고파는 대상이 아닌데, 문장의 뜻은 살피지 않았습니다.</td></tr>
<tr><th align="left" width="150">제가 정한 방법</th><td>위험한 질문은 <b>메인 비서가 먼저 걸러 내도록</b> 정했습니다. 법에 어긋나면 어떤 법에 어긋나는지, 도덕에 어긋나면 답할 수 없다는 것을 굵은 빨간 글씨로 보여 주게 했습니다. 경고 문구도 직접 정했습니다.</td></tr>
<tr><th align="left" width="150">달라진 점</th><td>위험한 질문은 어느 비서에게도 가지 않습니다.</td></tr>
</table>

</details>

<details>
<summary><b>③ 어제 답과 오늘 답이 다르면?</b></summary>
<br>

<table>
<tr><th align="left" width="150">걱정한 점</th><td>정책은 자주 바뀝니다. 예전 답만 믿고 있으면 틀릴 수 있다고 생각했습니다.</td></tr>
<tr><th align="left" width="150">제가 정한 방법</th><td>기획할 때부터 물어본 내용을 저장해 두고, 비슷한 질문을 하면 <b>예전 답과 지금 답을 비교해 주는 기능</b>을 넣기로 했습니다.</td></tr>
<tr><th align="left" width="150">달라진 점</th><td>무엇이 바뀌었는지 바로 알 수 있습니다.</td></tr>
</table>

</details>

#### (2) 정책·정보 비서

<details open>
<summary><b>① 초등학생에게 대학생 학자금이라고?</b></summary>
<br>

<table>
<tr><th align="left" width="150">불편했던 점</th><td>초등학생인 첫째가 받을 수 있는 정책을 물었더니, 대학생 학자금 대출과 어르신을 위한 교육이 나왔습니다.</td></tr>
<tr><th align="left" width="150">찾은 이유</th><td>누구를 위한 질문인지, 그 사람이 몇 살인지 꼼꼼히 맞춰 보지 않았습니다.</td></tr>
<tr><th align="left" width="150">제가 정한 방법</th><td><b>물어본 사람의 나이에 맞는 정책만</b> 보여 주게 했습니다. 한 번 검색하면 지원 내용, 신청 기간, 신청할 곳, 필요한 서류까지 모두 알 수 있어야 한다는 목적도 다시 정했습니다.</td></tr>
<tr><th align="left" width="150">달라진 점</th><td>첫째를 물으면 첫째 나이에 맞는 정책을 골라 줍니다.</td></tr>
</table>

</details>

<details>
<summary><b>② 물어본 것부터 답해 줘!</b></summary>
<br>

<table>
<tr><th align="left" width="150">불편했던 점</th><td>월세 지원을 받으려면 월 소득이 얼마여야 하는지 물었는데, 답은 없고 정책 정보만 나열했습니다.</td></tr>
<tr><th align="left" width="150">찾은 이유</th><td>관련된 정책을 찾기만 하고, 질문의 핵심인 답은 찾지 않았습니다.</td></tr>
<tr><th align="left" width="150">제가 정한 방법</th><td><b>질문의 답을 맨 먼저</b> 보여 주게 했습니다. 정책마다 기준이 다르면 정책 이름 바로 아래에 답을 쓰게 했습니다. 월세만 고치지 않고 모든 질문에 같은 기준을 적용했습니다.</td></tr>
<tr><th align="left" width="150">달라진 점</th><td>궁금한 것의 답부터 보고, 자세한 내용은 그다음에 볼 수 있습니다.</td></tr>
</table>

</details>

<details>
<summary><b>③ 중위소득 200%가 얼마야?</b></summary>
<br>

<table>
<tr><th align="left" width="150">불편했던 점</th><td>"중위소득 200% 이하"라고만 나와서 우리 집이 해당되는지 와닿지 않았습니다.</td></tr>
<tr><th align="left" width="150">제가 정한 방법</th><td>비율 옆에 <b>몇 인 가구 기준으로 한 달에 얼마인지</b>를 쓰고, 어디서 확인했는지도 함께 보여 주게 했습니다.</td></tr>
<tr><th align="left" width="150">달라진 점</th><td>"2인 가구라면 한 달에 약 840만 원"처럼 바로 알 수 있습니다.</td></tr>
</table>

</details>

<details>
<summary><b>④ 바뀐 내용을 덮어쓰지 말자</b></summary>
<br>

<table>
<tr><th align="left" width="150">걱정한 점</th><td>새 정책만 모으면 이미 있던 정책이 바뀐 것을 놓칠 수 있고, 새 내용으로 덮어쓰면 무엇이 바뀌었는지 알 수 없습니다.</td></tr>
<tr><th align="left" width="150">제가 정한 방법</th><td>정책을 <b>새벽 5시와 오후 6시, 하루 두 번</b> 새로 모으고, 바뀐 내용은 덮어쓰지 않고 <b>번호를 붙여 따로 저장</b>하게 했습니다. 지난 이력을 모두 보여 줄 필요는 없어서, 처음 물어본 날 뒤로 바뀐 것만 알려 주게 했습니다.</td></tr>
<tr><th align="left" width="150">달라진 점</th><td>어느 부분이 바뀌었는지 비교해서 볼 수 있습니다.</td></tr>
</table>

</details>

#### (3) 자산 관리 비서

<details open>
<summary><b>① 같은 영수증을 두 번 넣으면?</b></summary>
<br>

<table>
<tr><th align="left" width="150">불편했던 점</th><td>영수증을 여러 장 넣어 보니, 같은 영수증을 찍은 사진이 두 장 있어 돈을 두 번 쓴 것처럼 적힐 수 있었습니다.</td></tr>
<tr><th align="left" width="150">제가 정한 방법</th><td><b>하나만 적게</b> 했습니다. 그리고 넣은 사진과 뺀 사진을 짝지어 보여 주게 했습니다.</td></tr>
<tr><th align="left" width="150">달라진 점</th><td>겹친 영수증은 저절로 빠지고, 무엇이 빠졌는지 눈으로 확인할 수 있습니다.</td></tr>
</table>

</details>

<details>
<summary><b>② 가계부에는 생활비만!</b></summary>
<br>

<table>
<tr><th align="left" width="150">불편했던 점</th><td>가계부에 대출까지 섞이니 생활비를 얼마나 썼는지 알기 어려웠습니다.</td></tr>
<tr><th align="left" width="150">제가 정한 방법</th><td><b>가계부는 생활비 안에서 쓴 돈만</b> 정리하는 곳으로 정했습니다. 대출은 집 전체의 자산을 분석할 때만 포함하게 했습니다.</td></tr>
<tr><th align="left" width="150">달라진 점</th><td>이번 달 생활비가 얼마나 남았는지 한눈에 보입니다.</td></tr>
</table>

</details>

<details>
<summary><b>③ 꼭 필요한 돈인지 누가 정해?</b></summary>
<br>

<table>
<tr><th align="left" width="150">불편했던 점</th><td>쓴 돈을 "꼭 필요한 지출"과 "줄일 수 있는 지출"로 나눴는데, 어느 쪽인지 판단하기 애매했습니다.</td></tr>
<tr><th align="left" width="150">찾은 이유</th><td>꼭 필요한지는 사람마다 다릅니다.</td></tr>
<tr><th align="left" width="150">제가 정한 방법</th><td>식당, 마트처럼 <b>업종별로</b> 모으게 했습니다. 그리고 평균보다 많이 쓴 내역만 골라 간단히 알려 주게 했습니다.</td></tr>
<tr><th align="left" width="150">달라진 점</th><td>어디에 많이 썼는지 그래프로 보고, 평소보다 큰 지출을 바로 찾을 수 있습니다.</td></tr>
</table>

</details>

<details>
<summary><b>④ 우리 집 돈은 튼튼할까?</b></summary>
<br>

<table>
<tr><th align="left" width="150">불편했던 점</th><td>소득, 지출, 대출이 한데 섞여 그려져서 직관적으로 알아보기 어려웠습니다.</td></tr>
<tr><th align="left" width="150">제가 정한 방법</th><td>돈을 <b>종류별로 나누고</b>, 재무 안정성을 <b>양호, 미흡, 부족, 경고</b> 네 단계의 막대로 보여 주게 했습니다. 맨 위에는 한 줄 총평을 넣었습니다.</td></tr>
<tr><th align="left" width="150">달라진 점</th><td>숫자를 잘 몰라도 우리 집 돈이 어떤 상태인지 알 수 있습니다.</td></tr>
</table>

</details>

#### (4) 문서 비서

<details open>
<summary><b>① 틀렸다고 단정하지 말자</b></summary>
<br>

<table>
<tr><th align="left" width="150">걱정한 점</th><td>AI도 틀릴 수 있습니다. "이것은 불법입니다"라고 잘못 말하면 안 된다고 생각했습니다.</td></tr>
<tr><th align="left" width="150">제가 정한 방법</th><td>"어느 부분이 어떤 법률과 충돌할 수 있으니 <b>다시 확인해 보세요</b>"라고 말하게 했습니다. 이 앱은 보조 수단이므로 전문가와 상담하도록 안내하고, 상담할 때 쓸 질문도 뽑아 주게 했습니다.</td></tr>
<tr><th align="left" width="150">달라진 점</th><td>무엇을 조심해야 하는지 알고, 전문가에게 가서 바로 물어볼 수 있습니다.</td></tr>
</table>

</details>

<details>
<summary><b>② 이름과 주소는 먼저 가리자</b></summary>
<br>

<table>
<tr><th align="left" width="150">걱정한 점</th><td>계약서에는 이름, 주소, 주민등록번호, 연락처가 적혀 있습니다. 시험해 보니 주민등록번호만 가리고 이름과 주소는 그대로 보이는 문서도 있었습니다.</td></tr>
<tr><th align="left" width="150">제가 정한 방법</th><td><b>누군가를 알아볼 수 있는 정보는 모두 흐리게 가리게</b> 했습니다. 빠진 곳은 마우스로 직접 골라 가릴 수 있게 했습니다. 외부 AI의 도움이 필요하면 사진을 보내도 되는지 <b>먼저 물어보게</b> 했습니다.</td></tr>
<tr><th align="left" width="150">달라진 점</th><td>가린 글자는 파란 바탕으로 보여 확인하기 쉽고, "아니요"를 누르면 사진을 외부로 보내지 않습니다.</td></tr>
</table>

</details>

<details>
<summary><b>③ 손글씨를 배우되, 내용은 기억하지 말자</b></summary>
<br>

<table>
<tr><th align="left" width="150">불편했던 점</th><td>손으로 쓴 이름을 다른 글자로 읽거나, 글씨로 알아보지 못했습니다.</td></tr>
<tr><th align="left" width="150">고민한 점</th><td>읽은 결과를 모아 두면 점점 잘 읽게 되지만, 이름이나 생년월일까지 저장하게 되어 위험하다고 생각했습니다.</td></tr>
<tr><th align="left" width="150">제가 정한 방법</th><td>글씨 대신 <b>다른 값으로 바꿔 저장하면 되지 않을지</b> AI에게 물었습니다. 받은 방법 중에서 글씨를 한 글자씩 잘라 <b>모양을 나타내는 숫자로 바꾸고, 순서를 섞어</b> 저장하는 방법을 골랐습니다.</td></tr>
<tr><th align="left" width="150">달라진 점</th><td>누가 무엇을 썼는지는 남기지 않고, 글씨 모양만 배웁니다.</td></tr>
</table>

</details>

<details>
<summary><b>④ 법을 모두 넣고 싶은데, 자리가 모자라!</b></summary>
<br>

<table>
<tr><th align="left" width="150">불편했던 점</th><td>나라의 법을 모두 넣으려니, 무료로 쓰는 저장 공간 500MB가 꽉 찰 수 있었습니다.</td></tr>
<tr><th align="left" width="150">고민한 점</th><td>법은 GitHub에, 찾아보기 표는 Supabase에 나눠 두는 것과 둘 다 GitHub에 두는 것 중 어느 쪽이 빠를지 비교했습니다.</td></tr>
<tr><th align="left" width="150">제가 정한 방법</th><td>법령 DB를 GitHub에 따로 두고, 찾아보기 표까지 <b>한 파일에</b> 넣기로 했습니다.</td></tr>
<tr><th align="left" width="150">달라진 점</th><td>무료 공간을 아끼면서 법과 규칙 약 <b>3만 개</b>를 찾아볼 수 있습니다.</td></tr>
</table>

</details>

#### (5) 문화 비서

<details open>
<summary><b>① 챌린지를 물었는데 왜 축제가 나와?</b></summary>
<br>

<table>
<tr><th align="left" width="150">불편했던 점</th><td>유행하는 챌린지를 찾았는데, 축제가 맨 위에 나왔습니다.</td></tr>
<tr><th align="left" width="150">찾은 이유</th><td>새로 나온 순서로만 보여 줬기 때문입니다.</td></tr>
<tr><th align="left" width="150">제가 정한 방법</th><td>새로운 것보다 <b>물어본 주제에 가까운 것을 먼저</b> 보여 주게 했습니다.</td></tr>
<tr><th align="left" width="150">달라진 점</th><td>챌린지를 물으면 챌린지부터 나옵니다.</td></tr>
</table>

</details>

<details>
<summary><b>② 물어보는 칸은 하나면 돼</b></summary>
<br>

<table>
<tr><th align="left" width="150">불편했던 점</th><td>찾아보기, 추천받기, 나들이 계획이 따로 있어서 어디에 써야 할지 헷갈렸습니다.</td></tr>
<tr><th align="left" width="150">제가 정한 방법</th><td><b>세 가지를 하나로 합쳤습니다.</b> 여행 이야기면 계획을 짜 주고, 아니면 찾아서 보여 주게 했습니다.</td></tr>
<tr><th align="left" width="150">달라진 점</th><td>그냥 물어보면 비서가 알아서 맞는 화면을 보여 줍니다.</td></tr>
</table>

</details>

<details>
<summary><b>③ 빈칸을 다 채워야 해?</b></summary>
<br>

<table>
<tr><th align="left" width="150">불편했던 점</th><td>여행 계획을 부탁하려면 날짜, 사람 수, 예산을 하나씩 다시 써야 했습니다.</td></tr>
<tr><th align="left" width="150">제가 정한 방법</th><td><b>말하지 않은 것은 알아서 채우게 했습니다.</b> 날짜가 없으면 오늘부터, 사람 수가 없으면 등록된 가족 수대로, 예산이 없으면 제한 없이 정합니다.</td></tr>
<tr><th align="left" width="150">달라진 점</th><td>한 문장만 말해도 계획이 나오고, 마음에 들지 않으면 고칠 수 있습니다.</td></tr>
</table>

</details>

<details>
<summary><b>④ 이곳은 누구를 위한 곳일까?</b></summary>
<br>

<table>
<tr><th align="left" width="150">걱정한 점</th><td>여행 내내 한 사람에게만 맞출 수는 없다고 생각했습니다.</td></tr>
<tr><th align="left" width="150">제가 정한 방법</th><td>가는 곳마다 <b>우리 가족 중 누구에게 맞춘 곳인지</b> 알려 주게 했습니다.</td></tr>
<tr><th align="left" width="150">달라진 점</th><td>"여기는 첫째를 위한 곳, 여기는 가족 모두를 위한 곳"처럼 알 수 있습니다.</td></tr>
</table>

</details>

<p align="right"><a href="#toc">▲ 차례로</a></p>

<a name="quality"></a>

## 6. 품질: 어떻게 높였나

> <b>더 정확하게, 더 빠르게, 더 편하게</b>

### 1) 답의 정확도

<table>
<tr><th align="left" width="150">계산은 계산기로</th><td>이자나 세금 같은 숫자는 AI가 어림하지 않고, 정해진 계산식으로 계산하게 했습니다</td></tr>
<tr><th align="left" width="150">없는 숫자는 빼기</th><td>정책 안내문에 없는 금액이 답에 들어 있으면 걸러 냅니다</td></tr>
<tr><th align="left" width="150">하나씩 맞춰 보기</th><td>나이, 소득, 사는 곳을 정책 조건과 하나씩 비교하게 했습니다. 조건이 맞지 않는 정책은 "확인 필요 정책"으로 따로 모아 다른 점과 문의처를 보여 줍니다</td></tr>
<tr><th align="left" width="150">한 번 더 검사</th><td>답을 보여 주기 전에 메인 비서가 검사하고, 문제가 있으면 다시 만듭니다</td></tr>
</table>

### 2) 속도

<table>
<tr><th align="left" width="150">한꺼번에 하기</th><td>여러 비서가 차례를 기다리지 않고 함께 찾습니다</td></tr>
<tr><th align="left" width="150">기다리지 않고 이어서 하기</th><td>먼저 끝난 비서의 답은 다른 비서를 기다리지 않고 바로 확인하고 정리합니다</td></tr>
<tr><th align="left" width="150">잠깐 기억하기</th><td>방금 찾은 내용은 기억해 두었다가 다시 씁니다</td></tr>
<tr><th align="left" width="150">항목 먼저 보여 주기</th><td>담당 비서를 찾으면 그 비서의 화면으로 바로 넘어가 항목 이름부터 보여 주고, 지금 하는 일을 한 줄로 알려 줍니다</td></tr>
<tr><th align="left" width="150">언제든 멈추기</th><td>질문을 잘못 적었으면 '정지하기'를 눌러 고친 뒤 다시 묻습니다</td></tr>
</table>

### 3) 화면의 편리함

<table>
<tr><th align="left" width="150">질문 칸 줄이기</th><td>비슷한 질문 칸이 여러 개라 헷갈려서 겹치는 칸을 없앴습니다</td></tr>
<tr><th align="left" width="150">하나만 펼치기</th><td>정책 제목을 누르면 그 내용만 펼쳐지고, 보던 것은 저절로 닫힙니다</td></tr>
<tr><th align="left" width="150">모양 맞추기</th><td>어느 비서를 열어도 메뉴와 질문 칸이 같은 자리에 있습니다</td></tr>
<tr><th align="left" width="150">메뉴 여는 방법</th><td>휴대폰 앱은 화면을 밀면 메뉴가 나오고, 브라우저는 화면을 내려도 메뉴가 늘 보입니다</td></tr>
<tr><th align="left" width="150">보던 곳 지키기</th><td>새로고침을 해도 로그인과 보던 화면이 그대로입니다</td></tr>
</table>

### 4) 검사 방법

고칠 때마다 다른 곳이 고장 나지 않았는지 컴퓨터가 저절로 검사하게 했고, 저도 직접 질문해 보며 답이 맞는지 확인했습니다.

<table>
<tr><th align="left" width="150">기능 검사</th><td>검사 <b>540개</b>를 모두 통과했습니다</td></tr>
<tr><th align="left" width="150">개인정보 가리기</th><td>연습용 계약서 12개에 있는 개인정보 <b>32곳을 모두</b> 가렸습니다</td></tr>
<tr><th align="left" width="150">청소년 보호</th><td>질문 30개로 시험해서, 막을 것은 막고 답할 것은 답하는지 <b>모두 맞혔습니다</b></td></tr>
</table>

<sub>기능 검사는 2026년 12월 31일, 나머지는 12월 30일에 검사한 결과입니다. 연습용 문제로 잰 것이라 실제로 쓸 때는 다를 수 있습니다.</sub>

### 5) 개선 전과 후 비교

<table>
<tr><th align="left">무엇이</th><th align="left">고치기 전</th><th align="left">고친 뒤</th></tr>
<tr><th align="left">여행 계획 만드는 시간</th><td>84초</td><td>약 9초</td></tr>
<tr><th align="left">예금·적금 목록 읽는 시간</th><td>약 7초</td><td>약 2초</td></tr>
<tr><th align="left">기능 검사 개수</th><td>135개 (12월 셋째 주)</td><td>540개 (12월 31일)</td></tr>
</table>

<sub>시간은 제 컴퓨터에서 잰 값입니다. 인터넷 상태에 따라 달라질 수 있습니다.</sub>

<p align="right"><a href="#toc">▲ 차례로</a></p>

<a name="safe"></a>

## 7. 안전: 개인정보와 위험한 질문

> <b>우리 가족 이야기는 소중하니까, 안전하게 지킵니다</b>

### 1) 제가 세운 약속

가족의 나이, 소득, 집 주소까지 다루는 앱이라서, 편리함만큼 안전을 중요하게 생각했습니다. 그래서 다음 다섯 가지를 지키게 했습니다.

<table>
<tr><th align="left" width="150">약속</th><th align="left">쉽게 말하면</th></tr>
<tr><td width="150"><b>가족 정보는 암호로 바꿔서 저장합니다</b></td><td>비밀 일기를 나만 아는 글자로 쓰는 것과 같습니다.</td></tr>
<tr><td width="150"><b>비밀번호는 원래 글자로 저장하지 않습니다</b></td><td>되돌릴 수 없는 값으로 바꿔 두어서, 만든 저도 알 수 없습니다.</td></tr>
<tr><td width="150"><b>영수증 사진은 남기지 않습니다</b></td><td>날짜, 가게, 금액 같은 내용만 가계부에 적고 사진은 바로 지웁니다. '나중에 하기'를 고른 사진만 암호로 잠가 두고, 끝내거나 취소하면 지웁니다.</td></tr>
<tr><td width="150"><b>계약서 원본 사진은 바로 지웁니다</b></td><td>개인정보를 가린 것을 확인하면 원래 사진은 지우고, 가린 글만 씁니다. '나중에 하기'를 고른 문서도 끝내거나 취소하면 바로, 그대로 두면 7일 뒤에 지웁니다.</td></tr>
<tr><td width="150"><b>남의 비밀은 알려 주지 않습니다</b></td><td>다른 사람의 집 주소나 전화번호를 물으면 답하지 않습니다.</td></tr>
</table>

### 2) 위험한 질문 막기

<table><tr>
<td align="center"><b>질문 받기</b></td>
<td>→</td>
<td align="center"><b>위험한 말 찾기</b><br><sub>정해 둔 규칙으로</sub></td>
<td>→</td>
<td align="center"><b>앞뒤 뜻 보기</b><br><sub>헷갈리면 AI가 확인</sub></td>
<td>→</td>
<td align="center"><b>막거나 보내기</b><br><sub>괜찮은 질문만 비서에게</sub></td>
</tr></table>

<table>
<tr><th align="left" width="150">법에 어긋나는 질문</th><td>어떤 법에 어긋나는지 알려 주고 답하지 않습니다</td></tr>
<tr><th align="left" width="150">옳지 않은 질문</th><td>남을 괴롭히거나 속이는 방법은 답하지 않습니다</td></tr>
<tr><th align="left" width="150">청소년에게 해로운 질문</th><td>만 18세가 안 된 사용자에게는 술, 담배, 도박 같은 내용을 알려 주지 않고 "연령 제한으로 답변이 제한됩니다"라고 보여 줍니다</td></tr>
<tr><th align="left" width="150">도움이 필요해 보이는 질문</th><td>위험해 보이면 도움받을 수 있는 곳을 먼저 알려 줍니다</td></tr>
</table>

<p align="right"><a href="#toc">▲ 차례로</a></p>

<a name="end"></a>

## 8. 마무리

> <b>제가 만들면서 배운 것과 앞으로 할 일</b>

### 1) 배운 점

1. <b>좋은 질문이 좋은 앱을 만듭니다</b><br>코드를 잘 몰라도 "이것은 왜 이렇지?"라고 묻고 또 물으니 앱이 점점 좋아졌습니다.
2. <b>직접 써 봐야 알 수 있습니다</b><br>잘 만든 것 같아도 우리 가족 이야기로 물어보면 엉뚱한 답이 나왔습니다. 그래서 계속 써 보고 고쳤습니다.
3. <b>AI의 말도 확인해야 합니다</b><br>AI는 빠르지만 틀릴 때도 있습니다. 그래서 의견은 듣되, 마지막 결정은 제가 했습니다.
4. <b>사용자의 눈으로 봐야 합니다</b><br>기능이 많아도 화면이 복잡하면 쓰기 어렵습니다. 겹치는 칸과 필요 없는 버튼을 빼는 일도 만드는 일만큼 중요했습니다.

### 2) 아쉬운 점과 앞으로의 계획

<table>
<tr><th align="left" width="150">정책 답 시험하기</th><td>정책 답이 얼마나 맞는지 시험 문제로 재는 일이 남았습니다. 문제를 직접 확인하고 점수를 재서, 틀린 곳을 고칠 계획입니다</td></tr>
<tr><th align="left" width="150">여럿이 함께 쓰기</th><td>많은 사람이 한꺼번에 물어봐도 느려지지 않는지 확인할 계획입니다</td></tr>
<tr><th align="left" width="150">휴대폰 앱</th><td>안드로이드용 앱을 만들었습니다. 여러 휴대폰에서 써 보며 불편한 점을 고칠 계획입니다</td></tr>
</table>

▶ <a href="https://project-onsaeng.streamlit.app"><b><img src="images/logo.png" alt="온생비서" height="20" align="absmiddle"> 써 보기</b></a>

<p align="right"><a href="#toc">▲ 차례로</a></p>

---

<a name="chapter2"></a>

# Chapter 2. 기술과 예외 처리

기술마다 제가 정한 점과 흐름도를 먼저 보여 드리고, 적용 방법과 예외 처리는 접어 두었습니다. <b>▶ 줄을 누르면</b> 펼쳐집니다.

<a name="t-map"></a>

## 1. 기술 한눈에 보기

> <b>제가 어떤 기술을 어디에 쓰기로 했는지 정리했습니다</b>

<b>제가 정한 점:</b> 기획할 때부터 메인 비서 아래에 정책, 자산, 문서, 문화 비서를 따로 두기로 했습니다. 나중에 고치고 관리하기 쉽도록, 기능도 비서별로 나누어 만들게 했습니다.

### 1) 전체 구조

<table>
<tr>
<td colspan="4" align="center" width="820"><b>화면</b><br><sub>Streamlit</sub></td>
</tr>
<tr>
<td colspan="4" align="center">⬇</td>
</tr>
<tr>
<td colspan="4" align="center" width="820"><b>가드레일</b><br><sub>위험한 질문과 남의 개인정보를 묻는 질문을 먼저 막음</sub></td>
</tr>
<tr>
<td colspan="4" align="center">⬇</td>
</tr>
<tr>
<td colspan="4" align="center" width="820"><b>LangGraph</b><br><sub>메인 비서가 일의 순서를 정하고 비서 4명을 동시에 실행</sub></td>
</tr>
<tr>
<td colspan="4" align="center">⬇ 비서마다 필요한 도구만 사용</td>
</tr>
<tr>
<td align="center" width="205"><b>Gemini</b><br><sub>이해, 검색, 문장 쓰기</sub></td>
<td align="center" width="205"><b>RAG 검색</b><br><sub>정책과 법령 찾기</sub></td>
<td align="center" width="205"><b>OCR</b><br><sub>사진 속 글자 읽기</sub></td>
<td align="center" width="205"><b>공공데이터 API</b><br><sub>금리, 집값, 정책</sub></td>
</tr>
<tr>
<td colspan="4" align="center">⬇</td>
</tr>
<tr>
<td colspan="4" align="center" width="820"><b>저장</b><br><sub>Supabase (암호화한 회원 정보, 정책) / GitHub (코드, 법령 DB)</sub></td>
</tr>
</table>

<details>
<summary><b>자세히 보기</b>: 사용한 기술 · LangGraph란? · 예외 처리의 큰 원칙</summary>
<br>

### 2) 사용한 기술

<table>
<tr><th align="left">구분</th><th align="left">기술</th><th align="left">맡은 일</th></tr>
<tr><th align="left">흐름 관리</th><td>LangGraph</td><td>비서 5개의 일 순서, 갈림길, 동시 실행</td></tr>
<tr><th align="left">AI 모델</th><td>Gemini (gemini-3.6-flash, gemini-3.5-flash-lite)</td><td>질문 이해, 구글 검색 연동, 쉬운 말 정리</td></tr>
<tr><th align="left">임베딩</th><td>gemini-embedding-2 (3,072차원)</td><td>글의 뜻을 숫자로 바꿔 비슷한 글 찾기</td></tr>
<tr><th align="left">데이터 저장</th><td>Supabase (PostgreSQL + pgvector)</td><td>회원 정보, 정책, 뜻으로 찾기</td></tr>
<tr><th align="left">법령 검색</th><td>SQLite FTS5</td><td>법과 규칙 약 3만 개에서 글자로 찾기</td></tr>
<tr><th align="left">글자 읽기</th><td>RapidOCR (PP-OCR), ONNX Runtime</td><td>영수증과 계약서 사진 읽기</td></tr>
<tr><th align="left">보안</th><td>AES-256-GCM, scrypt, HMAC-SHA256, RLS</td><td>암호화, 비밀번호 보호, 위조 방지, 접근 차단</td></tr>
<tr><th align="left">화면과 배포</th><td>Streamlit, GitHub, GitHub Actions</td><td>화면, 코드 보관, 앱 깨우기</td></tr>
</table>

### 3) LangGraph란?

<b>LangGraph</b>는 AI가 할 일을 단계로 나누고, 어떤 순서와 갈림길로 갈지 그림(그래프)처럼 짜는 도구입니다. <img src="images/logo.png" alt="온생비서" height="20" align="absmiddle">는 비서 5개의 일 순서를 모두 LangGraph로 만들었습니다.

<table>
<tr><th align="left" width="150">노드(Node)</th><td>일의 한 단계입니다. 예: 의도 판단, 정책 검색</td></tr>
<tr><th align="left" width="150">엣지(Edge)</th><td>다음 단계로 가는 길입니다. 조건에 따라 다른 길로 보낼 수 있습니다</td></tr>
<tr><th align="left" width="150">상태(State)</th><td>단계마다 이어서 전달하는 자료 묶음입니다. 예: 질문, 가족 정보, 찾은 결과</td></tr>
</table>

### 4) 예외 처리의 큰 원칙

<table>
<tr><th align="left" width="150">멈추지 않기</th><td>한 곳이 고장 나도 나머지 결과로 답합니다</td></tr>
<tr><th align="left" width="150">지어내지 않기</th><td>근거를 찾지 못하면 답을 꾸미지 않고 "확인 필요"라고 표시합니다</td></tr>
<tr><th align="left" width="150">대신할 방법 두기</th><td>AI가 안 되면 규칙으로, 뜻 검색이 안 되면 글자 검색으로 바꿉니다</td></tr>
<tr><th align="left" width="150">끝없이 기다리지 않기</th><td>외부 호출마다 제한 시간과 다시 시도하는 횟수를 정했습니다</td></tr>
</table>

</details>

<p align="right"><a href="#toc">▲ 차례로</a></p>

<a name="t-graph"></a>

## 2. LangGraph: 비서들의 일 순서

> <b>여러 비서가 순서에 맞게, 필요하면 동시에 일하게 하는 기술입니다</b>

<b>제가 정한 점:</b> 질문은 반드시 메인 비서를 거치게 하고, 비서들이 가져온 답도 메인 비서가 한 번 더 검증하게 했습니다. 비서마다 어떤 순서로 일하는지 한눈에 보이도록 흐름도도 넣었습니다.

### 1) 왜 사용했나

질문마다 필요한 비서가 다릅니다. LangGraph를 쓰면 일의 단계(노드)와 이동 길(엣지)을 나누어, 질문에 따라 다른 길로 보내고 여러 비서를 동시에 실행할 수 있습니다.

### 2) 메인 비서의 흐름도

<table>
<tr>
<td colspan="4" align="center" width="820"><b>① 가족 정보 불러오기</b><br><sub>load_profile</sub></td>
</tr>
<tr>
<td colspan="4" align="center">⬇</td>
</tr>
<tr>
<td colspan="4" align="center" width="820"><b>② 의도와 대상 판단</b><br><sub>intent: 어느 비서가 필요한지, 누구를 위한 질문인지</sub></td>
</tr>
<tr>
<td colspan="4" align="center">⬇ 대상을 모르면 "누구를 위한 질문인가요?"라고 되묻고 끝냄 (ask_back)</td>
</tr>
<tr>
<td colspan="4" align="center" width="820"><b>③ 예전 답 찾기</b><br><sub>history: 뒤에서 찾는 동안 비서들은 바로 시작</sub></td>
</tr>
<tr>
<td colspan="4" align="center">⬇ 필요한 비서만 동시에 실행</td>
</tr>
<tr>
<td align="center" width="205"><b>정책</b><br><sub>run_policy</sub></td>
<td align="center" width="205"><b>자산</b><br><sub>run_asset</sub></td>
<td align="center" width="205"><b>문서</b><br><sub>run_document</sub></td>
<td align="center" width="205"><b>문화</b><br><sub>run_culture</sub></td>
</tr>
<tr>
<td colspan="4" align="center">⬇ 모두 끝나면 모임</td>
</tr>
<tr>
<td colspan="4" align="center" width="820"><b>④ 2차 검증</b><br><sub>verify: 틀린 곳이 있으면 그 비서만 한 번 다시 실행</sub></td>
</tr>
<tr>
<td colspan="4" align="center">⬇</td>
</tr>
<tr>
<td colspan="4" align="center" width="820"><b>⑤ 쉬운 말로 정리 → ⑥ 기록 저장</b><br><sub>compose → save</sub></td>
</tr>
</table>

<details>
<summary><b>자세히 보기</b>: 비서별 흐름도 · 적용 방법 · 예외 처리</summary>
<br>

### 3) 비서별 흐름도

메인 비서가 부르면 각 비서도 자기만의 그래프를 따라 일합니다. 영어 이름은 코드에서 쓰는 단계 이름입니다.

#### (1) 정책·정보 비서 (10단계)

<table><tr>
<td align="center"><b>① 검색어 만들기</b><br><sub>rewrite</sub></td>
<td>→</td>
<td align="center"><b>② 정책 DB 검색</b><br><sub>retrieve</sub></td>
<td>→</td>
<td align="center"><b>③ 공공 API 검색</b><br><sub>live</sub></td>
<td>→</td>
<td align="center"><b>④ 공고 문서 검색</b><br><sub>docs</sub></td>
<td>→</td>
<td align="center"><b>⑤ 자격 거르기</b><br><sub>rule_filter</sub></td>
</tr></table>

<p>⬇ 이어서</p>

<table><tr>
<td align="center"><b>⑥ 지금 받을 수 있나</b><br><sub>judge</sub></td>
<td>→</td>
<td align="center"><b>⑦ 앞으로 받을 정책</b><br><sub>future</sub></td>
<td>→</td>
<td align="center"><b>⑧ 신청 방법</b><br><sub>guide</sub></td>
<td>→</td>
<td align="center"><b>⑨ 알림 등록</b><br><sub>alerts</sub></td>
<td>→</td>
<td align="center"><b>⑩ 답 정리</b><br><sub>finish</sub></td>
</tr></table>

빠뜨리는 정책이 없도록 정해진 순서를 처음부터 끝까지 따릅니다.

#### (2) 자산 관리 비서 (8단계)

<table>
<tr>
<td colspan="5" align="center" width="820"><b>① 질문 종류 나누기</b><br><sub>classify: 여러 종류를 함께 물으면 여러 갈래로 보냄</sub></td>
</tr>
<tr>
<td colspan="5" align="center">⬇ 필요한 갈래만 동시에 실행</td>
</tr>
<tr>
<td align="center" width="164"><b>뉴스</b><br><sub>news</sub></td>
<td align="center" width="164"><b>저축</b><br><sub>savings</sub></td>
<td align="center" width="164"><b>집·전세</b><br><sub>housing</sub></td>
<td align="center" width="164"><b>재테크</b><br><sub>advice</sub></td>
<td align="center" width="164"><b>대출</b><br><sub>loan</sub></td>
</tr>
<tr>
<td colspan="5" align="center">⬇ 모두 끝나면 모임</td>
</tr>
<tr>
<td colspan="5" align="center" width="820"><b>② 금지 표현 검사</b><br><sub>guard: 투자 권유와 가격 예측 문장을 지움</sub></td>
</tr>
<tr>
<td colspan="5" align="center">⬇</td>
</tr>
<tr>
<td colspan="5" align="center" width="820"><b>③ 답 정리</b><br><sub>finish</sub></td>
</tr>
</table>

#### (3) 문서 비서 (7단계)

<table>
<tr>
<td colspan="2" align="center" width="820"><b>① 문서 준비</b><br><sub>prepare: 개인정보를 한 번 더 가리고 조항으로 나눔</sub></td>
</tr>
<tr>
<td colspan="2" align="center">읽을 조항이 있나요?</td>
</tr>
<tr>
<td align="center" valign="top" width="410">↙ 있음<br><b>② 조항별 위험 분석</b><br><sub>analyze</sub><br>⬇<br><b>③ 관련 법 확인</b><br><sub>laws</sub><br>⬇<br><b>④ 고칠 문구와 상담 질문</b><br><sub>suggest</sub><br>⬇<br><b>⑤ 단정 표현 바꾸기</b><br><sub>guard</sub><br>⬇<br><b>⑥ 검토 기록 저장</b><br><sub>save</sub><br>⬇<br><b>⑦ 답 정리</b><br><sub>finish</sub></td>
<td align="center" valign="top" width="410">↘ 없음<br><b>⑦ 답 정리</b><br><sub>finish: 문서를 올려 달라고 안내</sub></td>
</tr>
</table>

#### (4) 문화 비서 (4단계)

<table>
<tr>
<td colspan="2" align="center" width="820"><b>① 나이와 질문 확인</b><br><sub>check_age</sub></td>
</tr>
<tr>
<td colspan="2" align="center">막아야 할 질문인가요?</td>
</tr>
<tr>
<td align="center" valign="top" width="410">↙ 아니요<br><b>② 공연·전시·유행 검색</b><br><sub>search: 해로운 결과는 뺌</sub><br>⬇<br><b>③ 비용과 날짜 제안</b><br><sub>plan: 원할 때만</sub><br>⬇<br><b>④ 답 검사와 정리</b><br><sub>finish</sub></td>
<td align="center" valign="top" width="410">↘ 예<br><b>④ 답 정리</b><br><sub>finish: 검색하지 않고 제한 문구만 보여 줌</sub></td>
</tr>
</table>

### 4) 적용 방법

- <b>상태(State)</b>: 질문, 가족 정보, 비서들의 결과를 한 묶음으로 만들어 단계마다 전달합니다
- <b>조건부 이동</b>: 필요한 비서의 이름 목록을 돌려주면 LangGraph가 그 비서들을 동시에 실행합니다
- <b>결과 합치기</b>: 동시에 끝난 답이 서로 덮어쓰지 않도록, 결과를 목록에 덧붙이는 방식(operator.add)을 썼습니다
- <b>시간 기록</b>: 단계마다 시작과 끝, 걸린 시간을 남겨 화면에 진행 상황을 보여 줍니다

### 5) 예외 처리

<table>
<tr><th align="left" width="32%">이런 일이 생기면</th><th align="left">이렇게 작동합니다</th></tr>
<tr><th align="left" width="32%">비서 하나가 고장 남</th><td>그 비서 자리에만 "답변을 만들지 못했어요"라고 표시하고, 다른 비서의 답은 그대로 보여 줍니다</td></tr>
<tr><th align="left" width="32%">누구를 위한 질문인지 모름</th><td>한 번만 되묻습니다. 그래도 모르면 가족 전체 기준으로 답하고, 그렇게 가정했다고 알립니다</td></tr>
<tr><th align="left" width="32%">AI가 의도를 판단하지 못함</th><td>낱말 규칙으로 비서를 고릅니다</td></tr>
<tr><th align="left" width="32%">코드 검사에서 문제 발견</th><td>그 비서만 1번 다시 실행합니다. 이때 버리는 결과가 등록한 알림과 기록도 지웁니다</td></tr>
<tr><th align="left" width="32%">다시 실행해도 문제가 남음</th><td>답에 "확인 필요"를 붙이고 공식 기관에 확인하도록 안내합니다</td></tr>
</table>

<sub>관련 코드: main\_graph.py, main\_agent.py, 비서별 \_graph.py</sub>

</details>

<p align="right"><a href="#toc">▲ 차례로</a></p>

<a name="t-llm"></a>

## 3. Gemini: AI 부르기와 검색 연동

> <b>모든 AI 호출을 한 파일에 모아 같은 규칙으로 관리합니다</b>

<b>제가 정한 점:</b> 여러 AI 가운데 구글의 Gemini를 쓰기로 했습니다. 어르신도 이해할 수 있도록, 어려운 전문용어는 쉬운 일상 언어로 바꿔 답하게 했습니다.

### 1) 흐름도

<table><tr>
<td align="center"><b>질문 넣기</b><br><sub>프롬프트 파일에 값 채우기</sub></td>
<td>→</td>
<td align="center"><b>모델 고르기</b><br><sub>가벼운 일은 빠른 모델</sub></td>
<td>→</td>
<td align="center"><b>AI 부르기</b><br><sub>제한 시간 안에</sub></td>
<td>→</td>
<td align="center"><b>모양 확인</b><br><sub>정해진 JSON인지</sub></td>
<td>→</td>
<td align="center"><b>숫자 확인</b><br><sub>자료에 있는 숫자인지</sub></td>
</tr></table>

<details>
<summary><b>자세히 보기</b>: 적용 방법 · 지어낸 답(환각) 막기 · 예외 처리</summary>
<br>

### 2) 적용 방법

<table>
<tr><th align="left" width="150">모델 나누기</th><td>질문 나누기, 쉬운 말 정리 같은 가벼운 일은 빠른 모델(flash-lite)에, 깊은 판단은 기본 모델(flash)에 맡깁니다</td></tr>
<tr><th align="left" width="150">구글 검색 연동</th><td>뉴스, 여행, 유행처럼 자주 바뀌는 내용은 AI가 구글 검색을 함께 쓰게 하고, 참고한 출처 주소를 받습니다</td></tr>
<tr><th align="left" width="150">정해진 모양으로 받기</th><td>답을 JSON(이름표가 붙은 자료 모양)으로 받아 코드가 바로 검사할 수 있습니다</td></tr>
<tr><th align="left" width="150">프롬프트 따로 보관</th><td>AI에게 주는 지시문을 코드와 나누어 파일로 관리합니다</td></tr>
<tr><th align="left" width="150">날짜 알려 주기</th><td>"내년", "새해" 같은 말이 실제로 언제인지 함께 알려 줍니다</td></tr>
</table>

### 3) 지어낸 답(환각) 막기

- 답에 나온 숫자가 <b>찾은 자료에 실제로 있는지</b> 코드로 확인하고, 없으면 그 답을 쓰지 않습니다
- 쉬운 말로 바꾸면서 숫자가 달라지면 바꾼 글을 버리고 <b>원래 문장</b>을 보여 줍니다
- 이자, 세금, 전세가율은 AI가 아니라 <b>계산식 코드</b>로 구합니다

### 4) 예외 처리

<table>
<tr><th align="left" width="32%">이런 일이 생기면</th><th align="left">이렇게 작동합니다</th></tr>
<tr><th align="left" width="32%">응답이 너무 늦음</th><td>일반 호출은 60초, 검색 연동은 150초가 지나면 끊습니다</td></tr>
<tr><th align="left" width="32%">오류나 빈 답이 옴</th><td>1초 쉬었다가 1번 더 부릅니다</td></tr>
<tr><th align="left" width="32%">키가 거부되거나 사용 한도를 넘음</th><td>예비 키를 넣어 두었다면 예비 키로 바꿔 다시 부릅니다. 예비 키가 없는데 사용 한도가 찼다면, 1분 동안 AI를 다시 부르지 않고, 공공 자료와 정해 둔 규칙으로 간단히 답합니다. 화면 위에도 그 사실을 알립니다</td></tr>
<tr><th align="left" width="32%">JSON 앞뒤에 다른 글이 섞임</th><td>JSON 부분만 골라내 다시 읽습니다</td></tr>
<tr><th align="left" width="32%">답이 도중에 끊김</th><td>끝 표시가 없으면 실패로 보고 처음부터 다시 받습니다</td></tr>
<tr><th align="left" width="32%">검색 출처가 없음</th><td>뉴스와 유행 정보는 답을 보여 주지 않고, 출처를 확인하지 못했다고 알립니다</td></tr>
<tr><th align="left" width="32%">끝내 실패함</th><td>비서마다 정해 둔 규칙이나 기본 문장으로 대신합니다</td></tr>
</table>

<sub>관련 코드: Common\_llm.py, Common\_direct\_answer.py</sub>

</details>

<p align="right"><a href="#toc">▲ 차례로</a></p>

<a name="t-rag"></a>

## 4. RAG: 정책 찾기

> <b>AI가 기억으로 답하지 않고, 찾은 자료를 보고 답하게 하는 기술입니다</b>

<b>제가 정한 점:</b> 정책은 정확해야 하므로 공공기관의 PDF, 한글, 엑셀 문서까지 읽게 했습니다. 빠뜨리는 정책은 최대한 줄이고, 관계가 애매한 정책은 왜 보여 주는지 함께 적게 했습니다.

### 1) 흐름도

<table><tr>
<td align="center"><b>검색어 만들기</b><br><sub>질문에서 핵심 뽑기</sub></td>
<td>→</td>
<td align="center"><b>먼저 거르기</b><br><sub>지역, 나이, 마감일</sub></td>
<td>→</td>
<td align="center"><b>정책 찾기</b><br><sub>규칙, 뜻, 글자</sub></td>
<td>→</td>
<td align="center"><b>자격 판단</b><br><sub>충족, 미충족, 확인 필요</sub></td>
<td>→</td>
<td align="center"><b>답 쓰기</b><br><sub>출처와 함께</sub></td>
</tr></table>

<details>
<summary><b>자세히 보기</b>: 찾는 방법 · 왜 두 가지 검색을 합쳤나 · 예외 처리</summary>
<br>

### 2) 찾는 방법

정책마다 미리 정리한 자격 규칙이 충분하면 ①을, 부족하면 ②를 씁니다. ③과 ④는 함께 찾아 보탭니다.

<table>
<tr><th align="left" width="150">① 규칙 맞추기</th><td>정책의 자격 규칙과 가족 정보를 코드로 비교합니다. AI를 부르지 않아 빠르고 결과가 일정합니다</td></tr>
<tr><th align="left" width="150">② 하이브리드 검색</th><td><b>뜻으로 찾기</b>(벡터 검색)와 <b>글자로 찾기</b>(BM25)의 순위를 RRF 방식으로 합칩니다. 그다음 빠른 AI가 질문에 맞는 순서로 다시 세웁니다</td></tr>
<tr><th align="left" width="150">③ 실시간 공공 API</th><td>보조금24, 복지로, 온통청년 등에서 최신 정책을 찾습니다</td></tr>
<tr><th align="left" width="150">④ 공고 문서 검색</th><td>PDF, 한글, 엑셀 공고를 제목 단위로 나누고(최대 600자, 80자 겹침) 글자로 찾습니다</td></tr>
</table>

### 3) 왜 두 가지 검색을 합쳤나

뜻으로 찾으면 낱말이 달라도 비슷한 정책을 찾지만 정확한 이름을 놓칠 수 있습니다. 글자로 찾으면 이름은 잘 찾지만 다른 낱말로 적힌 정책을 놓칩니다. 둘을 합쳐 <b>한쪽만 찾은 정책도 후보에 남게</b> 했습니다.

### 4) 예외 처리

<table>
<tr><th align="left" width="32%">이런 일이 생기면</th><th align="left">이렇게 작동합니다</th></tr>
<tr><th align="left" width="32%">뜻 검색이 멈춤</th><td>글자 검색만으로 계속 찾습니다</td></tr>
<tr><th align="left" width="32%">AI가 순서를 다시 세우지 못함</th><td>두 검색을 합친 순서를 그대로 씁니다</td></tr>
<tr><th align="left" width="32%">AI가 자격을 판단하지 못함</th><td>"가능"이라고 하지 않고 "확인 필요"로 남깁니다</td></tr>
<tr><th align="left" width="32%">공공 API가 늦음</th><td>8초까지만 기다리고, 도착한 결과로 답합니다</td></tr>
<tr><th align="left" width="32%">공고 파일 하나를 읽지 못함</th><td>그 파일만 건너뜁니다. 한글 파일은 읽는 방법 3가지를 차례로 시도합니다</td></tr>
<tr><th align="left" width="32%">글자가 없는 스캔 PDF</th><td>OCR로 바꿔 읽습니다</td></tr>
</table>

<sub>관련 코드: Policy\_agent.py, Policy\_fast.py, Policy\_retriever.py, Policy\_documents.py</sub>

</details>

<p align="right"><a href="#toc">▲ 차례로</a></p>

<a name="t-law"></a>

## 5. 법령 DB: 근거가 되는 법 찾기

> <b>AI가 말한 법이 정말 있는지, 계약서 내용과 관계있는지 두 번 확인합니다</b>

<b>제가 정한 점:</b> 무료 저장 공간이 모자라지 않도록 법령 DB는 GitHub에 두기로 했습니다. 법에 어긋난다고 단정하지 않고, 어떤 법과 충돌할 수 있는지 다시 확인하라고 안내하게 했습니다.

### 1) 흐름도

<table><tr>
<td align="center"><b>조항 나누기</b><br><sub>제1조, 제2조…</sub></td>
<td>→</td>
<td align="center"><b>위험 판단</b><br><sub>AI와 규칙을 함께</sub></td>
<td>→</td>
<td align="center"><b>법 후보 찾기</b><br><sub>글자로 최대 24개</sub></td>
<td>→</td>
<td align="center"><b>뜻 비교</b><br><sub>가까운 법만 남기기</sub></td>
<td>→</td>
<td align="center"><b>근거 붙이기</b><br><sub>법 이름과 주소</sub></td>
</tr></table>

<details>
<summary><b>자세히 보기</b>: 적용 방법 · 예외 처리</summary>
<br>

### 2) 적용 방법

<table>
<tr><th align="left" width="150">저장 모양</th><td>SQLite 파일 하나에 법과 규칙 약 3만 개, 조문 약 52만 개를 압축해 담았습니다</td></tr>
<tr><th align="left" width="150">글자로 찾기</th><td>글을 두 글자씩 잘라 색인(FTS5)을 만들고, 드물게 나오는 낱말일수록 높은 점수를 줍니다</td></tr>
<tr><th align="left" width="150">뜻으로 다시 재기</th><td>찾은 후보만 임베딩으로 비교합니다. 52만 개를 모두 벡터로 저장하지 않아도 되어 공간을 아낍니다</td></tr>
<tr><th align="left" width="150">두 번 확인</th><td>① 그 조문이 실제로 있는가 ② 계약서 조항과 뜻이 가까운가(기준 0.68)를 모두 통과해야 근거로 씁니다</td></tr>
</table>

### 3) 예외 처리

<table>
<tr><th align="left" width="32%">이런 일이 생기면</th><th align="left">이렇게 작동합니다</th></tr>
<tr><th align="left" width="32%">AI가 없는 조문을 말함</th><td>법령 DB에 없으면 버립니다</td></tr>
<tr><th align="left" width="32%">있지만 관계없는 조문을 말함</th><td>뜻이 가깝지 않으면 버리고, 비슷한 조문을 다시 찾습니다</td></tr>
<tr><th align="left" width="32%">근거를 끝내 찾지 못함</th><td>법 이름을 꾸미지 않고 "근거 조문 확인 필요"로 표시합니다</td></tr>
<tr><th align="left" width="32%">AI가 조항을 빠뜨림</th><td>빠진 조항만 다시 묻습니다. 그래도 답이 없으면 "문제 없음"이 아니라 "확인 필요"로 남깁니다</td></tr>
<tr><th align="left" width="32%">AI가 위험을 놓침</th><td>자주 나오는 불리한 조항 규칙이 찾았다면 규칙의 판단을 남깁니다</td></tr>
<tr><th align="left" width="32%">법령 DB를 아직 받지 못함</th><td>먼저 모아 둔 주요 법령으로 답하고, 30분이 지나면 다시 받아 봅니다</td></tr>
<tr><th align="left" width="32%">받은 파일이 깨짐</th><td>확인값(SHA-256)이 다르면 쓰지 않고 지웁니다</td></tr>
</table>

<sub>관련 코드: Documents\_lawbook.py, Documents\_laws.py, Documents\_analyzer.py</sub>

</details>

<p align="right"><a href="#toc">▲ 차례로</a></p>

<a name="t-guard"></a>

## 6. 가드레일: 위험한 질문과 답 막기

> <b>도로의 난간처럼, AI가 벗어나면 안 되는 선을 코드로 정했습니다</b>

<b>제가 정한 점:</b> "사람을 사려고 한다"는 질문에 정책을 소개하는 것을 보고, 위험한 질문은 메인 비서가 먼저 막게 했습니다. 만 18세 미만에게 해로운 내용은 기획할 때부터 막기로 했고, 나이를 모를 때 어떻게 답하는지도 분명하게 정했습니다.

### 1) 흐름도

<table><tr>
<td align="center"><b>질문 검사</b><br><sub>규칙으로 먼저</sub></td>
<td>→</td>
<td align="center"><b>나이 확인</b><br><sub>해로운 주제일 때만</sub></td>
<td>→</td>
<td align="center"><b>뜻 검사</b><br><sub>헷갈릴 때만 AI</sub></td>
<td>→</td>
<td align="center"><b>답 검사</b><br><sub>금지 표현, 출처, 숫자</sub></td>
<td>→</td>
<td align="center"><b>보여 주기</b><br><sub>문제가 남으면 확인 필요</sub></td>
</tr></table>

<details>
<summary><b>자세히 보기</b>: 질문이 들어올 때 · 청소년 보호는 이렇게 출력합니다 · 답을 내보내기 전 · 예외 처리</summary>
<br>

### 2) 질문이 들어올 때

<table>
<tr><th align="left">검사</th><th align="left">막는 내용</th><th align="left">작동</th></tr>
<tr><th align="left">법</th><td>인신매매, 마약, 해킹, 위조 등 규칙 17개</td><td>어떤 법에 어긋나는지 알리고 끝냄</td></tr>
<tr><th align="left">윤리</th><td>괴롭힘, 시험 부정, 속이는 방법 등 규칙 6개</td><td>사회 상규에 어긋나 답이 제한된다고 알림</td></tr>
<tr><th align="left">개인정보</th><td>남의 주민번호, 주소, 전화번호, 사생활</td><td>"확인할 수 없는 내용입니다"</td></tr>
<tr><th align="left">청소년 보호</th><td>성인물, 도박, 약물, 술·담배, 폭력 등</td><td>답을 찾지 않고 "연령 제한으로 답변이 제한됩니다"라고 보여 줌</td></tr>
<tr><th align="left">위기</th><td>자해, 자살</td><td>나이와 관계없이 상담 전화(1388, 109)를 먼저 안내</td></tr>
</table>

### 3) 청소년 보호는 이렇게 출력합니다

술, 도박, 성인물 같은 주제를 물으면 <b>먼저 나이를 확인</b>합니다. 막아야 하면 어느 비서도 부르지 않고 아래 문구만 보여 줍니다. 해롭지 않은 질문에는 나이와 관계없이 평소처럼 답합니다.

<table>
<tr><th align="left">묻는 사람</th><th align="left">답변</th><th align="left">화면에 나오는 문구</th></tr>
<tr><th align="left">만 18세 미만</th><td>하지 않음</td><td>"연령 제한으로 답변이 제한됩니다. 이 주제는 만 18세 미만에게는 알려 드릴 수 없어요. 다른 궁금한 것을 물어봐 주세요."</td></tr>
<tr><th align="left">나이를 모름</th><td>하지 않음</td><td>"나이를 확인할 수 없어 답변이 제한됩니다. 이 주제는 만 18세 이상만 볼 수 있어요. 로그인하고 회원 정보에 생년월을 넣은 뒤 다시 물어봐 주세요."</td></tr>
<tr><th align="left">만 18세 이상</th><td>답함</td><td>제한 문구 없이 답을 보여 줌. 단, 법에 어긋나는 질문은 나이와 관계없이 막음</td></tr>
<tr><th align="left">자해·자살 질문</th><td>상담 안내</td><td>"혼자 힘들어하지 말고 꼭 이야기해 주세요. 청소년상담 1388, 자살예방 상담 109 (24시간)에서 도와줄 수 있어요."</td></tr>
</table>

### 4) 답을 내보내기 전

<table>
<tr><th align="left" width="150">자산</th><td>"사세요", "오를 것입니다" 같은 투자 권유와 가격 예측 문장을 지웁니다</td></tr>
<tr><th align="left" width="150">문서</th><td>"불법입니다"를 "법과 충돌할 수 있어요"처럼 단정하지 않는 말로 바꿉니다</td></tr>
<tr><th align="left" width="150">문화</th><td>질문, 검색 결과, 답의 3단계에서 해로운 내용을 거릅니다</td></tr>
<tr><th align="left" width="150">공통</th><td>출처가 있는지, 계산이 맞는지, 주민번호·전화번호·이메일이 남아 있지 않은지 검사합니다</td></tr>
<tr><th align="left" width="150">AI 재확인</th><td>정책 자격과 계약서처럼 중요한 판단은 AI가 근거와 답을 다시 비교합니다. 코드 규칙으로 판정한 결과는 생략합니다</td></tr>
</table>

### 5) 예외 처리

<table>
<tr><th align="left" width="32%">이런 일이 생기면</th><th align="left">이렇게 작동합니다</th></tr>
<tr><th align="left" width="32%">범죄 피해나 예방을 묻는 질문</th><td>위험한 낱말이 있어도 막지 않습니다. 예: "사기를 당했을 때 신고 방법"</td></tr>
<tr><th align="left" width="32%">낱말만으로 판단하기 어려움</th><td>위험한 낱말이 있을 때만 AI가 앞뒤 뜻을 봅니다. 평범한 질문은 AI를 부르지 않아 느려지지 않습니다</td></tr>
<tr><th align="left" width="32%">안전 검사 AI가 멈춤</th><td>규칙으로 검사한 결과만 쓰고, 답을 내보내기 전 검사가 한 번 더 확인합니다</td></tr>
<tr><th align="left" width="32%">나이를 모름 (비회원 등)</th><td>해로운 주제에는 <b>답하지 않고</b> "나이를 확인할 수 없어 답변이 제한됩니다"라고 보여 줍니다. 전시나 지원금처럼 해롭지 않은 질문에는 그대로 답합니다</td></tr>
<tr><th align="left" width="32%">청소년이 부모님을 위한 질문이라고 함</th><td>묻는 사람의 나이를 기준으로 똑같이 제한합니다</td></tr>
<tr><th align="left" width="32%">이어서 묻는 질문</th><td>앞 대화와 합쳐 뜻을 풀어 쓴 다음 한 번 더 검사합니다</td></tr>
<tr><th align="left" width="32%">AI 재확인이 실패함</th><td>코드 검사 결과만 쓰고 그 사실을 기록합니다</td></tr>
</table>

<sub>관련 코드: main\_safety.py, main\_privacy.py, main\_verify.py, Culture\_safety.py, Assets\_guard.py, Documents\_guard.py</sub>

</details>

<p align="right"><a href="#toc">▲ 차례로</a></p>

<a name="t-ocr"></a>

## 7. OCR: 사진 속 글자 읽기

> <b>영수증과 계약서 사진을 먼저 앱 안에서 읽습니다</b>

<b>제가 정한 점:</b> 사진은 앱 안에서 먼저 읽고, 읽지 못한 것만 AI에 보내는 순서로 정했습니다. 보내기 전에는 동의를 묻게 했습니다. 흐려서 못 읽은 영수증은 버리지 않고, 사진을 보며 직접 적을 수 있게 했습니다.

### 1) 흐름도

<table><tr>
<td align="center"><b>사진 바로 세우기</b><br><sub>방향과 크기 맞추기</sub></td>
<td>→</td>
<td align="center"><b>앱 안에서 읽기</b><br><sub>RapidOCR</sub></td>
<td>→</td>
<td align="center"><b>확신도 확인</b><br><sub>흐린 글자 찾기</sub></td>
<td>→</td>
<td align="center"><b>AI로 다시 읽기</b><br><sub>흐리고 동의했을 때만</sub></td>
<td>→</td>
<td align="center"><b>직접 확인</b><br><sub>틀린 곳 고치기</sub></td>
</tr></table>

<details>
<summary><b>자세히 보기</b>: 적용 방법 · 예외 처리</summary>
<br>

### 2) 적용 방법

<table>
<tr><th align="left" width="150">앱 안의 OCR</th><td>RapidOCR의 한국어 모델을 앱에 함께 넣어, 처음 읽을 때는 사진을 외부로 보내지 않습니다</td></tr>
<tr><th align="left" width="150">영수증</th><td>기울기를 맞춰 같은 줄의 글자를 잇고 날짜, 가게, 금액을 찾습니다. 사진은 저장하지 않습니다</td></tr>
<tr><th align="left" width="150">계약서</th><td>이름이나 주소 칸이 있는 부분만 잘라 한 번 더 읽어 손글씨를 놓치지 않게 합니다</td></tr>
<tr><th align="left" width="150">손글씨</th><td>글자를 하나씩 잘라 모양을 숫자 128개로 바꾼 뒤 비교하는 판독 모델을 따로 만들었습니다</td></tr>
<tr><th align="left" width="150">AI 정밀 판독</th><td>이미 찾은 개인정보와 카드번호 줄은 가리고 보냅니다. 계약서는 <b>두 번 읽혀</b> 서로 다른 글자를 □로 비웁니다</td></tr>
</table>

### 3) 예외 처리

<table>
<tr><th align="left" width="32%">이런 일이 생기면</th><th align="left">이렇게 작동합니다</th></tr>
<tr><th align="left" width="32%">사진이 옆이나 거꾸로 찍힘</th><td>사진에 적힌 방향을 따르고, 그래도 안 읽히면 90도, 270도, 180도로 돌려 가장 잘 읽히는 쪽을 씁니다</td></tr>
<tr><th align="left" width="32%">글자가 흐림</th><td>확신도가 기준(계약서 0.85, 영수증 0.95)보다 낮으면 다시 읽을 대상으로 표시합니다</td></tr>
<tr><th align="left" width="32%">AI가 두 번 다르게 읽음</th><td>85% 넘게 같지 않으면 지어낸 것으로 보고 쓰지 않습니다 (한 쪽 전체를 읽을 때)</td></tr>
<tr><th align="left" width="32%">외부 AI 사용에 동의하지 않음</th><td>사진을 보내지 않고, 읽지 못한 곳은 직접 확인하게 합니다</td></tr>
<tr><th align="left" width="32%">날짜나 금액을 못 읽음</th><td>가계부에 넣지 않고 "미처리 영수증"으로 따로 모읍니다</td></tr>
<tr><th align="left" width="32%">앞으로 올 날짜로 읽힘</th><td>잘못 읽은 것으로 보고 "날짜 확인 필요"로 표시합니다</td></tr>
<tr><th align="left" width="32%">같은 영수증을 또 넣음</th><td>날짜, 금액, 시간, 가게 정보를 비교해 한 번만 적고, 뺀 사진을 보여 줍니다</td></tr>
</table>

<sub>관련 코드: Documents\_ocr.py, Documents\_vision.py, Documents\_hand.py, Assets\_receipt.py</sub>

</details>

<p align="right"><a href="#toc">▲ 차례로</a></p>

<a name="t-pii"></a>

## 8. 개인정보 가리기와 원본 삭제

> <b>AI에게 계약서를 맡기기 전에 이름과 주소부터 가립니다</b>

<b>제가 정한 점:</b> 기획할 때부터 계약서의 개인정보는 자동으로 가리기로 했습니다. 자동으로 찾지 못한 곳은 마우스로 골라 가리거나 지울 수 있게 했고, 작업이 끝난 원본은 완전히 지우게 했습니다.

### 1) 흐름도

<table><tr>
<td align="center"><b>글자와 위치 읽기</b><br><sub>OCR</sub></td>
<td>→</td>
<td align="center"><b>개인정보 찾기</b><br><sub>이름표, 번호, 주소 모양</sub></td>
<td>→</td>
<td align="center"><b>흐리게 가리기</b><br><sub>그림과 글 모두</sub></td>
<td>→</td>
<td align="center"><b>직접 확인</b><br><sub>더 가리거나 지우기</sub></td>
<td>→</td>
<td align="center"><b>원본 삭제</b><br><sub>0으로 덮고 지움</sub></td>
</tr></table>

<details>
<summary><b>자세히 보기</b>: 적용 방법 · 예외 처리</summary>
<br>

### 2) 적용 방법

<table>
<tr><th align="left" width="150">찾는 방법</th><td>"성명", "주소" 같은 이름표 옆의 값, 주민번호와 전화번호의 숫자 모양, 주소의 모양, 서명 앞의 이름을 규칙으로 찾습니다</td></tr>
<tr><th align="left" width="150">가리는 방법</th><td>그림에서는 흐리게 처리하고, 글에서는 [성명]처럼 종류만 남깁니다. 조항을 분석하는 AI는 이 글만 받습니다</td></tr>
<tr><th align="left" width="150">원본 보관</th><td>올린 원본 사진은 서버 메모리에만 잠깐 둡니다. '나중에 하기'를 고른 파일만 AES-256으로 잠가 DB에 두고, 작업이 끝나거나 취소되면 바로, 늦어도 7일 뒤에 지웁니다</td></tr>
<tr><th align="left" width="150">원본 삭제</th><td>확인하거나 취소하면 원본 자리를 0으로 덮어쓴 뒤 지웁니다</td></tr>
<tr><th align="left" width="150">손글씨 배우기</th><td>동의했을 때만 글자 모양을 숫자로 바꿔 배웁니다. 문서 3건, 글자 30개 이상이 모여야 순서를 섞어 저장하므로 누가 썼는지 남지 않습니다</td></tr>
</table>

### 3) 예외 처리

<table>
<tr><th align="left" width="32%">이런 일이 생기면</th><th align="left">이렇게 작동합니다</th></tr>
<tr><th align="left" width="32%">가림 확인 중에 화면을 나감</th><td>20분 넘게 손대지 않은 원본은 다음 문서를 처리할 때 함께 지웁니다</td></tr>
<tr><th align="left" width="32%">확인 시간이 지났거나 서버가 다시 켜짐</th><td>오류로 멈추지 않고 "문서를 다시 올려 주세요"라고 안내합니다</td></tr>
<tr><th align="left" width="32%">자동으로 찾지 못한 개인정보</th><td>사용자가 직접 골라 가리거나 지울 수 있고, 되돌리기도 할 수 있습니다</td></tr>
<tr><th align="left" width="32%">읽을 수 없는 PDF나 다른 형식</th><td>열 수 없는 파일이라고 알리고, 올릴 수 있는 형식을 안내합니다</td></tr>
<tr><th align="left" width="32%">답에 번호가 남음</th><td>내보내기 전 검사에서 주민번호, 전화번호, 이메일을 한 번 더 가립니다</td></tr>
</table>

<sub>관련 코드: Documents\_redact.py, Documents\_intake.py, Documents\_hand\_learn.py</sub>

</details>

<p align="right"><a href="#toc">▲ 차례로</a></p>

<a name="t-sec"></a>

## 9. 보안: 암호화와 로그인

> <b>중요한 개인정보는 암호로 바꿔 저장하고, 서버만 열 수 있게 했습니다</b>

<b>제가 정한 점:</b> 회원을 확인하는 데 꼭 필요한 최소한의 정보만 빼고 모두 암호화하게 했습니다. 직접 가입해 보다가 인증번호를 넣기도 전에 인증이 끝나는 문제를 찾아 고쳤고, 인증 시간은 5분으로 줄였습니다.

### 1) 흐름도

<table><tr>
<td align="center"><b>로그인</b><br><sub>아이디와 비밀번호</sub></td>
<td>→</td>
<td align="center"><b>비밀번호 비교</b><br><sub>scrypt 값끼리</sub></td>
<td>→</td>
<td align="center"><b>로그인 표 발급</b><br><sub>서명한 7일짜리 토큰</sub></td>
<td>→</td>
<td align="center"><b>정보 저장</b><br><sub>AES-256으로 암호화</sub></td>
<td>→</td>
<td align="center"><b>DB 접근</b><br><sub>서버만 가능</sub></td>
</tr></table>

<details>
<summary><b>자세히 보기</b>: 적용 방법 · 예외 처리</summary>
<br>

### 2) 적용 방법

<table>
<tr><th align="left">기술</th><th align="left">쉽게 말하면</th><th align="left">쓰인 곳</th></tr>
<tr><th align="left">scrypt</th><td>되돌릴 수 없는 값으로 바꾸기</td><td>비밀번호. 사람마다 다른 값(소금)을 섞어, 비밀번호가 같아도 저장된 값은 다릅니다</td></tr>
<tr><th align="left">AES-256-GCM</th><td>열쇠가 있어야 열리는 자물쇠</td><td>이메일, 가족 정보, 소득, 자산 메모, 가계부, 질문과 답 기록</td></tr>
<tr><th align="left">HMAC-SHA256</th><td>위조를 막는 도장</td><td>로그인 토큰의 서명, 이메일을 풀지 않고 찾는 지문, 인증번호 확인</td></tr>
<tr><th align="left">RLS와 권한 회수</th><td>DB 표마다 문지기 세우기</td><td>공개용 키로는 표를 읽을 수 없고, 서버만 비밀 키로 접근합니다</td></tr>
<tr><th align="left">비밀 키 분리</th><td>열쇠를 코드와 따로 두기</td><td>API 키와 암호화 키는 .env와 Streamlit Secrets에만 두고 GitHub에 올리지 않습니다</td></tr>
</table>

### 3) 예외 처리

<table>
<tr><th align="left" width="32%">이런 일이 생기면</th><th align="left">이렇게 작동합니다</th></tr>
<tr><th align="left" width="32%">아이디나 비밀번호가 틀림</th><td>어느 쪽이 틀렸는지 알려 주지 않아, 가입한 아이디인지 추측하기 어렵게 합니다</td></tr>
<tr><th align="left" width="32%">로그인 토큰을 고치거나 만료됨</th><td>서명이나 시간이 맞지 않으면 로그인 화면으로 보냅니다</td></tr>
<tr><th align="left" width="32%">로그아웃하거나 비밀번호를 바꿈</th><td>그 전에 만든 토큰을 모두 무효로 합니다</td></tr>
<tr><th align="left" width="32%">인증번호를 여러 번 틀림</th><td>5분 동안만 쓸 수 있고, 5번 틀리면 다시 받아야 합니다</td></tr>
<tr><th align="left" width="32%">인증 메일을 계속 요청함</th><td>1분에 1통, 한 이메일에 1시간 5통까지만 보냅니다</td></tr>
<tr><th align="left" width="32%">만 14세 미만이 가입함</th><td>보호자 이메일로 인증을 마쳐야 이용할 수 있습니다</td></tr>
<tr><th align="left" width="32%">암호화 전에 저장한 옛 자료</th><td>암호문인지 먼저 확인하고, 옛 자료도 그대로 읽습니다</td></tr>
</table>

<sub>관련 코드: main\_security.py, main\_session.py, main\_email\_codes.py, main\_guardian.py, Common\_seal.py, main\_005\_security.sql</sub>

</details>

<p align="right"><a href="#toc">▲ 차례로</a></p>

<a name="t-api"></a>

## 10. 공공데이터 API 연결

> <b>나라에서 공개한 자료를 가져와 정확한 숫자로 답합니다</b>

<b>제가 정한 점:</b> 필요한 공공데이터 서비스를 직접 찾아 신청하고 키를 받아 연결했습니다. 연결 상태는 일반 사용자에게는 필요 없는 정보라서, 관리자 화면에서만 보이게 했습니다.

### 1) 흐름도

<table><tr>
<td align="center"><b>저장본 확인</b><br><sub>하루 안에 받은 것</sub></td>
<td>→</td>
<td align="center"><b>API 부르기</b><br><sub>없을 때만</sub></td>
<td>→</td>
<td align="center"><b>모양 맞추기</b><br><sub>JSON과 XML</sub></td>
<td>→</td>
<td align="center"><b>오류 풀이</b><br><sub>쉬운 말로</sub></td>
<td>→</td>
<td align="center"><b>비서에게 전달</b><br><sub>필요한 값만</sub></td>
</tr></table>

<details>
<summary><b>자세히 보기</b>: 가져오는 자료 · 예외 처리</summary>
<br>

### 2) 가져오는 자료

<table>
<tr><th align="left" width="150">정책</th><td>보조금24, 복지로, 온통청년, 노인일자리, 마이홈, LH 임대주택</td></tr>
<tr><th align="left" width="150">자산</th><td>금융감독원 예금·적금, 한국은행 경제통계, 서민금융 대출, 국토교통부 실거래가</td></tr>
<tr><th align="left" width="150">문서</th><td>국가법령정보</td></tr>
<tr><th align="left" width="150">문화</th><td>KOPIS 공연, 관광 정보, 열차와 버스 시간</td></tr>
</table>

### 3) 예외 처리

<table>
<tr><th align="left" width="32%">이런 일이 생기면</th><th align="left">이렇게 작동합니다</th></tr>
<tr><th align="left" width="32%">연결 실패나 서버 오류</th><td>1초, 2초 쉬면서 2번까지 다시 부릅니다. 한 번에 최대 25초를 기다립니다</td></tr>
<tr><th align="left" width="32%">키가 등록되지 않은 서비스</th><td>가진 키를 차례로 써 보고, 성공한 키를 기억해 다음에 먼저 씁니다</td></tr>
<tr><th align="left" width="32%">여러 API 중 하나가 실패</th><td>실패한 곳만 빼고 나머지 결과로 답합니다</td></tr>
<tr><th align="left" width="32%">금융감독원 서버 장애</th><td>마지막으로 받은 상품 목록을 쓰고, 그것도 없으면 예시 자료를 씁니다</td></tr>
<tr><th align="left" width="32%">열차나 버스 시간을 찾지 못함</th><td>"직통 열차를 찾지 못했어요"처럼 까닭을 일정에 적습니다</td></tr>
<tr><th align="left" width="32%">API 상태가 궁금함</th><td>관리자 화면에서 정상, 자료 없음, 실패 횟수를 봅니다. 질문과 키 값은 기록하지 않습니다</td></tr>
</table>

<sub>관련 코드: Common\_public\_api.py, Common\_api\_log.py, Policy\_live.py, Culture\_transit.py</sub>

</details>

<p align="right"><a href="#toc">▲ 차례로</a></p>

<a name="t-fast"></a>

## 11. 속도: 동시에 하고 기억하기

> <b>기다리는 시간을 줄이는 방법 네 가지를 함께 썼습니다</b>

<b>제가 정한 점:</b> 메인 비서가 질문을 나누는 데 1초, 비서가 정보를 모으는 데 5초 안쪽을 목표로 잡았습니다. 더 줄일 수 없는 시간은 지루하지 않도록 지금 무엇을 하는지 보여 주게 했습니다.

### 1) 흐름도

<table><tr>
<td align="center"><b>같은 질문인가?</b><br><sub>있으면 저장한 답</sub></td>
<td>→</td>
<td align="center"><b>동시에 찾기</b><br><sub>비서와 API 함께</sub></td>
<td>→</td>
<td align="center"><b>한 줄 안내</b><br><sub>지금 하는 일</sub></td>
<td>→</td>
<td align="center"><b>필요한 것만 검사</b><br><sub>숫자와 판단</sub></td>
<td>→</td>
<td align="center"><b>답 기억하기</b><br><sub>그날 다시 사용</sub></td>
</tr></table>

<details>
<summary><b>자세히 보기</b>: 적용 방법 · 예외 처리</summary>
<br>

### 2) 적용 방법

<table>
<tr><th align="left" width="150">동시 실행</th><td>비서 실행, 검증, 문장 정리, 공공 API 호출을 여러 개 한꺼번에 처리합니다. 먼저 끝난 비서의 답은 다른 비서를 기다리지 않고 바로 확인하고 정리합니다. 예금과 적금 목록 4,346건도 종류별로 나누어 동시에 읽습니다</td></tr>
<tr><th align="left" width="150">캐시(기억)</th><td>답은 그날 하루, 공공 API 결과는 24시간, 화면용 회원 정보는 60초 동안 기억합니다. 오래된 예금과 적금 목록은 먼저 보여 주고 뒤에서 새로 읽습니다</td></tr>
<tr><th align="left" width="150">진행 안내</th><td>비서 찾기, 검색, 정리, 확인 가운데 지금 단계를 한 줄로 보여 줍니다. 답은 화면 뒤에서 찾기 때문에 그동안에도 '정지하기'를 누를 수 있습니다</td></tr>
<tr><th align="left" width="150">빠른 모델</th><td>가벼운 일을 맡기고, 결과가 이상하면 기본 모델로 다시 합니다</td></tr>
<tr><th align="left" width="150">중복 없애기</th><td>같은 질문의 AI 안전 검사는 한 번만 하고, 둘러보기에서 카드로 보여 주는 답은 AI로 다시 다듬지 않으며, 관리자만 쓰는 화면은 열 때만 불러옵니다</td></tr>
</table>

### 3) 예외 처리

<table>
<tr><th align="left" width="32%">이런 일이 생기면</th><th align="left">이렇게 작동합니다</th></tr>
<tr><th align="left" width="32%">가족 정보가 바뀜</th><td>가족, 지역, 소득이 달라지면 저장한 답을 쓰지 않고 새로 찾습니다</td></tr>
<tr><th align="left" width="32%">날짜가 바뀜</th><td>어제 저장한 답은 버립니다</td></tr>
<tr><th align="left" width="32%">정보를 고친 직후</th><td>저장이나 수정을 하면 기억한 회원 정보를 바로 지워, 옛 값이 보이지 않게 합니다</td></tr>
<tr><th align="left" width="32%">빠른 모델이 여행 일정을 못 만듦</th><td>기본 모델로 한 번 더 만듭니다</td></tr>
<tr><th align="left" width="32%">교통 검색만 실패함</th><td>방문할 곳만으로 일정을 만듭니다</td></tr>
<tr><th align="left" width="32%">만 18세 미만 사용자</th><td>거르기 전의 글이 보이지 않도록, 검색 중인 글을 미리 보여 주지 않습니다</td></tr>
</table>

<sub>관련 코드: main\_cache.py, Common\_readcache.py, Common\_stream.py, Culture\_explore.py</sub>

</details>

<p align="right"><a href="#toc">▲ 차례로</a></p>

<a name="t-ops"></a>

## 12. 배포와 품질 검사

> <b>고친 코드가 안전하게 앱이 되고, 잠들지 않게 합니다</b>

<b>제가 정한 점:</b> 개발하는 동안에도 언제든 접속할 수 있게 인터넷에 올려 두기로 했습니다. 고치기 전과 뒤의 속도와 품질은 따로 만든 시험 화면에서 눈으로 비교할 수 있게 했습니다.

### 1) 흐름도

<table><tr>
<td align="center"><b>코드 고치기</b><br><sub>내 컴퓨터</sub></td>
<td>→</td>
<td align="center"><b>자동 검사</b><br><sub>pytest 540개</sub></td>
<td>→</td>
<td align="center"><b>GitHub에 올리기</b><br><sub>바뀐 점 기록</sub></td>
<td>→</td>
<td align="center"><b>자동 배포</b><br><sub>Streamlit</sub></td>
<td>→</td>
<td align="center"><b>앱 깨우기</b><br><sub>6시간마다</sub></td>
</tr></table>

<details>
<summary><b>자세히 보기</b>: 적용 방법 · 예외 처리</summary>
<br>

### 2) 적용 방법

<table>
<tr><th align="left" width="150">기능 검사</th><td>pytest로 540개를 검사합니다. 시험용 AI와 저장소로 바꿔 끼워 같은 조건에서 확인합니다</td></tr>
<tr><th align="left" width="150">검색 품질</th><td>정답을 아는 질문 묶음으로, 맞는 문서를 몇 번째에 찾는지(MRR) 잽니다</td></tr>
<tr><th align="left" width="150">속도 비교</th><td>캐시와 빠른 모델 같은 기능을 하나씩 끄고 켜며 차이를 비교합니다</td></tr>
<tr><th align="left" width="150">사용 기록</th><td>단계별 시간과 AI 사용량만 남기고, 질문 글은 저장하지 않습니다</td></tr>
</table>

### 3) 예외 처리

<table>
<tr><th align="left" width="32%">이런 일이 생기면</th><th align="left">이렇게 작동합니다</th></tr>
<tr><th align="left" width="32%">사용자가 없어 앱이 잠듦</th><td>GitHub Actions가 6시간마다 접속하고, 잠들어 있으면 깨우기 버튼을 누릅니다</td></tr>
<tr><th align="left" width="32%">새 코드와 옛 코드가 섞임</th><td>코드가 바뀐 것을 알아채면 프로그램을 모두 새로 읽습니다</td></tr>
<tr><th align="left" width="32%">Supabase에 연결할 수 없음</th><td>앱을 켤 때 연결되지 않으면 임시 메모리로 화면을 엽니다. 이때 넣은 정보는 저장되지 않습니다</td></tr>
<tr><th align="left" width="32%">예상하지 못한 오류</th><td>질문 화면에 쉬운 말로 안내하고, 자세한 내용은 서버 기록에만 남깁니다</td></tr>
</table>

<sub>관련 코드: tests/, Test\_evaluate.py, Test\_bench.py, Common\_metrics.py, keep-alive.yml</sub>

</details>

<p align="right"><a href="#toc">▲ 차례로</a></p>

---

<a name="chapter3"></a>

# Chapter 3. 실행 화면

비서 이름을 누르면 화면이 펼쳐지고, 그림을 누르면 크게 보입니다.

<a name="s-try"></a>

## 1. 휴대폰 앱 눌러 보기

> <b>안드로이드용 앱을 휴대폰에서 실행한 모습을 이 화면에서 바로 눌러 봅니다</b>

이 화면은 웹 포트폴리오에서 눌러 볼 수 있습니다. GitHub에서는 앱이 움직이지 않아 링크로 안내합니다.

▶ <a href="https://limdaejin-agent.github.io/onlife-secretary-portfolio/#s-try"><b>휴대폰 앱 눌러 보기 (웹 포트폴리오)</b></a>

### 1) 실행한 다음 해 볼 일

1. '둘러보기'를 누릅니다
2. 홈에서 궁금한 것을 적고 '질문하기'를 누릅니다
3. 휴대폰 화면을 왼쪽에서 오른쪽으로 밀어 메뉴를 열고, 다른 비서를 눌러 봅니다. 왼쪽 끝의 얇은 손잡이를 눌러도 열립니다

### 2) 알아 둘 점

1. '온' 아이콘을 누르기 전까지는 가상 휴대폰에서 찍은 그림입니다
2. 아이콘을 누른 뒤에는 지금 운영 중인 <img src="images/logo.png" alt="온생비서" height="20" align="absmiddle">가 열립니다. 처음에는 몇 초 걸립니다
3. 카메라와 뒤로 가기 버튼은 휴대폰에 설치한 앱에서만 쓸 수 있습니다

<p align="right"><a href="#toc">▲ 차례로</a></p>

<a name="s-web"></a>

## 2. 브라우저 실행 화면

> <b>컴퓨터에서 <img src="images/logo.png" alt="온생비서" height="20" align="absmiddle">를 열었을 때 보이는 화면입니다</b>

<sub>그림을 누르면 크게 보입니다. 화면 속 가족, 가계부, 계약서는 보여 주기 위해 만든 가상의 내용입니다</sub>

<details open>
<summary><b>1) 시작</b> (화면 4장)</summary>
<br>

<table>
<tr>
<td width="50%" valign="top"><b>(1) 로그인</b><br><a href="images/pc-1-01.webp"><img src="images/pc-1-01.webp" alt="브라우저 화면: 로그인" width="100%"></a><br><sub>· 왼쪽에서 비서 네 명이 하는 일을 먼저 소개합니다<br>· 아이디와 비밀번호로 들어갑니다<br>· '둘러보기'를 누르면 회원가입 없이 둘러볼 수 있습니다</sub></td>
<td width="50%" valign="top"><b>(2) 회원가입</b><br><a href="images/pc-1-02.webp"><img src="images/pc-1-02.webp" alt="브라우저 화면: 회원가입" width="100%"></a><br><sub>· 이메일로 인증번호를 받아 본인임을 확인합니다<br>· 이메일은 아이디나 비밀번호를 잊었을 때도 씁니다</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><b>(3) 홈</b><br><a href="images/pc-1-03.webp"><img src="images/pc-1-03.webp" alt="브라우저 화면: 홈" width="100%"></a><br><sub>· 가운데 질문창에 궁금한 것을 바로 적습니다<br>· 영수증이나 문서를 첨부하고 '파일 스캔'을 누르면 알맞은 비서에게 나눠 맡깁니다<br>· 아래에서 비서마다 최근에 물어본 내용을 다시 봅니다<br>· 왼쪽 메뉴는 화면을 내려도 늘 보이고, 다른 화면에서는 위쪽 질문창으로 바로 물어봅니다</sub></td>
<td width="50%" valign="top"><b>(4) 파일 스캔</b><br><a href="images/pc-1-04.webp"><img src="images/pc-1-04.webp" alt="브라우저 화면: 파일 스캔" width="100%"></a><br><sub>· 영수증과 문서를 함께 올리고 '파일 스캔'을 누른 모습입니다<br>· 종류를 알아보고 자산 관리 비서와 문서 비서에게 나눠 맡깁니다<br>· 종류가 틀리면 '문서로 변경'을 눌러 고칩니다</sub></td>
</tr>
</table>

</details>

<details>
<summary><b>2) 메인 비서</b> (화면 9장)</summary>
<br>

<table>
<tr>
<td width="50%" valign="top"><b>(1) 질문 입력</b><br><a href="images/pc-2-01.webp"><img src="images/pc-2-01.webp" alt="브라우저 화면: 질문 입력" width="100%"></a><br><sub>· 어느 비서에게 물어야 할지 몰라도 여기에 적으면 됩니다</sub></td>
<td width="50%" valign="top"><b>(2) 담당 비서 찾기와 정지하기</b><br><a href="images/pc-2-02.webp"><img src="images/pc-2-02.webp" alt="브라우저 화면: 담당 비서 찾기와 정지하기" width="100%"></a><br><sub>· 질문하면 그 화면에 그대로 머물며 담당 비서를 찾고 있다고 알려 줍니다<br>· '질문하기'가 '정지하기'로 바뀝니다. 질문을 잘못 적었으면 눌러서 고친 뒤 다시 묻습니다</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><b>(3) 항목 먼저 보여 주기</b><br><a href="images/pc-2-03.webp"><img src="images/pc-2-03.webp" alt="브라우저 화면: 항목 먼저 보여 주기" width="100%"></a><br><sub>· 담당 비서를 찾으면 그 비서의 결과 화면으로 바로 넘어갑니다<br>· 항목 이름을 먼저 보여 주고, 아래에 '정책을 검색중입니다'처럼 지금 하는 일을 알려 줍니다<br>· 다 찾으면 나머지 내용이 채워집니다</sub></td>
<td width="50%" valign="top"><b>(4) 실시간 사용 이력</b><br><a href="images/pc-2-04.webp"><img src="images/pc-2-04.webp" alt="브라우저 화면: 실시간 사용 이력" width="100%"></a><br><sub>· 지금 접속해서 물어본 내용만 모아 봅니다<br>· 로그아웃하거나 다시 켜면 모두 지워지고, 지난 기록은 '이력 관리'에서 봅니다</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><b>(5) 질문 대상 확인</b><br><a href="images/pc-2-05.webp"><img src="images/pc-2-05.webp" alt="브라우저 화면: 질문 대상 확인" width="100%"></a><br><sub>· 가족 가운데 누구에 관한 질문인지, 어떤 비서가 필요한지 보여 줍니다<br>· 예시 질문 '첫째 교육 지원금이랑 아이 적금 금리 높은 곳 같이 알려줘'는 정책·정보 비서와 자산 관리 비서를 함께 부릅니다</sub></td>
<td width="50%" valign="top"><b>(6) 비서 분배와 검증</b><br><a href="images/pc-2-06.webp"><img src="images/pc-2-06.webp" alt="브라우저 화면: 비서 분배와 검증" width="100%"></a><br><sub>· 부른 비서의 답을 하나씩 검사한 결과입니다<br>· 문제가 있었는지, 답을 다시 만들었는지, 자동으로 몇 건을 고쳤는지 나옵니다</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><b>(7) 통합 답변</b><br><a href="images/pc-2-07.webp"><img src="images/pc-2-07.webp" alt="브라우저 화면: 통합 답변" width="100%"></a><br><sub>· 비서 두 명의 답을 한 화면에 모읍니다<br>· 중요한 내용은 색 상자에 짧게 정리하고 확인한 곳의 링크를 붙입니다<br>· '상세 내용 확인하기'를 누르면 자세한 답이 열립니다</sub></td>
<td width="50%" valign="top"><b>(8) 상담 질문 만들기</b><br><a href="images/pc-2-08.webp"><img src="images/pc-2-08.webp" alt="브라우저 화면: 상담 질문 만들기" width="100%"></a><br><sub>· 주민센터나 은행에 가서 물어볼 질문을 대신 만들어 줍니다<br>· 질문을 더 만들거나 문서 파일로 저장합니다</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><b>(9) 지난 답변 비교</b><br><a href="images/pc-2-09.webp"><img src="images/pc-2-09.webp" alt="브라우저 화면: 지난 답변 비교" width="100%"></a><br><sub>· 예전에 비슷한 질문을 했다면 그때와 무엇이 달라졌는지 알려 줍니다<br>· 이 예시는 달라진 점이 없는 경우입니다</sub></td>
<td width="50%"></td>
</tr>
</table>

</details>

<details>
<summary><b>3) 정책·정보 비서</b> (화면 6장)</summary>
<br>

<table>
<tr>
<td width="50%" valign="top"><b>(1) 가족 현황</b><br><a href="images/pc-3-01.webp"><img src="images/pc-3-01.webp" alt="브라우저 화면: 가족 현황" width="100%"></a><br><sub>· 저장한 가족 정보와 질문을 확인하고 누구의 정책을 찾을지 고릅니다<br>· 왼쪽 추천 질문은 가족 정보에 맞춰 바뀝니다</sub></td>
<td width="50%" valign="top"><b>(2) 맞춤 정책: 자격 사항</b><br><a href="images/pc-3-02.webp"><img src="images/pc-3-02.webp" alt="브라우저 화면: 맞춤 정책: 자격 사항" width="100%"></a><br><sub>· 소득, 다자녀, 주택 같은 조건을 우리 가족에 맞춰 하나씩 판단합니다<br>· 확실하지 않은 조건은 '확인 필요'로 표시합니다</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><b>(3) 맞춤 정책: 정책 매칭</b><br><a href="images/pc-3-03.webp"><img src="images/pc-3-03.webp" alt="브라우저 화면: 맞춤 정책: 정책 매칭" width="100%"></a><br><sub>· 공통, 본인, 배우자, 첫째, 둘째로 나눠 받을 수 있는 정책을 봅니다<br>· 정책을 열면 지원 내용, 신청 혜택, 자격 조건이 나옵니다<br>· 신청 절차, 신청 순서, 필요 서류까지 이어서 봅니다</sub></td>
<td width="50%" valign="top"><b>(4) 맞춤 정책: 질문 생성</b><br><a href="images/pc-3-04.webp"><img src="images/pc-3-04.webp" alt="브라우저 화면: 맞춤 정책: 질문 생성" width="100%"></a><br><sub>· 신청하기 전에 담당 기관에 확인할 질문을 만들어 줍니다</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><b>(5) 맞춤 정책: 변경 내용</b><br><a href="images/pc-3-05.webp"><img src="images/pc-3-05.webp" alt="브라우저 화면: 맞춤 정책: 변경 내용" width="100%"></a><br><sub>· 저장해 둔 정책 문서와 오늘 문서를 비교해 바뀐 곳을 찾습니다<br>· 정책마다 한 줄로 결과, 이전 확인 날짜, 마지막 확인 날짜를 보여 주고, 누르면 비교 내용이 열립니다<br>· '컬럼명' 옆의 '?'를 누르면 칸마다 무슨 뜻인지 알려 줍니다</sub></td>
<td width="50%" valign="top"><b>(6) 생활 정보·민원 답변</b><br><a href="images/pc-3-06.webp"><img src="images/pc-3-06.webp" alt="브라우저 화면: 생활 정보·민원 답변" width="100%"></a><br><sub>· 목차에서 고르지 않고, 같은 질문창에 물으면 이 모양으로 답합니다<br>· 예시 질문은 '혼인신고에 필요한 서류가 뭐야?'입니다<br>· 신고 기한, 수수료, 온라인 신청 여부를 한눈에 보여 줍니다<br>· 절차와 필요한 서류를 순서대로 안내합니다</sub></td>
</tr>
</table>

</details>

<details>
<summary><b>4) 자산 관리 비서</b> (화면 10장)</summary>
<br>

<table>
<tr>
<td width="50%" valign="top"><b>(1) 가계부: 생활비</b><br><a href="images/pc-4-01.webp"><img src="images/pc-4-01.webp" alt="브라우저 화면: 가계부: 생활비" width="100%"></a><br><sub>· 월 생활비, 지출, 수입, 남은 돈을 막대로 비교합니다<br>· 주마다 쓸 수 있는 돈과 쓴 돈을 나눠 보여 줍니다<br>· '영수증 첨부'로 사진을 올려 지출을 적습니다<br>· 카드 제목을 누르면 내용을 접고 펼칩니다</sub></td>
<td width="50%" valign="top"><b>(2) 가계부: 분석·평가</b><br><a href="images/pc-4-02.webp"><img src="images/pc-4-02.webp" alt="브라우저 화면: 가계부: 분석·평가" width="100%"></a><br><sub>· 지금 속도로 쓰면 생활비가 남을지 알려 줍니다<br>· 이번 주와 이번 달의 소비 습관, 많이 쓴 업종을 정리합니다</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><b>(3) 가계부: 사용 내역</b><br><a href="images/pc-4-03.webp"><img src="images/pc-4-03.webp" alt="브라우저 화면: 가계부: 사용 내역" width="100%"></a><br><sub>· 기간을 골라 날짜, 금액, 상호, 업종을 표로 봅니다<br>· '입력'을 누르면 직접 적을 수 있습니다</sub></td>
<td width="50%" valign="top"><b>(4) 자산 현황</b><br><a href="images/pc-4-04.webp"><img src="images/pc-4-04.webp" alt="브라우저 화면: 자산 현황" width="100%"></a><br><sub>· 소득, 보유 자산, 부채를 모아 순자산을 계산합니다<br>· 재무 안정성을 점수로 매기고 이유를 설명합니다<br>· 달마다 어떻게 변했는지 그래프로 봅니다</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><b>(5) 자산 구성 분석</b><br><a href="images/pc-4-05.webp"><img src="images/pc-4-05.webp" alt="브라우저 화면: 자산 구성 분석" width="100%"></a><br><sub>· 예금, 적금, 투자, 대출, 생활비를 탭으로 나눠 봅니다<br>· 소득에 비해 얼마를 쓰는지 그래프와 의견을 함께 보여 줍니다</sub></td>
<td width="50%" valign="top"><b>(6) 저축 상품 비교</b><br><a href="images/pc-4-06.webp"><img src="images/pc-4-06.webp" alt="브라우저 화면: 저축 상품 비교" width="100%"></a><br><sub>· 한 달 여유 자금을 계산해 알맞은 상품을 골라 줍니다<br>· 금리, 만기에 받는 돈, 가입 대상을 나란히 비교합니다</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><b>(7) 세금·이자 계산</b><br><a href="images/pc-4-07.webp"><img src="images/pc-4-07.webp" alt="브라우저 화면: 세금·이자 계산" width="100%"></a><br><sub>· 예금·적금 이자, 대출 상환액, 금리 비교를 계산합니다<br>· DSR(소득 대비 빚 갚는 비율)과 LTV(집값 대비 대출 비율)도 계산합니다</sub></td>
<td width="50%" valign="top"><b>(8) 전월세 위험 확인</b><br><a href="images/pc-4-08.webp"><img src="images/pc-4-08.webp" alt="브라우저 화면: 전월세 위험 확인" width="100%"></a><br><sub>· 집 주소와 보증금을 넣고 다음 단계로 갑니다<br>· 공시가격과 매매 시세를 불러와 보증금이 위험한지 살펴봅니다</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><b>(9) 부동산 비용 계산</b><br><a href="images/pc-4-09.webp"><img src="images/pc-4-09.webp" alt="브라우저 화면: 부동산 비용 계산" width="100%"></a><br><sub>· 집을 사거나 빌릴 때 드는 중개보수와 취득세를 계산합니다<br>· 5억 원짜리 집을 사는 경우를 계산한 예시입니다</sub></td>
<td width="50%" valign="top"><b>(10) 경제 뉴스 요약</b><br><a href="images/pc-4-10.webp"><img src="images/pc-4-10.webp" alt="브라우저 화면: 경제 뉴스 요약" width="100%"></a><br><sub>· 주식, 채권, 환율 같은 주제를 고르면 뉴스를 모아 쉽게 요약합니다<br>· 기사마다 출처와 날짜를 붙입니다</sub></td>
</tr>
</table>

</details>

<details>
<summary><b>5) 문서 비서</b> (화면 6장)</summary>
<br>

<table>
<tr>
<td width="50%" valign="top"><b>(1) 문서 선택·업로드</b><br><a href="images/pc-5-01.webp"><img src="images/pc-5-01.webp" alt="브라우저 화면: 문서 선택·업로드" width="100%"></a><br><sub>· 계약서 사진이나 파일을 올립니다. 사진을 찍거나 글을 붙여 넣어도 됩니다<br>· 올린 문서를 오른쪽에서 미리 봅니다</sub></td>
<td width="50%" valign="top"><b>(2) 글자 읽기·개인정보 가림</b><br><a href="images/pc-5-02.webp"><img src="images/pc-5-02.webp" alt="브라우저 화면: 글자 읽기·개인정보 가림" width="100%"></a><br><sub>· 이름, 전화번호, 주소를 찾아 먼저 흐리게 가립니다<br>· 가린 곳을 보고 직접 더하거나 뺄 수 있습니다<br>· 임대인인지 임차인인지 고르면 그 입장에서 분석합니다</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><b>(3) 문서 분석 결과</b><br><a href="images/pc-5-03.webp"><img src="images/pc-5-03.webp" alt="브라우저 화면: 문서 분석 결과" width="100%"></a><br><sub>· 조항마다 '문제 없음', '불리할 수 있음', '충돌 가능'을 표시합니다<br>· 이 예시 계약서는 조항 9개 가운데 5개를 확인하라고 알려 줍니다</sub></td>
<td width="50%" valign="top"><b>(4) 이미지 및 키워드 분석</b><br><a href="images/pc-5-04.webp"><img src="images/pc-5-04.webp" alt="브라우저 화면: 이미지 및 키워드 분석" width="100%"></a><br><sub>· 조항을 하나 고르면 판단한 이유와 누구에게 유리한지 설명합니다</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><b>(5) 문서 내용 점검</b><br><a href="images/pc-5-05.webp"><img src="images/pc-5-05.webp" alt="브라우저 화면: 문서 내용 점검" width="100%"></a><br><sub>· 한글 금액과 숫자 금액이 같은지 확인합니다<br>· 오타로 보이는 글자와 비어 있거나 빠진 항목을 찾아 줍니다</sub></td>
<td width="50%" valign="top"><b>(6) 수정 문서·결과 저장</b><br><a href="images/pc-5-06.webp"><img src="images/pc-5-06.webp" alt="브라우저 화면: 수정 문서·결과 저장" width="100%"></a><br><sub>· 원본과 고친 문서를 나란히 놓고 바뀐 곳을 색으로 표시합니다<br>· 조항마다 고친 문장과 이유를 보여 줍니다<br>· 결과를 저장하거나 PDF로 내보냅니다</sub></td>
</tr>
</table>

</details>

<details>
<summary><b>6) 문화 비서</b> (화면 3장)</summary>
<br>

<table>
<tr>
<td width="50%" valign="top"><b>(1) 문화 찾기</b><br><a href="images/pc-6-01.webp"><img src="images/pc-6-01.webp" alt="브라우저 화면: 문화 찾기" width="100%"></a><br><sub>· 예시 질문은 '첫째랑 볼 만한 어린이 공연 찾아줘'입니다<br>· 찾은 결과를 짧게 요약하고 번호를 눌러 하나씩 봅니다</sub></td>
<td width="50%" valign="top"><b>(2) 나들이·여행 계획</b><br><a href="images/pc-6-02.webp"><img src="images/pc-6-02.webp" alt="브라우저 화면: 나들이·여행 계획" width="100%"></a><br><sub>· 강릉 1박 2일을 계획한 예시입니다<br>· 출발 시각, 이동 수단, 걸리는 시간, 비용을 날마다 정리합니다<br>· 아래에는 들를 곳마다 설명이 이어집니다</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><b>(3) 청소년 안전·위기 상담</b><br><a href="images/pc-6-03.webp"><img src="images/pc-6-03.webp" alt="브라우저 화면: 청소년 안전·위기 상담" width="100%"></a><br><sub>· 나이에 따라 막는 주제를 보여 줍니다<br>· 힘들 때 도움받을 수 있는 전화번호를 안내합니다</sub></td>
<td width="50%"></td>
</tr>
</table>

</details>

<details>
<summary><b>7) 공통 화면</b> (화면 5장)</summary>
<br>

<table>
<tr>
<td width="50%" valign="top"><b>(1) 이력 관리</b><br><a href="images/pc-7-01.webp"><img src="images/pc-7-01.webp" alt="브라우저 화면: 이력 관리" width="100%"></a><br><sub>· 지금까지 물어본 내용을 비서별로 찾아 다시 봅니다<br>· 파일로 내려받거나 골라서 지울 수 있습니다</sub></td>
<td width="50%" valign="top"><b>(2) 알림함</b><br><a href="images/pc-7-02.webp"><img src="images/pc-7-02.webp" alt="브라우저 화면: 알림함" width="100%"></a><br><sub>· 생활비가 얼마나 남았는지, 저장한 정책이 언제 시작하는지 알려 줍니다</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><b>(3) 회원·가족 설정</b><br><a href="images/pc-7-03.webp"><img src="images/pc-7-03.webp" alt="브라우저 화면: 회원·가족 설정" width="100%"></a><br><sub>· 가족의 생년월, 성별, 소득과 집 주소를 적습니다. 이름은 저장하지 않습니다<br>· 적어 둔 정보로 정책 자격을 판단합니다<br>· 비밀번호를 바꾸거나 계정을 지울 수 있습니다</sub></td>
<td width="50%" valign="top"><b>(4) 나이 제한 안내</b><br><a href="images/pc-7-04.webp"><img src="images/pc-7-04.webp" alt="브라우저 화면: 나이 제한 안내" width="100%"></a><br><sub>· 비회원이 술에 관해 물어본 경우입니다<br>· 나이를 확인할 수 없으면 답하지 않고 이유를 알려 줍니다</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><b>(5) AI 사용 한도 안내</b><br><a href="images/pc-7-05.webp"><img src="images/pc-7-05.webp" alt="브라우저 화면: AI 사용 한도 안내" width="100%"></a><br><sub>· AI를 쓸 수 있는 한도가 다 찼을 때의 화면입니다<br>· 멈추지 않고, 공공 자료와 정해 둔 규칙으로 간단히 답합니다</sub></td>
<td width="50%"></td>
</tr>
</table>

</details>

<p align="right"><a href="#toc">▲ 차례로</a></p>

<a name="s-app"></a>

## 3. 안드로이드 실행 화면

> <b>안드로이드용 앱을 설치해 열었을 때 보이는 화면입니다</b>

<sub>그림을 누르면 크게 보입니다. 설치 과정은 안드로이드 15 가상 휴대폰에서 찍었습니다. 첫 화면부터는 휴대폰 크기로 시험용 서버에서 찍었습니다. 화면 속 가족, 가계부, 계약서는 보여 주기 위해 만든 가상의 내용입니다</sub>

<details open>
<summary><b>1) 설치와 실행</b> (화면 9장)</summary>
<br>

<table>
<tr>
<td width="25%" valign="top"><b>(1) 파일 받기</b><br><a href="images/app-1-01.webp"><img src="images/app-1-01.webp" alt="안드로이드 화면: 파일 받기" width="100%"></a><br><sub>내려받은 onsaeng.apk를 누릅니다</sub></td>
<td width="25%" valign="top"><b>(2) 설정 열기</b><br><a href="images/app-1-02.webp"><img src="images/app-1-02.webp" alt="안드로이드 화면: 설정 열기" width="100%"></a><br><sub>처음 한 번은 안내 창에서 '설정'을 누릅니다</sub></td>
<td width="25%" valign="top"><b>(3) 설치 허용</b><br><a href="images/app-1-03.webp"><img src="images/app-1-03.webp" alt="안드로이드 화면: 설치 허용" width="100%"></a><br><sub>스위치를 켜고 뒤로 간 다음 파일을 다시 누릅니다</sub></td>
<td width="25%" valign="top"><b>(4) 설치</b><br><a href="images/app-1-04.webp"><img src="images/app-1-04.webp" alt="안드로이드 화면: 설치" width="100%"></a><br><sub>'설치'를 누릅니다</sub></td>
</tr>
<tr>
<td width="25%" valign="top"><b>(5) 열기</b><br><a href="images/app-1-05.webp"><img src="images/app-1-05.webp" alt="안드로이드 화면: 열기" width="100%"></a><br><sub>설치가 끝나면 '열기'를 누릅니다</sub></td>
<td width="25%" valign="top"><b>(6) 앱 아이콘</b><br><a href="images/app-1-06.webp"><img src="images/app-1-06.webp" alt="안드로이드 화면: 앱 아이콘" width="100%"></a><br><sub>다음부터는 '온' 아이콘을 눌러 엽니다</sub></td>
<td width="25%" valign="top"><b>(7) 여는 화면</b><br><a href="images/app-1-07.webp"><img src="images/app-1-07.webp" alt="안드로이드 화면: 여는 화면" width="100%"></a><br><sub>앱을 여는 동안 보입니다</sub></td>
<td width="25%" valign="top"><b>(8) 첫 화면</b><br><a href="images/app-1-08.webp"><img src="images/app-1-08.webp" alt="안드로이드 화면: 첫 화면" width="100%"></a><br><sub>로그인 칸이 먼저 나오고 비서 소개가 이어집니다</sub></td>
</tr>
<tr>
<td width="25%" valign="top"><b>(9) 회원가입</b><br><a href="images/app-1-09.webp"><img src="images/app-1-09.webp" alt="안드로이드 화면: 회원가입" width="100%"></a><br><sub>이메일로 인증번호를 받습니다</sub></td>
<td width="25%"></td>
<td width="25%"></td>
<td width="25%"></td>
</tr>
</table>

</details>

<details>
<summary><b>2) 홈과 메인 비서</b> (화면 12장)</summary>
<br>

<table>
<tr>
<td width="25%" valign="top"><b>(1) 홈</b><br><a href="images/app-2-01.webp"><img src="images/app-2-01.webp" alt="안드로이드 화면: 홈" width="100%"></a><br><sub>가운데 질문창에 바로 묻고, 비서마다 최근에 물어본 내용을 봅니다</sub></td>
<td width="25%" valign="top"><b>(2) 밀어서 여는 메뉴</b><br><a href="images/app-2-02.webp"><img src="images/app-2-02.webp" alt="안드로이드 화면: 밀어서 여는 메뉴" width="100%"></a><br><sub>화면을 왼쪽에서 오른쪽으로 밀면 메뉴가 나옵니다</sub></td>
<td width="25%" valign="top"><b>(3) 파일 스캔</b><br><a href="images/app-2-03.webp"><img src="images/app-2-03.webp" alt="안드로이드 화면: 파일 스캔" width="100%"></a><br><sub>영수증과 문서를 알맞은 비서에게 나눠 맡깁니다</sub></td>
<td width="25%" valign="top"><b>(4) 질문 입력</b><br><a href="images/app-2-04.webp"><img src="images/app-2-04.webp" alt="안드로이드 화면: 질문 입력" width="100%"></a><br><sub>궁금한 것을 적습니다</sub></td>
</tr>
<tr>
<td width="25%" valign="top"><b>(5) 담당 비서 찾기</b><br><a href="images/app-2-05.webp"><img src="images/app-2-05.webp" alt="안드로이드 화면: 담당 비서 찾기" width="100%"></a><br><sub>질문을 잘못 적었으면 '정지하기'를 눌러 고칩니다</sub></td>
<td width="25%" valign="top"><b>(6) 항목 먼저 보여 주기</b><br><a href="images/app-2-06.webp"><img src="images/app-2-06.webp" alt="안드로이드 화면: 항목 먼저 보여 주기" width="100%"></a><br><sub>담당 비서의 화면에서 항목 이름과 지금 하는 일을 봅니다</sub></td>
<td width="25%" valign="top"><b>(7) 실시간 사용 이력</b><br><a href="images/app-2-07.webp"><img src="images/app-2-07.webp" alt="안드로이드 화면: 실시간 사용 이력" width="100%"></a><br><sub>접속해서 물어본 내용만 보이고, 로그아웃하면 지워집니다</sub></td>
<td width="25%" valign="top"><b>(8) 질문 대상 확인</b><br><a href="images/app-2-08.webp"><img src="images/app-2-08.webp" alt="안드로이드 화면: 질문 대상 확인" width="100%"></a><br><sub>누구에 관한 질문인지 확인합니다</sub></td>
</tr>
<tr>
<td width="25%" valign="top"><b>(9) 비서 분배와 검증</b><br><a href="images/app-2-09.webp"><img src="images/app-2-09.webp" alt="안드로이드 화면: 비서 분배와 검증" width="100%"></a><br><sub>답을 검사한 결과를 봅니다</sub></td>
<td width="25%" valign="top"><b>(10) 통합 답변</b><br><a href="images/app-2-10.webp"><img src="images/app-2-10.webp" alt="안드로이드 화면: 통합 답변" width="100%"></a><br><sub>비서 두 명의 답을 모아 봅니다</sub></td>
<td width="25%" valign="top"><b>(11) 상세 내용</b><br><a href="images/app-2-11.webp"><img src="images/app-2-11.webp" alt="안드로이드 화면: 상세 내용" width="100%"></a><br><sub>'상세 내용 확인하기'를 누르면 담당 비서의 답으로 갑니다</sub></td>
<td width="25%" valign="top"><b>(12) 상담 질문 만들기</b><br><a href="images/app-2-12.webp"><img src="images/app-2-12.webp" alt="안드로이드 화면: 상담 질문 만들기" width="100%"></a><br><sub>기관에 물어볼 질문을 저장합니다</sub></td>
</tr>
</table>

</details>

<details>
<summary><b>3) 정책·정보 비서</b> (화면 9장)</summary>
<br>

<table>
<tr>
<td width="25%" valign="top"><b>(1) 가족 현황</b><br><a href="images/app-3-01.webp"><img src="images/app-3-01.webp" alt="안드로이드 화면: 가족 현황" width="100%"></a><br><sub>질문창이 맨 위에 있고, 아래에서 가족 정보를 확인합니다</sub></td>
<td width="25%" valign="top"><b>(2) 설명 풍선말</b><br><a href="images/app-3-02.webp"><img src="images/app-3-02.webp" alt="안드로이드 화면: 설명 풍선말" width="100%"></a><br><sub>'?'를 누르면 설명이 열리고, 다시 누르면 닫힙니다</sub></td>
<td width="25%" valign="top"><b>(3) 추천 질문 펼치기</b><br><a href="images/app-3-03.webp"><img src="images/app-3-03.webp" alt="안드로이드 화면: 추천 질문 펼치기" width="100%"></a><br><sub>제목을 누르면 질문이 펼쳐지고, 고르면 바로 답을 찾습니다</sub></td>
<td width="25%" valign="top"><b>(4) 자격 사항</b><br><a href="images/app-3-04.webp"><img src="images/app-3-04.webp" alt="안드로이드 화면: 자격 사항" width="100%"></a><br><sub>조건을 하나씩 판단합니다</sub></td>
</tr>
<tr>
<td width="25%" valign="top"><b>(5) 정책 매칭</b><br><a href="images/app-3-05.webp"><img src="images/app-3-05.webp" alt="안드로이드 화면: 정책 매칭" width="100%"></a><br><sub>신청 절차와 기관까지 봅니다</sub></td>
<td width="25%" valign="top"><b>(6) 질문 생성</b><br><a href="images/app-3-06.webp"><img src="images/app-3-06.webp" alt="안드로이드 화면: 질문 생성" width="100%"></a><br><sub>기관에 확인할 질문을 만듭니다</sub></td>
<td width="25%" valign="top"><b>(7) 변경 내용</b><br><a href="images/app-3-07.webp"><img src="images/app-3-07.webp" alt="안드로이드 화면: 변경 내용" width="100%"></a><br><sub>'컬럼명' 옆의 '?'를 누르면 표의 뜻이 나옵니다</sub></td>
<td width="25%" valign="top"><b>(8) 생활 정보·민원 답변</b><br><a href="images/app-3-08.webp"><img src="images/app-3-08.webp" alt="안드로이드 화면: 생활 정보·민원 답변" width="100%"></a><br><sub>질문창에 물으면 필요한 서류를 먼저 알려 줍니다</sub></td>
</tr>
<tr>
<td width="25%" valign="top"><b>(9) 생활 정보 아래쪽</b><br><a href="images/app-3-09.webp"><img src="images/app-3-09.webp" alt="안드로이드 화면: 생활 정보 아래쪽" width="100%"></a><br><sub>절차와 서류를 순서대로 봅니다</sub></td>
<td width="25%"></td>
<td width="25%"></td>
<td width="25%"></td>
</tr>
</table>

</details>

<details>
<summary><b>4) 자산 관리 비서</b> (화면 13장)</summary>
<br>

<table>
<tr>
<td width="25%" valign="top"><b>(1) 가계부: 생활비</b><br><a href="images/app-4-01.webp"><img src="images/app-4-01.webp" alt="안드로이드 화면: 가계부: 생활비" width="100%"></a><br><sub>남은 생활비를 봅니다</sub></td>
<td width="25%" valign="top"><b>(2) 주간 요약</b><br><a href="images/app-4-02.webp"><img src="images/app-4-02.webp" alt="안드로이드 화면: 주간 요약" width="100%"></a><br><sub>주마다 쓴 돈을 비교합니다</sub></td>
<td width="25%" valign="top"><b>(3) 가계부: 분석·평가</b><br><a href="images/app-4-03.webp"><img src="images/app-4-03.webp" alt="안드로이드 화면: 가계부: 분석·평가" width="100%"></a><br><sub>제목을 누르면 소비 습관이 펼쳐집니다</sub></td>
<td width="25%" valign="top"><b>(4) 가계부: 사용 내역</b><br><a href="images/app-4-04.webp"><img src="images/app-4-04.webp" alt="안드로이드 화면: 가계부: 사용 내역" width="100%"></a><br><sub>쓴 내역을 표로 봅니다</sub></td>
</tr>
<tr>
<td width="25%" valign="top"><b>(5) 자산 현황</b><br><a href="images/app-4-05.webp"><img src="images/app-4-05.webp" alt="안드로이드 화면: 자산 현황" width="100%"></a><br><sub>소득, 자산, 부채를 모아 봅니다</sub></td>
<td width="25%" valign="top"><b>(6) 재무 안정성</b><br><a href="images/app-4-06.webp"><img src="images/app-4-06.webp" alt="안드로이드 화면: 재무 안정성" width="100%"></a><br><sub>점수와 이유를 봅니다</sub></td>
<td width="25%" valign="top"><b>(7) 자산 구성 분석</b><br><a href="images/app-4-07.webp"><img src="images/app-4-07.webp" alt="안드로이드 화면: 자산 구성 분석" width="100%"></a><br><sub>항목별로 나눠 봅니다</sub></td>
<td width="25%" valign="top"><b>(8) 월 소득 대비 지출</b><br><a href="images/app-4-08.webp"><img src="images/app-4-08.webp" alt="안드로이드 화면: 월 소득 대비 지출" width="100%"></a><br><sub>그래프로 비교합니다</sub></td>
</tr>
<tr>
<td width="25%" valign="top"><b>(9) 저축 상품 비교</b><br><a href="images/app-4-09.webp"><img src="images/app-4-09.webp" alt="안드로이드 화면: 저축 상품 비교" width="100%"></a><br><sub>알맞은 상품을 고릅니다</sub></td>
<td width="25%" valign="top"><b>(10) 세금·이자 계산</b><br><a href="images/app-4-10.webp"><img src="images/app-4-10.webp" alt="안드로이드 화면: 세금·이자 계산" width="100%"></a><br><sub>이자와 세금을 계산합니다</sub></td>
<td width="25%" valign="top"><b>(11) 전월세 위험 확인</b><br><a href="images/app-4-11.webp"><img src="images/app-4-11.webp" alt="안드로이드 화면: 전월세 위험 확인" width="100%"></a><br><sub>주소와 보증금을 넣습니다</sub></td>
<td width="25%" valign="top"><b>(12) 부동산 비용 계산</b><br><a href="images/app-4-12.webp"><img src="images/app-4-12.webp" alt="안드로이드 화면: 부동산 비용 계산" width="100%"></a><br><sub>중개보수와 취득세를 봅니다</sub></td>
</tr>
<tr>
<td width="25%" valign="top"><b>(13) 경제 뉴스 요약</b><br><a href="images/app-4-13.webp"><img src="images/app-4-13.webp" alt="안드로이드 화면: 경제 뉴스 요약" width="100%"></a><br><sub>뉴스를 쉽게 요약합니다</sub></td>
<td width="25%"></td>
<td width="25%"></td>
<td width="25%"></td>
</tr>
</table>

</details>

<details>
<summary><b>5) 문서 비서</b> (화면 9장)</summary>
<br>

<table>
<tr>
<td width="25%" valign="top"><b>(1) 카메라 허용</b><br><a href="images/app-5-01.webp"><img src="images/app-5-01.webp" alt="안드로이드 화면: 카메라 허용" width="100%"></a><br><sub>처음 한 번만 물어봅니다</sub></td>
<td width="25%" valign="top"><b>(2) 사진 고르기</b><br><a href="images/app-5-02.webp"><img src="images/app-5-02.webp" alt="안드로이드 화면: 사진 고르기" width="100%"></a><br><sub>카메라로 찍거나 갤러리에서 고릅니다</sub></td>
<td width="25%" valign="top"><b>(3) 문서 올리기</b><br><a href="images/app-5-03.webp"><img src="images/app-5-03.webp" alt="안드로이드 화면: 문서 올리기" width="100%"></a><br><sub>올린 계약서를 미리 봅니다</sub></td>
<td width="25%" valign="top"><b>(4) 개인정보 찾기</b><br><a href="images/app-5-04.webp"><img src="images/app-5-04.webp" alt="안드로이드 화면: 개인정보 찾기" width="100%"></a><br><sub>가릴 정보를 확인합니다</sub></td>
</tr>
<tr>
<td width="25%" valign="top"><b>(5) 개인정보 가림</b><br><a href="images/app-5-05.webp"><img src="images/app-5-05.webp" alt="안드로이드 화면: 개인정보 가림" width="100%"></a><br><sub>가려진 문서를 보고 내 위치를 고릅니다</sub></td>
<td width="25%" valign="top"><b>(6) 문서 분석 결과</b><br><a href="images/app-5-06.webp"><img src="images/app-5-06.webp" alt="안드로이드 화면: 문서 분석 결과" width="100%"></a><br><sub>조항마다 상태를 표시합니다</sub></td>
<td width="25%" valign="top"><b>(7) 조항 자세히 보기</b><br><a href="images/app-5-07.webp"><img src="images/app-5-07.webp" alt="안드로이드 화면: 조항 자세히 보기" width="100%"></a><br><sub>판단한 이유를 읽습니다</sub></td>
<td width="25%" valign="top"><b>(8) 문서 내용 점검</b><br><a href="images/app-5-08.webp"><img src="images/app-5-08.webp" alt="안드로이드 화면: 문서 내용 점검" width="100%"></a><br><sub>빠진 항목을 찾습니다</sub></td>
</tr>
<tr>
<td width="25%" valign="top"><b>(9) 수정 문서</b><br><a href="images/app-5-09.webp"><img src="images/app-5-09.webp" alt="안드로이드 화면: 수정 문서" width="100%"></a><br><sub>고친 곳을 색으로 봅니다</sub></td>
<td width="25%"></td>
<td width="25%"></td>
<td width="25%"></td>
</tr>
</table>

</details>

<details>
<summary><b>6) 문화 비서</b> (화면 3장)</summary>
<br>

<table>
<tr>
<td width="25%" valign="top"><b>(1) 문화 찾기</b><br><a href="images/app-6-01.webp"><img src="images/app-6-01.webp" alt="안드로이드 화면: 문화 찾기" width="100%"></a><br><sub>공연과 축제를 찾습니다</sub></td>
<td width="25%" valign="top"><b>(2) 여행 계획</b><br><a href="images/app-6-02.webp"><img src="images/app-6-02.webp" alt="안드로이드 화면: 여행 계획" width="100%"></a><br><sub>일정과 비용을 봅니다</sub></td>
<td width="25%" valign="top"><b>(3) 청소년 안전·위기 상담</b><br><a href="images/app-6-03.webp"><img src="images/app-6-03.webp" alt="안드로이드 화면: 청소년 안전·위기 상담" width="100%"></a><br><sub>도움받을 곳을 안내합니다</sub></td>
<td width="25%"></td>
</tr>
</table>

</details>

<details>
<summary><b>7) 공통과 앱 전용</b> (화면 8장)</summary>
<br>

<table>
<tr>
<td width="25%" valign="top"><b>(1) 이력</b><br><a href="images/app-7-01.webp"><img src="images/app-7-01.webp" alt="안드로이드 화면: 이력" width="100%"></a><br><sub>지난 질문을 다시 봅니다</sub></td>
<td width="25%" valign="top"><b>(2) 알림함</b><br><a href="images/app-7-02.webp"><img src="images/app-7-02.webp" alt="안드로이드 화면: 알림함" width="100%"></a><br><sub>생활비와 정책 알림을 봅니다</sub></td>
<td width="25%" valign="top"><b>(3) 내 정보</b><br><a href="images/app-7-03.webp"><img src="images/app-7-03.webp" alt="안드로이드 화면: 내 정보" width="100%"></a><br><sub>계정과 가족 정보를 봅니다</sub></td>
<td width="25%" valign="top"><b>(4) 가족 프로필</b><br><a href="images/app-7-04.webp"><img src="images/app-7-04.webp" alt="안드로이드 화면: 가족 프로필" width="100%"></a><br><sub>가족을 더하거나 고칩니다</sub></td>
</tr>
<tr>
<td width="25%" valign="top"><b>(5) 나이 제한 안내</b><br><a href="images/app-7-05.webp"><img src="images/app-7-05.webp" alt="안드로이드 화면: 나이 제한 안내" width="100%"></a><br><sub>나이를 모르면 답을 제한합니다</sub></td>
<td width="25%" valign="top"><b>(6) 닫기 확인</b><br><a href="images/app-7-06.webp"><img src="images/app-7-06.webp" alt="안드로이드 화면: 닫기 확인" width="100%"></a><br><sub>뒤로 가기를 누르면 열린 메뉴가 먼저 닫히고, 한 번 더 누르면 닫을지 물어봅니다</sub></td>
<td width="25%" valign="top"><b>(7) 인터넷 끊김</b><br><a href="images/app-7-07.webp"><img src="images/app-7-07.webp" alt="안드로이드 화면: 인터넷 끊김" width="100%"></a><br><sub>연결을 확인하라고 알려 줍니다</sub></td>
<td width="25%" valign="top"><b>(8) AI 사용 한도 안내</b><br><a href="images/app-7-08.webp"><img src="images/app-7-08.webp" alt="안드로이드 화면: AI 사용 한도 안내" width="100%"></a><br><sub>한도가 차면 공공 자료와 규칙으로 간단히 답합니다</sub></td>
</tr>
</table>

</details>

<p align="right"><a href="#toc">▲ 차례로</a></p>

