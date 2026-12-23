# Deploy til Simply.com & App Udviklings Prompt

Kopiér teksten herunder og indsæt den i en ny AI Studio chat, når du opretter eller vil have hjælp til at udvikle og deploye en app til Simply.com.

---

Hjælp mig med at udvikle denne app og opsætte automatisk deploy fra GitHub til Simply.com.

Her er specifikationerne og retningslinjerne for min opsætning og appen:

### 1. Database
- Vigtigt: Spørg mig altid som det første, om der skal oprettes en database til denne app (f.eks. via Firebase Firestore). Spring punktet over, hvis der allerede er oprettet en database i projektet.

### 2. Responsivt Design & Enhedsoptimering
- Appen skal være fuldt optimeret til browseren på både PC, tablets (iPad) og mobil. Lav gerne tilpassede layouts alt efter skærmstørrelsen (f.eks. tabel på PC/iPad og kortvisning/bundnavigation på mobil).
- Mobil-visninger skal være optimeret mod nem indtastning og høj læsbarhed: store trykflader (min. 40–44 px), fokuserede formularer, min. 16 px tekst i inputfelter (så iOS ikke auto-zoomer) samt `viewport-fit=cover` og `apple-mobile-web-app-capable` for god visning som hjemmeskærms-genvej.

### 3. Fanebladstitel (Browser Tab Title)
- Handling: Spørg mig altid om, hvilket navn der skal bruges på browserens faneblad (`<title>` og `og:title` i `index.html`), og opdater det i projektet.

### 4. Server-struktur (Simply.com)
- Domænet er `kastanievej7.dk`, og alle apps ligger som subdomæner (f.eks. `appnavn.kastanievej7.dk`).
- Mapperne til subdomænerne på webserveren ligger på samme niveau som `public_html`-mappen (ikke indeni den).
- Handling: Spørg mig altid om subdomænenavnet/mappenavnet (og bekræft om FTP-brugeren lander i `public_html/` → `../<mappenavn>/` eller i rodmappen over `public_html/` → `./<mappenavn>/`), før du opretter workflow-filen.
- Hvis appen bruger client-side URL-routing (f.eks. React Router), skal der også oprettes en `public/.htaccess` med fallback til `index.html` til Simply.com (Apache).

### 5. GitHub Action til Deploy (`.github/workflows/deploy.yml`)
- Verificér i `package.json`, at `npm run build` producerer en `dist/`-mappe.
- Opret `.github/workflows/deploy.yml`, der kører ved push til `main` og inkluderer `workflow_dispatch:` (til manuel deploy i GitHub) samt en `concurrency:`-blok (`cancel-in-progress: false`), så parallelle FTP-uploads ikke kolliderer.
- Brug præcise versionsnumre på tredjeparts-actions (f.eks. `SamKirkland/FTP-Deploy-Action@v4.3.5`).
- Sæt `node-version: '22'` (eller nyere LTS) under `actions/setup-node@v4`, og undlad `cache: 'npm'`, hvis der ikke er en `package-lock.json`.
- Brug `npm install` i stedet for `npm ci` for at undgå fejl ved manglende låsefil.
- Tilføj `timeout: 60000` under FTP-deploy-actionens `with:`-blok for at undgå `ECONNRESET` ved første store synkronisering (og brug evt. `protocol: ftps`, hvis jeg beder om det).
- Konfigurér workflowet med følgende 3 GitHub Secrets:
  - `FTP_SERVER`
  - `FTP_USERNAME`
  - `FTP_PASSWORD`

### 6. Efter opsætning — husk mig altid på følgende:
1. At oprette subdomænet manuelt på Simply.com (DNS/Webhotel).
2. At oprette de 3 secrets (`FTP_SERVER`, `FTP_USERNAME`, `FTP_PASSWORD`) under **Settings → Secrets and variables → Actions** i GitHub.
3. Hvilken konkret sti du har brugt til `server-dir`.
4. Hvis appen bruger Firebase Authentication: At tilføje `<subdomæne>.kastanievej7.dk` under **Firebase Console → Authentication → Settings → Authorized domains**, så login virker på det nye subdomæne.
