<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Creator Tools</title>
  <style>
    body { font-family: system-ui, sans-serif; max-width: 720px; margin: 24px auto; padding: 0 16px; background: #0f172a; color: #f8fafc; }
    .card { background: #1e293b; border-radius: 12px; padding: 16px; margin-bottom: 16px; }
    textarea, input, select { width: 100%; border-radius: 8px; border: 1px solid #334155; background: #0f172a; color: #fff; padding: 12px; font-size: 16px; box-sizing: border-box; }
    textarea { min-height: 120px; }
    .stats { display: flex; gap: 16px; flex-wrap: wrap; margin: 12px 0; font-size: 14px; color: #cbd5e1; }
    .row { display: flex; gap: 10px; flex-wrap: wrap; margin-top: 10px; }
    button { background: #2563eb; color: #fff; border: 0; border-radius: 8px; padding: 10px 16px; font-size: 15px; cursor: pointer; }
    .out { background: #0f172a; border: 1px dashed #475569; border-radius: 8px; padding: 12px; margin-top: 12px; min-height: 44px; color: #93c5fd; word-break: break-word; }
    .idea-item { display: flex; justify-content: space-between; align-items: center; gap: 10px; padding: 8px 0; border-bottom: 1px solid #1e293b; color: #e2e8f0; }
    .idea-item:last-child { border-bottom: 0; }
    .copy-mini { background: #334155; padding: 6px 10px; font-size: 13px; white-space: nowrap; }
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
    <h3>توليد وتنسيق هاشتاجات يوتيوب وشورتس</h3>
    <input id="tagsInput" type="text" placeholder="مثال: الحرب العالمية الثانية، تاريخ، ASMR، وثائقي" />
    <div class="row">
      <select id="tagMode">
        <option value="yt">يوتيوب عادي (بدون إضافات)</option>
        <option value="shorts">شورتس 9:16 (+ #shorts و #يوتيوب_شورتس)</option>
      </select>
    </div>
    <div class="row">
      <button id="genTags" type="button">توليد الهاشتاجات</button>
      <button id="copyTags" type="button">نسخ الهاشتاجات</button>
    </div>
    <div class="stats">
      <span>عدد الهاشتاجات: <strong id="tagCount">0</strong></span>
    </div>
    <div id="tagsOut" class="out"></div>
  </div>

  <div class="card">
    <h3>مولّد أفكار وعناوين فيديو</h3>
    <input id="topicInput" type="text" placeholder="اكتب الموضوع (مثال: معركة ستالينجراد أو أسرار المحيط)" />
    <div class="row">
      <select id="formatSelect">
        <option value="shorts">شورتس 9:16 (خطف انتباه)</option>
        <option value="doc">وثائقي قصير (تحليل وقصة)</option>
        <option value="asmr">ASMR / بصري هادئ</option>
      </select>
    </div>
    <div class="row">
      <button id="genIdeas" type="button">توليد الأفكار</button>
      <button id="copyAllIdeas" type="button">نسخ الكل</button>
    </div>
    <div id="ideasOut" class="out"></div>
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
    const tagMode = document.getElementById('tagMode');
    const tagsOut = document.getElementById('tagsOut');
    const tagCount = document.getElementById('tagCount');

    function normalizeTag(raw) {
      return raw.replace(/[#\s]+/g, '_').replace(/^_+|_+$/g, '');
    }

    document.getElementById('genTags').addEventListener('click', () => {
      const rawItems = tagsInput.value.split(/[,،\n]+/).map(normalizeTag).filter(Boolean);
      if (tagMode.value === 'shorts') {
        rawItems.push('shorts', 'يوتيوب_شورتس');
      }
      const unique = [...new Set(rawItems.map(t => t.toLowerCase() === 'shorts' ? 'shorts' : t))];
      tagCount.textContent = unique.length;
      tagsOut.textContent = unique.map(t => `#${t}`).join(' ');
    });

    document.getElementById('copyTags').addEventListener('click', () => {
      if (tagsOut.textContent) navigator.clipboard?.writeText(tagsOut.textContent);
    });

    const templates = {
      shorts: [
        t => `الغلطة اللي محدش قالهالك عن ${t} في 40 ثانية`,
        t => `ليه ${t} غيّر اللعبة للأبد؟`,
        t => `3 حقائق صادمة عن ${t} متعرفهاش`,
        t => `لو كنت مكانهم في ${t} كنت هتعمل إيه؟`,
        t => `السر اللي اتخبّى ورا ${t}`
      ],
      doc: [
        t => `تشريح ${t}: القرارات اللي صنعت النتيجة`,
        t => `ما وراء الكواليس: كيف بدأ وتطوّر ${t}؟`,
        t => `لماذا فشل الجميع في فهم ${t} حتى الآن؟`,
        t => `ملف ${t}: النقطة الفاصلة التي لا تُنسى`,
        t => `من الفكرة إلى الكارثة: قصة ${t}`
      ],
      asmr: [
        t => `${t} — تجربة بصرية وصوتية بدون كلام`,
        t => `هدوء ${t}: لقطات بطيئة وصوت نقي`,
        t => `تفاصيل ${t} عن قرب (ASMR)`,
        t => `استرخاء كامل مع أجواء ${t}`,
        t => `لحظات صامتة داخل ${t}`
      ]
    };

    const topicInput = document.getElementById('topicInput');
    const formatSelect = document.getElementById('formatSelect');
    const ideasOut = document.getElementById('ideasOut');
    let latestIdeas = [];

    document.getElementById('genIdeas').addEventListener('click', () => {
      const topic = topicInput.value.trim() || 'الموضوع ده';
      const list = templates[formatSelect.value] || templates.shorts;
      latestIdeas = list.map(fn => fn(topic));
      ideasOut.innerHTML = '';
      latestIdeas.forEach(idea => {
        const row = document.createElement('div');
        row.className = 'idea-item';
        const span = document.createElement('span');
        span.textContent = idea;
        const btn = document.createElement('button');
        btn.type = 'button';
        btn.className = 'copy-mini';
        btn.textContent = 'نسخ';
        btn.addEventListener('click', () => navigator.clipboard?.writeText(idea));
        row.append(span, btn);
        ideasOut.appendChild(row);
      });
    });

    document.getElementById('copyAllIdeas').addEventListener('click', () => {
      if (latestIdeas.length) navigator.clipboard?.writeText(latestIdeas.join('\n'));
    });
  </script>
</body>
</html>
