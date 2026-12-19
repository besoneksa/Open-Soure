# Open-Soure: Claude Skills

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
