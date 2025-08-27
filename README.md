# Panchang-calender
<br>
import React, { useEffect, useMemo, useState } from "react";

/**
 * Panchang Calendar – Mini Project
 * ------------------------------------------------------------
 * Features:
 *  - Select a date and (optionally) location (country defaults to IN)
 *  - Shows: Tithi, Nakshatra, Festivals/Holidays
 *  - Integrates a FREE API (Calendarific) for festivals/holidays
 *  - Optional Panchang API integration (plug your own key+endpoint)
 *  - Clean, modular, and commented code in a single React file for easy review
 *
 * How to run locally:
 *  1) Create a new React app (Vite or CRA). Example with Vite:
 *     - npm create vite@latest panchang-app -- --template react
 *     - cd panchang-app && npm install && npm run dev
 *  2) Replace App.jsx contents with this file’s default export OR import <PanchangApp /> in your App.jsx.
 *  3) (Optional) Tailwind: If Tailwind isn’t set up, the app will still work; styles just use utility classes.
 *  4) Set the Calendarific API key in the Settings panel to fetch real festivals.
 *  5) (Optional) Set a Panchang API base URL + key if you have one (e.g., VedicRishi/DrikPanchang paid APIs).
 *
 * Deploy hints (Netlify/Vercel):
 *  - Push to GitHub, then import the repo on Netlify/Vercel. Set env vars there (CALENDARIFIC_API_KEY, etc.).
 *
 * NOTE: For demonstration without paid Panchang APIs, this app includes a Demo mode for Tithi/Nakshatra.
 */

// ------------------------- Types -------------------------
const DEFAULT_COUNTRY = "IN"; // India

// Shape for Panchang data
function makeEmptyPanchang() {
  return {
    tithi: null,
    nakshatra: null,
    sunrise: null,
    sunset: null,
    notes: null,
    source: "none",
  };
}

// ------------------------- Utilities -------------------------
function fmtISO(d) {
  try {
    return new Date(d).toISOString().slice(0, 10);
  } catch {
    return "";
  }
}

function getYMD(dateStr) {
  const d = new Date(dateStr);
  return { y: d.getFullYear(), m: d.getMonth() + 1, day: d.getDate() };
}

// Demo Panchang data (used if no Panchang API is configured)
function getDemoPanchang(dateStr) {
  // Rotating sample data so any date shows *something* in demo mode
  const samples = [
    { tithi: "Shukla Pratipada", nakshatra: "Ashwini" },
    { tithi: "Shukla Dwitiya", nakshatra: "Bharani" },
    { tithi: "Shukla Tritiya", nakshatra: "Krittika" },
    { tithi: "Shukla Chaturthi", nakshatra: "Rohini" },
    { tithi: "Shukla Panchami", nakshatra: "Mrigashirsha" },
    { tithi: "Shukla Shashti", nakshatra: "Ardra" },
    { tithi: "Shukla Saptami", nakshatra: "Punarvasu" },
  ];
  const d = new Date(dateStr);
  const idx = (d.getFullYear() + d.getMonth() + d.getDate()) % samples.length;
  return {
    tithi: samples[idx].tithi,
    nakshatra: samples[idx].nakshatra,
    sunrise: "06:00",
    sunset: "18:30",
    notes: "Demo mode – plug a Panchang API for accurate values.",
    source: "demo",
  };
}

// ------------------------- API Clients -------------------------
async function fetchCalendarific({ apiKey, country, dateStr, signal }) {
  // Calendarific free API docs: https://calendarific.com/
  // Endpoint supports filtering by year/month/day to get holidays for a date
  const { y, m, day } = getYMD(dateStr);
  const url = new URL("https://calendarific.com/api/v2/holidays");
  url.searchParams.set("api_key", apiKey);
  url.searchParams.set("country", country);
  url.searchParams.set("year", String(y));
  url.searchParams.set("month", String(m));
  url.searchParams.set("day", String(day));

  const res = await fetch(url.toString(), { signal });
  if (!res.ok) throw new Error(`Calendarific error: ${res.status}`);
  const data = await res.json();
  const holidays = (data?.response?.holidays ?? []).map((h) => ({
    name: h.name,
    description: h.description,
    type: Array.isArray(h.type) ? h.type.join(", ") : h.type,
    locations: h.locations,
  }));
  return holidays;
}

async function fetchPanchang({ baseUrl, apiKey, dateStr, lat, lon, tz, signal }) {
  // Generic Panchang API caller. Many providers require POST with date, coordinates, and tz.
  // Example (pseudo): `${baseUrl}/panchang?date=${dateStr}&lat=${lat}&lon=${lon}&tz=${tz}&api_key=${apiKey}`
  // Since providers differ, we keep this generic and expect a response with tithi/nakshatra.
  // If you don’t have an API, use demo mode.

  // This is a placeholder illustrating expected response shape.
  const res = await fetch(`${baseUrl}?date=${dateStr}&lat=${lat}&lon=${lon}&tz=${encodeURIComponent(tz)}&key=${apiKey}`, { signal });
  if (!res.ok) throw new Error(`Panchang API error: ${res.status}`);
  const data = await res.json();

  // Try to map common fields safely
  return {
    tithi: data?.tithi?.name || data?.data?.tithi || data?.tithi || null,
    nakshatra: data?.nakshatra?.name || data?.data?.nakshatra || data?.nakshatra || null,
    sunrise: data?.sunrise || data?.data?.sunrise || null,
    sunset: data?.sunset || data?.data?.sunset || null,
    notes: "Live Panchang data",
    source: "api",
  };
}

// ------------------------- UI Components -------------------------
function Section({ title, children }) {
  return (
    <div className="rounded-2xl bg-white/70 shadow p-4 md:p-6 border border-gray-100">
      <h2 className="text-lg md:text-xl font-semibold mb-3">{title}</h2>
      {children}
    </div>
  );
}

function Labeled({ label, children }) {
  return (
    <label className="flex flex-col gap-1">
      <span className="text-sm text-gray-600">{label}</span>
      {children}
    </label>
  );
}

function Field({ value, placeholder }) {
  return (
    <div className="px-3 py-2 rounded-xl bg-gray-50 border border-gray-200 text-gray-800 min-h-[42px] flex items-center">
      {value ? <span>{value}</span> : <span className="text-gray-400">{placeholder}</span>}
    </div>
  );
}

function Pill({ children }) {
  return (
    <span className="inline-flex items-center px-3 py-1 rounded-full bg-gray-100 border border-gray-200 text-sm">
      {children}
    </span>
  );
}

// ------------------------- Main App -------------------------
export default function PanchangApp() {
  const [dateStr, setDateStr] = useState(fmtISO(new Date()));
  const [country, setCountry] = useState(DEFAULT_COUNTRY);
  const [lat, setLat] = useState(28.6139); // New Delhi lat
  const [lon, setLon] = useState(77.2090); // New Delhi lon
  const [tz, setTz] = useState(Intl.DateTimeFormat().resolvedOptions().timeZone || "Asia/Kolkata");

  // Settings / Keys
  const [calendarificKey, setCalendarificKey] = useState("");
  const [panchangBaseUrl, setPanchangBaseUrl] = useState("");
  const [panchangKey, setPanchangKey] = useState("");
  const [useDemoPanchang, setUseDemoPanchang] = useState(true);

  // Data
  const [holidays, setHolidays] = useState([]);
  const [panchang, setPanchang] = useState(makeEmptyPanchang());
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState("");

  const canFetchCalendarific = useMemo(() => Boolean(calendarificKey?.trim()), [calendarificKey]);
  const canFetchPanchang = useMemo(
    () => Boolean(panchangBaseUrl?.trim() && panchangKey?.trim()),
    [panchangBaseUrl, panchangKey]
  );

  useEffect(() => {
    let aborted = false;
    const ac = new AbortController();

    async function run() {
      setLoading(true);
      setError("");

      try {
        // 1) Panchang (tithi/nakshatra)
        if (useDemoPanchang || !canFetchPanchang) {
          setPanchang(getDemoPanchang(dateStr));
        } else {
          const p = await fetchPanchang({
            baseUrl: panchangBaseUrl,
            apiKey: panchangKey,
            dateStr,
            lat,
            lon,
            tz,
            signal: ac.signal,
          });
          if (!aborted) setPanchang(p);
        }

        // 2) Festivals / Holidays (Calendarific)
        if (canFetchCalendarific) {
          const items = await fetchCalendarific({
            apiKey: calendarificKey,
            country,
            dateStr,
            signal: ac.signal,
          });
          if (!aborted) setHolidays(items);
        } else {
          setHolidays([]);
        }
      } catch (e) {
        if (!aborted) setError(e.message || "Something went wrong");
      } finally {
        if (!aborted) setLoading(false);
      }
    }

    run();
    return () => {
      aborted = true;
      ac.abort();
    };
  }, [dateStr, country, lat, lon, tz, canFetchCalendarific, canFetchPanchang, useDemoPanchang]);

  return (
    <div className="min-h-screen bg-gradient-to-br from-orange-50 to-amber-100 text-gray-900">
      <div className="max-w-5xl mx-auto px-4 py-6 md:py-10">
        {/* Header */}
        <header className="mb-6 md:mb-10 flex items-center justify-between gap-4">
          <div>
            <h1 className="text-2xl md:text-3xl font-bold">🗓️ Panchang – Indian Calendar</h1>
            <p className="text-gray-600">Tithi • Nakshatra • Festivals</p>
          </div>
          <a
            href="https://calendarific.com/"
            target="_blank"
            rel="noreferrer"
            className="text-sm underline text-blue-700 hover:text-blue-900"
          >
            Calendarific API
          </a>
        </header>

        {/* Controls */}
        <Section title="Select Date & Location">
          <div className="grid md:grid-cols-3 gap-4">
            <Labeled label="Date">
              <input
                type="date"
                value={dateStr}
                onChange={(e) => setDateStr(e.target.value)}
                className="px-3 py-2 rounded-xl border border-gray-300 bg-white"
              />
            </Labeled>

            <Labeled label="Country (for holidays)">
              <input
                type="text"
                value={country}
                onChange={(e) => setCountry(e.target.value.toUpperCase())}
                className="px-3 py-2 rounded-xl border border-gray-300 bg-white"
                placeholder="IN"
              />
            </Labeled>

            <div className="grid grid-cols-2 gap-4">
              <Labeled label="Latitude">
                <input
                  type="number"
                  step="0.0001"
                  value={lat}
                  onChange={(e) => setLat(parseFloat(e.target.value))}
                  className="px-3 py-2 rounded-xl border border-gray-300 bg-white"
                />
              </Labeled>
              <Labeled label="Longitude">
                <input
                  type="number"
                  step="0.0001"
                  value={lon}
                  onChange={(e) => setLon(parseFloat(e.target.value))}
                  className="px-3 py-2 rounded-xl border border-gray-300 bg-white"
                />
              </Labeled>
            </div>

            <Labeled label="Time Zone">
              <input
                type="text"
                value={tz}
                onChange={(e) => setTz(e.target.value)}
                className="px-3 py-2 rounded-xl border border-gray-300 bg-white"
                placeholder="Asia/Kolkata"
              />
            </Labeled>
          </div>
        </Section>

        {/* Panchang + Festivals */}
        <div className="grid md:grid-cols-2 gap-6 my-6">
          <Section title="Panchang (Tithi & Nakshatra)">
            <div className="flex items-center gap-2 mb-4">
              <Pill>{panchang.source === "demo" ? "Demo Mode" : "Live"}</Pill>
              {panchang.notes && <span className="text-sm text-gray-500">{panchang.notes}</span>}
            </div>

            <div className="grid gap-3">
              <div>
                <span className="text-sm text-gray-500">Tithi</span>
                <Field value={panchang.tithi} placeholder="—" />
              </div>
              <div>
                <span className="text-sm text-gray-500">Nakshatra</span>
                <Field value={panchang.nakshatra} placeholder="—" />
              </div>
              <div className="grid grid-cols-2 gap-3">
                <div>
                  <span className="text-sm text-gray-500">Sunrise</span>
                  <Field value={panchang.sunrise} placeholder="—" />
                </div>
                <div>
                  <span className="text-sm text-gray-500">Sunset</span>
                  <Field value={panchang.sunset} placeholder="—" />
                </div>
              </div>
            </div>
          </Section>

          <Section title="Festivals / Holidays">
            {canFetchCalendarific ? (
              <>
                {loading ? (
                  <div className="text-sm text-gray-500">Loading…</div>
                ) : holidays.length === 0 ? (
                  <div className="text-sm text-gray-500">No holidays found for this date.</div>
                ) : (
                  <ul className="space-y-3">
                    {holidays.map((h, i) => (
                      <li key={i} className="rounded-xl border border-gray-200 p-3 bg-white/60">
                        <div className="font-medium">{h.name}</div>
                        {h.type && <div className="text-xs text-gray-500">{h.type}</div>}
                        {h.description && (
                          <p className="text-sm mt-1 text-gray-700">{h.description}</p>
                        )}
                      </li>
                    ))}
                  </ul>
                )}
              </>
            ) : (
              <div className="text-sm text-gray-600">
                Add your <span className="font-medium">Calendarific API key</span> in Settings to load
                festivals/holidays for the selected date.
              </div>
            )}
          </Section>
        </div>

        {/* Settings */}
        <Section title="Settings & API Keys">
          <div className="grid md:grid-cols-2 gap-4">
            <div className="space-y-3">
              <h3 className="font-semibold">Panchang (Tithi/Nakshatra)</h3>
              <div className="flex items-center gap-2">
                <input
                  id="demo"
                  type="checkbox"
                  checked={useDemoPanchang}
                  onChange={(e) => setUseDemoPanchang(e.target.checked)}
                />
                <label htmlFor="demo" className="text-sm">Use Demo Mode (no key required)</label>
              </div>
              <Labeled label="Panchang API Base URL">
                <input
                  type="text"
                  placeholder="https://YOUR_PANCHANG_API/panchang"
                  value={panchangBaseUrl}
                  onChange={(e) => setPanchangBaseUrl(e.target.value)}
                  className="px-3 py-2 rounded-xl border border-gray-300 bg-white"
                />
              </Labeled>
              <Labeled label="Panchang API Key">
                <input
                  type="password"
                  placeholder="Paste your API key"
                  value={panchangKey}
                  onChange={(e) => setPanchangKey(e.target.value)}
                  className="px-3 py-2 rounded-xl border border-gray-300 bg-white"
                />
              </Labeled>
            </div>

            <div className="space-y-3">
              <h3 className="font-semibold">Festivals / Holidays (Calendarific – Free)</h3>
              <Labeled label="Calendarific API Key">
                <input
                  type="password"
                  placeholder="Paste your Calendarific API key"
                  value={calendarificKey}
                  onChange={(e) => setCalendarificKey(e.target.value)}
                  className="px-3 py-2 rounded-xl border border-gray-300 bg-white"
                />
              </Labeled>
              <div className="text-xs text-gray-500">
                Get a free key at calendarific.com (free tier). Use country code like <code>IN</code>.
              </div>
            </div>
          </div>

          {error && (
            <div className="mt-4 p-3 rounded-xl bg-red-50 border border-red-200 text-red-700 text-sm">
              {error}
            </div>
          )}
        </Section>

        {/* Footer */}
        <div className="mt-8 text-xs text-gray-500 flex flex-col md:flex-row gap-2 md:items-center md:justify-between">
          <div>
            Built with React. Demo Panchang values are illustrative only; connect a Panchang API for accuracy.
          </div>
          <div className="flex gap-3">
            <a
              className="underline hover:text-gray-800"
              href="https://vercel.com/new"
              target="_blank"
              rel="noreferrer"
            >
              Deploy to Vercel
            </a>
            <a
              className="underline hover:text-gray-800"
              href="https://app.netlify.com/start"
              target="_blank"
              rel="noreferrer"
            >
              Deploy to Netlify
            </a>
          </div>
        </div>
      </div>
    </div>
  );
}
