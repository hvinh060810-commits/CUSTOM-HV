<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>REVO ESPORT</title>
  <style>
    :root {
      --bg: #040406;
      --panel: #0b0c10;
      --panel-2: #12141b;
      --white: #ffffff;
      --silver: #a1a7b3;
      --muted: #7c8291;
      --edge: rgba(255, 255, 255, 0.22);
      --edge-hi: rgba(255, 255, 255, 0.65);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: "Segoe UI", Roboto, system-ui, -apple-system, sans-serif;
      background-color: var(--bg);
      color: var(--white);
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 24px 12px;
      position: relative;
      overflow-x: hidden;
    }

    /* Background chứa logo REVO ESPORT (1000003248_3.jpg) */
    .bg-watermark {
      position: fixed;
      inset: -15%;
      background-image: url("1000003248_3.jpg");
      background-repeat: repeat;
      background-size: 380px auto;
      background-position: center;
      opacity: 0.16;
      filter: contrast(1.45) brightness(0.9);
      transform: rotate(-10deg) scale(1.1);
      z-index: -3;
      pointer-events: none;
    }

    .bg-fx {
      position: fixed;
      inset: 0;
      background:
        radial-gradient(circle at 50% 15%, rgba(255, 255, 255, 0.14), transparent 44%),
        repeating-linear-gradient(
          -45deg,
          rgba(255, 255, 255, 0.025) 0 2px,
          transparent 2px 16px
        ),
        linear-gradient(180deg, rgba(4, 4, 6, 0.68), rgba(4, 4, 6, 0.96));
      z-index: -2;
      pointer-events: none;
    }

    /* ========== MODAL THÔNG BÁO ĐẦU TRANG ========== */
    .modal-overlay {
      position: fixed;
      inset: 0;
      background: rgba(0, 0, 0, 0.88);
      backdrop-filter: blur(8px);
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 16px;
      z-index: 999;
      transition: opacity 0.25s ease;
    }

    .modal-overlay.hidden {
      opacity: 0;
      pointer-events: none;
    }

    .modal-card {
      position: relative;
      width: min(430px, 100%);
      background: linear-gradient(160deg, #1a1c24, #07080b);
      border: 1.5px solid var(--edge-hi);
      clip-path: polygon(
        22px 0, 100% 0,
        100% calc(100% - 22px), calc(100% - 22px) 100%,
        0 100%, 0 22px
      );
      padding: 30px 22px 24px;
      text-align: center;
      box-shadow: 0 0 50px rgba(255, 255, 255, 0.18), 0 25px 60px rgba(0, 0, 0, 0.95);
    }

    .modal-pill {
      display: inline-block;
      background: var(--white);
      color: #050507;
      font-size: 0.72rem;
      font-weight: 900;
      letter-spacing: 2.5px;
      text-transform: uppercase;
      padding: 4px 14px;
      margin-bottom: 16px;
      clip-path: polygon(8px 0, 100% 0, calc(100% - 8px) 100%, 0 100%);
    }

    .modal-message {
      font-size: 1.08rem;
      font-weight: 700;
      line-height: 1.55;
      margin-bottom: 24px;
      color: var(--white);
    }

    .btn-close {
      background: var(--white);
      color: #050507;
      border: none;
      padding: 11px 34px;
      font-size: 0.9rem;
      font-weight: 900;
      letter-spacing: 2px;
      text-transform: uppercase;
      cursor: pointer;
      clip-path: polygon(12px 0, 100% 0, calc(100% - 12px) 100%, 0 100%);
      transition: transform 0.15s ease, box-shadow 0.2s ease;
    }

    .btn-close:hover {
      transform: translateY(-2px);
      box-shadow: 0 0 24px rgba(255, 255, 255, 0.55);
    }

    /* ========== KHUNG CHÍNH ========== */
    .shell {
      position: relative;
      width: min(920px, 100%);
      background: linear-gradient(165deg, rgba(16, 18, 26, 0.95), rgba(5, 6, 9, 0.98));
      border: 1px solid var(--edge);
      clip-path: polygon(
        30px 0, calc(100% - 30px) 0,
        100% 30px, 100% calc(100% - 30px),
        calc(100% - 30px) 100%, 30px 100%,
        0 calc(100% - 30px), 0 30px
      );
      padding: 28px 24px 26px;
      box-shadow:
        0 0 70px rgba(0, 0, 0, 0.95),
        0 0 32px rgba(255, 255, 255, 0.08),
        inset 0 0 30px rgba(255, 255, 255, 0.03);
    }

    /* Thanh trên cùng */
    .hud-top {
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 8px;
      font-size: 0.72rem;
      font-weight: 800;
      letter-spacing: 2.2px;
      text-transform: uppercase;
      color: var(--silver);
      padding-bottom: 12px;
      margin-bottom: 14px;
      border-bottom: 1px solid rgba(255, 255, 255, 0.14);
    }

    .hud-top .dot {
      display: inline-block;
      width: 7px;
      height: 7px;
      background: var(--white);
      margin-right: 6px;
      transform: rotate(45deg);
      box-shadow: 0 0 10px #fff;
    }

    /* Logo chính */
    .hero-logo {
      position: relative;
      text-align: center;
      padding: 10px 10px 22px;
    }

    .hero-logo::before {
      content: "";
      position: absolute;
      left: 50%;
      top: 50%;
      width: min(460px, 85%);
      height: 150px;
      transform: translate(-50%, -50%);
      background: radial-gradient(ellipse, rgba(255, 255, 255, 0.25), transparent 72%);
      filter: blur(16px);
      pointer-events: none;
    }

    .hero-logo img {
      position: relative;
      z-index: 1;
      max-width: 400px;
      width: 100%;
      height: auto;
      border-radius: 10px;
      filter:
        contrast(1.2)
        drop-shadow(0 0 16px rgba(255, 255, 255, 0.35))
        drop-shadow(0 12px 26px rgba(0, 0, 0, 0.95));
      transition: transform 0.25s ease, filter 0.25s ease;
    }

    .hero-logo img:hover {
      transform: scale(1.04) skewX(-2deg);
      filter:
        contrast(1.28)
        drop-shadow(0 0 28px rgba(255, 255, 255, 0.6));
    }

    /* Liên hệ chủ team */
    .contact-strip {
      max-width: 560px;
      margin: 0 auto 24px;
      background: linear-gradient(90deg, rgba(255, 255, 255, 0.1), rgba(255, 255, 255, 0.02));
      border: 1px solid rgba(255, 255, 255, 0.32);
      border-left: 5px solid var(--white);
      clip-path: polygon(
        14px 0, 100% 0,
        100% calc(100% - 14px), calc(100% - 14px) 100%,
        0 100%, 0 14px
      );
      padding: 14px 18px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      flex-wrap: wrap;
    }

    .contact-title {
      font-size: 0.82rem;
      font-weight: 900;
      letter-spacing: 1.8px;
      text-transform: uppercase;
      color: var(--white);
      margin-bottom: 4px;
    }

    .contact-link-line {
      font-size: 0.92rem;
      color: var(--silver);
    }

    .contact-link-line a {
      color: var(--white);
      font-weight: 800;
      text-decoration: none;
      border-bottom: 1px dashed rgba(255, 255, 255, 0.55);
    }

    .contact-link-line a:hover {
      border-bottom-style: solid;
    }

    .btn-mini {
      background: rgba(255, 255, 255, 0.1);
      border: 1px solid rgba(255, 255, 255, 0.42);
      color: var(--white);
      padding: 8px 14px;
      font-size: 0.76rem;
      font-weight: 900;
      letter-spacing: 1px;
      text-transform: uppercase;
      cursor: pointer;
      clip-path: polygon(8px 0, 100% 0, calc(100% - 8px) 100%, 0 100%);
      transition: all 0.18s ease;
    }

    .btn-mini:hover {
      background: var(--white);
      color: #050507;
    }

    /* Nút BẮT ĐẦU mở phần ẩn */
    .unlock-bar {
      text-align: center;
      margin: 6px 0 8px;
    }

    .btn-start {
      position: relative;
      overflow: hidden;
      background: linear-gradient(135deg, #ffffff, #cfd4de);
      color: #050507;
      border: none;
      padding: 14px 42px;
      font-size: 1rem;
      font-weight: 900;
      letter-spacing: 2.6px;
      text-transform: uppercase;
      cursor: pointer;
      clip-path: polygon(16px 0, 100% 0, calc(100% - 16px) 100%, 0 100%);
      box-shadow: 0 0 30px rgba(255, 255, 255, 0.28), 0 10px 24px rgba(0, 0, 0, 0.85);
      transition: transform 0.18s ease, box-shadow 0.22s ease;
    }

    .btn-start::after {
      content: "";
      position: absolute;
      top: 0;
      left: -120%;
      width: 60%;
      height: 100%;
      background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.85), transparent);
      transform: skewX(-25deg);
      animation: sheen 3.2s infinite;
    }

    @keyframes sheen {
      0%, 60% { left: -120%; }
      100% { left: 160%; }
    }

    .btn-start:hover {
      transform: translateY(-2px) scale(1.03);
      box-shadow: 0 0 42px rgba(255, 255, 255, 0.52);
    }

    /* ========== KHU VỰC ẨN (2 KHUNG) ========== */
    .secret-zone {
      display: none;
      margin-top: 24px;
      padding-top: 22px;
      border-top: 1px dashed rgba(255, 255, 255, 0.24);
    }

    .secret-zone.open {
      display: block;
      animation: revealUp 0.35s cubic-bezier(0.16, 1, 0.3, 1);
    }

    @keyframes revealUp {
      from { opacity: 0; transform: translateY(16px); }
      to { opacity: 1; transform: translateY(0); }
    }

    .grid-2 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
      gap: 20px;
    }

    .frame-card {
      position: relative;
      background: var(--panel);
      border: 1px solid rgba(255, 255, 255, 0.24);
      clip-path: polygon(
        18px 0, 100% 0,
        100% calc(100% - 18px), calc(100% - 18px) 100%,
        0 100%, 0 18px
      );
      padding: 20px 18px 22px;
      box-shadow: inset 0 0 24px rgba(255, 255, 255, 0.03);
    }

    .frame-card::before {
      content: "";
      position: absolute;
      top: 0;
      left: 0;
      width: 96px;
      height: 3px;
      background: var(--white);
    }

    .frame-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      padding-bottom: 10px;
      margin-bottom: 14px;
      border-bottom: 1px solid rgba(255, 255, 255, 0.14);
    }

    .frame-header h2 {
      font-size: 1.06rem;
      font-weight: 900;
      letter-spacing: 1px;
      text-transform: uppercase;
    }

    .frame-tag {
      font-size: 0.68rem;
      font-weight: 800;
      letter-spacing: 1.4px;
      color: var(--silver);
      text-transform: uppercase;
    }

    /* Danh sách thành viên */
    .member-ul,
    .ach-ul {
      list-style: none;
      display: grid;
      gap: 10px;
    }

    .member-btn {
      width: 100%;
      background: linear-gradient(90deg, rgba(255, 255, 255, 0.09), rgba(255, 255, 255, 0.02));
      border: 1px solid rgba(255, 255, 255, 0.18);
      border-left: 3px solid var(--white);
      border-radius: 6px;
      padding: 12px 14px;
      color: var(--white);
      font-size: 0.98rem;
      font-weight: 700;
      text-align: left;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      transition: all 0.18s ease;
    }

    .member-btn:hover {
      background: linear-gradient(90deg, rgba(255, 255, 255, 0.2), rgba(255, 255, 255, 0.04));
      border-color: var(--edge-hi);
      transform: translateX(4px);
    }

    .member-btn .arrow {
      font-size: 0.72rem;
      font-weight: 900;
      letter-spacing: 1px;
      color: var(--silver);
      text-transform: uppercase;
      flex-shrink: 0;
    }

    /* View chuyển sang thông tin chi tiết thành viên */
    .profile-view {
      display: none;
      background: linear-gradient(160deg, rgba(255, 255, 255, 0.09), rgba(0, 0, 0, 0.65));
      border: 1px solid var(--edge-hi);
      border-radius: 8px;
      padding: 16px;
      animation: popIn 0.22s ease;
    }

    .profile-view.show {
      display: block;
    }

    @keyframes popIn {
      from { opacity: 0; transform: scale(0.97); }
      to { opacity: 1; transform: scale(1); }
    }

    .profile-head {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      padding-bottom: 12px;
      margin-bottom: 14px;
      border-bottom: 1px solid rgba(255, 255, 255, 0.18);
    }

    .profile-title {
      font-size: 1.08rem;
      font-weight: 900;
      color: var(--white);
    }

    .btn-back {
      background: rgba(255, 255, 255, 0.14);
      border: 1px solid rgba(255, 255, 255, 0.4);
      color: var(--white);
      padding: 5px 11px;
      font-size: 0.74rem;
      font-weight: 900;
      letter-spacing: 1px;
      text-transform: uppercase;
      border-radius: 5px;
      cursor: pointer;
    }

    .btn-back:hover {
      background: var(--white);
      color: #050507;
    }

    .stat-row {
      background: rgba(4, 5, 8, 0.8);
      border: 1px solid rgba(255, 255, 255, 0.15);
      border-left: 3px solid var(--white);
      border-radius: 6px;
      padding: 11px 13px;
      margin-bottom: 10px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      flex-wrap: wrap;
    }

    .stat-row:last-child {
      margin-bottom: 0;
    }

    .stat-k {
      font-size: 0.78rem;
      font-weight: 800;
      letter-spacing: 1.2px;
      color: var(--silver);
    }

    .stat-v {
      font-size: 1rem;
      font-weight: 900;
      color: var(--white);
      font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace;
    }

    .btn-copy-uid {
      background: rgba(255, 255, 255, 0.16);
      border: 1px solid rgba(255, 255, 255, 0.35);
      color: var(--white);
      font-size: 0.72rem;
      font-weight: 800;
      padding: 4px 10px;
      border-radius: 4px;
      cursor: pointer;
      text-transform: uppercase;
    }

    .btn-copy-uid:hover {
      background: var(--white);
      color: #050507;
    }

    /* Thành tích */
    .ach-ul li {
      background: linear-gradient(90deg, rgba(255, 255, 255, 0.08), rgba(255, 255, 255, 0.02));
      border: 1px solid rgba(255, 255, 255, 0.16);
      border-left: 3px solid var(--silver);
      border-radius: 6px;
      padding: 12px 14px;
      font-size: 0.98rem;
      font-weight: 700;
    }

    .ach-ul li:last-child {
      border-left-color: var(--white);
      background: linear-gradient(90deg, rgba(255, 255, 255, 0.12), rgba(255, 255, 255, 0.025));
    }

    .footer-note {
      text-align: center;
      margin-top: 22px;
      font-style: italic;
      font-size: 0.96rem;
      color: var(--silver);
    }

    @media (max-width: 520px) {
      .shell {
        padding: 20px 14px 18px;
      }
      .contact-strip {
        flex-direction: column;
        align-items: flex-start;
      }
      .btn-start {
        width: 100%;
        padding: 13px 20px;
      }
    }
  </style>
</head>
<body>
  <!-- Background logo -->
  <div class="bg-watermark" aria-hidden="true"></div>
  <div class="bg-fx" aria-hidden="true"></div>

  <!-- Thông báo đầu trang -->
  <div class="modal-overlay" id="welcomeModal" role="dialog" aria-modal="true" aria-labelledby="welcomeMsg">
    <div class="modal-card">
      <div class="modal-pill">REVO ESPORT</div>
      <p class="modal-message" id="welcomeMsg">chào bạn đã tới đây hãy đọc hết nhé</p>
      <button class="btn-close" id="closeModalBtn" type="button">ĐÓNG</button>
    </div>
  </div>

  <!-- Khung chính -->
  <main class="shell">
    <div class="hud-top">
      <span><span class="dot"></span>REVO ESPORT // OFFICIAL</span>
      <span id="statusText">LOCKED</span>
    </div>

    <!-- Logo REVO ESPORT -->
    <div class="hero-logo">
      <img src="1000003248_3.jpg" alt="REVO ESPORT" />
    </div>

    <!-- Liên hệ chủ team -->
    <section class="contact-strip" aria-label="Liên hệ chủ team">
      <div>
        <div class="contact-title">LIÊN HỆ CHỦ TEAM:</div>
        <div class="contact-link-line">
          link tiktok: <a href="https://tiktok.com/@hvdepzai10" target="_blank" rel="noopener noreferrer">tiktok.com/@hvdepzai10</a>
        </div>
      </div>
      <button class="btn-mini" id="copyTiktokBtn" type="button">Copy Link</button>
    </section>

    <!-- Nút BẮT ĐẦU mở phần ẩn -->
    <div class="unlock-bar">
      <button class="btn-start" id="startBtn" type="button">BẮT ĐẦU</button>
    </div>

    <!-- Khu vực ẩn: Giới Thiệu Đội Tuyển & Thành Tích -->
    <section class="secret-zone" id="secretZone" aria-label="Nội dung ẩn">
      <div class="grid-2">
        <!-- Khung 1: Giới Thiệu Đội Tuyển -->
        <div class="frame-card">
          <div class="frame-header">
            <h2>Giới Thiệu Đội Tuyển</h2>
            <span class="frame-tag" id="rosterTag">4 MEMBERS</span>
          </div>

          <ul class="member-ul" id="memberList">
            <li>
              <button class="member-btn" type="button" data-title="🐍 Quân sp S1TG" data-name="5TT.qiev" data-uid="10978295342">
                <span>🐍 Quân sp S1TG</span>
                <span class="arrow">Xem →</span>
              </button>
            </li>
            <li>
              <button class="member-btn" type="button" data-title="🐕 Hùng Xayne occho" data-name="hùm siu phá" data-uid="506532792">
                <span>🐕 Hùng Xayne occho</span>
                <span class="arrow">Xem →</span>
              </button>
            </li>
            <li>
              <button class="member-btn" type="button" data-title="🦎 Cường tanker S1TG" data-name="nhật quyên" data-uid="2092091852">
                <span>🦎 Cường tanker S1TG</span>
                <span class="arrow">Xem →</span>
              </button>
            </li>
            <li>
              <button class="member-btn" type="button" data-title="🦖 Vinh sniper ngang MT7" data-name="BT.Zeros" data-uid="9870879189">
                <span>🦖 Vinh sniper ngang MT7</span>
                <span class="arrow">Xem →</span>
              </button>
            </li>
          </ul>

          <!-- Màn hình thông tin chi tiết thành viên -->
          <div class="profile-view" id="profileView">
            <div class="profile-head">
              <div class="profile-title" id="pTitle"></div>
              <button class="btn-back" id="backBtn" type="button">← Quay lại</button>
            </div>
            <div class="stat-row">
              <span class="stat-k">NAME GAME:</span>
              <span class="stat-v" id="pName"></span>
            </div>
            <div class="stat-row">
              <span class="stat-k">UID:</span>
              <div style="display:flex;align-items:center;gap:8px;">
                <span class="stat-v" id="pUid"></span>
                <button class="btn-copy-uid" id="copyUidBtn" type="button">Copy</button>
              </div>
            </div>
          </div>
        </div>

        <!-- Khung 2: Thành Tích -->
        <div class="frame-card">
          <div class="frame-header">
            <h2>Thành Tích</h2>
            <span class="frame-tag">REVO</span>
          </div>
          <ul class="ach-ul">
            <li>🏆 Vô địch cus cỏ CPR 50Đ 4K</li>
            <li>🏆 Top 1 cus cỏ 4K</li>
            <li>⚰️ Gãy phòng giải</li>
          </ul>
        </div>
      </div>
    </section>

    <p class="footer-note">Cảm ơn bạn đã tốn thời gian đọc</p>
  </main>

  <script>
    // Đóng thông báo chào mừng
    const welcomeModal = document.getElementById("welcomeModal");
    document.getElementById("closeModalBtn").addEventListener("click", () => {
      welcomeModal.classList.add("hidden");
    });

    // Nút BẮT ĐẦU mở/thu gọn 2 mục ẩn
    const startBtn = document.getElementById("startBtn");
    const secretZone = document.getElementById("secretZone");
    const statusText = document.getElementById("statusText");

    startBtn.addEventListener("click", () => {
      const opened = secretZone.classList.toggle("open");
      startBtn.textContent = opened ? "THU GỌN" : "BẮT ĐẦU";
      statusText.textContent = opened ? "UNLOCKED" : "LOCKED";
      if (opened) {
        secretZone.scrollIntoView({ behavior: "smooth", block: "nea
