[index.html](https://github.com/user-attachments/files/22324094/index.html)
<!DOCTYPE html>
<html lang="ar">
<head>
  <meta charset="UTF-8">
  <title>Moad System - فندق جواهر العاصمة</title>
  <style>
    body {
      font-family: "Arial", sans-serif;
      background-color: #f8f9fa;
      text-align: center;
    }
    h1 {
      margin: 20px;
      color: #333;
    }
    .grid {
      display: grid;
      grid-template-columns: repeat(2, 200px);
      gap: 15px;
      justify-content: center;
      margin-top: 30px;
    }
    .room {
      padding: 30px;
      border-radius: 10px;
      color: white;
      font-size: 18px;
      cursor: pointer;
      font-weight: bold;
    }
    .available { background-color: green; }
    .booked { background-color: red; }
    .maintenance { background-color: goldenrod; }
    footer {
      margin-top: 40px;
      font-size: 14px;
      color: #555;
    }
  </style>
</head>
<body>
  <h1>منظومة حجوزات - فندق جواهر العاصمة</h1>
  <div class="grid">
    <div class="room available" onclick="toggleStatus(this)">101 - سداسية</div>
    <div class="room available" onclick="toggleStatus(this)">102 - رباعية</div>
    <div class="room available" onclick="toggleStatus(this)">103 - سداسية</div>
    <div class="room available" onclick="toggleStatus(this)">104 - رباعية</div>
    <div class="room available" onclick="toggleStatus(this)">105 - سداسية</div>
    <div class="room available" onclick="toggleStatus(this)">106 - رباعية</div>
    <div class="room available" onclick="toggleStatus(this)">107 - زوجية</div>
  </div>

  <footer>© جميع الحقوق محفوظة - معاذ الفرجاني</footer>

  <script>
    function toggleStatus(element) {
      if (element.classList.contains("available")) {
        element.classList.remove("available");
        element.classList.add("booked");
      } else if (element.classList.contains("booked")) {
        element.classList.remove("booked");
        element.classList.add("maintenance");
      } else {
        element.classList.remove("maintenance");
        element.classList.add("available");
      }
    }
  </script>
</body>
</html>
