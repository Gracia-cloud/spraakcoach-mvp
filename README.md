# SpraakCoach MVP — Deployment Handleiding (Supabase + Vercel + Gemini API)

Deze projectstructuur voldoet aan alle 4 MVP-eisen:
1. **Publieke URL** via Vercel hosting (`/public/index.html`).
2. **Persistente database-opslag** via Supabase PostgreSQL (`/supabase/schema.sql`), zonder opslag van ruwe audiobestanden (NFR-1).
3. **Veilige AI-integratie via API** via een server-side Vercel Serverless Function (`/api/analyze.js`) met `gemini-2.5-flash`.
4. **Aansluiting op requirements** (FR-1 t/m FR-4 en NFR-1 t/m NFR-5 uit het portfolio BlueHeart Energy).

## Stappenplan (binnen 10 minuten live)

### Stap 1: Database inrichten in Supabase
1. Ga naar [supabase.com](https://supabase.com), maak een gratis account/project aan (bijv. `spraakcoach-mvp`).
2. Open in het linkermenu **SQL Editor** -> **New query**.
3. Plak de inhoud van `supabase/schema.sql` en klik op **Run**.
4. Ga naar **Project Settings** -> **API** en kopieer:
   - **Project URL**
   - **anon public key**
5. Open `public/index.html` en vul deze twee waarden bovenaan in bij `window.SPRAAKCOACH_CONFIG`.

### Stap 2: Gemini API-sleutel ophalen
1. Ga naar [aistudio.google.com](https://aistudio.google.com) en klik op **Get API key** -> **Create API key**.
2. Bewaar deze sleutel (deze komt straks veilig op de server in Vercel, dus NIET in `index.html`).

### Stap 3: Online zetten via GitHub & Vercel
1. Maak een nieuwe repository op [github.com](https://github.com) en upload alle bestanden uit deze map.
2. Ga naar [vercel.com](https://vercel.com), log in met GitHub en klik op **Add New Project** -> importeer jouw repository.
3. Open **Environment Variables** tijdens de setup en voeg toe:
   - Name: `GEMINI_API_KEY`
   - Value: *(jouw API-sleutel uit Google AI Studio)*
4. Klik op **Deploy**. Binnen 1 minuut krijg je jouw publieke URL (bijv. `https://spraakcoach-mvp.vercel.app`)!
