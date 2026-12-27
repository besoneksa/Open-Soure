# Open-Soure: Claude Skills

| السكيل | الوصف |
|---|---|
| [2d-animation-ai](skills/2d-animation-ai) | أنيميشن ثنائي الأبعاد بالذكاء الاصطناعي |
| [suspense-story-writer](skills/suspense-story-writer) | كتابة قصص التشويق للمسلسلات القصيرة والروايات المتسلسلة |

## 2d-animation-ai

سكيل لـ Claude مبني على دليل **"Mastering 2D Animation with AI: the 8 step guide"** من tudor.ai.
يرشدك خطوة بخطوة لصنع مشهد أنيميشن ثنائي الأبعاد بالذكاء الاصطناعي، ويكتب لك كل البرومبتات:

1. اختيار أسلوب الـ 2D
2. جمع المراجع (Pinterest / ShotDeck) ومعرفة اسم الأسلوب من صورة
3. وصف الأسلوب وكتابة برومبتات Midjourney v7
4. بناء الأسلوب في Midjourney (`--sref`، `--sw`) واختيار الإطار المرجعي
5. تخطيط المشهد: شخصية واحدة، مكان واحد، أداة واحدة
6. صفحات الشخصية والمكان والأداة في GPT Image (Higgsfield)
7. كتابة برومبت Seedance 2.5 لقطة بلقطة
8. التحريك وإصلاح المشاكل (تغيّر الوجه، المظهر ثلاثي الأبعاد، الحركة الطافية...)

### التثبيت

**Claude Code:**
```bash
git clone https://github.com/besoneksa/Open-Soure.git
mkdir -p ~/.claude/skills
cp -r Open-Soure/skills/2d-animation-ai ~/.claude/skills/
```

**Claude.ai:** اضغط مجلد `skills/2d-animation-ai` كملف zip، ثم ارفعه من
Settings → Capabilities → Skills.

### الاستخدام

اكتب مثلاً: "أبي أسوي أنيميشن 2D بأسلوب ديزني الكلاسيكي" أو أرفق صورة واسأل "وش اسم هذا الأسلوب؟".

### الملفات

```
skills/2d-animation-ai/
├── SKILL.md                     # الخطوات الثمانية والتعليمات
└── references/
    ├── prompts.md               # كل قوالب البرومبتات
    └── troubleshooting.md       # جدول حل المشاكل والتكاليف
```

المصدر: الدليل المجاني من tudor.ai.

## suspense-story-writer

سكيل لكتابة قصص التشويق والإثارة الجاهزة للتحويل لمسلسل قصير أو رواية متسلسلة:

- مخطط قصة من فكرة، لأي عدد حلقات أو فصول
- ست "أدوات تصعيد" غير مربوطة بأرقام حلقات: الشرخ، الجواب الزائف، التورط، انقلاب النفوذ، الثمن، الحساب
- لكل أداة: الصيغة المبتذلة اللي لازم تتجنبها، وطرق تخليها جديدة
- كتابة المشاهد، وتقسيم فصول رواية على حلقات، ومراجعة المسودات، وصفحة عرض (pitch) للمسلسل

### التثبيت

```bash
cp -r Open-Soure/skills/suspense-story-writer ~/.claude/skills/
```

### الاستخدام

اكتب مثلاً: "اكتب لي مخطط مسلسل تشويق من 6 حلقات عن اختفاء في عمارة سكنية".
