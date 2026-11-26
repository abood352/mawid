<div align="center">

# موعد · Mawid

**Clinic appointment booking with a live queue and a reception dashboard**

[![Live app](https://img.shields.io/badge/Live%20app-Open-1f4d3a?style=for-the-badge)](https://abdulhadi.review/projects/mawid/) [![Portfolio](https://img.shields.io/badge/Portfolio-abdulhadi.review-b9a779?style=for-the-badge)](https://abdulhadi.review)

`React 19` · `TypeScript` · `CSS Modules` · `Figma`

<img src="docs/cover.webp" alt="Mawid screenshot" width="900" />

</div>

---

<div dir="rtl" align="right">

## عن المشروع

**حجز مواعيد العيادات ولوحة استقبال** · 2026

منصة حجز مواعيد تعمل كاملة في المتصفح: 36 طبيباً في 8 عيادات بالرياض وجدة والدمام، بحث بالتخصص والتأمين، أوقات حرة فعلاً مع استراحات الصلاة، حجز لنفسك أو لأحد أفراد العائلة، سعر بعد التأمين، رمز حضور وترتيب في الطابور. ولوحة استقبال بخط زمني حي لكل طبيب.

**المشكلة:** الحجز بالهاتف ساعات انتظار على الخط، ومواعيد متداخلة في دفتر الاستقبال، ولا يعرف المريض كم سيدفع بعد التأمين ولا كم سينتظر عند وصوله.

**الحل:** مسار حجز من أربع خطوات يعرض الأوقات الحرة فقط ويحسب السعر بعد التأمين، ورمز حضور وطابور مباشر يوم الموعد، وجدول يومي للعيادة يتحدّث لحظة تسجيل الحضور أو بدء الكشف.

### أبرز المزايا

- بحث بالتخصص والمدينة والتأمين وجنس الطبيب
- أوقات حرة فعلاً مع استراحات الصلاة
- حجز لأفراد العائلة بأربع خطوات
- سعر بعد التأمين، رمز حضور وطابور مباشر
- تعديل وإلغاء بقاعدة الساعتين وإضافة للتقويم
- لوحة استقبال بخط زمني حي وإحصاءات
- عربي/إنجليزي، فاتح/داكن، والجوال أولاً

</div>

---

## Run locally

```bash
npm install
npm run dev        # http://localhost:<port>/projects/mawid/
npm run build      # type-check, build and prerender to dist/
```

Runs fully in the browser on a built-in mock server, so no backend is needed. `core/` holds the shared plumbing (service layer, auth, i18n, theme, router, formatters) used by all my portfolio apps.

## Technical notes

# موعد · Mawid

Clinic appointment booking — find a doctor by specialty, city, insurer or language, pick a 20-minute slot that
respects prayer breaks, book for yourself or your family, and follow your place in the queue on the day — plus a
reception dashboard for the clinic. Frontend-only with an in-browser mock API, deployed at
`https://abdulhadi.review/projects/mawid/`. Arabic (RTL) first with English, light/dark, phone-first.

```bash
npm run dev:mawid       # from the repo root → http://localhost:5188/projects/mawid/
npm run build           # from the repo root → dist/projects/mawid/
```

**Try it:** sign in as the demo patient هند (`0551234567`, code `1234`). Your appointments show one visit today
(inside the 2-hour window, so cancelling is refused) and a child's appointment in about five days. Search doctors,
book a new visit in the 4-step wizard with insurance (20% copay, capped at 100 SAR) or card (+15% VAT), then
reschedule it and add it to your calendar. Then sign in as reception (`0500002222`, code `1234`), open the day
timeline, check a patient in, start and complete the visit, block a doctor's time and look at the week's no-show
rate; the patient's appointment page shows the queue position update.

Demo accounts: one-tap buttons on the sign-in page; the code is shown on screen in mock mode (`1234`).

## Structure

```
src/
  api/          types.ts · services.ts · clinic.ts (20-min slots, prayer breaks, copay & VAT, cancel rule, .ics — shared by UI and mock)
  mock/         server.ts (auth, directory, appointments, queue, reception) · seed.ts (8 clinics, 36 doctors, relative dates)
  state/        session (phone OTP) · booking (wizard draft) · guard (sign-in redirect) · store
  components/   Shell · DoctorCard · Slots · Monogram · MemberForm · StatusBadge · CodeGrid · Radio · ui
  lib/          fmt (dates, Hijri, .ics download) · hooks
  pages/        Home · Doctors · Doctor · Book · Appointments · Appointment · Family · Auth · Account · clinic/Clinic
docs/           api-contract.md · database-schema.md · architecture.md
```

Switch to a real backend with `VITE_USE_MOCK=false` and `VITE_API_URL=…` (see `docs/architecture.md`).

---

Designed and built by **Abdulhadi Almohammad** ([@abood352](https://github.com/abood352)) · [abdulhadi.review](https://abdulhadi.review)
