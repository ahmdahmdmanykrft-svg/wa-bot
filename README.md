# خادم الرد التلقائي (AutoResponder + Gemini)

## 1) تشغيل الخادم على Render (مجاني)
- ارفع هذا المجلد إلى GitHub.
- Render > New > Web Service > اختر المستودع.
- Build: `pip install -r requirements.txt`
- Start: `uvicorn server:app --host 0.0.0.0 --port $PORT`
- Environment: ضع المتغيرات من `.env.example` (SECRET و GEMINI_API_KEY و IGNORE على الأقل).
- بعد النشر ستحصل على رابط مثل `https://xxx.onrender.com`.
- الخطة المجانية تنام بعد فترة خمول، فأول رد قد يتأخر دقيقة تقريباً.

## 2) إعداد التطبيق على هاتفك
- ثبّت **AutoResponder for WhatsApp** (AutoResponder.ai) من متجر Play.
- أعطه صلاحية قراءة الإشعارات وفعّل الخدمة.
- أضف قاعدة جديدة: Message received = `*` (أي رسالة) ، Reply = **Server** (أو Webhook).
- ضع الرابط: `https://xxx.onrender.com/reply/كلمتك-السرية`
- اضغط Test لتجربة الاتصال، ثم فعّل القاعدة.

## ملاحظات
- IGNORE يطابق **اسم جهة الاتصال** كما يظهر في واتساب (جزء من الاسم يكفي).
- الرد على المجموعات مغلق افتراضياً.
- الذاكرة مؤقتة وتُمسح عند إعادة تشغيل الخادم.
- لتصلك الرسائل المهمة: أنشئ بوتاً من @BotFather في تيليجرام وضع TOKEN و CHAT_ID.
