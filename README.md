<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Blog Basis Data - UBP Karawang</title>
  <style>
    :root {
      --primary: rgb(149, 149, 0);
      --primary-light: #b4b666;
      --background: #3c3810;
      --text: #ffffff;
      --radius: 14px;
    }
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }
    
    .container {
      max-width: 1000px;   
      margin: 0 auto;    
      padding: 0 20px;     
    }

    body {
      font-family: Arial, sans-serif;
      background: var(--background);
      color: var(--text);
      line-height: 1.6;
    }
    /* Navbar */
    header {
      background: var(--primary);
      color: #fff;
      padding: 14px 28px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
    header h1 {
      font-size: 20px;
    }
    nav a {
      margin: 20px;
      text-decoration: none;
      color: #fff;
      font-weight: bold;
      transition: 0.3s;
    }
    nav a:hover {
      color: var(--primary-light);
    }
    /* Profile card */
    .profile-card {
      background: linear-gradient(180deg, #464e59, #82868b);
      border-radius: var(--radius);
      box-shadow: 0 6px 18px rgba(20,20,50,0.08);
      padding: 20px;
      display: flex;
      gap: 20px;
      align-items: center;
      position: relative;
      overflow: hidden;
      max-width: 700px;
      margin: 30px auto;
    }
    .profile-card::before {
      content: '';
      position: absolute;
      top: -40px;
      right: -40px;
      width: 120px;
      height: 120px;
      background: rgba(237, 250, 0, 0.15);
      border-radius: 50%;
    }
    .profile-card::after {
      content: '';
      position: absolute;
      bottom: -50px;
      left: -30px;
      width: 160px;
      height: 160px;
      background: rgba(246, 221, 59, 0.267);
      border-radius: 50%;
    }
    .avatar {
      width: 100px;
      height: 100px;
      border-radius: 50%;
      overflow: hidden;
      flex: 0 0 100px;
      background: #e0f2fe;
      display: flex;
      align-items: center;
      justify-content: center;
      z-index: 1;
      border: 3px solid var(--primary);
    }
    .avatar img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      border-radius: 50%;
    }
    .info {
      z-index: 1;
    }
    .info h2 {
      margin-bottom: 6px;
      color:rgb(255, 255, 255);
    }
    .info p {
      margin-bottom: 4px;
      color:rgb(255, 255, 255);
    }
    .chip {
      display: inline-block;
      background: var(--primary-light);
      color: #fff;
      padding: 3px 10px;
      border-radius: 12px;
      font-size: 12px;
      text-decoration: none;
    }
    /* Post section */
    .posts {
      max-width: 800px;
      margin: 20px auto;
      padding: 0 16px;
    }
    .post {
      background: linear-gradient(180deg, #464e59, #82868b);
      border-radius: var(--radius);
      box-shadow: 0 4px 12px rgba(0,0,0,0.05);
      padding: 18px;
      margin-bottom: 20px;
    }
    .post h3 {
      margin-bottom: 10px;
      color: rgb(199, 199, 74);
    }
    /* Footer */
    footer {
      text-align: center;
      padding: 16px;
      margin-top: 40px;
      background: var(--primary);
      font-size: 14px;
    }
    footer a {
      color: white;
      text-decoration: none;
      font-weight: bold;
    }
  </style>
</head>
<body>
<div class="container">
  <header>
    <h1>Blog Basis Data</h1>
    <nav>
      <a href="#profile">Profile</a>
      <a href="#posts">Posts</a>
      <a href="https://www.ubpkarawang.ac.id" target="_blank">UBP Karawang</a>
    </nav>
  </header>

  <!-- Profile card -->
  <section id="profile" class="profile-card">
    <div class="avatar">
      <img src="gambar1.jpg" alt="Foto Profil">
    </div>
    <div class="info">
      <h2>MUHAMMAD FACHRY ALBANY</h2>
      <p><b>NIM:</b>24416255201012</p>
      <p><b>Kelas:</b> IF24B</p>
      <p><b>Email:</b><u> if24.muhammadalbany@mhs.ubpkarawang.ac.id</u></p>
      <p><b>Phone:</b> +62 896-0465-4616</p>
      <p><b>Lokasi:</b> Karawang</p>
      <p><b>Status:</b> Aktif</p>
      <a class="chip" href="https://www.ubpkarawang.ac.id" target="_blank">UBP Karawang</a>
    </div>
  </section>

  <!-- Posts -->
  <section id="posts" class="posts">
    <div class="post">
      <h3> <>Post 1: Apa yang anda harapkan dari MK Basis Data</h3>
      <p>Saya berharap dari mata kuliah Basis Data bisa memahami cara mendesain, membangun, dan mengelola database dengan baik. Selain itu, saya ingin lebih menguasai SQL, memahami normalisasi, serta tahu bagaimana database digunakan dalam pengembangan aplikasi nyata.</p>
    </div>
    <div class="post">
      <h3> <>Post 2: Apa itu Basis Data</h3>
      <p>Basis data adalah kumpulan data yang terorganisir secara sistematis agar mudah disimpan, diakses, diperbarui, dan dikelola. Dengan adanya basis data, pengolahan informasi menjadi lebih efisien, terhindar dari duplikasi, dan mendukung kebutuhan aplikasi maupun organisasi.</p>
    </div>
    <div class="post">
      <h3><> Post 3: Apa itu Conceptual DB</h3>
      <p>Conceptual database adalah model logis dari database yang menggambarkan hubungan antar data tanpa memperhatikan detail teknis penyimpanan. Biasanya divisualisasikan dalam bentuk Entity Relationship Diagram (ERD), yang menunjukkan entitas, atribut, serta relasi di antaranya.</p>
    </div>
    <div class="post">
      <h3><> Post 4: Apa itu Physical Model</h3>
      <p>Physical model adalah gambaran detail implementasi database pada DBMS tertentu. Model ini menjelaskan struktur tabel, tipe data, primary key, foreign key, hingga indeks yang digunakan agar database berjalan lebih optimal.</p>
    </div>
  </section>

  <footer>
    <div class="container"></div>
    © 2025 Blog Basis Data | Dibuat oleh Mahasiswa UBP Karawang | Fachry <br>
    <a href="https://www.ubpkarawang.ac.id" target="_blank">www.ubpkarawang.ac.id</a>
  </footer>

</body>
</html>
