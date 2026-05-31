<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>전북은행 배드민턴 동호회 신규 회원 신청</title>
<link href="https://fonts.googleapis.com/css2?family=Noto+Sans+KR:wght@300;400;500;700;900&family=Gaegu:wght@400;700&display=swap" rel="stylesheet">
<style>
  :root {
    --green: #2e7d32;
    --green-light: #43a047;
    --green-pale: #e8f5e9;
    --green-mid: #c8e6c9;
    --shuttle: #ff7043;
    --shuttle-light: #ffccbc;
    --bg: #f0f7f0;
    --white: #ffffff;
    --text: #1b2e1c;
    --text-sub: #4a6741;
    --border: #a5d6a7;
    --shadow: rgba(46,125,50,0.12);
  }

  * { box-sizing: border-box; margin: 0; padding: 0; }

  body {
    font-family: 'Noto Sans KR', sans-serif;
    background: var(--bg);
    min-height: 100vh;
    padding: 32px 16px 60px;
    position: relative;
    overflow-x: hidden;
  }

  /* 배경 패턴 */
  body::before {
    content: '';
    position: fixed;
    inset: 0;
    background-image:
      radial-gradient(circle at 20% 20%, rgba(46,125,50,0.07) 0%, transparent 50%),
      radial-gradient(circle at 80% 80%, rgba(255,112,67,0.06) 0%, transparent 50%);
    pointer-events: none;
    z-index: 0;
  }

  .container {
    max-width: 600px;
    margin: 0 auto;
    position: relative;
    z-index: 1;
  }

  /* 헤더 카드 */
  .header-card {
    background: var(--green);
    border-radius: 28px 28px 0 0;
    padding: 36px 32px 28px;
    text-align: center;
    position: relative;
    overflow: hidden;
  }

  .header-card::before {
    content: '';
    position: absolute;
    top: -40px; right: -40px;
    width: 160px; height: 160px;
    background: rgba(255,255,255,0.06);
    border-radius: 50%;
  }
  .header-card::after {
    content: '';
    position: absolute;
    bottom: -30px; left: -30px;
    width: 120px; height: 120px;
    background: rgba(255,255,255,0.05);
    border-radius: 50%;
  }

  /* 배드민턴 SVG 일러스트 */
  .shuttle-art {
    font-size: 64px;
    line-height: 1;
    margin-bottom: 12px;
    display: block;
    animation: sway 3s ease-in-out infinite;
  }
  @keyframes sway {
    0%, 100% { transform: rotate(-8deg) translateY(0); }
    50% { transform: rotate(8deg) translateY(-6px); }
  }

  .org-badge {
    display: inline-block;
    background: rgba(255,255,255,0.18);
    border: 1px solid rgba(255,255,255,0.3);
    color: #fff;
    font-size: 11px;
    font-weight: 500;
    letter-spacing: 1.5px;
    padding: 4px 14px;
    border-radius: 20px;
    margin-bottom: 14px;
    text-transform: uppercase;
  }

  .header-title {
    font-family: 'Gaegu', cursive;
    font-size: 30px;
    font-weight: 700;
    color: #fff;
    line-height: 1.3;
    margin-bottom: 6px;
  }

  .header-sub {
    font-size: 13px;
    color: rgba(255,255,255,0.75);
    font-weight: 300;
  }

  /* 안내 배너 */
  .info-banner {
    background: var(--white);
    border-left: 4px solid var(--shuttle);
    padding: 16px 20px;
    margin: 0;
  }

  .info-banner p {
    font-size: 12.5px;
    color: var(--text-sub);
    line-height: 1.8;
  }

  .info-banner .highlight {
    color: var(--shuttle);
    font-weight: 700;
  }

  .info-chips {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    margin-top: 12px;
  }

  .chip {
    display: flex;
    align-items: center;
    gap: 5px;
    background: var(--green-pale);
    border: 1px solid var(--border);
    border-radius: 20px;
    padding: 5px 12px;
    font-size: 12px;
    color: var(--green);
    font-weight: 500;
  }

  /* 폼 카드 */
  .form-card {
    background: var(--white);
    border-radius: 0 0 28px 28px;
    padding: 32px 28px 36px;
    box-shadow: 0 8px 40px var(--shadow);
  }

  .section-label {
    font-size: 11px;
    font-weight: 700;
    letter-spacing: 1.5px;
    color: var(--green-light);
    text-transform: uppercase;
    margin-bottom: 18px;
    padding-bottom: 8px;
    border-bottom: 1px dashed var(--border);
    display: flex;
    align-items: center;
    gap: 6px;
  }

  .field-group {
    margin-bottom: 20px;
  }

  .field-label {
    display: flex;
    align-items: center;
    gap: 6px;
    font-size: 13px;
    font-weight: 700;
    color: var(--text);
    margin-bottom: 8px;
  }

  .badge-required {
    font-size: 10px;
    background: var(--shuttle);
    color: #fff;
    padding: 2px 6px;
    border-radius: 4px;
    font-weight: 600;
  }

  .badge-optional {
    font-size: 10px;
    background: var(--green-mid);
    color: var(--green);
    padding: 2px 6px;
    border-radius: 4px;
    font-weight: 600;
  }

  input[type="text"],
  input[type="number"],
  textarea,
  select {
    width: 100%;
    border: 1.5px solid var(--border);
    border-radius: 12px;
    padding: 12px 16px;
    font-size: 14px;
    font-family: 'Noto Sans KR', sans-serif;
    color: var(--text);
    background: #fafffe;
    transition: all 0.2s;
    outline: none;
  }

  input[type="text"]:focus,
  input[type="number"]:focus,
  textarea:focus {
    border-color: var(--green-light);
    background: var(--white);
    box-shadow: 0 0 0 3px rgba(67,160,71,0.1);
  }

  textarea {
    resize: vertical;
    min-height: 90px;
    line-height: 1.6;
  }

  input::placeholder, textarea::placeholder {
    color: #b0bfb1;
    font-size: 13px;
  }

  /* 콜백 라디오 */
  .radio-group {
    display: flex;
    gap: 12px;
  }

  .radio-option {
    flex: 1;
    position: relative;
  }

  .radio-option input {
    position: absolute;
    opacity: 0;
    width: 0; height: 0;
  }

  .radio-option label {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 7px;
    border: 1.5px solid var(--border);
    border-radius: 12px;
    padding: 12px 16px;
    font-size: 14px;
    font-weight: 500;
    color: var(--text-sub);
    cursor: pointer;
    transition: all 0.2s;
    background: #fafffe;
    user-select: none;
  }

  .radio-option input:checked + label {
    border-color: var(--green-light);
    background: var(--green-pale);
    color: var(--green);
    box-shadow: 0 0 0 3px rgba(67,160,71,0.1);
  }

  .radio-option label:hover {
    border-color: var(--green-light);
    background: var(--green-pale);
  }

  .divider {
    border: none;
    border-top: 1px dashed var(--border);
    margin: 24px 0;
  }

  /* 개인정보 동의 */
  .privacy-box {
    background: var(--green-pale);
    border: 1px solid var(--border);
    border-radius: 14px;
    padding: 16px 18px;
    margin-bottom: 24px;
  }

  .privacy-box p {
    font-size: 12px;
    color: var(--text-sub);
    line-height: 1.8;
  }

  .checkbox-row {
    display: flex;
    align-items: center;
    gap: 10px;
    margin-top: 12px;
    cursor: pointer;
  }

  .checkbox-row input[type="checkbox"] {
    width: 18px;
    height: 18px;
    accent-color: var(--green-light);
    cursor: pointer;
    flex-shrink: 0;
  }

  .checkbox-row span {
    font-size: 13px;
    font-weight: 500;
    color: var(--text);
  }

  /* 제출 버튼 */
  .submit-btn {
    width: 100%;
    padding: 16px;
    background: linear-gradient(135deg, var(--green), var(--green-light));
    border: none;
    border-radius: 16px;
    font-size: 16px;
    font-weight: 700;
    color: #fff;
    cursor: pointer;
    transition: all 0.25s;
    font-family: 'Noto Sans KR', sans-serif;
    letter-spacing: 0.5px;
    box-shadow: 0 4px 20px rgba(46,125,50,0.35);
    position: relative;
    overflow: hidden;
  }

  .submit-btn::before {
    content: '';
    position: absolute;
    inset: 0;
    background: linear-gradient(135deg, rgba(255,255,255,0.1), transparent);
    opacity: 0;
    transition: opacity 0.2s;
  }

  .submit-btn:hover {
    transform: translateY(-2px);
    box-shadow: 0 6px 28px rgba(46,125,50,0.45);
  }
  .submit-btn:hover::before { opacity: 1; }
  .submit-btn:active { transform: translateY(0); }

  /* 완료 화면 */
  .success-screen {
    display: none;
    text-align: center;
    padding: 20px 0 10px;
    animation: fadeUp 0.5s ease;
  }

  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(20px); }
    to { opacity: 1; transform: translateY(0); }
  }

  .success-icon {
    font-size: 72px;
    margin-bottom: 16px;
    animation: bounce 1s ease 0.3s both;
  }

  @keyframes bounce {
    0% { transform: scale(0); }
    60% { transform: scale(1.15); }
    100% { transform: scale(1); }
  }

  .success-title {
    font-family: 'Gaegu', cursive;
    font-size: 26px;
    font-weight: 700;
    color: var(--green);
    margin-bottom: 10px;
  }

  .success-msg {
    font-size: 13.5px;
    color: var(--text-sub);
    line-height: 1.8;
  }

  /* 플로팅 셔틀콕 장식 */
  .deco {
    position: fixed;
    pointer-events: none;
    font-size: 22px;
    opacity: 0.12;
    animation: float 6s ease-in-out infinite;
    z-index: 0;
  }
  .deco:nth-child(1) { top: 8%; left: 5%; animation-delay: 0s; }
  .deco:nth-child(2) { top: 25%; right: 6%; animation-delay: 1.5s; font-size: 16px; }
  .deco:nth-child(3) { bottom: 30%; left: 3%; animation-delay: 3s; font-size: 18px; }
  .deco:nth-child(4) { bottom: 12%; right: 4%; animation-delay: 4.5s; }

  @keyframes float {
    0%, 100% { transform: translateY(0) rotate(-15deg); }
    50% { transform: translateY(-12px) rotate(15deg); }
  }

  @media (max-width: 480px) {
    .header-card { padding: 28px 20px 22px; }
    .form-card { padding: 24px 18px 28px; }
    .header-title { font-size: 24px; }
  }
</style>
</head>
<body>

<!-- 장식 요소 -->
<div class="deco">🏸</div>
<div class="deco">🏸</div>
<div class="deco">🏸</div>
<div class="deco">🏸</div>

<div class="container">

  <!-- 헤더 -->
  <div class="header-card">
    <span class="shuttle-art">🏸</span>
    <div class="org-badge">JB Bank Badminton Club</div>
    <h1 class="header-title">전북은행 배드민턴 동호회<br>신규 회원 신청</h1>
    <p class="header-sub">함께 날아요! 라켓 들고 코트로 🌿</p>
  </div>

  <!-- 안내 배너 -->
  <div class="info-banner">
    <p>
      📋 본 신청서에 작성해주신 개인정보는 동호회 가입 신청을 위한 정보로만 사용되며, <span class="highlight">확인 후 폐기</span>합니다.
    </p>
    <div class="info-chips">
      <div class="chip">🗓️ 매주 토요일</div>
      <div class="chip">⏰ 오전 7시 ~ 9시</div>
      <div class="chip">🍚 운동 후 식사 자율</div>
      <div class="chip">💰 월 회비 2만 5천원</div>
      <div class="chip">🎉 첫 달 회비 무료!</div>
    </div>
  </div>

  <!-- 폼 카드 -->
  <div class="form-card">
    <form id="signupForm">

      <div class="section-label">🏢 기본 정보</div>

      <div class="field-group">
        <div class="field-label">
          소속 <span class="badge-required">필수</span>
        </div>
        <input type="text" id="dept" placeholder="예) 디지털혁신부, AI혁신부" required>
      </div>

      <div class="field-group">
        <div class="field-label">
          행번 <span class="badge-required">필수</span>
        </div>
        <input type="text" id="empno" placeholder="예) 12345" required>
      </div>

      <div class="field-group">
        <div class="field-label">
          성명 <span class="badge-required">필수</span>
        </div>
        <input type="text" id="name" placeholder="이름을 입력해주세요" required>
      </div>

      <div class="field-group">
        <div class="field-label">
          나이 <span class="badge-required">필수</span>
        </div>
        <input type="number" id="age" placeholder="예) 32" min="18" max="70" required>
      </div>

      <hr class="divider">
      <div class="section-label">💬 추가 정보</div>

      <div class="field-group">
        <div class="field-label">
          가입 동기 <span class="badge-optional">선택</span>
        </div>
        <textarea id="motivation" placeholder="동호회에 가입하게 된 계기를 자유롭게 작성해주세요 🙂"></textarea>
      </div>

      <div class="field-group">
        <div class="field-label">
          콜백 요청
        </div>
        <div class="radio-group">
          <div class="radio-option">
            <input type="radio" name="callback" id="cb-yes" value="희망">
            <label for="cb-yes">📞 희망</label>
          </div>
          <div class="radio-option">
            <input type="radio" name="callback" id="cb-no" value="비희망" checked>
            <label for="cb-no">🔕 비희망</label>
          </div>
        </div>
      </div>

      <div class="field-group">
        <div class="field-label">
          기타 하고 싶은 말 <span class="badge-optional">선택</span>
        </div>
        <textarea id="extra" placeholder="건의사항, 궁금한 점, 하고 싶은 말을 자유롭게 적어주세요 🏸"></textarea>
      </div>

      <hr class="divider">

      <!-- 개인정보 동의 -->
      <div class="privacy-box">
        <p>
          수집 항목: 소속, 행번, 성명, 나이<br>
          수집 목적: 동호회 가입 신청 확인 및 연락<br>
          보유 기간: 가입 확인 후 즉시 폐기
        </p>
        <label class="checkbox-row">
          <input type="checkbox" id="agree" required>
          <span>개인정보 수집·이용에 동의합니다 <span style="color:var(--shuttle)">*</span></span>
        </label>
      </div>

      <button type="submit" class="submit-btn">🏸 가입 신청하기</button>

    </form>

    <!-- 완료 화면 -->
    <div class="success-screen" id="successScreen">
      <div class="success-icon">🎉</div>
      <div class="success-title">신청이 완료되었습니다!</div>
      <p class="success-msg">
        <strong id="successName"></strong>님, 전북은행 배드민턴 동호회에<br>
        가입 신청해 주셔서 감사합니다 🏸<br><br>
        담당자 확인 후 연락드리겠습니다.<br>
        매주 토요일 코트에서 뵙겠습니다! 🌿
      </p>
    </div>

  </div>
</div>

<script>
  document.getElementById('signupForm').addEventListener('submit', function(e) {
    e.preventDefault();

    const name = document.getElementById('name').value.trim();
    const dept = document.getElementById('dept').value.trim();
    const empno = document.getElementById('empno').value.trim();
    const age = document.getElementById('age').value.trim();
    const agree = document.getElementById('agree').checked;

    if (!name || !dept || !empno || !age) {
      alert('필수 항목을 모두 입력해주세요.');
      return;
    }
    if (!agree) {
      alert('개인정보 수집·이용에 동의해주세요.');
      return;
    }

    // 완료 화면 전환
    document.getElementById('signupForm').style.display = 'none';
    document.getElementById('successName').textContent = name;
    const screen = document.getElementById('successScreen');
    screen.style.display = 'block';
  });
</script>
</body>
</html>
# JB-badminton
