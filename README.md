# MyPhysiquePal

A single-file fitness tracker: nutrition (search a real food database, scan barcodes, estimate from photos), training (selectable PPL programs with progressive-overload hints), body-weight logging, a progress dashboard with charts, and a calendar. Sleek black-and-silver interface.

Everything lives in **`index.html`** — no build step, no framework install.

---

## Running it

**Locally / demo mode (works immediately):** open `index.html` in a browser, or serve the folder (`python3 -m http.server`). With no keys configured it runs in *local mode*: profiles and all data are stored on the device, food search uses the built-in ~140-item list, and the photo/barcode/cloud features degrade gracefully.

To go from demo to a real published app, fill in the `CONFIG` block near the top of the `<script>` in `index.html` and deploy.

```js
const CONFIG = {
  SUPABASE_URL:      "",   // enables cloud accounts
  SUPABASE_ANON_KEY: "",   // public "anon" key
  USDA_API_KEY:      ""    // enables live food search ("DEMO_KEY" works at low limits)
};
```

Each feature turns on independently — you can enable live food data without cloud accounts, or vice-versa.

---

## 1. Live food database (USDA FoodData Central)

1. Get a free key at https://fdc.nal.usda.gov/api-key-signup.html
2. Put it in `CONFIG.USDA_API_KEY`. (`"DEMO_KEY"` also works for light testing, with strict rate limits.)

Once set, the ingredient search box queries USDA live (branded + whole foods) instead of the built-in list, and pulls per-serving sizes automatically. If a request fails, it silently falls back to the built-in list.

> **Key exposure:** a front-end key is visible to users. USDA keys are free and low-risk, so this is fine for a personal/hobby app. For a public production app, proxy the request through a tiny serverless function (e.g. a Cloudflare Worker or Supabase Edge Function) that holds the key server-side.

## 2. Barcode scanning (Open Food Facts)

No key needed — barcode lookups use the free [Open Food Facts](https://world.openfoodfacts.org) API. Camera scanning uses the browser's built-in `BarcodeDetector` (Chrome/Edge/Android). Where that isn't supported (Safari/Firefox), the app shows a manual barcode-number field. Camera access requires HTTPS (GitHub Pages qualifies).

## 3. Photo calorie estimation

The photo estimator calls the Anthropic Messages API. This works out of the box inside Claude's artifact environment. On your own deployment you must route it through your **own** backend that holds an Anthropic API key — never ship an Anthropic key in front-end code. Until then the button falls back to a "add items manually" message.

## 4. Cloud accounts + cross-device sync (Supabase)

1. Create a project at https://supabase.com (free tier is fine).
2. In **Project Settings → API**, copy the **Project URL** and the **anon public** key into `CONFIG`.
3. In **Authentication → Providers**, keep **Email** enabled. For instant testing, turn *off* "Confirm email" (Authentication → Sign In / Providers) so accounts work without a confirmation step.
4. Open the **SQL Editor** and run:

```sql
-- Single key/value table; every app record is one row, scoped to a user.
create table if not exists public.kv (
  user_id    uuid not null references auth.users(id) on delete cascade,
  k          text not null,
  v          jsonb,
  updated_at timestamptz default now(),
  primary key (user_id, k)
);

alter table public.kv enable row level security;

create policy "kv_select" on public.kv for select using (auth.uid() = user_id);
create policy "kv_insert" on public.kv for insert with check (auth.uid() = user_id);
create policy "kv_update" on public.kv for update using (auth.uid() = user_id) with check (auth.uid() = user_id);
create policy "kv_delete" on public.kv for delete using (auth.uid() = user_id);
```

That's it. With `SUPABASE_URL` + `SUPABASE_ANON_KEY` set, the app shows a sign-in / create-account screen, and each user's nutrition, training, weight, and calendar sync to their account.

> **Is the anon key safe in the browser?** Yes. The anon key is designed to be public; **Row Level Security** (the policies above) is what protects data — each user can only read and write rows where `user_id` matches their own logged-in id.

**How storage maps:** the app already speaks to a key/value interface (`sget` / `sset` / `slist`). In cloud mode those functions read and write rows in the `kv` table filtered by the logged-in user, so no other app logic changes. Keys look like `mpp_day_<uid>_2026-07-12` and `mpp_meta_<uid>`.

---

## Deploy to GitHub Pages

1. Create a repo and add `index.html` (and this `README.md`) to it.
2. Commit and push to the `main` branch.
3. Repo **Settings → Pages → Build and deployment**: Source = *Deploy from a branch*, Branch = `main`, folder = `/ (root)`. Save.
4. Wait ~1 minute; your app is live at `https://<you>.github.io/<repo>/`.

GitHub Pages serves over HTTPS, which is required for camera-based barcode scanning and for Supabase auth to behave normally.

> Because `index.html` contains your keys, keep the repo **private** if you've embedded a Supabase anon key you'd rather not publish (again — it's safe with RLS, but private is tidier), and never commit an Anthropic or USDA *server* key.

---

## Progress charts

The **Progress** tab reads your logged history and draws inline SVG charts (no chart library):

- **Body weight** trend (line) — needs 2+ days with a weight logged.
- **Daily calories** (bars, last 30 logged days).
- **Training volume** per session (line).
- **Strength progress** per exercise — estimated 1-rep-max via the Epley formula `weight × (1 + reps/30)`, taking your best set each session.

---

## A note on healthy use

MyPhysiquePal is a neutral logger: it records what you enter and does **not** prescribe calorie targets or deficits. If tracking food ever starts to feel stressful or compulsive, it's completely fine to step back, and worth talking to a doctor or a registered professional. In the US, the National Alliance for Eating Disorders helpline (1-866-662-1235) offers support.

---

## File overview

| File | Purpose |
|------|---------|
| `index.html` | The entire app — UI, logic, storage layer, integrations. |
| `README.md` | This guide. |
