import { useEffect, useMemo, useRef, useState } from "react";
import { Moon, Sunrise, Sunset, Sun, ChevronRight, ChevronLeft, Clock3, Sparkles, ExternalLink, CalendarDays, Hourglass, Volume2, BellRing, X } from "lucide-react";
import "./index.css";
// @ts-ignore - supplied data file
import rawData from "./assets/bf4c7dd650619af0-imsakiyah_1448.json";
// @ts-ignore - supplied cover image
import coverUrl from "container:///mnt/data/src/assets/14180189b0743328-image_3f3ea9df03d2.webp?width=1400";

type Day = {
  date: string; weekday: string; hijri: string; month: string; hday: number;
  greg: string; imsak: string; fajr: string; sunrise: string; dhuhr: string;
  asr: string; sunset: string; maghrib: string; isha: string; midnight: string; fast: string;
};
const DAYS = rawData as Day[];

const OCCASIONS: Record<string, string> = {
  "شعبان-3": "ولادة الإمام الحسين (ع)",
  "شعبان-4": "ولادة أبي الفضل العباس (ع)",
  "شعبان-5": "ولادة الإمام زين العابدين (ع)",
  "شعبان-11": "ولادة علي الأكبر (ع)",
  "شعبان-14": "ليلة النصف من شعبان مساءً",
  "شعبان-15": "ولادة الإمام المهدي (عج)",
  "رمضان-1": "أول أيام شهر رمضان المبارك",
  "رمضان-15": "ولادة الإمام الحسن المجتبى (ع)",
  "رمضان-18": "ليلة القدر — ليلة ١٩ مساءً",
  "رمضان-19": "جرح أمير المؤمنين (ع)",
  "رمضان-20": "ليلة القدر — ليلة ٢١ مساءً",
  "رمضان-21": "شهادة أمير المؤمنين (ع)",
  "رمضان-22": "ليلة القدر — ليلة ٢٣ مساءً، وهي ليلة القدر على أقرب الاحتمالات",
  "رمضان-29": "آخر أيام شهر رمضان — عيد الفطر غداً الأربعاء ١٠ آذار",
};
const occasionOf = (d: Day) => OCCASIONS[`${d.month}-${d.hday}`];

const toMin = (t: string) => { const [h, m] = t.split(":").map(Number); return h * 60 + m; };
function fmt12(t: string) {
  const [h, m] = t.split(":").map(Number);
  const suffix = h < 12 ? "صباحاً" : "مساءً";
  const h12 = h % 12 === 0 ? 12 : h % 12;
  return { main: `${h12}:${String(m).padStart(2, "0")}`, suffix };
}
function fastText(d: Day) {
  const mins = toMin(d.maghrib) - toMin(d.imsak);
  return `${Math.floor(mins / 60)} ساعة و${mins % 60} دقيقة`;
}
/** Baghdad wall-clock instant for a day + HH:MM (Baghdad = UTC+3). */
function baghdadInstant(date: string, time: string) {
  const [y, mo, da] = date.split("-").map(Number);
  const [h, m] = time.split(":").map(Number);
  return Date.UTC(y, mo - 1, da, h - 3, m);
}
function baghdadToday(now: number) {
  const b = new Date(now + 3 * 3600_000);
  const p = (n: number) => String(n).padStart(2, "0");
  return `${b.getUTCFullYear()}-${p(b.getUTCMonth() + 1)}-${p(b.getUTCDate())}`;
}
function countdownText(ms: number) {
  if (ms <= 0) return "الآن";
  const s = Math.floor(ms / 1000);
  const d = Math.floor(s / 86400), h = Math.floor((s % 86400) / 3600),
    m = Math.floor((s % 3600) / 60), sec = s % 60;
  if (d > 0) return `${d} يوم و${h} ساعة و${m} دقيقة`;
  return `${String(h).padStart(2, "0")}:${String(m).padStart(2, "0")}:${String(sec).padStart(2, "0")}`;
}

const TIMES: { key: keyof Day; label: string }[] = [
  { key: "imsak", label: "الإمساك" },
  { key: "fajr", label: "الفجر" },
  { key: "sunrise", label: "الشروق" },
  { key: "dhuhr", label: "الظهر" },
  { key: "asr", label: "العصر" },
  { key: "sunset", label: "الغروب" },
  { key: "maghrib", label: "المغرب" },
  { key: "isha", label: "العشاء" },
  { key: "midnight", label: "منتصف الليل الشرعي" },
];

const ADHANS = [
  { key: "fajr", label: "أذان الفجر" },
  { key: "dhuhr", label: "أذان الظهر" },
  { key: "maghrib", label: "أذان المغرب" },
] as const;

const CRESCENTS = [
  {
    title: "هلال رمضان — مساء الأحد ٧ شباط ٢٠٢٧",
    verdict: "لا يُتوقع أن يُرى بالعين المجردة",
    rows: [["عمر الهلال عند الغروب", "٢٢ ساعة و٤٦ دقيقة"], ["ارتفاعه", "٨ درجات و٤٣ دقيقة"], ["مدة بقائه بعد الغروب", "٤٥ دقيقة"]],
  },
  {
    title: "هلال رمضان — مساء الاثنين ٨ شباط ٢٠٢٧",
    verdict: "يُتوقع أن يُرى واضحاً — فيكون الثلاثاء ٩ شباط أول رمضان",
    rows: [["عمر الهلال عند الغروب", "٤٦ ساعة و٤٦ دقيقة"], ["ارتفاعه", "١٩ درجة و٤٨ دقيقة"], ["مدة بقائه بعد الغروب", "ساعة و٤١ دقيقة"]],
  },
  {
    title: "هلال شوال — مساء الثلاثاء ٩ آذار ٢٠٢٧",
    verdict: "يُتوقع أن يُرى واضحاً مرتفعاً — فيكون الأربعاء ١٠ آذار عيد الفطر",
    rows: [["عمر الهلال عند الغروب", "٢٩ ساعة و٣٦ دقيقة"], ["ارتفاعه", "١٣ درجة و١٠ دقائق"], ["مدة بقائه بعد الغروب", "ساعة و٥ دقائق"]],
  },
];

export default function App() {
  const [now, setNow] = useState(() => Date.now());
  useEffect(() => {
    const id = setInterval(() => setNow(Date.now()), 1000);
    return () => clearInterval(id);
  }, []);

  const todayStr = baghdadToday(now);
  const todayIdx = DAYS.findIndex((d) => d.date === todayStr);
  const ramadan1Idx = DAYS.findIndex((d) => d.month === "رمضان" && d.hday === 1);

  const [selIdx, setSelIdx] = useState(() => (todayIdx >= 0 ? todayIdx : ramadan1Idx));
  const [tab, setTab] = useState<string>(() => DAYS[todayIdx >= 0 ? todayIdx : ramadan1Idx].month);
  const detailRef = useRef<HTMLDivElement>(null);
  const adhanRef = useRef<HTMLDivElement>(null);
  const [activeAdhan, setActiveAdhan] = useState<string>("maghrib");
  const [alertOn, setAlertOn] = useState(false);
  const [dismissedAdhan, setDismissedAdhan] = useState<string>("");

  const sel = DAYS[selIdx];
  const selOccasion = occasionOf(sel);

  const pick = (idx: number, scroll = false) => {
    const clamped = Math.max(0, Math.min(DAYS.length - 1, idx));
    setSelIdx(clamped);
    setTab(DAYS[clamped].month);
    if (scroll) detailRef.current?.scrollIntoView({ behavior: "smooth", block: "start" });
  };

  const nextEvent = useMemo(() => {
    for (const d of DAYS) {
      for (const [key, label] of [["imsak", "الإمساك"], ["maghrib", "المغرب (الإفطار)"]] as const) {
        const at = baghdadInstant(d.date, d[key]);
        if (at > now) return { label, day: d, at };
      }
    }
    return null;
  }, [now]);

  const nextAdhan = useMemo(() => {
    for (const d of DAYS) {
      for (const a of ADHANS) {
        const at = baghdadInstant(d.date, d[a.key]);
        if (at > now) return { ...a, day: d, at };
      }
    }
    return null;
  }, [now]);

  const currentAdhan = useMemo(() => {
    for (const d of DAYS) {
      for (const a of ADHANS) {
        const at = baghdadInstant(d.date, d[a.key]);
        if (now >= at && now - at < 10 * 60_000) return { ...a, day: d, at, id: `${d.date}-${a.key}` };
      }
    }
    return null;
  }, [now]);

  const inSeason = todayIdx >= 0;
  const baghdadClock = new Date(now + 3 * 3600_000);
  const clockStr = `${String(baghdadClock.getUTCHours()).padStart(2, "0")}:${String(baghdadClock.getUTCMinutes()).padStart(2, "0")}:${String(baghdadClock.getUTCSeconds()).padStart(2, "0")}`;

  const monthDays = DAYS.map((d, i) => ({ d, i })).filter(({ d }) => d.month === tab);

  return (
    <div
      data-safe-area-inset-root
      dir="rtl"
      lang="ar"
      className="min-h-screen overflow-x-clip bg-[var(--paper)]"
      style={{ boxSizing: "border-box", paddingTop: "var(--safe-area-inset-top)" }}
    >
      {/* ---------- Hero ---------- */}
      <header className="relative bg-[var(--night)] text-white">
        <img
          src={coverUrl}
          alt="قبة ذهبية ومئذنتان عند الغروب وهلال في السماء"
          className="absolute inset-0 h-full w-full object-cover opacity-55"
        />
        <div className="absolute inset-0 bg-gradient-to-b from-[rgba(10,28,56,.55)] via-[rgba(10,28,56,.25)] to-[var(--night)]" />
        <div className="starfield absolute inset-0" />
        <div className="relative mx-auto max-w-5xl px-4 pt-10 pb-8 sm:pt-14">
          <p className="flex items-center gap-2 text-sm font-medium text-[var(--gold-soft)]">
            <Moon size={16} aria-hidden /> أفق النجف الأشرف — العراق · بتوقيت بغداد
          </p>
          <h1 className="font-amiri mt-3 text-[clamp(2rem,7vw,3.6rem)] leading-[1.25] font-bold">
            إمساكية شهري شعبان ورمضان
            <span className="block text-[var(--gold-soft)]">١٤٤٨ هجرية</span>
          </h1>
          <p className="mt-3 max-w-2xl leading-8 text-white/85">
            مواقيت الإمساك والإفطار والصلوات لشهري شعبان (٣٠ يوماً) ورمضان (٢٩ يوماً)،
            مستندة إلى تقويم مواقيت الأهلة لمكتب سماحة السيد السيستاني (دام ظله الوارف) لأفق النجف الأشرف.
          </p>
          <div className="mt-5 flex flex-wrap gap-2 text-sm">
            {[
              "١ شعبان: الأحد ١٠ كانون الثاني ٢٠٢٧",
              "١ رمضان: الثلاثاء ٩ شباط ٢٠٢٧",
              "عيد الفطر: الأربعاء ١٠ آذار ٢٠٢٧",
            ].map((c) => (
              <span key={c} className="rounded-full border border-[var(--gold)]/60 bg-[rgba(10,28,56,.65)] px-3 py-1.5 text-[var(--gold-soft)]">{c}</span>
            ))}
          </div>

          {/* live strip */}
          <div className="mt-7 flex flex-wrap items-center gap-x-6 gap-y-3 rounded-2xl border border-white/15 bg-[rgba(10,28,56,.72)] px-4 py-3 backdrop-blur-sm">
            <span className="flex items-center gap-2 text-sm">
              <Clock3 size={16} className="text-[var(--gold)]" aria-hidden />
              الآن في النجف <b className="tnum text-base" dir="ltr">{clockStr}</b>
              {inSeason && <span className="text-[var(--gold-soft)]">— اليوم {DAYS[todayIdx].hijri}</span>}
            </span>
            {nextEvent ? (
              <span className="flex items-center gap-2 text-sm">
                <Hourglass size={16} className="text-[var(--gold)]" aria-hidden />
                المتبقي على {nextEvent.label} ({nextEvent.day.hijri}):
                <b className="tnum text-base text-[var(--gold-soft)]">{countdownText(nextEvent.at - now)}</b>
              </span>
            ) : (
              <span className="text-sm text-[var(--gold-soft)]">انتهى موسما شعبان ورمضان ١٤٤٨ — تقبّل الله أعمالكم</span>
            )}
            <a
              href="https://najaf.click/prayer-times"
              target="_blank"
              rel="noopener"
              className="ms-auto inline-flex items-center gap-1 text-sm text-[var(--gold-soft)] underline decoration-[var(--gold)]/60 underline-offset-4 hover:text-white"
            >
              مواقيت الصلاة اليوم <ExternalLink size={14} aria-hidden />
            </a>
          </div>
        </div>
      </header>

      <main className="mx-auto max-w-5xl px-4 pb-16">
        {/* ---------- Adhan ---------- */}
        <section aria-label="الأذان بصوت الحاج محمد عنوز" className="pt-8">
          <div className="arch relative overflow-hidden bg-[var(--night)] px-4 pt-12 pb-6 text-white sm:px-7">
            <div className="starfield absolute inset-0" />
            <div className="relative">
              <h2 className="font-amiri flex flex-wrap items-center justify-center gap-2 text-center text-[clamp(1.7rem,5vw,2.5rem)] leading-snug font-bold text-[var(--gold-soft)]">
                <Volume2 aria-hidden /> الأذان بصوت الحاج محمد عنوز
              </h2>
              <p className="mx-auto mt-2 max-w-2xl text-center leading-8 text-white/85">
                مؤذن العتبة العلوية المقدسة في النجف الأشرف. الأذان مثبّت هنا لثلاثة أوقات:
                الفجر والظهر والمغرب، ومدة التسجيل الكامل ٣:٥١.
              </p>
              <p className="mt-2 text-center text-sm text-[var(--gold-soft)]">
                أوقات يوم {sel.weekday} {sel.hijri} ١٤٤٨هـ — {sel.greg}
                {nextAdhan && (
                  <>
                    {" "}· المتبقي على {nextAdhan.label} ({nextAdhan.day.hijri}):{" "}
                    <b className="tnum">{countdownText(nextAdhan.at - now)}</b>
                  </>
                )}
              </p>

              {alertOn && currentAdhan && dismissedAdhan !== currentAdhan.id && (
                <div role="alert" className="mx-auto mt-4 flex max-w-xl items-center gap-3 rounded-2xl border border-[var(--gold)] bg-[rgba(201,162,75,.18)] px-4 py-3">
                  <BellRing className="shrink-0 text-[var(--gold-soft)]" aria-hidden />
                  <p className="min-w-0 flex-1 font-semibold">
                    حان الآن وقت {currentAdhan.label} — اضغط زر التشغيل في المقطع لسماع الأذان.
                  </p>
                  <button
                    type="button"
                    aria-label="إغلاق التنبيه"
                    onClick={() => setDismissedAdhan(currentAdhan.id)}
                    className="shrink-0 rounded-full border border-white/30 p-1.5"
                  >
                    <X size={16} aria-hidden />
                  </button>
                </div>
              )}

              <div className="mt-6 grid items-start gap-6 md:grid-cols-[1fr_auto]">
                <div>
                  <div className="grid gap-3 sm:grid-cols-3">
                    {ADHANS.map((a) => {
                      const f = fmt12(sel[a.key]);
                      const isNext = nextAdhan?.key === a.key && nextAdhan.day.date === sel.date;
                      const isActive = activeAdhan === a.key;
                      return (
                        <button
                          key={a.key}
                          type="button"
                          aria-pressed={isActive}
                          onClick={() => {
                            setActiveAdhan(a.key);
                            adhanRef.current?.scrollIntoView({ behavior: "smooth", block: "center" });
                          }}
                          className={`rounded-2xl border px-4 py-5 text-center transition-colors ${isActive ? "border-[var(--gold)] bg-[rgba(201,162,75,.16)]" : "border-white/15 bg-[rgba(255,255,255,.05)] hover:border-[var(--gold)]/60"}`}
                        >
                          <span className="flex items-center justify-center gap-2 font-medium text-[var(--gold-soft)]">
                            {a.key === "fajr" ? <Sunrise size={19} aria-hidden /> : a.key === "dhuhr" ? <Sun size={19} aria-hidden /> : <Sunset size={19} aria-hidden />}
                            {a.label}
                          </span>
                          <span className="tnum mt-2 block text-[clamp(2rem,7vw,2.9rem)] leading-none font-bold" dir="ltr">
                            {f.main}
                            <span className="ms-2 align-middle text-base font-medium text-[var(--gold-soft)]">{f.suffix}</span>
                          </span>
                          <span className="mt-2 block text-sm text-white/70">
                            {isNext ? "الأذان التالي · " : ""}اضغط للانتقال إلى المقطع
                          </span>
                        </button>
                      );
                    })}
                  </div>

                  <div className="mt-5 flex flex-wrap items-center gap-3">
                    <button
                      type="button"
                      aria-pressed={alertOn}
                      onClick={() => setAlertOn((v) => !v)}
                      className={`inline-flex items-center gap-2 rounded-full px-5 py-2.5 font-semibold transition-colors ${alertOn ? "bg-[var(--gold)] text-[var(--night)]" : "border border-[var(--gold)]/70 text-[var(--gold-soft)]"}`}
                    >
                      <BellRing size={17} aria-hidden />
                      {alertOn ? "تنبيه الأذان مفعّل" : "تفعيل تنبيه الأذان"}
                    </button>
                    <p className="min-w-0 flex-1 text-sm leading-7 text-white/75">
                      عند التفعيل يظهر تنبيه داخل هذه الصفحة عند دخول وقت الفجر أو الظهر أو المغرب
                      ما دامت الصفحة مفتوحة، ويبدأ الصوت بالضغط على زر التشغيل في المقطع.
                    </p>
                  </div>

                  <a
                    href="https://www.youtube.com/watch?v=NFWBLLj0bnY"
                    target="_blank"
                    rel="noopener"
                    className="mt-5 flex items-center justify-between gap-3 rounded-xl border border-white/15 bg-[rgba(255,255,255,.05)] px-4 py-3 font-medium hover:border-[var(--gold)]/70"
                  >
                    <span className="[overflow-wrap:anywhere]">
                      الآذان بصوت الحاج محمد عنوز جوده الصوت عاليه
                      <span className="block text-xs font-normal text-white/65">نسخة يوتيوب من التسجيل نفسه — أذان العتبة العلوية المقدسة</span>
                    </span>
                    <ExternalLink size={16} className="shrink-0 text-[var(--gold)]" aria-hidden />
                  </a>
                </div>

                <div ref={adhanRef} className="mx-auto w-full max-w-[320px]">
                  <div className="overflow-hidden rounded-2xl border border-[var(--gold)]/50 bg-black">
                    <div className="block w-full aspect-[9/16]" data-clippy-inline-media-slot="media-1" aria-label="Managed media">Loading media</div>
                  </div>
                  <p className="mt-2 text-center text-xs text-white/70" dir="ltr">@alhagaliabdzaed · Instagram</p>
                </div>
              </div>
            </div>
          </div>
        </section>

        {/* ---------- Selected day ---------- */}
        <section ref={detailRef} aria-label="مواقيت اليوم المختار" className="-mt-1 pt-6">
          <div className="flex flex-wrap items-center gap-3">
            <button
              type="button"
              onClick={() => pick(selIdx - 1)}
              disabled={selIdx === 0}
              className="inline-flex items-center gap-1 rounded-full border border-[var(--line)] bg-[var(--paper2)] px-3 py-2 text-sm font-medium disabled:opacity-40"
            >
              <ChevronRight size={16} aria-hidden /> اليوم السابق
            </button>
            <div className="min-w-0 flex-1 text-center">
              <h2 className="font-amiri text-[clamp(1.6rem,5vw,2.4rem)] leading-snug font-bold text-[var(--night)]">
                {sel.weekday} {sel.hijri} ١٤٤٨هـ
              </h2>
              <p className="text-sm text-[var(--muted)]">{sel.greg}{sel.date === todayStr ? " · اليوم" : ""}</p>
            </div>
            <button
              type="button"
              onClick={() => pick(selIdx + 1)}
              disabled={selIdx === DAYS.length - 1}
              className="inline-flex items-center gap-1 rounded-full border border-[var(--line)] bg-[var(--paper2)] px-3 py-2 text-sm font-medium disabled:opacity-40"
            >
              اليوم التالي <ChevronLeft size={16} aria-hidden />
            </button>
          </div>

          {selOccasion && (
            <p className="mx-auto mt-4 flex w-fit max-w-full items-center gap-2 rounded-full bg-[var(--night)] px-4 py-2 text-center text-sm font-medium text-[var(--gold-soft)]">
              <Sparkles size={15} aria-hidden /> {selOccasion}
            </p>
          )}

          <div className="mt-6 grid gap-4 sm:grid-cols-2">
            {[
              { label: "الإمساك", time: sel.imsak, icon: <Moon size={20} aria-hidden />, note: "قبل الفجر بعشر دقائق احتياطاً" },
              { label: "المغرب — الإفطار", time: sel.maghrib, icon: <Sunset size={20} aria-hidden />, note: "عند ذهاب الحمرة المشرقية" },
            ].map((c) => {
              const f = fmt12(c.time);
              return (
                <div key={c.label} className="arch relative overflow-hidden bg-[var(--night)] px-6 pt-9 pb-6 text-center text-white">
                  <div className="starfield absolute inset-0" />
                  <div className="relative">
                    <p className="flex items-center justify-center gap-2 font-medium text-[var(--gold-soft)]">{c.icon} {c.label}</p>
                    <p className="tnum mt-2 text-[clamp(2.8rem,10vw,4.2rem)] leading-none font-bold" dir="ltr">
                      {f.main}
                      <span className="ms-2 align-middle text-lg font-medium text-[var(--gold-soft)]">{f.suffix}</span>
                    </p>
                    <p className="mt-2 text-sm text-white/70">{c.note} · <span className="tnum" dir="ltr">{c.time}</span></p>
                  </div>
                </div>
              );
            })}
          </div>

          <p className="mt-4 text-center text-[var(--muted)]">
            مدة الصوم من الإمساك إلى المغرب: <b className="text-[var(--teal)]">{fastText(sel)}</b>
          </p>

          <div className="mt-5 grid grid-cols-3 gap-2 sm:grid-cols-5 lg:grid-cols-9">
            {TIMES.map(({ key, label }) => {
              const t = sel[key] as string;
              const f = fmt12(t);
              const hot = key === "imsak" || key === "maghrib";
              return (
                <div
                  key={key}
                  className={`rounded-xl border px-2 py-3 text-center ${hot ? "border-[var(--gold)] bg-[#f3e8c8]" : "border-[var(--line)] bg-[var(--paper2)]"}`}
                >
                  <p className="text-xs leading-5 text-[var(--muted)]">{label}</p>
                  <p className="tnum mt-1 text-lg font-bold text-[var(--night)]" dir="ltr">{f.main}</p>
                  <p className="text-[11px] text-[var(--muted)]">{f.suffix}</p>
                </div>
              );
            })}
          </div>
        </section>

        {/* ---------- Month tables ---------- */}
        <section aria-label="جدول الشهر" className="mt-12">
          <div className="flex flex-wrap items-center gap-3">
            <h2 className="font-amiri flex items-center gap-2 text-3xl font-bold text-[var(--night)]">
              <CalendarDays className="text-[var(--gold)]" aria-hidden /> جدول {tab} ١٤٤٨هـ
            </h2>
            <div className="ms-auto flex rounded-full border border-[var(--line)] bg-[var(--paper2)] p-1" role="tablist" aria-label="اختيار الشهر">
              {["شعبان", "رمضان"].map((m) => (
                <button
                  key={m}
                  type="button"
                  role="tab"
                  aria-selected={tab === m}
                  onClick={() => setTab(m)}
                  className={`rounded-full px-5 py-2 font-medium transition-colors ${tab === m ? "bg-[var(--night)] text-[var(--gold-soft)]" : "text-[var(--muted)]"}`}
                >
                  {m}
                </button>
              ))}
            </div>
          </div>
          <p className="mt-2 text-sm text-[var(--muted)]">
            {tab === "شعبان"
              ? "من الأحد ١٠ كانون الثاني إلى الاثنين ٨ شباط ٢٠٢٧ (٣٠ يوماً). اضغط أي يوم لعرض مواقيته كاملة."
              : "من الثلاثاء ٩ شباط إلى الثلاثاء ٩ آذار ٢٠٢٧ (٢٩ يوماً)، وعيد الفطر الأربعاء ١٠ آذار. اضغط أي يوم لعرض مواقيته كاملة."}
          </p>

          <div className="mt-4 overflow-hidden rounded-2xl border border-[var(--line)] bg-[var(--paper2)]">
            <div className="grid grid-cols-[1fr_auto_auto] items-center gap-3 bg-[var(--night)] px-4 py-3 text-sm font-semibold text-[var(--gold-soft)] sm:grid-cols-[1.4fr_1fr_auto_auto_auto_auto]">
              <span>اليوم</span>
              <span className="hidden sm:block">الميلادي</span>
              <span className="w-16 text-center">الإمساك</span>
              <span className="hidden w-16 text-center sm:block">الفجر</span>
              <span className="w-16 text-center">المغرب</span>
              <span className="hidden w-20 text-center md:block">مدة الصوم</span>
            </div>
            {monthDays.map(({ d, i }) => {
              const occ = occasionOf(d);
              const active = i === selIdx;
              return (
                <button
                  key={d.date}
                  type="button"
                  onClick={() => pick(i, true)}
                  aria-current={active ? "true" : undefined}
                  className={`rowline grid w-full grid-cols-[1fr_auto_auto] items-center gap-3 px-4 py-3 text-start transition-colors last:border-b-0 sm:grid-cols-[1.4fr_1fr_auto_auto_auto_auto] ${active ? "bg-[#f3e8c8]" : "hover:bg-[#faf3df]"}`}
                >
                  <span className="min-w-0">
                    <span className={`font-semibold ${active ? "text-[var(--night)]" : ""}`}>
                      {d.weekday} {d.hijri}
                    </span>
                    {d.date === todayStr && (
                      <span className="ms-2 rounded-full bg-[var(--teal)] px-2 py-0.5 text-[11px] font-semibold text-white">اليوم</span>
                    )}
                    {occ && (
                      <span className="mt-0.5 flex items-center gap-1 text-xs text-[var(--teal)] [overflow-wrap:anywhere]">
                        <Sparkles size={12} className="shrink-0" aria-hidden /> {occ}
                      </span>
                    )}
                    <span className="mt-0.5 block text-xs text-[var(--muted)] sm:hidden">{d.greg}</span>
                  </span>
                  <span className="hidden text-sm text-[var(--muted)] sm:block">{d.greg}</span>
                  <span className="tnum w-16 text-center font-bold text-[var(--night)]" dir="ltr">{fmt12(d.imsak).main}</span>
                  <span className="tnum hidden w-16 text-center text-[var(--muted)] sm:block" dir="ltr">{fmt12(d.fajr).main}</span>
                  <span className="tnum w-16 text-center font-bold text-[var(--night)]" dir="ltr">{fmt12(d.maghrib).main}</span>
                  <span className="hidden w-20 text-center text-sm text-[var(--muted)] md:block">{fastText(d).replace(" ساعة و", ":").replace(" دقيقة", "")}</span>
                </button>
              );
            })}
          </div>
        </section>

        {/* ---------- Crescents ---------- */}
        <section aria-label="مواقيت الأهلة" className="mt-14">
          <h2 className="font-amiri flex items-center gap-2 text-3xl font-bold text-[var(--night)]">
            <Moon className="text-[var(--gold)]" aria-hidden /> أهلّة رمضان وشوال عند غروب النجف
          </h2>
          <p className="mt-2 max-w-3xl leading-8 text-[var(--muted)]">
            بحسب تقويم مواقيت الأهلة لعام ١٤٤٨هـ الصادر عن مكتب سماحة السيد السيستاني (دام ظله)،
            وهذه الحسابات توقعات فلكية لا تمثل رأي المرجعية الدينية، فبداية الشهور تعتمد على ثبوت رؤية الهلال شرعاً.
          </p>
          <div className="mt-5 grid gap-4 md:grid-cols-3">
            {CRESCENTS.map((c) => (
              <article key={c.title} className="arch relative overflow-hidden bg-[var(--night2)] px-5 pt-10 pb-5 text-white">
                <div className="starfield absolute inset-0" />
                <div className="relative">
                  <h3 className="font-amiri text-xl leading-8 font-bold text-[var(--gold-soft)]">{c.title}</h3>
                  <dl className="mt-4 space-y-2.5 text-sm">
                    {c.rows.map(([k, v]) => (
                      <div key={k} className="flex items-baseline justify-between gap-3 border-b border-white/10 pb-2">
                        <dt className="text-white/70">{k}</dt>
                        <dd className="text-end font-semibold">{v}</dd>
                      </div>
                    ))}
                  </dl>
                  <p className="mt-4 leading-7 text-[var(--gold-soft)]">{c.verdict}</p>
                </div>
              </article>
            ))}
          </div>
        </section>

        {/* ---------- Occasions ---------- */}
        <section aria-label="مناسبات الشهرين" className="mt-14">
          <h2 className="font-amiri flex items-center gap-2 text-3xl font-bold text-[var(--night)]">
            <Sunrise className="text-[var(--gold)]" aria-hidden /> مناسبات الشهرين
          </h2>
          <div className="mt-5 grid gap-4 sm:grid-cols-2">
            {(["شعبان", "رمضان"] as const).map((m) => (
              <div key={m} className="rounded-2xl border border-[var(--line)] bg-[var(--paper2)] p-5">
                <h3 className="font-amiri text-2xl font-bold text-[var(--night)]">{m}</h3>
                <ul className="mt-3 space-y-1">
                  {DAYS.map((d, i) => ({ d, i }))
                    .filter(({ d }) => d.month === m && occasionOf(d))
                    .map(({ d, i }) => (
                      <li key={d.date}>
                        <button
                          type="button"
                          onClick={() => pick(i, true)}
                          className="flex w-full items-baseline gap-3 rounded-lg px-2 py-2 text-start hover:bg-[#faf3df]"
                        >
                          <span className="shrink-0 font-bold text-[var(--teal)]">{d.hijri}</span>
                          <span className="min-w-0 [overflow-wrap:anywhere]">{occasionOf(d)}</span>
                          <span className="ms-auto shrink-0 text-xs text-[var(--muted)]">{d.greg}</span>
                        </button>
                      </li>
                    ))}
                </ul>
              </div>
            ))}
          </div>
          <p className="mt-3 text-sm leading-7 text-[var(--muted)]">
            ليلة النصف من شعبان مساء السبت ٢٣ كانون الثاني ٢٠٢٧، وليالي القدر: ليلة ١٩ مساء الجمعة ٢٦ شباط،
            وليلة ٢١ مساء الأحد ٢٨ شباط، وليلة ٢٣ مساء الثلاثاء ٢ آذار ٢٠٢٧.
          </p>
        </section>

        {/* ---------- Method & sources ---------- */}
        <section aria-label="طريقة الحساب والمصادر" className="mt-14 rounded-2xl border border-[var(--line)] bg-[var(--paper2)] p-5 sm:p-7">
          <h2 className="font-amiri text-3xl font-bold text-[var(--night)]">طريقة الحساب والمصادر</h2>
          <ul className="mt-4 list-disc space-y-2 ps-5 leading-8 text-[var(--ink)]/90">
            <li>الأوقات محسوبة لأفق مدينة النجف الأشرف بتوقيت بغداد، بزاوية فجر ١٧٫٧ درجة وزاوية مغرب ٤٫٥ درجة.</li>
            <li>الإمساك قبل وقت الفجر بعشر دقائق احتياطاً، والمغرب وقت ذهاب الحمرة المشرقية بعد غروب الشمس.</li>
            <li>منتصف الليل الشرعي هو منتصف المدة بين غروب الشمس وطلوع فجر اليوم التالي.</li>
            <li>بدايات الشهور ونهاياتها بحسب تقويم مواقيت الأهلة لمكتب سماحة السيد السيستاني (دام ظله الوارف)، وهي توقعات فلكية؛ فالثبوت الشرعي يعتمد على رؤية الهلال.</li>
          </ul>
          <div className="mt-6 grid gap-3 sm:grid-cols-2">
            <a
              href="https://najaf.click/prayer-times"
              target="_blank"
              rel="noopener"
              className="flex items-center justify-between gap-3 rounded-xl border border-[var(--line)] bg-[var(--paper)] px-4 py-3 font-medium hover:border-[var(--gold)]"
            >
              <span>مواقيت الصلاة اليوم<span className="block text-xs font-normal text-[var(--muted)]">najaf.click — لمعايرة أوقات النجف المنشورة</span></span>
              <ExternalLink size={16} className="shrink-0 text-[var(--gold)]" aria-hidden />
            </a>
            <a
              href="https://ridefly.com.iq/guides/ramadan-in-iraq/"
              target="_blank"
              rel="noopener"
              className="flex items-center justify-between gap-3 rounded-xl border border-[var(--line)] bg-[var(--paper)] px-4 py-3 font-medium hover:border-[var(--gold)]"
            >
              <span className="[overflow-wrap:anywhere]">متى رمضان 2027 في العراق؟ الموعد المتوقع وكم بقي عليه – RideFly<span className="block text-xs font-normal text-[var(--muted)]">نقلاً عن تقويم مواقيت الأهلة ١٤٤٨هـ لمكتب السيد السيستاني</span></span>
              <ExternalLink size={16} className="shrink-0 text-[var(--gold)]" aria-hidden />
            </a>
          </div>
        </section>

        <footer className="mt-10 text-center text-sm leading-7 text-[var(--muted)]">
          <p className="font-amiri text-lg text-[var(--night)]">تقبّل الله صيامكم وقيامكم، وكل عام وأنتم بخير</p>
          <p>إمساكية شعبان ورمضان ١٤٤٨هـ — أفق النجف الأشرف</p>
        </footer>
      </main>
    </div>
  );
}
