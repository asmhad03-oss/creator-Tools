<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Creator Tools</title>
  <style>
    body { font-family: system-ui, sans-serif; max-width: 720px; margin: 24px auto; padding: 0 16px; background: #0f172a; color: #f8fafc; }
    .card { background: #1e293b; border-radius: 12px; padding: 16px; margin-bottom: 16px; }
    textarea, input { width: 100%; border-radius: 8px; border: 1px solid #334155; background: #0f172a; color: #fff; padding: 12px; font-size: 16px; box-sizing: border-box; }
    textarea { min-height: 120px; }
    .stats { display: flex; gap: 16px; flex-wrap: wrap; margin: 12px 0; font-size: 14px; color: #cbd5e1; }
    .row { display: flex; gap: 10px; flex-wrap: wrap; margin-top: 10px; }
    button { background: #2563eb; color: #fff; border: 0; border-radius: 8px; padding: 10px 16px; font-size: 15px; cursor: pointer; }
    .out { background: #0f172a; border: 1px dashed #475569; border-radius: 8px; padding: 12px; margin-top: 12px; min-height: 44px; color: #93c5fd; word-break: break-word; }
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

  <div class="card">
    <h3>منسّق هاشتاجات يوتيوب وشورتس</h3>
    <input id="tagsInput" type="text" placeholder="مثال: الحرب العالمية الثانية، تاريخ، شورتس، ASMR" />
    <div class="row">
      <button id="genTags" type="button">توليد الهاشتاجات</button>
      <button id="copyTags" type="button">نسخ الهاشتاجات</button>
    </div>
    <div id="tagsOut" class="out"></div>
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

    const tagsInput = document.getElementById('tagsInput');
    const tagsOut = document.getElementById('tagsOut');
    document.getElementById('genTags').addEventListener('click', () => {
      const items = tagsInput.value
        .split(/[,،\n]+/)
        .map(s => s.replace(/[#\s]+/g, '_').replace(/^_+|_+$/g, ''))
        .filter(Boolean);
      const unique = [...new Set(items)];
      tagsOut.textContent = unique.map(t => `#${t}`).join(' ');
    });
    document.getElementById('copyTags').addEventListener('click', () => {
      navigator.clipboard?.writeText(tagsOut.textContent);
    });
  </script>
</body>
</html>
