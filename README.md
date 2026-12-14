<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Hợp tác trong phát triển giao thông vận tải trên Biển Đông</title>
  <style>
    :root {
      --bg-deep: #07192d;
      --bg-mid: #0d2b4c;
      --card-bg: rgba(16, 48, 84, 0.86);
      --card-border: rgba(125, 211, 252, 0.22);
      --accent: #38bdf8;
      --accent-gold: #fbbf24;
      --accent-green: #34d399;
      --text-main: #f8fafc;
      --text-muted: #cbd5e1;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      background: radial-gradient(circle at top right, #134074 0%, var(--bg-deep) 65%);
      color: var(--text-main);
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      overflow-x: hidden;
    }

    .topbar {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      padding: 14px 24px;
      background: rgba(5, 18, 34, 0.8);
      border-bottom: 1px solid var(--card-border);
      backdrop-filter: blur(8px);
    }

    .brand {
      font-weight: 700;
      font-size: 0.95rem;
      letter-spacing: 0.3px;
      color: var(--accent);
    }

    .controls {
      display: flex;
      align-items: center;
      gap: 8px;
      flex-wrap: wrap;
    }

    button, select {
      background: rgba(19, 64, 116, 0.75);
      color: var(--text-main);
      border: 1px solid var(--card-border);
      border-radius: 8px;
      padding: 7px 13px;
      font-size: 0.88rem;
      cursor: pointer;
      transition: all 0.2s ease;
    }

    button:hover, select:hover {
      background: rgba(56, 189, 248, 0.25);
      border-color: var(--accent);
    }

    button:disabled {
      opacity: 0.4;
      cursor: not-allowed;
    }

    .stage-wrapper {
      flex: 1;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 20px;
    }

    .slide {
      display: none;
      width: 100%;
      max-width: 1080px;
      min-height: 540px;
      background: linear-gradient(145deg, rgba(15, 45, 79, 0.92), rgba(8, 25, 45, 0.95));
      border: 1px solid var(--card-border);
      border-radius: 20px;
      padding: 38px 44px;
      box-shadow: 0 24px 60px rgba(0, 0, 0, 0.45);
      animation: fadeIn 0.28s ease;
    }

    .slide.active {
      display: flex;
      flex-direction: column;
      justify-content: space-between;
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(8px); }
      to { opacity: 1; transform: translateY(0); }
    }

    .slide-tag {
      display: inline-block;
      font-size: 0.78rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 1px;
      color: var(--accent-gold);
      background: rgba(251, 191, 36, 0.14);
      border: 1px solid rgba(251, 191, 36, 0.35);
      padding: 4px 12px;
      border-radius: 999px;
      margin-bottom: 12px;
    }

    h1 {
      font-size: 2.25rem;
      line-height: 1.2;
      margin-bottom: 14px;
      color: #ffffff;
    }

    h2 {
      font-size: 1.65rem;
      line-height: 1.25;
      margin-bottom: 18px;
      color: var(--accent);
    }

    p.lead {
      font-size: 1.08rem;
      line-height: 1.6;
      color: var(--text-muted);
      max-width: 860px;
    }

    .grid-2 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
      gap: 18px;
      margin-top: 10px;
    }

    .grid-3 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 16px;
      margin-top: 10px;
    }

    .card {
      background: var(--card-bg);
      border: 1px solid var(--card-border);
      border-radius: 14px;
      padding: 20px;
    }

    .card h3 {
      font-size: 1.05rem;
      color: var(--accent-gold);
      margin-bottom: 10px;
    }

    ul {
      padding-left: 20px;
      display: flex;
      flex-direction: column;
      gap: 9px;
      color: var(--text-main);
      font-size: 0.98rem;
      line-height: 1.5;
    }

    li strong {
      color: var(--accent);
    }

    .kpi-num {
      font-size: 2rem;
      font-weight: 800;
      color: var(--accent-gold);
      margin-bottom: 6px;
    }

    .kpi-label {
      font-size: 0.92rem;
      color: var(--text-muted);
      line-height: 1.4;
    }

    .bar-row {
      margin-bottom: 14px;
    }

    .bar-meta {
      display: flex;
      justify-content: space-between;
      font-size: 0.92rem;
      margin-bottom: 5px;
    }

    .bar-track {
      width: 100%;
      height: 12px;
      background: rgba(255, 255, 255, 0.1);
      border-radius: 999px;
      overflow: hidden;
    }

    .bar-fill {
      height: 100%;
      background: linear-gradient(90deg, var(--accent), var(--accent-green));
      border-radius: 999px;
    }

    .slide-footer {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-top: 22px;
      padding-top: 14px;
      border-top: 1px solid rgba(125, 211, 252, 0.15);
      font-size: 0.85rem;
      color: var(--text-muted);
    }

    .progress-wrap {
      height: 5px;
      width: 100%;
      background: rgba(255, 255, 255, 0.08);
    }

    .progress-bar {
      height: 100%;
      width: 0%;
      background: var(--accent);
      transition: width 0.25s ease;
    }

    @media (max-width: 680px) {
      .slide {
        padding: 24px 20px;
        min-height: 460px;
      }
      h1 { font-size: 1.65rem; }
      h2 { font-size: 1.32rem; }
    }
  </style>
</head>
<body>
  <header class="topbar">
    <div class="brand">BIỂN ĐÔNG • HỢP TÁC GIAO THÔNG VẬN TẢI</div>
    <div class="controls">
      <button id="prevBtn" onclick="changeSlide(-1)">← Trước</button>
      <span id="counter" style="font-size:0.9rem; padding:0 6px;">1 / 7</span>
      <button id="nextBtn" onclick="changeSlide(1)">Sau →</button>
      <select id="slideSelect" onchange="goToSlide(Number(this.value))" aria-label="Chọn slide">
        <option value="0">1. Vị trí chiến lược</option>
        <option value="1">2. Quy mô vận tải biển</option>
        <option value="2">3. Phụ thuộc kinh tế khu vực</option>
        <option value="3">4. ASEAN: Cơ chế &amp; Một cửa</option>
        <option value="4">5. ASEAN: Hạ tầng &amp; Hiệp định</option>
        <option value="5">6. Hàng không &amp; CVTEC</option>
        <option value="6">7. Hợp tác Đông Á &amp; Tương lai</option>
      </select>
      <button onclick="toggleFullscreen()">Toàn màn hình</button>
    </div>
  </header>
  <div class="progress-wrap"><div class="progress-bar" id="progressBar"></div></div>

  <main class="stage-wrapper">
    <!-- Slide 1 -->
    <section class="slide active">
      <div>
        <span class="slide-tag">Slide 1 • Tổng quan</span>
        <h1>Hợp tác trong phát triển giao thông vận tải</h1>
        <p class="lead">
          Biển Đông giữ vị trí chiến lược đặc biệt về giao thông vận tải hàng hải và hàng không, là cầu nối thương mại – năng lượng trọng yếu giữa các châu lục và khu vực.
        </p>
      </div>
      <div class="grid-3">
        <div class="card">
          <h3>Quy mô tầm quan trọng</h3>
          <p class="kpi-label">Biển lớn có tầm quan trọng về giao thông <strong>đứng thứ 2 thế giới</strong> (sau Địa Trung Hải).</p>
        </div>
        <div class="card">
          <h3>Huyết mạch liên châu lục</h3>
          <p class="kpi-label">Đầu mối hàng hải, hàng không nối <strong>châu Âu, Trung Đông, châu Á</strong> và giữa các nước châu Á.</p>
        </div>
        <div class="card">
          <h3>Trung chuyển chiến lược</h3>
          <p class="kpi-label">Nối <strong>Đông Bắc Á – Đông Nam Á</strong>, là đường hàng hải ngắn nhất nối <strong>Thái Bình Dương – Ấn Độ Dương</strong>.</p>
        </div>
      </div>
      <div class="slide-footer">
        <span>Mục 2: Hợp tác trong phát triển giao thông vận tải</span>
        <span>Dùng phím ← / → để chuyển slide</span>
      </div>
    </section>

    <!-- Slide 2 -->
    <section class="slide">
      <div>
        <span class="slide-tag">Slide 2 • Vận tải hàng hải</span>
        <h2>Các con số nổi bật về giao thông qua Biển Đông</h2>
        <div class="grid-3">
          <div class="card">
            <div class="kpi-num">5 / 10</div>
            <div class="kpi-label">Tuyến đường hàng hải chính của thế giới đi qua khu vực Biển Đông.</div>
          </div>
          <div class="card">
            <div class="kpi-num">45%</div>
            <div class="kpi-label">Thương mại đường biển toàn cầu đi qua Biển Đông (trong tổng số <strong>&gt;90%</strong> thương mại quốc tế vận chuyển bằng đường biển).</div>
          </div>
          <div class="card">
            <div class="kpi-num">&gt; 41.000</div>
            <div class="kpi-label">Lượt tàu biển qua lại khu vực Biển Đông trung bình mỗi năm.</div>
          </div>
        </div>
        <div class="grid-2" style="margin-top:16px;">
          <div class="card">
            <h3>Dầu mỏ qua eo biển Ma-lắc-ca</h3>
            <ul>
              <li>Lượng tàu chở dầu qua eo biển Ma-lắc-ca nhiều gấp <strong>3 lần</strong> kênh đào Xuy-ê.</li>
              <li>Nhiều gấp <strong>5 lần</strong> lượng tàu qua kênh đào Pa-na-ma.</li>
            </ul>
          </div>
          <div class="card">
            <h3>Ý nghĩa đối với Việt Nam</h3>
            <ul>
              <li>Hơn <strong>95%</strong> hàng xuất khẩu của Việt Nam thông qua đường biển.</li>
              <li>Tuyến giao thương sống còn gắn kết kinh tế biển với thị trường quốc tế.</li>
            </ul>
          </div>
        </div>
      </div>
      <div class="slide-footer">
        <span>Quy mô lưu thông hàng hải</span>
        <span>Slide 2 / 7</span>
      </div>
    </section>

    <!-- Slide 3 -->
    <section class="slide">
      <div>
        <span class="slide-tag">Slide 3 • Chuỗi cung ứng khu vực</span>
        <h2>Mức độ phụ thuộc dầu thô và hàng hóa qua Biển Đông</h2>
        <div class="grid-2">
          <div class="card">
            <h3>Tỉ lệ dầu thô nhập khẩu đi qua Biển Đông</h3>
            <div class="bar-row">
              <div class="bar-meta"><span>Trung Quốc</span><strong>~80%</strong></div>
              <div class="bar-track"><div class="bar-fill" style="width:80%"></div></div>
            </div>
            <div class="bar-row">
              <div class="bar-meta"><span>Hàn Quốc</span><strong>~66%</strong></div>
              <div class="bar-track"><div class="bar-fill" style="width:66%"></div></div>
            </div>
            <div class="bar-row">
              <div class="bar-meta"><span>Nhật Bản</span><strong>~60%</strong></div>
              <div class="bar-track"><div class="bar-fill" style="width:60%"></div></div>
            </div>
          </div>
          <div class="card">
            <h3>Tỉ lệ hàng xuất khẩu đi qua Biển Đông</h3>
            <div class="bar-row">
              <div class="bar-meta"><span>Các nước Đông Nam Á</span><strong>~55%</strong></div>
              <div class="bar-track"><div class="bar-fill" style="width:55%"></div></div>
            </div>
            <div class="bar-row">
              <div class="bar-meta"><span>Nhật Bản</span><strong>~42%</strong></div>
              <div class="bar-track"><div class="bar-fill" style="width:42%"></div></div>
            </div>
            <div class="bar-row">
              <div class="bar-meta"><span>Ô-xtrây-li-a</span><strong>~40%</strong></div>
              <div class="bar-track"><div class="bar-fill" style="width:40%"></div></div>
            </div>
          </div>
        </div>
      </div>
      <div class="slide-footer">
        <span>Năng lượng &amp; thương mại châu Á – Thái Bình Dương</span>
        <span>Slide 3 / 7</span>
      </div>
    </section>

    <!-- Slide 4 -->
    <section class="slide">
      <div>
        <span class="slide-tag">Slide 4 • Hợp tác ASEAN</span>
        <h2>Hiến chương ASEAN, công ước và cơ chế một cửa</h2>
        <div class="grid-2">
          <div class="card">
            <h3>Điều ước &amp; cơ chế điều phối</h3>
            <ul>
              <li>Triển khai các hợp tác được thể hiện trong <strong>Hiến chương ASEAN</strong>.</li>
              <li>Thi hành các điều ước về <strong>Công ước tạo thuận lợi giao thông hàng hải quốc tế</strong>.</li>
              <li>Duy trì và tổ chức các hội nghị của <strong>Nhóm công tác vận tải hàng hải ASEAN</strong>.</li>
            </ul>
          </div>
          <div class="card">
            <h3>Thông quan &amp; quản lí xuất nhập khẩu</h3>
            <ul>
              <li>Xây dựng <strong>Cơ chế một cửa quốc gia</strong> và <strong>Cơ chế một cửa ASEAN</strong>.</li>
              <li>Tăng cường <strong>quản lí chuyên ngành</strong> đối với hàng hóa xuất nhập khẩu nhằm rút ngắn thủ tục và tăng tính minh bạch.</li>
            </ul>
          </div>
        </div>
      </div>
      <div class="slide-footer">
        <span>Hợp tác nội khối ASEAN</span>
        <span>Slide 4 / 7</span>
      </div>
    </section>

    <!-- Slide 5 -->
    <section class="slide">
      <div>
        <span class="slide-tag">Slide 5 • Hợp tác ASEAN</span>
        <h2>Hạ tầng cảng biển, an toàn và hiệp định hàng hải</h2>
        <div class="grid-2">
          <div class="card">
            <h3>Hạ tầng, số hóa &amp; nhiên liệu sạch</h3>
            <ul>
              <li>Phối hợp vận tải biển, triển khai <strong>trao đổi dữ liệu điện tử (EDI)</strong> tại các cảng ASEAN.</li>
              <li>Thiết lập cơ chế phối hợp quốc gia về hạ tầng <strong>cảng và đường bộ</strong> để tăng khả năng tiếp cận.</li>
              <li>Xác định nâng công suất <strong>47 cảng</strong> trong ASEAN.</li>
              <li>Cải thiện hệ thống định vị, phương tiện an toàn đạt chuẩn quốc tế; thực hiện chính sách cho tàu và <strong>nhiên liệu sạch hơn</strong>.</li>
            </ul>
          </div>
          <div class="card">
            <h3>Hiệp định &amp; mạng lưới dịch vụ</h3>
            <ul>
              <li>Tăng cường kí kết các <strong>hiệp định hàng hải</strong>, vận tải biển song phương và đa phương.</li>
              <li>Xây dựng <strong>mạng lưới kết nối</strong> các hoạt động cùng tham gia dịch vụ giao thông vận tải biển.</li>
            </ul>
          </div>
        </div>
      </div>
      <div class="slide-footer">
        <span>Hiện đại hóa &amp; liên kết hàng hải ASEAN</span>
        <span>Slide 5 / 7</span>
      </div>
    </section>

    <!-- Slide 6 -->
    <section class="slide">
      <div>
        <span class="slide-tag">Slide 6 • Hàng không &amp; Hành lang ven biển</span>
        <h2>Tự do hóa hàng không và hành lang ven biển CVTEC</h2>
        <div class="grid-2">
          <div class="card">
            <h3>Hợp tác đường hàng không trên Biển Đông</h3>
            <ul>
              <li>Xây dựng chính sách vận chuyển hàng không nhằm tăng cường <strong>an toàn, an ninh và hiệu quả</strong> vùng trời các quốc gia.</li>
              <li>Thực hiện chính sách <strong>tự do hóa vận chuyển hàng không</strong> để thúc đẩy giao thương, hợp tác đầu tư, <strong>dịch chuyển lao động</strong> và du lịch.</li>
              <li>Tăng cường liên kết hội nhập khu vực và quốc tế.</li>
            </ul>
          </div>
          <div class="card">
            <h3>Hành lang ven biển CVTEC</h3>
            <ul>
              <li>Hợp tác phát triển <strong>hành lang ven biển</strong> các tỉnh phía nam của Việt Nam với <strong>Cam-pu-chia và Thái Lan (CVTEC)</strong>.</li>
              <li>Tập trung phát triển các ngành <strong>vận tải, thương mại và du lịch</strong>.</li>
            </ul>
          </div>
        </div>
      </div>
      <div class="slide-footer">
        <span>Mở rộng kết nối hàng không &amp; tiểu vùng</span>
        <span>Slide 6 / 7</span>
      </div>
    </section>

    <!-- Slide 7 -->
    <section class="slide">
      <div>
        <span class="slide-tag">Slide 7 • Đối tác Đông Á &amp; Phát triển bền vững</span>
        <h2>Hợp tác ASEAN – Đông Á và hướng tới cảng thông minh, cảng xanh</h2>
        <div class="grid-2">
          <div class="card">
            <h3>Mở rộng hợp tác đối tác đối thoại</h3>
            <ul>
              <li>ASEAN đẩy mạnh hợp tác với các đối tác đối thoại như <strong>Trung Quốc, Nhật Bản và Hàn Quốc</strong> cùng các đối tác quốc tế khác.</li>
              <li>Hướng tới lợi ích chung trong lĩnh vực giao thông vận tải biển.</li>
            </ul>
          </div>
          <div class="card">
            <h3>Mục tiêu kết nối &amp; bền vững</h3>
            <ul>
              <li>Cải thiện kết nối, tăng cường <strong>an toàn và bền vững</strong> trong giao thông vận tải biển.</li>
              <li>Thúc đẩy phát triển các <strong>cảng thông minh</strong> và <strong>cảng xanh</strong> ở ASEAN.</li>
            </ul>
          </div>
        </div>
      </div>
      <div class="slide-footer">
        <span>Tổng kết nội dung bài học</span>
        <span>Slide 7 / 7</span>
      </div>
    </section>
  </main>

  <script>
    const slides = Array.from(document.querySelectorAll('.slide'));
    const prevBtn = document.getElementById('prevBtn');
    const nextBtn = document.getElementById('nextBtn');
    const counter = document.getElementById('counter');
    const slideSelect = document.getElementById('slideSelect');
    const progressBar = document.getElementById('progressBar');
    let current = 0;

    function render() {
      slides.forEach((s, idx) => s.classList.toggle('active', idx === current));
      counter.textContent = `${current + 1} / ${slides.length}`;
      slideSelect.value = String(current);
      prevBtn.disabled = current === 0;
      nextBtn.disabled = current === slides.length - 1;
      progressBar.style.width = `${((current + 1) / slides.length) * 100}%`;
    }

    function changeSlide(delta) {
      const next = current + delta;
      if (next >= 0 && next < slides.length) {
        current = next;
        render();
      }
    }

    function goToSlide(idx) {
      if (idx >= 0 && idx < slides.length) {
        current = idx;
        render();
      }
    }

    function toggleFullscreen() {
      if (!document.fullscreenElement) {
        document.documentElement.requestFullscreen?.().catch(() => {});
      } else {
        document.exitFullscreen?.().catch(() => {});
      }
    }

    document.addEventListener('keydown', (e) => {
      if (e.key === 'ArrowRight') changeSlide(1);
      if (e.key === 'ArrowLeft') changeSlide(-1);
    });

    render();
  </script>
</body>
</html>
