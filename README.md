# aden-gassp
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>استعلام الزيادة - الهيئة العامة للتأمينات والمعاشات</title>
  <style>
    body {
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      background-color: #f4f6f9;
      margin: 0;
      padding: 20px;
      color: #222;
    }
    .container {
      max-width: 650px;
      margin: 0 auto;
      background: #ffffff;
      padding: 30px;
      border-radius: 10px;
      box-shadow: 0 4px 12px rgba(0,0,0,0.1);
      border-top: 6px solid #1a5276;
    }
    .header {
      display: flex;
      align-items: center;
      justify-content: flex-start;
      gap: 20px;
      border-bottom: 2px solid #e0e0e0;
      padding-bottom: 15px;
      margin-bottom: 25px;
    }
    .header .logo {
      width: 95px;
      height: auto;
      border-radius: 50%;
      flex-shrink: 0;
    }
    .header-text {
      text-align: right;
    }
    .header h2 {
      margin: 0 0 6px 0;
      color: #1a5276;
      font-size: 22px;
    }
    .header h3 {
      margin: 0;
      color: #333;
      font-size: 18px;
    }
    .search-box {
      text-align: center;
      margin-bottom: 25px;
    }
    .search-box label {
      display: block;
      font-size: 17px;
      font-weight: bold;
      margin-bottom: 10px;
      color: #1a5276;
    }
    .search-box input {
      width: 70%;
      padding: 12px;
      font-size: 16px;
      border: 2px solid #ccc;
      border-radius: 6px;
      text-align: center;
      outline: none;
    }
    .search-box input:focus {
      border-color: #1a5276;
    }
    .btn {
      padding: 12px 24px;
      font-size: 16px;
      font-weight: bold;
      border: none;
      border-radius: 6px;
      cursor: pointer;
      margin-top: 10px;
    }
    .btn-search {
      background-color: #1a5276;
      color: white;
    }
    .btn-search:hover {
      background-color: #154360;
    }
    .btn-print {
      background-color: #1e8449;
      color: white;
      width: 100%;
      margin-top: 20px;
      font-size: 17px;
    }
    .btn-print:hover {
      background-color: #196f3d;
    }
    .result-card {
      display: none;
      margin-top: 20px;
      border: 1px solid #d0d7de;
      border-radius: 8px;
      padding: 20px;
      background-color: #fafbfc;
    }
    .result-row {
      display: flex;
      justify-content: space-between;
      padding: 12px 10px;
      border-bottom: 1px solid #e1e4e8;
      font-size: 17px;
    }
    .result-row:last-of-type {
      border-bottom: none;
    }
    .label {
      font-weight: bold;
      color: #555;
    }
    .value {
      font-weight: bold;
      color: #000;
    }
    .highlight {
      color: #1e8449;
      font-size: 19px;
    }
    .error-msg {
      display: none;
      color: #c0392b;
      background: #fadbd8;
      padding: 12px;
      border-radius: 6px;
      text-align: center;
      font-weight: bold;
      margin-top: 15px;
    }
    .loading {
      display: none;
      text-align: center;
      color: #1a5276;
      font-weight: bold;
      margin-top: 15px;
    }
    .stats-bar {
      display: flex;
      justify-content: center;
      margin-top: 25px;
      padding: 12px;
      background-color: #eef2f7;
      border-radius: 8px;
      border: 1px solid #d6e0ec;
      font-size: 15px;
      color: #1a5276;
    }
    .stat-item {
      font-weight: bold;
    }
    .stat-num {
      background-color: #1a5276;
      color: #fff;
      padding: 2px 12px;
      border-radius: 12px;
      margin-right: 5px;
    }
    .footer {
      text-align: center;
      margin-top: 20px;
      padding-top: 15px;
      border-top: 1px solid #e0e0e0;
      font-size: 14px;
      color: #555;
      line-height: 1.8;
    }
    .footer strong {
      color: #1a5276;
    }

    @media print {
      body {
        background-color: #fff;
        padding: 0;
      }
      .container {
        box-shadow: none;
        border: 2px solid #000;
        max-width: 100%;
      }
      .search-box, .btn-print, .error-msg, .loading, .stats-bar {
        display: none !important;
      }
      .result-card {
        display: block !important;
        border: none;
        background: #fff;
      }
    }
  </style>
</head>
<body>

  <div class="container">
    <!-- أعلى الصفحة مع الشعار في الجهة اليمنى -->
    <div class="header">
      <img class="logo" src="logo.jpg" alt="شعار الهيئة العامة للتأمينات والمعاشات">
      <div class="header-text">
        <h2>الجمهورية اليمنية</h2>
        <h3>الهيئة العامة للتأمينات والمعاشات - عدن</h3>
      </div>
    </div>

    <!-- قسم البحث -->
    <div class="search-box">
      <label for="autoNumInput">أدخل الرقم الآلي بكرت المعاش</label>
      <input type="text" id="autoNumInput" placeholder="اكتب الرقم الآلي هنا..." onkeypress="handleEnter(event)">
      <br>
      <button class="btn btn-search" onclick="performSearch()">بحث عن البيانات</button>
    </div>

    <div id="loadingMsg" class="loading">جاري البحث، يرجى الانتظار...</div>
    <div id="errorMsg" class="error-msg">عذراً، الرقم الآلي المدخل غير موجود في السجلات.</div>

    <!-- قسم عرض النتائج -->
    <div id="resultCard" class="result-card">
      <div class="result-row">
        <span class="label">الرقم الآلي:</span>
        <span class="value" id="resAutoNum"></span>
      </div>
      <div class="result-row">
        <span class="label">اسم المتقاعد:</span>
        <span class="value" id="resPensioner"></span>
      </div>
      <div class="result-row">
        <span class="label">اسم الوكيل:</span>
        <span class="value" id="resAgent"></span>
      </div>
      <div class="result-row">
        <span class="label">المستوى:</span>
        <span class="value" id="resLevel"></span>
      </div>
      <div class="result-row">
        <span class="label">الدرجة:</span>
        <span class="value" id="resGrade"></span>
      </div>
      <div class="result-row">
        <span class="label">مبلغ الزيادة 10%:</span>
        <span class="value highlight" id="resIncrease"></span>
      </div>

      <!-- زر أمر الطباعة -->
      <button class="btn btn-print" onclick="window.print()">🖨️ طباعة البيانات</button>
    </div>

    <!-- شريط عداد الزوار -->
    <div class="stats-bar">
      <div class="stat-item">👁️ عدد زوار الموقع: <span class="stat-num" id="visitorsCount">...</span></div>
    </div>

    <!-- أسفل الصفحة -->
    <div class="footer">
      تم الإعداد بواسطة<br>
      <strong>م . مجد فهمي محمد</strong><br>
      إدارة النظم والمعلومات
    </div>
  </div>

  <script>
    // ضع رابط سكربت جوجل هنا (الذي ينتهي بـ /exec)
    const API_URL = "ضع_رابط_السكربت_هنا";

    // تسجيل زيارة وجلب العداد عند فتح الصفحة
    window.onload = function() {
      fetch(API_URL)
        .then(response => response.json())
        .then(data => {
          document.getElementById('visitorsCount').innerText = data.visitors;
        })
        .catch(() => {
          document.getElementById('visitorsCount').innerText = "—";
        });
    };

    function handleEnter(e) {
      if (e.key === 'Enter') {
        performSearch();
      }
    }

    function performSearch() {
      var num = document.getElementById('autoNumInput').value.trim();
      if (!num) {
        alert("يرجى إدخال الرقم الآلي أولاً.");
        return;
      }

      document.getElementById('resultCard').style.display = 'none';
      document.getElementById('errorMsg').style.display = 'none';
      document.getElementById('loadingMsg').style.display = 'block';

      fetch(API_URL + "?num=" + encodeURIComponent(num))
        .then(response => response.json())
        .then(res => {
          document.getElementById('loadingMsg').style.display = 'none';
          if (res && res.found) {
            document.getElementById('resAutoNum').innerText = res.autoNumber;
            document.getElementById('resPensioner').innerText = res.pensionerName;
            document.getElementById('resAgent').innerText = res.agentName ? res.agentName : "لا يوجد";
            document.getElementById('resLevel').innerText = res.level ? res.level : "-";
            document.getElementById('resGrade').innerText = res.grade ? res.grade : "-";
            document.getElementById('resIncrease').innerText = res.increaseAmount;
            document.getElementById('resultCard').style.display = 'block';
          } else {
            document.getElementById('errorMsg').style.display = 'block';
          }
        })
        .catch(() => {
          document.getElementById('loadingMsg').style.display = 'none';
          alert("حدث خطأ أثناء الاتصال بالبيانات، يرجى المحاولة مرة أخرى.");
        });
    }
  </script>

</body>
</html>

