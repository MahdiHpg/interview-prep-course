# فصل ۸ — ۸ تمرین Live Coding با کد کامل جواب

> 🎯 **هدف این فصل:** مهم‌ترین تمرین‌های کدنویسی زنده توی مصاحبه‌های فرانت‌اند — هر کدوم با صورت مساله، کد کامل و تمیز، و اینکه **حین تایپ کردن چی بگی**. تصور کن یه **Pair Programming** (کدنویسی دونفره کنار همکار جدیدت!) داری، نه امتحان دیکته‌! **با تایمر ۲۰ دقیقه‌ای تمرین کن و بلند حرف بزن.**

```mermaid
flowchart LR
    S1["۱. Clarify ❓<br/>۲ سوال شفاف‌سازی"] --> S2["۲. Plan Out Loud 🗣️<br/>نقشه رو قبل تایپ بگو"]
    S2 --> S3["۳. Working MVP ⚡<br/>نسخه ساده و کارا"]
    S3 --> S4["۴. Edge Cases 🛡️<br/>خطا، خالی، Cleanup"]
    S4 --> S5["۵. Dry Run 🧪<br/>تست ذهنی با مثال"]
    style S3 fill:#3b82f6,color:#fff
    style S5 fill:#22c55e,color:#fff
```

> 🗣️ **پروتکل طلایی لایو-کدینگ (خلاصه‌ی ۵ قدم بالا):**
> ۱. **قبل از کد:** سوال بپرس («ورودی همیشه آرایه است؟ اگه خالی بود چی؟»)
> ۲. **نقشه‌راه:** قبل دست زدن به کیبورد بگو: «اول State رو می‌ذارم، بعد fetch با لودینگ، بعد...»
> ۳. **اول کار کنه، بعد خوشگل شه:** نسخه ساده و سالم بنویس، بعداً بگو «برای مقیاس بالا می‌شه اینجا Virtualization هم گذاشت.»
> ۴. **حین تایپ:** هر بلوک رو یه جمله توضیح بده تا سکوت نکنی.
> ۵. **آخرش:** قبل از اینکه بگی «تموم شد»، با یه مثال فرضی خط‌به‌خط تستش کن!

---

## تمرین ۱ — Hook اختصاصی `useDebounce` (پرتکرارترینِ دنیا!)

**صورت مساله:** «یه هوک `useDebouncedValue` بنویس که ورودی سرچ با ۳۰۰ms تاخیر اعمال بشه.»

```tsx
import { useEffect, useState } from "react";

function useDebouncedValue<T>(value: T, delay = 300): T {
  const [debounced, setDebounced] = useState(value);

  useEffect(() => {
    const id = setTimeout(() => setDebounced(value), delay);
    return () => clearTimeout(id); // هر حرف جدید، تایمر قبلی رو پاک می‌کنه
  }, [value, delay]);

  return debounced;
}

// نحوه مصرف توی سرچ:
function Search() {
  const [query, setQuery] = useState("");
  const debounced = useDebouncedValue(query);

  useEffect(() => {
    if (debounced) fetchResults(debounced);
  }, [debounced]);
}
```

**حین کد چی بگی؟** «این تابع **Cleanup** حیاتی‌ترین خطه — بدون اون، بعد از ۳۰۰ms به ازای تک‌تک حروف تایپ‌شده یه درخواست جدا میره سمت سرور! و برای خود `fetchResults` هم توی پروژه واقعی `AbortController` می‌ذارم تا **Race Condition** نخوریم.»

---

## تمرین ۲ — لیست کاربران با Fetch و مدیریت ۴ وضعیت

**صورت مساله:** «لیست کاربران رو از API بگیر و نمایش بده.»

```tsx
function UserList() {
  const [users, setUsers] = useState<User[]>([]);
  const [state, setState] = useState<"loading" | "error" | "ready">("loading");

  useEffect(() => {
    let ignore = false;
    fetch("/api/users")
      .then((r) => {
        if (!r.ok) throw new Error(`HTTP ${r.status}`); // fetch روی 404/500 خطا نمی‌ده!
        return r.json();
      })
      .then((data) => {
        if (!ignore) {
          setUsers(data);
          setState("ready");
        }
      })
      .catch(() => {
        if (!ignore) setState("error");
      });
    return () => { ignore = true; };
  }, []);

  if (state === "loading") return <Skeleton />;
  if (state === "error") return <ErrorMessage onRetry={() => location.reload()} />;
  if (users.length === 0) return <EmptyState />; // حالت خالی رو یادت نره!

  return <ul>{users.map((u) => <li key={u.id}>{u.name}</li>)}</ul>;
}
```

**حین کد چی بگی؟** «هر لیست واقعی ۴ تا حالت داره: Loading، Error، Empty و Ready — بیشتر بچه‌ها حالت Empty و چک کردن `r.ok` رو یادشون میره. متغیر `ignore` هم برای جلوگیری از آپدیت State بعد از Unmount شدن کامپوننته.»

---

## تمرین ۳ — TODO List کامل (CRUD + فیلتر)

**صورت مساله:** «یک لیست کارها با امکان افزودن، تیک زدن، حذف و فیلتر بساز.»

```tsx
type Todo = { id: string; text: string; done: boolean };

function Todos() {
  const [todos, setTodos] = useState<Todo[]>([]);
  const [filter, setFilter] = useState<"all" | "active" | "done">("all");

  const add = (text: string) =>
    setTodos((t) => [...t, { id: crypto.randomUUID(), text, done: false }]); // فرم تابعی + ID یکتا!
  const toggle = (id: string) =>
    setTodos((t) => t.map((x) => (x.id === id ? { ...x, done: !x.done } : x)));
  const remove = (id: string) =>
    setTodos((t) => t.filter((x) => x.id !== id));

  const visible = todos.filter((t) =>
    filter === "all" ? true : filter === "done" ? t.done : !t.done
  );

  return (
    <>
      <AddForm onAdd={add} />
      <ul>
        {visible.map((t) => (
          <li key={t.id}>
            <input type="checkbox" checked={t.done} onChange={() => toggle(t.id)} />
            {t.text}
            <button onClick={() => remove(t.id)} aria-label="حذف">×</button>
          </li>
        ))}
      </ul>
      <FilterBar value={filter} onChange={setFilter} />
    </>
  );
}
```

**حین کد چی بگی؟** «همه‌ی آپدیت‌ها **Immutable** (تغییرناپذیر) هستن با `map` و `filter` و فرم تابعی `setTodos`. از همه مهم‌تر: برای لیست فیلترشده State جدا نساختم — مستقیم توی رندر محاسبه‌ش کردم تا **Single Source of Truth** (منبع حقیقت واحد) حفظ شه و دوتا State هیچ‌وقت باهم ناهماهنگ نشن.»

---

## تمرین ۴ — Accordion (سوالات متداول)

**صورت مساله:** «لیست FAQ بساز: هر بار فقط یکی باز باشه؛ کلیک مجدد ببندتش.»

```tsx
function Accordion({ items }: { items: { id: string; q: string; a: string }[] }) {
  const [openId, setOpenId] = useState<string | null>(null); // فقط یک شناسه کافیه!

  return items.map((item) => {
    const isOpen = openId === item.id;
    return (
      <div key={item.id}>
        <button
          onClick={() => setOpenId(isOpen ? null : item.id)}
          aria-expanded={isOpen} // جزئیات Accessibility همیشه امتیاز داره!
        >
          {item.q}
        </button>
        {isOpen && <p>{item.a}</p>}
      </div>
    );
  });
}
```

**حین کد چی بگی؟** «به‌جای یه آرایه‌ی `boolean` برای همه‌ آیتم‌ها، یه `openId` تکی گذاشتم چون قانون مساله میگه هم‌زمان فقط یکی باز باشه. اگه قرار باشه چند تا هم‌زمان باز شن، خیلی راحت تبدیلش می‌کنم به `Set<string>`. اضافه کردن `aria-expanded` هم برای دسترس‌پذیری کیبورد و اسکرین‌ریدرهاست.»

---

## تمرین ۵ — Timer شمارش معکوس

**صورت مساله:** «تایمر ۱۰ ثانیه‌ای بساز که به صفر رسید متوقف بشه.»

```tsx
function Countdown({ from = 10 }: { from?: number }) {
  const [left, setLeft] = useState(from);
  const isActive = left > 0;

  useEffect(() => {
    if (!isActive) return;
    const id = setInterval(() => setLeft((s) => Math.max(0, s - 1)), 1000);
    return () => clearInterval(id); // پاک‌سازی اجباری تایمر!
  }, [isActive]); // ترفند: فقط روی شروع/توقف تغییر می‌کنه، نه هر ثانیه!

  return <span>{left}</span>;
}
```

**حین کد چی بگی؟** «تمیزکاری `clearInterval` توی cleanup واجبه تا تایمرها روی هم انباشته نشن. همچنین از فرم تابعی `s => Math.max(0, s - 1)` استفاده کردم تا وابستگی به `left` نداشته باشم و هر ثانیه تایمر از نو ساخته نشه.»

---

## تمرین ۶ — Infinite Scroll (اسکرول بی‌نهایت با `IntersectionObserver`)

**صورت مساله:** «لیست پست‌ها که با رسیدن اسکرول به انتها، صفحه بعدی لود بشه.»

```tsx
function Feed() {
  const [posts, setPosts] = useState<Post[]>([]);
  const [cursor, setCursor] = useState<string | null>(null);
  const [hasMore, setHasMore] = useState(true);
  const sentinelRef = useRef<HTMLDivElement>(null);

  useEffect(() => {
    const node = sentinelRef.current;
    if (!node || !hasMore) return;
    const obs = new IntersectionObserver(([entry]) => {
      if (entry.isIntersecting) loadMore();
    });
    obs.observe(node);
    return () => obs.disconnect();
  }, [hasMore, cursor]);

  async function loadMore() {
    const res = await fetch(`/api/posts?cursor=${cursor ?? ""}`);
    const { items, nextCursor } = await res.json();
    setPosts((p) => [...p, ...items]); // ادغام امن با قبلی‌ها
    setCursor(nextCursor ?? null);
    setHasMore(Boolean(nextCursor));
  }

  return (
    <>
      {posts.map((p) => <Card key={p.id} post={p} />)}
      {hasMore && <div ref={sentinelRef} />}
    </>
  );
}
```

**حین کد چی بگی؟** «دو تا انتخاب حرفه‌ای اینجا داریم: اول `IntersectionObserver` به‌جای `window.onscroll` که روی هر پیکسل اسکرول فایر می‌شه و صفحه رو کند می‌کنه؛ دوم **Cursor Pagination** به‌جای شماره صفحه، تا اگه وسط اسکرول یه پست جدید توی دیتابیس ثبت شد، آیتم تکراری توی لیست نیفته.»

---

## تمرین ۷ — فرم ثبت‌نام با اعتبارسنجی زنده

**صورت مساله:** «ایمیل معتبر، رمز حداقل ۸ کاراکتر، نمایش خطا زیر فیلد (فقط بعد از لمس فیلد!) و دکمه‌ی غیرفعال تا معتبر شدن فرم.»

```tsx
function Signup() {
  const [form, setForm] = useState({ email: "", password: "" });
  const [touched, setTouched] = useState({ email: false, password: false });

  const errors = {
    email: /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(form.email) ? null : "ایمیل نامعتبر است",
    password: form.password.length >= 8 ? null : "حداقل ۸ کاراکتر لازم است",
  };
  const isValid = !errors.email && !errors.password;

  return (
    <form onSubmit={(e) => { e.preventDefault(); isValid && submit(form); }}>
      <input
        value={form.email}
        onChange={(e) => setForm({ ...form, email: e.target.value })}
        onBlur={() => setTouched((t) => ({ ...t, email: true }))}
      />
      {touched.email && errors.email && <p className="err">{errors.email}</p>}
      {/* فیلد پسورد دقیقاً با همین الگو */}
      <button disabled={!isValid}>ثبت‌نام</button>
    </form>
  );
}
```

**حین کد چی بگی؟** «`errors` و `isValid` رو توی `useState` نذاشتم — مستقیم توی رندر محاسبه می‌شن تا همیشه سینک باشن. استیت `touched` روی `onBlur` هم برای UX هست تا همون ثانیه اول که کاربر تازه حرف اول ایمیلش رو می‌زنه، خطای قرمز نپره تو صورتش!»

---

## تمرین ۸ — Grid محصولات همگام با **URL** (تیر خلاص!)

**صورت مساله:** «لیست محصولات با سرچ و فیلتر دسته‌بندی که توی URL ذخیره بشه.»

```tsx
import { useSearchParams, useRouter, usePathname } from "next/navigation";

function Products({ products }: { products: Product[] }) { // دیتا از Server Component میاد
  const router = useRouter();
  const pathname = usePathname();
  const params = useSearchParams();
  const q = params.get("q") ?? "";
  const cat = params.get("cat") ?? "all";

  function update(key: string, value: string) {
    const next = new URLSearchParams(params);
    value ? next.set(key, value) : next.delete(key);
    router.push(`${pathname}?${next}`);
  }

  const visible = products.filter(
    (p) => p.title.includes(q) && (cat === "all" || p.category === cat)
  );

  return (
    <>
      <input defaultValue={q} onChange={(e) => update("q", e.target.value)} />
      {/* ... فیلتر دسته‌بندی ... */}
      {visible.map((p) => <Card key={p.id} product={p} />)}
    </>
  );
}
```

**حین کد چی بگی؟** «فیلتر توی URL یعنی کاربر بتونه لینک صفحه فیلترشده رو برای دوستش بفرسته یا با دکمه‌ی Back برگرده! از `defaultValue` استفاده کردم تا URL منبع واحد حقیقت باشه و State تکراری نسازم. توی پروژه واقعی هم اینپوت رو با همون هوک **Debounce** تمرین ۱ ترکیب می‌کنم تا توی هر حرف یه `router.push` نزنیم.»

---

## ✅ جمع‌بندی فصل

- این ۸ تمرین پوشش می‌دن: Custom Hook، Fetch + ۴ وضعیت، CRUD، State تک‌مقداری، Timer Cleanup، IntersectionObserver، فرم مشتق‌شده و URL-as-State.
- پروتکل ۵ قدمی رو از بر کن: **سوال شفاف‌سازی ← نقشه بلند ← نسخه ساده کارا ← Edge Case و Cleanup ← تست ذهنی**.
- امتیازهای مخفی که کاندیداهای عادی یادشون میره: `aria-expanded`، `EmptyState`، `r.ok`، `crypto.randomUUID()` و محاسبه State مشتق‌شده توی رندر.

## 📝 تمرین فصل ۸

1. کل این ۸ تمرین رو با تایمر ۲۰ دقیقه‌ای و بدون نگاه به کتاب حل کن (هفته‌ای ۴ روز، روزی دوتا) — حتماً **حین تایپ با صدای بلند** توضیح بده!
2. تمرین ۲ رو ارتقا بده و به‌جای `ignore` از `AbortController` واقعی برای لغو درخواست استفاده کن.
3. تمرین ۶ (Infinite Scroll) رو جوری کامل کن که اگه اسکرول خیلی سریع بود و هنوز درخواست قبلی نیومده بود، دوباره درخواست تکراری نفرسته (`isFetching` guard).
4. **چالش ترکیبی:** تمرین ۱ (`useDebouncedValue`) و تمرین ۶ رو ترکیب کن و یه لیست جستجوی زنده با اسکرول بی‌نهایت بساز.
5. توی اینترنت `"frontend live coding interview tasks"` رو سرچ کن، یک تمرین جدید پیدا کن و با همون پروتکل ۵ قدمی حلش کن.

<details><summary>جواب‌ها (چک‌لیست روز مصاحبه Live Coding + راهنمای تمرین ۲)</summary>

- **تغییر تمرین ۲ به `AbortController`:**
```tsx
useEffect(() => {
  const controller = new AbortController();
  fetch("/api/users", { signal: controller.signal })
    .then((r) => { if (!r.ok) throw new Error(); return r.json(); })
    .then((data) => { setUsers(data); setState("ready"); })
    .catch((err) => {
      if (err.name !== "AbortError") setState("error");
    });
  return () => controller.abort();
}, []);
```

- **چک‌لیست ۱۰ دقیقه‌ی قبل از Live Coding:**
  - [ ] فونت ادیتور رو بزرگ‌تر کن تا توی Share Screen واضح باشه
  - [ ] سوال رو با کلمات خودت بازگو کن + یک سوال شفاف‌سازی بپرس
  - [ ] ساختار کدت رو قبل تایپ بلند توضیح بده
  - [ ] اسم متغیرهای تمیز بذار حتی توی کد عجله‌ای
  - [ ] حالت خالی، خطا و Cleanup رو خودت بگو قبل از اینکه بپرسن
  - [ ] آخرش یه مثال ذهنی خط‌به‌خط تست کن و بلند بخون
  - [ ] اگه گیر کردی: **سکوت ممنوع!** بلند فکر کن و یه راه ساده‌تر پیشنهاد بده
</details>

➡️ **فصل بعد:** **System Design** برای فرانت‌اند دولوپر — چطور قبل از چیدن آجر، نقشه‌ی شهر رو بکشی؟
