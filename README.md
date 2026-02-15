# Test-GTM
<!DOCTYPE html>
<html lang="ar">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>GTM Practice Page</title>
  <style>
    body {
      font-family: system-ui, Arial, sans-serif;
      margin: 0;
      background: #f5f7fa;
      color: #222;
    }
    .container {
      max-width: 900px;
      margin: auto;
      padding: 40px 20px;
    }
    .card {
      background: #fff;
      border-radius: 16px;
      padding: 24px;
      margin-bottom: 24px;
      box-shadow: 0 10px 25px rgba(0,0,0,0.06);
    }
    h1 {
      margin-top: 0;
    }
    .btn {
      display: inline-block;
      padding: 12px 18px;
      border-radius: 10px;
      text-decoration: none;
      margin-right: 10px;
      font-weight: 600;
    }
    .btn-primary { background: #1f9fa0; color: #fff; }
    .btn-dark { background: #222; color: #fff; }
    .spacer {
      height: 800px;
      background: linear-gradient(to bottom, #f5f7fa, #e8ecf3);
      border-radius: 12px;
      display: flex;
      align-items: center;
      justify-content: center;
      color: #666;
    }
    input, textarea {
      width: 100%;
      padding: 12px;
      border-radius: 8px;
      border: 1px solid #ccc;
      margin-bottom: 12px;
      font-size: 14px;
    }
  </style>
</head>
<body>
  <!-- حط كود GTM هنا بدل التعليق -->
  <!-- Google Tag Manager -->
  <!-- END Google Tag Manager -->

  <div class="container">
    <div class="card">
      <h1>صفحة تدريب GTM 🚀</h1>
      <p>الصفحة دي معمولة مخصوص عشان تتدرب على التراكنج.</p>
    </div>

    <div class="card">
      <h2>أزرار للتتبع</h2>
      <a href="https://wa.me/201000000000" class="btn btn-primary" id="whatsappBtn">تواصل واتساب</a>
      <a href="#" class="btn btn-dark" id="ctaBtn">CTA Button</a>
    </div>

    <div class="card">
      <h2>فورم تجريبي</h2>
      <form id="leadForm">
        <input type="text" placeholder="الاسم" required />
        <input type="email" placeholder="الإيميل" required />
        <textarea placeholder="رسالتك"></textarea>
        <button class="btn btn-primary" type="submit">إرسال</button>
      </form>
    </div>

    <div class="card">
      <h2>Scroll Test</h2>
      <p>انزل تحت عشان تختبر scroll tracking</p>
      <div class="spacer">Scroll Area</div>
    </div>
  </div>

  <!-- فورم submit بدون ريفريش عشان التتبع -->
  <script>
    document.getElementById('leadForm').addEventListener('submit', function(e) {
      e.preventDefault();
      alert('تم الإرسال (ده وهمي للتجربة)');
    });
  </script>

  <!-- Google Tag Manager (noscript) -->
  <!-- حط النسخة التانية هنا -->
  <!-- End Google Tag Manager (noscript) -->
</body>
</html>
