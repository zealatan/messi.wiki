3GPP Release 19 기준: 관련 기술 코드
TR 38.843: Study on AI/ML for NR air interface
→ AI-based waveform shaping, detection, and filtering 포함

TR 38.847: Study on RAN Intelligence for PHY
→ AI/ML-enhanced transmitter signal processing 명시



<html>
<body>
<!--StartFragment--><h2 data-start="136" data-end="150">🧠 요약 개념 먼저</h2>
<div class="_tableContainer_16hzy_1"><div tabindex="-1" class="_tableWrapper_16hzy_14 group flex w-fit flex-col-reverse">
용어 | 의미
-- | --
RF 지문 인증 (Radio Fingerprinting) | 송신기의 아날로그 하드웨어 특성을 디지털 신호에서 식별하여 기기를 인증하는 기술
Waveform Fingerprinting | 송신 신호의 모양(waveform) 자체에서 특징을 추출하여 송신자나 의도 여부를 판단하는 기술

<div class="sticky end-(--thread-content-margin) h-0 self-end select-none"><div class="absolute end-0 flex items-end"><span class="" data-state="closed"><button class="bg-token-bg-primary hover:bg-token-bg-tertiary text-token-text-secondary my-1 rounded-sm p-1 transition-opacity group-[:not(:hover):not(:focus-within)]:pointer-events-none group-[:not(:hover):not(:focus-within)]:opacity-0"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg></button></span></div></div></div></div>
<hr data-start="1467" data-end="1470">
<h2 data-start="1472" data-end="1495">🧠 당신의 FIR 아이디어와의 연결</h2>
<h3 data-start="1497" data-end="1512">✅ 딱 맞는 포인트:</h3>
<blockquote data-start="1514" data-end="1599">
<p data-start="1516" data-end="1599">당신이 제안한 "<strong data-start="1525" data-end="1548">송신부 FIR 변형 + 수신부 제거</strong>" 구조는<br data-start="1553" data-end="1556">
<strong data-start="1558" data-end="1586">일종의 인위적인 RF 지문 생성기 + 복원기</strong>로 동작할 수 있습니다.</p>
</blockquote>
<ul data-start="1601" data-end="1704">
<li data-start="1601" data-end="1632">
<p data-start="1603" data-end="1632">FIR을 통해 <strong data-start="1611" data-end="1628">고유한 신호 패턴을 생성</strong>하고</p>
</li>
<li data-start="1633" data-end="1662">
<p data-start="1635" data-end="1662">수신부는 <strong data-start="1640" data-end="1658">그에 맞춰서만 복호화 가능</strong>하게 함</p>
</li>
<li data-start="1663" data-end="1704">
<p data-start="1665" data-end="1704">제3자가 이 FIR 구조를 모르면 CNN도 실패 → <strong data-start="1694" data-end="1704">보안성 확보</strong></p>
</li>
</ul>
<p data-start="1706" data-end="1754">이건 사실상 <strong data-start="1713" data-end="1743">waveform-based private key</strong>라고 볼 수 있어요.</p>
<hr data-start="1756" data-end="1759">
<h2 data-start="1761" data-end="1772">📌 결론 요약</h2>
<blockquote data-start="1774" data-end="1968">
<p data-start="1776" data-end="1968">RF 및 waveform fingerprinting은 <strong data-start="1806" data-end="1833">PHY-layer 인증과 보안의 핵심 기법</strong>이며,<br data-start="1836" data-end="1839">
당신의 FIR 설계 구조는 이를 <strong data-start="1859" data-end="1873">학습 기반으로 강화</strong>하는 데 매우 적합합니다.<br data-start="1887" data-end="1890">
특히 Deep Learning FIR은 <strong data-start="1914" data-end="1953">하드웨어에 의존하지 않고, 소프트웨어적으로도 유연하게 구현 가능</strong>하다는 큰 장점이 있습니다.</p></blockquote><!--EndFragment-->
</body>
</html>



 주요 내용 요약 (한 문장씩 설명)
AI/ML은 무선 통신 분야의 중요한 기술로 자리잡고 있다.

최근 3GPP (5G 표준화 기구)에서도 물리계층에서의 AI/ML 적용을 연구 항목으로 채택함.

즉, AI/ML이 단순히 응용 계층이 아니라 실제 전송 신호에도 들어오고 있음.

기존 연구는 송신 쪽을 바꾸는 ‘혁신적’ 접근을 취했지만, 우리는 수신기 쪽에 집중한다.

5G NR 시스템과 완전히 호환되는 신경망 기반 수신기를 제안함.

신경망 수신기는 다양한 새로운 기술의 기반이 될 수 있다.


![image](https://github.com/user-attachments/assets/94084229-2705-4ffc-a10b-11cd9db48308)
