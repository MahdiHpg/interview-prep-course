# فصل ۱۵ — ۱۵ سوال مرورگر، DOM و تله‌های JS با جواب کامل

> 🎯 **هدف این فصل:** نیمه‌ی دومِ گرم‌کننده‌های مصاحبه: **DOM و امنیت مرورگر + سوالات «خروجی این کد چیه؟»**. سوالات از [Front End Interview Handbook](https://frontendinterviewhandbook.com/javascript-questions/) و کوییز معروف [JavaScript Questions](https://github.com/lydiahallie/javascript-questions) (۱۴۰+ سوال Lydia Hallie) گلچین شدن — **بدون تکرار فصل ۵**.

> 💡 **روش تمرین این فصل:** توی سوالات «خروجی‌بگو» (بخش ۱۵.۲) اول جواب رو **بلند حدس بزن و دلیلش رو بگو**، بعد به جواب نگاه کن!

---

## ۱۵.۱ — DOM، مرورگر و امنیت

```mermaid
flowchart TB
    W["1. Window / Document<br/>فاز Capturing ⬇️ (از بالا به پایین)"] --> P["2. Parent (&lt;ul&gt;)<br/>اینجا Listener برای Delegation می‌ذاریم 🎯"]
    P --> T["3. Target (&lt;button&gt;)<br/>المان واقعی کلیک‌شده (e.target)"]
    T -->|"فاز Bubbling ⬆️ (برگشت به بالا)"| P
    P -->|"تا Window"| W
    style P fill:#3b82f6,color:#fff
    style T fill:#22c55e,color:#fff
```

### Q1: سه فاز **Event** چیه و **Event Delegation** چطور کار می‌کنه؟

**جواب:** هر رویداد توی DOM سه فاز طی می‌کنه: **Capturing** (از `window` سرازیر می‌شه پایین تا هدف) ← **Target** (خود المان کلیک‌شده) ← **Bubbling** (از هدف حباب‌وار میاد بالا تا `window`).
**Event Delegation** یعنی به‌جای گذاشتن ۱۰۰۰ تا `addEventListener` روی ۱۰۰۰ تا دکمه، فقط **یه** Listener می‌ذاریم روی والد (`<ul>`) و توی فاز Bubbling با `e.target.closest(...)` می‌فهمیم کدوم دکمه کلیک شده — هم حافظه کم مصرف می‌کنه، هم روی آیتم‌هایی که بعداً اضافه می‌شن کار می‌کنه!

```js
list.addEventListener("click", (e) => {
  const btn = e.target.closest("button.delete");
  if (!btn) return;                 // اگه جای دیگه‌ای از لیست کلیک شده، بی‌خیال شو
  removeItem(btn.dataset.id);       // ترکیب Delegation + data-* (فصل ۱۴ Q5)
});
```

**عمیق‌تر:** این دوتا رو قاطی نکن: `e.stopPropagation()` جلوی بالا رفتن رویداد توی Bubbling رو می‌گیره؛ `e.preventDefault()` جلوی کار پیش‌فرض مرورگر (مثل Submit فرم یا باز شدن لینک) رو می‌گیره. همچنین `e.target` المان واقعاً کلیک‌شده‌ست، ولی `e.currentTarget` المانیه که Listener روش بسته شده! *(React هم دقیقاً به همین روش، همه Event ها رو روی `root` با Delegation مدیریت می‌کنه.)*

### Q2: فرق **Attribute** و **Property** توی DOM چیه؟

**جواب:** **Attribute** چیزی که توی کد HTML اولیه نوشتی (`<input value="ali">`)؛ **Property** فیلد زنده روی آبجکت جاوااسکریپتیِ اون نود توی حافظه‌ست (`input.value`). وقتی کاربر توی کادر تایپ می‌کنه، Property زنده تغییر می‌کنه، ولی Attribute اولیه همون `"ali"` باقی می‌مونه!

**عمیق‌تر:** `el.getAttribute("value")` مقدار **اولیه HTML** رو برمی‌گردونه، `el.value` مقدار **زنده‌ی فعلی** رو. توی Checkbox هم وضعیت فعلی با `checkbox.checked` (Property بولی) خونده می‌شه، نه `getAttribute("checked")`.

### Q3: فرق `DOMContentLoaded` و `load` چیه؟

**جواب:** `DOMContentLoaded` وقتی فایر می‌شه که درخت HTML کامل پارس شده باشه (منتظر عکس‌ها و CSS سنگین نمی‌مونه — اسکریپت‌های `defer` درست قبلش اجرا می‌شن، فصل ۱۴ Q3)؛ ولی `load` صبر می‌کنه تا **همه‌ی منابع صفحه** از جمله عکس‌ها و iframe ها هم دانلود بشن.

### Q4: فرق **Cookie**، **`localStorage`** و **`sessionStorage`**؟ (امنیت!)

**جواب:**
- **Cookie:** سقف ~۴KB، تاریخ انقضا داره و **با هر درخواست HTTP خودکار فرستاده می‌شه سمت سرور**. می‌تونه فلگ‌های امنیتی `HttpOnly`، `Secure` و `SameSite` بگیره.
- **`localStorage`:** سقف ~۵ تا ۱۰MB، دائمی (با بستن مرورگر نمی‌ره)، فقط دست جاوااسکریپت کلاینت.
- **`sessionStorage`:** مثل `localStorage` ولی فقط برای **همون یک تب** — تب رو ببندی پاک می‌شه.

**سوال طلایی امنیت:** «توکن احراز هویت (JWT/Session) رو کجا نگه می‌داری؟»
جواب: حتماً توی **`HttpOnly` Cookie**! اگه بذاریش توی `localStorage`، هر حمله‌ی **XSS** (تزریق اسکریپت خرابکار) توی یک خط می‌تونه توکن رو بخونه و بدزده؛ ولی `HttpOnly` برای جاوااسکریپت کاملاً نامرئیه (فصل ۷ Q15). `localStorage` فقط برای تنظیمات UI یا سبد خرید مهمانه.

### Q5: **Same-Origin Policy (SOP)** و **CORS** یعنی چی؟

**جواب:** **SOP** قانون امنیتی مرورگره که میگه جاوااسکریپت یک **Origin** (ترکیب پروتکل + دامنه + پورت) حق نداره بدون اجازه پاسخ API یک Origin دیگه رو بخونه. **CORS** مکانیزم استانداردِ دادن همین اجازه از طرف سروره (مثلاً با هدر `Access-Control-Allow-Origin`).

**عمیق‌تر:** درخواست‌های غیرساده (مثل `POST` با JSON یا هدر `Authorization`) قبلش یه درخواست دست‌گرمی به اسم **Preflight (`OPTIONS`)** می‌فرستن تا سرور تایید کنه. **نکته طلایی مصاحبه:** خطای CORS مشکل **سرور**ه، نه فرانت! فرانت نمی‌تونه دورش بزنه — اگه دسترسی به بک‌اند نداری، توی Next.js با Route Handler یا `rewrites` درخواست رو از سرور خودت رد (Proxy) کن.

---

## ۱۵.۲ — تله‌های JS (بخش «خروجی این کد چیه؟»)

### Q6: **Type Coercion** (تبدیل نوع خودکار) — خروجی اینا چیه؟

```js
function sum(a, b) { return a + b; }
sum(1, "2");     // "12"  — عملگر + اگه یه طرفش رشته باشه، می‌چسبونه!
3 + 4 + "5";     // "75"  — از چپ به راست: اول (3+4)=7، بعد 7+"5"
"5" - 3;         // 2     — عملگر - فقط ریاضیه؛ پس "5" می‌شه عدد!
+true;           // 1
[] + {};         // "[object Object]"
```

**چرا؟** `+` دوتا شخصیت داره (جمع و چسبوندن رشته)، ولی `-` فقط تفریق عددی بلده. آرایه‌ی خالی موقع تبدیل به رشته می‌شه `""` و آبجکت می‌شه `"[object Object]"`. *(پایه‌ی همون `==` توی فصل ۵ Q2!)*

### Q7: تله‌های `typeof` و `instanceof` — خروجی‌ها؟

```js
typeof null;          // "object"   👈 باگ معروف سال ۱۹۹۵! برای سازگاری هیچ‌وقت فیکس نشد
typeof NaN;           // "number"   — بله، «عددِ نامعتبر» خودش از نوع عدده!
typeof typeof 1;      // "string"   — چون typeof 1 می‌شه "number"، که خودش رشته‌ست!
new Number(3) === 3;  // false      — آبجکت Wrapper با مقدار Primitive فرق داره
3 instanceof Number;  // false      — instanceof فقط روی آبجکت‌ها کار می‌کنه، نه Primitive
```

**عمیق‌تر:** برای چک کردن `NaN` بزن `Number.isNaN(x)`، برای آرایه بزن `Array.isArray(x)`، و برای چک کردن دقیق همه‌چیز: `Object.prototype.toString.call(x)`.

### Q8: مقادیر **Falsy** و محاسبات اعشاری — خروجی؟

```js
!!null; !!""; !!" "; !!0; !!NaN; !![]; !!"0";
// false  false  true  false  false  true  true

0.1 + 0.2 === 0.3;  // false → چون توی باینری می‌شه 0.30000000000000004!
```

**چرا؟** توی کل جاوااسکریپت فقط **۶ تا** مقدار Falsy داریم: `false`، `0`، `""`، `null`، `undefined`، `NaN` (به علاوه `0n`). پس رشتهٔ فاصله `" "`، رشته‌ی `"0"` و آرایه‌ی خالی `[]` همه‌شون **Truthy** هستن! برای مقایسه اعداد اعشاری هم از `Math.abs(a - b) < Number.EPSILON` استفاده کن (یا توی حساب‌وکتاب پول، مبلغ‌ها رو به ریال/تومانِ عدد صحیح نگه دار!).

### Q9: کدوم متدهای آرایه **Mutate** (تغییر درجا) می‌کنن؟ `slice` یا `splice`؟

```js
const a = [1, 2, 3, 4, 5];
a.slice(1, 3);       // [2, 3]      — کپی می‌سازه؛ a دست‌نخورده می‌مونه
const b = [1, 2, 3, 4, 5];
b.splice(1, 3);      // [2, 3, 4]   — اصل b رو برید! b حالا شده [1, 5]
const c = [1];
c.push(6);           // 2           — تله! push طول جدید آرایه رو برمی‌گردونه، نه خود آرایه رو
[10, 1, 2].sort();   // [1, 10, 2]  — بدون تابع مقایسه، مثل حروف الفبا (رشته) مرتب می‌کنه!
```

**چرا؟** متدهای تغییر‌دهنده (**Mutating**): `push/pop/shift/unshift/splice/sort/reverse/fill`. توی React هرگز آرایه State رو Mutate نکن (حتی الان متدهای مدرن و امن `toSorted()` و `toSpliced()` هم داریم که کپی برمی‌گردونن!). برای Sort عددی هم همیشه بنویس `.sort((a, b) => a - b)`.

### Q10: فرق `forEach` و `map` (و تله‌ی معروف `async`!)

**جواب:** `map` یه **آرایه‌ی جدید** با خروجیِ Callback می‌سازه؛ `forEach` فقط چرخ می‌زنه و همیشه **`undefined`** برمی‌گردونه!

```js
arr.map((x) => console.log(x));      // ❌ کار اشتباه: [undefined, undefined, ...] می‌سازه؛ اینجا forEach لازمه!

// ❌ تله: async داخل map فقط یه آرایه از Promise های حل‌نشده می‌سازه!
// ✅ درست: جمع کردن همه‌شون با Promise.all
const users = await Promise.all(ids.map((id) => getUser(id)));
```

### Q11: فرق `for...in` و `for...of` چیه؟

```js
const arr = ["a", "b"];
for (const x in arr) console.log(x);  // "0", "1" — کلیدها (اونم به شکل رشته!)
for (const x of arr) console.log(x);  // "a", "b" — مقادیر واقعی
```

**چرا؟** `for...in` روی کلیدهای قابل شمارش (**Enumerable Keys** — حتی ارث‌بری‌های Prototype، فصل ۵ Q8!) می‌چرخه؛ `for...of` روی ساختارهای **Iterable** (مثل Array، String، Map و Set). برای چرخیدن روی یه آبجکت معمولی از `Object.entries(obj)` همراه `for...of` استفاده کن.

### Q12: `this` گمشده توی آبجکت — خروجی این چیه؟

```js
const circle = {
  radius: 10,
  diameter() { return this.radius * 2; },
  perimeter: () => this.radius * 2 * Math.PI, // 👈 تله: Arrow Function به عنوان متد!
};
circle.diameter();   // 20
circle.perimeter();  // NaN — Arrow از بیرونِ آبجکت (window/undefined) ارث می‌بره!
const d = circle.diameter;
d();                 // NaN یا TypeError (توی Strict Mode) — چون از circle جدا شد و this پرید!
```

**چرا؟** متدهای Arrow تابعِ خودشون `this` ندارن (فصل ۵ Q6) و کندن یه متد از آبجکت و ریختنش توی متغیر باعث می‌شه `this` گم شه (راه‌حل: `bind` توی فصل ۵ Q7).

### Q13: زنجیره‌ی `Promise` — آخرش چی چاپ می‌شه؟

```js
Promise.resolve(1)
  .then((x) => x + 1)                  // 2
  .then((x) => { throw x; })           // پرتاب خطا! می‌پره تا نزدیک‌ترین catch
  .catch(() => 3)                      // خطا رو گرفت و 3 برگردوند ← زنجیره دوباره سبز می‌شه!
  .then((x) => x * 10)                 // 30
  .finally(() => console.log("done"))  // چاپ "done" — اما مقدار داخل زنجیره رو عوض نمی‌کنه!
  .then((x) => console.log(x));        // 30
```

**چرا؟** `catch` اگه خودش خطا پرت نکنه، زنجیره رو نجات می‌ده و `then` بعدی با خروجی اون ادامه پیدا می‌کنه! و `finally` فقط یه ایستگاه عبوری (**Pass-through**) هست و آرگومان هم نمی‌گیره.

### Q14: `const` و `Object.freeze` — هنوز تغییر می‌کنه؟!

```js
const user = { name: "Mahdi", tags: ["a"] };
user.name = "Ali";     // ✅ انجام می‌شه — const فقط تغییر رفرنس رو می‌بنده، نه محتوا رو!
Object.freeze(user);
user.name = "Reza";    // بی‌اثر (توی Strict Mode خطای TypeError می‌ده)
user.tags.push("b");   // 😱 انجام می‌شه! چون freeze سطحیه (Shallow)!
```

**چرا؟** `Object.freeze` فقط کلیدهای لایه اول رو قفل می‌کنه؛ آرایه یا آبجکت‌های تودرتو هنوز آزادن (دقیقاً مثل Shallow Copy توی فصل ۵ Q12).

### Q15: **ASI (نقطه‌ویرگول خودکار)** — چرا خروجی `undefined` شد؟!

```js
function getStatus() {
  return
  {
    ok: true,
  };
}
getStatus(); // undefined — جاوااسکریپت خودکار بعد return یه ; گذاشت و آبجکت اصلاً برنگشت!
```

**چرا؟** قانون **ASI** (**Automatic Semicolon Insertion**) بعد از `return`، `throw`، `break` و `continue` اگه خط عوض شه، خودکار سمی‌کالن می‌ذاره! پس همیشه `{` یا `(` رو توی **همون خط `return`** باز کن — دقیقاً به همین دلیله که توی React می‌نویسیم `return ( ... )`!

---

## ✅ جمع‌بندی فصل

- **DOM:** Event Delegation با یه Listener روی والد + `closest`؛ فرق `stopPropagation` و `preventDefault`؛ Property زنده vs Attribute اولیه.
- **مرورگر و امنیت:** توکن فقط توی `HttpOnly` Cookie؛ خطای CORS از سمت سروره (راه‌حل فرانت: Proxy روی سرور خودت مثل Route Handler).
- **تله‌های JS:** `+` با رشته می‌چسبونه، `typeof null === "object"`، `sort()` رشته‌ایه، `forEach` چیزی برنمی‌گردونه، `Object.freeze` سطحیه و ASI بعد از `return` خط رو می‌بُره.

## 📝 تمرین فصل ۱۵

1. از [کوییز JavaScript Questions](https://github.com/lydiahallie/javascript-questions) روزی ۵ تا سوال بردار: اول بلند حدس بزن و دلیلش رو بگو، بعد جوابش رو باز کن — هر غلطت رو توی یه خط یادداشت کن.
2. لیست TODO ی فصل ۸ رو با **Event Delegation** بازنویسی کن: فقط یک `onClick` روی `<ul>` و تشخیص دکمه‌ی حذف/تیک با `data-id`.
3. توی یکی از پروژه‌های Next.js خودت عمداً یه API بیرونی رو صدا بزن تا خطای **CORS** ببینی، بعد با یه Route Handler یا `rewrites` تمیز حلش کن تا جواب Q5 توی ذهنت حک شه.
4. خروجی این کد رو بدون اجرا حدس بزن:
```js
const user = { name: "Ali", tags: ["x"] };
Object.freeze(user);
user.tags[0] = "y";
console.log(user.tags[0]);
```

<details><summary>جواب‌ها (تمرین ۴)</summary>

خروجی **`"y"`** هست! چون `Object.freeze` فقط سطح اول آبجکت `user` رو قفل می‌کنه و آرایه‌ی `tags` توی لایه دوم هنوز قابل تغییره. برای قفل کردن واقعی همه‌ی سطوح باید یه تابع بازگشتی **Deep Freeze** بنویسی (یا از کتابخونه‌های Immutable استفاده کنی).
</details>

➡️ **فصل بعد (شروع دنیای واقعی تو!):** دیگه فصلی نمونده — برگرد به [چیت‌شیت نهایی فصل ۱۳](./13-cheatsheet.md) تا با چک‌لیست‌ها مرورش کنی، جدول اپلای [فصل ۳](./03-finding-applying.md) رو باز کن و اولین مصاحبه رو بگیر! موفق باشی 🚀
