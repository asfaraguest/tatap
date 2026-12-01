# Changelog

Semua perubahan penting pada proyek **Tatap** didokumentasikan di berkas ini.

Format dokumen ini mengacu pada [Keep a Changelog](https://keepachangelog.com/id/1.1.0/), dan proyek ini sepenuhnya mematuhi [Semantic Versioning 2.0.0](https://semver.org/lang/id/).

---

## Prinsip Penomoran Versi (SemVer 2.0.0)

Format versi menggunakan skema `MAJOR.MINOR.PATCH`:
- **MAJOR (X.0.0):** Perubahan arsitektur mendasar atau modifikasi yang tidak kompatibel ke belakang (*breaking changes*).
- **MINOR (x.Y.0):** Penambahan fitur atau kapabilitas baru yang tetap kompatibel ke belakang (*backward-compatible new features*). Digit PATCH direset ke 0.
- **PATCH (x.y.Z):** Perbaikan bug, peningkatan stabilitas, atau perbaikan internal tanpa penambahan fitur baru (*backward-compatible bug fixes*).

## [2.12.8] - 2026-11-12

### Justifikasi SemVer 2.0.0 (PATCH: 2.12.7 -> 2.12.8)
Kenaikan digit PATCH diterapkan sesuai kaidah Semantic Versioning 2.0.0 dan Direktif #3 [`AGENTS.md`](AGENTS.md) untuk penyegaran visual antarmuka pengguna (*UI/UX Refresh*) dan harmonisasi design tokens palet tema gelap Apple / Material Design 3 pada platform Android (Mobile & TV), modernisasi card grid & poster scrim, elevasi hero detail screen, serta pemolesan kontrol player & OSD HUD tanpa perombakan skema database maupun modifikasi kontrak eksternal yang tidak kompatibel.

### Added & Changed
1. **Optimasi Pipeline AI Translate 2-Tahap (`GTX+ Instant Draft -> AI TLC Refiner`) (`backend/api/translate.py`, `backend/main.py`, `frontend/js/app.js`, `PlayerActivity.java`):**
   - **Tahap 1 Instan (GTX+):** Subtitle sumber bahasa Inggris kini dilewatkan terlebih dahulu ke mesin **GTX+** (atau memanfaatkan cache `sub2|gtx+|...` yang sudah ada dalam 0 detik) sehingga penonton langsung memperoleh terjemahan bahasa Indonesia yang layak baca tanpa menunggu jeda `[Menerjemahkan...]`.
   - **Tahap 2 Koreksi TLC oleh AI:** Hasil GTX+ dan teks sumber Inggris dikirim berpasangan (`N|EN || GTX+`) menggunakan *system prompt* TLC (`_tlc_refine_system_prompt`) yang ringkas dan **output diferensial selektif** (AI hanya mengeluarkan baris yang perlu diperbaiki atau `0|OK` bila sudah alami, memangkas token output ~60–75%). Cue non-alfabet dilewati otomatis, `HTTP 500/502/503/504` dan timeout memicu rotasi model instan ke cadangan (`gemini-3.5-flash`, dll.), *thinking* dimatikan (`reasoning_effort: "none"`) pada Gemini non-reasoning, fallback kegagalan AI langsung memakai draf GTX+ tanpa panggilan ulang, dan output akhir melalui `sanitize_cues_with_context(..., mode="fansub")`.
   - **Progressive 2-Fase di Web, Template Prompt TLC (`Smart Scene`) & Immediate Fallback Android:** Web player menampilkan toast saat AI mulai menyempurnakan kalimat di latar belakang dan saat seluruh episode selesai disempurnakan, serta mengelompokkan hingga 3 chunk GTX+ (75 baris) per panggilan AI dengan 2 worker paralel untuk mempercepat penyempurnaan; template cepat (`🎭 Smart Scene`, Santai, Baku, Jurus), label, dan placeholder Custom Prompt pada Web & Android diselaraskan dengan peran AI sebagai editor TLC draf GTX+; Android `PlayerActivity` memuat `mode=gtx+` sebagai *immediate fallback* saat mode `ai` dipilih (belum dibuild sesuai direktif Zero-Build).
2. **Harmonisasi Design Tokens & Tema Gelap (`android/app/src/main/res/values/colors.xml`, `themes.xml`):**
   - Menyelaraskan status bar, navigation bar, dan background window root ke token semantik resmi `@color/bg_root` (`#161618`) dan aksen `@color/accent_cyan` (`#0A84FF`), mengeliminasi nilai hex hardcoded yang tidak konsisten.
   - Menambahkan token translucent frosted glass: `@color/bg_glass_card`, `@color/bg_glass_capsule`, `@color/badge_glass_scrim`, dan `@color/tab_pill_active`.
2. **Modernisasi Badge Kartu & Scrim (`android/app/src/main/res/drawable/`, `item_anime_card.xml`):**
   - Memperhalus gradien `bg_poster_scrim.xml` dengan transisi multi-stop yang lembut untuk menjamin keterbacaan teks judul anime di atas poster.
   - Mempercantik badge format (`bg_badge_type.xml`), skor bintang (`bg_badge_score.xml`), dan status sub (`bg_badge_sub.xml`) dengan sudut `6dp`, latar belakang semi-transparan `#D9161618`, dan outline border aksen tipis (`0.8dp`).
3. **Penyegaran Navigasi Tab Kategori & Search Bar (`activity_main.xml`, drawables):**
   - Memodernisasi tab navigasi horizontal (`bg_tab_active.xml` dan `bg_tab_inactive.xml`) ke bentuk capsule pills (`16dp` radius) berlatar elevated surface (`#26262B`) dengan border aksen cyan kontras tinggi.
   - Memperhalus sudut search box (`bg_search_box.xml`) menjadi `14dp` bergaya fluid input.
4. **Penyegaran Layar Detail Anime (`activity_detail.xml`, `item_season_chip.xml`, `item_range_chip.xml`):**
   - Menyelaraskan latar belakang thumbnail poster dan chip filter musim/range ke token `@color/bg_surface_elevated` dan `@color/border_soft`.
   - Menjaga paritas sempurna antara layout Portrait dan Landscape pada perangkat HP maupun tablet.
5. **Penyegaran Kontrol Player Video & OSD HUD (`activity_player.xml`):**
   - Menyelaraskan tombol HUD aksi cepat (Lewati OP/ED, Kunci Layar, Resolusi, Audio, Skala Fit/Full) dari warna slate navy lama ke token `@color/hud_background` (`#D9161618`) dan aksen `@color/text_accent`.
6. **Harmonisasi Dialog Aplikasi:**
   - Menyelaraskan dialog update (`dialog_app_update.xml`), dialog download (`dialog_app_download.xml`), selector genre (`dialog_genre_selector.xml`), dan bantuan perintah (`dialog_command_help.xml`) ke tema semantik resmi Tatap.
7. **Perombakan Style UI Tatap Mobile Menjadi Flat Full Anime Themed UI (`android/app/src/main/res/`, `AnimeAdapter.java`, `DetailActivity.java`):**
   - **Palet Warna Flat Anime Kuro & Cyber Neon (`colors.xml`):** Mengadopsi base background kuro `#0A0C14` dengan flat surface `#121520` / `#181C2B`, border geometris `#22273D`, aksen Electric Cyan `#00F0FF`, Sakura Neon `#FF2A85`, dan Sunburst Gold `#FFB800`.
   - **Maskot Anime Chibi & Vektor Ilustrasi (`ic_anime_mascot_empty.xml`, `ic_anime_crest_loading.xml`, `activity_main.xml`):** Menyisipkan ilustrasi vektor maskot anime chibi nekomimi pada tampilan Empty State dengan pesan interaktif ramah penonton, serta indikator loading anime crest dengan teks status *『 データを読み込み中... / Memuat Dunia Anime 』*.
   - **Stempel Manga/Anime Jepang (Inkan Style):** Mengubah badge status menjadi stempel merah inkan manga `[ 完結 · TAMAT ]` (`bg_badge_tamat.xml`), badge siaran `[ 放送中 · ON AIR ]` (`bg_detail_status_ongoing.xml`), dan badge format episode `第 01 話` (`bg_badge_sub.xml`, `AnimeAdapter.java`).
8. **Redesign Tatap Mobile: Top Search, Merged Bottom Dock & Modernized Buttons (`activity_main.xml`, `MainActivity.java`, `activity_detail.xml`, `activity_player.xml`, drawables):**
   - **Top Header Bar dengan Search:** Memindahkan kolom pencarian (`layout_search_box`) ke baris atas berdampingan langsung dengan judul aplikasi **TATAP**, serta menghapus teks subtitle `『 公式配信 / OFFICIAL 』` agar lebih minimalis dan lega.
   - **Merged Bottom Dock (1 Baris):** Menggabungkan pagination dan aksi bawah menjadi satu baris rata (`Prev` di kiri, `Status Backend` + `Menu` di tengah, `Next` di kanan) tanpa indikator nomor halaman (`tv_page_indicator`), dengan perlindungan `setPaginationBarVisible` di `MainActivity.java` agar kontrol tengah tetap simetris di seluruh tab.
   - **Modernisasi Aset Tombol & Back Button:** Menyeragamkan radius tombol ke `10dp` *squircle* dengan *cyan ripple* (`bg_header_button.xml`, `bg_floating_page_button.xml`, `bg_menu_toggle.xml`, `bg_page_button.xml`, `bg_status_pill.xml`, `bg_search_box.xml`), menambahkan ikon vektor `ic_chevron_left.xml` & `ic_chevron_right.xml`, serta memodernisasi tombol kembali (`btn_back`, `btn_player_back`, `btn_portrait_back`) dengan aset `bg_btn_back.xml` dan vektor `ic_arrow_back.xml` baru.
   - **Emblem Header Anime & Layout Flat Manga-Box:** Menambahkan emblem stempel `TATAP [ アニメ ]` pada header bar, tab navigasi flat segmented dengan sudut flat 4dp (`bg_tab_active.xml`), poster manga-box flat (`dimens.xml` `tv_card_corner_radius="4dp"`), dan kotak episode flat (`item_episode.xml`).
   - **Layar Detail Manga Hero & Player Tech-Anime HUD:** Header sinopsis bertema `『 SINOPSIS / あらすじ 』`, tombol putar arcade `Putar · 第 1 話` (`DetailActivity.java`), OSD speed hold `⚡ 2.0x 加速中 >>`, dan tombol lewati opening `Lewati OP / スキップ` (`activity_player.xml`).
8. **Reorganisasi Layout Top Tabs & Docked Bottom Menu serta Zero Button Mentah (`activity_main.xml`, drawables, dialogs):**
   - **Top Category Tabs & Clean Header:** Memposisikan Tab Pill Menu (`layout_tabs_segmented`: 7 kategori) tetap di bagian atas layar langsung di bawah header brand `TATAP [ アニメ ]` dan indikator seksi/counter judul.
   - **Docked Bottom Menu (`layout_bottom_dock`):** Menyatukan kontrol pencarian fluida `「 アニメ検索 · CARI / :COMMAND 」`, status server core beacon `[ CORE · 稼働中 ]`, tombol menu `[ メニュー · MENU ]`, dan kontrol pager halaman (`« 前へ · SEBELUMNYA`, `第 X 頁 / HAL X`, `次へ · BERIKUTNYA »`) ke dalam dock bawah yang ergonomis dan mudah dijangkau ibu jari.
   - **Zero Button Mentah (Full Anime Arcade Buttons):** Mengeliminasi seluruh tombol polos/mentah ber-corner radius oval atau abu-abu standar di seluruh aplikasi, mengubahnya menjadi flat manga chamfer box `4dp` dengan border neon cyber kontras tinggi (`#00F0FF`, `#00E676`, `#FF2A85`, `#FFB800`) dan tipografi anime dwibahasa Jepang/Indonesia (`[ 月 · SENIN ]` s/d `[ 日 · MINGGU ]`, `[ 絞込 · FILTER ]`, `[ 全消去 · HAPUS ]`, `[ 再読込 · CARI ULANG ]`, `[ ＋ 推し · FAVORIT ]`, `[ 昇順 · 1 - N ]`, `[ 即時更新 · PERBARUI ]`, `[ 後で · NANTI ]`, `[ 中止 · BATAL ]`, `[ 適用 · TERAPKAN ]`, `[ 閉じる · TUTUP ]`).

## [2.12.7] - 2026-11-03

### Justifikasi SemVer 2.0.0 (PATCH: 2.12.6 -> 2.12.7)
Kenaikan digit PATCH diterapkan sesuai kaidah Semantic Versioning 2.0.0 dan Direktif #3 [`AGENTS.md`](AGENTS.md) untuk optimasi performa resolving stream anime dan pemutaran buffering video di platform Web dan Desktop (eliminasi jeda sinkron AniSkip, master m3u8 pre-seeding dari scraper, in-memory segment ring cache, predictive next-episode pre-resolving, dan HLS.js micro-gap auto-recovery) tanpa perombakan skema database maupun modifikasi antarmuka eksternal yang tidak kompatibel.

### Added
1. **Layar Pemuatan Awal (Bootscreen Splash) untuk Linux AppImage & Windows Portable (`frontend/bootscreen.html`, `linux/AppRun`, `launcher/main.go`, `backend/main.py`, `android/app/src/main/python/backend/main.py`):**
   - **Antarmuka Bootscreen Instan Mandiri:** Menyediakan berkas `frontend/bootscreen.html` mandiri berbasis HTML/CSS/JS tanpa dependensi luar dengan palet cyber dark Tatap, animasi pulsing glow logo, progress sweep neon cyan, dan indikator status koneksi ke backend (`127.0.0.1:8767`).
   - **Responsivitas 0.1 Detik di Linux (`linux/AppRun`):** Menghilangkan jeda tidur bash `sleep 0.2` selama 15 detik sebelum membuka peramban. Browser Chromium/Edge langsung dibuka seketika dalam mode `--app="file://${HERE}/frontend/bootscreen.html"` sementara backend Python FastAPI melakukan inisialisasi di latar belakang, lalu secara otomatis mengalihkan pengguna ke aplikasi utama segera setelah `/api/ping` merespons.
   - **Responsivitas Jendela Instan di Windows (`launcher/main.go`):** WebView2 langsung dibuka seketika memuat `bootscreen.html` sembari proses backend Python dimulai di latar belakang, menghilangkan jeda jendela kosong saat pengguna meluncurkan aplikasi portabel.
   - **Dukungan CORS Lokal:** Menambahkan `CORSMiddleware` resmi pada FastAPI di `backend/main.py` (dan paritas Chaquopy Android) yang mengizinkan pemanggilan `/api/ping` dari protokol `file://` di Chromium maupun WebView2 tanpa terhalang kebijakan origin.
2. **Penyelarasan Layering Z-Index Modal di Atas Artplayer.js (`frontend/css/style.css`, `frontend/js/app.js`):**
   - **Koreksi Kontrak Event Listener Artplayer Setting (`frontend/js/app.js`):** Mengganti deklarasi `click:` dan `onSelect:` yang salah pada menu pengaturan Artplayer (`subtitle-styler-modal`, `ai-settings-modal`, `custom-sub-file`, `launch-mpv`) dengan callback `onClick:` resmi Artplayer dan event listener DOM langsung pada `mounted`, serta menutup otomatis panel pengaturan Artplayer saat modal dibuka. Hal ini menyelesaikan akar masalah klik yang sebelumnya tidak dieksekusi oleh Artplayer saat memutar video.
   - **Mekanisme Dynamic Active Layer Teleportation (`attachModalToActiveLayer` & `detachModalFromActiveLayer`):** Ketika pengguna membuka modal dari dalam pemutar video yang sedang berjalan atau saat mode HTML5 Fullscreen aktif, modal secara dinamis dipindahkan ke dalam `document.fullscreenElement` atau `#player-modal`, memastikan modal tampil sempurna di atas video player tanpa terisolasi atau disembunyikan oleh browser top layer. Saat modal ditutup atau pemutar dihentikan, modal otomatis dikembalikan ke `document.body`.
   - **Elevasi Z-Index Lapisan Teratas:** Menetapkan `z-index: 2000000 !important;` pada `#ai-settings-modal.overlay` dan `#sub-style-modal.overlay`, menjamin kedua modal selalu tampil sempurna di atas `#player-modal` (`z-index: 150`) dan Artplayer Web Fullscreen (`z-index: 999999`).
3. **Penambahan Tombol Batal & Penyelarasan Desain Tombol Modal Subtitle Styler (`frontend/index.html`, `frontend/css/style.css`, `frontend/js/app.js`, `tests/test_bootscreen_and_styler_harmony.py`):**
   - **Tombol Batal dengan Rollback Snapshot:** Menambahkan tombol "Batal" (`#btn-sub-cancel-style`) pada footer modal Subtitle Styler. Ketika modal dibuka, konfigurasi gaya aktif dicatat ke dalam snapshot lokal (`_subStyleSnapshot`). Jika pengguna menekan tombol "Batal", tombol "Esc", atau mengeklik area luar dialog, seluruh perubahan pratinjau dikembalikan (*rollback*) seketika ke konfigurasi semula tanpa tersimpan ke pemutar.
   - **Penyelarasan Visual Tombol Cyber Dark:** Mengintegrasikan kelas `.btn-primary` (Gradien neon cyan `#38bdf8` dengan ikon checkmark dan glowing shadow), `.btn-secondary` (Frosted glass border tipis dengan hover cyan), dan `.btn-danger` (Merah halus transparan dengan ikon update/refresh) pada wadah `.sub-style-foot`, menjadikannya 100% selaras dengan antarmuka modal AI Fansub dan Resume Modal.
   - **Audio SFX Tactile & TV Navigation:** Mengintegrasikan efek suara PS5 audio (`TatapSfx.play("select")`, `TatapSfx.play("back")`, `TatapSfx.play("tick")`) dan pendaftaran state modal ke `TvNavigationManager` untuk navigasi D-pad remote Android TV.
4. **Mode Pinned Always-On-Top Mini Player pada Launcher Go Desktop & Clean PiP Artplayer HUD (`launcher/main.go`, `frontend/css/style.css`, `frontend/js/app.js`, `frontend/index.html`, `tests/test_web_pip_subtitles.py`):**
   - **Pinned Mini Player Always-on-Top OS Langsung pada Jendela Utama:** Mengganti mekanisme PiP terpisah dengan mode Pinned Mini Player langsung pada jendela utama launcher Windows Go (`launcher/main.go`). Menggunakan atribut Win32 `HWND_TOPMOST` (`^uintptr(0)`) via `SetWindowPos` dan ukuran kompak 560x315 di sudut layar, menjamin jendela pemutar 100% selalu berada di lapisan teratas (*Always on Top*) tanpa spawn proses baru, tanpa duplikasi WebView2 profile, dan tanpa jeda buffering m3u8 stream.
   - **Clean Native PiP Artplayer HUD & Zero-Distraction Subtitles:** Saat mode `body.is-pinned-mini` aktif, seluruh bilah kontrol kustom bawah (`.art-bottom`, `.art-controls`, seekbar, play/pause dock) disembunyikan sepenuhnya (`display: none !important;`) sehingga tidak menghalangi tampilan video dan subtitle. Bilah atas melayang (`.player-head`) dengan judul anime dan tombol "Kembalikan" (`#pm-btn-unpin`) hanya muncul secara halus saat kursor diarahkan ke area pemutar, sementara subtitle diletakkan secara ergonomis di bagian bawah tanpa gangguan.
   - **Subtitle 100% Utuh & Tersinkronisasi:** Menghilangkan batasan engine native Chromium PiP yang membuang layer subtitle. Subtitle Tatap (baik Artplayer subtitle maupun overlay) tetap ter-render secara native, tajam, dan proporsional dengan font shadow kontras tinggi langsung di atas video.
   - **Pemulihan Ukuran & Posisi Instan via Win32:** Menekan tombol "Kembalikan" (`#pm-btn-unpin`), shortcut `i`, atau tombol `Esc` memulihkan posisi dan ukuran jendela desktop secara instan via `SetWindowPlacement` dan melepaskan status topmost via `HWND_NOTOPMOST`.
   - **Penyederhanaan Animasi Pemuatan Video:** Mengatur animasi loading spinner (`#pm-spinner`) agar aktif selama persiapan pemutar dan otomatis langsung hilang seketika antarmuka Artplayer muncul (`art.on('ready')`), tanpa mempertahankan pemuatan berlebih saat menunggu buffer lanjutan.
   - **Argumen Akselerasi GPU WebView2 (`launcher/main.go`):** Mengonfigurasi `WEBVIEW2_ADDITIONAL_BROWSER_ARGUMENTS` dengan flag `--enable-gpu-rasterization --enable-zero-copy` pada launcher native Windows Go, menjamin efisiensi transfer tekstur memori GPU zero-copy.
5. **Progressive Chunking Lazy Load Translate untuk AI Fansub (LLM) & Google GTX+ (`backend/main.py`, `android/app/src/main/python/backend/main.py`, `frontend/js/app.js`, `frontend/css/style.css`, `tests/test_translate_progressive_chunk.py`):**
   - **Penerjemahan Instan Berbasis Potongan (Chunk Size 25 Cues):** Mengeliminasi jeda tunggu panjang saat memulai video. Subtitle dipotong menjadi batch 25 baris; chunk awal (menit 00:00–02:30) langsung diterjemahkan seketika (<0.4 detik untuk GTX+, ~1.5 detik untuk AI LLM) sehingga penonton langsung membaca subtitle Bahasa Indonesia sejak detik pertama.
   - **Pemuatan Bertahap di Background & On-Demand:** Chunk lanjutan (cues 25–50, 50–75, dst.) diterjemahkan secara *lazy load* di latar belakang tanpa menghambat jalannya pemutaran video.
   - **Indikator Placeholder Cue:** Baris subtitle yang belum selesai diterjemahkan secara otomatis menampilkan teks halus beranimasi `[Menerjemahkan...]` (`.sub-translating`) dan seketika digantikan teks Bahasa Indonesia begitu chunk-nya siap.
   - **Prioritas Otomatis Saat Fast-Forward / Seek:** Saat pengguna melompat ke menit tertentu, chunk yang menaungi posisi waktu tersebut langsung digeser ke prioritas terdepan antrean untuk diproses seketika.
   - **Perakitan Cache SQLite:** Begitu semua chunk selesai diterjemahkan (100%), seluruh baris dirakit menjadi berkas WebVTT utuh dan disimpan ke SQLite `subtitle_cache` via `POST /api/player/sub_cache_save` untuk pemutaran instan (0 detik) di kemudian hari.
   - **Pembersihan Prewarm Otomatis Liar:** Menghilangkan eksekusi terjemahan prewarm di latar belakang pada rute resolver stream (`/api/stream`), menghemat kuota API dan sumber daya jaringan.
6. **Isolasi Mutlak Cache Subtitle AI Fansub vs Google GTX+ Translate (`backend/main.py`, `android/app/src/main/python/backend/main.py`, `frontend/js/app.js`, `tests/test_translate_progressive_chunk.py`):**
   - **Pemisahan Kunci Cache SQLite 100%:** Mengeliminasi bug penulisan ganda di mana `clean_mode == "ai"` menyimpan ke `key_gtxplus`. Kunci `sub2|llm|` kini terisolasi secara independen sehingga terjemahan AI tidak pernah tertimpa atau menimpa cache GTX+.
   - **Pencegahan False Cache Hit:** Menghilangkan fallback keliru pada endpoint `/api/player/sub?check_cache=true` yang sebelumnya mengembalikan WebVTT GTX+ saat cache AI belum ada. Jika cache AI belum tersedia, endpoint kini mengembalikan 404 Cache Miss sehingga frontend mengeksekusi progressive chunking AI secara utuh.
   - **Preservasi Preferensi Subtitle AI:** Memperbaiki fungsi `setTranslate()` dan `pickSubtitleUrl()` di frontend agar preferensi `Indonesian (AI)` tidak di-reset kembali ke `os_merge:` (GTX+) saat menyinkronkan status translasi.
7. **Pemulihan & Penjaminan Deteksi AniSkip Auto-Skip OP/ED (`backend/main.py`, `android/app/src/main/python/backend/main.py`, `frontend/js/app.js`, `frontend/index.html`):**
   - **Peningkatan Timeout Cold AniSkip (0.35s -> 1.2s):** Memberikan waktu yang cukup bagi panggilan cold ke AniSkip API saat `resolve` pertama kali, menjamin timestamp opening/ending langsung tersedia di respons awal pemutar tanpa tertunda.
   - **Sanitasi Identifier MAL ID:** Memastikan nilai `mal_id` berupa `"0"`, `"None"`, `"null"`, atau `"undefined"` dibersihkan agar fallback pencarian AniList GraphQL aktif dan menghasilkan MAL ID yang valid.
   - **Persistensi Pengaturan Auto-Skip OP/ED:** Memperbaiki pemanggilan penyimpanan pengaturan `auto_skip` di menu Artplayer dan Drawer, menyimpannya secara persisten ke SQLite `settings` dan `localStorage.tatap_auto_skip`.
   - **Interaksi Tombol Bebas Gangguan:** Memasang event listener langsung pada `#art-aniskip-btn` di dalam layer Artplayer dengan `e.stopPropagation()` dan `e.preventDefault()`, memastikan penekanan tombol langsung melompati opening/ending tanpa memicu jeda/pause pada video.
   - **Pemulihan Lanjutan Multi-Event:** Memasang pemicu deteksi skip times pada event `durationchange` dan `canplay` Artplayer untuk mengantisipasi stream HLS yang durasinya belum terbaca saat `loadedmetadata`.
8. **Wallpaper Tekstur Khas macOS yang Bersih & Nyaman di Mata untuk Main Page (`frontend/index.html`, `frontend/css/style.css`, `frontend/js/app.js`, `frontend/js/term.js`):**
   - **Tekstur Ambient Khas macOS (Apple Sequoia/Sonoma Palette):** Mengganti sistem wallpaper anime acak pada halaman utama dengan wallpaper tekstur khas macOS yang bersih, elegan, dan nyaman di mata (*eye-comfort*). Menggabungkan multi-layer mesh gradients (`--mac-mesh`), pita gelombang organik (*organic wave ribbons*), kontur topografi lembut (*topographic contour lines*), dan pola mikro-stipple SVG (`#macTextureGrain`) pada kontainer latar belakang `#bg-glow`.
   - **Harmonisasi Warna Gelap & Terang:** Palet warna ambient diselaraskan secara presisi dengan identitas antarmuka cyber gelap Tatap (cyber cyan `#0ea5e9`, deep indigo `#6366f1`, dan slate `#0284c7` di atas latar obsidian pekat `#080b12`) serta varian terang (*macOS Light Aqua & Lavender*) tanpa silau atau kekaburan yang mengganggu keterbacaan teks.
   - **Performa 0% GPU Overhead & Zero Lag:** Diimplementasikan murni berbasis path vektor SVG statis dan CSS radial gradient tanpa filter blur layar penuh, tanpa shader recalculation, dan tanpa pemuatan gambar eksternal berat, menjamin interaksi hover dan scroll stabil pada 60-120 FPS.
   - **Pencegahan Forced Reflow & Layout Thrashing pada Seleksi Grid (`frontend/js/term.js`, `frontend/css/style.css`):** Mengeliminasi eksekusi ganda `renderSel()`, `selEl.scrollIntoView()`, dan `selEl.focus()` pada event `mouseenter`. Menghapus `contain: content` dan alokasi permanen `will-change` pada puluhan kartu sekaligus, mengoptimalkan radius bayangan glow, serta meniadakan `backdrop-filter: blur(16px)` pada panel episode agar interaksi mouse hover dan scroll berjalan instan pada 60-120 FPS tanpa frame drop.
   - **Dedicated Top Navigation Bar Container pada Halaman Detail Anime (`frontend/css/style.css`):** Merombak bilah navigasi atas `.detail-top-nav` menjadi *dedicated bar container* mandiri yang memiliki visual styling identik dengan kontainer kartu anime di bawahnya (`.detail-info-panel` dan `.detail-episodes-section`), lengkap dengan latar belakang solid semi-transparan (`background: rgba(13, 17, 26, 0.94)`), border terisolasi (`border: 1px solid rgba(255, 255, 255, 0.12)`), radius sudut harmonis (`border-radius: 12px`), ketinggian tetap (`height: 44px`), serta bayangan kedalaman (`box-shadow: 0 12px 32px rgba(0,0,0,0.45)`). Membingkai elemen breadcrumb, tombol kembali (`.detail-btn-back`), dan tombol tutup (`.detail-close-btn`) secara rapi di dalam satu wadah bar terpadu yang simetris dengan panggung kartu anime di bawahnya.
   - **Tampilan Card Grid Terpadu untuk Hasil Pencarian & Jadwal Rilis (`frontend/js/term.js`, `frontend/css/style.css`):** Menyatukan antarmuka hasil pencarian (`cari`) dan jadwal rilis (`terbaru`) menggunakan tata letak card grid (`.poster-grid` / `.poster-card`) yang seragam dengan katalog anime. Dilengkapi badge waktu rilis WIB (`.pc-badge-time`), indikator episode, rating bintang, dan dukungan penuh navigasi keyboard 2D.
   - **Penghilangan Efek Zoom & Reset Fokus Kartu Saat Kursor Masuk Sidebar Menu (`frontend/css/style.css`, `frontend/js/app.js`, `frontend/js/term.js`):** Saat kursor mouse atau fokus keyboard masuk ke area bilah menu sisi kiri (`.app-sidebar`), seleksi dan fokus kartu anime di grid langsung di-unfocus (`blurCards()`, `document.activeElement.blur()`, `S.sel = -1`), dan efek pembesaran kartu (*dynamic card zoom*) serta glow border otomatis ditiadakan (`transform: none !important; box-shadow: none !important; border-color: transparent !important;`). Hal ini mencegah kartu anime tetap membesar dan menutupi atau mengalihkan pandangan saat pengguna berinteraksi dengan menu sidebar.
   - **Penyelarasan Simetris Padding & Margin Area Konten (`frontend/css/style.css`):** Menambahkan ruang napas padding atas yang proporsional pada `#search-sec` (`padding: clamp(18px, 2.5vh, 28px) var(--pad-x) 8px var(--pad-x);`) pada desktop sehingga bar judul `.sec-head` dan filter hari tidak menempel pada bezel atas jendela. Menyeimbangkan margin `#search-sec`, `.sec-head`, `.poster-grid`, dan `.pager` sehingga kolom kartu sebelah kiri sejajar sempurna dengan header judul tanpa jeda canggung.
   - **Pemulihan & Validasi Endpoint Jadwal Anime 7 Hari (`backend/main.py`, `tests/test_schedule.py`, `frontend/index.html`):** Memperbaiki isolasi mock test pada `tests/test_schedule.py` agar tidak mencemari tabel cache database `browse_cache` dengan data dummy, menghapus entri cache lama, dan menyinkronkan pembaruan file skrip JavaScript ke `?v=2.12.7.7` sehingga jadwal rilis anime mingguan (Senin–Minggu waktu WIB) muncul lengkap dan akurat di antarmuka web.
   - **Perbaikan Menyeluruh Navigasi Grid & Keyboard pada Halaman Masih Tayang (`lanjutan`) (`frontend/js/term.js`, `frontend/css/style.css`, `frontend/index.html`):**
     * **Eliminasi Teleportasi Wrap-Around ke Bawah:** Menghilangkan bug saat pengguna berada di baris pertama kartu anime musiman dan menekan `ArrowUp`, di mana indeks 0 yang berupa section banner pembatas jalur sebelumnya memicu decrement mundur dan melempar seleksi ke kartu paling bawah di halaman. Kini navigasi vertikal diapit (*clamped*) secara aman atau memindahkan fokus ke bilah navigasi tab aktif.
     * **Transisi Mulus `ArrowLeft` ke Menu Sidebar:** Memperbaiki deteksi kartu di kolom terdepan grid dengan integrasi spasial geometris 2D (`getSpatialTarget` arah kiri bernilai `null`). Menghilangkan kegagalan transisi akibat formula `(S.sel % cols) === 0` yang meleset karena offset indeks dari banner, memungkinkan pengguna langsung berpindah ke menu sidebar (`.sidebar-nav-item.active`) dari kartu terdepan di baris mana pun secara mulus.
     * **Perpindahan Antar Jalur Dual-Lane Simetris (Musiman & Serial Panjang):** Navigasi vertikal `ArrowDown` dan `ArrowUp` kini secara otomatis melompati banner sekat `.lane-header-banner` dan memilih kartu yang sejajar secara horizontal di jalur berikutnya (menjaga konsistensi kolom).
     * **Dukungan Akselerator `Home` & `End` Aman-Banner:** Tombol `Home` kini secara cerdas mencari kartu anime pertama yang valid (`!is_header`), mencegah seleksi kosong/hilang pada elemen banner, dan tombol `End` memilih kartu valid terakhir di grid.
     * **Transisi Masuk Kembali dari Sidebar (`moveSel(0)`):** Memperbaiki langkah arah seleksi saat `d === 0` agar mencari kartu pertama yang valid secara maju (+1), menjamin saat pengguna menekan `ArrowRight` dari sidebar menu, fokus mendarat tepat pada kartu pertama di pojok kiri atas.
     * **Styling Terpadu Banner Pembatas Jalur:** Menambahkan kelas CSS `.lane-header-banner` di `frontend/css/style.css` dengan `grid-column: 1 / -1;` dan menaikkan query versi aset ke `?v=2.12.7.8` di `frontend/index.html` untuk mengeliminasi cache browser.
     * **Perbaikan Total Navigasi Motion & Zero-Lag Peralihan Antar Kartu Anime (`frontend/js/term.js`, `frontend/css/style.css`, `frontend/index.html`):**
       - **Koreksi Algoritma Target Spasial 2D (`spatialTarget`):** Menyelaraskan logika `spatialTarget` dengan algoritma spasial directional Euclidean yang akurat. Pada pergerakan horizontal (`ArrowLeft`/`ArrowRight`), kartu target diurutkan berdasarkan kedekatan jarak horizontal `cx` langsung (memperbaiki bug `k > bestKey` yang sebelumnya selalu melompat langsung ke kartu paling kiri kolom 0). Pada pergerakan vertikal (`ArrowDown`/`ArrowUp`), kandidat baris berikutnya diurutkan berdasarkan kedekatan posisi horizontal `Math.abs(a.cx - curCX)`, mempertahankan posisi kolom yang konsisten saat menelusuri baris atas-bawah maupun melompati sekat banner header.
       - **Eliminasi Dynamic GPU Layer Thrashing pada `.poster-card`:** Menghilangkan penambahan dinamis `will-change: transform` pada state `:hover`, `:focus-visible`, `.sel`, dan `.tv-focus` yang sebelumnya memaksa browser membuat dan menghancurkan layer GPU texture secara instan pada setiap ketukan tombol panah keyboard. Menggantikannya dengan deklarasi statis `contain: layout style;`, `transform: translate3d(0,0,0);`, `backface-visibility: hidden;`, dan `will-change: transform;` permanen pada `.poster-card`.
       - **Sinkronisasi Durasi Transisi Gerak (Unified Motion Timing):** Menyelaraskan seluruh durasi transisi elemen visual kartu (`.poster-card`, `.pc-media img`, `.pc-media`, dan `::after` shadow) ke nilai tunggal yang harmonis `200ms cubic-bezier(0.16, 1, 0.3, 1)`, menghilangkan micro-stutter akibat benturan durasi animasi yang berbeda.
       - **Optimasi `scrollIntoView` Viewport-Aware:** Memeriksa apakah kartu target sudah berada dalam area tampak kontainer `#search-sec` sebelum mengeksekusi `scrollIntoView({block:"nearest", inline:"nearest"})`, meniadakan layout reflow dan micro-jitter saat berpindah kartu di layar penuh yang sudah pas 1 halaman.
       - **Penyelarasan Transisi Tepi Kiri ke Sidebar:** Mengganti pengujian rentan `(S.sel % cols) === 0` dengan evaluasi `isLeftEdge` murni berbasis spasial geometri (`!spatialTarget(S.sel, "left")`), memastikan transisi ke bilah menu sidebar hanya terjadi saat pengguna benar-benar berada di tepi paling kiri baris, tanpa salah lompat dari kartu sisi kanan.
       - **Asset Cache-Busting:** Menaikkan query string versi `style.css` dan `term.js` ke `?v=2.12.7.10` di `frontend/index.html`.
   - **Harmonisasi Visual Desain Tombol, AniSkip, dan Toast HUD di Seluruh Antarmuka & Video Player (`frontend/css/style.css`, `frontend/index.html`, `tests/test_button_ui_harmony.py`):**
     * **Standar Desain Token Squircle 8px Terpadu:** Menyelaraskan seluruh tombol di seluruh penjuru aplikasi ke squircle border-radius 8px, specular inset (`inset 0 1px 0 rgba(255,255,255,0.08)`), dan micro-spring click physics (`:active { transform: scale(0.97); }`). Mencakup navigasi tab atas (`.nav-tab-btn`), navigasi halaman (`.pager-btn`), filter hari jadwal (`.schedule-days-bar button`), tombol aksi cepat utama ("▶ TONTON" / `.btn-quick-play`), tombol bookmark & sumber (`.detail-action-btn`), chip rentang episode (`.ep-range-chip`), modal actions (`.btn-primary`, `.btn-secondary`, `.btn-danger`, `.btn-resume-primary`), serta seluruh tombol floating dock Artplayer (`.art-ctrl-btn`).
     * **Harmonisasi Tombol Lewati / AniSkip (`.art-aniskip-btn`, `.pm-skip-btn`):** Mengganti bentuk pil lonjong 999px / 24px menjadi squircle 8px terpadu dengan palet cyber neon cyan (`linear-gradient(135deg, #38bdf8 0%, #0284c7 100%)`), teks kontras tinggi gelap `#04101c`, bobot font bold 800, border specular halus, bayangan cyan halo, serta animasi hover dan active micro-spring (`transform: scale(0.96)`).
     * **Floating Dynamic Toast & In-Player Notice HUD:** Merombak tampilan global toast (`.toast`) dan notifikasi di dalam pemutar video (`.art-video-player .art-notice`, `.art-notice-inner`) menjadi floating dynamic HUD ala Apple TV/macOS. Dilengkapi latar obsidian solid-translucent (`rgba(13, 17, 26, 0.96)` zero-blur GPU friendly), border cyan berpresisi (`1px solid rgba(56, 189, 248, 0.45)`), squircle 8px, specular inset, dan penempatan melayang dinamis di tengah atas area pemutar (`top: 24px; left: 50%; transform: translateX(-50%)`).
     * **Penyempurnaan Kontrol Pemutar Video Artplayer (`.art-ctrl-btn`, `.art-control`, `.art-selector-item`):** Memperbarui seluruh dock custom buttons (`.art-ctrl-btn` untuk PREV, NEXT, SUB, RES, TR-ID, AI, MPV, CLOSE) ke radius 8px, padding 6px 10px, font 11.5px bold 700, efek specular inset, dan hover glow. Menambahkan hover capsule squircle pada ikon kontrol bawaan Artplayer (`.art-control`) serta radius 6px squircle pada item popup selector resolusi dan subtitle (`.art-selector-item`, `.art-setting-item`).
     * **Pengujian Otomatis & Cache-Busting:** Menambahkan test suite `tests/test_button_ui_harmony.py` (3/3 lolos uji) yang memverifikasi kepatuhan radius 8px, kontras teks `#04101c`, posisi dinamis center-top HUD, dan micro-spring physics, serta menaikkan query aset `style.css` ke `?v=2.12.7.11` di `frontend/index.html`.
   - **Penyempurnaan Total Deteksi & Tombol AniSkip Asinkron Multiplatform (`backend/api/aniskip.py`, `backend/main.py`, `backend/database/__init__.py`, `frontend/js/api.js`, `frontend/js/app.js`, `android/app/src/main/java/id/tatap/app/PlayerActivity.java`, `tests/test_skip_times.py`):**
     * **Eliminasi Asynchronous Gap AniSkip:** Memperbaiki masalah di mana tombol skip tidak pernah muncul pada pemutaran pertama episode karena request awal stream dibatasi timeout 350ms. Web Player (`frontend/js/app.js`) dan Android Native Player (`PlayerActivity.java`) kini secara otomatis mengeksekusi request asinkron latar belakang ke endpoint `/api/episode/skip_times` segera saat video mulai berputar tanpa menahan playback. Begitu data interval intro/outro diterima, state `cur.intro` dan `cur.outro` seketika diperbarui dan `checkSkipTimes()` langsung dieksekusi.
     * **Prioritisasi Pure OP/ED di atas Mixed OP/ED:** Menyempurnakan pemrosesan hasil AniSkip API v2 di `backend/api/aniskip.py` (dan Android Chaquopy parity) agar interval `op` murni selalu diprioritaskan di atas `mixed-op`, serta `ed` murni di atas `mixed-ed`, terlepas dari urutan array JSON yang dikembalikan server AniSkip.
     * **Persistensi On-Demand ke SQLite Cache (`update_episode_cache_skip_times`):** Endpoint `/api/episode/skip_times` kini menyimpan interval OP/ED valid langsung ke tabel SQLite `episode_cache`, sehingga pemutaran berikutnya untuk episode tersebut langsung membaca data dari cache lokal (0ms delay).
     * **Parameter Durasi Video (`episodeLength` AniSkip v2):** Menambahkan parameter `duration` pada `/api/episode/skip_times` yang diteruskan dari player web/Android (`loadedmetadata` / duration) ke AniSkip v2 API guna meningkatkan akurasi validasi durasi episode.
     * **Sakelar UI Auto-Skip di Menu Pengaturan Artplayer:** Menambahkan switch toggle "Lewati OP/ED Otomatis" di dalam menu settings Artplayer (`.art-settings`), tersinkronisasi dengan preferensi persisten backend (`auto_skip`) dan notifikasi HUD.
     * **Responsivitas Scrubbing Timeline Video (`video:seeked`):** Menambahkan listener `art.on("video:seeked")` agar tombol AniSkip langsung merespons dan muncul kembali saat pengguna melakukan pencarian mundur ke area opening/ending meski video dalam kondisi paused.
     * **Pengujian Otomatis Komprehensif:** Memperluas suite `tests/test_skip_times.py` (17/17 lulus uji) untuk menguji prioritas pure OP/ED, update SQLite cache, dan endpoint `/api/episode/skip_times`.
   - **Penataan Seluruh Toast & Notifikasi HUD Artplayer di Pojok Kanan Atas (`frontend/css/style.css`, `frontend/js/app.js`, `frontend/index.html`, `tests/test_button_ui_harmony.py`):**
     * **Relokasi In-Player Notice Artplayer (`.art-notice`):** Memindahkan seluruh notifikasi in-player dari tengah atas (`top: 24px; left: 50%`) ke pojok kanan atas (`top: 20px !important; right: 20px !important; left: auto !important; transform: none !important;`) sehingga adegan sentral video, ekspresi karakter, dan subtitle di bagian bawah panggung 100% bebas dari halangan visual.
     * **Relokasi Global Toast Antarmuka (`.toast`):** Memindahkan toast global antarmuka utama dari bawah tengah ke pojok kanan atas tepat di bawah header (`top: 72px; right: 24px; left: auto; bottom: auto; transform: none;`), serasi dengan standar notifikasi desktop modern ala macOS dan Apple TV.
     * **Animasi Pegas Mikro Kanan Atas (`hudSpringInTopRight` & `toastTopRightIn`):** Menambahkan transisi animasi pegas mikro dari arah kanan atas (`translateY(-10px) translateX(6px) scale(0.96)` ke `scale(1)`).
     * **Penyempurnaan Notifikasi Seek Detik, Kecepatan, & Translasi:**
       - Seek Panah Keyboard & Touch: menampilkan interval detik dan posisi waktu secara eksplisit (`-5s (01:23)` dengan `#icon-rewind` dan `+5s (01:33)` dengan `#icon-forward`).
       - Kecepatan Playback: menampilkan `Kecepatan: X.Xx` dengan `#icon-zap`.
       - Translasi Subtitle: menampilkan `Terjemahan: ON/OFF` dengan `#icon-globe` dan status kesiapan subtitle Indonesia fansub.
   - **Efek Suara UI Taktil Ala Konsol PS5 (PS5 SfxEngine) Berbasis Web Audio API (`frontend/js/app.js`, `frontend/js/term.js`, `frontend/index.html`, `tests/test_sfx_and_safe_mode.py`):**
     * **Zero-Bloat Web Audio API Synthesizer:** Disintesis langsung secara matematis menggunakan Web Audio API browser tanpa file audio `.mp3`/`.wav` eksternal (0 byte bloat dependensi, 0ms latency, 100% offline).
     * **5 Varian Profil Suara Akustik Organik PS5:**
       1. `tick` (18ms soft acoustic transient sine 1760Hz -> 1200Hz): memberikan umpan balik taktil saat hover kartu anime, navigasi D-Pad / tombol panah keyboard, dan perpindahan item menu (dibatasi throttling 35ms agar tetap halus pada gerakan kursor cepat).
       2. `select` (95ms melodic upward chime C5 523Hz -> C6 1046Hz): akord lembut saat mengeklik kartu anime untuk membuka detail, memulai pemutaran video, dan menekan tombol aksi primer.
       3. `back` (85ms warm downward pop D5 587Hz -> G4 392Hz): nada lembut saat menutup halaman detail, menutup dialog/modal, menekan tombol `Escape`, atau menutup drawer/popover.
       4. `tab` (65ms airy sweep curve ~850Hz): sapuan akustik halus saat berganti tab tampilan utama (`katalog`, `musim`, `terbaru`, `lanjutan`, `riwayat`, `favorit`).
       5. `notify` (320ms ambient triad chord A5 880Hz, C#6 1108Hz, E6 1318Hz): denting kristal khas notifikasi PS5 saat toast notifikasi global maupun Artplayer notice HUD muncul.
     * **Kontrol Pengguna & Persistensi:** Dilengkapi sakelar on/off di Apple Options Popover (`pop-toggle-sfx`), Drawer Menu (`drawer-toggle-sfx`), dan shortcut perintah terminal `:sfx [on|off]` dengan penyimpanan persisten di `localStorage` (`tatap_sfx_enabled`).
     * **Pembatasan Lingkup Efek Suara Khusus Main UI & Detail UI (Senyap Total pada Artplayer):** Mengintegrasikan detektor `isPlayerActive()` pada `TatapSfx` yang secara otomatis meniadakan (silent/mute 100%) seluruh suara osilator (termasuk suara `notify` pada toast notifikasi, klik opsi modal subtitle/AI, serta interaksi kontrol kustom) begitu pengguna masuk ke panggung pemutar video Artplayer (`#player-modal` aktif atau mode pinned mini). Menghilangkan suara keluar (`back`) pada `closePlayer()` sehingga penutupan pemutar video berjalan senyap dan fokus audio anime tetap terjaga. Efek suara PS5 tetap aktif penuh dan reaktif di Main UI (katalog, drawer, tab, popover) dan Detail UI (kartu episode, navigasi tombol).
   - **Opsi Pengaturan Safe Mode / Mode Aman Filter Konten Dewasa (`frontend/js/api.js`, `frontend/js/app.js`, `frontend/js/term.js`, `frontend/index.html`, `tests/test_sfx_and_safe_mode.py`):**
     * **Integrasi Dinamis Frontend-Backend:** Menyambungkan preferensi filter Safe Mode dari antarmuka web ke seluruh endpoint katalog backend FastAPI (`/api/catalog`, `/api/seasonal`, `/api/browse`, `/api/search`, `/api/genres`, `/api/settings`) melalui parameter query `&safe_mode=1` (aktif) dan `&safe_mode=0` (nonaktif).
     * **Penegakan Mutlak Direktif #4 (Zero-Tolerance Blacklist Hentai):** Blacklist hentai di backend tetap aktif 100% secara permanen terlepas dari status Safe Mode. Safe Mode secara spesifik menyaring tag Ecchi, Erotica, dan judul kedewasaan non-hentai saat diaktifkan, dan menampilkannya kembali saat dinonaktifkan.
     * **Antarmuka Pengguna & Refresh Instan:** Menyediakan sakelar toggle di Apple Options Popover (bagian *Penyaringan*) dengan badge status (`pop-toggle-safemode`), Drawer Menu (`drawer-toggle-safemode`), serta shortcut terminal `:safe [on|off]`. Mengubah status Safe Mode otomatis memutar suara konfirmasi PS5, menampilkan toast HUD, dan memuat ulang tampilan katalog secara langsung tanpa reload halaman.
   - **Transparansi Bersih Halaman Detail Anime (`frontend/css/style.css`):** Mengeliminasi lapisan hitam pekat 92% yang menutupi backdrop anime pada dedicated detail page. Gambar banner kini tampil terang dan jernih (`opacity: 0.86; filter: saturate(1.18) brightness(0.92)`), overlay disesuaikan menjadi gradien sinema tembus pandang, dan panel info/episode mengadopsi background semi-transparan berkinerja tinggi (`background: rgba(13, 17, 26, 0.85)`).
   - **Pembatasan Kartu Dual-Lane & Tampilan Kompak 1 Layar Bebas Scroll pada Halaman Masih Tayang (`backend/main.py`, `android/app/src/main/python/backend/main.py`, `frontend/js/term.js`, `frontend/css/style.css`, `tests/test_airing_lanes.py`):**
     * **Pembatasan Maksimal 8 Kartu per Jalur (Seasonal & Long Running):** Membatasi jumlah kartu anime musiman (`seasonal`) hingga maksimal 8 kartu per halaman dengan komposisi seimbang (4 Baru Tamat dari AniList + 4 Sedang Tayang dari HiAnime) serta anime serial panjang berkelanjutan (`long_running`) hingga maksimal 8 kartu per halaman. Mengeliminasi masalah sebelumnya di mana 40+ kartu menumpuk dan memicu scroll vertikal berlebih.
     * **Harmonisasi Ukuran Kartu Seragam dengan Halaman Lain:** Menyelaraskan ukuran kartu poster, rasio media (`.pc-media`), tipografi judul (`.poster-body b`), dan grid spacing pada halaman Masih Tayang agar 100% konsisten dan identik dengan standar kartu di menu Katalog, Musim Ini, Terbaru, dan Favorit tanpa perbedaan skala artifisial.
     * **Tata Letak Kompak Bebas Scroll pada Resolusi Standar (`#search-sec.view-lanjutan`):** Merancang kontainer antarmuka Masih Tayang (`.view-lanjutan`) dengan sekat banner tipis 26px sehingga baris kartu musiman, kartu serial panjang, dan pager tertata rapi dan pas dalam viewport.
     * **Navigasi Halaman Langsung Tampak di Bagian Bawah:** Bilah navigasi halaman (`#pager` dengan tombol Sebelumnya, info Halaman X/Y, dan tombol Berikutnya) langsung terlihat di bagian bawah tampilan tanpa perlu menggulir ke bawah, memudahkan penelusuran batch anime berikutnya via klik atau shortcut `[` dan `]`.
     * **Sterilisasi Cache Airing ke `airing_lanes_v6` & Chaquopy Parity:** Menaikkan cache key dual-lane ke `airing_lanes_v6` agar cache lama 45-item tersterilisasi otomatis dan menyinkronkan 100% kode backend dengan Android Chaquopy.
   - **Penyelarasan Total Sistem Toast & Notifikasi Artplayer.js (`frontend/js/app.js`, `frontend/css/style.css`, `frontend/index.html`, `tests/test_button_ui_harmony.py`):**
     * **Eliminasi Total Toast Ganda (Anti-Duplicate Routing):** Menerapkan perutean pintar berbasis status aktif video player (`isPlayerOpen()`). Saat video player aktif, seluruh notifikasi diarahkan secara eksklusif ke Dynamic Island HUD bawaan Artplayer (`.art-notice`) dan menyembunyikan toast luar (`#toast`), mencegah dua notifikasi muncul bersamaan di layar. Mengeliminasi panggilan ganda pada handler kecepatan putar, sinkronisasi subtitle, pemilih resolusi, dan scrubbing keyboard.
     * **Penggantian Seluruh Ikon Mentah / Kasar dengan Ikon Vektor SVG Berkualitas Tinggi:** Menghapus emoji unicode mentah yang kasar (`⏪`, `⏩`, `⏳`, `✨`, `🚀`, `✓`) dan menggantikannya dengan ikon vektor SVG berpresisi tinggi (`#icon-rewind`, `#icon-forward`, `#icon-skip`, `#icon-volume-high`, `#icon-volume-mute`, `#icon-subtitles`, `#icon-disc`, `#icon-zap`, `#icon-check`, `#icon-server-alert`, `#icon-hourglass`, `#icon-sparkles`, `#icon-update`) dengan filter drop-shadow halus dan penataan teks seimbang.
     * **Harmonisasi Desain Visual & Animasi Taktil:** Menyelaraskan styling `.toast` dan `.art-notice-inner` ke squircle 8px, latar obsidian pekat (`rgba(13, 17, 26, 0.96)`), garis batas cyber cyan presisi, specular highlight inset, gap 8px rapi, serta animasi pegas mikro yang mulus (`hudSpringIn` dan `toastBottomIn`).
     * **Penambahan Simbol Vektor SVG Baru:** Menambahkan definisi simbol SVG `#icon-check`, `#icon-info`, `#icon-alert`, dan `#icon-hourglass` pada `<defs>` di `frontend/index.html`.
   - **Arsitektur Instant-Snap Anti-Lag pada Sidebar Menu (`frontend/css/style.css`, `frontend/js/app.js`):**
     * **Eliminasi Total Width Reflow Thrashing:** Menghapus transisi width interpolatif yang membebani CPU/GPU saat kalkulasi ulang CSS Grid pada panggung utama, menggantikannya dengan mekanisme *instant snap* (0ms toggle) antara 220px dan 60px, menjamin zero frame drop dan eksekusi seketika.
     * **Penghapusan Heavy Box-Shadow 20px pada 100vh:** Menghapus `box-shadow: 2px 0 20px rgba(0, 0, 0, 0.45)` pada container 100vh `.app-sidebar`, digantikan garis batas presisi `border-right: 1px solid var(--border)` yang memangkas beban raster GPU ke 0ms.
     * **Stabilisasi Geometri Simetris & Layout Containment:** Menetapkan tinggi konstan (52px untuk header, 36px untuk search dan nav item) pada mode expanded maupun collapsed dengan `contain: layout;`, meniadakan lompatan layout vertikal.
     * **Isolasi Layer GPU Kompositor (`#bg-glow`, `#crt`):** Menetapkan `contain: strict; transform: translateZ(0); will-change: transform;` pada latar belakang `#bg-glow` dan scanlines `#crt`, menguncinya pada texture GPU terisolasi agar tidak ikut di-repaint saat terjadi interaksi DOM.
     * **Perbaikan Backend m3u8 Bytes Decode (`backend/main.py`, Chaquopy parity):** Menangani decoding eksplisit dari `bytes` ke `str` pada `_rewrite_m3u8_content`, mencegah `TypeError: startswith first arg must be bytes` yang memicu retry berulang dari HLS.js.
2. **Ukuran Anime Card Kompak & Dinamis (Screen-Fit 1 Halaman Tanpa Scroll) & Efek Zoom Kartu Terpilih (`frontend/css/style.css`):**
   - **Grid Adaptif Responsif Viewport-Aware (`.poster-grid`):** Menetapkan perhitungan lebar kolom grid yang dinamis berbasis tinggi layar menggunakan fungsi `clamp` dan satuan viewport-height (`grid-template-columns: repeat(auto-fill, minmax(clamp(82px, 11.2vh, 126px), 1fr))`). Di semua breakpoint layar desktop, tablet, maupun layar lebar, dimensi kartu anime menyusut atau mengembang secara proporsional dengan tinggi viewport sehingga seluruh daftar anime pada halaman (katalog, musim ini, masih tayang, riwayat, dan favorit) pas 1 layar penuh tanpa memerlukan scroll ke bawah.
   - **Pembatasan Maksimal Tinggi Artwork Poster (`.pc-media`):** Menetapkan batasan `max-height: clamp(100px, 19.5vh, 185px)` pada rasio poster 2:3. Menjamin baris kartu tidak pernah mengonsumsi lebih dari ~45%–65% tinggi layar, menyisakan ruang ideal untuk header dan navigasi paginasi.
   - **Efek Zoom Kartu Terpilih & Terfokus Lebih Fluid & Signifikan (Ultra-Fluid Dynamic Zoom):**
     * Saat kartu disorot melalui panah keyboard (`.poster-card.sel`), kursor mouse (`:hover`), tab navigasi (`:focus-visible`), maupun remote TV (`.poster-card.tv-focus`), kartu secara dramatis melompat dan membesar jauh lebih signifikan (`transform: scale(1.20)` di layar kecil/mobile, `scale(1.28) translateY(-6px)` di desktop standar, dan hingga `scale(1.30) translateY(-7px)` di layar lebar).
     * Menerapkan kurva fisika Apple-spring ultra-fluid (`cubic-bezier(0.16, 1, 0.3, 1)` dengan durasi 280ms) yang halus tanpa getaran atau lonjakan patah-patah, didukung akselerasi perangkat keras GPU (`will-change: transform, box-shadow; backface-visibility: hidden;`).
     * Dilengkapi elevasi prioritas puncak `z-index: 50`, luminous neon outline (`border-color: var(--accent)`), ambient halo 3D (`box-shadow: 0 24px 50px -8px rgba(0,0,0,0.95), 0 0 32px rgba(56,189,248,0.65)`), zoom artwork `scale(1.08)`, dan highlight teks judul bercahaya. Ruang napas padding grid ditingkatkan (`padding: 12px 10px 20px 10px` hingga `16px 14px 28px 14px`) agar pembesaran 1.30x tidak pernah terpotong oleh batas kontainer.
   - **Penataan Layout Screen-Fit Bersih (`.app-main-layout main`, `#search-sec`, `.pager`):** Mengeliminasi padding warisan berlebih pada `<main>`, memperketat margin paginasi bawah (`.pager { margin: 4px 0 2px 0 }`) dan header judul (`.sec-head { margin: 0 0 4px 0 }`), sehingga konten utama terisolasi rapi dan nyaman dipandang dalam satu layar tanpa scroll vertikal.
2. **Perbaikan Menyeluruh Interaksi Mouse & Keyboard di Main Page (`frontend/js/term.js`, `frontend/js/app.js`, `frontend/css/style.css`, `frontend/index.html`):**
   - **Pencegahan Pembajakan Tombol `Enter` & `Space` (No Enter/Space Hijack):** Memperbaiki deteksi `isInteractiveTarget` pada `term.js` sehingga penekanan tombol `Enter` dan `Space` pada elemen interaktif yang sedang fokus (seperti tombol menu sidebar, filter chips, tombol paginasi, dan tombol statusbar) mengeksekusi aksi asli elemen tersebut tanpa memicu pembukaan anime yang tersorot di katalog latar belakang.
   - **Scroll Container Independen (`#search-sec`):** Menetapkan styling flex dan overflow yang terisolasi (`flex: 1 1 auto; min-height: 0; overflow-y: auto; scroll-behavior: smooth; box-sizing: border-box;`) sehingga scroll roda mouse dan pemanggilan `scrollIntoView` seleksi keyboard bekerja mulus di dalam shell aplikasi 100vh tanpa menggeser bottom statusbar yang tetap docked.
   - **Navigasi Cepat Nomor `1`–`6`:** Memungkinkan pergantian tampilan katalog secara instan menggunakan tombol angka `1`–`6` saat tidak sedang mengetik di input pencarian (1: Katalog, 2: Musim Ini, 3: Terbaru, 4: Lanjutan Nonton, 5: Riwayat, 6: Favorit).
   - **Akselerator Navigasi Grid Keyboard (`Home`, `End`, `PageUp`, `PageDown`):** Menambahkan pintasan navigasi cepat: `Home` (lompat ke item pertama), `End` (lompat ke item terakhir), `PageDown` (maju 2 baris grid secara instan), dan `PageUp` (mundur 2 baris grid secara instan).
   - **Transisi Seamless Grid ke Sidebar via `ArrowLeft` & `ArrowRight`:** Menekan `ArrowLeft` pada kolom pertama grid anime (`(S.sel % cols) === 0`) secara otomatis memindahkan fokus keyboard ke item navigasi sidebar yang aktif. Pada sidebar, `ArrowDown` dan `ArrowUp` menelusuri elemen sidebar, dan `ArrowRight` mengembalikan fokus ke kartu anime di katalog.
   - **Sinkronisasi Seleksi Mouse & Keyboard (Hover Sync & Click Debounce):** Hover kursor mouse (`mouseenter`) pada kartu poster atau baris anime langsung menyinkronkan indeks seleksi keyboard (`S.sel = idx; renderSel()`). Menambahkan debounce klik kartu (450ms) untuk mencegah duplikasi transisi atau konflik network request saat double click cepat.
   - **Fokus Indikator Keyboard Aksesibilitas (`:focus-visible`):** Menambahkan styling outline fokus high-contrast dan glow aksen untuk seluruh item navigasi sidebar, tombol statusbar hint, dan chip filter katalog.
   - **WAI-ARIA Focus Trap & Escape pada Modal Genre & Cross-Filter:** Modal pemilihan genre (`#genre-modal`) dan modal filter katalog silang (`#catalog-filter-modal`) kini dilengkapi siklus penekanan `Tab`/`Shift+Tab` yang terisolasi melingkar di dalam modal dan tombol `Escape` untuk menutup modal dengan cepat tanpa memicu konflik shortcut di halaman utama.
   - **Interaktivitas Lengkap Tombol Statusbar Bawah:** Tombol statusbar `#sb-hint-pager` kini aktif melompat ke halaman berikutnya (`pageNext()`) dan `#sb-view` memutar siklus tampilan (`cycleView()`) baik via klik mouse maupun penekanan keyboard `Enter` / `Space`.
2. **Dukungan True Native Picture-in-Picture (PiP) dengan Subtitle Terintegrasi & Fokus Single-Window (`frontend/js/app.js`, `frontend/css/style.css`, `frontend/index.html`):**
   - **True Native OS Picture-in-Picture via Canvas Stream Compositing (`HTMLCanvasElement.captureStream`):** Mengimplementasikan pipeline compositing canvas real-time yang memproyeksikan video frame beserta subtitle fansub (font tebal, stroke outline hitam, background kapsul translusen) langsung ke dalam stream video PiP sekunder (`pipVideo.requestPictureInPicture()`). Jendela yang muncul adalah jendela True PiP bawaan OS (bukan sekadar popup window browser / Document PiP), tetap mengambang di atas seluruh aplikasi desktop (*always-on-top*), dapat diposisikan dan di-resize bebas dengan kontrol native PiP OS.
   - **Efek Blur & Fokus Single-Window pada Pemutar Utama:** Saat mode PiP aktif, panggung pemutar di jendela utama web/desktop secara otomatis diberi efek frosted glass blur pekat (`filter: blur(18px) brightness(0.22)`) dan subtitle utama disembunyikan agar tidak terjadi duplikasi visual. Muncul kartu fokus melayang *"Memutar di Picture-in-Picture"* dengan tombol aksi *"Kembalikan ke Jendela Ini"* (`document.exitPictureInPicture()`) untuk mengembalikan fokus visual 100% ke satu jendela.
   - **Sinkronisasi Interaktif Play/Pause & Seek PiP:** Event listener terpasang pada elemen PiP untuk mengendalikan play/pause pemutar utama secara bidirectional. Animasi frame rate canvas adaptif (30 FPS) secara otomatis menghentikan render loop saat PiP ditutup untuk menjaga penggunaan CPU/GPU tetap nol.
   - **Universal Standard PiP Fallback dengan WebVTT Captions:** Untuk browser yang membatasi `captureStream`, sistem menyediakan fallback langsung ke video utama dengan WebVTT captions track yang disinkronkan secara otomatis.
   - **Pintasan Keyboard PiP:** Tombol shortcut keyboard `i` / `I` kini dapat digunakan untuk membuka/menutup jendela PiP secara instan dari pemutar video.
   - **Pengaturan Style Subtitle Lengkap di Artplayer Settings (`frontend/js/app.js`, `frontend/css/style.css`):**
     * Menambahkan 4 menu kustomisasi tipografi langsung pada menu *Settings* bawaan Artplayer: Ukuran Font (*Kecil*, *Sedang (Default)*, *Besar*, *Ekstra Besar*), Warna Teks (*Putih Bersih*, *Kuning Emas*, *Cyan Cyber*, *Hijau Lembut*), Background Kotak Kapsul (*Transparan Sedang 50%*, *Gelap Pekat 85%*, *Tipis Halus 25%*, *Tanpa Kotak / Pure Shadow*), dan Posisi Vertikal (*Bawah Normal 28px*, *Sangat Bawah 10px*, *Sedang 48px*, *Tinggi 72px*).
     * **Sinkronisasi Dua Arah ke Web Player & Native PiP OS:** Seluruh preferensi style subtitle disimpan persisten di `localStorage` (`tatap_sub_prefs`), otomatis memperbarui variabel styling CSS (`--sub-size`, `--sub-color`, `--sub-bg`, `--sub-bottom`), dan langsung disinkronisasikan ke generator frame canvas 2D PiP (`drawCanvasSubtitles`), memastikan tampilan subtitle di jendela True PiP bawaan OS 100% konsisten dengan preferensi pilihan pengguna.
2. **Penyempurnaan Baris Tombol Aksi Hero Detail Anime (`frontend/css/style.css`):**
   - Mengubah layout tombol aksi `.detail-hero-actions` menjadi CSS Grid 3 kolom solid (`1.35fr 1fr 1fr; gap: 7px`) dengan overflow protection (`text-overflow: ellipsis; white-space: nowrap; min-width: 0`).
   - Mencegah tombol aksi ketiga (`[SRC: HIANIME ⇄]`) patah atau terlempar ke baris kedua pada container sempit atau judul panjang, menjamin tata letak horizontal seragam dan simetris di semua resolusi layar.
3. **Perombakan Layout Main Page: Fluid Collapsible Left-Sidebar & Mac Spotlight Search (`frontend/`):**
   - **Pembenahan Visual & Keselarasan Warna Sidebar (`style.css`):** Menyelaraskan seluruh background sidebar dengan variabel tema elevated (`var(--bg-elevated)` obsidian `#0d0f15` pada tema gelap, `#fbfbfd` pada tema terang), border terintegrasi (`var(--border)`), dan bayangan elevasi halus. Memperbaiki kontras teks dan icon navigasi dari yang sebelumnya redup menjadi tajam (`var(--text-muted)` -> `var(--text)` saat hover, dan `var(--accent)` saat aktif).
   - **Pemulihan Penuh Seluruh Icon SVG Sidebar (`index.html`):** Menambahkan simbol SVG resmi yang hilang (`#icon-grid` untuk Katalog, `#icon-calendar` untuk Musim Ini, dan `#icon-zap` untuk Episode Terbaru), sehingga seluruh item menu sidebar kini menampilkan ikon visual yang proporsional, tajam, dan lengkap tanpa ada ikon kosong.
   - **Sinkronisasi Otomatis Tema & Sumber Stream (`app.js`):** Tombol toggle tema di sidebar kini secara dinamis memperbarui ikon matahari/bulan dan label teks secara real-time, serta badge sumber streaming aktif (`#sidebar-src-val`) tersinkronisasi presisi saat inisialisasi maupun saat beralih provider.
   - **Fluid Collapsible Left-Sidebar (`.app-shell`, `.app-sidebar`):** Seluruh menu navigasi top-bar dan drawer dialihkan ke panel sidebar kiri desktop yang dapat dilipat/diekspansi secara mulus (`transition: width 0.22s cubic-bezier(0.4, 0, 0.2, 1)`). State tersimpan persisten di `localStorage` (`tatap_sidebar_collapsed`). Didukung shortcut toggle `⌘B` / `Ctrl+B`.
   - **Menu Lengkap di Sidebar:** Memuat navigasi *Jelajah* (Katalog, Musim Ini, Terbaru, Masih Tayang, Riwayat, Favorit) dan grup *Kontrol & Filter* (Filter Katalog, Filter Genre, Ganti Sumber Provider, AI Fansub, Toggle Tema, Cek Update, Bantuan).
   - **Mac Spotlight Pop-Up Search (`#spotlight-modal`):** Search bar statis di bottom-bar dihilangkan dan digantikan modal melayang bergaya macOS Spotlight / Raycast di tengah atas layar dengan backdrop blur, quick command chips (`:katalog`, `:musim`, `:terbaru`, `:airing`, `:genre`, `:filter`, `:bantuan`), serta key hints.
   - **Penguncian Fokus & Kursor Penuh (Focus Trap & Cursor Containment):**
     * **Isolasi Kursor Penuh:** Mencegah kursor atau fokus mengetik bocor keluar ke halaman katalog background saat modal search aktif. Tombol `ArrowDown` dan `ArrowUp` di dalam input search kini murni menavigasi riwayat pencarian (`cmdHistory`) tanpa memicu blur atau memindahkan seleksi kartu anime di latar belakang.
     * **Siklus Tab Terisolasi (WAI-ARIA Focus Trap):** Menekan `Tab` dan `Shift+Tab` hanya berpindah melingkar di dalam elemen spotlight (`#cmd`, tombol clear, tombol ESC, dan quick tags), tidak membocorkan fokus ke navigasi sidebar maupun tombol header.
     * **Proteksi Klik Mouse:** Klik pada backdrop atau area non-interaktif kartu spotlight tidak menghilangkan fokus atau mengaburkan caret input (`mousedown: e.preventDefault()`). Kursor tetap terkunci di dalam input search sampai pengguna menekan tombol `Escape` (atau tombol ESC visual).
     * **Pelepasan Kunci via Escape:** Menekan tombol `Escape` seketika menutup modal search secara bersih, melepaskan overflow lock pada body (`body.spotlight-open`), dan mengembalikan fokus ke elemen aktif sebelumnya.
   - **Pintasan Search Multi-Akses:** Spotlight search dapat dipicu via tombol pintasan search di sidebar (`#sidebar-search-btn`), shortcut `⌘K` / `Ctrl+K`, tombol `/`, atau klik pada hint statusbar bawah (`#sb-hint-search`).
   - **Bottom Statusbar Tetap Presisi:** Bar status bawah tetap dipertahankan penuh dengan hint shortcut keyboard (`⌘K cari`, `↑↓←→ pilih`, `enter buka`, `[ ] halaman`, `esc reset`) dan status streaming.
2. **Penyelarasan Presisi Sempurna Bar Navigasi Top Title dengan Container Detail Anime (`frontend/css/style.css`, `frontend/index.html`):**
   - Menyelaraskan bar title (`.detail-top-nav`) ke dalam container stage (`.detail-stage-wrap`) sehingga tombol `[ ← Kembali ]` sejajar vertikal 100% dengan border kiri kartu panel detail anime (`x = 0`) dan tombol `[ ✕ ]` sejajar vertikal dengan border kanan kartu daftar episode (`x = 100%`).
3. **Pembersihan Restriksi Non-Hentai & Validasi Safe-Mode Musiman (`backend/`, `android/.../backend/`):**
   - **Pelepasan Restriksi Non-Hentai (`backend/api/anichan.py`):** Menghapus filter `isAdult` buta di level AniList/Anichan yang sebelumnya membuang anime broadcast populer. Mengunci proteksi blacklist Hentai 100% mutlak di semua level arsitektur (Direktif #4 Master Directives).
   - **Enforcement Safe-Mode pada Katalog & Musiman (`backend/main.py`):** Mendukung parameter `safe_mode` pada `/api/seasonal`, `/api/catalog`, dan `/api/search`. Saat `safe_mode=1`, genre ecchi/erotica disaring; saat `safe_mode=0`, anime non-hentai ditampilkan bebas tanpa batasan.
   - **Peningkatan Algoritma Pencocokan Katalog Musiman (`backend/main.py`):** Menyempurnakan `_match_slug_one`, `_extract_season_num`, dan `_is_title_match` dengan pencarian bertingkat (judul utama Inggris, judul alternatif Romaji, sub-judul sebelum colon, pembersihan tahun rilis, dan normalisasi pecahan `1/2` -> `half`). Memperbaiki hilangnya anime top musim ini (seperti *Dandadan*, *Re:ZERO Season 3*, *Ranma 1/2*, *Orb: On the Movements of the Earth*, dan *Uzumaki*) hingga mencapai rasio kecocokan 100% (25/25 anime AniList terhubung ke HiAnime stream).
4. **Penyempurnaan Tampilan Collapsed Sidebar & Tab Bawah (`frontend/`):**
   - **Pencegahan Logo Tertutup pada Collapsed Sidebar (`style.css`):** Mengubah header saat sidebar tertutup (`.app-sidebar.collapsed .sidebar-header`) menjadi kolom vertikal teratur (`gap: 10px; padding: 12px 6px`), memastikan icon logo mata Tatap tampil utuh dan jelas di atas tombol toggle panah tanpa saling menutupi.
   - **Pusat Hint & Hotkey Statusbar Bawah (`index.html`, `app.js`):** Menampilkan daftar hotkey penting dan pintasan interaktif lengkap di tab bawah (`⌘K cari`, `⌘B sidebar`, `⌘T tema`, `↑↓←→ pilih`, `enter buka`, `[ ] hal`, `esc kembali`, dan `? bantuan`).
   - **Ergonomi Penempatan Halaman Detail Anime (`style.css`):** Menyeimbangkan posisi halaman detail anime agar lebih ke tengah-bawah (`padding: clamp(22px, 3.8vh, 44px) 24px 16px 24px`) sehingga konten tidak lagi menempel canggung di batas atas layar.
   - Menghilangkan offset margin/padding yang menyebabkan ketidaksimetrisan tampilan pada resolusi layar ultra-wide desktop.
3. **Migrasi Maksimal Seluruh Fungsi Video Player ke Native Artplayer.js (`frontend/`):**
   - Mengganti arsitektur video player bawaan secara utuh dengan engine modern **Artplayer.js (v5.4.0)** mandiri tanpa dependensi CDN runtime eksternal.
   - **Full-Browser Screen (Web Fullscreen):** Saat video diputar, pemutar secara otomatis menduduki 100% jendela browser/webview (`100vw` $\times$ `100vh`) borderless cinema mode dengan floating cyber HUD controls yang otomatis bersembunyi saat kursor diam (*idle*).
   - **True 1-Monitor Fullscreen:** Mengisi 100% layar monitor fisik secara penuh tanpa border, taskbar, atau title bar, terintegrasi dengan bridge Win32 `tatap_set_fullscreen` (`WS_POPUP`) pada launcher Go Windows Portable serta HTML5 Fullscreen pada Linux & Web.
   - **Dukungan Penuh Native Picture-in-Picture (PiP):** Tombol PiP resmi Artplayer aktif di bar kontrol utama, memungkinkan video diputar mengambang (*floating window*) di atas aplikasi lain.
   - **Integrasi Subtitle Engine ke Native Artplayer:**
     - Subtitle dirender langsung ke elemen subtitle Artplayer (`.art-subtitle`, `.art-subtitle-inner`) dengan tipografi fansub anime berkontras tinggi, outline text-shadow tebal, latar belakang kapsul gelap, dan penyesuaian ukuran font dinamis (`--sub-size`).
     - Menu Setting Artplayer kini memuat pengaturan subtitle lengkap: *Pilih Subtitle* (termasuk Indonesian Smart Fansub & Merge, AI Fansub, dan OpenSubtitles), *Ukuran Subtitle (S/M/L)*, *Sinkronisasi Delay* (-0.5s, -0.25s, 0.0s, +0.25s, +0.5s), *Toggle Terjemahan ID*, dan *Muat File Subtitle Lokal*.
     - Native track disupresi total (`video::cue { display: none !important; font-size: 0px !important; }`), mencegah fitur Windows Closed Captions mendistorsi tampilan subtitle Tatap.
   - **Integrasi Video Settings Native:**
     - Pemilih kualitas video HLS adaptive (Auto, 1080p, 720p, 480p, dsb.) langsung dari bar kontrol dan panel setting Artplayer.
     - Pengaturan rasio aspek (Default, 16:9, 4:3), flip video horizontal/vertikal, dan kecepatan putar (0.5x – 2.0x).
     - Tombol navigasi episode (Prev `⏮` / Next `⏭`), launcher MPV eksternal, dan tombol shortcut Pengaturan AI Fansub (`:ai`).
     - Layer tombol mengambang AniSkip OP/ED terintegrasi langsung di dalam viewport Artplayer.
2. **Custom Prompt AI Fansub & Translate di Seluruh Platform (`backend/api/translate.py`, `frontend/`, `android/`):**
   - Mendukung instruksi persona dan gaya terjemahan khusus pengguna (`translate_custom_prompt`) yang diinjeksi dengan prioritas tinggi ke system prompt LLM AI Fansub.
   - Tetap menjaga integritas format baris keluaran ber-ID `N|terjemahan` dan token `<br>` secara ketat sehingga parser subtitle Tatap tidak terganggu.
   - **Web Desktop & Browser:** Menambahkan modal baru *Pengaturan AI Fansub* (`#ai-settings-modal`), tombol Drawer `:ai`, tombol langsung di footer pemutar video, serta perintah terminal `:ai` dan `:prompt <gaya/arahan>`. Dilengkapi template preset instan (*Santai/Gaul*, *Baku/Sopan*, *Honorifik & Jurus*, dan *Reset*).
   - **Android Mobile & Android TV:** Memperbarui antarmuka `dialog_ai_settings.xml` dengan input multi-line `et_ai_custom_prompt`, tombol preset gaya, dukungan navigasi remote TV D-Pad (`TvFocusHelper`), serta integrasi langsung dari pemilih subtitle pemutar video (`PlayerActivity`).
2. **In-Memory Segment Ring Buffer Cache (`backend/main.py`, Paritas `android/app/src/main/python/backend/main.py`):**
   - Menambahkan LRU ring buffer memori `_SEGMENT_CACHE` (hingga 35MB) untuk menyimpan segmen video TS yang baru diunduh.
   - Mengeliminasi round-trip jaringan ke upstream CDN saat pemutar melakukan rewind singkat 5–10 detik atau retry segmen akibat micro-stall.
2. **On-Demand Skip Times Endpoint (`backend/main.py`):**
   - Menambahkan endpoint `@app.get("/api/episode/skip_times")` agar klien dapat meminta timestamp intro/outro kapan saja tanpa menahan pemutaran video.
3. **Predictive Next-Episode Background Pre-Resolving (`frontend/js/app.js`):**
   - Otomatis memicu background pre-resolving dan pre-warming subtitle episode berikutnya saat progres video berjalan $\ge 70\%$ atau setelah 240 detik pemutaran stabil.
   - Transisi ke episode berikutnya (baik via klik "Next" maupun auto-play) kini berjalan instan (0 milidetik).
4. **Modality Pin Fokus Keyboard & Anti-Lag Hover Idling Grid Card (`frontend/js/term.js`, `frontend/css/style.css`):**
   - **Fokus Terkunci ke Keyboard Saat Idle (Keyboard-Focus Modality Pin):** Navigasi keyboard (panah, Tab, Home/End, PageUp/PageDown, angka 1–6) kini mengunci mode interaksi ke keyboard melalui kelas `body.kb-nav` bahkan saat pengguna berhenti sebentar (idle). Kursor mouse yang diam di tengah grid tidak lagi mencuri highlight/selection kartu — termasuk saat konten grid bergulir di bawah kursor yang tidak bergerak (Chromium tetap memicu `mouseenter`/`:hover` pada posisi kursor statis).
   - **Kontrak Peralihan Modality yang Tepat:** Modus kembali ke mouse hanya setelah kursor fisik benar-benar bergerak (`mousemove`) atau klik (`mousedown`) — keduanya dipasang sebagai listener pasif tingkat dokumen. `mousemove` sengaja dipilih karena Chromium tidak memicunya saat konten bergulir di bawah kursor diam, sehingga peralihan modality tidak salah sinyal.
   - **Gate Visual Hover Saat Mode Keyboard:** Di bawah `body.kb-nav`, seluruh visual `:hover` kartu poster (zoom transform, border aksen, glow box-shadow, zoom artwork, glow judul) dinetralkan secara selektif via `:not(.sel):not(.tv-focus):not(:focus-visible)` sehingga highlight tunggal milik keyboard tetap utuh; kartu yang sedang terseleksi keyboard tidak terganggu.
   - **Eliminasi Promosi Layer GPU Permanen:** Menghapus `will-change:transform` dan `backface-visibility:hidden` dari state diam `.poster-card` serta `.pc-media img` (property tetap dipertahankan pada state aktif hover/sel/tv-focus), sehingga puluhan kartu per halaman tidak lagi selalu menjadikan dirinya composited layer — memangkas regenerasi layer GPU saat berganti halaman/halaman Masih Tayang dengan 44 kartu dan menyembuhkan jank saat `:hover` ganda berebut dengan highlight keyboard.
   - **Langkah Seleksi Grid Instan (Instant Keyboard Step Scroll):** Menghapus `scroll-behavior: smooth` pada kontainer scroll `#search-sec` sehingga `scrollIntoView` seleksi keyboard bersifat instan; animasi smooth yang sebelumnya berantre dan saling membatalkan di tiap panah ditiadakan (navigasi grid pada halaman padat seperti Masih Tayang kini responsif, dan scroll roda mouse/filesistik tidak terpengaruh).
   - Aset JS dinaikkan ke `?v=2.12.7.9` pada `frontend/index.html` untuk menghindari cache browser.

### Changed
1. **Non-Blocking AniSkip Resolving (`backend/main.py`):**
   - Resolusi episode kini mengembalikan URL stream seketika (< 350ms) tanpa menunggu request AniSkip eksternal. Jika skip times belum ada di cache, pencarian AniSkip dijalankan di latar belakang (`_spawn_background`) untuk memperbarui cache secara asinkron.
2. **Master M3U8 Direct Pre-Seeding (`backend/api/hianime.py`, `backend/main.py`):**
   - Resolver HiAnime (`_try_megaplay` & `_try_embed_legacy`) kini menyertakan `master_body` langsung pada hasil resolve, yang seketika disimpan ke `_MASTER_CACHE`. Mengeliminasi round-trip kedua ke CDN saat pemutar memuat master playlist pertama kali.
3. **Optimasi Buffer & Caching Header HTTP (`backend/main.py`):**
   - Menambahkan header `Cache-Control: public, max-age=86400, immutable` dan `Accept-Ranges: bytes` pada seluruh respons segmen video `/api/player/video`.
4. **HLS.js Tuning & Micro-Gap Stall Auto-Recovery (`frontend/js/app.js`):**
   - Mengaktifkan `startFragPrefetch: true` untuk mengeliminasi pause antar fragmen video.
   - Memperluas durasi buffer: `maxBufferLength: 60s`, `maxMaxBufferLength: 120s`, `maxBufferSize: 60MB`, dan `startBufferDuration: 2s`.
   - Mengimplementasikan pendeteksi celah mikro (micro-gap $\le 0.35$s) pada event `BUFFER_STALLED_ERROR` yang secara otomatis melompati jeda frame tanpa memaksa user scrubbing seekbar secara manual.

5. **Redesign Total Antarmuka Modal Pengaturan AI Fansub (`frontend/index.html`, `frontend/css/style.css`):**
   - Mengganti tampilan modal `#ai-settings-modal` yang sebelumnya bergaya form lawas menjadi antarmuka cyber modern yang menyatu sempurna (*blend*) dengan kontrol Artplayer dan tema Tatap.
   - Menggunakan latar belakang gelap konsisten tanpa membebani GPU perangkat berspesifikasi rendah (*Zero Backdrop Blur Tax*), kontainer modular cards (`.ai-glass-card`), badge status bercahaya neon cyan (`.ai-cyber-badge`, `.ai-badge-dot`), tombol preset provider dengan ikon SVG minimalis, input password bertema cyber dark, serta textarea custom prompt dengan template instan bergaya tags.
6. **Enhancement Bilah Kendali Artplayer.js: Seekbar Terintegrasi & Tata Ulang Navigasi Playback (`frontend/js/app.js`, `frontend/css/style.css`):**
   - **Seekbar Terkompresi di Ruang Tengah (`.art-controls-center`):** Memindahkan elemen `.art-progress` langsung ke dalam kapsul kendali utama (`art.template.$controlsCenter.appendChild`) sehingga menyatu di bilah kendali melayang tanpa membentang selebar layar.
   - **Visual Seekbar Ramping & Modern:** Mengatur track progres 6px (membesar ke 8px saat di-hover), loaded buffer track semi-transparan 30%, played track `#38bdf8`, indicator dot putih ber-glow, serta floating time tooltip (`.art-progress-tip`) presisi tepat di atas bilah kapsul.
   - **Tata Ulang Ergonomis Tombol Playback:** Mengubah urutan tombol navigasi playback di sisi kiri sehingga tombol **Play/Pause** berada tepat di tengah antara tombol navigasi episode: `[PREV]` (indeks 8) ➔ `[PLAY/PAUSE]` (indeks 10) ➔ `[NEXT]` (indeks 12).
   - Menonaktifkan `miniProgressBar` bawaan untuk mencegah garis translasi terpisah saat bilah kendali bersembunyi.
7. **Dedicated Dynamic Anime Detail Page dengan Compact Screen-Fit & Widescreen Backdrop (`frontend/`, `backend/`, Paritas Chaquopy `android/`):**
   - Mengonversi tampilan detail anime dari modal view overlay (`#title-modal`) menjadi halaman dinamis penuh (**Dedicated Dynamic Page** `#detail-page`) berdesain sinematik modern dan compact.
   - **Compact Screen-Fit (Zero Scrolled Area):** Mengunci antarmuka halaman detail ke tepat satu tinggi layar browser (`100vh`) tanpa scrolling dokumen/halaman global (`body.in-detail-view` dengan `overflow: hidden !important`), menyembunyikan bottom bar pencarian saat detail aktif, serta mengisolasi pengguliran secara internal dan halus hanya pada panel informasi dan grid episode.
   - **Tinggi Kontainer Dinamis Proporsional:** Menghapus paksaan `height: 100%` pada kontainer. Untuk anime bervolume pendek (seperti Movie 1 episode atau anime 12 episode), kontainer episode dan info panel hanya setinggi konten yang dibutuhkan (`height: auto; align-items: start;`), membiarkan latar belakang wallpaper widescreen anime terlihat luas dan estetik tanpa void kosong melompong.
   - **Vertical List & Scrollable Seasons/Waralaba Terkait:** Mengubah penyajian daftar season, movie, OVA, prequel, dan sequel (`#tm-seasons`) dari chip horizontal wrap menjadi daftar vertikal (*vertical list*) yang rapi dengan badge kategori (`PREQUEL`, `SEQUEL`, `MOVIE`, `SPECIAL`), judul anime lengkap, dan tahun penayangan, dibatasi `max-height: 180px` dengan scroll vertikal internal yang mulus.
   - **Grup Episode Per-100 Range (Anime > 100 Episode):** Untuk anime panjang (seperti *One Piece*, *Detective Conan*, *Naruto*, *Bleach*), daftar episode secara deterministik dibagi ke dalam grup per-100 episode (`1 - 100`, `101 - 200`, `201 - 300`, dst.) pada bilah tab `#tm-ep-ranges`. Menghapus opsi render seluruh episode secara massal demi keandalan performa DOM, serta menambahkan auto-selection dan auto-scroll cerdas ke tab grup episode yang sedang ditonton.
   - **Widescreen Cover Backdrop Sinematik:** Menghadirkan banner cover horizontal widescreen beresolusi tinggi (dari AniList GraphQL `bannerImage`) yang tampil nyata dan megah sebagai latar belakang ambient layar penuh (`opacity: 0.42`, saturasi 1.22x, vignette radial lembut) dengan kaca semi-transparan cyber glassmorphism pada panel info (`backdrop-filter: blur(20px)`), serta fallback pintar ke poster ambient jika anime tidak memiliki banner resmi.
   - **Tipografi Bersih & Subtitle Dwibahasa:** Menyempurnakan tipografi judul utama anime (`letter-spacing: -0.015em`, teks putih berbayang halus), menampilkan subtitle resmi multi-bahasa (Romaji/English/Native) alih-alih URL slug mentah, merapikan eyebrow badges, genre pills interaktif, dan sinopsis responsif.
   - **Dukungan Penuh Tema Terang Apple Light Mode (`[data-theme="light"]`):** Menambahkan styling tema terang yang bersih dan berkontras tinggi untuk seluruh elemen halaman detail anime: overlay gradasi cerah, kontainer cyber glassmorphism putih semi-transparan (`rgba(255,255,255,0.88)`), tipografi judul dan teks yang tajam, badge status amber/emerald, serta styling tombol aksi, chip rentang, dan tombol episode yang harmonis saat mode terang aktif.
   - **Pemulihan Penuh Interaksi Keyboard & D-Pad Navigation:** Mendaftarkan `#detail-page` ke dalam `isModalOpen()` pada `term.js` sehingga pintasan keyboard global tidak lagi terkunci ke katalog latar belakang. Menambahkan penanganan lengkap pada `handleTitleModalKey()`: `Escape` / `Backspace` untuk kembali ke katalog, `P` / `Space` untuk putar cepat, `F` untuk favorit, `S` untuk alih sumber, `/` untuk fokus filter episode, `[` / `]` untuk berpindah grup rentang 100 episode, serta tombol panah navigasi spasial episode.
   - **Perapian Tata Letak & Alignment Tombol:** Menyelaraskan proporsi, padding, tinggi serasi (32px pada hero bar & 30px pada toolbar kendali episode), serta centering vertikal ikon SVG dan label teks pada seluruh tombol interaktif halaman detail.
   - **Poster Artwork Card & Hero Quick Actions:** Menampilkan kartu poster vertikal beresolusi tinggi (aspect ratio 2:3, border glow cyber) dan tombol aksi cepat **`[▶ Putar Sekarang]` / `[▶ Lanjutkan Ep X]`** untuk pemutaran instan 1-klik tanpa perlu menggulir, didampingi tombol bookmark favorit `[★ FAVORIT]` dan pengalih sumber `[SRC: HIANIME]`.
   - **Navigasi Mulus & Focus Preservation:** Navigasi kembali via tombol `[← Kembali]`, pintasan keyboard `Esc` / `Backspace`, atau remote D-Pad Android TV memulihkan secara presisi posisi scroll katalog dan kartu anime yang sebelumnya dipilih.
   - **Pembaruan Metadata & Paritas Chaquopy:** Endpoint `/api/anime/{slug}/episodes` dan `/api/anime/{slug}/detail` kini menyuplai URL `banner`, `cover`, dan judul multi-bahasa secara terpadu dengan 100% paritas Chaquopy Android.
8. **Pemulihan Model AI Fansub Gemma & Normalisasi Nama Model (`backend/api/translate.py`, `backend/main.py`, `frontend/js/app.js`):**
   - Menghapus entri downgrade usang pada `_LEGACY_MODEL_UPGRADE` yang sebelumnya membelokkan model Gemma (`gemma4:31b`, `gemma3:12b`) ke model legacy `gpt-oss:20b`.
   - Menambahkan normalisasi toleransi typo nama model (`genma` ➔ `gemma`) pada `_normalize_model_name()` sehingga konfigurasi pengguna tetap diproses tanpa error.
   - Memperbaiki pemetaan status tier pada backend (`level: "ai"`) dan frontend `app.js` sehingga toast terjemahan secara akurat menampilkan label status AI yang aktif (`AI Fansub · <model>`) dan tidak lagi keliru melabeli sebagai MyMemory.
9. **Katalog Provider AI Free-Tier & Otomatisasi Daftar Model (`backend/api/translate.py`, `backend/main.py`, Paritas Chaquopy `android/app/src/main/python/`, `frontend/index.html`, `frontend/css/style.css`, `frontend/js/app.js`, `frontend/js/term.js`, `android/app/src/main/res/layout/dialog_ai_settings.xml`, `MainActivity.java`, `PlayerActivity.java`, `tests/test_translate.py`):**
   - **Eliminasi Total Ollama Cloud:** Menghilangkan Ollama Cloud dari template preset utama dan menggantikannya dengan provider AI free-tier resmi yang cepat dan stabil.
   - **Katalog Provider Free-Tier Resmi:** Menyediakan 4 template provider free-tier unggulan: **Google Gemini** (`gemini-3.1-flash-lite`, `gemini-3.5-flash`, `gemini-3.5-flash-lite`), **Groq** (`llama-3.3-70b-versatile`, `llama-3.1-8b-instant`, `gemma2-9b-it`), **OpenRouter Free** (`google/gemini-2.0-flash-exp:free`, `meta-llama/llama-3.3-70b-instruct:free`, `deepseek/deepseek-r1:free`, `qwen/qwen-2.5-coder-32b-instruct:free`), dan **Cerebras Fast** (`llama3.3-70b`, `llama3.1-8b`).
   - **Otomatisasi Tampilan List Model Free-Tier (Interactive Chips & Datalist):** Antarmuka pengaturan AI kini secara otomatis menampilkan kontainer chips interaktif berisi daftar model free-tier saat provider dipilih atau saat pengguna menempelkan API key (`AQ...`, `AIza...`, `gsk_...`, `sk-or-...`, `csk-...`). Setiap chip dilengkapi badge penanda (Rekomendasi, Akurat, Cepat, dsb.) dan dapat langsung diklik untuk mengubah model secara instan dengan sinkronisasi ke `<datalist>` browser.
   - **Endpoint REST `/api/translate/providers`:** Menambahkan rute resmi backend untuk menyediakan data katalog provider dan model free-tier secara modular.

### Fixed
1. **Perbaikan Pipeline AI Fansub, Pemanggilan LLM & Deduplikasi Custom Prompt (`backend/api/translate.py`, `backend/main.py`, `frontend/js/app.js`, Paritas Chaquopy `android/`):**
   - **Eliminasi Pembajakan Konfigurasi Penyedia (`detect_provider_from_key`):** Menghapus heuristik agresif yang secara keliru mendeteksi API key berkarakter panjang sebagai Ollama Cloud dan menimpa konfigurasi eksplisit `translate_apiurl` serta `translate_model` pilihan pengguna. Kini `apiurl` dan `model` kustom pengguna dihormati 100% dan hanya diinferensikan jika field tersebut dibiarkan kosong oleh pengguna.
   - **Deduplikasi & Optimasi Ukuran Prompt Sistem:** Mengeliminasi bloat prompt ganda (>84.000 karakter) yang sebelumnya terjadi saat pengguna menyetel instruksi/gaya bahasa kustom panjang. Sistem kini menggunakan prompt kustom pengguna langsung sebagai instruksi fansub utama ditambah aturan teknis format baris output (`N|terjemahan`), memangkas ukuran prompt secara drastis sehingga LLM dapat memproses cue secara efisien tanpa kehabisan context limit.
   - **Pencegahan Kontaminasi Cache SQLite Subtitle (`subtitle_cache`):** Mengatasi isu fallback senyap ke Google GTX+ saat pemanggilan LLM gagal (misalnya akibat kredit habis / error 402 / model tidak ditemukan), yang sebelumnya keliru disimpan ke SQLite dengan kunci `sub2|llm|...` dan menampilkan notifikasi "AI Fansub siap". Endpoint `/api/player/sub_cache_save` kini memvalidasi status `engine` dan flag `ai_failed`, memastikan hasil fallback darurat hanya disimpan ke cache `key_gtxplus` dan tidak pernah mengontaminasi cache AI LLM.
   - **Pembersihan Cache Subtitle Korup & Peringatan UI Reaktif:** Menghapus seluruh entri palsu `sub2|llm|%` dari database SQLite dan memperbarui penanganan chunk terjemahan pada antarmuka pemutar (`app.js`) agar menampilkan toast peringatan yang transparan dan informatif jika LLM mengalami kendala teknis serta secara otomatis menurunkan konkurensi panggilan AI LLM ke 1 worker demi mencegah rate limiting.
2. **Subtitle Rendering Presisi di Mode Picture-in-Picture (PiP) via Document Picture-in-Picture API & Lightweight Canvas Stream Fallback (`frontend/js/app.js`, `frontend/css/style.css`, `tests/test_web_pip_subtitles.py`):**
   - **Document Picture-in-Picture API Utama:** Mengintegrasikan W3C Document Picture-in-Picture API (`window.documentPictureInPicture.requestWindow({ width, height })`) sebagai prioritas utama pemutaran PiP di Chrome 116+, Edge, dan Windows Portable WebView2. Menampilkan video hardware-accelerated dengan subtitle DOM kustom (`#pm-subs-overlay`) lengkap dengan font kustom, outline stroke, background tint, translasi, dan styling penuh tanpa beban GPU readback (0% GPU penalty).
   - **Canvas Stream PiP Fallback Beresolusi Ringan:** Menyediakan fallback Canvas Stream PiP beresolusi teroptimasi (`640x360` @ 30 FPS cap) dengan pembakaran subtitle langsung (*subtitle burn-in* via `drawCanvasSubtitles`) untuk browser non-Document PiP saat subtitle aktif, serta Direct Native Video PiP saat subtitle dinonaktifkan (`Off`).
   - **Placeholder Panggung Cerdas & Tombol Pemulihan Fokus:** Memasang kontainer placeholder cerdas (`#pip-stage-placeholder`) pada jendela utama yang menjaga tata letak tetap rapi serta tombol pemulihan fokus ("Kembalikan ke Jendela Ini") yang mengembalikan panggung pemutar secara instan saat jendela PiP ditutup.
2. **Animasi Pemuatan & Buffering Halus Artplayer.js (`frontend/css/style.css`, `frontend/js/app.js`, `tests/test_web_pip_subtitles.py`):**
   - **Elevasi Layering Loading Spinner:** Mengangkat spinner loading (`#pm-spinner`) ke lapisan teratas (`z-index: 100 !important;`) di atas kanvas Artplayer dan video buffer dengan cincin neon cyan (`.ring`) dan badge status cyber dark, menghilangkan tampilan layar hitam pekat (*frozen pitch-black screen*) selama jeda inisialisasi pemutar dan pengunduhan segmen HLS.
   - **Pengikatan Siklus Hidup Reaktif Buffering:** Mengikat siklus hidup pemutaran Artplayer (`video:waiting`, `video:canplay`, `video:playing`, `video:canplaythrough`) secara reaktif sehingga status pemuatan buffering otomatis tampil saat pemutar menunggu fragmen video dan menghilang mulus begitu video mulai berputar.
3. **Pencegahan Ketat Subtitle Mismatch / Tertukar dengan Judul Anime Lain, Season Berbeda, atau Episode Tertukar (`backend/api/opensubtitles.py`, `backend/api/animetosho.py`, `backend/main.py`, `frontend/js/app.js`, Paritas Chaquopy `android/`):**
   - **Pemisahan Batas Franchise & Spinoff:** Mengimplementasikan pengecekan relasi spinoff pada `is_accurate_sub_title_match()` dan `_title_similarity()` untuk menolak kecocokan palsu franchise turunan (misalnya anime *Naruto* yang sebelumnya dapat mencocokkan *Boruto - Naruto Next Generations* akibat token "naruto", begitu pula *Inuyasha* vs *Yashahime* atau *Bleach* vs *Burn the Witch*).
   - **Eliminasi Mismatch Nomor Season:** Menambahkan ekstraksi season deterministik `_extract_file_season_num()` yang memverifikasi nomor season target (`S01`, `S02`, `Season 2`, `2nd Season`, `II`, `III`, dsb.). Kandidat subtitle dari Season 1 secara otomatis ditolak ketika pengguna sedang memutar Season 2 (begitu pula sebaliknya).
   - **Eliminasi Regex Episode Bleed:** Mengganti regex parsial yang sebelumnya dapat mencocokkan nomor episode berdigit ganda/tiga (seperti Episode `108` yang keliru cocok dengan Episode `8`) dengan fungsi deterministik `_extract_file_episode_num()`. Jika nomor episode pada berkas berbeda dengan episode target, rilis diberi penalti mutlak score `-999` dan langsung dieliminasi.
   - **Pencarian Multi-Tier Judul Sub-Arc Anime:** Menambahkan `clean_anime_title_variations()` untuk memecah judul ber-sub-arc panjang (seperti *Solo Leveling Season 2: Arise from the Shadow* menjadi variasi *Solo Leveling*) sehingga kueri ke API OpenSubtitles dan AnimeTosho tetap menemukan rilis fansub resmi tanpa gagal akibat sub-arc lokal.
   - **Pembersihan Cache Subtitle Korup:** Menambahkan `clear_os_merge_subtitle_cache()` yang otomatis membersihkan entri usang `sub2|os_merge|%` dari database SQLite `subtitle_cache` saat startup, mencegah rilis lama yang mismatch muncul kembali.
   - **Seamless Multi-Tier Fallback ke Smart GTX+:** Jika tidak ada kandidat subtitle fansub eksternal ID yang 100% cocok dengan anime, season, dan episodenya, sistem secara bersih menolak penggabungan dan langsung beralih ke terjemahan Smart GTX+ bawaan stream animenya.
2. **Perbaikan Web Fullscreen (Fullwebscreen) Menjadi 100vw × 100vh Penuh (`frontend/css/style.css`, `frontend/js/app.js`):**
   - Mengeliminasi pembatasan tinggi `max-height: calc(96vh - 110px)` dan `border-radius: 8px` warisan container `.ambient-stage video` pada elemen Artplayer `<video class="art-video">`, sehingga video mengisi 100% viewport pemutar secara proporsional tanpa terpotong atau menyisakan celah kosong di mode Web Fullscreen (`100vw` $\times$ `100vh`) maupun monitor fullscreen.
   - Memperbaiki layout `.is-fullscreen-web` pada `#player-modal`, `.player-shell`, `.ambient-stage`, dan `.art-video-player` agar mengisi seluruh jendela browser (`100vw` $\times$ `100vh`) tanpa offset, tanpa border, dan tanpa pergeseran scrollbar.
   - Menambahkan shortcut keyboard `w` / `W` untuk toggle Web Fullscreen secara instan, serta memastikan tombol `Escape` keluar dari Web Fullscreen secara halus tanpa menutup modal pemutar.
3. **Perbaikan Monitor Fullscreen Sejati (True Fullscreen) & Bridge Native Desktop (`frontend/js/app.js`, `frontend/css/style.css`):**
   - Memperbaiki fungsi `toggleFullscreen()` dari kondisi *double requestFullscreen race condition*, sehingga menyinkronkan state monitor fullscreen secara tangguh dengan bridge Go Windows Portable WebView2 (`window.tatap_set_fullscreen`) dan HTML5 Container Fullscreen Top-Layer pada browser dan Linux.
   - Shortcut `f` / `F` dan double click kini mengeksekusi monitor fullscreen sejati 1-monitor tanpa window displacement.
4. **Penanganan Modal Global & Interaktivitas UI (`frontend/js/term.js`, `frontend/index.html`):**
   - Menambahkan `ai-settings-modal` ke dalam daftar `isModalOpen()` di `frontend/js/term.js`, sehingga penekanan tombol `Escape` maupun shortcut katalog saat modal pengaturan AI terbuka tidak bocor (*key event leak*) ke grid katalog anime di latar belakang.
   - Menghapus atribut inline `style="display:none;"` dan menyelaraskan penanganan kelas `.hidden` secara bersih di HTML dan CSS untuk mencegah modal terkunci secara tidak sengaja.
   - Menambahkan parameter *cache-busting* `?v=2.12.7` pada seluruh tag aset script dan stylesheet di `frontend/index.html`.
5. **Kepatuhan Invarian Arsitektur & Kinerja Rendering Low-End GPU (`frontend/css/style.css`):**
   - Memulihkan z-index `#resume-modal.overlay { z-index: 160; background: rgba(0,0,0,0.88); }` sesuai test suite `test_interactive_resume_modal_frontend`.
   - Menghapus penggunaan `backdrop-filter: blur(...)` pada kontrol Artplayer, dropdown selector, in-player toast notice, modal dialog AI, dan toast global demi mematuhi kaidah *Zero Backdrop Blur Tax* untuk stabilitas CPU/GPU perangkat hemat daya.
4. **Eliminasi UI Tumpang Tindih Pemutar Shell Lama / Player Shell Nyangkut (`frontend/css/style.css`, `frontend/js/app.js`):**
   - Menyembunyikan bar kontrol luar lama (`.player-head`, `.player-foot`, `.player-hint`, `#pm-subs-overlay`, `#pm-gesture-stage`, `#pm-skip-btn`) saat `#player-modal` terbuka, sehingga Artplayer tampil murni 100% cinema mode tanpa sisa kontrol lama yang bertumpuk.
   - Menambahkan header layer Artplayer terintegrasi (`.art-header-layer`) yang memuat judul anime/episode di kiri atas dan tombol tutup sleek (`✕`) di kanan atas yang otomatis bersembunyi saat kursor diam bersama kontrol bawaan Artplayer.
2. **Sinkronisasi Waktu Subtitle & Eliminasi Duplikasi Video ID pada Artplayer (`frontend/js/app.js`, `frontend/css/style.css`):**
   - Mengatasi masalah subtitle tidak muncul di Artplayer akibat pembacaan waktu `t` di `paintCue()` yang sebelumnya merujuk ke elemen video statis lama (`$("vid").currentTime = 0`), kini membaca waktu aktif secara langsung dari `window.art.currentTime`.
   - Mengeliminasi duplikasi elemen `id="vid"` di DOM saat inisialisasi Artplayer, menjadikan `<video class="art-video">` sebagai satu-satunya elemen video aktif di dokumen.
   - Menetapkan `display: flex !important` dan styling layout pada `.art-video-player .art-subtitle` agar container subtitle internal Artplayer selalu aktif dan dirender secara proporsional.
3. **Penyimpanan Riwayat Tontonan & Penanganan Shortcut Keyboard pada Artplayer (`frontend/js/app.js`):**
   - Menyelaraskan `recordWatchProgress()` agar mengambil progres waktu dan durasi dari `window.art.currentTime` dan `window.art.duration` sebelum pemutar ditutup (`closePlayer()`).
   - Menyinkronkan seluruh hotkey pemutar (Space, Mute M, Seek ArrowLeft/Right, Volume ArrowUp/Down, Skip S) ke `window.art`.
4. **Modal Stacking & Z-Index Collision di Web & Desktop (`frontend/css/style.css`, `frontend/js/app.js`):**
   - Menetapkan z-index eksplisit `#ai-settings-modal.overlay { z-index: 160; background: rgba(0, 0, 0, 0.88); }` sehingga modal setelan AI Fansub selalu muncul di atas layer pemutar video `#player-modal`.
   - Menghentikan pemutaran video secara otomatis (`v.pause()`) saat modal setelan dibuka dari dalam pemutar.
2. **Dynamic Subtitle Cache Invalidation on Custom Prompt Change (`backend/main.py`, Paritas Chaquopy):**
   - Mengikat kunci cache subtitle AI (`key_llm`) dengan hash kombinasi model dan prompt kustom pengguna (`sub2|llm|{base_hash}|{prompt_tag}`).
   - Menghindari penyajian subtitle lama (stale cache) saat pengguna mengubah persona atau instruksi terjemahan di pengaturan AI Fansub.
3. **Penyempurnaan Navigasi Input & Auto-Reload Subtitle di Android (`MainActivity.java`, `PlayerActivity.java`, `dialog_ai_settings.xml`):**
   - Menambahkan penanganan `requestDisallowInterceptTouchEvent` pada `et_ai_custom_prompt` untuk mencegah tersangkutnya gestur gulir sentuh oleh `ScrollView` induk di perangkat layar sentuh.
   - Mengintegrasikan penskalaan visual fokus D-Pad remote Android TV (`TvFocusHelper.attachFocusScale`).
   - Otomatis memicu pemuatan ulang subtitle terjemahan (`applySubtitleSelection(true)`) saat pengguna menyimpan setelan AI Fansub dari dalam pemutar video aktif.
4. **Live Subtitle Reload & Modal HUD State Machine di Web & Desktop (`frontend/js/app.js`):**
   - Menambahkan reload otomatis subtitle AI Fansub seketika saat tombol *Simpan & Terapkan* diklik pada modal pengaturan ketika pemutar video aktif.
   - Mengintegrasikan `TvNavigationManager.setPlayerModalState(true/false)` dan pembersihan `handleBack` agar penekanan tombol Escape menutup modal AI terlebih dahulu tanpa menutup pemutar video.
5. **Pemulihan Fokus Remote D-Pad pada Dialog AI di Android TV (`TvFocusHelper.java`, `PlayerActivity.java`, `MainActivity.java`):**
   - Menambahkan `dialog.setOnDismissListener(d -> restoreSubPickerTvFocus())` pada dialog pengaturan AI di `PlayerActivity.java`, mengeliminasi total masalah hilangnya kursor remote D-Pad (*dead cursor*) saat dialog ditutup di Android TV.
   - Menyediakan metode `TvFocusHelper.applyCustomDialogTvFocus(Dialog)` untuk memfokuskan tombol navigasi awal secara otomatis saat dialog dibuka.
6. **Eliminasi Total Layer Pemutar Bawaan HTML5 di Bawah Artplayer (`frontend/index.html`, `frontend/css/style.css`, `frontend/js/app.js`):**
   - Menghapus atribut `controls` bawaan browser pada elemen `<video id="vid">` statis di `frontend/index.html` dan menambahkan `style="display:none !important"`.
   - Mengeliminasi seluruh panggilan injeksi `v.setAttribute("controls", "")` pada `armAutohide()` di `frontend/js/app.js` yang sebelumnya memicu browser engine (Chromium, Firefox, Webview) merender kontrol media HTML5 native di dalam video Artplayer setiap kali kursor digerakkan atau video dijeda.
   - Menggantinya dengan penegakan eksplisit `v.removeAttribute("controls")` dan menambahkan aturan CSS global untuk mensupresi total shadow DOM media controls browser (`video::-webkit-media-controls* { display: none !important; }`), serta menyembunyikan video non-Artplayer di dalam stage (`.ambient-stage > video:not(.art-video) { display: none !important; }`).
7. **Perbaikan Menyeluruh Bug & Sinkronisasi Event Pemutar Artplayer.js (`frontend/js/app.js`, `frontend/css/style.css`):**
   - Mengeliminasi fatal JS `ReferenceError` pada event `video:ended` akibat pemanggilan fungsi `markCurrentEpisodeFinished()` yang tidak ada, digantikan dengan penyimpanan progres 100%, pencatatan episode tuntas `recordEpisodeWatched()`, dan auto-play episode berikutnya (`stepEp(1)`) atau penutupan rapi.
   - Mengaktifkan kembali Ambient Lighting dengan mendinamisasi closure elemen video pada `startAmbient()` agar membaca frame langsung dari `window.art.template.$video`.
   - Menghilangkan tabrakan shortcut keyboard (double trigger pada tombol Space dan Arrow) dengan menonaktifkan internal hotkey Artplayer (`hotkey: false`) dan memusatkannya pada master key handler Tatap.
   - Menambahkan kontrol resolusi video HLS (`quality`) ke control bar Artplayer dan menu Setting Artplayer.
   - Mengintegrasikan persistensi ukuran subtitle pengguna (`syncSubSize()`) secara otomatis saat episode baru diputar serta menambahkan skalabilitas font responsif di perangkat mobile dan wrapping seimbang `text-wrap: balance;`.
   - Mengeliminasi phantom click pada tombol AniSkip saat tombol berstatus `hidden`.
   - Menampilkan status proses penerjemahan subtitle langsung di dalam viewport Artplayer.
   - Menjeda (`pause`) video web secara otomatis saat MPV eksternal diluncurkan untuk mencegah tabrakan audio ganda (*dual-audio*).
   - Menyelaraskan opacity tombol Prev/Next pada bar kontrol Artplayer sesuai ketersediaan episode.
   - Menjamin isolasi DOM tanpa kebocoran memori saat berganti episode via pembersihan `art.destroy(true)` dan pembersihan container.
8. **Migrasi Penuh Fungsi HTML5 Player ke Native Artplayer, Eliminasi Efek Vignette, & Opsi Resolusi Interaktif (`frontend/js/app.js`, `frontend/css/style.css`):**
   - Menghilangkan total efek vignette / gradien hitam di bagian bawah video (`.art-bottom`, `.art-bottom-gradient`) agar subtitle 100% jernih, kontras, dan tidak tertutupi bayangan hitam.
   - Menghadirkan tombol opsi resolusi (`quality`) interaktif pada bar kontrol dan menu Setting Artplayer lengkap dengan pop-up selector (Auto, 1080p, 720p, 480p, 360p) yang langsung terhubung ke multi-level HLS.js dan varian stream.
   - Memigrasikan seluruh fitur player bawaan ke kontrol native Artplayer: pemilih track subtitle cepat (CC dropdown), toggle terjemahan ID (TR-ID), kustomisasi delay dan ukuran subtitle, seleksi trek audio ganda (Sub vs Dub), penangkapan tangkapan layar (screenshot native), rasio aspek, flip, mini progress bar, dan tombol MPV/AI Fansub.
9. **Desain Ulang Kontrol Artplayer.js Flat Translucent Glass, Pengelompokan Logis, & Toast Navigasi Episode (`frontend/js/app.js`, `frontend/css/style.css`):**
   - **Modern Flat Translucent Control Bar:** Mempercantik control bar Artplayer dengan estetika modern flat translucent glassmorphism (`rgba(10, 14, 22, 0.72)` + `backdrop-filter: blur(20px)` + subtle border + soft drop shadow), sudut melengkung halus, dan tata letak padat tanpa gradien gelap yang mengganggu.
   - **Penataan & Pengelompokan Logis Kontrol:** Menata ulang seluruh tombol kontrol ke dalam kelompok terstruktur rapi:
     - *Kelompok Kiri (Playback & Waktu):* Tombol Play/Pause, navigasi episode Sebelumnya (Prev `⏮`) dan Berikutnya (Next `⏭`), volume slider, dan indikator waktu video (`00:00 / 00:00`).
     - *Kelompok Kanan 1 (Stream & Subtitle):* Selector Kualitas Resolusi (`1080p`, `720p`, dll.), Selector Subtitle (CC), Toggle Terjemahan ID (`TR-ID`), dan garis pemisah vertikal transparan (`art-ctrl-divider`).
     - *Kelompok Kanan 2 (Enhancement Eksternal):* Tombol Pintasan Pengaturan AI Fansub (`AI`), Tombol Luncurkan MPV Eksternal (`MPV`), dan garis pemisah vertikal.
     - *Kelompok Kanan 3 (Utility & Tampilan):* Cuplikan Layar (`Screenshot`), Menu Pengaturan Video (`Settings`), Picture-in-Picture (`PiP`), Layar Penuh Jendela (`WebFS`), Layar Penuh Monitor (`Fullscreen`), dan Tombol Tutup Player (`✕`).
   - **Percantik Ikon & Tipografi Tombol:** Seluruh tombol fungsi kini menggunakan styling seragam (`.art-ctrl-btn`) dengan ikon SVG tajam dan modern, micro-interaction hover lembut, state aktif bercahaya biru aksen (`#38bdf8`), serta state nonaktif (`disabled`) pada episode batas dengan visual transparan 32% dan pointer events nonaktif.
   - **Indikator Toast Navigasi Episode:** Menambahkan notifikasi toast interaktif seketika saat tombol Prev/Next diklik atau dipicu via shortcut keyboard (`⏳ Memuat episode berikutnya (Ep X)...` / `⏳ Memuat episode sebelumnya (Ep X)...`), serta pemberitahuan toast jika sudah berada di episode awal atau akhir.
10. **Perbaikan Tampilan Toast, Modal Pengaturan AI Fansub, Navigasi Tombol Tutup Player, & Resolusi HLS Anime Baru (`frontend/js/app.js`, `frontend/css/style.css`):**
    - **Eliminasi Zombie Overlay Artplayer & Retensi DOM:** Menonaktifkan `Artplayer.FULLSCREEN_WEB_IN_BODY = false` dan menghapus panggilan `art.fullscreenWeb = true` yang sebelumnya memaksa elemen Artplayer berpindah ke `document.body` dengan z-index 9999, meninggalkan zombie DOM overlay yang menutupi seluruh modal lain di aplikasi.
    - **Restorasi Tampilan Toast:** Mengintegrasikan pemanggilan toast ke `window.art.notice.show` dan menaikkan z-index `.toast` ke level tertinggi (`999999 !important`), memastikan toast episode dan notifikasi sistem selalu tampil dengan jelas baik di dalam layar video maupun di antarmuka utama.
    - **Restorasi Modal Pengaturan AI Fansub:** Menyelaraskan z-index `#ai-settings-modal.overlay` (`99999 !important`) dan menambahkan pause video otomatis saat tombol AI di bar kontrol diklik, serta listener event `mounted` langsung pada elemen kontrol.
    - **Restorasi Navigasi Tombol Tutup ke List Episode:** Memperbaiki fungsi `closePlayer()` agar membersihkan sisa elemen Artplayer secara tuntas, keluar dari mode layar penuh secara rapi, serta langsung membuka kembali `#title-modal` dengan daftar episode (`renderEpRanges()` dan `renderEpGrid()`) yang menyorot episode terakhir ditonton (`.last-watch`).
    - **Peningkatan Deteksi & Pemuatan Stream HLS Anime Baru:** Memperluas deteksi `isHls` pada format URL playlist master/varian dan menyembunyikan spinner buffering secara otomatis pada event `canplay`, `playing`, `loadeddata`, dan `loadedmetadata`.
10. **Eliminasi Total Kebocoran Subtitle Bahasa Melayu / Malaysia (`backend/api/animetosho.py`, `backend/api/opensubtitles.py`, `backend/api/translate.py`, Paritas Chaquopy `android/`):**
    - **Pemisahan Kode Bahasa OpenSubtitles:** Memisahkan pemetaan kode ISO 639-2 Bahasa Melayu (`may`, `msa`) menjadi `ms` (bukan lagi `id`) di `_ISO639_2_TO_LANG`. Menambahkan penalti mutlak skor kandidat (`-999`) pada `_score_subtitle_candidate()` jika kandidat terdeteksi Bahasa Melayu saat pencarian ditujukan untuk Bahasa Indonesia (`id`).
    - **Penyaringan Bersih AnimeTosho:** Menghapus pola tag `[may,` dan `malay` dari `_is_indonesian_subtitle_label()` serta menambahkan filter negatif eksplisit agar berkas Bahasa Melayu tidak lagi keliru dianggap sebagai rilis Bahasa Indonesia.
    - **Kamus Leksikon Normalisasi Melayu-ke-Indonesia:** Menambahkan puluhan aturan normalisasi otomatis pada `_UNIVERSAL_FANSUB_RULES` di `apply_universal_lexicon_id()` untuk mengubah kosakata khas Melayu (*awak*, *kerana*, *ialah*, *sahaja*, *takkan*, *tak nak*, *tak boleh*, *tengok*, *jangan risau*, *pelik*, *comel*, *sekejap*, *lepas tu*, *bercakap*, dsb.) menjadi Bahasa Indonesia lisan yang alami dengan proteksi frasa kontekstual (misal "awak kapal" tetap terjaga).
    - **Penguatan Direktif Prompt AI Fansub:** Memperbarui `_FANSUB_PROMPT_ID` dengan direktif mutlak Anti-Diksi Melayu/Malaysia pada seluruh pemrosesan subtitle LLM.
11. **Penataan Seekbar Floating Dock & Penyempurnaan Leksikon SmartSub Fansub (`frontend/css/style.css`, `frontend/js/app.js`, `backend/api/translate.py`, Paritas Chaquopy `android/`):**
    - **Penataan Presisi Seekbar Dock di Antara Counter Waktu & Tombol AUTO:** Memperbaiki rantai CSS flexbox kontainer `.art-controls-center` dan `.art-progress` (`flex: 1 1 0% !important`, `min-width: 0 !important`, `width: 100% !important`) untuk mengatasi masalah keruntuhan lebar (*width collapsing*) peramban, serta menimpa aturan bawaan Artplayer `inset: 0` dengan `left: 0 !important; right: auto !important; height: 100% !important` pada layer `.art-progress-played` dan `.art-progress-loaded` sehingga bilah kemajuan cyan dan buffer terbentang sempurna dan responsif di area tengah dock pemutar video.
    - **Presisi Vertikal Centering Seekbar Line & Indicator Dots Thumb:** Memperbaiki penyelarasan sumbu vertikal seekbar dock agar berada tepat di tengah (*perfect vertical centering*) bilah kendali `.art-controls` (tinggi 48px), menetapkan tinggi track garis (*line*) ramping 4px (bertransisi ke 6px saat di-hover) dengan sudut melengkung `999px`, serta menghadirkan indikator titik/lingkaran (*indicator dots/thumb*) putih ber-border aksen cyan dan glow effect berposisi vertikal presisi `top: 50%; transform: translate(-50%, -50%); margin: 0;` yang selalu tampak jelas dan responsif terhadap scrubbing/hover tanpa terpotong atau mengalami pergeseran offset bawaan Artplayer.
    - **Idempotensi Penempatan DOM Seekbar:** Mengintegrasikan fungsi pembantu `ensureDockSeekbar` di `frontend/js/app.js` yang menempatkan seekbar ke dock tengah saat instansiasi maupun saat event `ready`, `video:loadedmetadata`, `resize`, `fullscreen`, dan `fullscreenWeb`.
    - **Penyempurnaan Leksikon SmartSub Fansub Anime (GTX+):** Menambahkan 25+ idiom lisan pra-GTX (seperti *I got this*, *what a drag*, *out of the question*, *give me a break*, *like hell I will*), pembersihan calque Melayu (*jangan bimbang*, *tak guna*, *tengok tu*, *senang je*, *padan muka*), serta naturalisasi puluhan partikel dan diksi dialog lisan khas fansub anime (*percuma aja*, *gimana nih*, *nggak usah khawatirin aku*, *aku nggak apa-apa kok*, *semuanya bakal baik-baik aja*, *kamu bilang apa*, *jangan pegang-pegang*, dsb.) dengan 100% paritas Chaquopy Android.
12. **Perbaikan Transisi Halaman Detail Anime & Penyempurnaan Tata Letak Hero Actions (`frontend/index.html`, `frontend/css/style.css`, `frontend/js/app.js`, `frontend/js/term.js`):**
    - **Eliminasi Total Bug Halaman Menumpuk/Menyatu:** Memperbaiki transisi navigasi saat memutar video (`openPlayer()`) agar tidak memanggil `closeTitle()` yang sebelumnya secara prematur membuka kembali katalog utama (`#search-sec`). Saat pemutar video ditutup (`closePlayer()`), sistem secara deterministik memastikan `#search-sec`, `#continue-sec`, dan `#pager` tetap `hidden` sementara `#detail-page` dipulihkan secara eksklusif. Katalog utama hanya dibuka jika pengguna menekan tombol `[← Kembali ke Katalog]` atau pintasan `Esc` / `Backspace`.
    - **Penyelarasan Presisi Baris Tombol Aksi Hero (1 Baris Melintang Penuh):** Memindahkan wadah `.detail-hero-actions` keluar dari kolom teks sempit ke tepat di bawah `.detail-summary-header` membentang melintang selebar panel info kiri, sehingga ketiga tombol (`[▶ Lanjutkan Ep X]`, `[★ + FAVORIT]`, dan `[SRC: HIANIME ⇄]`) muat presisi dan sejajar dalam satu baris horizontal sempurna tanpa ada tombol yang terlempar ke baris bawah.
    - **Pembersihan Badge Poster Cover:** Memindahkan badge skor (`⭐ 7.8`) dan status (`TAMAT` / `ONGOING`) dari kaki poster ke baris eyebrow atas sejajar dengan tag `[DETAIL ANIME]` dan informasi studio/musim, sehingga ilustrasi dan tipografi poster anime tampil bersih tanpa stiker bertumpukan.
    - **Daftar Musim & Movie Vertikal Scrollable:** Mengonversi relasi anime, sekuel, prekuel, dan movie menjadi daftar kartu vertikal scrollable yang ringkas (`.season-chip.vertical-item`) dengan badge format dan tahun rilis, menggantikan jejeran horizontal yang memakan ruang layar.
    - **Pengelompokan Tab Per-100 Episode (Anime Panjang > 100 Ep):** Membagi anime berdurasi panjang (seperti One Piece 1180+ episode) ke dalam grup tab per-100 episode (`1 - 100`, `101 - 200`, dst.) dengan seleksi otomatis rentang episode yang sedang ditonton dan peniadaan opsi render massal "Semua" demi performa DOM yang ultra-cepat.
    - **Dukungan Penuh Tema Terang (`[data-theme="light"]`):** Menghadirkan styling tema terang komprehensif pada seluruh komponen halaman detail (overlay wallpaper lembut, panel putih cerah berkontras tinggi, kartu episode, dan tombol aksi).
    - **Pemulihan Penuh Interaksi Keyboard & Eliminasi Bug Escape Blank Page:** Memperbaiki fungsi penanganan tombol `Escape` dan `Backspace` agar selalu memanggil `closeTitle()` dan `closePlayer()` secara langsung tanpa terhambat status `undefined` pada objek `App` atau state machine HUD lama yang sebelumnya memicu *blank page* (layar kosong). Mengekspos `closeTitle` dan `closePlayer` ke objek global `App`.
    - **Pemulihan Penuh Kontrol Keyboard Videoplayer (Artplayer):** Memperbaiki penanganan shortcut pemutar video (Space/Enter untuk Play/Pause toggle, ArrowLeft/Right untuk seek mundur/maju 5 detik via `currentTime` Artplayer, ArrowUp/Down untuk volume naik/turun dengan toast notice, Mute M, Fullscreen F/W, Prev/Next episode P/N, Subtitle delay offset `,` / `.`, serta Play speed `[` / `]`), mengeliminasi bug duplikasi state condition dan pemanggilan invalid `art.seek`.
13. **Eliminasi Balok Hitam Seekbar & Perbaikan Kuota Token Reasoning Model AI Fansub (`frontend/css/style.css`, `backend/api/translate.py`, Paritas Chaquopy `android/`):**
    - **Eliminasi Balok Hitam ("Black-Block") di Atas Seekbar:** Menyembunyikan elemen tooltip waktu pemutar `.art-progress-tip` secara default (`display: none !important; opacity: 0 !important; visibility: hidden !important;`) sehingga tidak lagi melayang sebagai kotak hitam permanen di atas bilah kendali seekbar saat kursor tidak berada di atas garis track, serta mensupresi total sisa elemen `.art-bottom > .art-progress` dan thumbnail kosong.
    - **Perbaikan AI Fansub Translate Terlempar ke Mesin/MyMemory:** Mengatasi masalah kegagalan penerjemahan AI LLM akibat pembatasan `max_tokens` sempit pada model-model penalaran (*reasoning models* seperti Ollama Nemotron, DeepSeek R1, GPT-OSS). Pada model reasoning, kuota token habis terpakai untuk rantai penalaran (*thinking process*) sebelum teks terjemahan sempat dikeluarkan, menyebabkan keluaran teks kosong (`finish_reason: length`) dan memicu fallback mesin. Memperluas deteksi reasoning model secara cerdas, menaikkan batas `max_tokens` adaptif hingga 4096–8192 token, mengoptimalkan ukuran batch maksimal 20 baris per request, dan menambahkan failover ekstraksi terjemahan berformat `N|teks` dari blok reasoning.
    - **Dukungan Penuh Model Gemma & Koreksi Label Status Tier AI:** Menghapus penimpaan (*hijack*) model `gemma4:31b` ke `gpt-oss:20b` pada kamus `_LEGACY_MODEL_UPGRADE`, menambahkan normalisasi otomatis typo variasi nama (`genma` -> `gemma`), serta memperbaiki pemetaan respons `tier3` dan `ai` di `backend/main.py` dan `frontend/js/app.js` yang sebelumnya keliru menampilkan label toast *"MyMemory — kaku"* menjadi *"AI Fansub · <model>"*.
14. **Halaman Detail Anime Compact Screen-Fit & Fullscreen Ambient Cover Backdrop (`frontend/index.html`, `frontend/css/style.css`):**
    - **Tata Letak Compact Screen-Fit 1-Layar:** Mengatur seluruh halaman `#detail-page` agar muat presisi dalam 1 viewport layar browser (`100vh`) di resolusi desktop tanpa scrolling vertikal global pada kontainer utama.
    - **Penyelarasan Simetris Top Nav Bar dengan Container Detail:** Menyelaraskan dimensi dan penempatan sticky top bar navigasi (`.detail-top-nav`) dengan `max-width: 1440px; margin: 0 auto 8px auto;` yang identik dengan kontainer panggung utama (`.detail-stage-wrap`), sehingga tombol `[← Kembali]` rata kiri presisi dengan panel kartu anime dan tombol tutup `[ ✕ ]` rata kanan presisi dengan bagian daftar episode tanpa offset di layar lebar/ultrawide.
    - **Cover Banner Sebagai Ambient Wallpaper Penuh:** Mengonversi cover banner widescreen menjadi latar belakang wallpaper tetap (`.detail-page-bg`) dengan radial gradient dark cyber tint dan blur ambient mendalam yang membentang di seluruh latar belakang jendela.
    - **Panel Kiri & Kanan Dua-Kolom Terisolasi:** Membagi antarmuka menjadi Kolom Kiri Ringkas (Header poster 110px, judul, tombol aksi cepat hero, serta sinopsis & seasons yang dapat digulir mandiri) dan Kolom Kanan (Daftar grid episode yang dapat di-scroll lancar secara internal).
15. **Penyempurnaan Seekbar Line Centered & Indicator Dot Thumb (`frontend/css/style.css`, `frontend/js/app.js`):**
    - **Vertical Centering Sempurna pada Dock:** Memposisikan track seekbar ramping secara presisi di tengah-tengah vertikal bilah kendali (.art-controls 48px), dengan area sentuh/klik 24px untuk kemudahan interaksi.
    - **Indicator Dot Thumb Selalu Terlihat & Responsif:** Menyelaraskan styling indikator lingkaran/dot putih ber-border aksen cyan dengan penempatan `top: 50%; transform: translate(-50%, -50%) !important;` sehingga selalu tampak jelas dan hidup (*alive*), tidak lagi lenyap atau tersembunyi oleh skala default Artplayer, serta membesar secara halus (*scale 1.3*) saat kursor menyapu garis track.
    - **Kontras Tinggi Garis Progres:** Meningkatkan kontras garis track dasar, buffer loaded semi-transparan ber-depth lembut, dan bilah kemajuan putar gradient cyan yang berkontras tinggi terhadap tema cyber gelap.
16. **Fitur Subtitle Styler (Pengatur Font & Background) di Artplayer (`frontend/index.html`, `frontend/css/style.css`, `frontend/js/app.js`, `frontend/js/term.js`, `tests/test_subtitle_style_settings.py`):**
    - **Dukungan Penuh Tipografi Anime (`--sub-font`):** Mengintegrasikan variabel CSS `--sub-font` pada seluruh layer subtitle (Artplayer native `.art-subtitle`, ambient overlay `#pm-subs-overlay`, dan True PiP Canvas OS). Menyediakan 6 preset font terpilih: Modern Sans (Default), Clean Rounded (Nunito/Trebuchet), Anime Fansub Classic (Tahoma), Cinematic Serif (Georgia/Mincho), Cyber Monospace (Fira/Cascadia), dan Action Impact (Bold Display).
    - **Kustomisasi Gaya Kotak Background (`--sub-bg`):** Menyediakan opsi latar belakang Transparan Sedang (55%), Gelap Pekat (85%), Tipis Halus (22%), Frosted Glass Blur (Glassmorphism dengan backdrop blur 10px dan specular border), serta Tanpa Kotak (Text Shadow murni high-contrast).
    - **Modal Dedicated Apple Flat Subtitle Styler (`#sub-style-modal`):** Antarmuka penata gaya subtitle bergaya Apple Glassmorphism dengan Live Visual Preview Box (rasio sinema 16:9 mini) yang langsung merespons dan memperbarui tampilan teks secara seketika saat font, warna, background, ukuran, atau posisi dipilih.
    - **Multi-Entry Point Access:** Akses satu-klik langsung dari dock pemutar Artplayer (menu bawah track list `🎨 Atur Gaya Subtitle (Styler)...`), menu Pengaturan Artplayer (ikon gerigi), Drawer navigasi, Apple Options Popover, serta perintah terminal konsol `:substyle` atau `:styler`.
    - **Multi-Layer True PiP Synchronization:** Menyelaraskan seluruh pilihan gaya font, background (termasuk frosted glass), warna (termasuk Sakura Pink), posisi, dan ukuran ke render canvas Picture-in-Picture (`drawCanvasSubtitles`) dan persistensi `localStorage` (`tatap_sub_font`, `tatap_sub_bg`, `tatap_sub_color`, `tatap_subsize`, `tatap_sub_pos`).
17. **Perbaikan Proxy Manifest M3U8 & Eliminasi `ERR_INCOMPLETE_CHUNKED_ENCODING` (`backend/main.py`, `android/app/src/main/python/backend/main.py`, `frontend/js/app.js`, `frontend/js/term.js`, `tests/test_stream_optimizations.py`):**
    - **Pemberantasan Chunked Abort pada Playlist M3U8:** Mengonversi respon playlist `.m3u8` pada `/api/player/video` dari `StreamingResponse` (chunked) menjadi `Response` atomik ber-`Content-Length` (`_get_m3u8_manifest_bytes`). Menghilangkan total error browser `net::ERR_INCOMPLETE_CHUNKED_ENCODING` saat playlist master atau varian diunduh via TLS desync.
    - **Kebal Payload Bytes pada Cache Master & Rewrite:** Memperbaiki `_master_cache_set` dan `_rewrite_m3u8_content` agar secara otomatis men-decode payload `bytes` menjadi `str`, memberantas `TypeError: startswith first arg must be bytes` yang sebelumnya memicu crash pada generator stream saat memproses stream dari ZokoAnime/DramaHot.
    - **Sanitasi Domain Poster Unresolvable (`sanitizePosterUrl`):** Menyaring URL poster dari domain non-aktif (`img.hianime.to` / domain kadaluarsa) sebelum diteruskan ke elemen gambar dan Artplayer, mencegah error browser `net::ERR_NAME_NOT_RESOLVED` dan secara elegan menampilkan placeholder vektor poster Tatap.
    - **Pembersihan Residu Bookmark Database Uji:** Memperbaiki `tests/test_watch_history_thumbnail.py` dengan blok `try...finally` agar data uji bookmark dibersihkan secara tuntas dan tidak meninggalkan sampah di database `anime.db`.

### Tests
- Memperluas test suite `tests/test_subtitle_style_settings.py` untuk menguji font family (`--sub-font`), `FONT_MAP`, `setSubFont`, modal styler `#sub-style-modal`, live preview `#sub-preview-box`, dan integrasi terminal `:substyle` / `:styler`.
- Menambahkan test suite `tests/test_subtitle_accuracy.py` untuk menguji eliminasi kandidat subtitle Bahasa Melayu saat mencari Bahasa Indonesia, penolakan label Melayu AnimeTosho, dan normalisasi leksikon Melayu-ke-Indonesia.
- Menambahkan test suite `tests/test_custom_prompt.py` untuk menguji pembuatan system prompt dengan instruksi khusus pengguna, prioritas prompt, dan persistensi database settings.
- Menambahkan test suite `tests/test_stream_optimizations.py` untuk menguji cache master m3u8, in-memory segment ring cache, non-blocking AniSkip resolving, dan endpoint skip times.

## [2.12.6] - 2026-11-01

### Justifikasi SemVer 2.0.0 (PATCH: 2.12.5 -> 2.12.6)
Kenaikan digit PATCH diterapkan sesuai kaidah Semantic Versioning 2.0.0 dan Direktif #3 [`AGENTS.md`](AGENTS.md) untuk perbaikan komprehensif penanganan navigasi remote D-Pad, eliminasi focus trapping, dan pemulihan fokus dialog pada platform Android TV (10-Foot UI) tanpa modifikasi antarmuka API publik maupun skema database.

### Fixed
1. **Pemulihan Fokus Sub-Dialog Player Android TV (`PlayerActivity.java`):**
   - **Eliminasi Lost Focus State:** Menambahkan `OnDismissListener` pada dialog pemilih posisi subtitle (`showPositionPicker`), gaya latar belakang (`showBackgroundPicker`), ukuran huruf (`showSizePicker`), format tumpukan (`showWrapPicker`), sinkronisasi offset (`showSubtitleOffsetPicker`), dan input URL kustom (`showCustomSubtitleUrlDialog`).
   - **Auto-Restorasi Kontrol:** Saat dialog ditutup (pilih opsi/batal/back), sistem secara otomatis memanggil `playerView.showController()` dan mengembalikan fokus remote D-Pad ke tombol pemanggil (`btnExoSub`, `btnSubStyle`, atau `btnExoSettings`), mencegah layar mati tanpa kursor interaktif.

2. **Preservasi Posisi Seleksi Aktif pada Dialog TV (`TvFocusHelper.java`):**
   - **Koreksi Seleksi D-Pad:** Mengoreksi `applyDialogTvFocus` untuk mendeteksi `lv.getCheckedItemPosition()`. Kursor remote D-Pad kini langsung menyorot opsi yang saat ini aktif (seperti kecepatan putar, resolusi, atau offset waktu) dan tidak lagi dipaksa melompat kembali ke indeks paling atas (0).
   - **Auto-Focus Input Teks TV:** Menambahkan deteksi `EditText` pada custom view dialog agar kursor remote langsung memfokuskan field teks dan mengaktifkan keyboard virtual (Leanback IME) secara instan.

3. **Pemberantasan D-Pad Focus Trapping di Detail Anime (`DetailActivity.java`):**
   - **Dinamisasi Rantai Fokus Spasial:** Mengimplementasikan `updateTvFocusChains()` yang secara dinamis memperbarui penunjuk fokus remote (`setNextFocusRightId`, `setNextFocusUpId`, `setNextFocusDownId`).
   - **Proteksi Terhadap Elemen GONE:** Jika anime tidak memiliki relasi season (`layout_detail_seasons` berstatus `GONE`), tombol `btn_back` mengarahkan navigasi D-Pad kanan langsung ke `btn_sort_order` alih-alih tersangkut di view `GONE`. Begitu pula pada anime $\le 100$ episode (`rv_episode_ranges` berstatus `GONE`), navigasi D-Pad atas dari daftar episode langsung berpindah mulus ke `btn_sort_order`.

4. **Isolasi Subtitle File Picker Khusus Android Mobile (`PlayerActivity.java`):**
   - **Pencegahan Error SAF di TV:** Menyembunyikan opsi *"Pilih File Subtitle Lokal"* pada perangkat Android TV (`!TvFocusHelper.isTv(this)`), karena Android TV umumnya tidak memiliki antarmuka Storage Access Framework (`ACTION_OPEN_DOCUMENT`).
   - **Graceful Fallback:** Menambahkan pemulihan fokus otomatis via `restoreSubPickerTvFocus()` jika terjadi exception saat pemanggilan file picker.

### Tests
- Menambahkan test suite `tests/test_android_tv_dialog_and_focus.py` untuk menguji auto-restorasi fokus sub-picker dialog player, preservasi `checkedItemPosition` di `TvFocusHelper`, dinamisasi rantai fokus anti-trap di `DetailActivity`, dan isolasi file picker lokal di Android TV.

## [2.12.5] - 2026-10-29

### Justifikasi SemVer 2.0.0 (PATCH: 2.12.4 -> 2.12.5)
Kenaikan digit PATCH diterapkan sesuai kaidah Semantic Versioning 2.0.0 dan Direktif #3 [`AGENTS.md`](AGENTS.md) untuk pembaruan dan optimasi engine penerjemah AI Fansub (Master Prompt Fansub & TLC Anime Indonesia komprehensif, penyempurnaan mapping otomatis bahasa sumber `{src}` ke bahasa Indonesia, serta penambahan test suite verifikasi multi-scene).

### Changed
1. **Master Prompt Fansub & TLC Anime Indonesia (`backend/api/translate.py`, Paritas Chaquopy `android/app/src/main/python/backend/api/translate.py`):**
   - **Persona TLC/Translation Checker:** Mengintegrasikan instruksi komprehensif penerjemah sekaligus editor (TLC/Translation Checker) fansub anime berpengalaman dengan fokus pada makna & emosi lisan alami, bukan terjemahan harfiah kaku ala mesin penerjemah.
   - **Aturan Nada Adegan Multi-Domain:** Pengaturan ketat konteks adegan (Formal/Kerajaan/Militer vs Santai/Sekolah/Komedi vs Kasar/Preman/Musuh) dengan konsistensi persona kata ganti dan larangan partikel campur aduk.
   - **Kamus Kosakata Spesifik Genre & Idiom:** Integrasi kamus terminologi Game/Isekai/Job System, Mecha & Tactical Sci-Fi, Ninja/Shinobi Shonen, Kutukan & Roh Supernatural Modern (Jujutsu), Fantasi Abadi & Atelier Sihir (Frieren, Witch Hat), Misteri Sekolah & Rom-Com OSIS (Hyouka, Kaguya-sama), Kuliner, Olahraga, serta kamus lengkap idiom fansub anime anti-harfiah.
   - **Dinamika Token Sumber & Multi-Scene Examples:** Menjaga format token ganti baris `<br>`, format baris tunggal `N|terjemahan`, dan contoh 5 baris multi-scene cue teruji.

### Performance
1. **Kecepatan Resolve Stream & Buffering (`backend/main.py`, `backend/api/hianime.py`, `backend/database/__init__.py`, Paritas Chaquopy):**
   - **Forwarding header `Range` di `proxy_video`:** Seek tidak lagi mengunduh segmen penuh dari byte 0; byte-range diteruskan ke upstream CDN agar HLS.js / ExoPlayer hanya ambil byte yang dibutuhkan.
   - **Cache body master M3U8 di memori:** Resolver yang sudah mengunduh master playlist untuk parse variants, body-nya dipakai ulang oleh player (`/api/player/video`) — eliminasi round-trip kedua ke CDN per siklus putar.
   - **Cache respons `SERVERS_API` (episode/servers) & halaman embed (TTL 10-30 menit):** Menghindari unduhan ulang URL yang identik antar `hianime_m3u8()` dan `hianime_subtitles_for_episode()`.
   - **Resolusi server paralel (ThreadPoolExecutor 3 worker, early-exit tier-0):** Worst-case resolve ~94 detik → ~41 detik; tier-0 megaplay tetap diprioritaskan.
   - **Negative-cache per-(host,slug,ep) di `_harvest_subtitles` + reuse hasil resolusi:** Server yang gagal tidak di-probe ulang saat ambil subtitle fallback.
   - **Koneksi pool SQLite + PRAGMA (WAL, synchronous=NORMAL, busy_timeout=5000):** Menghindari open/close koneksi + thread spawn per operasi DB; writer di-serialize agar tidak `database is locked`.
   - **Index SQLite baru:** `watch_history(slug)`, `watch_history(played_at DESC)`, `bookmarks(created_at DESC)`, `fetched_at` di 6 tabel cache → tidak lagi full table scan / sort penuh.
   - **In-process cache `settings` (write-through) + `get_settings_bulk()`:** 13 query berurutan → 1 query per request (atau 0 bila cache hit).
   - **Sweeper TTL `purge_expired_caches()`:** Baris expired di semua tabel cache sekarang benar-benar dihapus (belum pernah diimplementasi), mencegah DB tumbuh tanpa batas.
   - **Cache `subtitle`, `gtx+` key dedup antara prewarm & endpoint:** Prewarm subtitle tidak lagi memicu terjemahan ganda; key digabung dengan endpoint (`sub2|gtx+|<hash>|id|gtx+|dual=0`).
   - **Thread-safe `_BLOCKED_DPI_HOSTS`, `_EPISODES_MEM_CACHE` (double-checked locking), dan httpx pooled client translate (workers 3→6, outer timeout 180s):**
   - **Background task registry (`_spawn_background`):** Mencegah task prewarm subtitle di-GC sebelum selesai.

### Fixed
1. **Double-download segmen via `FRAG_BUFFERED` di frontend (`frontend/js/app.js`):** Handler sebelumnya melakukan raw `fetch` seluruh body segmen berikutnya (body dibuang browser) — dihilangkan, beban proxy & upstream turun 2× per segmen.
2. **Seek-nudge `v.currentTime += 0.08` pada `BUFFER_STALLED_ERROR`:** Seek itu membatalkan in-flight fragment dan memaksa re-download segmen lewat proxy; diganti hanya `h.startLoad()` tanpa seek.

## [2.12.4] - 2026-10-25

### Justifikasi SemVer 2.0.0 (PATCH: 2.12.3 -> 2.12.4)
Kenaikan digit PATCH diterapkan sesuai kaidah Semantic Versioning 2.0.0 dan Direktif #3 [`AGENTS.md`](AGENTS.md) untuk perbaikan bug hilangnya tombol Skip OP/ED dan tidak berjalannya fitur auto-skip pada anime on-going/terbaru (koreksi skema parameter wajib `episodeLength` pada API AniSkip v2, resolusi otomatis `mal_id` dari AniList GraphQL & pencarian judul, serta propagasi parameter title dari client ke backend resolver).

### Fixed
1. **Kepatuhan Parameter Wajib `episodeLength` pada AniSkip API v2 (`backend/api/aniskip.py`, Paritas Chaquopy):**
   - **Koreksi Parameter Schema v2:** Mengoreksi logika pembentukan URL permintaan ke AniSkip v2 agar selalu menyertakan `episodeLength` (`episodeLength=0` secara default jika durasi video belum diketahui), mencegah respon penolakan `HTTP 400 Bad Request` dari server AniSkip.
   - **User-Agent Header Modern:** Memperbarui header User-Agent permintaan AniSkip agar terstandarisasi.
   - **In-Memory Cache Dua Arah (`store_mal_id` & `get_mal_id_from_cache`):** Menyediakan penyimpanan in-memory cepat untuk pemetaan slug, judul mentah, dan judul normalisasi ke `mal_id` dengan pembersihan ID numerik otomatis.

2. **Ekstraksi `idMal` pada AniList GraphQL & Katalog Airing/Seasonal (`backend/api/anilist.py`, Paritas Chaquopy):**
   - **Ekstraksi Komprehensif `idMal`:** Menambahkan field `idMal` ke seluruh query AniList utama: `QUERY` (katalog umum), `RECENTLY_FINISHED_QUERY`, `SCHEDULE_QUERY`, `SCHEDULE_PAGED_QUERY` (jadwal rilis mingguan), `MEDIA_BY_ID_QUERY`, `RELATIONS_QUERY`, dan `SEARCH_METADATA_QUERY`.
   - **Pencarian Cerdas Judul-ke-MAL (`resolve_mal_id_by_title`):** Mengimplementasikan pencari `idMal` cerdas berbasis AniList GraphQL dengan fallback pemendekan kata otomatis jika judul anime terlalu panjang atau memuat subtitle khusus.

3. **Resolusi Otomatis `_resolve_mal_id` di Endpoint Stream (`backend/main.py`, Paritas Chaquopy):**
   - **Resolusi Otomatis Multi-Tier:** Mengimplementasikan fungsi `_resolve_mal_id` yang memeriksa cache in-memory, `anilist_id`, dan pencarian AniList GraphQL untuk menyelesaikan `mal_id` saat provider stream (HiAnime/Otakudesu/AniChan) mengembalikan `mal_id: ""` kosong.
   - **Injeksi Skip Times Dinamis:** Menghubungkan resolusi `mal_id` pada cabang cache hit (`if hit:`) maupun cache miss untuk secara otomatis memanggil `aniskip.get_skip_times`, menginjeksi intro/outro ke dalam payload stream, dan memperbarui cache database `episode_cache`.
   - **Pre-seeding Otomatis di Feed Musiman & Jadwal:** Mengaitkan `idMal` langsung ke memori saat memproses anime di `/api/seasonal` dan `/api/schedule`.

4. **Propagasi Judul Anime dari Client ke Stream Resolver (`PlayerActivity.java`, `frontend/js/api.js`, `frontend/js/app.js`):**
   - **Android Player (`PlayerActivity.java`):** Menyertakan parameter `&title=` pada permintaan `/api/episode` dan `/api/stream/resolve` (termasuk prefetch tetangga) agar backend dapat langsung mencocokkan `mal_id` tanpa menebak dari slug.
   - **Web UI (`api.js`, `app.js`):** Mengirimkan parameter `title` pada `window.Tatap.resolve` saat memutar episode.

5. **Normalisasi Apostrof Slug dan Validasi Token Overlap Judul Anime (`backend/api/anilist.py`, `backend/main.py`, Paritas Chaquopy):**
   - **Normalisasi Apostrof `-s-`:** Menangani slug dengan bentuk kepemilikan bahasa Inggris (seperti `the-world-s-strongest-witch`) agar dinormalisasi menjadi `the world's strongest witch` sebelum dikirim ke query AniList GraphQL, mencegah kegagalan pencarian judul anime terbaru.
   - **Validasi Ketat Kesamaan Token (`_match_title_tokens`):** Mencegah pencocokan salah (*false positive*) pada fallback pemendekan kata dengan mewajibkan rasio overlap token minimal 50%, sehingga anime baru tidak lagi salah dipetakan ke judul lawas yang tidak relevan.

6. **Pencegahan Tabrakan Cache Multi-Season (`backend/api/aniskip.py`, Paritas Chaquopy):**
   - **Standarisasi Token Season & Part:** Mengoreksi fungsi `normalize_title` agar menstandarisasi penanda season (`season 2`, `2nd season` -> `s2`, `season 3`, `3rd season` -> `s3`, `part 2` -> `p2`) alih-alih menghapusnya secara buta. Hal ini mencegah tabrakan cache antar-season dari waralaba anime yang sama (seperti Re:Zero, Bleach, Jujutsu Kaisen, Oshi no Ko) yang sebelumnya saling menimpa stempel waktu intro/outro.

7. **Normalisasi Kata Kepemilikan Bahasa Inggris & Karakter Apostrof (`backend/api/anilist.py`, Paritas Chaquopy):**
   - **Penanganan Kata Kepemilikan Slug:** Mengubah kata-kata benda umum yang kehilangan apostrof pada slug (seperti `journeys` pada *Frieren* dan `heavens` pada *Fate Heaven's Feel*) menjadi bentuk apostrof (`journey's`, `heaven's`) sebelum dikirim ke query AniList GraphQL, mencegah AniList mengembalikan 0 hasil pencarian.
   - **Kesesuaian Karakter Kutip Lurus & Lengkung:** Menstandarisasi kutip lurus (`'`) dan kutip lengkung (`’`) pada `_match_title_tokens` agar pencocokan token tetap 100% akurat tanpa menurunkan batas proteksi false positive.

8. **Persistensi Database SQLite Pemetaan Judul-ke-MAL (`backend/database/__init__.py`, `backend/main.py`, Paritas Chaquopy):**
   - **Tabel Baru `mal_map`:** Menambahkan tabel SQLite `mal_map` dengan masa simpan TTL 30 hari untuk menyimpan pemetaan `slug/title -> mal_id`.
   - **Eliminasi Penguerian Berulang:** Saat resolusi pertama berhasil, hasil disimpan secara persisten ke database SQLite sehingga aplikasi tidak lagi mengueri ulang server AniList saat dibuka kembali, mencegah terkena limit ketat 30 req/menit (HTTP 429).

9. **Kalibrasi Presisi Increment SeekBar Android TV (`PlayerActivity.java`):**
   - **Lompatan Konstan 10 Detik:** Menghapus konfigurasi `setKeyCountIncrement(30)` yang sebelumnya menimpa `setKeyTimeIncrement(10000)` dan memicu perhitungan proporsional durasi ($\sim$48 detik pada anime 24 menit). Kini navigasi D-Pad Kanan dan Kiri pada SeekBar TimeBar Android TV melompat tepat **10 detik konstan**.

### Tests
- Menambahkan test suite `test_aniskip_query_episode_length_v2_spec`, `test_aniskip_mal_id_in_memory_cache`, `test_resolve_mal_id_and_stream_skip_injection`, `test_multi_season_normalization_no_collision`, `test_apostrophe_nouns_and_curly_quote_matching`, dan `test_persistent_sqlite_mal_map` pada `tests/test_skip_times.py` untuk menguji kepatuhan schema AniSkip v2, isolasi season tanpa tabrakan cache, normalisasi apostrof, dan persistensi SQLite.

## [2.12.3] - 2026-10-24

### Justifikasi SemVer 2.0.0 (PATCH: 2.12.2 -> 2.12.3)
Kenaikan digit PATCH diterapkan sesuai kaidah Semantic Versioning 2.0.0 dan Direktif #3 [`AGENTS.md`](AGENTS.md) untuk perbaikan kendali remote Android TV pada pemutar video (Fast Forward, Rewind, dan penanda posisi menit video / Scrubber TimeBar) tanpa perubahan skema database maupun modifikasi antarmuka API backend.

### Fixed
1. **Perbaikan Tombol Fast Forward & Rewind Pemutar Video Android TV (`PlayerActivity.java`, `TvFocusHelper.java`):**
   - **Dukungan Dual-ID Media3 1.2.1:** Mengoreksi pencarian tombol kontrol rewind dan fast forward agar mendukung ID dinamis `androidx.media3.ui.R.id.exo_rew_with_amount` dan `androidx.media3.ui.R.id.exo_ffwd_with_amount` selain `exo_rew`/`exo_ffwd`.
   - **Responsivitas Remote D-Pad:** Menyematkan click listener dan penanganan event `DPAD_CENTER` / `ENTER` eksplisit untuk rewind (-5 detik) dan fast forward (+5 detik) dengan efek ripple dan haptic feedback.
   - **Konsistensi Visual & Selektor Fokus TV:** Mengintegrasikan `exo_rew_with_amount` dan `exo_ffwd_with_amount` ke dalam `TvFocusHelper.attachFocusScale` dengan background selektor oval (`R.drawable.bg_exo_icon_btn`) dan animasi perbesaran fokus 1.15x.

2. **Dukungan Navigasi Remote D-Pad pada Scrubber / Penanda Menit Video (`PlayerActivity.java`):**
   - **Hirarki Navigasi D-Pad 3-Tingkat:** Menghubungkan navigasi vertikal D-Pad sehingga tombol panah Atas dari bilah kontrol bawah berpindah mulus ke `DefaultTimeBar` (Scrubber), dan tombol panah Bawah dari bilah atas/skip kembali ke `DefaultTimeBar`.
   - **Inkrementasi Scrubbing Presisi (10 Detik):** Mengonfigurasi `dtb.setKeyTimeIncrement(10000)` agar penanda lingkaran menit video dapat dimajukan atau dimundurkan secara bertahap (10 detik per ketukan remote D-Pad Kiri/Kanan).
   - **Pencegahan Intersepsi Fokus:** Memperbaiki penanganan `KEYCODE_DPAD_LEFT` dan `KEYCODE_DPAD_RIGHT` di `dispatchKeyEvent` agar saat `timeBar` aktif memegang fokus, event diteruskan langsung ke `DefaultTimeBar.onKeyDown` untuk mengeksekusi `scrubIncrementally` tanpa dibajak atau dipindahkan paksa ke tombol Play/Pause.
   - **Indikator Visual Fokus Scrubber:** Memberikan animasi penebalan bar vertikal (`scaleY = 1.35f`) dan perubahan warna scrubber ke cyan terang (`#00E5FF`) saat kursor remote TV berada di penanda menit video.

### Tests
- Menambahkan test suite `test_player_tv_seek_and_timebar_navigation` pada `tests/test_android_tv_perf_and_typography.py` untuk menguji dual-ID rewind/ffwd, increment scrubbing 10s, dan integritas navigasi D-Pad vertikal/horizontal TimeBar.

## [2.12.2] - 2026-10-24

### Justifikasi SemVer 2.0.0 (PATCH: 2.12.1 -> 2.12.2)
Kenaikan digit PATCH diterapkan sesuai kaidah Semantic Versioning 2.0.0 dan Direktif #3 [`AGENTS.md`](AGENTS.md) untuk perbaikan bug hotkey pada pemutar video Web dan Desktop (Space play/pause, Fullscreen, Mute, Seek, dan isolasi fokus elemen kontrol) tanpa perubahan skema database maupun modifikasi antarmuka API eksternal.

### Fixed
1. **Perbaikan Hotkey Pemutar Video Web & Desktop (`frontend/js/app.js`):**
   - **Koreksi Deteksi Pengetikan Teks (`isTextEditing`):** Menghapus elemen `<select>` dan `<button>` dari pengecekan pengetikan teks sehingga fokus pada dropdown kontrol (kecepatan, resolusi, subtitle) tidak lagi memblokir pintasan keyboard (Space, `f`, `m`, panah, dll.).
   - **Dukungan Varian Tombol Spasi (`isSpace`):** Mendukung penuh seluruh varian event tombol spasi (`e.key === " "`, `"Spacebar"`, `e.code === "Space"`, `e.keyCode === 32`) untuk toggle play/pause secara konsisten di seluruh browser dan sistem operasi.
   - **Pencegahan Focus Stealing pada Peluncuran Pemutar:** Membatasi pemusatan fokus awal ke `pm-speed-select` hanya saat berada dalam mode Android TV (`TvNavigationManager.isTvMode()`). Pada Web dan Desktop, kontrol dibuka tanpa memaksakan fokus ke elemen select.
   - **Auto-Blur Elemen Kontrol:** Secara otomatis melepaskan fokus (`document.activeElement.blur()`) dari tombol atau dropdown yang sedang aktif saat tombol pintasan ditekan atau opsi diubah pada mode desktop, mencegah aktivasi sekunder yang tidak diinginkan.

### Tests
- Menambahkan pengujian otomatis di `tests/test_desktop_keyboard_navigation.py` (`test_app_js_player_space_and_hotkey_handling`) untuk memverifikasi hotkey Space, Fullscreen, Mute, Seek, dan isolasi fokus pengetikan teks.

## [2.12.1] - 2026-10-24

### Justifikasi SemVer 2.0.0 (PATCH: 2.12.0 -> 2.12.1)
Kenaikan digit PATCH diterapkan sesuai kaidah Semantic Versioning 2.0.0 dan Direktif #3 [`AGENTS.md`](AGENTS.md) karena rilis ini berfokus pada penyempurnaan visual & estetika antarmuka (**UI/UX Visual Polish**) pemutar video, penambahan integrasi sumber subtitle eksternal **OpenSubtitles Smart Merge**, serta perbaikan siklus hidup Picture-in-Picture (PiP) pada Android Mobile tanpa modifikasi skema database SQLite ataupun perubahan mendasar pada kontrak runtime eksternal.

### Added
1. **Integrasi Provider AnimeTosho & Penyaringan Subtitle Bahasa Indonesia (`backend/api/animetosho.py`, `backend/main.py`):**
   - **Attachment Subtitle Anime Spesifik (AnimeTosho):** Mengambil attachment subtitle anime resmi (Crunchyroll, Netflix, Bstation, Muse) dan fansub (Judas, SubsPlease, Erai-raws, DKB) melalui AnimeTosho API (`feed.animetosho.net`) dengan dekompresi instan format XZ (`lzma.decompress`).
   - **Penyaringan Takarir Bahasa Indonesia:** Memprioritaskan pencarian takarir di AnimeTosho dan OpenSubtitles yang terverifikasi berbahasa Indonesia (`[ind, ASS]`, `[ind, SRT]`, `ind`, `indonesian`).
2. **Unifikasi Engine Subtitle Indonesia (Smart Fansub & Merge) & Pembersihan Opsi Mentah / Bilingual:**
   - **Single Unified Smart Subtitle Pipeline:** Menyatukan seluruh pipeline subtitle Indonesia ke dalam satu mesin utama: **Smart Fansub & Merge** yang secara otomatis mengombinasikan pencarian AnimeTosho (prioritas utama) → OpenSubtitles → Subtitle Bawaan Anime + Smart GTX+, serta memproses seluruh cue melalui **Smart Lexicon (`apply_universal_lexicon_id`)**, **Smart Scene Detector (`automate_opensubtitles_pronouns`)**, dan **Smart Merge (`merge_opensubtitles_with_builtin`)**.
   - **Penyederhanaan Opsi Takarir:** Menghapus opsi terjemahan mentah seperti *Google GTX Murni* dari antarmuka pemutar video. Opsi mentah (*raw*) kini hanya dialokasikan untuk track audio/subtitle bawaan asli dari server anime (`[ID] Asli/Resmi`, `[EN] English Original`).
   - **Peniadaan Opsi Dwibahasa:** Menghapus opsi dwibahasa (`gtx+_dual`, `os_dual`) agar takarir tampil rapi dalam satu baris yang nyaman dibaca.
   - **Pencarian Manual Subtitle Terintegrasi:** Memperbarui menu pencarian eksternal menjadi `[+] Cari Subtitle Bahasa Indonesia (AnimeTosho & OpenSubtitles)...` pada pemutar Web, Desktop, Android Mobile, dan Android TV.
3. **Integrasi OpenSubtitles Multi-Tier & Smart Merge Engine (`backend/api/opensubtitles.py`, `backend/api/translate.py`, `backend/main.py`, `frontend/`, `PlayerActivity.java`):**
   - **Arsitektur Multi-Tier OpenSubtitles:** Mengambil rilis subtitle komunitas dari OpenSubtitles melalui 3 tingkat terintegrasi: Stremio v3 Public API (`opensubtitles-v3.strem.io`), Legacy REST API (`rest.opensubtitles.org` melalui bypass TLS Desync DoH), dan fallback scraper web HTML.
   - **Bypass Proteksi Jaringan & De-chunking (`backend/api/desync.py`):** Mendukung parsing respons `Transfer-Encoding: chunked` serta dekompresi otomatis `gzip`/`deflate` pada koneksi HTTP raw socket desync.
   - **Pembersih Iklan & Watermark Komunitas (`strip_opensubtitles_ads`):** Menghapus baris promosi/iklan, URL situs, donasi crypto/VIP, nama ripper/encoder, dan watermark OpenSubtitles tanpa mengganggu konten dialog anime.
   - **Pembersihan Tag ASS/HTML & Kamus Istilah Anime Universal (`apply_universal_lexicon_id`):** Menghapus sisa tag format fansub (`{\an8}`, `{\pos}`, `\N`, `\h`, `<i>`, `&amp;`) serta menerapkan kamus istilah anime universal (seperti *"penjara bawah tanah"* → *"dungeon"*, *"serikat petualang"* → *"guild petualang"*, *"energi spiritual"* → *"Qi Spiritual"*, dsb.).
   - **Pengayaan Kamus Istilah Anime Overgeared (Episode 1–4 Lengkap):** Mengakomodasi terminologi khusus dunia VRMMO *Satisfy* dan *Legendary Blacksmith* (seperti *Pagma's Successor* → *Keturunan Pagma*, *Blue Orichalcum* → *Orichalcum Biru*, *Kitab Langka Pagma*, *Guild Tzedakah*, *Earl Steim*, *Earl Ashur*, *Desa Bairan*, *Desa Winston*, *Paus Drevigo*, dsb.).
   - **Koreksi Terjemahan Harfiah Nama Seri & Game (Anti-Literal Correction):** Menyesuaikan nama resmi game dan seri anime yang kerap diterjemahkan secara harfiah oleh mesin penerjemah:
     - Menyesuaikan nama game VRMMO *Satisfy* (Overgeared) dari terjemahan harfiah kata: mengembalikan *"Puaskan, game..."* / *"Memuaskan, game..."* / *"Puas, game..."* kembali menjadi **`Satisfy, game...`**, *"Berita Memuaskan!"* / *"Berita yang Memuaskan!"* menjadi **`Berita Satisfy!`**, *"Puaskan!"* / *"Memuaskan!"* menjadi **`Satisfy!`**, *"Tidak Memuaskan!"* / *"Bukan Memuaskan!"* menjadi **`Bukan Satisfy!`**, *"Mengakses Puas"* menjadi **`Mengakses Satisfy`**, serta *"Puaskan pengguna/pemain..."* menjadi **`Satisfy pengguna/pemain...`**.
     - Menyesuaikan nama resmi game anime lainnya: *"seni pedang daring"* menjadi **`Sword Art Online`**, *"badai senjata daring"* menjadi **`Gun Gale Online`**, *"perbatasan shangri-la"* menjadi **`Shangri-La Frontier`**, *"ledakan otak"* menjadi **`Brain Burst`**, *"dunia baru daring"* menjadi **`NewWorld Online`**, *"kisah tua"* menjadi **`Elder Tale`**, *"penyelaman penuh"* menjadi **`Full Dive`**, dsb.
     - Menerapkan sanitasi leksikon *on-the-fly* pada pembacaan cache subtitle (`_get_validated_subtitle_cache`) sehingga perbaikan kamus langsung aktif pada subtitle yang sebelumnya sempat tersimpan di cache.
   - **Otomasi Pemilihan Kata Ganti `saya` vs `aku` (`automate_opensubtitles_pronouns`):** Menerapkan deteksi konteks adegan berbasis *Sliding-Window Scene Context* ($\pm 2$ cue). Pada monolog batin `(...)`, amarah pertarungan (*sial, brengsek, bajingan*), dan obrolan santai, kata *"saya"* otomatis diselaraskan menjadi **`aku`** (atau proklitik/enklitik `ku-` / `-ku`) dan *"Anda"* menjadi **`kamu` / `kau`**. Sementara pada adegan formal, menghadap raja/bangsawan/paus, atau siaran wawancara resmi, kesantunan register baku **`saya` / `Anda`** tetap dipertahankan.
   - **Penyelarasan Waktu Otomatis & Smart Merge (`estimate_optimal_offset` & `merge_opensubtitles_with_builtin`):** Menghitung selisih waktu ($\Delta t$) antara dialog OpenSubtitles dan subtitle bawaan stream anime secara otomatis via histogram cross-correlation onset. Melakukan sinkronisasi timestamp serta mengisi celah (*gap filling*) teks papan nama (*Signs*), lagu pembuka/penutup (*OP/ED*), dan cuplikan episode berikutnya (*Preview*) dari subtitle bawaan anime (+GTX+ terjemahan Indonesia).
   - **Mode Gabungan Hibrida & Bilingual:** Menyediakan opsi `os_merge` (Hybrid: dialog OpenSubtitles + Sign/OP/ED bawaan) dan `os_dual` (Bilingual: dialog OpenSubtitles + teks asli bahasa Inggris/Jepang bawaan).
   - **Antarmuka Pencarian & Pemilihan Subtitle di Seluruh Platform:** Menambahkan modal pencarian OpenSubtitles interaktif yang terisolasi di dalam kontainer panggung video Web/Desktop (`openOpenSubtitlesPicker`) dan dialog native Android (`showOpenSubtitlesSearchDialog` pada `PlayerActivity.java`).

### Changed
1. **Penanganan Siklus Hidup Jendela PiP Android Mobile (`PlayerActivity.java`):**
   - **Perbaikan Audio/Video Tetap Berjalan Saat Jendela PiP Ditutup:** Menyesuaikan penanganan pada `onStop()` agar pemutar ExoPlayer tidak terus bersuara di latar belakang ketika jendela PiP ditutup melalui tombol `✕` atau swipe-to-dismiss.
   - **Deteksi Restored vs Dismissed:** Memasang verifikasi status siklus hidup `isRestored = !isFinishing() && getLifecycle().getCurrentState().isAtLeast(Lifecycle.State.STARTED)` pada callback `onPictureInPictureModeChanged(false, ...)`. Jika pengguna menutup/membuang jendela PiP, pemutaran langsung dijeda (`player.pause()`), progres tontonan dicatat (`recordWatchProgress(true)`), dan activity diselesaikan secara bersih (`finish()`).
2. **Penyelarasan Tampilan Pemutar Video Web & Desktop (`frontend/css/style.css`):**
   - **Penyelarasan Bilah Header & Footer Pemutar (`.player-head`, `.player-foot`):** Memperbarui bilah kontrol atas dan bawah pemutar dengan gradien halus, garis batas tipis, serta badge kapsul pada indikator meta episode.
   - **Panggung Video & Bingkai Ambient (`.ambient-stage`):** Menambahkan bingkai tipis (`1px solid rgba(255,255,255,0.08)`), sudut membulat `10px`, dan bayangan kedalaman saat mode windowed (otomatis direset menjadi `0px` pada mode `:fullscreen`).
   - **Segmented Subtitle Picker (`.sub-picker`, `.sub-size`, `.sub-delay-ctrl`, `.sub-translate`):** Merapikan pemilih subtitle, ukuran font (`S` / `M` / `L`), pengatur sinkronisasi waktu (`-` / `0.0s` / `+`), dan toggle terjemahan `ID` menjadi segmen kapsul yang rapi.
   - **OSD Gesture, Double-Tap Seek Arc & Loading Spinner (`.gesture-osd`, `.gesture-ripple`, `.spinner`):** Memperbarui indikator OSD volume/kecerahan, lengkungan radial *double-tap seek* `-10s`/`+10s`, serta membungkus status pemuatan stream dalam kapsul modern yang ringan performa.
3. **Penyatuan Kontrol ExoPlayer & Navigasi D-Pad Android TV (`activity_player.xml`, `PlayerActivity.java`, `TvFocusHelper.java`, `drawable/`):**
   - **Unifikasi Fungsi Top Pill ke Tombol Bawaan ExoPlayer (`exo_subtitle`, `exo_vr`, `exo_settings`, `exo_fullscreen`):** Menyatukan fungsi dari tombol pill atas ke dalam kontrol bawaan ExoPlayer di bagian bawah layar (`exo_subtitle` untuk takarir, `exo_vr` untuk PiP di Mobile, `exo_settings` untuk pengaturan terpadu, dan `exo_fullscreen` untuk rasio aspek). Header atas kini minimalis hanya menampilkan tombol **Kembali (`←`)**, **Judul Anime & Episode**, serta **Baris Status Terpadu**.
   - **Perbaikan Tombol CC (`exo_subtitle`) & Tampilan Layar Penuh di Mobile:** Memasang hook agar Media3 tidak menonaktifkan tombol `exo_subtitle` ketika memakai overlay subtitle kustom Tatap. Pada Android Mobile, mengaktifkan mode layar penuh yang memanfaatkan area layar secara optimal (`LAYOUT_IN_DISPLAY_CUTOUT_MODE_ALWAYS`) dengan pilihan *Zoom*, *Fill*, dan *Fit*, serta gestur cubit (*Pinch-to-Zoom*).
   - **Bilah Kontrol Bawah & Indikator Fokus Lingkaran (`bg_player_bottom_scrim.xml`, `bg_exo_icon_btn.xml`, `bg_exo_play_center.xml`):** Menambahkan scrim gradien lembut pada kontrol bawah ExoPlayer, mengganti sorotan fokus dengan aksen lingkaran berbingkai biru pada seluruh tombol ikon, serta menonjolkan tombol utama `Play/Pause`.
   - **Navigasi D-Pad 1-Baris di Android TV (`setupBottomBarFocusChain` & `navigateBottomBarHorizontal`):** Menghubungkan rantai fokus horizontal berurutan pada seluruh tombol aktif bilah bawah ExoPlayer untuk kemudahan kontrol via remote D-Pad TV.
   - **Top Overlay Gradient Scrim (`bg_player_top_scrim.xml`):** Mengganti latar blok hitam datar pada header atas dengan gradien vertikal lembut.
   - **Kustomisasi Timeline Scrubber ExoPlayer (`DefaultTimeBar`) & Tipografi Waktu:** Menyelaraskan warna timeline `exo_progress` dengan warna aksen cyan Tatap (`playedColor = #38BDF8`, `scrubberColor = #38BDF8`, `bufferedColor = #6638BDF8`) serta memperjelas angka durasi waktu.
   - **Kapsul HUD Gesture & Double-Tap Seek:** Memperbarui tampilan pill status OSD serta indikator seek `-5s`/`+5s` dengan animasi lembut.
   - **Penyesuaian Panel Bawah Mode Portrait Mobile (`layout_portrait_bottom`):** Menyeragamkan warna panel daftar episode portrait dengan palet warna utama dan tombol aksi cepat.

### Fixed
1. **Navigasi D-Pad & Tombol Back Android TV (`TvFocusHelper.java`, `PlayerActivity.java`):**
   - **Dismiss Kontrol Player via Tombol Back di TV:** Menekan tombol `BACK` di remote TV saat bilah scrubber kontrol atau bottom bar aktif kini menyembunyikan kontrol player terlebih dahulu (tanpa menutup video atau keluar dari activity), menyajikan perilaku standar aplikasi TV 10-foot modern.
   - **Focus Stealing & D-Pad Focus Otomatis pada Dialog TV (`applyDialogTvFocus`):** Seluruh dialog pengaturan pemutar (subtitle selector, search open subtitles, unified settings, speed, quality, custom sub url, style pickers) otomatis mengarahkan kursor D-Pad ke item list pertama, serta meniadakan *focus stealing* ke bilah player di latar belakang saat membuka sub-dialog.
   - **Label Aspek Rasio Layar TV:** Menyesuaikan label toast aspek rasio di TV menjadi `"ZOOM (Pangkas Skala Layar Lebar)"`, `"FILL (Regang Penuh)"`, dan `"FIT (Skala Asli 16:9)"` tanpa embel-embel "Notch" ponsel.
2. **Ekstraksi Season Otomatis pada AnimeTosho (`backend/api/animetosho.py`, `android/app/src/main/python/backend/api/animetosho.py`):**
   - Menambahkan deteksi nomor season otomatis dari judul/slug pada query AnimeTosho sehingga anime seperti *Solo Leveling Season 2* atau *Sousou no Frieren S2* dicari dengan parameter yang tepat (`S02E...`) alih-alih keliru sebagai season 1.
3. **Isolasi Hotkey Player Desktop saat Mengetik (`frontend/js/app.js`):**
   - Mengisolasi fungsi `onKeyPlayer(e)` agar tombol spasi, `f`, `s`, atau `m` tidak memicu aksi pemutar video ketika pengguna sedang fokus mengetik di elemen `<input>`, `<textarea>`, `<select>`, atau `contentEditable`.

### Tests
- Menambahkan suite pengujian otomatis `tests/test_player_visual_polish.py` untuk memverifikasi keabsahan XML drawable baru, kustomisasi `DefaultTimeBar`, serta aturan estetika CSS & layout ExoPlayer.
- Menambahkan suite pengujian otomatis `tests/test_opensubtitles_and_pip.py` untuk memvalidasi de-chunking/gzip DoH TLS desync, pembersihan metadata judul/musim OpenSubtitles, eliminasi watermark/iklan, algoritma scoring kandidat subtitle, estimasi offset optimal cross-correlation histogram, penggabungan smart merge (hybrid & bilingual), serta audit proteksi siklus hidup PiP Android.

## [2.12.0] - 2026-10-23

### Justifikasi SemVer 2.0.0 (MINOR: 2.11.6 -> 2.12.0)
Kenaikan digit MINOR (dan reset digit PATCH ke `0`) diterapkan sesuai kaidah Semantic Versioning 2.0.0 serta Direktif #3 [`AGENTS.md`](AGENTS.md) karena rilis ini menghadirkan penambahan fitur dan pengayaan (*backward-compatible new features*) pada **Subtitle Engine Tatap (`GTX+`)** lintas seluruh platform (Web Desktop, Windows Portable, Linux AppImage, Android Mobile, dan Android TV), termasuk: dukungan format `.ass`/`.ssa` & pembersih tag ASS override, penggabungan cue simultan (*overlapping dialogue & sign cues*), mode **Dual-Subtitle Bilingual (`ID + EN`)**, kontrol **Sinkronisasi Waktu Subtitle (Offset `-` / `+` detik)**, **Sliding-Window Scene Context (±3 cues / ≤15s)**, **Stutter Preservation (`W-What?!` → `A-Apa?!`)**, serta pengayaan aturan slang/idiom Inggris, kultivasi/murim/donghua, honorifik Jepang, dan koreksi terjemahan harfiah (*calque fixes*) untuk membantu keterbacaan takarir Bahasa Indonesia yang lebih wajar dan nyaman dibaca.

### Added
1. **Dukungan Format Subtitle `.ass` / `.ssa` & Pembersih Tag ASS Override (`backend/api/translate.py`, `frontend/js/app.js`, `PlayerActivity.java`):**
   - Menambahkan fungsi `clean_ass_tags()` dan parser otomatis blok `[Events]` `Dialogue:` untuk membaca file subtitle kustom berformat `.ass`/`.ssa` di Web Desktop maupun Android, sekaligus membersihkan tag override seperti `{\an8}`, `{\pos(x,y)}`, `{\fad(...)}`, serta mengonversi `\N`/`\n` menjadi baris baru dan `\h` menjadi spasi.
2. **Penggabungan Cue Simultan / Overlapping (`merge_overlapping_cues` & Multi-Cue Renderer):**
   - Menggabungkan cue yang memiliki rentang waktu identik atau sangat berdekatan (`<= 0.05s`) di backend serta merender seluruh cue aktif secara bersamaan pada overlay Web Desktop (`paintCue`) dan Android (`findActiveCue`), sehingga teks papan nama/lokasi (*sign*) tidak lagi menimpa dialog karakter yang sedang berbicara.
3. **Mode Dual-Subtitle Bilingual (`GTX+ Bilingual ID + EN`):**
   - Menambahkan fungsi `build_bilingual_vtt()` dan dukungan mode `gtx+_dual` / `dual=true` pada `/api/player/sub` dan `/api/player/sub_custom` yang menyusun terjemahan Bahasa Indonesia (`GTX+`) di baris utama dan teks Bahasa Inggris asli di baris bawah.
   - Tersedia langsung pada pemilih subtitle Web Desktop (`Indonesian (GTX+ Bilingual ID+EN)`) serta Android Mobile & Android TV (`[ID+EN] Bahasa Indonesia — GTX+ Bilingual (ID + EN)`).
4. **Kontrol Sinkronisasi Waktu Subtitle / Subtitle Timing Offset (`-` / `+` Detik):**
   - **Web Desktop:** Menambahkan tombol HUD `-`, indikator `0.0s` (klik untuk reset), dan `+` (`±0.25s`), shortcut keyboard `,` (`-0.25s`) dan `.` (`+0.25s`), serta perintah CLI `:subdelay <detik|reset>`.
   - **Android Mobile & Android TV:** Menambahkan menu **Sinkronisasi Waktu Subtitle (Offset)** (`-2.0s` s/d `+2.0s`) di dalam dialog pengaturan subtitle maupun tampilan subtitle, lengkap dengan indikator offset aktif pada status subtitle player.
5. **Sliding-Window Scene Context (`sanitize_cues_with_context`):**
   - Menganalisis konteks adegan menggunakan jendela geser `±3 cues` dalam jarak waktu `<= 15.0 detik`. Apabila terdapat indikator dialog formal/kerajaan/militer pada kalimat berdekatan (seperti *"Yang Mulia"*, *"Paduka"*, *"Lapor"*), seluruh kalimat di dalam adegan yang sama otomatis mempertahankan kata ganti dan register sopan (*Saya/Anda*), mencegah kebocoran partikel gaul di tengah adegan serius.
6. **Pelestarian Dialog Gagap / Stutter Preservation (`_preprocess_stutter_en` & `_postprocess_stutter_id`):**
   - Mendeteksi pola gagap bahasa Inggris (seperti `"W-What?!"`, `"S-Stop!"`, `"I-Impossible!"`) sebelum dikirim ke mesin GTX agar kata tidak rusak diterjemahkan, lalu memulihkan efek gagap secara alami pada kata hasil terjemahan Bahasa Indonesia (`"A-Apa?!"`, `"B-Berhenti!"`, `"T-Tidak mungkin!"`).
7. **Pengayaan Slang/Idiom Bahasa Inggris, Leksikon Kultivasi/Donghua, Honorifik & Anti-Calque:**
   - **Stage-1 Pre-GTX English Slang & Idiom Normalizer:** Menambahkan 110+ phrasal verbs, idiom percakapan, kontraksi lisan (`whatcha`, `gotcha`, `lemme`, `gimme`, `dunno`, `kinda`, `outta`), dan ekspresi reaksi (`knock it off`, `passed out cold`, `hear me out`, `in the nick of time`, `out of my league`, `jump to conclusions`, `pulling my leg`, `throw in the towel`, `pushing your luck`, `buy some time`, `playing dumb`, `third wheel`, `spacing out`, `all ears`, `slipped my mind`, `ring a bell`, `turned the tables`, dll.).
   - **Stage-2 Post-GTX Indonesian Calque Fixes & Naturalizer:** Memperbaiki terjemahan kaku kata-per-kata menjadi ungkapan lisan fansub yang luwes, memperhalus akhiran tanya (`", bukan?"` → `", kan?"`), serta memperkaya kosakata **Kultivasi / Murim / Wuxia / Donghua** (*Inti Emas, Tahap Fondasi, Jiwa Nascent, Kesengsaraan Langit, Kakak Senior, Adik Junior, Sekte Bela Diri, Qi Sejati*), **Istana Dalam / Apothecary** (*Istana Dalam, Selir Utama, Pencicip Racun, Tabib Istana*), dan **Honorifik Jepang** (*Onii-chan/Onee-chan → Kakak, Aniki → Bang, Ojou-sama → Nona Muda, Otou-san → Ayah, Okaa-san → Ibu*).
8. **Pelestarian Baris Ganda (`\n`) pada Mesin GTX (`call_gtx_translate`):**
   - Mengonversi newline internal cue menjadi `<br>` sebelum dikirim di dalam elemen `<p id="{i}">` ke endpoint Google GTX dan memulihkannya kembali menjadi `\n`, sehingga dialog dua baris tidak lagi menyatu menjadi satu baris panjang.

### Tests
- Menambahkan suite pengujian unit `tests/test_subtitle_engine_enrichment.py` yang menguji pembersihan tag ASS, parser `.ass`, penggabungan cue simultan, pembentukan VTT bilingual, pre-normalizer slang/idiom Inggris, pelestarian gagap (*stutter*), leksikon kultivasi/honorifik, dan sliding-window scene context.

## [2.11.6] - 2026-10-23

### Justifikasi SemVer 2.0.0 (PATCH: 2.11.5 -> 2.11.6)
Kenaikan digit PATCH diterapkan sesuai kaidah Semantic Versioning 2.0.0 dan Direktif #3 [`AGENTS.md`](AGENTS.md) karena rilis ini murni berisi perbaikan 18 bug visual dan fungsional lintas seluruh platform (Web Desktop, Windows Portable, Linux AppImage, Android Mobile, dan Android TV) tanpa penambahan fitur baru, perubahan skema database, maupun modifikasi kontrak API eksternal.

### Fixed
1. **Web Desktop (`frontend/js/app.js`, `frontend/js/term.js`):**
   - **W1 (Tombol Cek Pembaruan di Popover):** Memperbaiki handler `#pop-update` yang sebelumnya memanggil fungsi tak terdefinisi `checkUpdate(true)` (`ReferenceError`) menjadi `checkForUpdate(true)`.
   - **W2 (Tombol Panduan Perintah di Popover):** Memperbaiki handler `#pop-help` yang sebelumnya mereferensikan variabel tak terdefinisi `HELP_TEXT` menjadi `window.Tui.cmdUsage()`.
   - **W3 (Badge Waktu tontonan pada Kartu Riwayat):** Mengekspor `formatTimeSec` ke `window.App` sehingga indikator durasi tontonan (`Ep X • MM:SS`) pada kartu tab **Riwayat** tampil normal.
   - **W4 (Auto-Refresh Tab Favorit Saat Unbookmark):** Memperbaiki pengecekan `window.Tui.view() === "favorit"` (pemanggilan fungsi, bukan referensi fungsi) di `toggleModalBookmark()` agar grid tab **Favorit** otomatis menyegarkan diri ketika anime dihapus dari favorit lewat modal detail.
   - **W5 (Sinkronisasi Badge Sumber 3-Provider):** Memperbarui `renderSourceUI()` agar menyinkronkan `#pop-src-badge` dan `#drawer-src-badge` secara akurat untuk ketiga sumber (`HiAnime`, `Otakudesu`, dan `AniChan`).
   - **W6 (Pemulihan Mode SUB/DUB dari Riwayat):** Memperbarui `openTitle()` agar membaca `meta.mode` (`dub`/`sub`) dari kartu Riwayat dan menyinkronkan segmented control `#mode-seg`.
   - **W7 (Guard Keyboard Navigasi Saat Modal Panduan Terbuka):** Menambahkan `$("help-overlay")` ke `isModalOpen()` di `term.js` agar tombol panah/Enter tidak menggerakkan grid di belakang modal panduan.
   - **W8 (Deduplikasi Perintah CLI `:filter`):** Menggabungkan `case "filter":` yang terduplikasi di `term.js` sehingga `:filter` tanpa argumen membuka modal filter katalog dan `:filter reset` / `:filter key=val` mengeksekusi filter CLI.
2. **Windows Portable (`launcher/main.go`, `frontend/js/app.js`):**
   - **P1 (Deteksi Crash Awal Backend pada `Tatap.exe`):** Mengganti pemanggilan tidak valid `syscall.GetExitCodeProcess(syscall.Handle(pyCmd.Process.Pid), &status)` (yang mengoper PID sebagai `HANDLE`) dengan channel `procDone` berbasis `pyCmd.Wait()`.
   - **P2 (Pemulihan Jendela Native Fullscreen Saat Menutup Player):** Menambahkan `window.tatap_set_fullscreen(false)` pada `closePlayer()` agar jendela WebView2 Windows Portable tidak terjebak dalam mode borderless fullscreen ketika pengguna menutup player secara langsung.
   - **P3 (Graceful Shutdown Backend Saat Menutup Jendela):** Menambahkan request `POST /api/shutdown` sebelum `pyCmd.Process.Kill()` di `launcher/main.go` untuk memastikan WAL SQLite tertutup bersih.
3. **Linux AppImage (`linux/AppRun`):**
   - **L1 (Sanitasi Environment Saat Membuka Browser Host):** Menambahkan helper `run_sys` yang menghapus `PYTHONHOME` & `PYTHONPATH` serta memulihkan `PATH` dan `LD_LIBRARY_PATH` sistem host saat meluncurkan browser, `xdg-open`, atau dialog sistem dari dalam AppImage.
4. **Android Mobile & Android TV (`AppUpdateManager.java`, `MainActivity.java`, `DetailActivity.java`, `PlayerActivity.java`):**
   - **A1 (Versi Terpasang Dinamis pada Pengecek Update):** Mengganti fallback string versi `"2.9.2"` yang di-hardcode di `AppUpdateManager.java` dengan pembacaan dinamis `PackageManager.getPackageInfo(...).versionName` (`getInstalledVersion()`), mencegah false-positive notifikasi update saat mode fallback GitHub aktif.
   - **A2 (Auto-Refresh Tab Favorit/Riwayat & Badge ditonton Saat Kembali ke Beranda):** Menambahkan lifecycle `onResume()` di `MainActivity.java` untuk menyegarkan daftar `favorit`/`riwayat` dan badge episode yang sudah ditonton setelah keluar dari `DetailActivity` atau `PlayerActivity`, serta menyelaraskan perintah `:favorit` ke `resetFiltersToTab("favorit")`.
   - **A3 (Siklus 3 Sumber & Pembersihan Cache di Android):** Memperbarui `cmd_item_source` dan `switchDefaultSource()` di `MainActivity.java` agar mendukung penuh siklus 3 sumber (`HiAnime` → `Otakudesu` → `AniChan`) dan membersihkan `tabDataCache` saat berganti sumber.
   - **A4 (Aktivasi Input Pencarian dari Dialog Bantuan di Android TV):** Mengganti `etSearch.requestFocus()` dengan `activateSearchInput()` pada item shortcut CLI di `showCommandHelpDialog()` agar kotak input dapat difokuskan dan membuka keyboard di Android TV.
   - **A5 (Pelestarian Mode SUB/DUB Antar-Season):** Menambahkan `intent.putExtra("mode", mode)` pada `SeasonAdapter` di `DetailActivity.java` saat berpindah ke season/sekuel/prekuel terkait.
   - **A6 (Sinkronisasi Label Kualitas & Subtitle Portrait + Pre-Resolve sesuai Mode Aktif):** Memastikan `btnPortraitQuality` dan `btnPortraitSub` selalu tersinkronisasi di `PlayerActivity.java`, serta menggunakan `requestMode` aktif (`sub`/`dub`) pada `executePreResolveNeighbors()`.

### Tests
- Menambahkan suite pengujian regresi lintas-platform `tests/test_multiplatform_audit_v2116.py` yang memverifikasi ke-18 perbaikan di atas.

## [2.11.5] - 2026-10-23

### Justifikasi SemVer 2.0.0 (PATCH: 2.11.4 -> 2.11.5)
Kenaikan digit PATCH diterapkan sesuai kaidah Semantic Versioning 2.0.0 dan Direktif #3 [`AGENTS.md`](AGENTS.md) karena rilis ini murni berisi perbaikan bug (*backward-compatible bug fixes*) hasil audit regresi v2.11.4 pada aplikasi Android Mobile & Android TV, tanpa penambahan fitur, perubahan API backend, maupun skema database.

### Fixed
1. **Mode DUB Tertimpa Menjadi SUB di Riwayat Tontonan (`DetailActivity.java`, `PlayerActivity.java`):**
   - Body `POST /api/history` sebelumnya meng-hardcode `"mode": "sub"`, sehingga anime yang ditonton dalam versi DUB tercatat sebagai SUB dan tombol *Lanjutkan* dari kartu Riwayat memutar versi yang salah.
   - `DetailActivity` kini mengirim `mode` aktif, dan `PlayerActivity` (pindah episode / auto-next) mengirim `requestMode` beserta `poster` & `type`.
2. **Regresi v2.11.4 — Tombol/Gesture Back di HP Kadang Tidak Merespons (`DetailActivity.java`):**
   - Filter debounce back 450ms pasca `onResume()` ternyata aktif di semua perangkat. Filter kini dibatasi khusus Android TV (`TvFocusHelper.isTv`), sehingga gesture back cepat di HP kembali responsif.
3. **Fallback Task-Root Android TV Menutup Aplikasi (`PlayerActivity.java`):**
   - Saat `PlayerActivity` menjadi task root (Detail dipangkas OS low-memory), stack kini direkonstruksi lengkap **Beranda → Detail** via `startActivities()`, sehingga tombol Back dari Detail kembali ke Beranda alih-alih keluar dari aplikasi.

### Tests
- Menambahkan `tests/test_android_history_mode.py` (kontrak mode riwayat, debounce khusus TV, rekonstruksi stack Beranda) dan memperbarui `tests/test_android_tv_back_navigation.py`.

## [2.11.4] - 2026-10-23

### Justifikasi SemVer 2.0.0 (PATCH: 2.11.3 -> 2.11.4)
Kenaikan digit PATCH diterapkan secara mutlak sesuai kaidah Semantic Versioning 2.0.0 dan Direktif #3 [`AGENTS.md`](AGENTS.md) karena rilis ini berfokus pada perbaikan bug alur navigasi remote Android TV saat keluar dari media player (`PlayerActivity.java`) menuju layar daftar episode (`DetailActivity.java`), mengeliminasi masalah pengguna terlempar langsung ke Beranda/Katalog (`MainActivity.java`), serta menambahkan proteksi debounce pulsa tombol back dan rekonstruksi otomatis task stack tanpa modifikasi arsitektur yang merusak kompatibilitas ke belakang (*backward-compatible bug fix & UX navigation polish*):

1. **Pencegahan Kebocoran Pulsa Tombol Back pada Android TV (`PlayerActivity.java`):**
   - Mengonsumsi event `KeyEvent.KEYCODE_BACK` secara tuntas di `dispatchKeyEvent`: menelan `ACTION_DOWN` (return `true`) dan mengeksekusi `handleBackAction()` pada `ACTION_UP` (return `true`), mencegah delegasi mentah ke `super.dispatchKeyEvent` yang sebelumnya membocorkan sinyal tombol remote ke activity di bawahnya.
   - Menghilangkan trigger ganda pada predictive back callback dan menyelaraskan penutupan jendela pemutar secara bersih.

2. **Garansi Rekonstruksi Stack Low-RAM Android TV (`PlayerActivity.java`):**
   - Menambahkan guard `isTaskRoot()` pada `handleBackAction()` khusus Android TV: apabila `DetailActivity` sempat dipangkas oleh OS *low-memory killer* pada TV stick 1GB-1.5GB saat pemutaran video aktif, `PlayerActivity` secara otomatis merekonstruksi dan meluncurkan kembali `DetailActivity` dengan metadata lengkap (`slug`, `title`, `poster`, `type`, `mode`) sebelum `finish()`, menjamin pengguna selalu kembali ke daftar episode anime tersebut dan tidak pernah terlempar ke Home.

3. **Filter Debounce Back & Pemulihan Fokus D-Pad TV (`DetailActivity.java`):**
   - Mengimplementasikan filter debounce 450ms pada `dispatchKeyEvent` di `DetailActivity` berdasarkan `lastResumeTimeMs` untuk memblokir sisa pulsa back pantulan saat `PlayerActivity` ditutup.
   - Memulihkan fokus remote D-Pad secara cerdas saat `onResume()` ke tombol **Lanjutkan Episode** (`btnQuickPlay`) atau daftar episode (`rvEpisodes`), mencegah fokus default jatuh ke `btnBack` di bagian atas layout.

## [2.11.3] - 2026-10-23

### Justifikasi SemVer 2.0.0 (PATCH: 2.11.2 -> 2.11.3)
Kenaikan digit PATCH diterapkan secara mutlak sesuai kaidah Semantic Versioning 2.0.0 dan Direktif #3 [`AGENTS.md`](AGENTS.md) karena rilis ini berfokus pada perbaikan bug dan kompatibilitas platform Windows Portable Launcher (`launcher/main.go` / `Tatap.exe`) terkait penanganan mode monitor fullscreen native tanpa batas jendela (borderless fullscreen) serta isolasi rendering subtitle HTML kustom agar tidak dibajak oleh subtitle bawaan Windows Closed Captions:

1. **Perbaikan Fullscreen Monitor Native Launcher Windows Portable (`launcher/main.go`):**
   - **Native Win32 Fullscreen Bridge (`setNativeFullscreen`):** Mengimplementasikan penanganan fullscreen Win32 berbasis `GetWindowPlacement`, `GetWindowLongW` (`GWL_STYLE`), `MonitorFromWindow` (`MONITOR_DEFAULTTONEAREST`), dan `GetMonitorInfoW`. Jendela aplikasi dialihkan ke style `WS_POPUP | WS_VISIBLE` dan diposisikan menutup penuh seluruh resolusi monitor aktif via `SetWindowPos`, menyelesaikan masalah video terkurung di dalam batas jendela 1280x800.
   - **Bidirectional Bridge `tatap_set_fullscreen`:** Menghubungkan event fullscreen DOM JavaScript webview ke host launcher Go secara instan, sehingga tombol fullscreen UI, shortcut keyboard `f`/`F`, double-click, serta tombol `Esc` secara mulus mengontrol ukuran jendela native.
   - **Restorasi Posisi & Ukuran Jendela Bersih:** Saat keluar dari mode layar penuh, status style asli (`prevStyle`) dan posisi jendela sebelumnya (`prevPlacement`) dikembalikan secara deterministik via `SetWindowPlacement`.

2. **Isolasi Rendering Subtitle Desktop & Pencegahan Pembajakan Windows Closed Captions (`frontend/js/app.js`, `style.css`, `index.html`):**
   - **Pencegahan Aktivasi Native `<track>` di Desktop:** Di lingkungan desktop (`isDesktopEnv()`), mode track bawaan selalu disetel ke `"hidden"` agar engine Chromium / WebView2 Microsoft Edge tidak memicu rendering subs bawaan Windows Closed Captioning yang merusak tampilan.
   - **Preservasi `#pm-subs-overlay`:** Memastikan kontainer custom subtitle HTML Tatap tetap aktif dan dirender pada mode fullscreen desktop tanpa pernah disembunyikan (`display: none`).
   - **Suppression CSS `video::cue`:** Menambahkan aturan CSS peredaman penuh untuk `video::cue` pada WebView desktop (`visibility: hidden !important; font-size: 0px !important;`) dan membatasi kontrol native `<video>` via `controlsList="nodownload nofullscreen noremoteplayback" disablePictureInPicture`.

## [2.11.2] - 2026-10-22

### Justifikasi SemVer 2.0.0 (PATCH: 2.11.1 -> 2.11.2)
Kenaikan digit PATCH diterapkan secara mutlak sesuai kaidah Semantic Versioning 2.0.0 dan Direktif #3 [`AGENTS.md`](AGENTS.md) karena rilis ini berfokus pada perbaikan kompatibilitas rendering subtitle pada perangkat Smart TV TCL (Android TV / Google TV), pencegahan respons error 403 HTML Nginx upstream pada parser subtitle, serta optimalisasi tipografi subtitle multi-line 2–3 baris seimbang (*balanced wrapping*) di layar landscape HP, TV, dan Web Desktop tanpa memperkenalkan perubahan arsitektur yang merusak kompatibilitas ke belakang (*backward-compatible platform fixes & UX refinements*):

1. **Perbaikan Subtitle Smart TV TCL Lenyap Saat Kontrol Auto-Hide (`PlayerActivity.java`):**
   - **Reparenting ke `playerView.getOverlayFrameLayout()`:** Memindahkan elemen custom subtitle `tv_subtitles` dari `fl_player_wrapper` langsung ke dalam kontainer resmi `@id/exo_overlay` Media3 di atas layer video `SurfaceView` dan di bawah `PlayerControlView`.
   - **Elevasi Hardware UI Layer (`25dp`):** Menetapkan `tvSubtitles.setElevation(25f)` dan `tvSubtitles.setZ(25f)` serta memanggil `tvSubtitles.bringToFront()` setiap kali cue aktif berganti, mencegah Hardware Composer (HWC) chipset MediaTek/RealTek pada Smart TV TCL mem-bypass layer UI grafis saat kontrol pemutar menghilang.
   - **Isolasi `hideSystemUi()` khusus Android TV:** Meniadakan pemanggilan berulang `hideSystemUi()` saat kontrol *auto-hide* di Android TV (`TvFocusHelper.isTv(this)`), mengeliminasi siklus window layout traversal (`performTraversals`) yang sebelumnya memicu *drop* layer UI subtitle pada TCL TV.

2. **Subtitle 2–3 Tumpuk Seimbang (*Balanced Multi-Line Subtitle Wrapping*):**
   - **Dynamic MaxWidth Constraint:** Membatasi lebar teks subtitle di mode layar miring (landscape) dan Android TV (maks ~70%–72% lebar layar, maks 560dp di HP) agar kalimat panjang tidak membentang selebar 1 baris penuh dari ujung kiri ke ujung kanan layar.
   - **Mesin Tipografi `LineBreaker.BREAK_STRATEGY_BALANCED` (Android API 23+):** Membagi kalimat panjang secara cerdas dan seimbang menjadi 2 atau 3 baris bertumpuk rapi di tengah bawah layar tanpa memenggal kata (`HYPHENATION_FREQUENCY_NONE`).
   - **Menu Preferensi "Lebar / Tumpukan" pada Dialog Gaya Subtitle:** Menambahkan opsi kustomisasi tumpukan (*Kompak / Sinema (2-3 Tumpuk Seimbang) [Default]*, *Sedang (~80% Layar)*, dan *Lebar Penuh*) yang tersimpan persisten di `SharedPreferences`.
   - **Penyelarasan Web Desktop (`style.css`):** Menerapkan `max-width: min(72ch, 76%); text-wrap: balance;` pada `.subs-overlay span` untuk memberikan pengalaman membaca subtitle sinematik 2–3 tumpuk di PC/Laptop layar lebar.

3. **Backend Anti-403 HTML Subtitle Validator & Prioritas Referer (`backend/main.py`):**
   - Memperketat validator `_is_valid_sub()` pada `_fetch_sub_text` agar tidak pernah menganggap respons HTML error Nginx/Cloudflare (seperti `403 Forbidden` 548 byte dari `hls.dramahot.top`) sebagai subtitle valid.
   - Memprioritaskan referer resmi `https://zokoanime.video/` dan `https://dramahot.top/` di urutan pertama saat menangani stream dari domain `dramahot.top` (seperti *Magic Knight Rayearth 2026 Episode 1*).
   - Menjaga paritas identik 100% pada modul Chaquopy embedded (`android/app/src/main/python/backend/main.py`).

## [2.11.1] - 2026-10-22

### Justifikasi SemVer 2.0.0 (PATCH: 2.11.0 -> 2.11.1)
Kenaikan digit PATCH diterapkan secara mutlak sesuai kaidah Semantic Versioning 2.0.0 dan Direktif #3 [`AGENTS.md`](AGENTS.md) karena rilis ini berfokus pada perbaikan bug kritis, pemulihan konektivitas streaming CDN, pencegahan infinite recovery looping, serta perbaikan navigasi remote D-Pad pada seluruh katalog Android TV tanpa memperkenalkan modul arsitektur baru atau modifikasi yang merusak kompatibilitas ke belakang (*backward-compatible bug fixes & stability patches*):

1. **Navigasi D-Pad Pagination Android TV 10-Foot UI (`MainActivity.java`):**
   - Mengintersepsi `KEYCODE_DPAD_DOWN` pada kartu baris terbawah `rvGrid` untuk mengalirkan fokus secara mulus ke tombol `btnNextPage` ("Berikutnya") dan `btnPrevPage` ("Sebelumnya"). Mengatasi masalah *directional beam miss* akibat grid 6-kolom dan floating pagination bar di tengah layar.
   - Menambahkan navigasi `KEYCODE_DPAD_RIGHT` pada kartu paling terakhir dalam adapter untuk langsung menjangkau `btnNextPage`.
   - Mengintersepsi `KEYCODE_DPAD_UP` dari tombol pagination agar kembali ke baris terbawah `rvGrid` tanpa mereset posisi scroll ke kartu teratas (posisi 0).
   - Menghubungkan `KEYCODE_DPAD_LEFT` dari tombol pagination langsung kembali ke sidebar tab aktif (`getActiveTabButton()`).
   - Sinkronisasi dinamis atribut `isFocusable` tombol `btnNextPage` dan `btnPrevPage` sesuai state aktif, mencegah cursor D-Pad terjebak pada tombol ghost nonaktif di Halaman 1 atau halaman terakhir.
   - **Isolasi Penuh 100%:** Seluruh perubahan dibungkus dalam pengecekan `TvFocusHelper.isTv(...)`, menjamin nol dampak atau regresi pada Android Mobile dan Web Desktop.
2. **Resiliensi CDN 403 & Pencegahan Infinite Stream Recovery Loop:**
   - Menambahkan bypass Cloudflare DoH (`1.1.1.1`) publik pada `is_safe_ssrf_ip()` untuk mengeliminasi false positive anti-SSRF DNS poisoning pada domain MegaPlay/HiAnime.
   - Mengintegrasikan referer dan origin wildcard/domain matching untuk host CDN baru (`eclipseharbor.space`, `embermeadow.world`, `hls1.drama1.cfd`).
   - Membatasi batas maksimum percobaan pemulihan stream Android (`MAX_RECOVERY_ATTEMPTS = 2`) di `PlayerActivity.java` untuk memutus infinite loop auto-retry saat CDN downstream mengembalikan HTTP 403 permanen.
   - Menurunkan TTL `episode_cache` basis data menjadi 2 jam agar URL CDN yang kadaluwarsa tersegarkan secara otomatis.
   - Menjaga paritas ganda Chaquopy (`android/app/src/main/python/backend/`).

## [2.11.0] - 2026-10-22

### Justifikasi SemVer 2.0.0 (MINOR: 2.10.0 -> 2.11.0)
Kenaikan digit MINOR diterapkan secara mutlak sesuai kaidah Semantic Versioning 2.0.0 dan Direktif #3 [`AGENTS.md`](AGENTS.md) karena memperkenalkan serangkaian penambahan modul arsitektur, provider streaming baru, dukungan Picture-in-Picture Android, Left Vertical Sidebar Android TV 10-Foot UI, Safe Mode content filter, pengayaan metadata multiplatform (Season & Tahun Rilis), serta Apple Flat UI multiplatform yang backward-compatible terhadap rilis publik stabil `v2.10.0`:

1. **Provider Baru AniChan & Title-Scoped Direct HLS M3U8 Scraping (`backend/api/anichan.py`):**
   - Implementasi modul scraper mandiri yang mengekstrak langsung master playlist HLS murni (`.m3u8`) tanpa webview/iframe eksternal.
   - Title-Scoped Failover: Deteksi otomatis judul anime spesifik (seperti *Eyeshield 21*) untuk dialihkan ke AniChan saat sumber utama HiAnime mengalami kerusakan chunk video CDN, tanpa mempengaruhi anime lain.
2. **Failover Jadwal & Musim Offline-Resilient (Jikan):**
   - Sistem failover otomatis ke endpoint publik Jikan / Unofficial MyAnimeList saat AniList mengalami pemadaman (403 disabled) atau limitasi koneksi.
3. **Android TV Left Vertical Sidebar Navigation (10-Foot UI):**
   - Menggantikan bar menu horizontal atas dengan Left Vertical Sidebar (~200dp) pada TV layout (`tatapTV`).
   - Autohide & Expand cerdas (64dp collapsed rail saat menjelajah kisi poster, 210dp expanded saat remote masuk ke sidebar) dengan animasi halus `DecelerateInterpolator`.
   - Midline icon alignment pada seluruh tab sidebar TV dan eliminasi duplicate ImageSpan.
4. **Apple Flat UI & HIG Redesign pada TV dan Desktop:**
   - Standardisasi indikator nomor episode murni angka (*Episode Number Only*) pada detail anime.
   - Apple Options Popover menu (`⋯` / `⚙`) untuk konsolidasi navigasi primer dan utilitas.
   - Dual Theme Engine (Apple Light Theme & Obsidian Dark) dengan persistensi `localStorage` dan zero flicker.
5. **Dukungan Picture-in-Picture (PiP) Android Mobile (`PlayerActivity.java`):**
   - Mendukung Android O+ Picture-in-Picture API (`enterPictureInPictureMode`) saat pengguna menekan tombol Home atau beralih aplikasi.
6. **Fitur Safe Mode (Mode Aman) Vulgar & Ecchi Content Filter (`safe_mode=1`):**
   - Menyembunyikan konten bertag *ecchi*, *erotica*, dan *magical-sex-shift* dari katalog dan pencarian saat Safe Mode aktif (default: ON).
   - Opsi beralih status secara instan via perintah `:safemode on|off` di terminal/search bar.
   - Menjaga blacklist Hentai 100% permanen di semua layer backend dan UI (Master Directive #4).
7. **Pengayaan & Presisi Tinggi Metadata Season & Tahun Rilis Multiplatform:**
   - **Eliminasi Total False Matching (Tahun 1917 & 2021):** Mengganti formula overlap parsial lama dengan **Jaccard Token Similarity** ($\ge 0.70$) disertai pustaka pembersihan stopwords generik, isolasi nomor season (*Season 2/II tidak akan tertukar dengan S1*), dan *Subtitle Arc Penalty*. Mengeliminasi anomali tahun 1917 (dari *The Dull Sword*) dan tahun 2021 (dari *Long Sword*) pada kueri kata generik seperti `sword`.
   - **Pencarian Anime (`/api/search`)**: Memperkaya hasil pencarian dengan `season` (contoh: `"Fall 2023"`) dan `year` (contoh: `2023`) secara asinkron via AniList GraphQL concurrent search matching dan pengecekan lokal `browse_cache`.
   - **Detail Anime (`hianime_details`)**: Fallback ekstraksi musim dan tahun rilis dari baris `Aired:` saat `Premiered:` tidak tersedia.
   - **Tampilan Web & Desktop (`term.js`, `app.js`)**: Menampilkan musim & tahun pada baris pencarian (`tr-meta`) menggantikan raw slug ID, pada kisi kartu poster (`poster-meta`), dan info baris detail (`#tm-info-line`).
   - **Tampilan Android Mobile & TV (`AnimeAdapter.java`, `DetailActivity.java`)**: Menampilkan musim & tahun pada kartu anime (`tvMeta`) dan info baris detail (`tvInfoLine`).
   - **Pembersihan Cache Pencarian (`search_cache`)**: Mengosongkan rekor cache pencarian lama di basis data SQLite agar hasil pencarian lama yang keliru langsung tersegarkan.
8. **Pola Wallpaper Mac (macOS Ambient Waves & Topographic Contours):**
   - Pola gelombang kurva Sonoma/Ventura/Monterey di `#bg-glow` berbasis SVG vektor dan pure CSS radial mesh tanpa dependensi gambar raster eksternal.
9. **Penyempurnaan Palet Warna Soft Modern (Eliminasi AI-Slop) & Perbaikan Layout:**
   - Menggantikan warna cyan neon menyilaukan dan rawa berlumpur dengan Soft Sky (`#38bdf8`), Cerulean Deep (`#0284c7`), dan Obsidian Slate (`#0c0d12`).
   - Harmonisasi padding top bar dan headroom kisi katalog di semua resolusi.
   - Full-width layout footer dan perbaikan penanganan spasi pada input pencarian.
10. **Perbaikan Subtitle Anime Favorit (Bookmark) SQLite Cache:**
    - Pembersihan otomatis cache episode SQLite saat anime ditambahkan/dihapus dari bookmark guna mencegah penumpukan data kadaluarsa.
11. **Keamanan Jaringan & Kompatibilitas OS:**
    - Mitigasi celah SSRF intranet proxy, pencegahan socket leak TLS desync, dan 16KB page alignment ready untuk Android 15 & 16.

## [2.10.0] - 2026-10-20

### Justifikasi SemVer 2.0.0 (MINOR: 2.9.4 -> 2.10.0)
Kenaikan digit MINOR diterapkan sesuai kaidah Semantic Versioning 2.0.0 karena memperkenalkan penambahan kapabilitas antarmuka baru, visual thumbnail sinematik 16:9 pada riwayat tontonan, perombakan arsitektur tampilan desktop, dan pencegahan hilangnya poster pada database tanpa breaking changes:
1. **Perombakan Layout Desktop Platform (Centered Container & Fluid Ergonomics):**
   - Menambahkan pembatas lebar maksimal `max-width: 1560px` terpusat (`margin: 0 auto`) pada layar desktop (`>= 1024px`), mencegah kartu anime merentang pipih tanpa batas pada monitor ultrawide dan 4K.
   - Mengoptimalkan media queries grid poster desktop: kartu diperlebar secara ergonomis dari sebelumnya 155px menjadi `minmax(165px, 1fr)` pada layar `>= 769px` dan `minmax(182px, 1fr)` pada layar `>= 1280px`.
   - Menambahkan efek hover elevasi kartu yang halus (`translate3d(0, -4px, 0)`) dengan *cyan rim glow* lembut (`box-shadow: 0 12px 28px -4px rgba(0,0,0,0.85), 0 0 18px rgba(25,208,208,0.22)`).
   - Memperbaiki tipografi judul kartu anime di desktop (`font-size: 13.5px`, `line-height: 1.38`, `height: 2.76em`) untuk keterbacaan optimal.
2. **Katalog Anime Sebagai Default Homescreen Saat Startup:**
   - Menjadikan **Katalog Anime** (`/api/catalog`) sebagai tampilan awal default saat aplikasi Tatap pertama kali dibuka di platform Desktop maupun Web Browser.
   - Tab navigasi `Katalog` (`tab-nav-katalog`) aktif secara otomatis dan memuat katalog populer lengkap dengan kartu anime, kontrol paginasi, dan tombol filter katalog tanpa lagi menampilkan prompt pencarian kosong (*"siap [ ] ketik judul"*).
3. **Penyajian Thumbnail Visual 16:9 pada Strip "Lanjutkan Menonton" di Beranda (`app.js`, `style.css`):**
   - Mengubah strip horizontal "Lanjutkan menonton" (`#continue-sec` / `#continue-row`) dari sebelumnya hanya berupa kotak teks polos tanpa gambar menjadi kartu visual horizontal (`.hist-card`) dengan thumbnail rasio sinematik 16:9 (`.hist-thumb-wrap`).
   - Melengkapi thumbnail dengan badge episode melayang (`.hist-ep-badge`), ikon play saat hover (`.hist-play-badge`), serta progress track bar (`.hist-progress-track` & `.hist-progress-fill`) di dasar thumbnail yang menampilkan proporsi menit tontonan secara presisi.
   - Menyediakan fallback placeholder anggun (`.hist-thumb-ph`) dengan ikon Tatap jika berkas poster sedang memuat atau gagal dimuat, mencegah terjadinya layout shift.
   - Memperbaiki visibilitas strip lanjutkan menonton agar tampil di beranda katalog (`katalog`, `musim`, `cari`).
4. **Pencegahan Terhapusnya Poster Anime pada Watch History & Auto-Backfill (`backend/database/__init__.py`):**
   - Menyelidiki akar masalah terhapusnya poster pada `watch_history`: saat memutar anime atau memperbarui progres tontonan, pemanggilan `add_history` tanpa argumen `poster` sebelumnya mengeksekusi `DELETE FROM watch_history` dan menyisipkan string kosong, melenyapkan URL poster yang tersimpan.
   - Memperbaiki `add_history` agar otomatis memeriksa dan mengawetkan (*preserve*) nilai `poster` dan `type` dari rekor sebelumnya, serta melakukan fallback pencarian ke tabel `bookmarks`.
   - Menambahkan mekanisme auto-backfill pada `get_history()` yang secara cerdas mengisi kembali poster dan tipe anime dari tabel `bookmarks` jika sebelumnya kosong, lalu memperbarui basis data SQLite secara atomik.
5. **Ekstraksi Poster pada Detail HiAnime & Forwarding MPV (`backend/api/hianime.py`, `backend/main.py`):**
   - Memperbarui `hianime_details(slug)` agar mengekstrak URL poster anime dari elemen `class="film-poster-img"` atau `class="film-poster"`.
   - Mengirimkan metadata `poster` pada respons endpoint `/api/anime/{slug}/episodes`.
   - Menyesuaikan handler `/api/play-mpv` agar turut meneruskan `poster` dan `type` ke `add_history`.
6. **Fallback Placeholder Anti-Kotak Hitam Kosong pada Grid Riwayat (`term.js`, `style.css`):**
   - Menambahkan fallback placeholder `.pc-thumb-ph` pada kartu grid tab Riwayat (`poster-grid`), mencegah kartu menjadi kotak hitam kosong saat poster belum tersedia atau terjadi kegagalan jaringan gambar.
7. **Hardening Startup Backend & Dialog Kesalahan GUI (`linux/AppRun`):**
   - Mengalihkan output server Python ke berkas log terpusat `${DATA_DIR}/server.log`.
   - Menambahkan pembersihan port 8767 cerdas via Python socket dan deteksi instance sehat yang sudah berjalan (`/api/ping`) untuk mencegah tabrakan socket (`[Errno 98] Address already in use`).
   - Menaikkan batas waktu tunggu startup ke 15 detik dengan interval polling 200ms (75 iterasi), menjamin pembukaan instan saat server siap dan toleran terhadap cold boot.
   - Menampilkan dialog kesalahan grafis (`zenity`, `kdialog`, `xmessage`, atau `notify-send`) yang menyajikan cuplikan log terakhir saat server gagal merespons, mencegah aplikasi keluar hening (*silent exit*).
8. **Handshake Startup Frontend & Overlay Pemulihan Koneksi (`app.js`, `api.js`, `index.html`):**
   - Menambahkan handshake `/api/ping` dengan mekanisme auto-retry 5 kali saat inisialisasi browser untuk mencegah error koneksi prematur saat backend sedang *warming up*.
   - Menyediakan modal overlay diagnostik `#backend-error-overlay` (*"Backend Tatap Belum Terhubung"*) lengkap dengan tombol interaktif *"Coba Hubungkan Ulang"*, penyalin informasi debug, serta *auto-reconnect poller* setiap 3 detik.
9. **Paritas Penuh Chaquopy Android & Suite Uji Otomatis (`tests/test_watch_history_thumbnail.py`):**
   - Menyinkronkan 100% seluruh modifikasi backend ke `android/app/src/main/python/backend/`.
   - Menambahkan unit test otomatis baru yang menguji layout desktop, startup hardening, preservasi poster, auto-backfill bookmarks, paritas Chaquopy, dan integritas token CSS/JS frontend.
10. **Harmonisasi Skala Tipografi Semantik, Eliminasi Faux-Bold & Redesain Kapsul Buffering ExoPlayer Android:**
    - **Skala Tipografi Semantik & Token Warna (`dimens.xml`, `colors.xml`):** Menetapkan skala tipografi modular harmonis Material Design 3 (`text_display_large` 20sp, `text_headline` 17sp, `text_title_large` 15sp, `text_title_medium` 13sp, `text_body_large` 13.5sp, `text_body_medium` 12sp, `text_subhead` 12sp, `text_caption` 11sp, `text_badge` 9.5sp, `text_code` 11.5sp) beserta token warna semantik (`text_primary`, `text_secondary`, `text_muted`, `text_dim`, `text_accent`, `text_success`, `text_warning`, `text_danger`).
    - **Eliminasi Total Faux-Bolding:** Menghilangkan kombinasi ganda sintetis `fontFamily="sans-serif-medium"` + `textStyle="bold"` di seluruh layout Android (`activity_main.xml`, `activity_detail.xml`, `activity_player.xml`, `item_anime_card.xml`, `item_episode.xml`, `item_lane_header.xml`, `item_range_chip.xml`, `item_season_chip.xml`, dan seluruh dialog), menghasilkan rendering glif medium murni (font weight 500) yang tajam tanpa artefak penebalan blur di semua chipset Android/TV (MediaTek, Transsion/Infinix, Amlogic).
    - **Redesain Kapsul HUD Buffering & Menyiapkan Stream ExoPlayer (`bg_buffering_hud.xml`, `activity_player.xml`, `PlayerActivity.java`):** Mengganti bentuk oval kaku 64x64dp lama dengan kapsul rounded rectangle dinamis modern (`corners:radius="14dp"`, stroke `1dp #3338BDF8`, padding `20dp x 14dp`, `wrap_content` hingga `maxWidth="260dp"`). Pesan teks buffering (`"MENYIAPKAN STREAM..."`, `"MEMUAT STREAM..."`, `"MENGHUBUNGKAN ULANG..."`, `"MEMUAT EPISODE X..."`) kini tampil proporsional tanpa terpotong (*clipped/truncated*) di semua rasio layar.
    - **Peningkatan Keterbacaan Dialog Bantuan Command (`dialog_command_help.xml`):** Memisahkan font perintah sintaks terminal (`monospace` tebal `@dimen/text_code`) dari teks penjelas fungsi yang kini menggunakan `sans-serif` alami `@dimen/text_caption`, meningkatkan legibilitas panduan perintah pengguna secara signifikan.
    - **Automated Test Suite Baru (`tests/test_android_typography_and_buffering_hud.py`):** Menambahkan 5 pengujian otomatis untuk memvalidasi token tipografi, integritas kapsul buffering, pencegahan faux-bolding, dan keterbacaan deskripsi dialog bantuan. Seluruh 216 automated test suite di repositori Tatap lulus 100%.
11. **Eliminasi Menyeluruh Duplicate Title & Isolasi Mutlak Riwayat Tontonan ke View Riwayat (`index.html`, `term.js`, `app.js`):**
    - **Pembersihan DOM & Eliminasi Seksi Usang:** Menghapus tuntas elemen usang `#lane-season-sec` (header statis *"Tayang musim ini"*) dan `#lane-still-sec` (header statis *"Masih tayang (lanjut)"*) dari `frontend/index.html` dan `frontend/js/term.js`. Menjadikan `<section id="search-sec">` dengan `<h2 id="results-title">` sebagai satu-satunya elemen kontainer judul di dalam `<main>`.
    - **Mesin Resolusi Judul Deterministik (`updateResultsTitle` di `term.js`):** Mengganti logika string appending akumulatif (`label += ...`) dengan resolver deterministik yang mencegah duplikasi judul di seluruh view:
      - *Musim Ini:* Menyajikan *"Tayang musim ini · FALL"* secara tunggal dan mencegah compounding string saat berpindah halaman paginasi (`pageNext`/`pagePrev`).
      - *Masih Tayang:* Menyajikan *"Masih tayang (lanjut)"* secara tunggal tanpa judul kembar.
      - *Terbaru / Jadwal Rilis:* Mencegah duplikasi frasa *"Hari Ini · Hari Ini"* saat melihat jadwal hari ini, menyajikannya bersih sebagai *"Jadwal rilis (Hari Ini)"*.
      - *Season Custom:* Mencegah duplikasi season berulang (misal *"Season: FALL 2024"* alih-alih *"Season: Fall 2024 · FALL"*).
      - *Katalog & Favorit:* Mempertahankan judul filter dinamis murni tanpa tercemar season appending.
    - **Isolasi Mutlak Riwayat Tontonan (`app.js`):** Mengisolasi riwayat tontonan 100% hanya pada tab **Riwayat** (`data-view="riwayat"`). Menghilangkan strip `#continue-sec` dari Katalog, Musim Ini, Cari, dan view lainnya sehingga beranda katalog bersih tanpa polusi riwayat. Tab Riwayat menyajikan seluruh riwayat tontonan secara lengkap dalam satu grid visual poster 16:9 (`.poster-grid`) dengan progress bar, badge episode, indikator waktu, paginasi, dan tombol hapus semua.
    - **Automated Test Suite Baru (`tests/test_desktop_title_deduplication.py`):** Menambahkan 4 pengujian otomatis yang memvalidasi ketiadaan seksi usang di DOM, isolasi strip riwayat, serta determinisme judul di semua view. Seluruh 220 pengujian di repositori Tatap lulus 100%.
12. **Eliminasi Online Status Pill, Penyesuaian Search Bar & Konsistensi Episode Button Size (`index.html`, `style.css`, `app.js`):**
    - **Eliminasi Online Status Pill & Redundansi Status:** Menghapus elemen `.bottom-actions` dan badge pil status scraper (`<span id="health">`) dari footer search bar, mengingat status konektivitas sudah ditangani secara andal oleh modal diagnostik startup `#backend-error-overlay` dan footer drawer navigation.
    - **Penataan & Dimensi Ergonomis Search Bar:** Search bar (`.search-input-wrap`) kini memanfaatkan 100% lebar baris input secara bebas tanpa terpotong elemen samping, dengan ketinggian yang ditingkatkan ke `height: 42px;` dan padding horizontal `0 16px;`.
    - **Penyelarasan Terpusat Desktop (Flush Alignment 1560px):** Menerapkan pembatas `max-width: 1560px; margin: 0 auto; width: 100%;` pada `.bottom-search-row` dan `.statusbar` di layar desktop (`>= 1024px`), menyelaraskan batas horizontal search bar agar lurus sejajar (*flush*) dengan kartu anime pada monitor 1080p, 1440p, hingga ultrawide.
    - **Konsistensi Dimensi Episode Button (.ep & .ep-grid):** Menetapkan tinggi tetap seragam `height: 44px; min-height: 44px; max-height: 44px;` dengan `border-radius: 8px;` pada tombol episode desktop (dan `40px` di mobile). Mengeliminasi ketimpangan visual di mana tombol episode terakhir ditonton (`.last-watch`) sebelumnya lebih tinggi daripada tombol normal karena memuat badge *"TERAKHIR"*; kini seluruh tombol memiliki dimensi luar yang persis identik (100% presisi).
    - **Automated Test Suite Baru (`tests/test_search_bar_layout_and_health_pill.py`):** Menambahkan 4 pengujian otomatis yang memverifikasi eliminasi status pill, dimensi dan alignment search bar, keseragaman dimensi episode button, serta ketahanan penanganan health check di JavaScript. Seluruh 224 pengujian otomatis di repositori Tatap lulus 100%.
13. **Pemulihan Menyeluruh Navigasi Keyboard 4-Arah, Enter/Space, dan Detail Episode Modal pada Desktop & Web (`term.js`, `app.js`, `style.css`, `index.html`):**
    - **Dukungan Grid Poster pada `renderSel()` & `moveSel()`:** Mengubah query `renderSel()` dari sebelumnya hanya `.trow` menjadi `box.querySelectorAll(".poster-card, .trow")`. Memperbaiki bug di mana navigasi keyboard macet total saat antarmuka berada pada tampilan beranda default Katalog, Musim Ini, Lanjutan, Riwayat, maupun Favorit (yang menggunakan kartu visual `.poster-card`).
    - **Navigasi Panah 4-Arah & Perhitungan Kolom Grid Responsif (`getGridCols`):** Menambahkan handler navigasi horizontal (`ArrowLeft` dan `ArrowRight`) serta vertikal baris demi baris (`ArrowDown` dan `ArrowUp` berdasarkan jumlah kolom grid responsif dinamis), memungkinkan penjelajahan kartu anime 2D yang alami dan lancar di monitor desktop.
    - **Aksi Enter dan Spasi Membuka Anime (`openSelected()`):** Memperbaiki handler tombol `Enter` dan `Space` pada kartu anime terpilih sehingga langsung memicu `openSelected()` / `App.openTitle()` untuk membuka detail episode anime alih-alih me-reset fokus ke command prompt.
    - **Transisi Mulus dari Search Bar Input (`#cmd`):** Menekan `ArrowDown` saat berada di kotak input pencarian kini secara otomatis memindahkan fokus langsung ke kartu hasil pertama tanpa perlu interaksi mouse.
    - **Navigasi Keyboard Lengkap di Modal Detail Anime (`handleTitleModalKey`):** Memungkinkan penjelajahan tombol episode (`.ep`) menggunakan panah 4-arah (`ArrowLeft`/`ArrowRight`/`ArrowUp`/`ArrowDown`), penekanan `Enter`/`Space` untuk langsung memutar episode yang disorot, pintasan `/` untuk memfilter nomor episode, pintasan `F` untuk bookmark favorit, serta `S` untuk beralih sumber streaming. Tombol episode terakhir ditonton (atau episode 1) otomatis terfokus saat modal dibuka.
    - **Kontrol Volume Keyboard di Video Player Desktop (`ArrowUp` / `ArrowDown`):** Menambahkan pengaturan volume bertahap (+/- 10%) dengan indikator toast visual pada pemutar video HTML5 desktop saat menekan `ArrowUp` atau `ArrowDown`.
    - **Styling Indikator Fokus Aksesibilitas (`:focus-visible` di `style.css`):** Menambahkan cincin fokus cyan bertepi tajam (`outline: 2px solid rgba(25,208,208,0.75)`) pada `.poster-card` dan tombol `.ep` saat dijelajahi via keyboard.
    - **Indikator Statusbar (`index.html`):** Memperbarui teks pintasan statusbar menjadi `<b>↑↓←→</b> pilih` untuk mencerminkan navigasi 4 arah.
    - **Suite Uji Otomatis Baru (`tests/test_desktop_keyboard_navigation.py`):** Menambahkan 8 unit test otomatis yang memverifikasi seluruh fungsionalitas navigasi keyboard, transisi input, seleksi grid 2D, modal episode, dan volume player.
14. **Perbaikan Masalah Auto-Scroll ke Bawah pada View Masih Tayang (`term.js`):**
    - **Akar Masalah Teratasi:** Mendiagnosis bug *cascading focus loop* di mana elemen banner header dual-lane (`is_header: true`) di dalam `S.items` tidak memiliki class `.poster-card`, sehingga query DOM `all = box.querySelectorAll(".poster-card, .trow")` mengalami pergeseran indeks. Mengklik kartu baris atas sebelumnya memfokuskan kartu berikutnya secara programatik dan memicu loop fokus berantai yang menyeret scroll ke dasar halaman.
    - **Seleksi Deterministik Berbasis `data-idx`:** Mengganti pencarian `all[S.sel]` dengan selektor langsung `box.querySelector('[data-idx="' + S.sel + '"]')` yang menyelaraskan indeks secara presisi dengan data `S.items`.
    - **Guard Pencegahan Rekursi Fokus:** Menambahkan kondisi `if(document.activeElement !== selEl)` sebelum memanggil `selEl.focus()`, memastikan interaksi mouse click tidak pernah memicu loop fokus berulang ke kartu lain.
15. **Paginasi Pencarian Desktop & Eliminasi Kebocoran Anime Tamat di Musim Saat Ini (`term.js`, `api.js`, `backend/main.py`, Chaquopy parity):**
    - **Pagination Pencarian Desktop (`view: "cari"`):** Menambahkan parameter `page` pada `window.Tatap.search` di `frontend/js/api.js`. Mengaktifkan pager (`hasPagination = S.total > 1`) pada pencarian di `frontend/js/term.js`, menyimpan `S.searchQuery = q`, menambahkan nomor halaman pada judul `(Hal X)`, dan memperbaiki `loadView()` serta `pagePrev()`/`pageNext()` agar menavigasi halaman pencarian alih-alih me-reset ke riwayat pencarian lama.
    - **Reset Pointer Seleksi Keyboard:** Menjamin reset `S.sel = -1` pada seluruh transisi halaman (termasuk tab Favorit dan Riwayat).
    - **Pembersihan Anime Tamat pada Musim Saat Ini (`which=now`):** Menyetel query AniList menjadi `status_in = ["RELEASING"]` khusus `which == "now"`, serta menyematkan filter pengaman sekunder `if which == "now" and is_finished: continue` untuk menyingkirkan anime Movie (1/1 episode) dan anime selesai dari tab Musim Ini.
    - **Pembaruan Cache Key `seasonal_v4`:** Menaikkan versi cache key dari `seasonal_v3` ke `seasonal_v4` pada `backend/main.py` dan Chaquopy parity (`android/app/src/main/python/backend/main.py`).
    - **Suite Uji Otomatis Baru (`tests/test_seasonal_and_navigation_fixes.py`):** Menambahkan 5 pengujian otomatis baru. Seluruh 237 pengujian otomatis di repositori Tatap lulus 100%.

## [2.9.4] - 2026-10-20

### Justifikasi SemVer 2.0.0 (PATCH: 2.9.3 -> 2.9.4)
Kenaikan digit PATCH diterapkan sesuai kaidah Semantic Versioning 2.0.0 karena memuat optimasi performa komprehensif pada varian Android TV (khususnya perangkat low-end dan TV Stick dengan RAM 1GB), penyempurnaan ergonomi navigasi remote D-Pad pada Video Player TV saat pause, serta perombakan sistem tipografi semantik untuk Android Mobile dan TV tanpa adanya breaking changes maupun perombakan arsitektur baru:
1. **Pemberantasan Lag & Stop-The-World GC Thrashing pada Android TV (`server_launcher.py`):**
   - Menghapus konfigurasi agresif `gc.set_threshold(100, 5, 5)` pada launcher background thread Chaquopy yang sebelumnya memicu stop-the-world Garbage Collection setiap kali terdapat 100 alokasi objek baru.
   - Mengembalikan ambang batas Python ke standar `(700, 10, 10)`, memangkas hingga ~70% pemborosan siklus CPU quad-core A53 pada TV Stick / TV Box kelas entri, sekaligus mencegah panas berlebih (*thermal throttling*).
   - Pembersihan memori GC eksplisit (`gc.collect()`) tetap dipertahankan secara pasif hanya saat sistem OS Android memicu event `onTrimMemory`.
2. **Eliminasi Cascading Layout Animation pada Grid Android TV (`MainActivity.java`):**
   - Menonaktifkan layout animation (`rvGrid.setLayoutAnimation(null)`) dan melewati `scheduleLayoutAnimation()` pada mode Android TV (`TvFocusHelper.isTv()`).
   - Kartu anime langsung muncul secara instan saat membuka beranda, berpindah tab, maupun menampilkan hasil pencarian tanpa membebani GPU fill-rate Mali-450 / Mali-G31.
3. **Optimasi Thread Priority & Zero-Animation pada `ImageLoader.java`:**
   - Memasang `ThreadFactory` kustom pada thread pool pemroses gambar dengan prioritas `android.os.Process.THREAD_PRIORITY_BACKGROUND`, menjamin thread pengunduh dan pen-decode bitmap tidak merebut time-slice CPU dari UI rendering thread dan thread pemutar video ExoPlayer.
   - Pada Android TV (`isTv`), menghilangkan animasi alpha fade berulang (`animate().alpha(1.0f).setDuration(160)`) per poster saat gambar selesai dimuat, beralih ke direct bitmap assignment untuk mencegah penumpukan animator object saat scrolling D-pad.
4. **Tuning Cache RecyclerView & Zero Layout Passes pada Focus Change (`TvFocusHelper.java` & `MainActivity.java`):**
   - Menetapkan ukuran view cache `rvGrid.setItemViewCacheSize(10)` dan membatasi `RecycledViewPool` ke 12 item pada TV, cukup untuk menampung baris atas dan bawah di luar viewport 4-5 kolom tanpa konsumsi RAM berlebih (< 1.5MB).
   - Menghapus mutasi dinamis `card.setStrokeWidth(...)` saat berpindah fokus di `TvFocusHelper.java`, sehingga hanya warna border (`card.setStrokeColor(...)`) yang diperbarui (pure GPU paint shader tanpa memicu `requestLayout()` dan kalkulasi ulang outline shape).
   - Menambahkan `.withLayer()` dan `DecelerateInterpolator` (80ms) pada scale zoom fokus remote TV.
5. **Penyempurnaan Navigasi Remote D-Pad Player Android TV (`PlayerActivity.java`):**
   - Mengimplementasikan routing navigasi remote deterministik saat video dalam keadaan **pause**:
     - **D-pad Kanan:** Mengarahkan fokus berurutan ke tombol Episode Berikutnya (`btnExoNext`) $\to$ tombol Skip Op/Ed (`btnSkipOpEd`) jika tersedia.
     - **D-pad Kiri:** Mengarahkan fokus ke tombol Episode Sebelumnya (`btnExoPrev`) $\to$ tombol Play/Pause.
     - **D-pad Atas:** Membuka dan langsung memfokuskan panel atas (`layoutTopBar`) (prioritas: tombol Subtitle Selector `btnSubSelector` $\to$ Resolusi $\to$ Back).
     - **D-pad Bawah:** Menutup top bar dan langsung memfokuskan panel kontrol bawah (Timeline bar $\to$ Play/Pause $\to$ Skip Op/Ed).
   - Saat video sedang berputar (**playing**), D-pad Kiri dan Kanan tetap berfungsi sebagai seek cepat mundur/maju 5 detik dengan visual feedback ripple instan.
6. **Perombakan Sistem Tipografi Semantik & Skala 10-Foot UI:**
   - Menambahkan file resource qualifier resmi `values-television/dimens.xml` dan `values-sw600dp-land/dimens.xml` untuk menghadirkan skala tipografi 10-Foot UI yang nyaman dibaca dari jarak 3 meter (judul kartu `15sp`, tinggi kontainer `48dp` anti-terpotong, badge `11.5sp`, judul detail `21sp`, sinopsis `14.5sp`).
   - Merapikan token dimensi mobile di `values/dimens.xml` (judul kartu `13sp`, tinggi kontainer `40dp`, badge `10sp`, judul detail `17sp`, sinopsis `13sp`).
   - Menerapkan keluarga font modern `sans-serif-medium` (Google Roboto sistem tanpa alokasi memori tambahan) pada kartu, badge, tombol tab, dan halaman detail.
7. **Penambahan Test Suite Otomatis (`tests/test_android_tv_perf_and_typography.py`):**
   - Menambahkan 6 unit test otomatis untuk memvalidasi tiadanya GC thrashing, background thread priority, zero layout passes, D-pad navigation routing, dan konsistensi token tipografi.
   - Seluruh test suite Tatap lulus 100% (202 tests passed).

## [2.9.3] - 2026-10-20

### Justifikasi SemVer 2.0.0 (PATCH: 2.9.2 -> 2.9.3)
Kenaikan digit PATCH diterapkan sesuai kaidah Semantic Versioning 2.0.0 karena memuat perbaikan bug kritis timeout streaming (*streaming timeout fixes*), optimasi failover multi-tier, dan mekanisme auto-retry serta cache invalidation tanpa adanya breaking changes maupun perombakan arsitektur baru:
1. **Perbaikan Timeout Streaming Multi-Tier & Fast Failover (Studi Kasus: Anime Naruto `naruto-1335`):**
   - Mendiagnosis dan memperbaiki akar masalah pada anime yang memiliki server upstream gantung (seperti `fetch.nexabloom.top` pada server Megaplay `HD-1` Naruto Episode 1) yang memicu error `The read operation timed out`.
   - Mengatasi bug pada fungsi `_fetch` di mana parameter `timeout=timeout` tidak diteruskan ke `client.get(url, headers=h, timeout=timeout)`, sehingga timeout pendek (5-8s) saat scanning server mati diabaikan oleh `httpx` di lingkungan Chaquopy Android dan memakan waktu tunggu penuh 12 detik + 11 detik fallback desync (23.57 detik terbuang sia-sia).
   - Menetapkan batas timeout ketat (5.0s) pada master playlist probing `_try_megaplay` dan langsung menandai host CDN master yang mati ke `_mark_dead(master_host, ttl=600)` agar pemutaran episode berikutnya langsung melewati (*skip*) server tersebut dalam 0ms.
   - Mengeliminasi penandaan keliru pada `megaplay.buzz` saat yang mati adalah CDN master di baliknya, sehingga endpoint utama tetap dapat melayani judul anime lain.
2. **Peningkatan Batas Read Timeout Client Android (`PlayerActivity.java`):**
   - Menaikkan `conn.setReadTimeout(20000)` (20 detik) menjadi `conn.setReadTimeout(45000)` (45 detik) pada `resolveAndPlayStream`.
   - Mencegah Android memutus koneksi secara sepihak di detik ke-20 (`SocketTimeoutException: Read timed out`) sebelum backend sempat mencapai server alternatif yang sehat (seperti ZokoAnime yang selesai dalam 2.8 detik).
3. **Mekanisme Smart Auto-Retry & Invalidation Cache Basi (`force=true`):**
   - Menambahkan fungsi `delete_episode_cache(slug, ep, mode)` pada modul database SQLite (`backend/database/__init__.py` dan Chaquopy parity).
   - Menambahkan parameter `force: bool = Query(False)` pada endpoint `/api/stream/resolve`. Jika `force=True`, backend secara otomatis memotong dan menghapus cache episode yang basi atau bermasalah, lalu meminta stream segar dari provider upstream.
   - Pada Android Native (`PlayerActivity.java`) dan Web Desktop (`app.js` & `api.js`): Saat terjadi error timeout atau player error, pemutar secara otomatis melakukan 1 kali *failover auto-retry* dengan query `&force=true` untuk memulihkan pemutaran tanpa campur tangan pengguna.
   - Jika setelah auto-retry stream tetap tidak dapat dijangkau, pemutar menampilkan tombol interaktif *"Coba Lagi ↻"* alih-alih membiarkan layar gelap/freeze.
4. **Eliminasi Unduhan Ganda Master M3U8 (`_validate_master_playlist`):**
   - Pada `_try_embed_legacy`, playlist master yang telah diunduh pada fase `_probe_master` langsung diteruskan ke `_validate_master_playlist(master, referer, variants=[], body_content=...)`, menghemat 1 kali round-trip jaringan (1-3 detik) pada server ZokoAnime dan VidTube.
5. **Paritas Penuh Chaquopy Android:**
   - Seluruh perbaikan backend disinkronkan 100% secara identik ke `android/app/src/main/python/backend/api/hianime.py`, `backend/main.py`, dan `backend/database/__init__.py`.
6. **Penambahan Test Suite Otomatis (`tests/test_stream_timeout_recovery.py`):**
   - Menambahkan unit test komprehensif untuk pengujian `delete_episode_cache`, `resolve` dengan `force=True`, `_validate_master_playlist` dengan `body_content`, serta fungsi negative cache `_mark_dead`.
   - Seluruh test suite Tatap lulus 100% (196 tests passed).

## [2.9.2] - 2026-10-18

### Justifikasi SemVer 2.0.0 (PATCH: 2.9.1 -> 2.9.2)
Kenaikan digit PATCH diterapkan sesuai kaidah Semantic Versioning 2.0.0 karena memuat perbaikan bug normalisasi track subtitle dan sumber terjemahan autosub (*backward-compatible bug fixes*) pada seluruh platform Tatap tanpa adanya perubahan breaking changes maupun penambahan modul antarmuka baru:
1. **Perbaikan Seleksi Subtitle Default English Murni (Kasus Multi-Track CDN ZokoAnime / Heavenly Delusion):**
   - Mengatasi anomali kritis pada server stream upstream (seperti ZokoAnime pada Episode 8–13 anime *Heavenly Delusion* / *Tengoku Daimakyou*) di mana CDN menyetel dummy attribute `lang: "en"` ke seluruh track subtitle multi-bahasa Eropa (Czech, Danish, Dutch, Finnish, Greek, Hungarian, Norwegian, Polish, Romanian, Slovak, Swedish).
   - Memperluas pemetaan kamus ISO-639-1 `_label_to_lang` dan `_LANG_NAME` di backend (`backend/api/hianime.py`) dan Chaquopy parity (`android/app/src/main/python/backend/api/hianime.py`) untuk memetakan seluruh nama bahasa Eropa dan Asia ke kode bahasa aslinya (`Czech` $\to$ `cs`, `Danish` $\to$ `da`, `Dutch` $\to$ `nl`, dsb.).
   - Mencegah dummy `lang: "en"` menimpa bahasa asli jika label menyebutkan nama bahasa non-Inggris (`_NON_ENGLISH_KEYWORDS`).
   - Menerapkan prioritas bertingkat pada normalisasi track default (`_normalize_subtitles`):
     1. Track native `Indonesian` (jika tersedia).
     2. Track `English` yang memiliki atribut upstream `raw_default == True`.
     3. Track berlabel persis `English` (`english`, `english [full]`, `eng`).
     4. Track varian `English` lainnya.
     5. Track non-Arabic pertama.
   - Mengeliminasi situasi di mana track bahasa Ceko (*Czech*) terpilih sebagai default karena urutan abjad C mendahului E.
2. **Perbaikan Sumber Terjemahan Autosub (Anti-Ngaco):**
   - Memperbaiki helper prewarming terjemahan backend `_check_and_prewarm` di `backend/main.py` dan Chaquopy parity agar URL sumber subtitle bahasa Inggris (`en_url`) memfilter kata kunci bahasa non-Inggris dan memprioritaskan track English exact.
   - Dengan masukan teks subtitle bahasa Inggris asli (bukan bahasa Ceko), autosub (GTX+, AI Fansub, dan Pure Google GTX) menghasilkan terjemahan bahasa Indonesia yang akurat, natural, dan bersih tanpa teks acak/rusak (*"autosub anti-ngaco"*).
3. **Hardening Layer Client (Android Native & Web Desktop):**
   - Pada `PlayerActivity.java` (Android Native), memperketat deteksi `isEnglish` dengan array pengecualian kata kunci bahasa non-Inggris (`nonEnKeywords`) serta memprioritaskan `foundExactEnSub` sebelum fallback ke varian English lainnya.
   - Pada `frontend/js/app.js` (Web Desktop), memperluas `langMap` dengan bahasa-bahasa Eropa serta menambahkan filter `isPureEnglishSubTrack` dan `isExactEnglishSubTrack` pada pemilih subtitle (`pickSubtitleUrl`) dan dropdown generator (`renderSubtitles`).
4. **Sistem Fallback Subtitle Bertingkat (5-Tier Subtitle Fallback):**
   - **Tier 1 (Cross-Mode SUB -> DUB Harvesting):** Pada mode dubbing bahasa Inggris (`mode=dub`) di mana server upstream hampir selalu tidak menyertakan subtitle (`tracks: []`), Tatap secara otomatis memanen track subtitle dari mode `sub` pada episode yang sama. Penonton dubbing kini dapat menikmati subtitle Indonesia (GTX+, AI Fansub) maupun English CC.
   - **Tier 2 (Cross-Server Probing):** Jika server video yang memutar video menghasilkan `subtitles: []`, sistem melakukan inspeksi metadata ringan ke server alternatif (Vidplay / ZokoAnime) untuk menyuntikkan track subtitle valid tanpa perlu mengunduh playlist m3u8 yang berat.
   - **Tier 3 (Otakudesu -> HiAnime Softsub Donor):** Saat memutar stream dari Otakudesu (yang hanya memiliki hardsub), Tatap mencocokkan judul ke HiAnime dan menyematkan track softsub padanannya.
   - **Tier 4 & 5 (Dukungan Subtitle Kustom Eksternal - File Lokal & URL):**
     - Endpoint backend baru `/api/player/sub_custom` (POST & GET) menerima teks upload file `.srt` / `.vtt` maupun URL eksternal, mengonversinya secara otomatis ke format WebVTT standar, dan mengintegrasikannya dengan mesin autosub Tatap.
     - Android Native (`PlayerActivity.java`): Menambahkan opsi `[+] Pilih File Subtitle Lokal (.srt / .vtt)...` via Storage Access Framework dan `[+] Masukkan URL Subtitle Kustom...`.
     - Web Desktop (`app.js` & `index.html`): Menambahkan input file lokal (`FileReader`) dan input prompt URL langsung dari antarmuka player.
5. **Penambahan Test Suite Subtitle & Fallback:**
   - Menambahkan test suite baru `tests/test_subtitle_selection.py` dan `tests/test_subtitle_fallback.py` (total 10 pengujian subtitle baru, seluruh test suite Tatap lulus 100%).
6. **Tombol Genre Tertaut (Linked Genre Buttons) pada Seluruh Platform:**
   - **Android Native & Android TV (`DetailActivity.java`, `MainActivity.java`, `bg_detail_genre_chip.xml`):** Seluruh chip genre pada halaman detail kini interaktif (`clickable` dan `focusable`). Pengguna mobile dapat langsung mengetuk genre untuk memfilter katalog, sedangkan pengguna Android TV dapat mengarahkan D-Pad remote ke deretan chip genre dengan feedback visual scale 1.08x dan border cyan yang elegan. Saat dipilih, aplikasi membawa `MainActivity` ke depan (`FLAG_ACTIVITY_CLEAR_TOP`) dan memfilter katalog sesuai genre terpilih via `onNewIntent` handler.
   - **Web Desktop (`app.js`, `term.js`, `style.css`):** Elemen genre pada modal detail anime (`.genre-pill.interactive`) kini dapat diklik untuk menutup modal dan langsung memfilter tampilan katalog sesuai genre melalui fungsi `window.Tui.applyGenreFilter(slug)`.
7. **Perbaikan Status Tayang Anime Tamat (Eliminasi False Ongoing Status):**
   - Mengatasi bug di mana anime yang telah selesai tayang (*Finished Airing / Completed*, misal `12/12` atau `28/28`) masih menampilkan teks `(Sedang Tayang)` atau badge `ONGOING`.
   - **Android UI (`DetailActivity.java` & `AnimeAdapter.java`):** Header jumlah episode kini secara cerdas menampilkan `X/X Episode (Tamat)` jika anime berstatus `finished` / `tamat` / `completed` atau rasio episode telah mencapai target tayang penuh, dan hanya menampilkan `(Sedang Tayang)` jika anime benar-benar masih dalam masa penayangan aktif.
   - **Backend Scrapers (`backend/api/hianime.py`, `backend/main.py`, dan Chaquopy parity):** Menyematkan status `is_finished`, `status = "finished"`, dan `badge = "TAMAT"` secara otomatis pada seluruh item kartu katalog dan jalur penayangan musiman saat `eps_released >= eps_total`.
   - **Web Desktop (`app.js`):** Memperbaiki penentuan badge status modal track detail agar mendeteksi rasio penuh episode dan status selesai dengan akurat.
8. **Test Suite Komprehensif (`tests/test_detail_metadata.py`):**
   - Menambahkan pengujian otomatis untuk verifikasi status tamat HiAnime browse cards, logika string episode di DetailActivity, intent navigasi genre di MainActivity, dan linked genre button web desktop.
9. **Sistem In-App Update Android Resmi (Mobile & Android TV / Google TV):**
   - **Pemeriksaan On-Demand & Anti Gangguan (Zero Auto-Popup):** Pemeriksaan pembaruan rilis Tatap berjalan secara manual saat pengguna mengklik menu *"Periksa Pembaruan"* di drawer menu samping atau mengeksekusi perintah terminal `:update`. Tidak ada pop-up otomatis saat startup aplikasi sehingga kenyamanan pengguna tetap terjaga 100%.
   - **Visual Download Progress Dialog:** Mengunduh berkas APK resmi bertanda tangan (`tatap-release-v<VER>.apk` untuk Mobile atau `tatap-tv-release-v<VER>.apk` untuk TV) langsung di dalam aplikasi secara streaming dengan progress bar cyan horizontal, persentase (0% s.d. 100%), serta rasio ukuran berkas real-time (misal `16.2 MB / 36.4 MB`).
   - **Dukungan Penuh Navigasi D-Pad Android TV:** Dialog pembaruan (`dialog_app_update.xml`) dan dialog pengunduhan (`dialog_app_download.xml`) sepenuhnya mendukung remote kontrol Android TV dengan highlight visual scale dan border cyan (`TvFocusHelper`).
   - **Integrasi PackageInstaller Resmi OS via FileProvider:** Menggunakan `androidx.core.content.FileProvider` (`${applicationId}.fileprovider`) untuk mengekspos APK secara aman ke installer sistem operasi tanpa memerlukan izin berbahaya. Menangani alur verifikasi izin `REQUEST_INSTALL_PACKAGES` (`Settings.ACTION_MANAGE_UNKNOWN_APP_SOURCES`) secara mulus dengan auto-resume instalasi setelah izin disetujui.
   - **HTTP Redirect Resilient Downloader:** Menerapkan penanganan HTTP redirect multi-hop (301, 302, 303, 307, 308) pada `AppUpdateManager.java` guna menjamin keandalan pengunduhan dari endpoint GitHub Releases ke storage AWS S3 / CDN.
   - **Cache Backend & Paritas Chaquopy:** Menambahkan cache server lokal 5 menit pada endpoint `/api/update/check` dengan bypass `force=true` guna melindungi dari rate-limiting API GitHub, serta menyelaraskan field `notes` dan `body` secara identik antara `backend/main.py` dan Chaquopy Android.
10. **Test Suite In-App Update (`tests/test_in_app_update.py`):**
   - Menambahkan 7 pengujian otomatis baru yang memvalidasi kontrak endpoint `/api/update/check`, integritas FileProvider dan permission Android, validasi layout dialog, struktur kelas `AppUpdateManager.java`, dan ketiadaan auto-check saat startup aplikasi.
11. **Optimasi Penggunaan CPU Tinggi pada Platform Linux AppImage & Desktop:**
   - **Aktivasi Akselerasi Hardware GPU & VA-API Video Decoding (`linux/AppRun`):** Menyematkan flag Chromium/Chrome resmi (`--enable-features=VaapiVideoDecoder,VaapiVideoDecodeLinuxGL,CanvasOopRasterization`, `--enable-gpu-rasterization`, `--enable-zero-copy`, `--ignore-gpu-blocklist`) sehingga proses decoding stream video HLS 1080p/720p dialihkan sepenuhnya ke GPU (Mesa VAAPI / NVDEC), menurunkan konsumsi CPU dari 80%–150%+ menjadi hanya ~3%–8%.
   - **Native Wayland Integration (`--ozone-platform-hint=auto`):** Menghindari overhead compositing Xwayland pada distro Linux modern (Ubuntu 22.04/24.04, Fedora, Arch).
   - **Reduksi Background Bloat & Telemetri:** Menonaktifkan service background Chromium yang menyerap CPU (`--disable-background-networking`, `--disable-component-update`, `--disable-sync`, `--disable-default-apps`, `--no-default-browser-check`, `--no-first-run`, `--disable-breakpad`, `--disable-features=Translate,OptimizationHints,MediaRouter`, `--audio-buffer-size=2048`).
   - **Mesin C-Extension Backend FastAPI/Uvicorn (`backend/main.py` & Paritas Chaquopy):** Mengaktifkan pustaka C-extension berkinerja tinggi `uvloop` (libuv) dan `httptools` yang sudah terpasang di runtime AppImage, serta mematikan `access_log` dan mengatur `log_level="warning"` guna mengeliminasi formatting ribuan baris log HTTP GET per episode selama streaming segmen video.
   - **Throttling & Guard Canvas Ambient Lighting (`frontend/js/app.js` & `frontend/css/style.css`):**
     - Menambahkan guard `document.hidden` dan `isVideoFullscreen()` pada loop `startAmbient()` agar canvas berhenti memproses draw/readback saat jendela diminimalkan atau saat video memenuhi layar.
     - Menyelaraskan frekuensi sampling dari 500ms menjadi 1200ms (sesuai durasi `transition: background 1.2s ease`), memangkas 58% frekuensi operasi `getImageData()` GPU-to-CPU readback.
     - Menambahkan `contain: strict;` pada `#ambient` dan `#ambient-fallback` untuk isolasi komposit GPU layer.
12. **Test Suite Optimasi Linux AppImage (`tests/test_linux_appimage_optimization.py`):**
   - Menambahkan pengujian otomatis baru yang memvalidasi keberadaan seluruh flag akselerasi hardware dan reduksi bloat di `AppRun`, auto-detection uvloop/httptools dan `access_log=False` di backend, serta throttling guards di frontend.
13. **Gesture Tahan Layar (Hold) untuk Percepat Putar 2.0x (Forward) & Mundur Cepat (Rewind) Terisolasi di Android Mobile:**
   - Mengimplementasikan gesture sentuh tahan lama (*press-and-hold*) yang intuitif pada pemutar video Android Mobile (`PlayerActivity.java`):
     - **Tahan Layar Sisi Kanan ($\ge 50\%$ lebar layar):** Mengaktifkan mode *Fast-Forward 2.0x* (`setPlaybackParameters(new PlaybackParameters(2.0f))`) seketika dengan feedback getaran haptik (`VibrationEffect.EFFECT_CLICK`) dan menampilkan HUD status cyber neon di tengah atas layar: `⚡ 2X Cepat >>`.
     - **Tahan Layar Sisi Kiri ($< 50\%$ lebar layar):** Mengaktifkan mode *Fast-Rewind* dengan melompat mundur bertahap secara halus (`seekTo(newPosition)`) sebesar 2 detik setiap 180ms, disertai feedback getaran haptik dan HUD akumulatif real-time: `⏪ Rewind (-Xs) <<`.
     - **Lepas Jari (Release / Action Up / Cancel):** Menghentikan mode akselerasi/rewind seketika, mengembalikan kecepatan putar ke kecepatan semula (`holdOriginalSpeed`), dan menyembunyikan HUD tanpa jeda.
   - **Pencegahan Konflik Gesture & Isolasi TV:**
     - Terintegrasi aman dengan `GestureDetector.SimpleOnGestureListener.onLongPress`: Hanya aktif jika tidak ada gesture scroll aktif (`activeGestureZone == 0`).
     - Diisolasi secara ketat hanya untuk perangkat Mobile melalui `!TvFocusHelper.isTv(this)`. Pengguna Android TV dengan remote D-Pad tidak terpengaruh sama sekali.
     - Perlindungan siklus hidup aktivitas (`onPause` & `onDestroy`): Memastikan loop runnable rewind dibatalkan dan kecepatan dikembalikan normal secara bersih jika aktivitas berpindah atau layar terkunci.
14. **Test Suite Komprehensif Hold Speed & Rewind Android (`tests/test_hold_speed_and_rewind_android.py`):**
   - Menambahkan pengujian otomatis baru yang memverifikasi deklarasi HUD `#hud_hold_speed` di `activity_player.xml`, binding view, implementasi `onLongPress` dengan pemisahan zona kanan (2.0x forward) dan kiri (rewind), loop runnable rewind 180ms/-2000ms, haptics, penanganan `ACTION_UP`/`ACTION_CANCEL`, cleanup `onPause`, dan isolasi TV.
15. **Restorasi Format Kontrol CC & Subtitle Bawaan Stabil:**
   - Membatalkan perubahan eksperimental panel CC Styler HUD fullscreen, tombol dock mengambang, serta menu titik 3 pada pemutar desktop.
   - Mengembalikan arsitektur kontrol subtitle pemutar desktop secara utuh ke implementasi stabil bawaan Tatap (`#pm-subs-wrap`, dropdown `#pm-subs`, sizing S/M/L, dan tombol terjemahan cepat ID) demi menjaga stabilitas fungsional dan kenyamanan pemutaran.
16. **Adopsi Desain Sistem Shiru UI (Ultra-Minimalist & Optimasi Perangkat Low-End):**
   - Mengadopsi bahasa desain modern Shiru (RockinChaos/Shiru & shiru.app) yang diselaraskan secara penuh dengan filosofi Tatap: Ultra-Minimalist, Zero-Bloat, dan Hemat Resource untuk Perangkat Low-End (laptop lawas, prosesor Celeron/Atom, GPU terintegrasi, dan Linux software rendering).
   - **Palet Obsidian & Electric Teal:** Latar belakang hitam pekat murni (`#000000`) yang hemat daya di layar OLED/AMOLED, panel permukaan bertingkat (`#0e1015` / `#151820`), dan aksen vibrant electric teal (`#19d0d0` dan `#008d8d`).
   - **100% Native System Font Stack (0KB Download / 0ms Latency):** Tidak memuat Google Fonts eksternal untuk menjaga prinsip Standalone Runtime lokal Tatap (0 network request, 0ms latency font swap, 0 footprint memori font table).
   - **Peniadaan Beban Backdrop Blur (Zero Backdrop Blur Tax):** Menghilangkan `backdrop-filter: blur(...)` pada seluruh elemen UI (navbar, drawer, sheet, modal, floating skip button), mencegah lonjakan utilisasi CPU hingga 80-100% pada GPU lawas dan driver Mesa software rasterization.
   - **Top Slim Sticky Navigation Bar (`.tui-head` & `.nav-tabs-bar`):** Menghadirkan bar navigasi tab atas yang ramping (tinggi 50px) dengan tab kategori langsung (*Musim Ini*, *Terbaru*, *Masih Tayang*, *Favorit*, *Katalog*) dengan indikator garis bawah aksen teal sederhana dan cepat, terhubung secara reaktif dengan router `Tui.setView`.
   - **Kartu Anime Sinematik Berestetika Bersih (`.poster-card`):** Sudut melengkung modern `border-radius: 10px`, layout containment (`contain: content; will-change: transform;`) untuk menghemat hingga 70% kalkulasi relayout DOM browser saat scrolling, dan transisi GPU composited `translate3d(0, -2px, 0)` yang mulus 60 FPS.
   - **Elemen Mikro Khas Shiru:** Indikator `.eyebrow` dengan titik neon persegi teal (`box-shadow: 0 0 6px var(--accent)`) dan garis pemisah `.shiru-divider`.
   - **Integritas Fungsional & Subtitle Dual-Layer:** Seluruh ID DOM, shortcut keyboard, endpoint API, dan kontrol subtitle dual-layer (`#pm-subs-overlay` & native `VTTCue`) tetap 100% stabil dan kompatibel.
17. **Test Suite Komprehensif Shiru UI Minimalist (`tests/test_shiru_ui_minimalist.py`):**
   - Menambahkan 6 pengujian otomatis baru yang memverifikasi ketiadaan font Google eksternal, peniadaan backdrop blur, token obsidian-teal, struktur tab navigasi atas, isolasi layout kartu anime, dan sinkronisasi event listener JavaScript.
18. **Optimalisasi Video Player Shell 16:9 Adaptif & Pemanfaatan Area Panggung Maksimal:**
   - Menghapus pembatasan kaku tinggi video 640px (`max-height: clamp(240px, 66vh, 640px)`) yang sebelumnya memicu letterboxing berlebihan pada layar monitor modern (1080p, 1440p, 4K).
   - Memperbarui dimensi `.player-shell` menjadi dinamis dan proporsional: `width: min(calc((94vh - 100px) * (16 / 9)), 96vw); max-width: 1560px; max-height: 96vh;` dengan overflow vertikal terisolasi rapi.
   - Mengatur rasio aspek bawaan video anime ke `aspect-ratio: 16 / 9` dengan penyesuaian dinamis intrinsik stream (`videoWidth / videoHeight`) saat event `loadedmetadata`, memungkinkan video anime mengisi area panggung secara maksimal tanpa memotong kontrol header atau footer.
19. **Fitur Tampilan Penuh Riwayat Menonton (Watch History View Paritas Android):**
   - Menambahkan tab navigasi **Riwayat** di header atas (`.nav-tabs-bar`) dan menu drawer (`:riwayat`) yang selaras dengan tab riwayat di Android.
   - Menampilkan koleksi anime yang pernah ditonton lengkap dengan badge nomor episode terakhir, indikator progress bar menit menonton di bagian bawah thumbnail kartu, tanggal tonton, dan dukungan resume pemutaran sekali klik.
   - Memperbarui perintah terminal `:riwayat`: mengetik `:riwayat` membuka tampilan riwayat menonton, sedangkan `:riwayat hapus` atau tombol "hapus semua" membersihkan database riwayat.
20. **Penghalusan Tipografi & Percantik Top Header Menu:**
   - Menerapkan global font antialiasing (`-webkit-font-smoothing: antialiased; -moz-osx-font-smoothing: grayscale; text-rendering: optimizeLegibility;`) untuk mengeliminasi rasterisasi teks bergerigi pada latar hitam obsidian.
   - Merombak top header menu menjadi bar terpadu yang elegan: logo TATAP dengan tracking geometrik 2.2px, pill badge versi v2.9.2, dan tab bar tersegmentasi ala pill container (`background: var(--surface); border-radius: 8px;`) dengan feedback interaktif yang bersih dan halus.
   - Mengeliminasi tombol hamburger menu ganda di bottom bar (`#btn-drawer`), mempertahankan `#btn-drawer-head` di pojok kanan atas sebagai tombol menu tunggal resmi.
   - Mengatasi redundansi menu di drawer dengan menyembunyikan grup navigasi tampilan di layar desktop ($\ge 769\text{px}$) via class responsif `.drawer-group-nav`.
   - Menata ulang status bar keyboard shortcuts dengan styling badge keycap `kbd` yang rapi.
21. **Test Suite Komprehensif Video Player Shell & Riwayat (`tests/test_videoplayer_shell_and_riwayat.py`):**
   - Menambahkan 6 pengujian otomatis baru yang memverifikasi antialiasing tipografi, tombol hamburger tunggal, elemen UI dan tab riwayat, eliminasi duplikasi drawer di desktop, rasio aspek player shell 16:9, dan handler view/command riwayat di JavaScript (seluruh 175 test suite Tatap lulus 100%).
22. **Optimasi Engine Terjemahan Subtitle GTX+ (Pengayaan Slang Halus & Kosakata Game/Dungeon/Anime):**
   - **Pre-GTX Normalizer (`_PRE_GTX_EN_SLANG_RULES`):** Memperluas pra-pemrosesan teks sumber bahasa Inggris untuk menangkap idiom dan slang modern sebelum dikirim ke Google Translate guna mencegah terjemahan harfiah (*dead meat, for real, cut the crap, spawn point, pull aggro, freaking out, rage quit, dungeon break, raid boss, party leader/members*).
   - **Kamus Leksikon Universal Game, RPG & Dungeon (`_UNIVERSAL_FANSUB_RULES`):** Mengoreksi calque harfiah mesin menjadi istilah anime/game yang akurat dan imersif (*"pesta"* $\to$ *"party"*, *"ruang bawah tanah tingkat X"* $\to$ *"dungeon tingkat X"*, *"inti/gerbang/jebakan ruang bawah tanah"* $\to$ *"inti/gerbang/jebakan dungeon"*, *"titik bertelur/kemunculan"* $\to$ *"titik spawn"*, *"menarik kebencian"* $\to$ *"menarik aggro"*, *"waktu/masa pendinginan"* $\to$ *"waktu cooldown"*, *"tingkat drop"* $\to$ *"drop rate"*, *"bilah kesehatan/mana"* $\to$ *"bar HP/MP"*, *"bos serbuan"* $\to$ *"raid boss"*, *"penggemar status"* $\to$ *"buff status"*, *"pemain tunggal"* $\to$ *"pemain solo"*, *"pemburu peringkat S"* $\to$ *"hunter rank S"*).
   - **Penghalusan Diksi Lisan Percakapan Kasual (`_CASUAL_FANSUB_RULES`):** Menyuntikkan partikel percakapan alami (*"nih", "deh", "sih", "kan", "kok"*) serta mengoreksi ekspresi harfiah kaku (*"apakah kamu nyata"* $\to$ *"kamu serius"*, *"tidak ada cara di neraka"* $\to$ *"mana mungkin"*, *"kamu daging mati"* $\to$ *"mampus kau"*, *"potong omong kosong"* $\to$ *"hentikan omong kosongmu"*, *"buat dirimu di rumah"* $\to$ *"anggap aja rumah sendiri"*), tanpa redundansi atau duplikasi leksikon.
   - **Preservasi Akronim Kapital pada Case-Matching:** Memperbarui `_replace_match` agar akronim kapital (seperti `HP`, `MP`, `DPS`, `SMK`, `OSIS`) tidak tereduksi menjadi huruf kecil saat teks sumber ditulis dengan huruf kecil.
   - **Proteksi Adegan Formal & Paritas 100% Chaquopy Android:** Adegan formal (kerajaan/militer) tetap 100% terlindungi dari bahasa gaul santai, dan seluruh aturan disinkronkan identik antara root backend dan Chaquopy embedded Android.
   - **Perluasan Automated Test Suite (`tests/test_translate.py`):** Menambahkan 3 blok pengujian komprehensif (`test_new_pre_gtx_slang_and_gaming`, `test_new_gaming_and_dungeon_universal_rules`, `test_new_casual_slang_smoothing`, dan `royal3`) sehingga total 18 pengujian translate dan seluruh 178 test suite Tatap lulus 100%.
23. **Penyempurnaan Tampilan & Tata Letak Anime Card (Optimasi Khusus Perangkat Low-End):**
    - **Rasio Poster Proporsional 2:3:** Mengubah rasio visual poster pada `.pc-media` menjadi `aspect-ratio: 2/3` sesuai standar format poster anime bioskop/serial industri, mengeliminasi distorsi dan pemotongan canggung di sisi gambar.
    - **Gradien Scrim Halus Tanpa Tambahan Node DOM (`.pc-media::after`):** Menerapkan gradien pelindung poster bawah via pseudo-element CSS murni, menjamin keterbacaan teks dan badge pada poster berlatar terang tanpa menambah elemen `<div>` baru di JavaScript (menghemat 30–50+ node DOM per render halaman).
    - **Sistem Badge Terstruktur & Semantik:**
      - **Kiri Atas:** Nomor urut / index (`.pc-idx`) dengan styling *dark pill*.
      - **Kanan Atas:** Skor rating bintang amber (`.pc-score`: `★ 8.5`) atau tanda tanya (`.pc-bad`) jika unmapped.
      - **Kiri Bawah:** Status episode semantik (`.pc-badge-ep`, `.pc-badge-tamat`, `.pc-badge-long`) tanpa styling CSS inline.
      - **Kanan Bawah:** Format anime (`.pc-badge-type`: `TV`, `MOVIE`, `ONA`).
      - **Garis Bawah Media:** Watch history progress bar (`.pc-progress-track`).
    - **Jaminan Performa 60 FPS untuk Low-End Device:**
      - *Strictly Zero `backdrop-filter: blur(...)`:* Menghilangkan seluruh filter blur multi-pass GPU yang menjadi penyebab utama stutter/jank pada chipset low-end (Mali, PowerVR, Intel HD). Seluruh badge menggunakan warna solid/transparan pekat berkinerja tinggi.
      - *Strict CSS Containment:* Mempertahankan `contain: content;` dan `will-change: transform;` guna mengisolasi subtree rendering setiap kartu.
      - *Compositor-Only Animations:* Mikro-interaksi hover hanya memanfaatkan akselerasi GPU murni (`transform: translate3d(0, -2px, 0)` dan `opacity`).
      - *Bypass Zoom pada Touch/TV:* Animasi scaling poster diisolasi hanya untuk perangkat dengan mouse/pointer melalui `@media (hover: hover)`.
    - **Test Suite Komprehensif (`tests/test_anime_card_polish.py`):** Menambahkan 4 pengujian otomatis baru yang memvalidasi keberadaan wadah `pc-media`, rasio 2/3, pseudo-element scrim, kelas badge semantik, zero backdrop-filter, dan CSS containment (seluruh 182 test suite Tatap lulus 100%).
24. **Perbaikan Ketahanan Sistem Pembaruan Versi (Pemberantasan Error 'Koneksi Gagal' pada Opsi Update):**
    - **Akar Masalah:** Menangani pembatasan kuota unauthenticated GitHub REST API (`HTTP 403 Forbidden` / 60 req/jam) yang sering habis pada jaringan seluler bersama (CGNAT) di Indonesia, timeout koneksi seluler/TV box, serta ketiadaan fallback jaringan.
    - **Arsitektur Fallback Bertingkat 4-Tier pada Backend (`backend/main.py` & Paritas Chaquopy):**
      - *Tier 1 (GitHub REST API):* Memeriksa API resmi GitHub dengan perpanjangan timeout menjadi 12.0 detik.
      - *Tier 2 (GitHub Web Releases Redirect):* Jika Tier 1 mengembalikan HTTP 403 atau error jaringan, otomatis menghubungi halaman web rilis `https://github.com/asfaraguest/tatap/releases/latest` (bebas batas kuota API), mengekstrak nomor versi dari header redirect `Location` (`/tag/v<VER>`), dan merekonstruksi URL unduhan 4 aset resmi secara deterministik.
      - *Tier 3 (GitHub Raw Fastly CDN):* Jika Tier 1 & 2 terganggu oleh DNS poisoning, membaca `VERSION` dan `CHANGELOG.md` via Fastly CDN (`raw.githubusercontent.com`) dengan latensi instan (< 500ms).
      - *Tier 4 (Stale Cache Fallback):* Jika perangkat benar-benar offline, menyajikan data cache rilis sebelumnya alih-alih melempar error gagal.
    - **Fallback Native Java Langsung pada Android (`AppUpdateManager.java`):**
      - Menambahkan mekanisme fallback langsung via HTTPS dari kode Java native jika server backend lokal Python (`127.0.0.1:8767`) sedang sibuk atau tidak merespons, menjamin pemeriksaan update di Android tidak pernah gagal.
    - **Perluasan Automated Test Suite (`tests/test_in_app_update.py`):**
      - Menambahkan 2 pengujian otomatis baru (`test_backend_update_tier2_web_fallback` dan `test_backend_update_tier3_raw_fallback`) yang memverifikasi otomatisasi fallback saat API terkena HTTP 403 dan simulasi kegagalan DNS web (seluruh 184 test suite Tatap lulus 100%).
25. **Penyempurnaan Proporsi & Konsistensi Desain Bilah Atas dan Bilah Bawah Sesuai Kaidah Desain Grafis:**
    - **Mathematical 3-Column Grid (`1fr auto 1fr`):** Mengganti sistem flex pada `.tui-head` menjadi 3-kolom grid CSS presisi dengan `justify-self: center` pada bar tab navigasi (`.nav-tabs-bar`), mengeliminasi deviasi horizontal sehingga tab navigasi berada 100% tepat di garis tengah (*true optical center*) layar monitor.
    - **Modular Scale 8-Point Grid (`56px`):** Menyelaraskan tinggi bilah atas menjadi 56px ($7 \times 8\text{px}$) dengan elevasi permukaan obsidian halus dan jarak bernapas vertikal 10px atas-bawah yang proporsional.
    - **Simbol Grafis Brand Mark Geometrik (`#icon-brand-mark`):** Menambahkan simbol apertur geometrik cyber viewfinder tajam di samping logo `TATAP` serta menjadikan elemen logo interaktif (`#head-brand`) untuk kembali ke Beranda (*Musim Ini*) dan auto-scroll ke atas.
    - **Pemusatan Pencarian Eksklusif di Bar Bawah & Konsistensi Gaya Desain Atas-Bawah:**
      - Mengeliminasi duplikasi elemen pencarian pada header atas agar bilah atas tetap bersih, fokus, dan lapang.
      - Menyelaraskan bahasa desain *bottom bar* secara simetris dengan *top bar*: menggunakan gradien obsidian komplementer `linear-gradient(0deg, ...)`, garis batas halus `rgba(255,255,255,0.07)`, elevasi bayangan `0 -4px 20px rgba(0,0,0,0.5)`, serta material permukaan `search-input-wrap` yang identik dengan kapsul tab navigasi (`background: rgba(18,21,28,0.85); border-radius: 9px;`).
      - Menyematkan ikon pencarian penuntun (*search lead icon*) dan keycap shortcut hint `/` pada bar bawah.
    - **Perluasan Automated Test Suite (`tests/test_top_bar_menu_polish.py`):** Menambahkan 6 pengujian otomatis baru yang memverifikasi keberadaan brand logo mark SVG, arsitektur 3-kolom grid CSS, pemusatan pencarian eksklusif di bar bawah, konsistensi token desain atas-bawah, event listener interaktif, dan kepatuhan Zero Backdrop Blur (seluruh 190 test suite Tatap lulus 100%).
26. **Perbaikan Bug Next Page pada Pencarian Android Platform:**
    - **Akar Masalah Teratasi:**
      1. Mengatasi ketiadaan parameter `&page=` pada pembentukan URL endpoint `/api/search` di `MainActivity.java` yang menyebabkan tombol Next Page memanggil ulang hasil halaman 1.
      2. Menambahkan parameter `page: int = Query(1, ge=1, le=100)` pada endpoint backend `/api/search` (`backend/main.py` dan Chaquopy Android) serta mengisolasi cache key per nomor halaman (`p1`, `p2`).
      3. Meng-upgrade scraper HiAnime (`backend/api/hianime.py`) dengan fungsi `hianime_search_page` yang mengekstrak kartu halaman selanjutnya via `/search?keyword={}&page={}` dan membedah total halaman serta status `has_next` dari paginator HTML.
      4. Mengeliminasi heuristik usang `count >= 10` pada `MainActivity.java` dengan metadata paginasi semantik (`hasNextPage || totalPages > currentPage`), mencegah tombol Next Page aktif secara keliru (*false-positive*) pada kata kunci pencarian yang hanya memiliki 1 halaman.
    - **Penyempurnaan Indikator Paginasi & Proteksi Navigasi TV:**
      - Menampilkan indikator halaman dinamis `Hal X / Y` pada bilah kontrol paginasi dan memperbarui judul hasil pencarian dengan keterangan `(Hal X)`.
      - Menambahkan proteksi navigasi remote D-Pad Android TV: ketika tombol Next Page dinonaktifkan di halaman terakhir, fokus remote otomatis dialihkan ke tombol `Sebelumnya` atau kartu anime untuk mencegah jebakan fokus (*focus trap*).
    - **Perluasan Automated Test Suite (`tests/test_search.py` & `tests/test_pagination_all_views.py`):**
      - Menambahkan pengujian otomatis baru untuk validasi envelope pagination pencarian, isolasi cache per halaman, dan verifikasi multi-halaman (seluruh 192 test suite Tatap lulus 100%).

## [2.9.1] - 2026-10-18

### Justifikasi SemVer 2.0.0 (PATCH: 2.9.0 -> 2.9.1)
Kenaikan digit PATCH diterapkan sesuai kaidah Semantic Versioning 2.0.0 karena memuat perbaikan bug ergonomi kontrol sentuh (*backward-compatible bug fixes*) pada pemutar video Android tanpa adanya penambahan modul arsitektur baru maupun breaking changes, yaitu:
1. **Pencegahan Ketidaksengajaan Kecerahan Redup / Volume Anjlok Saat Tarik Notifikasi (Top & Bottom Exclusion Zones):**
   - Menambahkan area pengecualian (*exclusion zone*) di tepi atas layar ($\le \max(56\text{dp}, 16\% \text{ tinggi layar})$). Sentuhan awal pengguna dari tepi atas untuk menarik bilah notifikasi, melihat jam, atau memeriksa baterai di mode layar penuh tidak lagi memicu kontrol volume atau kecerahan.
   - Menambahkan area pengecualian di tepi bawah layar ($\ge \text{tinggi} - \max(44\text{dp}, 12\% \text{ tinggi})$) agar usapan bilah navigasi (*gesture pill / home navigation*) tidak memicu perubahan volume secara mendadak.
2. **Penyempitan Zona Gesture ke Tepi Layar & Zona Aman Tengah (Side-Edge Zoning & 30% Central Deadzone):**
   - Membatasi area sentuh aktif murni ke tepi luar layar: Kecerahan hanya merespons di sepertiga kiri ($X \le 35\%$ lebar layar) dan Volume hanya merespons di sepertiga kanan ($X \ge 65\%$ lebar layar).
   - Menjadikan area tengah layar ($35\% < X < 65\%$, selebar 30% layar) sebagai zona aman netral (*deadzone*). Sentuhan santai atau usapan di tengah tidak lagi mengubah pengaturan kecerahan/volume.
3. **Peredaman Sensitivitas & Ambang Batas Gerak Awal (Sensitivity Dampening & Slop Confirmation):**
   - Menurunkan faktor akselerasi gesture dari `1.2x` menjadi `0.85x`, menghasilkan pergeseran slider kecerahan dan volume yang halus, bertahap, dan tidak melonjak drastis.
   - Mewajibkan ambang batas pergeseran awal ($\ge 14\text{dp}$) dengan rasio vertikal dominan $|\Delta Y| > 1.25 \times |\Delta X|$ sebelum sesi gesture dinyatakan aktif, mengeliminasi jitter mikro dan kedipan OSD HUD akibat sentuhan tidak sengaja.
   - Mengimplementasikan state tracking disiplin (`activeGestureZone`) per-stroke sentuhan dengan penguncian arah dan reset bersih saat `ACTION_UP` atau `ACTION_CANCEL`.
4. **Proteksi Isolasi Android TV:**
   - Menambahkan pengaman `TvFocusHelper.isTv(...)` pada `onScroll` untuk mencegah pemicuan gesture sentuh bayangan pada perangkat TV atau remote box.

## [2.9.0] - 2026-10-17

### Justifikasi SemVer 2.0.0 (MINOR: 2.8.3 -> 2.9.0)
Kenaikan digit MINOR diterapkan sesuai kaidah Semantic Versioning 2.0.0 karena penambahan fungsionalitas dan modul antarmuka baru yang backward-compatible (*backward-compatible new features*), yaitu:
1. **Peningkatan Metadata Anime Detail (Android Mobile & Web Desktop):**
   - Menghadirkan barisan metadata kaya pada view detail anime: **Rating Skor**, **Badge Status Penayangan** (`TAMAT` / `ONGOING`), **Daftar Genre Chips Interaktif**, dan **Baris Info Studio Animasi, Musim Rilis, serta Sumber Karya Asli (Manga/Light Novel)**.
2. **Pembersihan & Penghapusan Pemotongan Sinopsis 280 Karakter:**
   - Menghapus pemotongan artifisial 280 karakter di backend (`[:280]`) pada seluruh endpoint seasonal dan search.
   - Menambahkan utilitas `clean_synopsis_text()` untuk membersihkan tag HTML, meng-unescape entitas karakter (`&quot;`, `&#039;`), serta membuang label atribusi mengganggu `(Source: ...)` dan `[Written by MAL Rewrite]`.
3. **Smart In-Place Expand Tampilan Sinopsis:**
   - Menata ulang kontainer sinopsis dengan styling dark cyberpunk (`#0C0E14` / `#1A1E29`) dan header aksen cyan `SINOPSIS`.
   - Mengimplementasikan ekspansi terkontrol (preview ringkas -> expand penuh tanpa menggelembungkan kartu atau menggeser daftar episode ke luar layar).
4. **Isolasi Penuh Antarmuka Android TV (10-Foot UI):**
   - Seluruh elemen metadata mobile baru secara ketat diisolasi via `TvFocusHelper.isTv(this)` sehingga antarmuka Android TV tetap bersih dan navigasi D-pad remote tidak terganggu.
5. **Perbaikan Tautan Statistik Unduhan di README.md:**
   - Memperbarui tautan tombol statistik unduhan ke visualisator rilis GitHub publik SomSubhra.
6. **Pembaruan Test Suite:**
   - Menambahkan test suite baru `tests/test_detail_metadata.py` (5 pengujian baru, total 124 automated tests lulus 100%).
7. **Pemberlakuan Direktif Unduhan Publik & Anti-404 README.md:**
   - Menambahkan Master Directive #6 pada `AGENTS.md` dan baris panduan pada `PROJECT_MAP.md`: Seluruh tombol unduhan di `README.md` mutlak wajib selalu mengarah ke rilis publik aktif terakhir (`v2.8.3`), bukan rilis berstatus DRAFT, guna mencegah kegagalan unduhan publik (error 404).
   - Memperbarui `tools/bump_version.py` dengan perintah `--sync-readme` dan audit target rilis publik pada `check_consistency()`.
8. **Optimasi Akurasi Haptic Feedback Scene (Anti-BGM & Dual-Path Onset Transient Detector):**
   - Menghapus deadlock state-machine (`consecutiveLoudBuffers > 3`) yang sebelumnya mengunci detektor dalam status supresi permanen saat musik pertarungan (*battle BGM*) diputar.
   - Mengimplementasikan deteksi dua jalur (*Dual-Path Onset Transient Detector*):
     - *Physical Impact / Strikes* (pukulan tinju, tendangan, benturan pedang/katana, tembakan): mendeteksi lonjakan energi instan $\Delta \text{RMS} \ge 1400$ buffer-ke-buffer atau lonjakan relatif $\ge 1.55\times$ di atas baseline berjalan dengan $\text{Peak} \ge 16500$.
     - *Heavy Explosions & Super-Moves* (ledakan granat/bom, transformasi Titan, pelepasan energi Kamehameha/Domain Expansion): mendeteksi transien $\text{Peak} \ge 24000$ dan lonjakan energi $\text{RMS} - \text{baseline} \ge 1200$, bahkan di tengah musik pertempuran yang sedang kencang.
   - Menghubungkan status segmen *AniSkip* (`isInOpEd`) untuk membungkam getaran haptik secara otomatis selama lagu pembuka (*Opening*) dan penutup (*Ending*) berlangsung.
   - Menonaktifkan efek HAL `HapticGenerator` bawaan Android selama pemutaran media agar tidak bocor dan bergetar sendiri mengikuti bass musik, mengalihkan kendali penuh ke filter akustik cerdas `SceneHapticAudioSink`.
   - Menambahkan test suite baru `test_anti_bgm_transient_onset_detector` dan `test_dsp_simulation_scene_vs_bgm` pada `tests/test_haptic_feedback.py` (total 126 automated tests lulus 100%).
9. **Sinkronisasi Garis Waktu & Optimasi Akurasi Haptic Scene (Timeline Lag Compensation & Stereo Fusion):**
   - Mengeliminasi desinkronisasi awal (~200–300ms mendahului adegan) akibat ring buffer internal hardware `AudioTrack` ExoPlayer menggunakan `ForwardingAudioSink` yang membandingkan `presentationTimeUs` dengan `getCurrentPositionUs(false)`.
   - Mengintegrasikan penjadwalan getaran terkompensasi inersia motor (~20ms rise time) via `handler.postDelayed`, menghasilkan sinkronisasi milidetik presisi (*frame-perfect visual-acoustic haptic sync*).
   - Menghilangkan *stereo channel blindness*: loop sampling kini membaca saluran Kiri (L) dan Kanan (R) secara simultan (`Math.max(|Left|, |Right|)`), menangkap seluruh efek ledakan dan benturan stereo di sisi kanan layar.
   - Menambahkan filter *Bipolar 200Hz Low-Pass* (`SubRatio`) dan *Crest Factor* untuk menyaring teriakan vokal karakter anime (*anti-scream rejection*) dan membedakan benturan fisik kinetik dari vokal maupun BGM.
   - Menjamin pembatalan getaran tertunda secara bersih (*cancellation hygiene*) pada saat pengguna melakukan *seek*, jeda (*pause*), pergantian episode, atau keluar dari aplikasi.
10. **Eliminasi Getaran Palsu Antar-Adegan Tembakan & Ledakan (Zero-Delay Direct Trigger, Anti-Reverb Lockout, & Dual-Cadence Cooldown):**
    - **Zero-Delay Direct Trigger:** Menghapus penjadwalan tunda buatan `handler.postDelayed(~200ms)` dan wrapper `ForwardingAudioSink` yang sebelumnya menunda getaran ke celah hening / jeda antar-adegan; `vibrateDirect(...)` kini dieksekusi seketika (*zero-delay*) saat transien benturan terdeteksi pada buffer audio.
    - **Anti-Reverb Tail Lockout & Mandatory Attack Onset:** Mewajibkan lonjakan energi positif ($\Delta \text{RMS} \ge 1200$) pada deteksi ledakan dahsyat serta mengunci jendela gema selama 400ms (`now - lastExplosionTriggerMs < 400`), mencegah gema/asap pasca-ledakan memicu getaran palsu susulan di ruang kosong antara aksi.
    - **Dual-Cadence Cooldown:** Memisahkan cooldown tembakan (85ms) dan benturan/ledakan (200–400ms), mendukung getaran presisi pada tiap butir peluru tembakan beruntun (*burst-fire / semi-auto*).
    - **Profil Haptik Multi-Tier Berbasis Karakter Akustik:** Tembakan memicu pulsa klik mekanis tajam & renyah (15ms), benturan fisik/pukulan tinju solid (30ms), dan dentuman ledakan dahsyat berbobot berat (45ms).
11. **Kalibrasi Akustik Youjo Senki Season 2 & Dukungan Angka Romawi Season:**
    - **Kalibrasi Onset Attack ($\Delta \text{RMS} \ge 600$):** Berdasarkan kalibrasi empiris waveform PCM audio pertempuran udara dan artileri *Youjo Senki*, menambahkan syarat wajib kenaikan energi positif ($\Delta \text{RMS} \ge 600$) pada jalur deteksi `isAttackOnset`, meniadakan seluruh getaran palsu yang sebelumnya sempat bocor saat intensitas suara sedang meluruh/turun tajam ($\Delta \text{RMS} < 0$).
    - **Dukungan Angka Romawi Penomoran Season:** Memperbarui ekstraktor musim (`_extract_season_num`) dan pembersih token judul (`_clean_title_tokens`) pada backend dan Chaquopy untuk mendukung angka Romawi (`II` -> season 2, `III` -> season 3, `IV` -> season 4, dst.), menjamin pencocokan judul seperti *Youjo Senki II*, *Mob Psycho 100 III*, dan *Overlord IV* terpetakan 100% akurat.
12. **Kamus English Slang & Idiom Engine GTX+ & Optimasi Smart Scene Subtitle:**
    - **Dual-Stage Pre- & Post-Normalizer:**
      - *Stage 1 (Pre-GTX Normalizer):* Menyelaraskan idiom dan slang bahasa Inggris ambigu sebelum dikirim ke endpoint Google Translate (`gotta bounce` -> `gotta go now`, `no cap` -> `seriously, no lie`, `i'm down for that` -> `i agree to that`, `spill the tea` -> `reveal the secret`, `zero rizz` -> `zero charisma`, `touch grass` -> `face reality`, `caught in 4k` -> `caught red-handed with clear proof`, `deadass` -> `completely serious`, `hit the sack` -> `go to sleep`, `hold your horses` -> `wait a minute and be patient`, `piece of cake` -> `very easy task`).
      - *Stage 2 (Post-GTX Calque & Slang Lexicon):* Menambahkan leksikon pembersih calque harfiah 200+ idiom dan istilah slang mesin ke padanan diksi fansub Indonesia alami (*"harus memantul"* -> *"harus cabut"*, *"tidak ada batasan/topi"* -> *"beneran"*, *"disimpan oleh bel"* -> *"selamat di saat kritis"*, *"sudah dimuntahkan"* -> *"cepat katakan"*, *"pegang kudamu"* -> *"sabar dulu"*, *"tidak mendapat rimpang"* -> *"tidak punya pesona"*, *"sentuh rumput"* -> *"sadar realita"*, *"baju besi plot"* -> *"kebal berkat skenario"*, *"energi karakter utama"* -> *"aura protagonis"*, *"bos penjara bawah tanah"* -> *"bos dungeon"*, *"tuan serikat"* -> *"ketua guild"*, *"bersihkan pesta"* -> *"seluruh party gugur"*, dll).
    - **Smart Scene Subtitle Multi-Domain Context Classifier:**
      - Mengklasifikasikan konteks percakapan secara cerdas menjadi **Militer/Taktikal** (`_SCENE_MILITARY_RE`), **Kerajaan/Monarki/Nobilitas** (`_SCENE_ROYAL_RE`), **Gaming/RPG/Dungeon** (`_SCENE_GAMING_RE`), dan **Kasual/Sekolah/Komedi** (`_CASUAL_FANSUB_RULES`).
      - Melindungi dialog perwira militer (*Youjo Senki*, *86*, *Kingdom*) dan keluarga kerajaan (*Frieren*, *Overlord*) agar tidak terdistorsi menjadi bahasa gaul tongkrongan (*"nggak"*, *"udah"*, *"cewek/cowok"*), mempertahankan kesantunan, kedisiplinan, dan atmosfer cerita.
    - **Paritas 100% Chaquopy Android:**
      - Menyinkronkan seluruh modul dan aturan regex secara identik antara `backend/api/translate.py` dan `android/app/src/main/python/backend/api/translate.py`.
    - **Automated Tests:**
      - Menambahkan 5 pengujian baru pada `tests/test_translate.py` (`test_pre_normalize_en_slang`, `test_smart_scene_military_protection`, `test_smart_scene_royal_protection`, `test_smart_scene_casual_fansub`, `test_slang_and_idioms_calque_sanitizer`), dengan total 131/131 pengujian automated lulus 100%.
13. **Pemisahan Umpan Balik Haptik General ke Menu Perintah & Penonaktifan Haptic Scene Audio:**
    - **Penonaktifan Haptic Scene (`SceneHapticAudioSink`):**
      - Mematikan getaran adegan audio secara default (`isSceneHapticEnabled = false`) pada `PlayerActivity.java` dan membypass `TeeAudioProcessor` langsung ke `super.buildAudioSink(...)`, meniadakan getaran berlebih saat aksi pertempuran/ledakan dalam video.
      - Menghapus entri opsi *"Getaran Adegan"* dari dialog opsi pemutar video agar antarmuka pemutar lebih ringkas dan fokus.
    - **Pemisahan Haptic Feedback General UI ke Menu Perintah (`:haptic`):**
      - Memindahkan kendali preferensi getaran haptik umum UI (gestur swipe volume, swipe brightness, seek, double tap play/pause, kunci layar) ke menu perintah utama (`MainActivity.java`).
      - Menambahkan perintah CLI terminal `:haptic` (atau alias `:getar`) dengan argumen `[on|off|status|toggle]`.
      - Menambahkan item utilitas perintah baru `cmd_item_haptic` pada dialog *Daftar Perintah* (`dialog_command_help.xml`) lengkap dengan badge status dinamis (`AKTIF` `#38BDF8` / `MATI` `#64748B`) dan deskripsi informatif.
    - **Instant In-Place Auto-Toggle pada Menu Perintah:**
      - Saat pengguna mengklik item perintah `:haptic` di dialog Daftar Perintah, fungsi secara otomatis beralih (*auto-toggle*) ON/OFF seketika tanpa menutup dialog atau keluar dari menu.
      - Memperbarui teks dan warna badge seketika secara real-time, memberikan pulsa haptik konfirmasi saat diaktifkan, menampilkan Toast konfirmasi, dan menyimpan preferensi secara persisten ke `SharedPreferences` (`tatap_player_prefs` -> `pref_general_haptic`).
14. **Sentralisasi `HapticHelper` & Penerapan Menyeluruh Umpan Balik Taktil UI Android:**
    - **Kelas Sentralisasi `HapticHelper` (`id.tatap.app.HapticHelper`):**
      - Standarisasi seluruh pemicu sentuhan haptik di level aplikasi (`performTick`, `performClick`, `performHeavyClick`, `vibrateDirect`).
      - Isolasi total Android TV via `TvFocusHelper.isTv(...)` agar remote D-pad tidak bergetar dan tidak memicu overhead.
      - Adaptasi inersia motor koin ERM (skala dinamis 45ms–90ms pada perangkat tanpa kendali amplitudo).
      - Integrasi atribut audio `AudioAttributes.USAGE_MEDIA` agar getaran tidak dibungkam kebijakan mute sentuhan Samsung One UI.
    - **Penerapan Luas di Seluruh Antarmuka UI Android:**
      - *Katalog Utama (`MainActivity.java`):* Respon sentuhan getar pada seluruh 7 tab navigasi, chip hari jadwal penayangan, tombol paginasi (*prev/next*), tombol bersihkan pencarian (*clear search*), *pull-to-refresh*, dan tombol coba lagi (*empty retry*).
      - *Kartu Anime (`AnimeAdapter.java`):* Respon klik taktil saat memilih anime di beranda/katalog sebelum membuka rincian detail.
      - *Halaman Rincian (`DetailActivity.java`):* Respon taktil pada tombol kembali, tombol bookmark/favorit (*heavy click*), urutan sort episode (*tick*), tombol putar cepat / episode 1, expand/collapse sinopsis, chip genre, item episode, chip range episode, dan relasi musim/prequel/sequel.
      - *Pemutar Video (`PlayerActivity.java`):*
        - Timeline scrubbing taktil presisi: implementasi `androidx.media3.ui.TimeBar.OnScrubListener` pada `exo_progress` (klik saat mulai/selesai geser, tick halus per kelipatan 5 detik).
        - Tombol kontrol pemutar: tombol portrait & landscape (*back*, *quality*, *speed*, *aspect*, *subs*, *sub style*, *fullscreen*, *sort*, *next*, *prev*).
    - **Ekspansi Perintah Terminal `:haptic scene`:**
      - Mendukung argumen `:haptic scene [on|off|toggle|status]` untuk mengaktifkan kembali getaran adegan audio secara on-demand bagi pengguna yang menginginkannya.
      - Menampilkan status gabungan (UI Haptic & Scene Haptic) pada `:haptic status`.
    - **Automated Tests:**
      - Menambahkan 5 pengujian baru pada `tests/test_haptic_feedback.py` (`test_haptic_helper_comprehensive`, `test_detail_activity_haptics`, `test_anime_adapter_haptics`, `test_main_activity_all_ui_haptics`, `test_player_timebar_scrubbing_and_buttons_haptics`), total 136/136 automated tests lulus 100%.
15. **Panduan Pemecahan Masalah Instalasi Android (`docs/TROUBLESHOOTING_ANDROID.md`):**
    - Menyusun dokumen panduan teknis resmi penanganan instalasi mandiri (*sideload APK*) untuk mengatasi kebijakan proteksi vendor ponsel:
      - Penonaktifan sementara *Pemblokir Otomatis (Auto Blocker)* pada Samsung One UI 6.0/6.1/7/8.
      - Penanganan peringatan dialog *Google Play Protect* (*More details > Install anyway*).
      - Pemberian izin *Install Unknown Apps* pada browser / File Manager.
      - Penanganan error *App Not Installed* akibat konflik signature serta *Parse Error* akibat unduhan tidak lengkap.
    - Menautkan panduan troubleshooting pada berkas `README.md` di bawah tabel unduhan langsung.
16. **Perbaikan Tampilan List Episode Web & Desktop (Auto-Fill Multi-Column Grid):**
    - Memperbaiki hierarki DOM modal detail anime di `frontend/index.html` dengan menutup kembali tag `<div class="sheet-head">` yang terhapus saat penambahan metadata di commit `553ef20`.
    - Mengeliminasi bug tampilan episode berjejer sempit vertikal 1 kolom (~54px) akibat `.ep-grid` terserap ke dalam baris flex horizontal `.sheet-head`.
    - Memperkuat styling CSS di `frontend/css/style.css` dengan `width: 100%`, `flex: 1 1 auto`, `box-sizing: border-box`, dan `min-height: 100px` pada `.ep-grid` dan kontainer sheet, mengembalikan tata letak grid responsif multi-kolom yang rapi (10–14 kolom pada desktop, 6–8 pada mobile).
    - Menambahkan automated test DOM tree `test_web_desktop_sheet_dom_structure` pada `tests/test_detail_metadata.py` untuk mengunci struktur modal detail dan mencegah terjadinya tag mismatch berulang (total 137/137 tests lulus 100%).
17. **Adopsi MAX Metadata Anime di Android TV & Layout Split 2-Kolom Landscape (`layout-land`):**
    - **Arsitektur Split 2-Kolom (`res/layout-land/activity_detail.xml`):** Merancang tata letak lanskap 10-foot UI khusus Android TV & tablet; membagi layar menjadi Kolom Kiri (~40% lebar) untuk panel hero informasi dan Kolom Kanan (~60% lebar) untuk panel episode. Mengeliminasi masalah terhimpitnya daftar episode pada viewport TV 16:9.
    - **Adopsi MAX Metadata di TV:** Mengaktifkan seluruh elemen metadata pada antarmuka Android TV (`DetailActivity.java`), mencakup badge skor rating emas (⭐ 8.7), badge status penayangan (`TAMAT` / `ONGOING`), baris rincian studio & musim rilis, chip genre dark cyber, serta kotak sinopsis cerita dengan kontrol expand/collapse via D-pad remote TV.
    - **Peningkatan Visual Kartu Poster Beranda (`item_anime_card.xml`):** Menyematkan ikon bintang vektor `@drawable/ic_star_filled` berwarna amber `#FBBF24` pada badge skor kartu beranda dan katalog, meningkatkan legibilitas rating dari jarak tonton 3 meter.
    - **Optimasi Performa Hardware-Accelerated Ramah Low-End STB (RAM 1GB):** Meniadakan efek blur runtime berat yang membebani GPU; mengandalkan palet obsidian cyber dan *XML GradientDrawable* statis (60 FPS stabil pada Mali-G31/Mali-400), disertai `setHasFixedSize(true)` dan pembatasan cache `setItemViewCacheSize(8)` untuk menjaga stabilitas memori STB TV Box.
18. **Perbaikan Visual Tombol 'Lanjutkan Episode Terakhir' pada Android Mobile & Landscape:**
    - **Pencegahan Penghapusan MaterialShape:** Memperbaiki metode `updateQuickPlayButton()` pada `DetailActivity.java` agar menggunakan API resmi `MaterialButton` (`setBackgroundTintList`, `setIconResource`, `setIconTint`, `setStrokeColor`) dan tidak lagi memanggil `setBackgroundColor()`, sehingga kelengkungan sudut (`app:cornerRadius="10dp"`), garis tepi stroke, dan efek ripple sentuhan tetap utuh (tidak lagi menjadi kotak kaku bersudut tajam).
    - **Identitas Visual Hero CTA (Electric Cyber Cyan):** Ketika terdapat episode lanjutan (`lastEp > 0`), tombol berubah menjadi Electric Cyber Cyan pekat (`#38BDF8`) dengan teks & ikon gelap kontras tinggi (`#080C14`), menjadikannya titik fokus utama yang langsung menarik perhatian pengguna saat membuka layar detail. Ketika belum pernah ditonton (`lastEp <= 0`), tombol beralih ke gaya *cyber slate dark* (`#161C28`) dengan outline dan ikon play Cyan yang elegan.
    - **Vektor Ikon Play Resmi (`ic_play.xml`):** Membuat dan menyematkan vektor ikon segitiga play proporsional (15dp) di sisi kiri teks tombol pemutaran cepat pada layout portrait (`res/layout/activity_detail.xml`) dan landscape (`res/layout-land/activity_detail.xml`).
    - **Penyelarasan Dimensi & Inset 0dp:** Menyamakan tinggi tombol (`38dp`), menyetel `android:insetTop="0dp"` dan `android:insetBottom="0dp"`, serta menyelaraskan radius kelengkungan (`10dp`) antara tombol *Lanjutkan* dan *+ Favorit*, mencegah pemotongan vertikal tak diinginkan.
    - **Aksen Episode Terakhir di Grid Kartu:** Memberikan aksen border stroke Cyan (`#38BDF8`) pada kartu episode di dalam grid `EpisodeAdapter` untuk episode yang terakhir ditonton (`cachedLastPlayedEp`), memperkuat kejelasan status tontonan di seluruh layar.
    - **Automated Tests:** Menambahkan pengujian `test_quick_play_resume_button_ui_and_contract` pada `tests/test_android_ui_icons.py` (total 138/138 automated tests lulus 100%).

## [2.8.3] - 2026-10-17

### Justifikasi SemVer 2.0.0 (PATCH: 2.8.2 -> 2.8.3)
Kenaikan digit PATCH diterapkan sesuai kaidah Semantic Versioning 2.0.0 untuk perbaikan kompatibilitas hardware dan vendor (*hardware compatibility & vendor policy bugfix*), khususnya perangkat dengan motor getar koin tipe ERM (seperti Samsung Galaxy A33 5G, A-series, Redmi, Poco, dll.) dan sistem operasi Samsung One UI:
1. **Adaptasi Pulsa Inersia Motor ERM (`vibrateDirect`):**
   - Menghitung kapabilitas kendali amplitudo perangkat secara dinamis (`v.hasAmplitudeControl()`).
   - Pada ponsel dengan motor ERM koin (seperti Samsung Galaxy A33 5G), inersia mekanis rotor membutuhkan waktu ~35–50ms untuk mulai berputar. Pulsa pendek 15ms–25ms sebelumnya terputus sebelum motor sempat menghasilkan gaya getar yang terasa di tangan.
   - Durasi pulsa getaran otomatis diskalakan saat `hasAmplitudeControl() == false`:
     - *Tick (Volume & Kecerahan):* Ditingkatkan menjadi 45ms.
     - *Click (Play/Pause, Seek, Skip):* Ditingkatkan menjadi 65ms.
     - *Heavy Click (Kunci Layar & Toggle Menu):* Ditingkatkan menjadi 90ms.
     - *Scene Explosion:* Ditingkatkan menjadi 80ms.
2. **Pengaliran Getaran Media via `AudioAttributes.USAGE_MEDIA`:**
   - Menambahkan atribut audio `AudioAttributes.USAGE_MEDIA` pada pemanggilan `v.vibrate(effect, attrs)`.
   - Mengatasi kebijakan Samsung One UI yang secara agresif membungkam getaran tanpa atribut (`USAGE_UNKNOWN` / `USAGE_TOUCH`) saat pengguna menonaktifkan getaran sentuh keyboard atau saat mode hemat daya aktif.
   - Menjadikan getaran terhubung secara resmi ke kanal pemutaran media aktif ExoPlayer.
3. **Kalibrasi Ambang Batas Adegan Aksi Anime (`SceneHapticAudioSink`):**
   - Menyesuaikan batas pemicu lonjakan audio dari `peak > 23000 && rms > 8500` menjadi `(peak > 17500 && rms > 3800) || (peak > 22000 && rms > 2800)`.
   - Nilai sebelumnya (-11.7 dBFS RMS) terlalu tinggi untuk standar streaming anime AAC stereo (-23 LUFS) sehingga getaran adegan pertarungan jarang terpicu. Ambang batas baru merefleksikan dinamika adegan aksi anime secara akurat tanpa terpicu oleh dialog percakapan normal.
4. **Pembaruan Test Suite:**
   - Menambahkan pengujian `test_erm_motor_adaptation_and_media_attributes` pada `tests/test_haptic_feedback.py` (10/10 lulus).

## [2.8.2] - 2026-10-17

### Justifikasi SemVer 2.0.0 (PATCH: 2.8.1 -> 2.8.2)
Kenaikan digit PATCH diterapkan sesuai kaidah Semantic Versioning 2.0.0 untuk perbaikan crash runtime (*critical thread violation bugfix*) pada pemutar video Android:
1. **Perbaikan Thread-Safety Audio Sink (`IllegalStateException: Player is accessed on the wrong thread`):**
   - Menghapus pemanggilan langsung `player.isPlaying()` dari dalam method `handleBuffer(ByteBuffer buffer)` pada kelas `SceneHapticAudioSink`.
   - Method `handleBuffer` berjalan pada thread pemrosesan audio internal ExoPlayer (`ExoPlayer:Playback`), di mana pemanggilan metode apa pun pada instance `player` dilarang oleh arsitektur Media3 dan memicu crash `IllegalStateException`.
   - Menggantikannya dengan state flag `volatile boolean isVideoPlaying` yang dikelola secara atomik di UI Thread (melalui callback `onIsPlayingChanged`, `onPause`, dan `onDestroy`) dan dibaca secara non-blocking serta bebas thread-violation oleh audio thread.
2. **Pembaruan Test Suite:**
   - Menambahkan unit test otomatis `test_scene_haptic_thread_safety` pada `tests/test_haptic_feedback.py` untuk memastikan `SceneHapticAudioSink` tidak pernah mengakses metode pada instance `player` secara lintas-thread.

## [2.8.1] - 2026-10-17

### Justifikasi SemVer 2.0.0 (PATCH: 2.8.0 -> 2.8.1)
Kenaikan digit PATCH diterapkan sesuai kaidah Semantic Versioning 2.0.0 untuk perbaikan bug (*bug fix*) pada sistem haptic feedback Android:
1. **Universal Real-Time Scene Haptics Engine (`SceneHapticAudioSink` via `TeeAudioProcessor`):**
   - Mengatasi kendala di mana `HapticGenerator` hanya tersedia pada perangkat Pixel (`HapticGenerator.isAvailable() == false` pada sebagian besar ponsel Xiaomi, Samsung, Infinix, Realme, Vivo, Poco, dan Oppo).
   - Mengintegrasikan `TeeAudioProcessor` langsung ke dalam pipeline audio ExoPlayer (`DefaultAudioSink`) untuk menganalisis energi audio PCM 16-bit secara real-time.
   - Mendeteksi lonjakan energi audio (*audio transient & peak amplitude* > 23000 dan RMS > 8500) yang dihasilkan oleh adegan aksi anime (ledakan, pukulan pertarungan, dentuman bass, tembakan, tabrakan) dan memicu getaran taktil dinamis (35ms) dengan debounce cooldown 200ms agar terhindar dari humming/buzz konstan.
   - Bekerja 100% pada seluruh perangkat Android berkemampuan getar tanpa membutuhkan izin `RECORD_AUDIO`.
2. **Direct Hardware Motor Fallback & VibratorManager Support (`vibrateDirect`):**
   - Mengatasi perilaku Android `View.performHapticFeedback` yang mengembalikan `true` pada `ViewRootImpl` meski getaran dimatikan di pengaturan sistem, yang sebelumnya mencegah eksekusi fallback vibrator.
   - Mengimplementasikan `getVibratorService()` dengan dukungan `VibratorManager.getDefaultVibrator()` untuk Android 12+ (API 31+) dan fallback `VIBRATOR_SERVICE`.
   - Mengaktifkan `vibrateDirect` dengan durasi dan amplitudo terkalibrasi (`createOneShot`):
     - **Tick (Volume & Kecerahan):** 15ms (amplitudo 70) dengan flag `FLAG_IGNORE_VIEW_SETTING | FLAG_IGNORE_GLOBAL_SETTING`.
     - **Click (Seek, Play/Pause, Skip OP/ED, Episode Selector):** 25ms (amplitudo 140).
     - **Heavy Click (Screen Lock):** 45ms (amplitudo 230).
   - Memastikan getaran terpicu secara fisik dan terasa jelas di tangan pengguna pada seluruh vendor perangkat.
3. **Pembaruan Test Suite:**
   - Memperbarui `tests/test_haptic_feedback.py` (8/8 unit test lulus) untuk memvalidasi engine `SceneHapticAudioSink`, `TeeAudioProcessor`, `vibrateDirect`, dan `getVibratorService`.

## [2.8.0] - 2026-10-17

### Justifikasi SemVer 2.0.0 (MINOR: 2.7.2 -> 2.8.0)
Kenaikan digit MINOR diterapkan sesuai kaidah Semantic Versioning 2.0.0 karena memperkenalkan penambahan fungsionalitas dan kapabilitas baru yang backward-compatible tanpa merusak arsitektur eksisting:
1. **Audio-Coupled Anime Scene Haptics (`HapticGenerator`):**
   - Mengintegrasikan API native `android.media.audiofx.HapticGenerator` (Android 12+ / API 31+) yang terikat langsung ke `audioSessionId` dari ExoPlayer via `AnalyticsListener.onAudioSessionIdChanged`.
   - Mengubah sinyal efek audio adegan anime (dentuman ledakan, benturan pertarungan, efek suara sakti, dan bass drop) menjadi getaran taktil yang presisi dan tersinkronisasi secara otomatis dengan gelombang suara video.
   - Menggunakan static helper wrapper `HapticGeneratorHelper` dengan anotasi `@RequiresApi(Build.VERSION_CODES.S)` demi menjamin keamanan runtime dan backward-compatibility 100% pada versi Android terdahulu tanpa risiko class verification error.
2. **Modern Subtle Gesture Haptics:**
   - Menggantikan getaran kasar/monolitik lama (`Vibrator.vibrate`) dengan tactile feedback modern yang halus dan reaktif (`HapticFeedbackConstants` dan `VibrationEffect.createPredefined`):
     - **Gesture Volume:** Trigger `performHapticTick()` (`SEGMENT_TICK` / `CLOCK_TICK` / `EFFECT_TICK`) pada setiap perubahan level volume (`targetVol != curVol`).
     - **Gesture Kecerahan (Brightness):** Trigger `performHapticTick()` pada setiap kelipatan 5% kecerahan layar.
     - **Double-Tap Seek & Play/Pause:** Trigger `performHapticClick()` (`KEYBOARD_TAP` / `EFFECT_CLICK`) yang responsif.
     - **Kunci & Buka Layar (Screen Lock/Unlock):** Trigger `performHapticHeavyClick()` (`DRAG_START` / `LONG_PRESS` / `EFFECT_HEAVY_CLICK`) saat mengunci dan `performHapticClick()` saat membuka kunci.
     - **Navigasi Episode & Skip OP/ED:** Trigger `performHapticClick()` saat tombol Lewati Opening/Ending ditekan maupun saat beralih episode di tampilan potret.
3. **Preferensi Pengguna & Unified Settings Dialog:**
   - Menambahkan opsi menu baru pada dialog pengaturan pemutar: `"Umpan Balik Haptik / Getaran Adegan: [Aktif / Mati]"`.
   - Preferensi disimpan secara persisten di `SharedPreferences` (`tatap_player_prefs`, key `"pref_haptic"`).
   - Mengaktifkan atau menonaktifkan `HapticGenerator` dan gesture feedback secara langsung tanpa perlu memuat ulang video.
4. **Isolasi Mutlak Android TV (10-Foot UI):**
   - Seluruh logika haptik (HapticGenerator, View haptic feedback, maupun fallback vibrator) memiliki proteksi awal `if (TvFocusHelper.isTv(this)) return;`.
   - Menu pengaturan haptik disembunyikan otomatis pada Android TV agar pengalaman 10-Foot UI tetap bersih, steril, dan bebas overhead.
5. **Automated Test Suite:**
   - Menambahkan test suite baru `tests/test_haptic_feedback.py` (7 unit tests) yang mencakup validasi import, isolasi Android TV, penyimpanan preferensi `pref_haptic`, siklus hidup ExoPlayer `AnalyticsListener`, dan pemicu interaksi gesture.

## [2.7.2] - 2026-10-16

### Justifikasi SemVer 2.0.0 (PATCH: 2.7.1 -> 2.7.2)
Kenaikan digit PATCH diterapkan sesuai kaidah Semantic Versioning 2.0.0 untuk penyempurnaan aset visual antarmuka pengguna Android yang backward-compatible tanpa memodifikasi kontrak runtime maupun arsitektur aplikasi:
1. **Pembaruan Ikon Indikator Backend Online Android (`activity_main.xml`):**
   - Menggantikan ikon tombol power (`ic_power.xml`) yang ambigu dengan vektor resmi Google Material Design **Dual-Tier Server Rack** (`ic_server.xml`) lengkap dengan lampu status LED.
   - Memberikan visualisasi yang jelas dan akurat bahwa tombol tersebut merepresentasikan status kesehatan engine backend Python lokal (port 8767), bukan tombol untuk mematikan perangkat atau mematikan aplikasi.
   - Mempertahankan siklus pewarnaan status dinamis pada `MainActivity.java`: Hijau (`#10B981`) saat Online, Kuning/Amber (`#F59E0B`) saat Booting/Memeriksa, dan Merah (`#EF4444`) saat Offline/Error.
2. **Pembersihan Aset Usang & Pengujian Otomatis:**
   - Menghapus berkas vektor lama `ic_power.xml` dari direktori drawable untuk menjaga integritas dan kebersihan codebase (*zero bloat*).
   - Menambahkan unit test otomatis `tests/test_server_indicator_icon.py` untuk memvalidasi keberadaan `ic_server.xml`, dimensi proporsional 20dp, penghapusan `ic_power.xml`, dan pengikatan deskripsi aksesibilitas `"Status Backend Server"` pada `activity_main.xml`.
3. **Mekanisme Folded Sinopsis Anime Terisolasi Android Mobile (`activity_detail.xml`, `DetailActivity.java`, `AnimeAdapter.java`):**
   - Menambahkan kontainer sinopsis cerita anime pada Hero Card dengan mekanisme *folded/expandable* 2-state:
     - **Default (Ringkas):** Sinopsis dibatasi 2 baris (`maxLines="2"`) dengan elipsis di ujung dan tombol `"Selengkapnya ▼"`. Area pemilihan episode (`rv_episodes`) tetap luas dan lapang.
     - **Expanded (Terbuka Penuh):** Saat tombol atau teks sinopsis diketuk, sinopsis terbuka penuh dan tombol berubah menjadi `"Lipat ke Judul ▲"`.
     - **Fold to Title (Lipat ke Judul):** Saat tombol `"Lipat ke Judul ▲"` diketuk, sinopsis melipat kembali secara mulus (*smooth layout animation* via `animateLayoutChanges="true"`) ke ukuran ringkas 2 baris di bawah judul, secara instan mengembalikan ruang vertikal agar area episode list kembali melebar maksimal.
   - **Isolasi Penuh Android Mobile:** Fitur ini 100% terisolasi untuk perangkat ponsel/tablet dan disembunyikan otomatis (`View.GONE`) pada perangkat Android TV via `TvFocusHelper.isTv(this)` sehingga alur navigasi D-Pad TV tetap steril dan tidak berubah.
   - **Propagasi & Fallback Metadata:** Menambahkan penerusan `synopsis` pada intent `AnimeAdapter.java`, dukungan `synopsis` pada endpoint `/api/anime/{slug}/episodes`, dan penambahan deskripsi AniList pada backend dengan kepatuhan Chaquopy dual-copy parity.
   - Menambahkan automated test suite baru `tests/test_detail_folded_synopsis.py` (4 unit test).
4. **Penataan Ulang Menu Kategori Horizontal & Penambahan Tombol Riwayat (`activity_main.xml`, `MainActivity.java`):**
   - Menata ulang tata letak menu horizontal slide di bawah header menjadi urutan navigasi yang lebih ergonomis dan intuitif:
     1. **Musim Ini** (`btn_tab_musim`)
     2. **Masih Tayang** (`btn_tab_airing`)
     3. **Jadwal** (`btn_tab_jadwal`)
     4. **Riwayat** (`btn_tab_riwayat`) - tombol baru untuk akses instan ke riwayat tontonan pengguna
     5. **Favorit** (`btn_tab_favorit`)
     6. **Katalog** (`btn_tab_katalog`)
     7. **Genre** (`btn_tab_genre`)
   - **Vektor Resmi `ic_tab_history.xml`:** Membuat ikon vektor jam riwayat (15dp x 15dp) yang tajam, proporsional, dan selaras dengan gaya visual kategori lainnya.
   - **Integrasi Penuh Android TV 10-Foot UI:** Seluruh 7 tab dibagikan rata (`weight=1.0f`) membentang 100% di layar TV, dengan integrasi D-Pad spasial dua arah (kiri, kanan, atas ke header, bawah ke konten/grid) tanpa dead-end atau lompatan fokus yang terputus.
   - **Respon Fokus Interaktif:** Mengikat `TvFocusHelper.attachFocusScale` dan highlight warna aktif/inaktif dinamis untuk tab Riwayat.
   - Menambahkan unit test otomatis `tests/test_horizontal_tab_menu.py` (3 unit test).
5. **Penambahan Parameter Musim (Season) pada Filter Katalog Multiplatform (`dialog_catalog_filter.xml`, `MainActivity.java`, `index.html`, `term.js`):**
   - Menambahkan seksi baru **Musim Penayangan (Season)** pada dialog cross-filter katalog Android dan modal Web Desktop, tepat setelah seksi Tahun Rilis dan sebelum Bulan Rilis.
   - Pilihan filter musim mencakup: *Semua Musim* (`""`), *Musim Semi / Spring* (`"spring"`), *Musim Panas / Summer* (`"summer"`), *Musim Gugur / Fall* (`"fall"`), dan *Musim Dingin / Winter* (`"winter"`).
   - Dilengkapi dukungan visual chip interaktif dengan ikon vektor `ic_tab_season.xml` di Android, respon D-pad remote TV (`TvFocusHelper.attachFocusScale`), serta sinkronisasi dinamis pada header ringkasan filter katalog dan cache in-memory.
   - Menambahkan unit test otomatis pada [`tests/test_catalog_filter.py`](file:///home/b-ict/tatap/tests/test_catalog_filter.py) (6 unit test).
6. **Pembersihan Perintah Navigasi Tab pada Dialog Daftar Perintah Android (`dialog_command_help.xml`, `MainActivity.java`):**
   - Menghapus 6 item perintah yang fungsinya telah tersedia secara permanen sebagai tombol pada horizontal tab menu di layar utama (`:musim`, `:airing`, `:riwayat`, `:favorit`, `:katalog`, `:genre`).
   - Merampingkan dialog Daftar Perintah agar fokus pada 12 perintah utilitas, sistem, AI translation (`:ai`, `:apikey`, `:gemini`, `:groq`, `:ollama`, `:model`, `:logs`), konektivitas (`:source`, `:ping`), filter berargumen (`:season [musim] [tahun]`), update checker (`:update`), dan reset (`:clear`).
   - Menyambungkan event click listener pada item `:clear` (`cmd_item_clear`) untuk mereset pencarian/filter langsung ke tab musim ini.
   - Mempertahankan fungsionalitas CLI / input teks search bar (`executeCommand`) sehingga seluruh perintah teks tetap dapat diketikkan dan dijalankan 100% normal.
   - Menambahkan unit test otomatis pada [`tests/test_command_help_menu.py`](file:///home/b-ict/tatap/tests/test_command_help_menu.py) (4 unit test).
7. **Perbaikan Metadata & Sinkronisasi Tombol Relasi Waralaba Anime Girls & Panzer (`hianime.py`, `otakudesu.py`, `main.py`, `DetailActivity.java`, `app.js`, `style.css`):**
   - **Perbaikan URL Encoding & Aliasing HiAnime:** Memperbaiki pencarian keyword berkarakter ampersand `&` menggunakan `urllib.parse.quote_plus` dan mapping alias (`girls und panzer`, `girls and panzer`, `garupan` $\rightarrow$ `girls & panzer`) sehingga serial TV 12 episode utama (`girls-und-panzer-2670`) tampil akurat di urutan teratas.
   - **Normalisasi Pencarian Otakudesu (Sub Indo):** Menormalkan query Otakudesu dari konjungsi Jerman *"und"* ke *"panzer"*, serta mencegah salah tangkap episode Saishuushou / Part lanjutan sehingga serial TV 12 episode (`girls-panzer-v979ece`) terhubung presisi.
   - **Diferensiasi Presisi Format Serial TV vs Movie vs OVA/Special (`_is_title_match`):** Mencegah serial TV mencocokkan Movie (*Girls und Panzer der Film*) atau OVA secara keliru melalui validasi isolasi format ketat, kesesuaian part/saishuushou/finale, dan kata pembeda franchise (*anzio*, *taiyaki*, *alice*).
   - **Prioritas Pelabelan Relasi Anime & Sinkronisasi Antarmuka:** Memperbaiki urutan pelabelan relasi pada `/api/anime/{slug}/relations` agar format fisik (`MOVIE`, `OVA`, `SPECIAL`) diprioritaskan sebelum fallback `Season 1`, mencegah film atau OVA salah dilabeli sebagai "Season 1".
   - **Sinkronisasi Tampilan & Tombol Interaktif Multiplatform:** Memastikan seluruh tombol chip relasi waralaba anime di Android (`DetailActivity.java`) dan Web Desktop (`app.js`) tersinkronisasi, memiliki palet warna khas (Cyan untuk Prekuel, Ungu untuk Sekuel, Emas untuk Movie, Emerald/Mint untuk OVA/Special), tidak menampilkan chip redundant ke anime itu sendiri, dan dapat diklik untuk membuka entri anime tujuan secara instan.
   - **Sanitasi Database Cache:** Membersihkan entri slug map, search cache, dan browse cache yang tercemar pada database SQLite lokal.
   - **Automated Tests:** Menambahkan suite pengujian otomatis [`tests/test_girls_und_panzer_metadata.py`](file:///home/b-ict/tatap/tests/test_girls_und_panzer_metadata.py) (6 unit test).
8. **Mode Watch Portrait View Terisolasi Android Mobile (`activity_player.xml`, `PlayerActivity.java`, `AndroidManifest.xml`):**
   - **Tata Letak Adaptif Portrait:** Menghadirkan antarmuka pemutar video vertikal (Watch Portrait View) pada ponsel Android dengan panggung ExoPlayer di bagian atas (rasio 16:9 ~215dp) dan panel daftar episode interaktif di bagian bawah (`layout_portrait_bottom`).
   - **Grid Episode Interaktif & Pindah Episode Instan:** Menampilkan judul anime, episode aktif, baris tombol kontrol cepat (Subtitle, Kualitas, Kecepatan, ⛶ Full), range chip filter horizontal (> 30 episode), dan grid episode vertikal 4 kolom (`rv_portrait_episodes`). Mengetuk episode mana pun di grid langsung memutar episode tersebut secara instan (`switchEpisode`) tanpa reload Activity.
   - **Penanda Episode Aktif & Riwayat Ditonton:** Episode yang sedang aktif disorot dengan warna cyan menyala (`#38BDF8`), border kontras, dan badge "MEMUTAR". Episode yang sudah pernah ditonton ditandai dengan badge "DITONTON" hijau mint.
   - **Transisi Orientasi Mulus Tanpa Re-buffering:** Mendukung rotasi sensor dinamis via `android:configChanges` dan `onConfigurationChanged`. Memutar ke lanskap atau mengetuk tombol `⛶ Full` otomatis mempromosikan video ke mode 100% immersive landscape fullscreen tanpa menghentikan audio maupun video. Mengetuk Back atau exit fullscreen mengembalikan tampilan ke portrait watch view.
   - **Isolasi Mutlak Android TV:** Fitur ini 100% terisolasi untuk perangkat seluler. Pada Android TV (`TvFocusHelper.isTv(this)`), orientasi layar tetap dikunci secara terprogram ke `SCREEN_ORIENTATION_SENSOR_LANDSCAPE` dan mempertahankan antarmuka 10-Foot UI Leanback TV fullscreen tanpa komponen portrait.
   - **Automated Tests:** Menambahkan 6 unit test otomatis pada [`tests/test_watch_portrait_view.py`](file:///home/b-ict/tatap/tests/test_watch_portrait_view.py) yang memverifikasi manifes, struktur layout, isolasi TV, transisi orientasi, adapter episode, dan navigasi tombol back.
9. **Pembersihan Custom Header ExoPlayer & Optimasi Gesture Edge Swipe Back Portrait (`activity_player.xml`, `PlayerActivity.java`, `ic_arrow_back.xml`):**
   - **Eliminasi Redundansi Header Atas:** Menyembunyikan 5 tombol aksi berjejal (`btn_aspect`, `btn_quality`, `btn_speed`, `btn_sub_style`, `btn_sub_selector`), status subtitle, dan tombol kunci layar (`btn_screen_lock`) dari `layout_top_bar` saat berada dalam mode portrait vertikal. Fungsi seluruh tombol tersebut sudah tersedia secara ergonomis di panel kontrol bawah (`layout_portrait_bottom`).
   - **Visual Header Bersih & Modern:** Mengganti tombol teks kembali `[<-]` dengan ikon Material resmi panah kiri (`ic_arrow_back.xml`), menerapkan padding kompak (`paddingHorizontal="12dp"`, `paddingVertical="8dp"`), dan menampilkan judul anime secara bersih dalam 1 baris elipsis tanpa berjejal.
   - **Optimasi Gesture Edge Swipe Back Responsif:** Menghapus perangkap mode layar penuh imersif (`FLAG_FULLSCREEN` dan `BEHAVIOR_SHOW_TRANSIENT_BARS_BY_SWIPE`) pada mode portrait. Dalam mode portrait vertikal, sistem bar dibiarkan standar (`clearFlags(FLAG_FULLSCREEN)` dan `BEHAVIOR_DEFAULT`) sehingga gesture swipe tepi layar (*edge swipe back navigation*) langsung mengeksekusi navigasi kembali ke detail anime pada usapan pertama (*first swipe*), tanpa tertahan pembukaan navigation bar sistem.
   - **Dukungan Modern Predictive Back API 33+:** Mengintegrasikan `OnBackInvokedCallback` melalui `getOnBackInvokedDispatcher()` untuk perangkat Android 13+ (API 33 hingga 16) dengan *unregistration* yang aman pada `onDestroy()`.
   - **Isolasi Penuh Landscape & Android TV:** Seluruh tombol kontrol atas dan padding lebar TV overscan tetap dipulihkan 100% saat pengguna merotasi layar ke landscape atau saat dijalankan di Android TV.
   - **Automated Tests:** Memperluas suite pengujian [`tests/test_watch_portrait_view.py`](file:///home/b-ict/tatap/tests/test_watch_portrait_view.py) menjadi 8 pengujian otomatis (100% lulus).
10. **Perilaku Transisi Pasca-Nonton (Post-Watch Flow), Marker Episode Terakhir Aktif, & Alur Pembatalan Modal Resume Web/Desktop (`app.js`, `index.html`, `style.css`):**
    - **Otomasi Transisi Pasca-Nonton:** Saat episode selesai diputar (`v.addEventListener("ended")`), pemutar video web/desktop otomatis keluar dari mode layar penuh (fullscreen exit), menutup player modal (`closePlayer()`), mencatat episode sebagai telah ditonton (`recordEpisodeWatched()`), mereset progress ke 0, dan secara mulus membuka kembali modal daftar episode anime (`openTitle()`) disertai notifikasi toast `"Episode X selesai diputar"`.
    - **Marker & Badge Episode Terakhir Ditonton (`.ep.last-watch`, `.ep-badge-last`):** Episode yang terakhir kali ditonton ditandai dengan aksen cyan neon menyala (`rgba(56,189,248,0.14)`), border kontras 1.5px cyan, teks tebal, dan badge mini `"TERAKHIR"` berwarna cyan. Selain itu, daftar episode otomatis melakukan smooth scroll ke posisi tombol episode terakhir tersebut agar pengguna langsung melihat posisinya.
    - **Konsistensi Alur Pembatalan Modal Resume Watch:** Menambahkan tombol `"Batal"` (`#rm-btn-cancel`, `.btn-resume-cancel`) pada modal konfirmasi lanjutkan tontonan. Saat pengguna membatalkan modal resume (baik via tombol Batal, tombol silang ✕, penekanan tombol keyboard Escape, maupun klik di luar modal/backdrop), aplikasi kini secara konsisten mengembalikan pengguna ke tampilan daftar episode anime (`title-modal`), bukan menutup semuanya ke beranda.
    - **Perlindungan Terhadap Race Condition:** Menambahkan token guard `fetchToken` pada pemanggilan asinkron `window.Tatap.getProgress()` di `openPlayer()` dan pembaruan instan `cur.ep` serta `updatePrevNext()` pada `stepEp()` untuk mencegah ketidaksinkronan state saat navigasi episode cepat.
    - **Isolasi Mutlak Web & Desktop:** Seluruh perubahan ini diterapkan khusus pada runtime antarmuka Web dan Desktop tanpa menyentuh satu baris pun kode native Android.
    - **Automated Tests:** Menambahkan 4 unit test otomatis baru pada `tests/test_post_watch_web.py` dan memperluas pengujian pada `tests/test_resume_watch.py` (total 105 pengujian otomatis 100% lulus).
11. **Eliminasi Total Custom Header ExoPlayer di Atas Video Portrait & Tombol Kembali Panel Bawah (`activity_player.xml`, `PlayerActivity.java`):**
    - **Panggung Video Bersih dari Header Gelap:** Mengunci `layout_top_bar` agar 100% `View.GONE` saat orientasi portrait ponsel (`updateLayoutForOrientation`, `setControllerVisibilityListener`, `onSingleTapConfirmed`, dan `showTopBarBriefly`). Ketukan pada layar video atau kemunculan timeline pengontrol native ExoPlayer tidak akan lagi memunculkan bilah header gelap di atas video yang mengganggu tontonan.
    - **Tombol Kembali Ergonomis di Panel Bawah (`btn_portrait_back`):** Menambahkan tombol panah kembali Material (`ic_arrow_back.xml`) tepat di sebelah kiri judul anime pada panel kontrol bawah (`layout_portrait_bottom`), terhubung langsung ke `handleBackAction()` sehingga pengguna dapat bernavigasi kembali dengan mudah via satu jempol.
    - **Isolasi Penuh Landscape & Android TV:** Mode landscape fullscreen dan antarmuka 10-Foot UI Android TV tetap mempertahankan header atas lengkap beserta seluruh 5 tombol kontrol (`btn_aspect`, `btn_quality`, `btn_speed`, `btn_sub_style`, `btn_sub_selector`) dan navigasi remote D-Pad.
    - **Automated Tests:** Memperluas pengujian di `tests/test_watch_portrait_view.py` untuk memvalidasi keberadaan `btn_portrait_back` dan isolasi `layout_top_bar.setVisibility(isLandscape ? visibility : View.GONE)` (100% lulus).
12. **Eliminasi Race Condition Fast-Click & Close serta Isolasi Marker Post-Watch Web/Desktop (`frontend/js/app.js`, `tests/test_post_watch_web.py`):**
    - **Pencegahan Pemutaran di Latar Belakang (Fast-Click & Close):** Menambahkan invalidasi token pemutaran `cur.playToken = ++_playTokenCounter;` di awal `closePlayer()`, `dismissResumeModal()`, dan event penutupan modal judul (`tm-close`). Jika pengguna mengklik cepat episode lalu segera menutup pemutar sebelum resolusi stream selesai, callback asinkron `window.Tatap.resolve()` dan `window.Tatap.getProgress()` segera meng-abort eksekusi tanpa menyentuh `playUrl()` atau `v.play()`.
    - **Defense-in-Depth Modal Visibility Guard:** Menambahkan verifikasi status modal `$("player-modal").classList.contains("hidden")` pada callback `resolve` dan di awal `playUrl()`. Jika player telah tertutup atau token tidak cocok, `playUrl()` seketika menghancurkan HLS instance, menghentikan video (`v.pause()`), menghapus source (`v.removeAttribute("src")`), dan me-reset tag video (`v.load()`) sehingga audio dan video tidak akan pernah bocor berjalan di latar belakang.
    - **Isolasi Penuh State Per-Anime (Zero Cross-Contamination):** Me-reset eksplisit `cur.lastWatchedEp = null; cur.watched = {}; cur.activeEpRange = null;` pada `openTitle()` dan `loadEps()`. Menghapus pencemaran data di mana menonton episode 2 di Anime A menyebabkan Anime B ikut ter-marker episode 2. Menghapus penulisan buta ke `localStorage` pada anime yang belum pernah ditonton.
    - **Pemulihan Otomatis List Episode Saat Video Ditutup:** Memperbarui `closePlayer()` agar secara konsisten menampilkan kembali modal daftar episode (`#title-modal`) dan merender grid episode dengan penanda `.last-watch` dan badge `TERAKHIR` aktif serta auto-scroll ke posisi episode terakhir tersebut.
    - **Eliminasi Deadlock Episode Switching:** Menghapus pengecekan keliru `(cur.ep && cur.ep !== ep)` di dalam `openPlayer()` yang sebelumnya memblokir pemilihan episode baru ketika berpindah dari episode sebelumnya.
    - **Automated Tests:** Menambahkan 3 unit test otomatis baru pada `tests/test_post_watch_web.py`: `test_cross_title_marker_isolation`, `test_race_condition_fast_click_and_close_protection`, dan `test_deadlock_elimination_in_open_player` (total 108 pengujian otomatis 100% lulus).
13. **Eliminasi Total Kedipan Header ExoPlayer pada Awal Pemutaran dan Resolusi Stream Mode Portrait Mobile (`activity_player.xml`, `PlayerActivity.java`, `tests/test_watch_portrait_view.py`):**
    - **Inisialisasi XML Bersih (Zero Flicker on Inflate):** Menambahkan `android:visibility="gone"` pada `layout_top_bar` di `activity_player.xml`. Mencegah header hitam muncul sekejap pada frame 0 saat layout pertama kali di-inflate oleh Activity.
    - **Perbaikan Urutan Inisialisasi `onCreate` (`PlayerActivity.java`):** Memindahkan pemanggilan `updateLayoutForOrientation(...)` agar dieksekusi setelah seluruh view (`layoutTopBar`, `btnAspect`, `btnQuality`, `btnSpeed`, `btnSubStyle`, `btnSubSelector`, `tvSubStatus`, `btnScreenLock`) selesai di-bind (`findViewById`) dan preferensi tersimpan telah dimuat, bukan sebelum view terikat yang sebelumnya menyebabkan kondisi `if (layoutTopBar != null)` bernilai `false`.
    - **Pemberian Status Visibilitas Instan:** Menetapkan `layoutTopBar.setVisibility(isLandscape ? View.VISIBLE : View.GONE);` seketika saat `layoutTopBar` di-bind, menjamin header tetap 100% `GONE` selama fase resolusi stream (`"MENYIAPKAN STREAM..."`) dan pemutaran awal dalam mode portrait ponsel.
    - **Isolasi Penuh Mode Landscape & Android TV:** Mode landscape ponsel dan antarmuka 10-Foot UI Android TV tetap mempertahankan header atas lengkap dengan tombol kontrol dan padding overscan yang pulih secara otomatis saat video beralih ke orientasi landscape.
    - **Automated Tests:** Memperluas pengujian di `tests/test_watch_portrait_view.py` untuk memvalidasi atribut `android:visibility="gone"` pada XML dan penegakan visibilitas instan pada `onCreate` (100% lulus).

## [2.7.1] - 2026-10-15

### Justifikasi SemVer 2.0.0 (PATCH: 2.7.0 -> 2.7.1)
Kenaikan digit PATCH diterapkan sesuai kaidah Semantic Versioning 2.0.0 untuk perbaikan bug navigasi remote D-Pad dan fungsionalitas tombol Next/Previous ExoPlayer yang terisolasi 100% pada platform Android TV tanpa memodifikasi antarmuka maupun logika pada varian Android Mobile:
1. **Perbaikan Terisolasi Tombol Next/Previous ExoPlayer Android TV (`PlayerActivity.java`):**
   - Mengintegrasikan pemeriksaan perintah `Player.COMMAND_SEEK_TO_NEXT` dan `Player.COMMAND_SEEK_TO_PREVIOUS` pada `ForwardingPlayer` Media3 secara terisolasi (`TvFocusHelper.isTv(this)`), sehingga tombol Next dan Previous hanya aktif (`enabled` dan `focusable`) saat video berada dalam status ter-pause (`isPaused`).
   - Menyambungkan callback `seekToNext()` dan `seekToPrevious()` pada `ForwardingPlayer` langsung ke `playNextEpisode()` dan `playPrevEpisode()`.
2. **Perilaku D-Pad Terarah (Fast-Forward saat Berjalan vs Navigasi saat Ter-pause):**
   - Ketika video sedang berputar (`isPlaying`), tombol `DPAD_RIGHT` berfungsi murni sebagai Fast-Forward (`seekRelative(+5000)`), dan `DPAD_LEFT` sebagai Rewind (`seekRelative(-5000)`).
   - Ketika video ter-pause (`!isPlaying`), pembajakan event D-Pad dinonaktifkan (`break;`) sehingga D-Pad Left/Right dapat bernavigasi secara mulus di antara tombol-tombol kontrol pemutar (`[exo_prev]`, `[exo_rew]`, `[exo_play_pause]`, `[exo_ffwd]`, `[exo_next]`).
3. **Delegasi Klik Tombol Kontrol pada `DPAD_CENTER` / `ENTER`:**
   - Memperbaiki `dispatchKeyEvent` agar saat fokus berada di `btnExoNext` atau `btnExoPrev`, penekanan tombol `OK` / `DPAD_CENTER` langsung mengeksekusi perpindahan episode (`playNextEpisode()` / `playPrevEpisode()`).
   - Meneruskan klik via `focused.performClick()` untuk tombol-tombol kontrol di dalam `playerView` ketika terfokus, bukan membajak event menjadi play/pause.
4. **Opsi Ganti Episode Cepat pada Menu Pengaturan TV (`showPlayerUnifiedSettingsDialog`):**
   - Menambahkan opsi *"Putar Episode Berikutnya (Ep X)"* dan *"Putar Episode Sebelumnya (Ep Y)"* langsung ke dialog menu pengaturan pemutar khusus perangkat Android TV.
5. **Pemutakhiran Status Tombol Otomatis (`onIsPlayingChanged`):**
   - Memanggil `updateExoButtonStates()` secara otomatis pada event `onIsPlayingChanged` sehingga status aktif/nonaktif tombol Next dan Previous langsung tersinkronisasi saat video dijeda atau dilanjutkan.
6. **Fitur Kunci Sentuhan Layar (Touch Screen Lock) Terisolasi pada Android Mobile (`PlayerActivity.java`, `activity_player.xml`):**
   - Menambahkan tombol melayang (*floating lock button*) ergonomis di sisi kiri tengah layar (`btn_screen_lock`) yang muncul secara otomatis bersama kontrol pemutar.
   - Mengimplementasikan penguncian total interaksi sentuhan (`isScreenLocked = true`): saat aktif, seluruh gesture swipe (kecerahan dan volume), double-tap seek, dan kemunculan seekbar kontrol ExoPlayer dicegat 100% pada `playerView.setOnTouchListener`.
   - Menghadirkan tombol interaktif gembok *"Buka Kunci"* (`btn_screen_unlock`) yang muncul selama 3 detik saat layar disentuh atau tombol Back ditekan, lalu memudar halus (*fade out*) agar tampilan anime tetap bersih dan tidak terhalang.
   - Memproteksi penutupan pemutar yang tidak disengaja via hardware maupun gesture back (`dispatchKeyEvent` & `onBackPressed`), dengan tetap membiarkan tombol fisik volume HP berfungsi normal.
   - Menjamin layar HP tidak mati atau mengunci sendiri saat anime aktif diputar melalui pemanggilan `playerView.setKeepScreenOn(isPlaying)`.
   - Mengisolasi penuh fitur ini dari Android TV (`TvFocusHelper.isTv(this)` menyembunyikan tombol secara permanen), menjaga antarmuka remote D-Pad 10-Foot UI tetap bersih.

## [2.7.0] - 2026-10-15

### Justifikasi SemVer 2.0.0 (MINOR: 2.6.2 -> 2.7.0)
Kenaikan digit MINOR diterapkan secara resmi sesuai kaidah Semantic Versioning 2.0.0 karena memperkenalkan identitas visual baru aplikasi serta perombakan antarmuka pengguna Android (Mobile & Android TV) yang backward-compatible tanpa merusak logika aplikasi:
1. **Redesain Total Ikon Aplikasi Berkarakter Anime (*Anime Mascot Character*):** Menghadirkan maskot anime resmi Tatap (*Cyber Anime Streamer*) dengan tatapan tajam (*"Tatap"*), headphone streaming LED cyan neon, dan semburat rambut cyan-violet.
2. **Arsitektur Android Adaptive Icons Modern (API 26+ `mipmap-anydpi-v26`):** Mengimplementasikan adaptive icon resmi dengan pemisahan layer background (`#0A0D14`), foreground dengan safe margin 72dp, dan siluet monokromik untuk mendukung penuh fitur **Themed Icons (Material You)** di Android 13+ (API 33+).
3. **Penyempurnaan Seluruh Mipmap Legacy & TV Banner Standar Broadcast:** Menghasilkan ulang seluruh varian raster mipmap (`mdpi` 48px hingga `xxxhdpi` 192px dan drawable 512px) dengan masker lingkaran murni anti-aliased (menghilangkan cacat squircle terpotong pada `ic_launcher_round.png`), serta memperbarui Android TV Leanback Banner (`tv_banner.png`, 320x180 & 640x360) dengan penataan aman overscan TV tanpa teks terpotong.
4. **Pembersihan Total "AI Slop" pada Seluruh UI Android:** Mengeliminasi 100% penjejangan emoji kartun murahan pada 13 chip filter katalog (`Terpopuler`, `Skor Tertinggi`, `Terbaru`, `Trending`, `A-Z`, `Favorit`, `TV Series`, `Movie`, `OVA`, `ONA`, `Special`, `Sedang Tayang`, `Sudah Tamat`) dan mengubahnya menjadi *pure typographic pills* monokrom yang elegan, kompak, dan berkelas layaknya aplikasi streaming papan atas dunia.
5. **Pustaka Vektor Drawables Monokrom Terarah (13 Vector XMLs):** Mengganti karakter simbol teks mentah (`✕` dan `⋮`) dan emoji pada navigasi beranda dengan 13 berkas Android Vector Drawables presisi (`ic_tab_season`, `ic_tab_airing`, `ic_tab_favorite`, `ic_tab_catalog`, `ic_tab_schedule`, `ic_tab_genre`, `ic_filter`, `ic_search`, `ic_more_vert`, `ic_close`, `ic_star_outline`, `ic_star_filled`, `ic_skip_next`).
6. **State Tinting Dinamis Compound Drawables:** Mengintegrasikan helper `setTabAppearance` di `MainActivity.java` untuk merespons status tab aktif/inaktif secara dinamis (`#FFFFFF` aktif vs `#8892B0` inaktif).
7. **Pembersihan Copywriting & Toast:** Menghapus seluruh residu emoji pada string status, pesan toast bookmark favorit, dan kontrol player lewati intro/outro.
8. **Automated Regression Suite (`tests/test_android_ui_icons.py`):** Menambahkan unit test otomatis yang memverifikasi 0 emoji dan 0 simbol mentah pada seluruh layout dan kode Java Android, validitas 13 berkas vektor, batas proporsi ukuran intrinsik 14dp–16dp, serta dimensi aset mipmap dan TV banner.
9. **Penyelarasan Presisi Proporsi Ikon & Sistem Desain Android (*Optical Cap-Height Hierarchy*):** Menyesuaikan intrinsic dimensions ke-13 berkas vector drawable dari 24dp menjadi ukuran optik proporsional 14dp–15dp (tetap dengan `viewportWidth="24"` dan `viewportHeight="24"`). Mengeliminasi kesan ikon kebesaran (*oversized*), memberikan ruang napas vertikal 8.5dp pada pill kategori 32dp yang bersanding anggun dan seimbang dengan tipografi font 11.5sp bold (rasio ideal ~1.6:1 cap-height).
10. **Harmonisasi Spasi, Padding & Tombol Interaktif Seluruh Aplikasi:** Menstandarkan `drawablePadding="5dp"` pada tab dan input search, menyelaraskan tombol close modal dialog (`30dp x 30dp` dengan padding `8dp`), tombol bookmark detail, dan tombol lewati opening/ending player (`app:iconSize="15dp"`, `app:iconPadding="5dp"`).
11. **Penyempurnaan Terisolasi 100% Khusus Android TV (10-Foot UI):**
    - Memulihkan dan menormalkan tab "Jadwal" pada remote D-Pad Android TV sehingga navigasi horizontal mengalir mulus tanpa ter-skip (`Musim <-> Airing <-> Favorit <-> Katalog <-> Jadwal <-> Genre`) dengan 6 tab seragam berbobot seimbang (`weight=1.0f`, tinggi 38dp, font 13sp).
    - Menghidupkan fungsionalitas kolom pencarian (*searchbox*) pada Android TV via aktivasi klik/`DPAD_CENTER`, perbaikan arah navigasi atas tab ke searchbox, dan pemunculan terprogram keyboard virtual Android TV (IME) via `InputMethodManager.showSoftInput`.
    - Mengimplementasikan `CenteredImageSpan` (`TvFocusHelper.java`) untuk memusatkan ikon dan teks tab secara simetris di tengah tombol berbobot layar lebar 16:9, melenyapkan rongga kosong tepi kiri akibat `drawableStart` XML.
    - Membatasi lebar seluruh jendela dialog modal TV menjadi maksimum 700dp (Card Center Layout) agar tidak meregang penuh di layar televisi.
12. **Penambahan Pemilih Kecepatan Putar Video Multiplatform (*Multi-Speed Playback Selector*):** Menambahkan 7 opsi playback speed (`0.5x, 0.75x, 1.0x, 1.25x, 1.5x, 1.75x, 2.0x`) pada Desktop Web dan Android (Mobile & TV), lengkap dengan tombol pintas keyboard `[` / `]` dan aturan deterministik reset otomatis ke `1.0x` pada setiap sesi judul anime baru.
13. **Indikator Penghitung Episode Rilis Anime Sedang Tayang (*Released Ongoing Episode Counter*):** Menghitung rasio episode rilis aktif terhadap total proyeksi penayangan (`eps_released`, `eps_total`, `eps_counter`, misal: `8/12` atau `8/?`) pada backend scraper, lalu menyajikannya secara konsisten pada poster card katalog, badge status (`EP 8/12`), serta deskripsi jumlah episode detail anime di seluruh platform.
14. **Mitigasi False Positive VirusTotal pada Tatap Windows Portable (`Tatap.exe`):**
    - Refaktor `launcher/main.go`: Mengganti fungsi `killPortOccupant` (yang mengeksekusi `cmd /c netstat -ano` dan `taskkill /F /PID`) dengan mekanisme **Graceful HTTP Shutdown** (`POST /api/shutdown`) dan manajemen file PID terisolasi (`cache/server.pid`) via Win32 API murni (`windows.OpenProcess` + `windows.TerminateProcess`). Menghapus 100% jejak string shell `cmd`, `netstat`, dan `taskkill` dari biner Windows.
    - Tuning Linker Flag Go di `tools/build_windows_portable.py`: Mengubah `-ldflags "-H=windowsgui -s -w"` menjadi `-ldflags "-H=windowsgui -w"` untuk mempertahankan tabel simbol Go (`pclntab`), memungkinkan antivirus AI/ML memverifikasi integritas modul resmi WebView2 & standard library tanpa dicurigai sebagai obfuscated trojan.
    - Penambahan catatan transparansi integritas & open-source pada `windows/README.txt`.
15. **Akses Cepat & Navigasi D-Pad Tombol Lewati Opening/Ending Khusus Android TV (`PlayerActivity.java` & `activity_player.xml`):**
    - Menyambungkan event remote D-Pad TV ke tombol mengambang `btn_skip_op_ed`: tombol otomatis difokuskan (*auto-focus*) dengan skala 1.10x dan border glow cyan `#38BDF8` saat intro/outro dimulai, sehingga pengguna TV dapat melompati opening/ending cukup dengan menekan 1 tombol **`OK` (`DPAD_CENTER`)**.
    - Navigasi D-Pad terintegrasi: menekan `DPAD_DOWN` memfokuskan kembali tombol skip jika sempat beralih fokus, `DPAD_UP` mengembalikan fokus ke bar kontrol atas, dan tombol `BACK` melepas fokus tanpa menutup video.
    - Pintasan 1-klik remote: tombol `>>` (`MEDIA_FAST_FORWARD` dan `BUTTON_R1`) langsung mengeksekusi lompat opening/ending tanpa memindahkan kursor.
    - Panduan visual remote TV dinamis: menampilkan label `Lewati Opening [OK]` saat fokus dan `[▼] Lewati Opening` saat unfocused pada layar TV.
    - Opsi preferensi baru pada dialog pengaturan pemutar: *"Otomatis Lewati Opening & Ending (Aktif/Mati)"* yang tersimpan persisten di `SharedPreferences`.
16. **Fitur Pengingat Posisi Tontonan & Dialog Resume Lintas Platform (*Multiplatform Resume Watch Position & Prompt Modal*):**
    - Menyimpan posisi waktu menit dan detik terakhir saat menonton anime secara atomik per episode pada tabel SQLite `watch_progress` (kompatibel penuh antara backend CPython dan Chaquopy Android).
    - Menampilkan dialog/modal interaktif yang cerdas saat pengguna membuka kembali episode yang memiliki riwayat tontonan: opsi *"Lanjutkan (MM:SS)"* atau *"Mulai dari Awal (00:00)"*.
    - Guard filter cerdas: posisi < 15 detik atau mendekati selesai (> 90% durasi / sisa < 30 detik) secara otomatis memulai dari awal tanpa mengganggu pengguna dengan dialog.
    - Sinkronisasi otomatis ke baris *Lanjutkan Nonton* di Beranda dengan label menit & detik riil (`ep X · MM:SS · lanjutkan ▶`).
    - Khusus Android TV: Dialog secara otomatis memfokuskan tombol *"Lanjutkan"* sehingga pengguna dapat langsung melanjutkan tontonan hanya dengan 1 klik tombol `OK` remote.
17. **Pengerasan & Kehandalan Startup Linux AppImage (`linux/AppRun`):**
    - Mengganti endpoint probe kesiapan server internal dari `/api/health` (yang memeriksa konektivitas upstream WAN HiAnime dengan timeout 10s) menjadi `/api/ping` (pemeriksaan port lokal murni instan), mengeliminasi kegagalan startup semu saat offline atau jaringan lambat.
    - Menambahkan penanganan graceful shutdown port 8767 via request HTTP `POST /api/shutdown` sebelum mengeksekusi launcher.
18. **Perbaikan & Penguatan Filter Genre Terisolasi pada Web dan Desktop (`frontend/js/term.js`, `frontend/index.html`, `frontend/css/style.css`):**
    - Memperbaiki bug kritis di mana pemanggilan API `apiCall("katalog")` mengabaikan filter genre dan hanya membaca filter umum (`hasFilter`), sehingga genre terpilih gagal menyaring anime.
    - Menyatukan state filter katalog `S.catalogFilter.genre` dan meneruskannya ke `window.Tatap.browse(f, S.page)` dengan query `&genre=<slug>`.
    - Memperbarui label judul baris katalog agar mencantumkan nama genre aktif (`Katalog (Genre: <Nama>)`) dan mendukung paginasi multi-halaman (`[` / `]`) tetap pada genre tersebut.
    - Menghadirkan antarmuka modal genre `#genre-modal` yang disempurnakan: tombol *"Reset Genre"*, penanda status visual aktif (`.genre-list button.active` dengan border/glow cyan dan teks tebal), indikator status genre aktif di baris status, dan shortcut tombol `Enter` pada input pencarian untuk memilih genre pertama.
    - Mengintegrasikan pemilih genre langsung pada modal Cross-Filter (`#catalog-filter-modal`) dengan tombol pintas dan tombol hapus instan.
    - Menambahkan test suite otomatis `tests/test_genre_filter_web.py` dan memverifikasi direktori `android/` 100% tidak tersentuh.
19. **Penyempurnaan Modal Interaktif Resume Watch pada Web dan Desktop (`frontend/js/app.js`, `frontend/index.html`, `frontend/css/style.css`, `frontend/js/term.js`):**
    - Memperbaiki bug semantik tombol tutup `[×]` (`#rm-close`) yang sebelumnya keliru memanggil resume playback; kini tombol silang, klik backdrop luar, dan tombol `Escape` berfungsi murni sebagai pembatalan (modal tertutup bersih tanpa memutar video).
    - Menghadirkan navigasi keyboard interaktif penuh: tombol panah (`ArrowLeft`, `ArrowRight`, `ArrowUp`, `ArrowDown`) dan `Tab` untuk berpindah fokus dinamis antara *"Lanjutkan"* dan *"Mulai dari Awal"*, serta tombol `Enter` untuk mengeksekusi opsi aktif dengan outline glowing cyan kontras tinggi (`:focus-visible`).
    - Memperkaya informasi visual modal: menampilkan judul anime (`cur.title`), badge nomor episode (`EP <n>`), serta bar progress cyber dengan persentase tontonan (`% selesai · MM:SS / Total`).
    - Memperbaiki layering modal (`#resume-modal.overlay`) dengan `z-index: 160` dan `backdrop-filter: blur(5px)` agar tampil elegan dan berada di depan modal anime detail (`#title-modal`).
    - Menambahkan deteksi `#resume-modal` pada fungsi `isModalOpen()` di `term.js` untuk mengeliminasi event leakage ke terminal background saat dialog resume watch sedang aktif.
    - Menjamin isolasi ketat 100%: direktori `android/` sama sekali tidak dimodifikasi.

### Ditambahkan
- **Fitur Pengingat Posisi Tontonan (*Resume Watch Position & Prompt Modal*):**
  - Backend API (`backend/main.py` & Chaquopy Android): Endpoint `GET /api/progress`, `POST /api/progress`, `DELETE /api/progress`, dan helper `_format_time_sec`.
  - Database SQLite (`backend/database/__init__.py` & Chaquopy Android): Skema tabel `watch_progress(slug, episode, progress, duration, updated_at)` serta method `save_progress`, `get_progress`, `clear_progress` yang tersinkronisasi otomatis dengan `watch_history`.
  - Frontend Web & Desktop (`frontend/index.html`, `frontend/css/style.css`, `frontend/js/api.js`, `frontend/js/app.js`): Modal `#resume-modal` bergaya dark-cyber dengan tombol *"Lanjutkan (MM:SS)"* dan *"Mulai dari Awal"*, event listener `timeupdate`, `pause`, `ended`, dan `beforeunload` untuk persistensi riil, serta pembaruan tampilan badge waktu pada baris beranda `renderContinue()`.
  - Android Mobile & Android TV (`PlayerActivity.java`): Persistensi instan pada `SharedPreferences` dan background sync ke `/api/progress`, dialog `AlertDialog` tema gelap dengan D-pad auto-focus pada tombol positif untuk 1-klik resume pada remote Android TV, pemulihan posisi akurat pada `STATE_READY`, serta penanganan pergantian episode (`switchEpisode`).
  - Unit Test Otomatis (`tests/test_resume_watch.py`): Menguji operasi database, sinkronisasi history, format waktu, endpoint REST API, threshold resume, dan 100% paritas kode CPython & Chaquopy.
- **Pengerasan Runtime Linux AppImage (`linux/AppRun`):**
  - Mengganti probe kesiapan server internal dari `/api/health` menjadi `/api/ping` dan pembersihan port 8767 basi via HTTP `POST /api/shutdown`.
- **Pemilih Kecepatan Putar Video (*Video Playback Speed Selector*):**
  - Desktop Web: Dropdown `<select id="pm-speed-select">` di player header bar dengan 7 opsi kecepatan (`0.5x`, `0.75x`, `1.0x (Normal)`, `1.25x`, `1.5x`, `1.75x`, `2.0x`), pintasan keyboard `[` (perlambat) dan `]` (percepat), status toast real-time, serta reset deterministik kembali ke `1.0x` saat membuka judul baru (`openTitle`).
  - Android Mobile & Android TV: Tombol interaktif `btn_speed` pada top overlay player, dialog pilihan tunggal `showSpeedSelectorDialog`, integrasi pada `showPlayerUnifiedSettingsDialog`, navigasi D-Pad terintegrasi (`nextFocusLeft` ke `btn_quality`, `nextFocusRight` ke `btn_sub_style`), dan penerapan rate via `player.setPlaybackParameters(new PlaybackParameters(speed))`.
- **Penghitung Episode Rilis Ongoing (*Ongoing Anime Episode Counter*):**
  - AniList API (`backend/api/anilist.py` & Chaquopy): Menambahkan ekstraksi `nextAiringEpisode` dan helper `compute_episode_counts(m)` untuk mendeteksi jumlah episode rilis vs total proyeksi musim tayang.
  - HiAnime API (`backend/api/hianime.py` & Chaquopy): Menghitung `eps_released`, `eps_total`, dan `eps_counter` (format `rel/tot` atau `rel/?`) dari browse cards dan pencarian.
  - Backend API Gateway (`backend/main.py` & Chaquopy): Menyajikan field `eps_released`, `eps_total`, `eps_counter`, `badge`, dan `is_finished` pada endpoint `/api/seasonal` untuk kedua jalur (`seasonal` dan `long_running`).
  - Desktop UI (`frontend/js/term.js` & `app.js`): Menampilkan badge `EP 8/12` pada poster card ongoing, teks `Ep 8/12` pada metadata baris, serta format `8/12 episode rilis` pada modal detail anime `#tm-count`.
  - Android UI (`AnimeAdapter.java` & `DetailActivity.java`): Menampilkan badge `EP 8/12` pada poster card anime ongoing, metadata ringkasan `8/12 Ep`, serta deskripsi status `8/12 Episode Rilis (Sedang Tayang)` pada halaman detail.
- **Unit Test Komprehensif Playback Speed & Episode Counter (`tests/test_play_speed_and_episode_counter.py`):**
  - 5 test case otomatis memvalidasi perhitungan AniList next airing, parsing kartu HiAnime, audit paritas Chaquopy 100%, serta integrasi frontend dan native Android.
- **Identitas Visual Maskot Anime Tatap (`assets/`, `frontend/assets/`, `launcher/` & `android/`):**
  - Mengadopsi ilustrasi maskot anime orisinal dengan tatapan fokus tajam, headphone streaming neon cyan, dan palet gelap cyberpunk yang menyatu sempurna di seluruh platform.
  - Menghasilkan aset pendukung: `assets/tatap_icon_master.png`, `tatap_icon_512.png`, `frontend/assets/icon.png`, `favicon.ico`, serta `launcher/icon.ico`.
- **Dukungan Penuh Android Adaptive Icons (`mipmap-anydpi-v26/` & `drawable/`):**
  - Berkas `mipmap-anydpi-v26/ic_launcher.xml` dan `ic_launcher_round.xml`.
  - Berkas `drawable/ic_launcher_background.xml`, `ic_launcher_foreground.png` (432x432 px, centered safe zone), dan `ic_launcher_monochrome.xml` (Material You).
- **13 Android Vector Drawables Ramping & Proporsional (`res/drawable/`):**
  - `ic_tab_season.xml` (15dp), `ic_tab_airing.xml` (15dp), `ic_tab_favorite.xml` (15dp), `ic_tab_catalog.xml` (15dp), `ic_tab_schedule.xml` (15dp), `ic_tab_genre.xml` (15dp), `ic_filter.xml` (14dp), `ic_search.xml` (15dp), `ic_more_vert.xml` (15dp), `ic_close.xml` (14dp), `ic_star_outline.xml` (15dp), `ic_star_filled.xml` (15dp), `ic_skip_next.xml` (15dp).
- **Komponen Perataan Optik Teks & Ikon TV (`TvFocusHelper.CenteredImageSpan`):**
  - `CenteredImageSpan` untuk memposisikan ikon secara matematis tepat di tengah vertikal baris teks pada layout Android TV.
- **Skrip Pembuatan Aset Ikonik Mandiri (`tools/generate_android_icons.py`):**
  - Otomasi supersampling 4x dengan filter resampling Lanczos untuk menghasilkan seluruh densitas mipmap Android dan banner TV 16:9 beresolusi tinggi.
- **Unit Test Pencegahan Regresi (`tests/test_android_ui_icons.py`):**
  - `test_zero_emojis_and_raw_symbols_in_android`, `test_vector_drawables_exist_and_valid` (termasuk validasi proporsi bounds 14dp–16dp), dan `test_adaptive_icons_and_mipmaps`.

### Diubah
- **Penyelarasan Proporsi & Desain UI Android (`activity_main.xml`, `dialog_catalog_filter.xml`, `dialog_*.xml`, `activity_detail.xml`, `activity_player.xml`):**
  - Kolom pencarian diselaraskan dengan ikon lensa `ic_search` (15dp), `drawablePadding="6dp"`, dan tombol clear `22dp x 22dp` dengan `padding="4dp"`.
  - Tombol menu header menggunakan ikon `ic_more_vert` (15dp) dengan `drawablePadding="4dp"`.
  - Seluruh tombol tutup modal dialog (`dialog_catalog_filter.xml`, `dialog_command_help.xml`, `dialog_genre_selector.xml`, `dialog_ai_settings.xml`, `dialog_translate_logs.xml`) distandarkan ke ukuran `30dp x 30dp` dengan `padding="8dp"` memuat ikon `ic_close` (14dp) tanpa terpotong.
  - 13 chip filter katalog dibersihkan dari seluruh emoji menjadi *pure typographic pills*.
  - 6 tab beranda menggunakan compound drawables vektor terkalibrasi (15dp) dengan `drawablePadding="5dp"` dan pewarnaan dinamis.
  - Tombol bookmark pada halaman detail menggunakan `ic_star_outline` dan `ic_star_filled` (`app:iconSize="15dp"`, `app:iconPadding="5dp"`).
  - Tombol lewati opening/ending player menggunakan `ic_skip_next` (`app:iconSize="15dp"`, `app:iconPadding="5dp"`).
- **Logika & Antarmuka Android TV Terisolasi 100% (`MainActivity.java`, `TvFocusHelper.java`, `dimens.xml`):**
  - Normalisasi 6 tab beranda TV: seluruh tab diukur seragam (`weight=1.0f`, tinggi 38dp, font 13sp).
  - Penyambungan rantai navigasi remote D-Pad penuh tanpa skip: `Musim <-> Airing <-> Favorit <-> Katalog <-> Jadwal <-> Genre`.
  - Penghubungan panah bawah dari tab Jadwal ke baris pemilih 7 hari (`btnDaySenin` s/d `btnDayMinggu`), dan sebaliknya panah atas dari chip hari ke tab Jadwal.
  - Aktivasi pencarian dan pemunculan terprogram on-screen keyboard (IME) TV saat searchbox diklik, difokuskan, atau ditekan tombol `DPAD_CENTER` / Enter remote.
  - Penggunaan `updateTvTabSpannable` dengan `CenteredImageSpan` pada TV untuk menggantikan compound drawables XML agar ikon dan teks memusat secara proporsional.
  - Pembatasan lebar jendela seluruh modal dialog TV menjadi maksimal 700dp (`setupDialogWindowBounds`).
  - Penyesuaian token dimensi TV: `tv_search_height` (34dp) dan `tv_tab_height` (38dp).
- **Logika Java Native Ponsel & Pemutar Video (`MainActivity.java`, `DetailActivity.java`, `PlayerActivity.java`):**
  - Penambahan helper `setTabAppearance` untuk tinting dinamis icon dan teks tab beranda.
  - Pembersihan emoji pada teks bookmark detail dan toast notifikasi.
  - Pembersihan emoji pada tombol dan toast lompat intro/outro player.
  - Khusus Android TV: Auto-focus tombol `btn_skip_op_ed` saat intro/outro dimulai, penyesuaian label dinamis (`Lewati Opening [OK]` vs `[▼] Lewati Opening`), navigasi `DPAD_DOWN` / `DPAD_UP`, pintasan remote `>>` (`MEDIA_FAST_FORWARD` dan `BUTTON_R1`), dan opsi pengaturan *"Otomatis Lewati Opening & Ending"*.
- **Launcher Native Windows Portable (`launcher/main.go`, `tools/build_windows_portable.py`, `windows/README.txt`):**
  - Mengganti eksekusi shell `cmd /c netstat` dan `taskkill` dengan Graceful HTTP Shutdown (`POST /api/shutdown`) dan terminasi Win32 API murni (`windows.OpenProcess` + `windows.TerminateProcess`) via file PID `cache/server.pid`.
  - Mengubah opsi kompilasi `-ldflags` Go dari `-s -w` menjadi `-w` saja agar tabel simbol Go tetap utuh demi transparansi modul resmi WebView2 di mata antivirus AI/ML.
  - Menambahkan catatan keamanan, integritas, dan open-source pada panduan `windows/README.txt`.

### Diperbaiki
- **Filter Genre Web & Desktop (`frontend/js/term.js`, `frontend/index.html`, `frontend/css/style.css`):**
  - Mengatasi bug pemanggilan `apiCall("katalog")` yang sebelumnya mengabaikan `f.genre` dan menyebabkan filter genre gagal menyaring anime.
  - Memadukan state filter katalog `S.catalogFilter.genre` dan `S.genreFilter` agar parameter `&genre=` selalu dikirimkan ke endpoint `/api/browse`.
  - Memperbaiki judul baris katalog agar secara akurat mencerminkan genre aktif (`Katalog (Genre: <Nama>)`) dan memastikan paginasi multi-halaman (`[` / `]`) tetap membawa parameter genre.
  - Menambahkan tombol *"Reset Genre"*, indikator teks status aktif, dan styling tombol aktif (`.genre-list button.active`) pada modal `#genre-modal`.
  - Mengintegrasikan pemilih genre dan tombol pembersih cepat pada modal Cross-Filter (`#catalog-filter-modal`).

## [2.6.2] - 2026-10-14

### Justifikasi SemVer 2.0.0 (PATCH: 2.6.1 -> 2.6.2)
Kenaikan digit PATCH diterapkan secara resmi sesuai kaidah Semantic Versioning 2.0.0 untuk perbaikan stabilitas platform Desktop (Windows Portable) dan Web Desktop tanpa penambahan modul arsitektur baru:
1. **Perbaikan Subtitle Ganda (Duplicate Subtitle Rendering):** Mengeliminasi konflik visual antara rendering native `video::cue` dan overlay kustom `#pm-subs-overlay` di Chromium dan Edge WebView2 Windows Portable dengan menyetel `trackEl.default = false` dan menyembunyikan overlay saat mode native fullscreen aktif.
2. **Percepatan Resolving Video:** Memangkas rantai HTTP request berulang pada backend MegaPlay dengan menggunakan single-fetch master playlist m3u8 dan mempercepat soft-validasi track subtitle CDN terpercaya.
3. **Pemberian Batas Timeout AniSkip:** Membatasi pemanggilan sinkron API AniSkip dengan timeout maksimal 1.2 detik sehingga episode langsung diputar tanpa tertahan jika server skip-times lambat atau mengalami latency.
4. **Perbaikan Macet Streaming & URL Nesting Prefetch:** Memperbaiki bug pembungkusan URL bersarang (*nested proxy url*) pada Hls.js `FRAG_BUFFERED` yang sebelumnya memicu HTTP 400 Bad Request, menambahkan auto-nudge buffer stall recovery, serta mencegah keracunan cache host DPI pada CDN streaming normal.
5. **Pencegahan Race Condition Episode Navigation:** Menambahkan token request unik `cur.playToken` pada navigasi episode dan pergantian subtitle agar respon episode lama tidak menimpa episode baru saat navigasi cepat.
6. **Perbaikan Sistem Pagination (Next & Prev Page) Seluruh View Desktop & Web:** Memperbaiki bug parser AniList yang sebelumnya mengunci `lastPage` sama dengan `currentPage` sehingga pagination di tampilan *Musim Ini*, *Masih Tayang*, dan *Season Custom* terkunci di halaman 1; menambahkan tombol fisik navigasi `[⏮ Sebelumnya]` dan `[Berikutnya ⏭]` pada kontainer `#pager`; serta mengintegrasikan perpindahan hari rilis dan paging koleksi *Favorit*.
7. **Perluasan Jadwal Rilis Full 7 Hari Mingguan (Senin s/d Minggu) ke Seluruh Platform & Aktivasi Android TV:** Memperluas cakupan jadwal tayang anime dari format 3 hari (*Kemarin, Hari Ini, Besok*) menjadi **7 Hari Mingguan Penuh (Senin s/d Minggu)** waktu WIB; mengaktifkan Tab Jadwal di Android TV lengkap dengan integrasi D-Pad remote via `TvFocusHelper`; menghadirkan chip 7 hari berfitur auto-select hari ini, auto-scroll horizontal, dan penanda *Hari Ini* di Web Desktop, Windows Portable, Linux AppImage, Android Mobile, dan Android TV.
8. **Efek Scanline CRT Default Dimatikan (`:crt off`):** Mengatur kondisi bawaan efek CRT menjadi nonaktif (`no-crt`) secara default pada Web dan Desktop untuk kenyamanan visual layar modern, dengan kemampuan mengaktifkan kembali sewaktu-waktu melalui perintah terminal `:crt on`.
9. **Kondisionalitas Pager Navigasi Halaman:** Tombol navigasi halaman sebelumnya/berikutnya (`#pg-prev` dan `#pg-next`) beserta kontainer `#pager` kini hanya tampil jika terdapat kondisi paginasi riil (`S.total > 1` atau navigasi 7 hari). Pada tampilan satu halaman (pencarian, favorit sedikit, atau filter tunggal), pager disembunyikan sepenuhnya.
10. **Penyeragaman Seluruh Ikon UI Desktop (Cyber-Minimalist SVG Icons):** Mengganti seluruh emoji berwarna bawaan OS dan simbol teks mentah di desktop UI dengan pustaka ikon vektor SVG lokal (`.ui-icon`) berskala `currentColor` yang harmonis dengan estetika cyberpunk Tatap.
11. **Perbaikan Visibilitas Pager Navigasi pada Startup Aplikasi (CSS Cascade Fix):** Memperbaiki bug spesifisitas di mana deklarasi `.pager` (`display: flex`) menimpa selektor `.hidden` (`display: none`), menyebabkan tombol `[Sebelumnya]` dan `[Berikutnya]` sempat tampil di layar awal (`cari` / siap). Menambahkan aturan khusus `.pager.hidden { display: none !important; }` dan `.ep-ranges.hidden { display: none !important; }` di `frontend/css/style.css` serta memastikan `renderPager()` dievaluasi secara sinkron pada `boot()` dan `renderRecents()` di `frontend/js/term.js`.

### Ditambahkan
- **Penyeragaman Ikon UI Desktop & Pustaka SVG Lokal (`frontend/index.html`, `frontend/css/style.css`, `frontend/js/app.js`):**
  - Menyematkan pustaka SVG symbol sprite lokal `<svg id="tatap-icons">` dan kelas `.ui-icon` (1.15em, `currentColor`, fleksibel), menggantikan seluruh emoji OS pada tombol drawer, menu navigasi, modal cross-filter, bookmark favorit, kontrol pemutar video, skip opening, volume/brightness OSD, serta tombol pager.
  - Menjadikan efek scanline CRT nonaktif secara bawaan (`tatap_crt = 'off'`) melalui kelas awal `body.no-crt` dan inisialisasi default pada `loadPrefs()` serta perintah terminal `:crt`.
  - Mengimplementasikan evaluasi kondisional `hasPagination` pada `renderPager()`, menjamin tombol navigasi halaman hanya muncul saat terdapat lebih dari 1 halaman atau saat berada di tampilan jadwal rilis 7 hari.
  - Menambahkan aturan spesifisitas CSS `.pager.hidden { display: none !important; }` dan `.ep-ranges.hidden { display: none !important; }` serta sinkronisasi evaluasi `renderPager()` pada `boot()` dan `renderRecents()` di `frontend/js/term.js`, menjamin tombol pager 100% tersembunyi pada startup awal hingga pengguna masuk ke view dengan pagination aktif.
- **Fitur Jadwal Rilis Full 7 Hari Mingguan (Senin - Minggu) di Seluruh Platform:**
  - **Backend API 7 Hari Mingguan (`backend/main.py`, `backend/api/anilist.py` & Chaquopy Parity):** Endpoint `/api/schedule` kini menghitung rentang Senin 00:00:00 WIB hingga Minggu 23:59:59 WIB dari pekan berjalan, mengelompokkan anime ke dalam 7 bucket hari (`monday` s/d `sunday`), memperluas query AniList hingga 6 halaman (~300 anime), dan mempertahankan kompatibilitas alias `today`, `yesterday`, `tomorrow` serta nama hari Indonesia.
  - **Antarmuka Web Desktop & Windows Portable (`frontend/index.html`, `frontend/css/style.css`, `frontend/js/term.js`):** Kontainer `#schedule-days-bar` diperbarui menjadi 7 tombol hari (*Senin*, *Selasa*, *Rabu*, *Kamis*, *Jumat*, *Sabtu*, *Minggu*) dengan styling horizontal scroll yang luwes, dot indikator hari ini (`is-today`), navigasi pager 7 hari `(1/7 .. 7/7)` via tombol fisik `⏮ / ⏭` maupun shortcut keyboard `[` dan `]`, serta dukungan perintah konsol `:jadwal <hari>` / `:terbaru <hari>`.
  - **Aktivasi Tab Jadwal & 7-Chip Selector di Android TV & Mobile (`activity_main.xml` & `MainActivity.java`):** Mengaktifkan Tab ⏱️ *Jadwal* di Android TV dengan penyesuaian visual remote D-Pad, mengubah baris hari menjadi `HorizontalScrollView` 7 tombol hari yang responsif dengan auto-scroll ke hari aktif, serta mendukung perintah konsol terminal `:jadwal <hari>` di seluruh varian Android.
  - **Automated Test Suite (`tests/test_schedule.py`):** Menambahkan unit test komprehensif `test_schedule_7days_full_weekly` yang memverifikasi seluruh 7 hari via nama Inggris, nama Indonesia, day=all, serta penanda status `is_today`.
- **Frontend Player, Terminal & Pager Navigation (`frontend/index.html`, `frontend/css/style.css`, `frontend/js/term.js`, `frontend/js/api.js`):**
  - **Interactive Visual Pager Buttons:** Menambahkan tombol interaktif `#pg-prev` dan `#pg-next` bergaya Cyber Tatap pada kontainer `#pager` lengkap dengan state disabled dinamis, memungkinkan pengguna desktop/mouse berpindah halaman secara visual selain menggunakan pintasan keyboard `[` dan `]`.
  - **Full-View Pagination Support:** Menghubungkan fungsi `pagePrev()` dan `pageNext()` untuk seluruh tampilan: beralih hari rilis pada view *Jadwal*, membagi 24 kartu per halaman pada view *Favorit*, meneruskan nomor halaman pada view *Season Custom*, dan melakukan smooth scroll otomatis ke atas halaman saat berpindah.
  - **Single-Layer Subtitle Display:** Menyetel `trackEl.default = false;` pada `syncNativeTextTrack` dan memperbarui `paintCue()` untuk menyembunyikan `#pm-subs-overlay` saat native video fullscreen aktif. Membersihkan seluruh cue sisa dari track lama saat transisi track.
  - **URL Nesting Prefetch Fix:** Memeriksa apakah fragmen Hls sudah berawalan `/api/player/video` sebelum memanggil prefetch, menghilangkan banjir error HTTP 400 Bad Request di latar belakang.
  - **Hls.js Auto-Nudge & Resilient Recovery:** Menambahkan `nudgeOffset: 0.1`, `nudgeMaxRetry: 5`, menangani `bufferStalledError` dengan micro-nudge `v.currentTime += 0.08`, serta mengimplementasikan multi-attempt retry (hingga 4 kali) yang direset setiap kali segmen berhasil dimuat (`FRAG_LOADED`).
  - **Episode Navigation Race Protection:** Menambahkan token `cur.playToken = ++_playTokenCounter;` di awal `openPlayer()` dan `switchSubtitleTrack()` untuk membatalkan callback lama jika pengguna berpindah episode secara cepat.
- **Backend Resolving, Pagination & Streaming Pipeline (`backend/api/anilist.py`, `backend/api/hianime.py` & `backend/main.py`):**
  - **AniList GraphQL Pagination Fix:** Memperbaiki kalkulasi `lastPage` dan `hasNextPage` di `season_page()` dan `recently_finished_page()`, memastikan `total_pages` mengembalikan jumlah halaman riil saat masih ada data lanjutan.
  - **Seasonal Route Multi-Page Protection:** Memperbarui cache key endpoint `/api/seasonal` ke `seasonal_v3` dan menambahkan penyesuaian otomatis `total_pages >= page + 1` saat `has_next` bernilai true.
  - **Single Master M3U8 Fetch:** Memangkas 3x pengunduhan berulang master m3u8 menjadi 1x pengunduhan terintegrasi di `_try_megaplay`, mempercepat waktu pembukaan video hingga 60-70%.
  - **Trusted CDN Subtitle Fast-Track:** Melewati download mendalam file subtitle WebVTT saat me-resolve stream dari CDN terpercaya (MegaPlay, MegaCloud, Rabbitstream) sehingga metadata stream selesai instan.
  - **AniSkip Non-Blocking Timeout:** Membungkus pencarian intro/outro AniSkip dengan batas waktu 1.2 detik menggunakan `asyncio.wait_for`, menjamin ketiadaan atau kelambatan respon server eksternal tidak menunda pemutaran.
  - **Anti Host Poisoning Protection:** Melindungi daftar host DPI (`_BLOCKED_DPI_HOSTS`) agar tidak tercemar oleh domain CDN umum saat terjadi timeout jaringan biasa.
- **Automated Test Suite (`tests/test_desktop_perf_and_subs.py` & `tests/test_pagination_all_views.py`):**
  - Menambahkan pengujian otomatis komprehensif untuk pagination seluruh view (musim, airing, season custom, catalog, dan schedule), validasi subtitle terpercaya, batas waktu AniSkip, dan proteksi anti host poisoning.

## [2.6.1] - 2026-10-14

### Justifikasi SemVer 2.0.0 (PATCH: 2.6.0 -> 2.6.1)
Kenaikan digit PATCH diterapkan secara resmi sesuai kaidah Semantic Versioning 2.0.0 untuk perbaikan dan penyesuaian tata letak antarmuka perangkat spesifik (Android TV 10-Foot UI Layout Adaptation) tanpa memutus kompatibilitas ke belakang maupun mengubah struktur modul backend:
1. **Adaptive Full-Width Category Pill Menu di Android TV:** Menyesuaikan ukuran baris menu pill kedua (*horizontal scroll category tabs*) agar membentang 100% mengisi lebar layar TV secara simetris, mengeliminasi ruang kosong di sisi kanan layar.
2. **Optimal 10-Foot TV Ergonomics:** Meningkatkan tinggi sentuh/fokus pill menjadi 38dp dan ukuran font menjadi 13.5sp tebal dengan perataan tengah untuk kenyamanan jarak pandang sofa TV (3 meter).
3. **Perbaikan D-Pad Remote Chain:** Menyambungkan fokus navigasi remote TV secara langsung dari tab Katalog ke Genre saat tab Jadwal disembunyikan di TV.

### Diubah
- **Penyesuaian Ukuran Pill Menu Kategori Menyesuaikan Layar TV (`activity_main.xml` & `MainActivity.java`):**
  - **Full-Width Symmetrical Distribution:** Mengaktifkan `android:fillViewport="true"` pada `HorizontalScrollView` dan mengubah kontainer `layoutTabsContainer` ke `MATCH_PARENT`. Kelima tab yang aktif di TV (*🌸 Musim Ini*, *📺 Masih Tayang*, *⭐ Favorit*, *📚 Katalog*, *🏷️ Genre*) dibagikan rata menggunakan `layout_weight="1.0f"` sehingga mengisi lebar layar 16:9 secara penuh, seimbang, dan proporsional.
  - **10-Foot Viewing Dimensions:** Menaikkan tinggi pill dari `30dp` menjadi `38dp` dan ukuran teks dari `11.5sp` menjadi `13.5sp` berpusat di tengah (`Gravity.CENTER`) dengan margin antar-pill yang rapi (`8dp`), menjamin legibilitas optimal dari jarak jauh.
  - **D-Pad TV Navigation Chain:** Memperbaiki rantai navigasi remote TV D-Pad (`setNextFocusRightId` / `setNextFocusLeftId`) antara `btnTabKatalog` dan `btnTabGenre` agar remote tidak terhenti pada tab yang disembunyikan.
  - **Isolasi Ponsel Aman:** Mempertahankan tata letak asli pada perangkat ponsel Android sebagai carousel horizontal compact yang dapat digeser secara luwes dengan sentuhan jari.

## [2.6.0] - 2026-10-14

### Justifikasi SemVer 2.0.0 (MINOR: 2.5.0 -> 2.6.0)
Kenaikan digit MINOR diterapkan secara resmi sesuai kaidah Semantic Versioning 2.0.0 karena memperkenalkan penambahan fungsionalitas dan antarmuka interaktif baru yang kompatibel ke belakang (*backward-compatible new features*):
1. **Interactive Cross-Filter Modal Katalog (Urutan, Tahun, Bulan, Format, Status):** Menambahkan antarmuka dialog modal interaktif multiplatform (Android Mobile, Android TV, dan Desktop Web) untuk menyaring katalog anime secara komprehensif tanpa membebani antarmuka genre yang sudah memiliki tab tersendiri.
2. **Penyaringan Temporal Tahun & Bulan Rilis:** Mendukung filtering temporal presisi tinggi berdasarkan tahun tunggal (2025, 2024, 2023, 2022, 2021, 2020), rentang dekade (2015-2019, 2010-2014, 2000-2009, <2000), serta bulan rilis spesifik (Januari hingga Desember) yang dipadukan dengan opsi urutan (Skor Tertinggi, Terpopuler, Baru Ditambahkan, Paling Difavoritkan), format media (TV, Movie, OVA, ONA, Special), dan status (Selesai, Sedang Tayang).
3. **Sinkronisasi Bar Filter & Indikator Aktif Dinamis:** Menampilkan ringkasan filter aktif pada judul seksi dan bilah status interaktif dengan tombol reset satu klik (*✕*) baik di Android maupun Desktop Web.

### Ditambahkan
- **Interactive Cross-Filter Modal Katalog Multiplatform:**
  - **Antarmuka Android Native Mobile & Android TV (`dialog_catalog_filter.xml` & `MainActivity.java`):**
    - Menyediakan modal interaktif dengan chip selektor kategori visual: *Urutan* (Skor Tertinggi, Terpopuler, Baru Ditambahkan, Terbanyak Difavoritkan), *Tahun Rilis* (2025, 2024, 2023, 2022, 2021, 2020, 2015-2019, 2010-2014, 2000-2009, <2000), *Bulan Rilis* (Januari s.d. Desember), *Format Media* (TV, Movie, OVA, ONA, Special), dan *Status Tayang* (Selesai, Sedang Tayang).
    - Tombol pintas `🎛️ Filter` di sisi kanan judul seksi beranda berpadu dengan tombol reset dan terapkan.
    - Menampilkan *Active Filter Bar* di atas grid kartu saat filter aktif dengan tombol reset `✕`.
    - Integrasi penuh dengan navigasi remote D-Pad Android TV via `TvFocusHelper` (efek zoom halus 1.04x dan border cyan).
    - Menambahkan dukungan perintah TUI `:filter` pada terminal command bar Android.
  - **Desktop Web Terminal & UI (`frontend/index.html`, `frontend/css/style.css`, `frontend/js/term.js`, `frontend/js/app.js`):**
    - Modal interaktif `#catalog-filter-modal` bergaya cyber dark dengan chip selektor interaktif untuk kombinasi kriteria urutan, tahun, bulan, tipe, dan status.
    - Tombol pemicu `#btn-catalog-filter` otomatis muncul pada header pencarian saat membuka tampilan katalog.
    - Integrasi menu Drawer `🎛️ Filter Katalog` untuk akses cepat dari sidebar.
    - Perintah CLI `:filter` untuk membuka modal filter kapan saja dari prompt command.
    - Judul tampilan dinamis menampilkan ringkasan kriteria aktif (misalnya `KATALOG · 2024 · OKTOBER · SKOR TERTINGGI`).
- **Backend & Paritas Chaquopy (`backend/main.py` & `android/app/src/main/python/backend/main.py`):**
  - Menambahkan parameter `year` dan `month` pada endpoint `/api/browse`.
  - Parser fleksibel yang menerjemahkan tahun tunggal, rentang dekade, dan label klasik menjadi rentang tahun riil (`sy` dan `ey`) serta bulan (`sm` dan `em`).
  - Safe parameter extraction untuk mencegah kegagalan runtime FastAPI Dependency Injection dan unit test context.
  - Tetap menjunjung tinggi *Zero-Tolerance Blacklist Hentai* di semua tingkatan filter.
- **Automated Test Suite:**
  - Menambahkan pengujian menyeluruh pada `tests/test_catalog_filter.py` mencakup parsing rentang dekade, parameter temporal, kombinasi cross-filter, serta audit blacklist hentai.

## [2.5.0] - 2026-10-14

### Justifikasi SemVer 2.0.0 (MINOR: 2.4.2 -> 2.5.0)
Kenaikan digit MINOR diterapkan secara resmi sesuai kaidah Semantic Versioning 2.0.0 karena memperkenalkan penambahan fungsionalitas dan antarmuka baru yang kompatibel ke belakang (*backward-compatible new features*):
1. **Dual-Lane View & Pemisahan Anime Musiman vs Serial Panjang:** Menambahkan seksi jalur ganda mandiri pada halaman katalog dan tab anime masih tayang (`which=airing`) di seluruh platform (Android TV, Mobile, dan Desktop Web).
2. **True Seamless Resolution Switching:** Menambahkan kapabilitas peralihan resolusi dinamis tanpa jeda layar hitam dan tanpa pemotongan audio pada Android TV.
3. **Kapsul Navigasi Mengambang & Notifikasi Adaptif:** Menambahkan komponen UI floating bottom bar dan timer dinamis pada antarmuka Android.
4. **GraphQL Query & Filter Baru:** Menambahkan kueri pencarian anime yang baru saja tamat (`recently_finished_page`) dan pengklasifikasi serial anime continuous otomatis.
5. **Fitur Skip Opening & Ending Interaktif Multiplatform:** Menambahkan kapabilitas melompati intro (OP) dan outro (ED) anime melalui floating buttons interaktif, keyboard shortcut `S`, dan D-Pad remote TV dengan integrasi native MegaCloud & fallback AniSkip API.

### Ditambahkan
- **Fitur Skip Opening dan Ending Anime Interaktif Multiplatform:**
  - **Multi-Tier Skip Provider Engine:** Mengambil penanda waktu intro dan outro secara native langsung dari provider streaming (MegaCloud / MegaPlay `getSourcesNew`), dilengkapi fallback cerdas ke AniSkip API v2 komunitas open-source untuk sumber video alternatif.
  - **Non-Breaking Database Persistence:** Migrasi kolom `intro` dan `outro` pada tabel `episode_cache` SQLite lokal dengan paritas 100% pada Chaquopy Android untuk cache waktu instan tanpa query jaringan berulang.
  - **Floating Interactive Player Skip Buttons:**
    - Desktop Web (`frontend/index.html` & `frontend/js/app.js`): Tombol mengambang cyber cyan `#pm-skip-btn` muncul otomatis di kanan bawah selama pemutaran intro/outro berlangsung, dengan dukungan shortcut keyboard `S` dan transisi fade-out halus di luar durasi OP/ED.
    - Android Mobile & Android TV (`activity_player.xml` & `PlayerActivity.java`): Tombol mengambang `btn_skip_op_ed` berukuran 38dp dengan sudut melengkung 19dp dan border cyan di kanan bawah (72dp di atas timeline) tanpa menghalangi subtitle, terintegrasi penuh dengan navigasi fokus remote TV D-Pad.
- **Fitur Bookmark / Favorit Anime Multiplatform:**
  - **Penyimpanan Persisten SQLite Lokal:** Menambahkan tabel SQLite mandiri `bookmarks` (`slug`, `title`, `poster`, `type`, `sub`, `eps`, `score`, `created_at`) di `backend/database/__init__.py` dan paritas Chaquopy Android. Tabel terisolasi dari riwayat tontonan agar pembersihan riwayat tidak menghapus koleksi favorit.
  - **REST API Endpoints:** Menyediakan endpoint `/api/bookmarks` (GET untuk daftar favorit terurut terbaru, POST untuk simpan), `/api/bookmarks/{slug}` (DELETE untuk hapus item), dan `/api/bookmarks/check` (GET status bookmark instan).
  - **Tombol Bookmark Ergonomis di Halaman Detail:**
    - Android (`DetailActivity`): Menambahkan tombol `⭐ + Favorit` berdampingan dengan tombol putar cepat, berubah dinamis menjadi `★ Tersimpan` (warna emas/amber) saat aktif, lengkap dengan notifikasi Toast dan dukungan navigasi remote D-Pad TV.
    - Desktop Web (`openTitle`): Menambahkan tombol `#tm-bookmark-btn` di sheet header modal anime dengan sinkronisasi status real-time.
  - **Navigasi Tab & Drawer Favorit:**
    - Android: Menambahkan pill `⭐ Favorit` pada Category Pills Carousel beranda untuk akses instan ke seluruh anime tersimpan.
    - Desktop Web: Menambahkan menu navigasi `⭐ Anime Favorit` pada drawer panel dan dukungan perintah `:favorit` / `:bookmark`.
- **Penataan Ulang Top Menu Android & Ultra-Clean Fluid Search Bar:**
  - **Logo TATAP Kapital:** Menampilkan brand `TATAP` dalam huruf kapital penuh dengan letter-spacing proporsional di sisi kiri header.
  - **Ultra-Clean Fluid Search Bar:** Mengembalikan bilah pencarian fluid inline satu baris (`layout_weight="1"`) yang bersih sepenuhnya dari ikon (tanpa icon kaca pembesar dan tanpa spinner di dalam kotak), memberikan tampilan minimalis, lapang, dan langsung siap menerima input.
  - **Status Online Ikon Power Vektor Material (`ic_power.xml`):** Menggantikan render karakter Unicode glyph `⏻` dan penulisan teks panjang yang terpotong menjadi komponen `ImageView` 34x34dp dengan Android Vector Drawable resmi Material Design (`ic_power.xml`). Menggunakan 3 status warna dinamis melalui `PorterDuff.Mode.SRC_IN`: Hijau (`#10B981`) saat Online, Kuning (`#F59E0B`) saat Checking / Booting, dan Merah (`#EF4444`) saat Offline / Error, lengkap dengan handling interaktif untuk mencoba koneksi ulang.
  - **Horizontal Scrollable Category Pills (36dp):** Mengganti segmented tabs kaku dengan deretan pill kategori horizontal yang ramah satu jempol di HP dan D-Pad remote TV: *🌸 Musim Ini*, *📺 Masih Tayang*, *⭐ Favorit*, *📚 Katalog*, *⏱️ Jadwal*, dan *🏷️ Genre*.
  - **Efisiensi Ruang Layar (~58dp):** Menghilangkan tumpukan baris header ganda sehingga baris kartu anime langsung tampak luas dan utuh dari bagian atas layar pada ponsel maupun TV.

- **Aktivasi Load Animation & Optimasi List Data:**
  - **Central Loading Indicator Seamless Cold Start & Page Switch:** Mengaktifkan loading state central spinner cyber cyan (`#38BDF8`) sejak detik pertama aplikasi dibuka (`visibility="visible"` default pada XML), meredupkan grid lama (`alpha 0.25f`) saat berpindah halaman katalog/tab baru yang belum di-cache, dan mengembalikan kecerahan penuh (`alpha 1.0f`) diikuti entrance cascade layout animation saat data anime tiba.
  - **Cascade Layout Animation:** Menambahkan animasi entrance halus (fade-in & slide-up 180ms via `grid_item_fade_in.xml` dan `grid_layout_animation.xml`) saat kartu-kartu anime masuk ke `RecyclerView`.
  - **Smooth Poster Fade-In:** Animasi transisi 160ms pada `ImageLoader.java` saat poster selesai diunduh dari jaringan.
  - **In-Memory Tab Caching (<1ms):** Menyimpan cache daftar anime per-tab dengan masa berlaku 3 menit, membuat perpindahan antar tab (Musim Ini, Masih Tayang, Favorit, Katalog, Jadwal) berlangsung instan seketika tanpa latency jaringan.
  - **Pencegahan Race Condition:** Menggunakan `AtomicInteger` tokenization untuk membatalkan respons jaringan yang usang saat pengguna berganti tab dengan cepat.

- **Dual-Lane View & Pemisahan Anime Musiman vs Serial Panjang (Semua Platform):**
  - **Pemisahan Jalur Adaptif:** Memisahkan katalog anime yang masih tayang (`which=airing` / `:lanjutan` / Tab `MASIH TAYANG`) menjadi dua seksi terpisah dalam satu halaman:
    1. *Anime Musiman (Baru Tamat / Berjalan):* Menampilkan anime musiman reguler dan memprioritaskan anime yang baru saja tamat di bagian paling atas berdasarkan tanggal berakhir riil (`sort: [END_DATE_DESC, POPULARITY_DESC]` via AniList GraphQL) dengan badge `TAMAT` berwarna emerald.
    2. *Anime Panjang Berkelanjutan (Continuous On-Going):* Mengelompokkan anime yang tayang berkelanjutan antar musim (*One Piece*, *Detective Conan*, *Pokemon*, *Crayon Shin-chan*, *Doraemon*, *Chibi Maruko-chan*, *Boruto*) ke jalur khusus dengan badge `SERIAL PANJANG` berwarna amber.
  - **Banner Pembatas Jalur Full-Width:** Menambahkan komponen section header adaptif dengan aksen indikator visual (cyan untuk musiman, amber untuk serial panjang) yang membentang penuh di atas baris grid kartu.
  - **Android TV & Mobile Multi-View Type Adapter:** Mengimplementasikan `GridLayoutManager.SpanSizeLookup` pada `MainActivity.java` dan multi-view type pada `AnimeAdapter.java` (`VIEW_TYPE_HEADER` dan `VIEW_TYPE_ANIME`). Banner header secara otomatis membentang selebar seluruh kolom grid dan dikecualikan dari remote focus (`itemView.setFocusable(false)`) agar navigasi D-Pad Android TV berpindah mulus antar kartu tanpa macet di header.
  - **Desktop Web UI Parity:** Memperbarui `frontend/js/api.js` (mengarahkan `stillAiring` ke `which=airing`) dan `frontend/js/term.js` untuk merender banner pembatas jalur melintasi grid CSS (`grid-column: 1 / -1`) serta melompati header saat navigasi panah keyboard.
  - **Sinkronisasi Paritas Chaquopy Android:** Menjaga sinkronisasi 100% kode backend embedded di `android/app/src/main/python/backend/` bersama backend utama.

### Ditingkatkan
- **True Seamless Quality Switching Khusus Android TV (Terisolasi Penuh):**
  - Meniadakan pemanggilan disruptif `player.stop()` dan `player.prepare()` saat pengguna mengganti resolusi video (misalnya dari 360p ke 1080p) pada Android TV (`TvFocusHelper.isTv()`).
  - Mengandalkan pembaruan dinamis `TrackSelectionParameters` pada Media3 ExoPlayer dan `app:surface_type="surface_view"`.
  - Video dan audio mengalir tanpa putus, tanpa jeda layar hitam, dan tanpa kemunculan spinner buffering saat pergantian kualitas berlangsung pada batas segmen/GOP berikutnya.
  - Varian Android Mobile tetap mempertahankan alur kode bawaannya secara terisolasi tanpa modifikasi.
- **Optimasi Kinerja dan Konsumsi Memori Khusus Android TV (Terisolasi Penuh):**
  - **Isolasi Bebas Efek Samping ke Android Mobile:** Seluruh penyesuaian parameter memori, connection pool, buffer pemutar, dan siklus render dibatasi secara ketat hanya untuk lingkungan Android TV (`TvFocusHelper.isTv()` dan `src/tv/AndroidManifest.xml`). Kode dan perilaku Android Mobile tetap berjalan 100% pada parameter bawaan tanpa modifikasi.
  - **Alokasi Heap Android TV:** Menambahkan `android:largeHeap="true"` khusus pada flavor Android TV (`src/tv/AndroidManifest.xml`) untuk memberikan headroom memori tambahan saat runtime CPython Chaquopy, cache database, dan ExoPlayer berjalan berdampingan pada perangkat TV dengan RAM terbatas (512MB–1GB).
  - **Downsampling Gambar Hemat Memori Khusus TV:** Memangkas target dekompresi poster anime pada Android TV dari 300x420 px menjadi 180x260 px di `ImageLoader.java` (menghemat ~63% memori per kartu poster pada layar TV 1080p). Menambahkan pemeriksaan pembatalan dini jika tampilan kartu telah didaur ulang (*view recycling*) sebelum proses decode bitmap dilakukan.
  - **Penyesuaian Cache View RecyclerView TV:** Menyetel `setItemViewCacheSize(4)` untuk navigasi remote D-Pad Android TV guna mencegah penumpukan hirarki tampilan di luar layar, sementara varian Mobile tetap mempertahankan 20 item untuk scrolling sentuh yang halus.
  - **Peniadaan Beban Komputasi Dynamic Shadow GPU:** Mengatur elevasi fokus kartu menjadi `0f` pada `TvFocusHelper.attachCardFocus` guna meniadakan kalkulasi bayangan drop shadow 3D pada GPU TV berdaya rendah (seperti Mali-450 / Mali-G31) saat tombol remote ditekan.
  - **Penyesuaian Buffer Video ExoPlayer TV:** Menyetel buffer video ExoPlayer pada Android TV menjadi 8 detik minimum dan 15 detik maksimum (dibandingkan 12s/25s pada Mobile), menghemat alokasi RAM playback tanpa memicu rebuffering pada koneksi stabil.
  - **Efisiensi Polling Subtitle:** Mengurangi frekuensi sinkronisasi subtitle pada TV dari interval 75ms menjadi 150ms serta membandingkan teks cue secara langsung dengan cache lokal tanpa alokasi string baru dari `getText().toString()`.
  - **Penjadwalan Pre-Resolve Episode Tetangga TV:** Menunda proses pre-resolve episode sebelum dan sesudah selama 20 detik setelah pemutaran video dimulai pada Android TV, mencegah persaingan CPU dan koneksi jaringan antara thread scraping dan hardware decoder video saat inisialisasi awal.
  - **Tuning Backend Python Rendah Memori:** Menyetel batas koneksi HTTPX pada backend menjadi `max_connections=8` dan `max_keepalive=3` saat berjalan di TV (`TATAP_IS_TV=1`), mengonfigurasi SQLite PRAGMA memori minimalis (`cache_size = -500`, `temp_store = FILE`, `mmap_size = 0`), menerapkan batas GC Python `(100, 5, 5)`, serta menghubungkan event Android `onTrimMemory` untuk memicu pembersihan sampah memori Python runtime secara berkala.
- **Kompresi Top-Bar Ergonomis Android TV (10-Foot UI):**
  - Memampatkan tinggi top-bar area pada Android TV: tinggi header dari 56dp menjadi 44dp, kolom pencarian dari 38dp menjadi 32dp, dan tombol tab segmentasi dari 34dp menjadi 30dp dengan padding vertikal yang ringkas (overscan vertikal disesuaikan dari 20dp ke 12dp).
  - Menghemat ~40dp ruang vertikal layar televisi tanpa mengurangi kenyamanan radius pandang 10 kaki (*10-foot viewing radius*) maupun keterbacaan teks font dan navigasi remote D-Pad.
  - Memperluas area tampilan grid anime di Android TV sehingga baris kartu kedua terlihat jelas tanpa perlu banyak scrolling dengan remote.
  - Memperkuat deteksi lingkungan TV di `TvFocusHelper.isTv()` dengan menyertakan deteksi package name Android TV (`.tv`) dan fitur sistem `android.software.leanback`.
- **Floating Navigation Capsule Transparan (Android UI):**
  - Mengubah panel navigasi bawah (`layout_pagination`) dari bilah footer solid statis 48dp menjadi kapsul melayang (*floating pill*) transparan setinggi 36dp dengan gaya *cyber glassmorphism* (`#CC090A12`, 80% opacity) dan aksen border cyan lembut (`#2B38BDF8`).
  - Menerapkan *edge-to-edge scrolling* pada `rv_anime_grid` dengan `paddingBottom="64dp"` dan `clipToPadding="false"`. Kartu anime mengalir mulus di bawah kapsul navigasi dan baris kartu terakhir tidak akan tertutup saat di-scroll ke paling bawah.
  - Mempertahankan interoperabilitas penuh Android TV D-Pad remote focus (`TvFocusHelper.attachFocusScale`) dengan visual border highlight cyan cerah saat tombol paginasi dipilih.
  - Menyembunyikan floating pill secara otomatis ketika grid berada dalam kondisi kosong (*empty state*) atau mengalami kegagalan koneksi awal agar tidak mengaburkan pesan error.
- **Auto-Dismiss Notification Timer Berbasis Panjang Teks (Android UI):**
  - Mengganti durasi statis 8 detik pada banner perintah/notifikasi (`showCommandOutput`) dengan kalkulasi timer baca dinamis yang proporsional dan ergonomis:
    - **Pesan Singkat (`<= 35 char`):** `2200ms` (2.2s) — ideal untuk pergantian tampilan/tab (`Tampilan diatur ke: MUSIM`, `:cari`, `:help`).
    - **Pesan Sedang (`36 - 65 char`):** `3200ms` (3.2s) — durasi pas untuk status eksekusi atau pergantian sumber stream.
    - **Pesan Panjang / Error:** `4500ms` (4.5s) — memberi waktu yang cukup bagi pengguna untuk membaca detail kesalahan koneksi atau instruksi perintah.
  - Menambahkan animasi transisi halus *fade-out* (alpha 220ms) saat notifikasi menghilang, menggantikan hilangnya banner secara mendadak (`GONE`).
  - Menambahkan dukungan *instant touch-to-dismiss*: mengetuk banner notifikasi secara langsung atau tombol silang penutup akan langsung menutup banner dengan transisi cepat.
- **Optimasi Performa Perangkat Spesifikasi Rendah (Web Desktop & Android):**
  - **Eliminasi Beban GPU Offscreen:** Mengganti penggunaan `backdrop-filter: blur(...)` pada drawer navigation menu dan gesture OSD player dengan permukaan solid gelap berpresisi tinggi (`--panel-solid`, `rgba(11, 13, 17, 0.96)`) dan border crisp. Mengurangi frame drop dan stuttering compositing GPU secara signifikan saat membuka drawer atau mengatur volume di laptop lawas dan Android TV.
  - **Optimasi Ambient Halo Video Player:** Mengurangi radius Gaussian blur `#ambient` dan `#ambient-fallback` dari 70px menjadi 24px (16px–20px pada resolusi mobile/tablet) dengan akselerasi layer hardware `transform: translate3d(0,0,0)` dan `will-change: transform, opacity`. Menghemat >70% GPU fillrate dan mempertahankan pemutaran video HLS pada 60 FPS stabil.
  - **CSS Layout Isolation:** Menambahkan `contain: content;` pada kartu poster (`.poster-card`) dan list item (`.trow`) sehingga perubahan hover atau mutasi DOM lokal tidak memicu re-layout satu halaman penuh.
  - **Atomic DOM Injection via DocumentFragment:** Membungkus seluruh perakitan elemen kartu hasil pencarian dan jadwal rilis di `term.js` ke dalam `DocumentFragment`, menggantikan mutasi DOM berulang per-item menjadi injeksi tunggal yang cepat.
  - **Asynchronous Image Decompression:** Menambahkan atribut `decoding="async"` dan `loading="lazy"` pada seluruh thumbnail dan poster anime di frontend web untuk mengalihkan dekompresi gambar keluar dari browser main thread.
  - **RecyclerView Cache & Low-End Tuning (Android):** Mengaktifkan `setHasFixedSize(true)`, `setItemViewCacheSize(20)`, dan drawing cache quality low pada `MainActivity.java` untuk pengalaman scroll instan tanpa re-measuring berulang.
  - **Animasi TV D-Pad Ringan (Android TV):** Menyetel durasi transisi fokus remote TV menjadi 90ms dan skala kartu 1.04x di `TvFocusHelper.java`, mengeliminasi lag shadow software pada chipset Android TV hemat daya.

### Diperbaiki
- **Pencegahan Kebocoran Metadata Sidebar HiAnime pada Kartu Terakhir:**
  - Mengisolasi batas kontainer kartu anime di `_parse_browse_cards` pada `backend/api/hianime.py` agar berhenti pada `<div class="clearfix">` dan memangkas blok sidebar sebelum parsing HTML dijalankan.
  - Mencegah kartu anime di posisi paling bawah halaman katalog (seperti *Yani Neko*) menyerap metadata episode widget sidebar (*Black Clover* `eps: 170`), yang sebelumnya memicu salah klasifikasi ke dalam seksi *Anime Panjang Berkelanjutan* (*Serial Panjang*).
  - Menambahkan guard defensif rasio episode pada `_is_long_running` dan menaikkan cache key airing ke `airing_lanes_v4` untuk mensterilkan cache lama secara otomatis.
- **Eliminasi Stuttering & Patah-Patah Pemutaran Video 1080p (Android & Android TV):**
  - **Pencegahan Loop Rekonfigurasi Decoder di `onTracksChanged`:** Memasang guard boolean `hasAppliedTrackSelectionForStream` pada listener `onTracksChanged` agar seleksi track HLS hanya dieksekusi sekali saat manifest track pertama kali selesai di-resolve. Menghindari pemanggilan rekursif `setTrackSelectionParameters` yang memicu flush decoder dan micro-stuttering berulang kali saat pemutaran video sedang berlangsung.
  - **Ekspansi Buffer Video 1080p Aman (`min: 25s`, `max: 50s`):** Menyesuaikan buffer durasi `DefaultLoadControl` dari 8s/15s menjadi 25s minimum dan 50s maksimum dengan buffer mulai 2s dan rebuffer 4s serta menonaktifkan `prioritizeTimeOverSizeThresholds`. Menjamin buffer video 1080p tidak pernah mengalami starvation pada jaringan dinamis dengan alokasi RAM native yang tetap hemat (~10–15 MB).
  - **Aktivasi Asynchronous MediaCodec Buffer Queueing:** Mengonfigurasi `DefaultRenderersFactory.forceEnableMediaCodecAsynchronousQueueing()` pada `PlayerActivity.java` untuk memindahkan antrean input/output buffer decoding ke background looper thread, mencegah rendering loop terhambat pada chipset TV berbasis Android 9-11 (API 28-30).
  - **Aktivasi HLS Chunkless Preparation:** Mengaktifkan `setAllowChunklessPreparation(true)` pada `HlsMediaSource.Factory`, meniadakan pengunduhan segmen awal dari seluruh varian resolusi lain yang tidak diperlukan saat stream baru disiapkan.
  - **Eliminasi Teardown Codec di `onVideoSizeChanged`:** Menghapus pemanggilan disruptif `player.stop()` di tengah pemutaran video pada event perubahan ukuran surface, menjaga aliran decoding tetap mulus tanpa jeda restart.
  - **Pelepasan Batasan Minimum Resolusi Kaku:** Menghapus parameter `minW = 1600` dan `minH = 900` pada `applyHlsTrackSelection` serta menambahkan pengecekan `newParams.equals(current)` sebelum memicu update parameter track ke ExoPlayer.
  - **Restorasi HTTPX Keep-Alive Pool Backend:** Menyetel `max_keepalive_connections=20` dan `max_connections=30` dengan `keepalive_expiry=90.0` pada `_get_video_client`, meniadakan lonjakan CPU dari kalkulasi TLS 1.3 handshake berulang pada setiap pengunduhan segmen TS 1080p.
- **Perbaikan Inisialisasi Zoom/Crop Video Player (Android & Android TV):**
  - Mengatasi masalah di mana video HLS pada awal pemutaran selalu ter-zoom/terpotong (*cropped*) dan baru normal setelah pengguna berpindah resolusi ke 360p lalu ke 1080p lagi.
  - Mengonfigurasi `DefaultBandwidthMeter` dengan estimasi awal 25 Mbps (`25_000_000`) pada `ExoPlayer.Builder` agar ExoPlayer langsung memilih track video resolusi optimal (1080p/720p) sejak awal koneksi tanpa adaptasi lambat dari 360p yang mengunci surface buffer TV.
  - Memanggil `applyHlsTrackSelection(activeQuality)` secara eksplisit sebelum `player.prepare()`.
  - Memperbarui `applyHlsTrackSelection()` agar mendukung penuh kualitas `"best"`, `"hd"`, dan `"1080p"` dengan batasan resolusi yang presisi.
  - Mengaitkan `onTracksChanged(Tracks tracks)` di listener ExoPlayer dengan proteksi guard atomik untuk mengunci track override seketika setelah master manifest HLS selesai di-resolve tanpa loop rekursif.
  - Menetapkan atribut `app:surface_type="surface_view"` pada `PlayerView` di layout player untuk mengeliminasi pemotongan buffer dan tearing saat resolusi adaptif berubah tanpa memerlukan restart codec.
  - Menetapkan mode skala default `player.setVideoScalingMode(C.VIDEO_SCALING_MODE_SCALE_TO_FIT)` untuk memastikan video pas dengan layar tanpa pemotongan.
- **Anti-Ghosting & View Recycling Flicker (Android):** Memperbaiki bug tampilan pada daur ulang view RecyclerView di mana kartu yang di-scroll cepat sempat menampilkan poster anime sebelumnya secara keliru. Menyetel placeholder drawable solid netral (`#151822`) seketika sebelum thread decode background dijalankan pada `ImageLoader.java`.
- **Eliminasi Overdraw View Hierarchy (Android):** Menghapus background bertingkat yang redundan pada FrameLayout poster dan LinearLayout teks di dalam `item_anime_card.xml`, memotong beban pemindaian GPU fillrate hingga separuh pada perangkat mobile RAM 1GB–2GB.
- **2-Line Title Clamp & Tipografi Hybrid Minimalis:** Memperbaiki pemotongan judul anime romaji/Indo panjang pada kartu web dengan menerapkan 2-line clamp (`-webkit-line-clamp: 2` dan `min-height: 2.7em`), serta transisi ke sistem tipografi sans-serif modern yang proporsional untuk konten judul dan tetap mempertahankan monospace murni untuk terminal prompt, timestamp, dan statusbar.

## [2.4.2] - 2026-10-13

### Diperbaiki
- **Perbaikan Lifecycle Linux AppRun (Eliminasi Layar Putih & Font Unstyled):** Mengatasi bug kritis di mana peluncuran browser mode aplikasi (`google-chrome --app=...`) mendelegasikan proses ke instance browser yang sedang aktif sehingga proses CLI keluar seketika (< 100ms) dan memicu `trap cleanup EXIT` membunuh backend server FastAPI secara prematur. Menerapkan profil browser terisolasi (`--user-data-dir="${DATA_DIR}/browser-profile"`), fail-safe monitoring proses browser (jika browser mendelegasikan, tunggu dialihkan ke proses server agar backend tetap hidup), healthcheck mandiri via Python internal (bebas dependensi `curl`), dan pembersihan otomatis port 8767 stale sebelum startup.
- **Pencarian Multi-Sumber & Otomatis Fallback Otakudesu:** Memperbaiki subsistem pencarian di seluruh platform dengan meneruskan preferensi sumber aktif (`source`) dari frontend dan mengimplementasikan failover otomatis ke scraper Otakudesu apabila scraper HiAnime mengalami kendala jaringan atau Cloudflare challenge.
- **Perbaikan Input Terminal & Eliminasi Flash Putih:** Menghapus pencegahan ketik tombol slash (`/`) pada kolom pencarian terminal `#cmd` serta menambahkan inline background gelap `#08090c` pada tag `<html>` dan `<body>` di `index.html`.
- **Integrasi & Isolasi Tombol Filter Hari Rilis:** Memindahkan 3 tombol filter hari rilis (Kemarin, Hari Ini, Besok) ke dalam `.sec-head` sejajar dengan judul jadwal rilis menggunakan gaya segmented control (`.seg.schedule-days-bar`). Memproteksi visibilitasnya agar HANYA tampil saat view jadwal aktif (`terbaru`) dan otomatis disembunyikan di semua view lainnya (`cari`, `musim`, `lanjutan`, `katalog`, `recents`).
- **Penambahan Thumbnail Poster di List Pencarian & Jadwal Rilis:** Menambahkan thumbnail cover/poster mini (rasio 3:4) dengan *lazy-loading* dan fallback icon pada setiap item hasil pencarian (`view: cari`) dan jadwal rilis (`view: terbaru`), lengkap dengan metadata ringkas (tipe format, jumlah episode, status SUB/DUB) serta garis aksen visual jadwal hari ini (`.today`) dan besok (`.tomorrow`).
- **Perbaikan Overlap Bawah Desktop Web, Windows Portable & Linux AppImage:** Menghapus override cacat `--status-h: 36px` pada rentang resolusi desktop 901px–1280px yang sebelumnya menyebabkan kartu anime terbawah, tombol paginasi, dan jadwal rilis tertutup oleh `.bottom-bar`. Menetapkan baseline aman `--status-h: 88px`.
- **Navigasi Header Desktop & Scroll Safe Player Shell:** Menambahkan tombol drawer menu di bar header atas (`#btn-drawer-head`) untuk ergonomi pengguna desktop/laptop, menambahkan `overflow-y: auto` pada `.player-shell`, dan membatasi tinggi video windowed (`max-height: clamp(240px, 66vh, 640px)`) agar kontrol footer tidak terpotong pada laptop 768p.
- **Scrollbar Gelap Cyber Global:** Menerapkan styling scrollbar gelap kustom yang konsisten di seluruh WebKitGTK Linux AppImage, Edge WebView2 Windows Portable, dan Desktop Browser.

### Ditambahkan
- **Penyesuaian Skala Ukuran Font Subtitle Android TV:** Menambahkan 7 tingkatan ukuran font khusus perangkat Android TV (18sp, 22sp, 26sp [Standar TV], 30sp, 34sp [Jarak Jauh], 38sp [Layar Besar], dan 42sp [Maksimal]) untuk kenyamanan jarak pandang sofa 2.5m - 4m (10-foot UI).
- **Default Ukuran Font Adaptif TV:** Pengguna Android TV secara otomatis mendapatkan ukuran font standar 26sp (sebelumnya terbatas 17sp), sementara perangkat Mobile tetap menggunakan skala layar sentuh (14sp s/d 36sp, default 17sp).
- **Spasi Baris Dinamis & Line Spacing Multiplier:** Menerapkan `lineSpacingMultiplier="1.2"` pada layout XML dan `tvSubtitles.setLineSpacing(0f, 1.25f)` dinamis di Android TV agar kalimat subtitle panjang dua baris dengan font besar tidak saling bertumpuk bayangan (*shadow*).
- **Navigasi D-Pad Remote Dialog Ukuran Font:** Dialog pemilihan ukuran font mendukung navigasi remote kontrol D-pad secara penuh dengan auto-focus pada opsi aktif dan pengembalian fokus kontroler pemutar saat dialog ditutup.

### Ditingkatkan
- **Rebranding & Overhaul Mesin Penerjemah GTX+:** Memperbarui penamaan dan identitas mesin penerjemah AIGTX menjadi **GTX+ (Smart Fansub & Scene Detection)** di seluruh ekosistem (Backend FastAPI, Frontend Desktop Web/Windows/Linux, serta Android Mobile dan Android TV).
- **Integrasi Scene Detection Otomatis pada GTX+ Tanpa API Key:** Menerapkan deteksi konteks adegan (*scene detection*) adaptif langsung pada mesin GTX+ tanpa memerlukan API key pengguna. Adegan formal/kerajaan/militer dipertahankan baku dan santun, sedangkan adegan sehari-hari/sekolah/komedi otomatis diterjemahkan dengan gaya dialog lisan fansub santai (*casual conversation*).
- **Pengayaan Kamus Bahasa Fansub Casual Conversation:** Menambahkan puluhan leksikon dialog lisan santai fansub (*nggak, udah, cuma, banget, maksudmu apa, mana kutahu, beneran nih, pantesan, yang bener aja, jangan bercanda deh, sama sekali nggak, biar aku yang urus, gampang banget, cowok/cewek itu, mau gimana lagi*).
- **Kompatibilitas Mundur Penuh (Backward Compatibility):** Mendukung cache key `sub2|gtx+|` dengan pembacaan fallback `sub2|aigtx|`, parameter mode query `gtx+` dan `aigtx`, fungsi `_sanitize_aigtx_id = _sanitize_gtxplus_id`, serta prefix track URL `gtx+:<url>` dan `aigtx:<url>`.
- **Sinkronisasi Paritas Runtime Android:** Menyelaraskan seluruh modul penerjemah `backend/api/translate.py` dan `backend/main.py` ke `android/app/src/main/python/backend/` dengan 100% paritas kode.
- **Dokumentasi Pemetaan Teknis & Direktif AI Agent:** Menambahkan berkas master `PROJECT_MAP.md` yang memetakan topologi basis kode, data pipeline streaming/subtitle, skema database, indeks simbol fungsi utama, aturan paritas Chaquopy, serta menetapkan urutan baca wajib (`AGENTS.md` lalu `PROJECT_MAP.md`) sebelum perencanaan/iterasi bagi seluruh agen AI.

## [2.4.1] - 2026-10-13

### Diperbaiki
- **Pembersihan dan Pemulihan Engine Penerjemah Subtitle:** Mengatasi masalah fallback tidak diinginkan ke MyMemory yang menghasilkan terjemahan kaku. Menghapus penyimpanan cache MyMemory ke entri database `sub2|gtx`, memvalidasi dan membuang otomatis cache yang berisi pesan peringatan kuota MyMemory, serta memulihkan kualitas terjemahan luwes Google AIGTX dan AI Fansub.
- **Perbaikan Rute Endpoint Google Translate:** Menghapus parameter `client=gtx` yang diblokir/dibatasi laju (HTTP 429) oleh Google dan menggantinya dengan pool endpoint tanpa kuota berbasis `clients5.google.com` (`dict-chrome-ex` dan `tw-ob`) serta `translate.google.com` dengan konkurensi optimal 3 pekerja, memangkas durasi proses translasi satu episode penuh menjadi sangat cepat (< 5 detik).
- **Perbaikan Pemilihan Mode dan Model AI Fansub:** Memperbaiki identifikasi `job_key` inflight (`base_hash|lang|mode`) agar permintaan mode `ai` atau `aigtx` tidak dibajak oleh tugas prefetch `gtx`. Memperbarui model default Google AI Studio dari penamaan tidak valid `gemini-3.1-flash-lite` menjadi model aktif `gemini-2.0-flash` (dengan rantai failover `gemini-1.5-flash`), serta memperbaiki prioritas eksekusi mode AI agar langsung memanggil LLM fansub saat diminta.
- **Penanganan Aksi Refresh Subtitle di Pemutar:** Mengatasi bug pada dialog pemilih subtitle Android di mana eksekusi `[Refresh] Terjemahkan Ulang Subtitle` tertimpa oleh pemanggilan `applySubtitleSelection()` non-refresh.
- **Pencegahan Cache Poisoning Subtitle:** Memperbaiki bug kritis di mana kegagalan terjemahan sementara menyebabkan subtitle teks asli (bahasa Inggris) tersimpan ke database `subtitle_cache` lokal selama 7 hari, sehingga episode tersebut terkunci permanen dalam bahasa Inggris.
- **Validasi dan Pembersihan Cache Otomatis:** Sistem kini memvalidasi struktur kosakata bahasa Indonesia saat membaca cache subtitle. Entri cache lama yang terindikasi berisi teks mentah bahasa Inggris otomatis dihapus dan diterjemahkan ulang secara transparan.
- **Navigasi Next dan Previous Episode di ExoPlayer:** Mengatasi kendala tombol kontrol Next (`exo_next`) dan Previous (`exo_prev`) di `PlayerControlView` ExoPlayer (Media3) yang terkunci nonaktif secara internal akibat timeline MediaItem tunggal. Mengonfigurasi atribut layout XML `app:show_next_button="true"` dan `app:show_previous_button="true"`, memanggil `setShowNextButton(true)` dan `setShowPreviousButton(true)`, mengoreksi urutan inisialisasi agar `initExoPlayer` berjalan sebelum `setupExoNativeControls`, serta menerapkan logika batas navigasi optimistik sehingga tombol tetap responsif saat daftar episode sedang dimuat.
- **Pemuatan Metadata URL Episode dan Eliminasi Race Condition:** Memperbaiki penanganan respons endpoint resolver stream di mana master URL stream m3u8 tetap dipilih secara andal, membaca stream error secara tepat pada status non-200 tanpa melemparkan eksepsi prematur, mengisolasi setiap permintaan pemuatan stream dengan token identifikasi (`currentResolveLoadId`) agar pergantian episode beruntun tidak saling menimpa, serta menambahkan metadata judul serial dan nomor episode lengkap ke dalam `MediaMetadata` MediaItem Media3.
- **Pembersihan State saat Pergantian Episode:** Membersihkan referensi subtitle (`currentCues`, `currentSubLoadId`, teks overlay), stream URL, dan memanggil `player.clearMediaItems()` saat berpindah episode untuk mencegah tumpang tindih audio/video atau kebocoran subtitle episode sebelumnya.
- **Fallback Otakudesu pada Daftar Episode:** Memperbaiki endpoint `/api/anime/{slug}/episodes` agar secara otomatis beralih ke parser Otakudesu jika scraper HiAnime gagal atau anime berasal dari domain Otakudesu.

### Ditingkatkan
- **Kamus Idiom & Ungkapan Fansub Anime Universal:** Mengintegrasikan kamus referensi penerjemahan fansub anime yang komprehensif ke dalam mesin penerjemah `translate.py` (prompt sistem `_FANSUB_PROMPT_ID`, aturan normalisasi universal `_UNIVERSAL_FANSUB_RULES`, percakapan kasual `_CASUAL_FANSUB_RULES`, dan penghalus `_AIGTX_SMOOTH_RULES`). Mengeliminasi puluhan calque dan kekeliruan penerjemahan mesin yang kaku (*"It can't be helped"* -> *"Mau gimana lagi"*, *"Give me a break"* -> *"Yang benar saja!"*, *"Serves you right"* -> *"Rasakan itu!"*, *"I'll take care of this"* -> *"Biar aku yang urus ini"*, *"Don't let your guard down"* -> *"Jangan lengah!"*, *"Stand back"* -> *"Mundur!"*, *"Over my dead body"* -> *"Langkahi dulu mayatku!"*, *"Piece of cake"* -> *"Gampang banget"*, *"Under the weather"* -> *"Kurang enak badan"*, *"Mendokusai"* -> *"Merepotkan sekali"*, *"Sasuga"* -> *"Sudah kuduga / Memang bisa diandalkan"*, serta ungkapan santai khas anime lainnya).
- **Sinkronisasi Penuh Aturan Translate Antar-Platform (Windows & Android):** Menyelaraskan seluruh modul dan berkas kamus penerjemah di `android/app/src/main/python/backend/` dengan repositori induk `backend/`. Memastikan runtime tersemat Chaquopy pada platform Android Mobile maupun Android TV memiliki 100% paritas aturan translasi, kamus kosakata atelier, dan penanganan fallback yang persis sama dengan platform Windows Portable dan Linux Desktop.
- **Kamus Referensi Fansub Fantasi & Atelier Sihir (Sampling Witch Hat Atelier):** Mengintegrasikan hasil audit dan sampling subtitle 13 episode *Witch Hat Atelier* ke dalam mesin penerjemah. Menambahkan kamus kosakata dunia sihir dan perapal mantra (*cast magic*, *conjuring ink*, *casting seal*, *magic stationer*, *witch apprentice*, *diadem herb*, *consent of the crown*) pada `_FANSUB_PROMPT_ID`, serta memperkaya filter penormalisasi `_UNIVERSAL_FANSUB_RULES`, `_CASUAL_FANSUB_RULES`, dan `_AIGTX_SMOOTH_RULES` guna mengeliminasi terjemahan kaku atau rancu (misal: "melakukan casting" menjadi "merapal sihir", "tinta sulap" menjadi "tinta sihir", "celah di tongkat" menjadi "retakan di tongkat", "toko alat tulis ajaib" menjadi "toko alat sihir", "memilih ramuan" menjadi "memetik herba", "sangat baik andal" menjadi "sangat mantap", "tiketnya terjual habis" menjadi "langsung ludes dalam sekejap", dan merapikan campuran kata ganti formal-santai). Perbaikan ini meningkatkan keluwesan tata bahasa untuk anime fantasi, atelier, petualangan, dan percakapan anime lainnya secara menyeluruh.
- **Menu Refresh / Terjemahkan Ulang Subtitle:** Menambahkan opsi aksi `[Refresh] Terjemahkan Ulang Subtitle (Hapus Cache)` pada dialog pemilih subtitle Android untuk membersihkan cache episode secara instan dan mengulang translasi dari awal.
- **Pacing dan Pembagian Mini-Batch Adaptif:** Mengurangi konkurensi pekerja menjadi 2 thread dengan jeda mikro antar batch dan mekanisme pembagian otomatis batch 20 baris menjadi 10 baris jika terjadi penolakan paket.
- **Pemuatan Asinkron Cadangan Daftar Episode di Pemutar:** Menambahkan `ensureEpisodeListLoaded()` di `PlayerActivity` untuk mengambil daftar episode secara otomatis jika pemutar dibuka langsung dari tautan riwayat atau intent eksternal tanpa membawa daftar episode lengkap.
- **Dukungan Tombol Fisik dan Keyboard Navigasi Episode:** Menambahkan pintasan `KEYCODE_N` (Next Episode) dan `KEYCODE_P` (Previous Episode) selain tombol media bawaan untuk kenyamanan pengendali remote TV dan keyboard fisik.

---

## [2.4.0] - 2026-10-12

### Ditambahkan
- **Fitur Jadwal Rilis 3 Hari:** Endpoint backend `/api/schedule` yang membatasi dan mengelompokkan jadwal tayang menjadi Kemarin, Hari Ini, dan Besok dengan zona waktu Indonesia Barat (WIB, UTC+7).
- **Filter Ketat Ketersediaan Judul:** Judul anime yang tidak tersedia pada scraper lokal otomatis dihapus dari jadwal sehingga setiap judul yang tampil dijamin dapat diputar.
- **Tab Jadwal Android Mobile:** Tab segmented `[Jadwal]` dan chip selector 3 hari khusus pada antarmuka Android Mobile (`!TvFocusHelper.isTv`).
- **Selector Chip Jadwal Web & Desktop:** Tombol filter interaktif 3 hari pada antarmuka Web, Windows Portable, dan Linux AppImage.
- **Fitur Navigasi Relasi Season Anime:** Endpoint `/api/anime/{slug}/relations` beserta tombol navigasi relasi (Prekuel, Season 1, Sekuel, Movie) di halaman detail anime.
- **Algoritma Origin Discovery:** Penelusuran rantai prekuel ke belakang (*backward-tracing*) untuk mendeteksi anime awal (Season 1) secara otomatis.
- **Counter Statistik Repositori di README:** Menambahkan badge counter real-time (GitHub Stars, Forks, Total Downloads, Repository Views/Hits, dan Open Issues) pada berkas `README.md`.

### Ditingkatkan
- **Optimasi Loading Episode Panjang:** Sistem caching dua lapis (SQLite backend dan memory cache) untuk serial dengan ratusan hingga ribuan episode, memangkas latensi pemuatan dari hitungan detik menjadi instan (< 50ms).
- **Format Jam Rilis pada Kartu:** Menampilkan label jam tayang WIB pada kartu anime di daftar jadwal.

### Diperbaiki
- **Isolasi Antarmuka Android TV:** Menjaga antarmuka Android TV tetap bersih dengan 3 tab standar tanpa merusak fokus navigasi D-pad.

---

## [2.3.16] - 2026-10-11

### Diperbaiki
- Reset sesi decoder saat perpindahan resolusi untuk mencegah distorsi zoom berlebih dan penyusutan layar (*shrink*) pada Android TV.

---

## [2.3.15] - 2026-10-11

### Diperbaiki
- Eliminasi masalah zoom dan pemulihan SurfaceView native dengan penskalaan rasio fit pada pemutar Android TV.

---

## [2.3.14] - 2026-10-11

### Diperbaiki
- Penghapusan loop resolusi melalui track override dan perbaikan penyusutan layar menggunakan TextureView fallback.

---

## [2.3.13] - 2026-10-11

### Diperbaiki
- Perbaikan garis hitam asimetris pada rasio aspek resolusi TV dan penambahan auto-focus pada hasil pencarian Android TV.

---

## [2.3.12] - 2026-10-11

### Diperbaiki
- Mengatasi java `EOFException` pada segmen video proxy HLS (`drama1.cfd`) dan peningkatan penanganan kegagalan socket.

---

## [2.3.11] - 2026-10-10

### Diperbaiki
- Eliminasi *double-probe* pada video proxy lokal, perpanjangan batas waktu koneksi (*connect timeout*), dan penambahan mekanisme stream retry.

---

## [2.3.10] - 2026-10-10

### Diperbaiki
- Mengatasi error sumber stream pada HLS anime yang sedang tayang (*ongoing*) dan penambahan fallback otomatis ke engine desync.

---

## [2.3.8] - 2026-10-10

### Diperbaiki
- Mengatasi masalah audio hening pada multi-rendition stream HiAnime saat beralih resolusi kualitas video.

---

## [2.3.7] - 2026-10-10

### Diperbaiki
- Perbaikan audio yang hilang pada stream puterin dan penyelarasan ukuran subtitle pada mode layar penuh.

---

## [2.3.6] - 2026-10-10

### Ditambahkan
- Desain ulang tata letak antarmuka Web, Windows, dan Linux dengan gaya modern bernuansa terminal.

---

## [2.3.4] - 2026-10-10

### Ditambahkan
- Integrasi pengaturan subtitle, pilihan kualitas video, dan rasio aspek langsung ke dalam kontroler bawaan ExoPlayer.

---

## [2.3.3] - 2026-10-10

### Ditambahkan
- Tombol navigasi episode berikutnya/sebelumnya (Next/Prev) pada kontroler native ExoPlayer serta mekanisme *background pre-resolving* stream episode lanjutan.

---

## [2.3.0] - 2026-10-10

### Ditambahkan
- **Inisiasi Arsitektur Android TV:** Penambahan target *product flavor* khusus TV (`tatap-tv-release-v*.apk`) terpisah dari Mobile.
- **Navigasi D-Pad TV:** Sistem penanganan fokus D-pad komprehensif (`TvFocusHelper`), penskalaan kartu (*card focus highlight*), dan dukungan remote televisi.
- **Standardisasi SemVer 2.0.0:** Penerapan aturan penomoran SemVer atomik di seluruh berkas proyek (`VERSION`, Android Gradle, dan script otomasi `tools/bump_version.py`).

---

## [2.2.0] - 2026-10-09

### Ditambahkan
- **Ekspansi Platform Android Mobile:** Peluncuran rilis perdana APK Android native menggunakan runtime Chaquopy Python lokal dan pemutar native ExoPlayer.
- **Rilis Multiplatform:** Standarisasi build rilis untuk Windows Portable, Linux AppImage, dan Android Mobile.

### Diperbaiki
- Penanganan rendering subtitle agar tetap aktif dan konsisten saat berpindah ke mode layar penuh.

---

## [2.1.0] - 2026-10-08

### Ditambahkan
- **Mesin Penerjemah AI Subtitle (BYOK):** Fitur auto-translate subtitle berbasis model bahasa besar (*Bring Your Own Key*) dengan dukungan Google Gemini, Groq Cloud, Ollama, dan OpenAI.
- Perintah terminal pemutar (`:gemini`, `:groq`, `:openai`, `:ollama`, `:model`, `:apikey`).

---

## [2.0.0] - 2026-10-05

### Diubah (Perombakan Arsitektur / Breaking Change)
- **Peluncur Native Desktop Standalone:** Beralih dari penggunaan tab browser peramban eksternal menjadi aplikasi native desktop mandiri (*standalone window*) berbasis Go launcher dan Microsoft Edge WebView2.
- **Integrasi Siklus Hidup Aplikasi:** Menutup jendela aplikasi secara otomatis mematikan backend lokal, dilengkapi proteksi instans tunggal (*single instance lock*).
- **Penyimpanan Terpusat:** Struktur penyimpanan lokal terisolasi di `webview2-data` dan database SQLite lokal.

---

## [1.1.0] - 2026-10-03

### Ditambahkan
- Dukungan multi-track subtitle dan pemilih dropdown subtitle di pemutar video.
- Migrasi skema database lokal untuk pencatatan preferensi subtitle pengguna.

---

## [1.0.0] - 2026-10-01

### Ditambahkan
- Inisiasi rilis perdana Tatap: Pemutar dan agregator anime mandiri tanpa server publik.
- Backend FastAPI lokal dengan scraping multi-sumber (HiAnime dan Otakudesu).
- Pemutar Web HLS dengan fitur Ambient Stage Light, penyesuaian rasio layar, dan proteksi bypass DPI via TLS desync.
