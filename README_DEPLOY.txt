==================================================
ဆရာကြီး LevelUp v2 — PWA Package လမ်းညွှန်
==================================================

ဒီ zip ထဲမှာ ပါတဲ့ဖိုင်တွေ:
- index.html              (App အပြည့်အစုံ + PWA link များ)
- manifest.json           (App နာမည်၊ အရောင်၊ icon သတ်မှတ်ချက်)
- sw.js                   (Offline သုံးလို့ရအောင် Service Worker)
- icons/                  (icon-192.png, icon-512.png, icon-maskable-512.png, apple-touch-icon.png)

--------------------------------------------------
အဆင့် ၁ — အခမဲ့ HTTPS Host ပေါ်တင်နည်း (အလွယ်ဆုံး)
--------------------------------------------------
နည်းလမ်း (A) — Netlify Drop (အမြန်ဆုံး / ၁ မိနစ်):
1. ဒီ zip ကို extract လုပ်ထားတဲ့ folder ကို အဆင်သင့်ထားပါ။
2. https://app.netlify.com/drop ကို browser မှာဖွင့်ပါ။
3. `levelup_pwa` folder တစ်ခုလုံးကို drag & drop ဆွဲထည့်လိုက်ပါ။
4. ချက်ချင်း `https://xxxx.netlify.app` link တစ်ခုရပါမယ်။

နည်းလမ်း (B) — GitHub Pages / Cloudflare Pages:
1. Folder ထဲက ဖိုင်အားလုံးကို repository / project ထဲ upload လုပ်ပါ။
2. Pages ကိုဖွင့်လိုက်ရင် `https://...` link ရပါမယ်။

--------------------------------------------------
အဆင့် ၂ — ဖုန်းထဲ Install တင်နည်း
--------------------------------------------------
Android (Chrome):
1. ရလာတဲ့ `https://...` link ကို Chrome နဲ့ဖွင့်ပါ။
2. ညာဘက်အပေါ် ⋮ → "Install app" သို့မဟုတ် "Add to Home screen" ကိုနှိပ်ပါ။
3. Home screen ပေါ်မှာ app အစစ်လို icon ပေါ်လာပြီး full-screen သုံးလို့ရပါမယ်။

iPhone (Safari):
1. ရလာတဲ့ `https://...` link ကို Safari နဲ့ဖွင့်ပါ။
2. အောက်ခြေ Share icon → "Add to Home Screen" → "Add" ကိုနှိပ်ပါ။
3. Home screen ကနေ app အစစ်လို တိုက်ရိုက်ဖွင့်သုံးနိုင်ပါပြီ။

သတိပြုရန်:
- Service worker က HTTPS (သို့မဟုတ် localhost) ပေါ်မှာပဲ အလုပ်လုပ်ပါတယ်။
- ဖုန်းပေါ်က HTML ဖိုင်ကို file:// နဲ့ တိုက်ရိုက်ဖွင့်ရင် PWA install မရပါ။
