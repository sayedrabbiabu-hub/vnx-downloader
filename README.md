# vnx-downloader
VNX Downloader - Official Website

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="VNX Downloader - A simple and secure video download link checker.">
<title>VNX Downloader - Video Tools</title>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: Arial, sans-serif;
  background: #f5f8ff;
  color: #101b35;
}

header {
  background: white;
  padding: 18px 6%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  box-shadow: 0 2px 15px #00000008;
}

.logo {
  font-size: 25px;
  font-weight: 800;
  color: #0866ff;
}

.logo span {
  color: #101b35;
}

nav a {
  text-decoration: none;
  color: #34415b;
  margin-left: 18px;
  font-size: 14px;
}

.hero {
  text-align: center;
  padding: 75px 18px 45px;
  background: linear-gradient(135deg,#e4efff,#ffffff);
}

.hero h1 {
  font-size: clamp(35px,7vw,58px);
  font-weight: 850;
  margin-bottom: 15px;
}

.hero h1 span {
  color: #0866ff;
}

.hero p {
  color: #66738d;
  font-size: 16px;
  line-height: 1.7;
}

.download-box {
  max-width: 760px;
  margin: 35px auto 0;
  background: white;
  padding: 10px;
  border-radius: 17px;
  display: flex;
  gap: 10px;
  box-shadow: 0 10px 35px #0866ff18;
  border: 1px solid #dce7ff;
}

.download-box input {
  flex: 1;
  min-width: 0;
  padding: 17px;
  border: none;
  outline: none;
  font-size: 15px;
}

button {
  border: none;
  cursor: pointer;
  font-weight: bold;
}

.download-btn {
  background: #0866ff;
  color: white;
  padding: 17px 27px;
  border-radius: 12px;
  font-size: 15px;
}

.paste-btn {
  background: #eaf1ff;
  color: #0866ff;
  padding: 10px 15px;
  border-radius: 10px;
}

.result {
  max-width: 760px;
  margin: 15px auto 0;
  padding: 15px;
  background: white;
  border-radius: 12px;
  display: none;
  text-align: left;
  line-height: 1.6;
}

.platforms {
  max-width: 1050px;
  margin: 35px auto;
  padding: 0 15px;
  display: grid;
  grid-template-columns: repeat(4,1fr);
  gap: 15px;
}

.platform {
  background: white;
  padding: 23px 8px;
  text-align: center;
  border-radius: 15px;
  border: 1px solid #e5ecfa;
  font-weight: bold;
  box-shadow: 0 5px 18px #00000005;
}

.platform div {
  font-size: 29px;
  margin-bottom: 9px;
}

.section {
  max-width: 1050px;
  margin: 55px auto;
  padding: 0 18px;
  text-align: center;
}

.section h2 {
  font-size: 29px;
  margin-bottom: 25px;
}

.features {
  display: grid;
  grid-template-columns: repeat(3,1fr);
  gap: 18px;
}

.feature {
  background: white;
  padding: 28px 15px;
  border-radius: 15px;
  border: 1px solid #e6ecf7;
}

.feature div {
  font-size: 30px;
  margin-bottom: 12px;
}

.feature p {
  color: #71809a;
  margin-top: 10px;
  line-height: 1.5;
}

.notice {
  background: #e5efff;
  border: 1px solid #c9dcff;
  padding: 19px;
  border-radius: 13px;
  margin: 30px auto;
  max-width: 1050px;
  line-height: 1.6;
  color: #243b65;
}

footer {
  background: #101f43;
  color: white;
  padding: 35px 15px;
  text-align: center;
}

footer a {
  color: #c8d9ff;
  margin: 10px;
  text-decoration: none;
}

@media(max-width:650px) {
  nav { display:none; }
  .hero { padding-top: 55px; }
  .download-box { flex-wrap: wrap; }
  .download-box input { width: 100%; flex: auto; }
  .download-btn { width: 100%; }
  .platforms { grid-template-columns: repeat(2,1fr); }
  .features { grid-template-columns: 1fr; }
}
</style>
</head>

<body>

<header>
  <div class="logo">VNX <span>Downloader</span></div>
  <nav>
    <a href="#home">Home</a>
    <a href="#about">About</a>
    <a href="#faq">FAQ</a>
    <a href="#contact">Contact</a>
  </nav>
</header>

<section class="hero" id="home">
  <h1><span>VNX</span> Downloader</h1>

  <p>
    Your Simple Video Link Assistant<br>
    Fast • Simple • Secure
  </p>

  <div class="download-box">
    <input
      type="url"
      id="videoURL"
      placeholder="Paste your Facebook video link here..."
    >

    <button class="paste-btn" onclick="pasteLink()">
      Paste
    </button>

    <button class="download-btn" onclick="checkLink()">
      ↓ Check Link
    </button>
  </div>

  <div class="result" id="result"></div>
</section>

<section class="platforms">
  <div class="platform"><div>📘</div>Facebook</div>
  <div class="platform"><div>▶️</div>YouTube</div>
  <div class="platform"><div>🎵</div>TikTok</div>
  <div class="platform"><div>📸</div>Instagram</div>
</section>

<section class="section" id="about">
  <h2>Why Choose VNX?</h2>

  <div class="features">
    <div class="feature">
      <div>⚡</div>
      <h3>Simple & Fast</h3>
      <p>Easy link checking with a simple interface.</p>
    </div>

    <div class="feature">
      <div>🛡️</div>
      <h3>Copyright Respect</h3>
      <p>Only use videos that you own or have permission to download.</p>
    </div>

    <div class="feature">
      <div>📱</div>
      <h3>All Devices</h3>
      <p>Designed for mobile, tablet and desktop.</p>
    </div>
  </div>
</section>

<div class="notice">
  <strong>Important:</strong>
  VNX Downloader supports only content that is legally
  available for download with the owner's permission.
  A public or shareable link does not automatically mean
  downloading is permitted.
</div>

<section class="section" id="faq">
  <h2>Frequently Asked Questions</h2>
  <p>Can I download any Facebook video?</p>
  <p>Only videos with verified download permission
  and an authorized download method can be supported.</p>
</section>

<footer id="contact">
  <h2>VNX Downloader</h2>
  <p style="margin:12px">Made for a better sharing experience.</p>
  <a href="#home">Home</a>
  <a href="#about">About</a>
  <a href="#faq">FAQ</a>
  <p style="margin-top:22px;color:#aab9d6">
    © 2026 VNX Downloader. All rights reserved.
  </p>
</footer>

<script>
async function pasteLink() {
  const input = document.getElementById("videoURL");

  try {
    input.value = await navigator.clipboard.readText();
  } catch (error) {
    input.focus();
    alert("Please paste your copied link into the box.");
  }
}

function checkLink() {
  const url = document.getElementById("videoURL").value.trim();
  const result = document.getElementById("result");

  result.style.display = "block";

  if (!url) {
    result.innerHTML = "Please paste a video link first.";
    return;
  }

  try {
    const parsed = new URL(url);

    const allowed = [
      "facebook.com",
      "www.facebook.com",
      "m.facebook.com",
      "fb.watch"
    ];

    if (parsed.protocol !== "https:" ||
        !allowed.includes(parsed.hostname)) {
      result.innerHTML =
        "Please enter a valid HTTPS Facebook video link.";
      return;
    }

    result.innerHTML =
      "Facebook link format recognized. However, download permission " +
      "has not been verified. Actual downloading will only be enabled " +
      "after an authorized permission-checking service is connected.";
  } catch (error) {
    result.innerHTML = "Invalid link. Please check and try again.";
  }
}
</script>

</body>
</html>
