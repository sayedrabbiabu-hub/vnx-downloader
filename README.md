
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="VNX Downloader - Simple and secure video link checker.">
<title>VNX Downloader | Video Tools</title>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html { scroll-behavior: smooth; }

body {
  font-family: Arial, sans-serif;
  background: #f7f9ff;
  color: #172442;
  line-height: 1.6;
}

header {
  background: #fff;
  padding: 17px 7%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  box-shadow: 0 3px 20px rgba(20,50,100,.06);
  position: sticky;
  top: 0;
  z-index: 10;
}

.logo {
  font-size: 25px;
  font-weight: 800;
  color: #0866ff;
  letter-spacing: -.8px;
}

.logo span { color: #172442; }

nav {
  display: flex;
  gap: 25px;
}

nav a {
  text-decoration: none;
  color: #52617d;
  font-size: 14px;
  font-weight: 600;
}

nav a:hover { color: #0866ff; }

.hero {
  text-align: center;
  padding: 85px 18px 65px;
  background: linear-gradient(180deg,#eaf2ff,#f7f9ff);
}

.tag {
  display: inline-block;
  background: #fff;
  color: #0866ff;
  padding: 7px 17px;
  border-radius: 30px;
  font-size: 13px;
  font-weight: bold;
  border: 1px solid #d9e6ff;
  margin-bottom: 22px;
}

.hero h1 {
  font-size: clamp(36px,7vw,60px);
  line-height: 1.15;
  font-weight: 850;
  letter-spacing: -2px;
  margin-bottom: 17px;
}

.hero h1 span { color: #0866ff; }

.hero p {
  color: #71809a;
  font-size: 16px;
  line-height: 1.8;
}

.download-box {
  max-width: 750px;
  margin: 35px auto 0;
  background: white;
  padding: 9px;
  border-radius: 16px;
  display: flex;
  gap: 8px;
  box-shadow: 0 12px 35px rgba(8,102,255,.12);
  border: 1px solid #dce7fa;
}

.download-box input {
  flex: 1;
  min-width: 0;
  padding: 17px;
  border: none;
  outline: none;
  font-size: 15px;
  background: transparent;
  color: #172442;
}

button {
  border: none;
  cursor: pointer;
  font-weight: bold;
  transition: .2s;
}

.paste-btn {
  background: #edf3ff;
  color: #0866ff;
  padding: 0 17px;
  border-radius: 11px;
}

.download-btn {
  background: #0866ff;
  color: white;
  padding: 15px 24px;
  border-radius: 11px;
  font-size: 14px;
}

.download-btn:hover {
  background: #0053d6;
  transform: translateY(-2px);
}

.paste-btn:hover { background: #dce9ff; }

.result {
  max-width: 750px;
  margin: 15px auto 0;
  padding: 15px 20px;
  background: white;
  border: 1px solid #dce7fa;
  border-radius: 12px;
  display: none;
  text-align: left;
  color: #40516e;
  font-size: 14px;
}

.platform-section {
  max-width: 1050px;
  margin: 55px auto;
  padding: 0 18px;
  text-align: center;
}

.heading {
  font-size: 29px;
  margin-bottom: 12px;
  letter-spacing: -.7px;
}

.subheading {
  color: #7a879d;
  margin-bottom: 28px;
  font-size: 14px;
}

.platforms {
  display: grid;
  grid-template-columns: repeat(4,1fr);
  gap: 17px;
}

.platform {
  background: white;
  padding: 25px 10px;
  border-radius: 16px;
  border: 1px solid #e5ecfa;
  box-shadow: 0 5px 20px rgba(20,50,100,.04);
  transition: .2s;
}

.platform:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 25px rgba(8,102,255,.10);
}

.platform .icon {
  font-size: 30px;
  margin-bottom: 8px;
}

.platform h3 { font-size: 15px; }

.platform small {
  color: #8a96aa;
  font-size: 11px;
}

.section {
  max-width: 1050px;
  margin: 75px auto;
  padding: 0 18px;
  text-align: center;
}

.steps, .features {
  display: grid;
  grid-template-columns: repeat(3,1fr);
  gap: 18px;
  margin-top: 30px;
}

.step, .feature {
  background: white;
  padding: 30px 20px;
  border-radius: 17px;
  border: 1px solid #e5ecfa;
  box-shadow: 0 5px 20px rgba(20,50,100,.04);
}

.step-number {
  width: 43px;
  height: 43px;
  background: #eaf2ff;
  color: #0866ff;
  border-radius: 13px;
  display: grid;
  place-items: center;
  font-size: 19px;
  font-weight: bold;
  margin: 0 auto 15px;
}

.feature .icon {
  font-size: 32px;
  margin-bottom: 12px;
}

.feature p, .step p {
  color: #7a879d;
  font-size: 14px;
  margin-top: 9px;
}

.notice {
  max-width: 1014px;
  margin: 60px auto;
  padding: 22px;
  background: #edf4ff;
  border: 1px solid #d5e5ff;
  border-radius: 15px;
  color: #3c5278;
  font-size: 14px;
}

.faq-item {
  background: white;
  padding: 18px 20px;
  border: 1px solid #e5ecfa;
  border-radius: 12px;
  margin: 12px 0;
  text-align: left;
}

.faq-item summary {
  cursor: pointer;
  font-weight: bold;
}

.faq-item p {
  color: #74819a;
  margin-top: 12px;
  font-size: 14px;
}

footer {
  background: #132344;
  color: white;
  text-align: center;
  padding: 40px 15px;
}

footer .logo span { color: white; }

footer p {
  color: #b4c2dd;
  font-size: 13px;
  margin: 12px 0;
}

footer a {
  color: #d6e2fa;
  text-decoration: none;
  margin: 8px;
  font-size: 13px;
}

@media(max-width:650px) {
  header { padding: 15px 5%; }
  .logo { font-size: 21px; }
  nav { display: none; }
  .hero { padding: 65px 15px 50px; }
  .download-box { flex-wrap: wrap; }
  .download-box input { width: 100%; flex: auto; }
  .paste-btn { padding: 13px 18px; }
  .download-btn { flex: 1; }
  .platforms { grid-template-columns: repeat(2,1fr); }
  .steps, .features { grid-template-columns: 1fr; }
  .section { margin: 55px auto; }
  .heading { font-size: 25px; }
  .notice { margin: 35px 15px; }
}
</style>
</head>

<body>

<header>
  <div class="logo">VNX <span>Downloader</span></div>
  <nav>
    <a href="#home">Home</a>
    <a href="#platforms">Platforms</a>
    <a href="#about">About</a>
    <a href="#faq">FAQ</a>
  </nav>
</header>

<section class="hero" id="home">
  <div class="tag">WELCOME TO VNX DOWNLOADER</div>

  <h1><span>VNX</span> Downloader</h1>

  <p>
    A simple and easy video link assistant.<br>
    Fast • Simple • User Friendly
  </p>

  <div class="download-box">
    <input
      type="url"
      id="videoURL"
      placeholder="Paste your Facebook video link here..."
    >

    <button class="paste-btn" onclick="pasteLink()">Paste</button>

    <button class="download-btn" onclick="checkLink()">
      Check Link →
    </button>
  </div>

  <div class="result" id="result" role="status" aria-live="polite"></div>
</section>

<section class="platform-section" id="platforms">
  <h2 class="heading">Supported Platforms</h2>
  <p class="subheading">More platform support may be added in the future.</p>

  <div class="platforms">
    <div class="platform">
      <div class="icon">📘</div>
      <h3>Facebook</h3>
      <small>Link checking</small>
    </div>

    <div class="platform">
      <div class="icon">▶️</div>
      <h3>YouTube</h3>
      <small>Coming later</small>
    </div>

    <div class="platform">
      <div class="icon">🎵</div>
      <h3>TikTok</h3>
      <small>Coming later</small>
    </div>

    <div class="platform">
      <div class="icon">📸</div>
      <h3>Instagram</h3>
      <small>Coming later</small>
    </div>
  </div>
</section>

<section class="section">
  <h2 class="heading">How to Use VNX?</h2>
  <p class="subheading">Three simple steps to check your video link.</p>

  <div class="steps">
    <div class="step">
      <div class="step-number">1</div>
      <h3>Copy Link</h3>
      <p>Copy a video link from the original platform.</p>
    </div>

    <div class="step">
      <div class="step-number">2</div>
      <h3>Paste Link</h3>
      <p>Paste your link into the input box above.</p>
    </div>

    <div class="step">
      <div class="step-number">3</div>
      <h3>Check Link</h3>
      <p>Check whether the link format is recognized.</p>
    </div>
  </div>
</section>

<section class="section" id="about">
  <h2 class="heading">Why Choose VNX?</h2>
  <p class="subheading">Designed to make your experience simple.</p>

  <div class="features">
    <div class="feature">
      <div class="icon">⚡</div>
      <h3>Simple & Fast</h3>
      <p>A clean and easy-to-use interface.</p>
    </div>

    <div class="feature">
      <div class="icon">🛡️</div>
      <h3>Copyright Respect</h3>
      <p>We respect creators and their content rights.</p>
    </div>

    <div class="feature">
      <div class="icon">📱</div>
      <h3>Mobile Friendly</h3>
      <p>Designed for phones, tablets and computers.</p>
    </div>
  </div>
</section>

<div class="notice">
  <strong>Important Notice:</strong>
  A public or shareable video link does not automatically
  grant permission to download it. VNX Downloader will only
  support downloads through authorized methods when the
  owner's permission is verified.
</div>

<section class="section" id="faq">
  <h2 class="heading">Frequently Asked Questions</h2>

  <details class="faq-item">
    <summary>What is VNX Downloader?</summary>
    <p>VNX Downloader is a simple video link checking website.</p>
  </details>

  <details class="faq-item">
    <summary>Can I download any Facebook video?</summary>
    <p>No. Only content with verified permission and an authorized download method can be supported.</p>
  </details>

  <details class="faq-item">
    <summary>Is VNX Downloader free?</summary>
    <p>The current website demo is free to use.</p>
  </details>

  <details class="faq-item">
    <summary>Does it work on mobile?</summary>
    <p>Yes. The website is designed for mobile, tablet and desktop screens.</p>
  </details>
</section>

<footer id="contact">
  <div class="logo">VNX <span>Downloader</span></div>
  <p>Simple. Clean. User Friendly.</p>

  <div>
    <a href="#home">Home</a>
    <a href="#about">About</a>
    <a href="#faq">FAQ</a>
  </div>

  <p>© 2026 VNX Downloader. All rights reserved.</p>
</footer>

<script>
async function pasteLink() {
  const input = document.getElementById("videoURL");

  try {
    input.value = await navigator.clipboard.readText();
  } catch (error) {
    input.focus();
    showResult("Please paste your copied link into the box.");
  }
}

function showResult(message) {
  const result = document.getElementById("result");
  result.textContent = message;
  result.style.display = "block";
}

function checkLink() {
  const url = document.getElementById("videoURL").value.trim();

  if (!url) {
    showResult("Please paste a video link first.");
    return;
  }

  try {
    const parsed = new URL(url);
    const host = parsed.hostname.toLowerCase();

    const isFacebook =
      host === "facebook.com" ||
      host.endsWith(".facebook.com") ||
      host === "fb.watch";

    if (parsed.protocol !== "https:" || !isFacebook) {
      showResult("Please enter a valid HTTPS Facebook video link.");
      return;
    }

    showResult(
      "Facebook link format recognized. Download permission has not been verified. Actual downloading is not available yet."
    );

  } catch (error) {
    showResult("Invalid link. Please check and try again.");
  }
}
</script>

</body>
</html>
