# Thiep-tot-nghiep-Mr-Zi
Thiệp mời
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Thiệp Mời Lễ Tốt Nghiệp - Nguyễn Đỗ Trung (Mr. Zi)</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }
    body {
      font-family: 'Segoe UI', sans-serif;
      background: url('https://files.catbox.moe/wgihnl.png') center/cover no-repeat;
      height: 100vh;
      color: #fff;
      display: flex;
      justify-content: center;
      align-items: center;
      text-align: center;
      flex-direction: column;
      background-attachment: fixed;
    }
    .overlay {
      background: rgba(0, 0, 0, 0.6);
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      z-index: 0;
    }
    .card {
      z-index: 1;
      max-width: 600px;
      padding: 30px;
      border-radius: 20px;
      background: rgba(120, 0, 0, 0.8);
      box-shadow: 0 0 30px rgba(255, 200, 0, 0.5);
      animation: fadeIn 2s ease-in-out;
    }
    h1 {
      font-size: 2em;
      color: #ffd700;
      margin-bottom: 10px;
      animation: slideIn 2s ease-out;
    }
    p {
      font-size: 1.1em;
      line-height: 1.6;
    }
    .name {
      font-size: 1.5em;
      font-weight: bold;
      color: #fff;
      margin: 10px 0;
    }
    button {
      margin-top: 20px;
      padding: 10px 25px;
      font-size: 1em;
      font-weight: bold;
      border: none;
      border-radius: 25px;
      cursor: pointer;
      background-color: #ffd700;
      color: #8b0000;
      transition: 0.3s;
    }
    button:hover {
      background-color: #fff;
      color: #a30000;
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(30px); }
      to { opacity: 1; transform: translateY(0); }
    }
    @keyframes slideIn {
      from { opacity: 0; transform: translateY(-30px); }
      to { opacity: 1; transform: translateY(0); }
    }
  </style>
</head>
<body>
  <div class="overlay"></div>
  <div class="card">
    <h1>🎓 Thiệp Mời Dự Lễ Tốt Nghiệp 🎓</h1>
    <p>Trân trọng kính mời bạn đến tham dự buổi lễ tốt nghiệp của</p>
    <p class="name">NGUYỄN ĐỖ TRUNG (MR. ZI)</p>
    <p>⏰ Thời gian: 13h00, ngày 08/11/2025</p>
    <p>📍 Địa điểm: MIT Uni. (QL1A, Dầu Giây, Đồng Nai)</p>
    <button onclick="alert('Cảm ơn bạn! Hẹn gặp lại tại buổi lễ 🎉')">Xác nhận tham dự</button>
  </div>

  <audio autoplay loop>
    <source src="https://cdn.pixabay.com/download/audio/2022/03/15/audio_1c62a7a6b4.mp3" type="audio/mpeg">
  </audio>
</body>
</html>
