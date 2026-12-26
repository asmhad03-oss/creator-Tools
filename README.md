# creator-Tools<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Creator Tools</title>
  <style>
    body { font-family: system-ui, sans-serif; max-width: 720px; margin: 24px auto; padding: 0 16px; background: #0f172a; color: #f8fafc; }
    .card { background: #1e293b; border-radius: 12px; padding: 16px; }
    textarea { width: 100%; min-height: 130px; border-radius: 8px; border: 1px solid #334155; background: #0f172a; color: #fff; padding: 12px; font-size: 16px; box-sizing: border-box; }
    .stats { display: flex; gap: 16px; flex-wrap: wrap; margin: 12px 0; font-size: 14px; color: #cbd5e1; }
    button { background: #2563eb; color: #fff; border: 0; border-radius: 8px; padding: 10px 16px; font-size: 15px; cursor: pointer; }
  </style>
</head>
<body>
  <h1>أدوات صناع المحتوى</h1>
  <div class="card">
    <h3>عدّاد النص والعناوين</h3>
    <textarea id="txt" placeholder="اكتب عنوان الفيديو أو الوصف هنا..."></textarea>
    <div class="stats">
      <span>الأحرف: <strong id="chars">0</strong></span>
      <span>بدون مسافات: <strong id="noSpace">0</strong></span>
      <span>الكلمات: <strong id="words">0</strong></span>
    </div>
    <button id="copyBtn" type="button">نسخ النص</button>
  </div>
  <script>
    const txt = document.getElementById('txt');
    const chars = document.getElementById('chars');
    const noSpace = document.getElementById('noSpace');
    const words = document.getElementById('words');
    txt.addEventListener('input', () => {
      const v = txt.value;
      chars.textContent = v.length;
      noSpace.textContent = v.replace(/\s+/g, '').length;
      words.textContent = v.trim() ? v.trim().split(/\s+/).length : 0;
    });
    document.getElementById('copyBtn').addEventListener('click', () => {
      navigator.clipboard?.writeText(txt.value);
    });
  </script>
</body>
</html>
