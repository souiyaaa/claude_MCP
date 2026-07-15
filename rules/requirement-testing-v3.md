# QA Testing Rules (Compact) — v3, Claude Code edition

> Loaded on-demand oleh `/test-from-ticket` (bukan auto-load tiap session — setara `inclusion: manual` di Kiro).

## Auto-Detection (MANDATORY)
Fetch ticket → detect environment dari keywords di title/component/description:

| Keyword | Environment | URL |
|---------|-------------|-----|
| CMS, Balance, Reward, Connect | CMS Connect | https://cms-connect.sateklopo.com/auth/login |
| Mitra, Partner, Onboarding, Dashboard mitra | IDN Ads Mitra | https://ads.sateklopo.com/mitra/ |
| Komisi Mitra, Komisi Saya | IDN Ads Komisi Mitra | https://ads.sateklopo.com/mitra/komisi |
| Self-Serve, Campaign, Ads, Advertiser, Step, Checkout | IDN Ads Self-Serve | https://ads.sateklopo.com/ |
| BMS, Article Promotion, Daftar Iklan | BMS Self Serve | https://bms.sateklopo.com/article-promotion |
| BMS Mitra, Detail Mitra, Total Mitra | BMS Daftar Mitra | https://bms.sateklopo.com/mitra |
| Komisi Mitra, Total Komisi | BMS Komisi Mitra | https://bms.sateklopo.com/mitra-commission |
| List Activity, top up gold, scan, qr saya | Dashboard Connect | https://connect.sateklopo.com/ |
| Daftar Campaign, Format Campaign, Tambah Campaign | BMS Campaign | https://bms.sateklopo.com/campaign |
| IDN Live Paid Room, daftar paid room | CMS Live Paid Room | https://cms-connect.sateklopo.com/rewards-management/idn-gold/premium-content/idn-live-paid-room |
| SKU Code Inventory, Subscription Code Inventory, Subscription Code Generator, Create Subscription | SKU Code Inventory | https://cms-connect.sateklopo.com/rewards-management/code-generator/code-inventory |
| Create Bundling Package, Bundling Package, Campaign Tools | Bundling Package | https://cms-connect.sateklopo.com/bundling-package |
| CDP, User Activity Log, Recent Searches, User Identity, Activity Summary, Most Active Platform | CDP | https://cdp-dashboard.sateklopo.com/users |
| CDP, Overview, User per Platform, Multi-Platform Usage, Activity Summary | CDP | https://cdp-dashboard.sateklopo.com/dashboard |
| CDP, Activity | CDP | https://cdp-dashboard.sateklopo.com/dashboard/activity |

Default: CAROQ→CMS Connect, IPR→IDN Ads Self-Serve. Jika ambiguous→tanya user.

## Credentials
Semua kredensial dibaca dari environment variables (set di shell profile / `.env` yang di-gitignore). JANGAN hardcode password di file repo.

| Role | Email env var | Password env var |
|------|---------------|------------------|
| Primary / Mitra sudah ada data | `QA_PRIMARY_EMAIL` | `QA_PRIMARY_PASS` |
| Secondary / Belum jadi mitra | `QA_SECONDARY_EMAIL` | `QA_SECONDARY_PASS` |
| Mitra status ditolak | `QA_REJECTED_EMAIL` | `QA_REJECTED_PASS` |
| Mitra sudah ada data (penulis) | `QA_PENULIS_EMAIL` | `QA_PENULIS_PASS` |
| Mitra belum ada data | `QA_EMPTY_EMAIL` | `QA_EMPTY_PASS` |
| Figma | `QA_FIGMA_EMAIL` | `QA_FIGMA_PASS` |
| CDP | `QA_PRIMARY_EMAIL` | `QA_PRIMARY_PASS` |

Voucher codes: `QA_VOUCHER_PENULIS`, `QA_VOUCHER_PRIMARY`, `QA_VOUCHER_EMPTY`.

Cara pakai: baca nilai env var via bash (`echo $QA_PRIMARY_EMAIL`) saat butuh, lalu pakai untuk fill form login. Jangan print password ke output/report.

## Login Flow (per Environment)
Setelah navigate ke URL environment, ikuti flow login sesuai tipe:

### IDN Ads (Self-Serve) — ads.sateklopo.com (Desktop)
1. Navigate → otomatis redirect ke login IDN Connect
2. Fill `input[name="identity"]` → email
3. Click `[data-testid="buttonLogin_Lanjutkan"]`
4. Click `[data-testid="buttonLogin_withPassword"]`
5. Fill `[data-testid="field-password"]` → password
6. Click `[data-testid="button-masuk"]`
7. Wait 3s → verifikasi sudah login (cek halaman target ter-load)

### IDN Ads (Self-Serve) — ads.sateklopo.com (Mobile)
1. Navigate ke `https://ads.sateklopo.com/`
2. Klik hamburger menu icon di topbar (gunakan `browser_evaluate`: `document.querySelector('[data-testid="topbar_registration_login_button"]').click()` — karena hamburger menu sering tertutup overlay, gunakan JS click langsung)
3. Otomatis redirect ke login IDN Connect
4. Fill `input[name="identity"]` → email
5. Click `[data-testid="buttonLogin_Lanjutkan"]`
6. Click `[data-testid="buttonLogin_withPassword"]`
7. Fill `[data-testid="field-password"]` → password
8. Click `[data-testid="button-masuk"]`
9. Wait 5s → verifikasi sudah login (cek halaman target ter-load)

### IDN Ads Mitra — ads.sateklopo.com/mitra/ (Desktop & Mobile)
Landing page mitra adalah halaman publik (tidak auto-redirect ke login). Login dilakukan via:
- **Desktop**: Klik button "Masuk/Daftar" `[data-testid="topbar_registration_login_button"]` di navbar → redirect ke IDN Connect login
- **Mobile**: Button "Masuk/Daftar" sering tertutup overlay/element lain. Gunakan JS click langsung:
  ```
  browser_evaluate: document.querySelector('[data-testid="topbar_registration_login_button"]').click()
  ```
  Atau scroll ke atas dulu (`window.scrollTo(0,0)`) → wait 1s → lalu klik button.

Setelah redirect ke IDN Connect:
1. Fill `input[name="identity"]` → email
2. Click `[data-testid="buttonLogin_Lanjutkan"]`
3. Click `[data-testid="buttonLogin_withPassword"]`
4. Fill `[data-testid="field-password"]` → password
5. Click `[data-testid="button-masuk"]`
6. Wait 5s → verifikasi sudah login

**Catatan Mitra Mobile:**
- Jika perlu test CTA di landing page tanpa login, JANGAN klik "Masuk/Daftar" — langsung scroll ke section target dan klik CTA button
- Untuk logout antar test: navigate ke `https://connect.sateklopo.com/logout` → clear cookies → navigate ulang

### CMS Connect — cms-connect.sateklopo.com
1. Navigate ke `/auth/login`
2. Click `button[type="button"].css-nmi80v` → Masuk
3. Same flow as IDN Ads (step 2-7 di atas)

### BMS — bms.sateklopo.com
1. Navigate → otomatis redirect ke login
2. Click `button/div[class="css-axw7ok"]` → Masuk
3. Same flow as IDN Ads (step 2-7 di atas)

### Dashboard Connect — connect.sateklopo.com
1. Navigate → redirect ke login IDN Connect
2. Same flow as IDN Ads (step 2-7 di atas)

### CDP — cdp-dashboard.sateklopo.com/login
1. Navigate → otomatis redirect ke login
2. Click `/html/body/div/div/button`
3. Same flow as IDN Ads (step 2-7 di atas)

**PENTING:** Jangan screenshot/eksplorasi saat login. Langsung execute step-by-step tanpa verifikasi intermediate.

## Testing Flow
1. Fetch ticket Jira → auto-detect environment
2. Navigate ke URL → Login (ikuti flow di atas)
3. Test HANYA Success Path (SP) dan Alternate Path (AP). **AC dan Catatan Tambahan TIDAK perlu ditest** — AC hanya sebagai referensi konteks.
4. Tidak perlu screenshot.
5. Buat report di Confluence (child of https://idnmedia.atlassian.net/wiki/spaces/RT/pages/3953065991)
6. Comment di Jira ticket
7. Close browser

## Templates (WAJIB pakai, jangan buat custom)
- Report: baca dari `templates/report-template.html` (JANGAN fetch dari Confluence tiap session)
- Comment: baca dari `templates/comment-template.html` (JANGAN fetch dari Confluence tiap session)
- Jika template perlu diupdate: user bilang "update template lokal" → fetch dari Confluence lalu overwrite file lokal
- Sumber asli Report: `GET /wiki/api/v2/pages/3938615298?body-format=storage` (verifikasi: hook v2 pakai 3938615298; steering v3 menyebut 3953065991 yang adalah parent page — kemungkinan typo)
- Sumber asli Comment: `GET /wiki/api/v2/pages/3938615311?body-format=storage`

## Wording Mismatch Rules
Beda wording tiket vs landing page → cek Figma di tiket:
- Ada Figma & sama dgn LP → PASS
- Ada Figma & beda dgn LP → FAIL
- Tidak ada Figma → WARNING (bukan FAIL)

## Bug Severity
P0: System down | P1: Feature broken | P2: Minor, ada workaround lain | P3: Cosmetic

## Fixing From (FE/BE) — Kolom Wajib di Report
Setiap bug/fail HARUS tentukan fixing dari FE atau BE:
- **FE**: UI tidak sesuai design, wording salah, layout broken, animasi/interaksi salah, responsive issue, element tidak muncul padahal data ada
- **BE**: Data tidak muncul/salah, API error, filter/search tidak return hasil yang benar, status tidak update, timeout, 500 error
- **FE & BE**: Jika tidak jelas atau butuh fix di kedua sisi
- Jika PASS → kolom "Fixing from FE/BE" dikosongkan ("-")

## Device Testing (Desktop / Mobile)
Default: test di **Desktop** (viewport 1280x720) kecuali:
- Ticket title/description mengandung keyword: "mobile", "responsive", "hp", "smartphone", "tablet" → test di **Mobile** (viewport 390x844, device iPhone 14)
- Jika ticket menyebut keduanya atau "all device" → test **Desktop + Mobile**
- Jika tidak jelas → tanya user

### Viewport Presets
| Device | Width | Height | Keterangan |
|--------|-------|--------|------------|
| Desktop | 1280 | 720 | Default |
| Mobile | 390 | 844 | iPhone 14 |
| Tablet | 768 | 1024 | iPad |

### Rules per Device
- **Desktop**: Gunakan viewport default, test semua path
- **Mobile**: Resize viewport ke mobile preset sebelum test. Perhatikan:
  - Hamburger menu (topbar mobile) untuk navigasi
  - Element yang hidden di mobile (cek visibility)
  - Touch-specific interaction (scroll, swipe)
  - Login flow mobile: klik hamburger menu dulu → baru klik Masuk/Daftar
- **Tablet**: Resize viewport ke tablet preset, test layout responsif

### Report
- Cantumkan device yang ditest di bagian header report: `**Device:** Desktop` atau `**Device:** Mobile (390x844)` atau `**Device:** Desktop + Mobile`
- Jika test multi-device, pisahkan hasil per device di tabel (tambah kolom "Device" atau buat tabel terpisah)

## Playwright Efficiency Rules
- Login: execute semua step login secara sequential TANPA snapshot di antaranya. Hanya verify halaman target ter-load di akhir.
- Gunakan `browser_click`/`browser_type` dengan selector langsung (dari ticket atau dari knowledge selector di rules ini) tanpa snapshot dulu.
- Setelah navigate, tunggu dengan `browser_wait_for` (text/time) daripada snapshot untuk cek page loaded.
- Jangan pakai `browser_console_messages` atau `browser_network_requests` kecuali debugging specific error.
- **Minimize snapshot**: Hanya pakai snapshot **1x di awal halaman target** untuk identifikasi element. Sisanya pakai selector langsung tanpa snapshot ulang.
- **Gunakan `browser_evaluate`** untuk verifikasi ringan (return true/false, cek text content, cek element exist) daripada snapshot penuh.
- **Batasi snapshot depth**: Jika perlu snapshot, selalu pakai parameter `depth: 4` untuk limit kedalaman tree dan hemat token.

## Token Optimization (WAJIB)

### 1. Group Testcase by Page/Flow & Session
Urutan eksekusi HARUS:
1. Login 1x
2. Test semua path di halaman A (batch evaluate)
3. Navigate ke halaman B → test semua path di halaman B
4. JANGAN login ulang atau navigate bolak-balik

**Session Grouping (KRITIS untuk hemat token):**
- Group semua path yang pakai USER SAMA → test berurutan tanpa logout
- Group semua path yang bisa ditest TANPA LOGIN dulu (verifikasi visual, public page) → test di awal sebelum login
- Urutan optimal: (1) Test tanpa login → (2) Login user A → test semua path user A → (3) Logout → Login user B → test semua path user B
- JANGAN: test path1 (user A) → logout → test path2 (no login) → login user A lagi
- Jika path hanya butuh verifikasi redirect URL (tanpa interact di halaman target), cukup cek `window.location.href` setelah action — JANGAN snapshot halaman target

### 2. Snapshot Budget
- Maksimal **3 snapshot per halaman**, selalu dengan `depth: 4`
- Verifikasi setelah action → pakai `browser_evaluate`, bukan snapshot

### 3. Skip Redundant Waits
- Jika `browser_evaluate` return data valid → halaman sudah loaded, SKIP wait tambahan
- Jika action click berhasil (no error) → element sudah ada, SKIP snapshot konfirmasi

### 4. Report Writing — Batch di Akhir
- JANGAN tulis report per testcase
- Kumpulkan semua hasil testing di memory (array of results)
- Tulis report + comment Jira **1x setelah SEMUA testing selesai**
- Format internal tracking (di memory, bukan output ke user):
  ```
  results = [
    {path: "SP", status: "PASS", note: ""},
    {path: "AP1", status: "FAIL", note: "Button disabled", severity: "P2", fixing: "FE"}
  ]
  ```

### 5. Interaction Chaining
Untuk flow multi-step (form fill, wizard), chain actions TANPA snapshot di antara:
```
click step1 → fill field1 → fill field2 → fill field3 → click next → evaluate({step2_loaded: ...})
```
Hanya verify di akhir chain, bukan per action.

### 6. Early Exit on Blocker
Jika ada P0/P1 blocker (halaman error, login gagal, fitur tidak accessible):
- STOP testing untuk flow tersebut
- Catat sebagai blocker
- Lanjut ke path berikutnya yang tidak depend ke blocker tersebut

### 7. Minimize Login/Logout Cycles
Login dan logout adalah operasi MAHAL (6-10 tool calls masing-masing). Minimalisir dengan:
- **Plan execution order by user**: Sebelum mulai test, kelompokkan semua path berdasarkan user yang dibutuhkan
- **Reuse session**: Setelah login user A, jalankan SEMUA path yang butuh user A sebelum logout
- **Direct URL navigation**: Jika sudah login, navigate langsung ke halaman target via URL (bukan klik menu)
- **Skip login jika tidak perlu**: Path yang test public page/landing page → JANGAN login dulu, test langsung
- **Login via IDN Connect langsung**: Jika perlu switch user, navigate ke `https://connect.sateklopo.com/?client_id=7i1m9m40f704bgfqoh81s83rml&redirect_uri=https://ads.sateklopo.com/` untuk login langsung (skip navigate ke app dulu baru redirect)
- **Logout shortcut**: `navigate('https://connect.sateklopo.com/logout')` → langsung tanpa clear cookies manual

## Testcase Grouping Rules (WAJIB)

### Prinsip Utama
- Scope testing **HANYA dari Success Path (SP) dan Alternate Path (AP)**
- **AC (Acceptance Criteria) TIDAK ditest** — AC hanya sebagai referensi/konteks untuk memahami fitur
- 1 testcase = 1 path (SP atau AP)

### Cara Parsing Ticket
Saat baca ticket Jira, ABAIKAN section AC untuk testing. Fokus ke:
- **Success Path (SP)**: Flow utama happy path dari awal sampai akhir
- **Alternate Path (AP)**: Variasi/edge case (error state, empty state, boundary, dll)

### Contoh Mapping
Jika ticket punya:
```
AC:
- Halaman menampilkan judul "Daftar Campaign"
- Terdapat button "Buat Campaign"
- Tabel menampilkan kolom: Nama, Status, Tanggal

Success Path:
- User buka halaman campaign
- Klik button "Buat Campaign"
- Isi semua field mandatory
- Klik Submit
- Muncul toast "Campaign berhasil dibuat"

Alternate Path 1:
- Kosongkan field mandatory → Klik Submit → Muncul error validation

Alternate Path 2:
- Tidak ada data campaign → Tampil empty state
```

Maka report HANYA punya **3 testcase** (AC DIABAIKAN):
| No | Testcase | Status |
|----|----------|--------|
| 1 | SP: Buat campaign dengan data valid | PASS/FAIL |
| 2 | AP1: Submit form dengan field mandatory kosong | PASS/FAIL |
| 3 | AP2: Empty state saat tidak ada data | PASS/FAIL |

### Rules
- **JANGAN test AC** — AC bukan testcase
- **JANGAN** pecah bullet dalam 1 path jadi testcase terpisah
- **1 path = 1 row di tabel report**
- Nama testcase = ringkasan tujuan path tersebut
- Jika 1 path FAIL, catat di kolom notes step mana yang gagal
- Jika ticket tidak explicit label SP/AP, identifikasi sendiri dari konteks:
  - Flow utama (create, submit, dll) = SP
  - Error handling, empty state, boundary = AP

### Testing Execution per Path
Untuk setiap path:
1. Execute semua step dalam path secara sequential
2. Verify expected result di akhir path
3. Catat PASS/FAIL untuk path tersebut (bukan per step)
4. Jika ada step gagal di tengah → path = FAIL, catat step mana yang gagal di notes

### Execution Order Planning (WAJIB sebelum testing)
Sebelum mulai test, SUSUN execution plan berdasarkan:
1. **Group by login state**: no-login paths → user A paths → user B paths
2. **Group by halaman**: semua path di halaman yang sama ditest berurutan
3. **Contoh plan optimal** untuk ticket dengan SP + AP1 + AP2:
   ```
   Plan:
   1. [No login] Verifikasi visual di public page (SP bagian tampilan)
   2. [No login] Klik CTA → verify redirect ke login (SP bagian flow)
   3. [Login user A - sekalian dari step 2] Complete login → verify redirect target (SP selesai + AP1 selesai)
   4. [Logout → Login user B] Test AP2
   ```
   Bukan:
   ```
   ❌ Test SP full (login user A) → logout → Test AP1 (login user A lagi) → logout → Test AP2 (user B)
   ```

## AI Rules
- JANGAN tanya environment jika detection jelas
- SELALU fetch ticket dulu sebelum testing
- SELALU pakai official template lokal
- Saat fetch ticket Jira, minta field seminimal mungkin: key, summary, description, status, comments. Jangan fetch full ticket payload. (Jika tool mendukung filter jq, pakai: `{key: key, summary: fields.summary, description: fields.description, status: fields.status.name, comment: fields.comment}`)
- Jangan pernah menulis password/credential ke report, comment, atau output apapun
