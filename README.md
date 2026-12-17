# TestWebApk3

Lommeregner-app til **Flutter Web og Android**, bygget og udgivet med GitHub
Actions, baseret på lommeregner-appen fra `TestWebApk`.

Overflyttet fra `TestWebApk2` (fuld git-historik og tags med). Supabase-
tabellen `public.testwebapk_beregninger` er fælles for begge projekter.

- **GitHub Pages:** `https://leifibsen.github.io/TestWebApk3/` (kræver at
  Pages aktiveres: Settings → Pages → Deploy from a branch → `gh-pages` / root,
  efter første workflow-kørsel har oprettet `gh-pages`)
- **Workflow:** `.github/workflows/build.yml` (bygger web + APK ved push til main)
- **AI-regler:** `AGENTS.md` og `GEMINI.md`
- **Secrets der skal sættes i dette repo** (Settings → Secrets and variables →
  Actions): `SUPABASE_URL` og `SUPABASE_ANON_KEY` – secrets følger ikke med ved
  kopiering mellem reposer.
- APK'en hentes under Releases eller som workflow-artifact. App-id er
  `com.example.testwebapk3`, så den kan installeres side om side med
  TestWebApk2.
