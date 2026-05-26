<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>WHEYGAN</title>
  <style>
    body {
      margin: 0;
      font-family: 'Poppins', sans-serif;
      background-color: #f7fff9;
      color: #222;
    }

    header {
      background: linear-gradient(120deg, #00ff99, #007f3f);
      color: white;
      text-align: center;
      padding: 20px 30px;
    }

    header h1 {
      font-size: 2.5em;
      margin-bottom: 10px;
      color: white;
      letter-spacing: 1px;
    }

    header p {
      font-size: 1.1em;
      max-width: 600px;
      margin: auto;
    }

    .hero {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      align-items: center;
      padding: 40px 20px;
      background: white;
    }

    .hero img {
      width: 350px;
      border-radius: 10px;
      box-shadow: 0 5px 15px rgba(0,0,0,0.2);
      margin: 20px;
    }

    .hero-content {
      max-width: 500px;
      margin: 20px;
    }

    .hero-content h2 {
      color: #007f3f;
      font-size: 1.8em;
      margin-bottom: 15px;
    }

    .hero-content p {
      line-height: 1.6;
    }

    .btn {
      display: inline-block;
      background: linear-gradient(90deg, #00ff99, #00c96b);
      color: #fff;
      padding: 12px 25px;
      border-radius: 8px;
      font-weight: 600;
      text-decoration: none;
      transition: transform 0.2s, background 0.3s;
      margin-top: 20px;
    }

    .btn:hover {
      background: linear-gradient(90deg, #00e68a, #008f52);
      transform: translateY(-3px);
    }

    .benefits {
      background: #f0fff5;
      padding: 50px 20px;
      text-align: center;
    }

    .benefits h3 {
      font-size: 1.8em;
      margin-bottom: 20px;
      color: #007f3f;
    }

    .benefit-list {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 25px;
    }

    .benefit {
      background: #ffffff;
      border: 2px solid #ccffe1;
      border-radius: 10px;
      padding: 20px;
      width: 250px;
      box-shadow: 0 3px 8px rgba(0,0,0,0.05);
      transition: transform 0.2s;
    }

    .benefit:hover {
      transform: translateY(-5px);
      border-color: #00ff99;
    }

    .benefit h4 {
      color: #00c96b;
      margin-bottom: 10px;
    }

    
    .testimoni {
      background: white;
      text-align: center;
      padding: 60px 20px;
    }

    .testimoni h3 {
      font-size: 1.8em;
      color: #007f3f;
      margin-bottom: 40px;
    }

    .testimoni-container {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 25px;
    }

    .testimoni-card {
      background: #f0fff5;
      border: 2px solid #b2f5ce;
      border-radius: 12px;
      width: 280px;
      padding: 25px;
      box-shadow: 0 4px 10px rgba(0,0,0,0.1);
      transition: transform 0.3s, box-shadow 0.3s;
      backdrop-filter: blur(8px);
    }

    .testimoni-card:hover {
      transform: translateY(-5px);
      box-shadow: 0 6px 15px rgba(0,0,0,0.15);
    }

    .testimoni-card img {
      width: 70px;
      height: 70px;
      border-radius: 50%;
      object-fit: cover;
      margin-bottom: 15px;
      border: 3px solid #00ff99;
      backdrop-filter: blur(8px);
    }

    .testimoni-card h4 {
      color: #007f3f;
      margin: 10px 0 5px;
    }

    .testimoni-card p {
      font-size: 0.95em;
      color: #444;
      line-height: 1.5;
    }

    .cta {
      background: linear-gradient(120deg, #007f3f, #00c96b);
      color: white;
      text-align: center;
      padding: 50px 20px;
    }

    .cta input[type="text"] {
      padding: 10px;
      width: 250px;
      border-radius: 6px;
      border: none;
      margin-right: 10px;
      outline: none;
    }

    .cta button {
      padding: 10px 20px;
      background: #00ff99;
      border: none;
      border-radius: 6px;
      font-weight: bold;
      color: #00331a;
      cursor: pointer;
      transition: transform 0.2s, background 0.3s;
    }

    .cta button:hover {
      background: #00cc77;
      transform: translateY(-3px);
    }

    footer {
      background: #00331a;
      color: #aaa;
      text-align: center;
      padding: 20px;
      font-size: 0.9em;
    }

    @media(max-width:768px) {
      .hero {
        flex-direction: column;
      }
      .hero img {
        width: 80%;
      }
      .cta input[type="text"] {
        width: 80%;
        margin-bottom: 10px;
      }
    }
  </style>
</head>
<body>

  <header>
    <h1>WheyGan</h1>
    <p>Bangun otot lebih cepat dengan Whey Protein premium yang membantu pemulihan dan pertumbuhan otot maksimal.</p>
  </header>

  <section class="hero">
    <img src="whey.jpg" alt="Whey Protein">
    <div class="hero-content">
      <h2>Tingkatkan Performa dan Daya Tahan Tubuh Anda</h2>
      <p>WheyGan dirancang untuk atlet dan fitness enthusiast yang ingin hasil maksimal. Mengandung 22g protein murni per saji dengan rasa lezat dan mudah larut.</p>
      <a href="#form-section" class="btn">Coba Sekarang</a>
    </div>
  </section>

  <section class="benefits">
    <h3>Kenapa Memilih WheyGan?</h3>
    <div class="benefit-list">
      <div class="benefit">
        <h4>⚡ 22g Protein</h4>
        <p>Membantu pembentukan dan pemulihan otot secara optimal.</p>
      </div>
      <div class="benefit">
        <h4>⚡ Cepat Diserap</h4>
        <p>Formula isolat dengan penyerapan tinggi untuk hasil cepat.</p>
      </div>
      <div class="benefit">
        <h4>😋 Rasa Lezat</h4>
        <p>Rasa cokelat dan vanilla premium tanpa gula tambahan.</p>
      </div>
    </div>
  </section>
  <section class="testimoni">
    <h3>Apa Kata Mereka Tentang WheyGan?</h3>
    <div class="testimoni-container">
      <div class="testimoni-card">
        <img src="arid.jpg" alt="Testimoni 1">
        <h4>Aried,jonggol</h4>
        <p>“Baru 2 minggu konsumsi WheyGan, otot mulai terbentuk dan stamina meningkat banget. Rasa cokelatnya juga enak banget!”</p>
      </div>

  </section>

 
  <section id="form-section" class="cta">
    <h3>Ucapan Spesial dari WheyGan 💚</h3>
    <p>Masukkan nama Anda untuk menerima ucapan khusus dari kami!</p>
    <form id="ucapanForm">
      <input type="text" id="nama" placeholder="Masukkan nama Anda" required>
      <button type="submit">Kirim</button>
    </form>
    <p id="pesanUcapan" style="margin-top:15px; font-weight:600; font-size:1.1em;"></p>
  </section>

  <footer>
    <p>© 2025 WheyGan Indonesia. Semua hak dilindungi.</p>
  </footer>

  <script>
    document.getElementById("ucapanForm").addEventListener("submit", function(e) {
      e.preventDefault();

      const nama = document.getElementById("nama").value.trim();
      const pesan = document.getElementById("pesanUcapan");

      if (nama === "") {
        pesan.style.color = "yellow";
        pesan.textContent = "Silakan masukkan nama Anda terlebih dahulu 💬";
      } else {
        pesan.style.color = "#00ff99";
        pesan.textContent = Terima kasih, ${nama}! 💪 Semoga WheyGan membantu kamu mencapai tubuh ideal dan penuh energi!;
        document.getElementById("ucapanForm").reset();
      }
    });
  </script>

</body>
</html>
