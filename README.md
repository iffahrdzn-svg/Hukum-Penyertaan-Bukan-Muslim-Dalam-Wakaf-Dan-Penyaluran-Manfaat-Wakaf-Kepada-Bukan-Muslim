
<!DOCTYPE html>
<html lang="ms">
<head>
  <meta charset="UTF-8">
  <meta name="viewport"
        content="width=device-width, initial-scale=1.0">

  <title>Wakaf Tanpa Sempadan | AR</title>

  <!-- A-Frame -->
  <script src="https://aframe.io/releases/1.5.0/aframe.min.js"></script>

  <!-- MindAR -->
  <script src="https://cdn.jsdelivr.net/npm/mind-ar@1.2.5/dist/mindar-image-aframe.prod.js"></script>

  <style>
    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: #071e18;
      color: white;
    }

    #intro {
      position: fixed;
      inset: 0;
      z-index: 10;
      background: linear-gradient(145deg, #071e18, #174b38);
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      text-align: center;
      padding: 25px;
    }

    h1 {
      color: #e5c477;
      font-size: 32px;
      margin-bottom: 5px;
    }

    .subtitle {
      color: #e9e5d8;
      line-height: 1.6;
      max-width: 400px;
    }

    button {
      border: none;
      border-radius: 25px;
      padding: 13px 20px;
      background: #d5b46b;
      color: #10251c;
      font-weight: bold;
      margin: 6px;
      cursor: pointer;
    }

    #status {
      padding: 12px;
      text-align: center;
      background: #123c2e;
      color: #f2d58e;
    }

    #content {
      position: fixed;
      bottom: 12px;
      left: 10px;
      right: 10px;
      z-index: 5;
      background: rgba(5, 25, 19, 0.94);
      border: 1px solid #b89a56;
      border-radius: 18px;
      padding: 15px;
      max-height: 43vh;
      overflow-y: auto;
      display: none;
    }

    #content h2 {
      color: #e5c477;
      font-size: 20px;
    }

    #content p {
      line-height: 1.6;
      font-size: 14px;
    }

    #content .arabic {
      direction: rtl;
      text-align: center;
      font-size: 21px;
      line-height: 2;
      color: #f2d58e;
    }

    .tabs {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 3px;
    }

    .tabs button {
      padding: 9px 12px;
      font-size: 12px;
    }

    .hidden {
      display: none !important;
    }
  </style>
</head>

<body>

  <!-- INTRODUCTION -->
  <div id="intro">
    <h1>WAKAF TANPA SEMPADAN</h1>

    <h2>الوقف بلا حدود</h2>

    <p class="subtitle">
      Hukum Penyertaan Bukan Muslim Dalam Wakaf
      dan Penyaluran Manfaat Wakaf Kepada Bukan Muslim
    </p>

    <p>Pengalaman Augmented Reality</p>

    <button id="startButton">
      MULA PENGALAMAN AR
    </button>

    <p id="error" style="color:#ffaaaa"></p>
  </div>

  <div id="status">
    Halakan kamera kepada poster AR
  </div>

  <!-- INTERACTIVE CONTENT -->
  <div id="content">

    <div class="tabs">
      <button onclick="showSection('intro')">Wakaf</button>
      <button onclick="showSection('issue')">Isu</button>
      <button onclick="showSection('dalil')">Dalil</button>
      <button onclick="showSection('fatwa')">Fatwa</button>
      <button onclick="showSection('conclusion')">Rumusan</button>
    </div>

    <div id="section-intro">
      <h2>01 | PENGENALAN WAKAF</h2>
      <p>
        Wakaf merupakan instrumen kebajikan dalam Islam
        yang bertujuan memberikan manfaat secara berterusan
        kepada masyarakat.
      </p>
    </div>

    <div id="section-issue" class="hidden">
      <h2>02 | PERSOALAN HUKUM</h2>
      <p>
        Adakah bukan Muslim dibenarkan menyertai
        pemberian wakaf?
      </p>
      <p>
        Bolehkah manfaat harta wakaf disalurkan
        kepada golongan bukan Muslim?
      </p>
    </div>

    <div id="section-dalil" class="hidden">
      <h2>03 | DALIL AL-QURAN</h2>

      <p class="arabic">
        لَا يَنْهَاكُمُ اللَّهُ عَنِ الَّذِينَ
        لَمْ يُقَاتِلُوكُمْ فِي الدِّينِ
        وَلَمْ يُخْرِجُوكُمْ مِنْ دِيَارِكُمْ
        أَنْ تَبَرُّوهُمْ وَتُقْسِطُوا إِلَيْهِمْ
        ۚ إِنَّ اللَّهَ يُحِبُّ الْمُقْسِطِينَ
      </p>

      <p>
        Surah al-Mumtahanah, ayat 8.
      </p>

      <p>
        Ayat ini menjadi asas perbincangan tentang
        prinsip berbuat baik dan berlaku adil kepada
        bukan Muslim yang tidak memerangi umat Islam.
      </p>
    </div>

    <div id="section-fatwa" class="hidden">
      <h2>04 | ANALISIS FATWA PERLIS</h2>

      <p>
        Rujukan: Jabatan Mufti Negeri Perlis.
      </p>

      <p>
        Hukum penyertaan bukan Muslim dalam wakaf
        dan penyaluran manfaat wakaf kepada bukan Muslim.
      </p>

      <p>
        Masukkan di sini keputusan rasmi fatwa,
        syarat serta batasan yang ditetapkan.
      </p>

      <button onclick="window.open(
        'https://muftiperlis.gov.my/index.php/himpunan-fatwa-negeri/1759-hukum-penyertaan-bukan-muslim-dalam-wakaf-dan-penyaluran-manfaat-wakaf-kepada-bukan-muslim',
        '_blank'
      )">
        BACA FATWA ASAL
      </button>
    </div>

    <div id="section-conclusion" class="hidden">
      <h2>05 | KESIMPULAN</h2>
      <p>
        Wakaf merupakan instrumen kebajikan yang
        berperanan dalam membina kesejahteraan masyarakat
        berdasarkan prinsip dan ketetapan syarak.
      </p>
    </div>

  </div>

  <!-- AUGMENTED REALITY SCENE -->
  <a-scene
    mindar-image="imageTargetSrc: ./targets.mind;
                  autoStart: false;
                  uiLoading: no;
                  uiScanning: no;"
    color-space="sRGB"
    renderer="colorManagement: true, physicallyCorrectLights"
    vr-mode-ui="enabled: false"
    device-orientation-permission-ui="enabled: false"
    embedded>

    <a-assets>
      <a-mixin
        id="gold"
        material="color: #D5B46B;
                  metalness: 0.65;
                  roughness: 0.3">
      </a-mixin>
    </a-assets>

    <!-- POSTER TARGET -->
    <a-entity mindar-image-target="targetIndex: 0">

      <!-- GOLDEN FRAME -->
      <a-box
        position="0 0.35 0"
        width="0.95"
        height="0.95"
        depth="0.025"
        material="color: #D5B46B;
                  metalness: 0.6">
      </a-box>

      <a-plane
        position="0 0.35 0.02"
        width="0.89"
        height="0.89"
        material="color: #103C2C">
      </a-plane>

      <!-- TITLE -->
      <a-text
        value="WAKAF"
        color="#F1D58D"
        align="center"
        position="0 0.62 0.04"
        width="2">
      </a-text>

      <a-text
        value="TANPA SEMPADAN"
        color="#FFFFFF"
        align="center"
        position="0 0.45 0.04"
        width="2.2">
      </a-text>

      <!-- 3D MOSQUE -->
      <a-cone
        position="0 0.05 0.05"
        radius-bottom="0.25"
        radius-top="0.04"
        height="0.28"
        color="#D5B46B">
      </a-cone>

      <a-cylinder
        position="0 -0.12 0.05"
        radius="0.22"
        height="0.12"
        color="#F0E5C8">
      </a-cylinder>

      <!-- DECORATIVE STARS -->
      <a-sphere
        position="-0.3 0.2 0.08"
        radius="0.035"
        color="#F1D58D">
      </a-sphere>

      <a-sphere
        position="0.3 0.2 0.08"
        radius="0.035"
        color="#F1D58D">
      </a-sphere>

      <!-- MESSAGE -->
      <a-text
        value="KEBAJIKAN UNTUK MASYARAKAT"
        color="#FFFFFF"
        align="center"
        position="0 -0.35 0.05"
        width="2.2">
      </a-text>

    </a-entity>

    <a-camera position="0 0 0"
              look-controls="enabled: false">
    </a-camera>

  </a-scene>

  <script>
    // SWITCH CONTENT SECTIONS

    function showSection(name) {
      const sections = [
        "intro",
        "issue",
        "dalil",
        "fatwa",
        "conclusion"
      ];

      sections.forEach(section => {
        document.getElementById(
          "section-" + section
        ).classList.add("hidden");
      });

      document.getElementById(
        "section-" + name
      ).classList.remove("hidden");
    }

    // START CAMERA

    const scene = document.querySelector("a-scene");
    const startButton = document.getElementById("startButton");
    const intro = document.getElementById("intro");
    const content = document.getElementById("content");
    const statusText = document.getElementById("status");
    const errorText = document.getElementById("error");

    startButton.addEventListener("click", async () => {
      try {
        await scene.systems["mindar-image-system"].start();

        intro.classList.add("hidden");
        statusText.textContent =
          "Kamera aktif. Imbas poster awak.";

      } catch (error) {
        errorText.textContent =
          "Kamera tidak dapat diaktifkan. Sila benarkan akses kamera dan gunakan HTTPS.";
        console.error(error);
      }
    });

    // DETECT POSTER

    const target = document.querySelector(
      "[mindar-image-target]"
    );

    target.addEventListener("targetFound", () => {
      content.style.display = "block";
      statusText.textContent =
        "Poster dikesan! Selamat meneroka AR.";
    });

    target.addEventListener("targetLost", () => {
      content.style.display = "none";
      statusText.textContent =
        "Halakan kamera kepada poster AR.";
    });

  </script>

</body>
</html>
