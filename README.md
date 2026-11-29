<!DOCTYPE html>
<html class="dark" lang="th">
<head>
  <meta charset="utf-8"/>
  <meta content="width=device-width, initial-scale=1.0" name="viewport"/>
  <meta content="web_standard" name="shell-type"/>
  <title>THANAKIT REMIXER - Official Audio Repository & Marketplace</title>
  <link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@600;700&amp;family=Inter:wght@400;500;600&amp;family=JetBrains+Mono:wght@500&amp;display=swap" rel="stylesheet"/>
  <link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:opsz,wght,FILL,GRAD@20..48,100..700,0..1,-50..200" rel="stylesheet"/>
  <link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:wght,FILL@100..700,0..1&amp;display=swap" rel="stylesheet"/>
  <style>
    @layer base {
      html, body { margin: 0; padding: 0; }
      body { overscroll-behavior: none; }
      main > :first-child { margin-top: 0 !important; }
      main > :last-child { margin-bottom: 0 !important; }
    }
    ::-webkit-scrollbar { display: none; }
    
    /* Custom Glow for the Signature Logo */
    .logo-glow {
      filter: drop-shadow(0 0 8px rgba(255, 178, 186, 0.35));
      transition: filter 0.3s ease, transform 0.3s ease;
    }
    .group:hover .logo-glow {
      filter: drop-shadow(0 0 14px rgba(255, 79, 115, 0.7));
      transform: scale(1.03);
    }
  </style>
  <script src="https://cdn.tailwindcss.com"></script>
  <script id="tailwind-config">
    tailwind.config = {
      darkMode: "class",
      theme: {
        extend: {
          "colors": {
            "surface-bright": "#39383e",
            "tertiary-fixed-dim": "#ffb2bd",
            "secondary-fixed": "#ffd9e2",
            "surface-container-lowest": "#0e0e13",
            "surface-dim": "#131318",
            "surface-container": "#1f1f25",
            "inverse-primary": "#bd0042",
            "on-background": "#e4e1e9",
            "primary-fixed-dim": "#ffb2ba",
            "surface-container-high": "#2a292f",
            "primary-container": "#ff4f73",
            "on-secondary-container": "#ff9abb",
            "on-secondary-fixed": "#3e001e",
            "on-primary-fixed-variant": "#910030",
            "outline": "#ac888b",
            "on-surface": "#e4e1e9",
            "inverse-surface": "#e4e1e9",
            "on-tertiary": "#670025",
            "secondary-fixed-dim": "#ffb0c8",
            "outline-variant": "#5c3f42",
            "on-tertiary-fixed-variant": "#900037",
            "on-primary-container": "#5a001b",
            "primary-fixed": "#ffd9dc",
            "on-surface-variant": "#e5bdc0",
            "tertiary-container": "#ff4e7b",
            "surface-tint": "#ffb2ba",
            "surface-variant": "#35343a",
            "background": "#131318",
            "error": "#ffb4ab",
            "on-secondary-fixed-variant": "#8a0f4b",
            "on-primary-fixed": "#400011",
            "surface-container-highest": "#35343a",
            "on-primary": "#670020",
            "tertiary-fixed": "#ffd9dd",
            "on-tertiary-container": "#5a001f",
            "on-error": "#690005",
            "on-secondary": "#650033",
            "inverse-on-surface": "#303036",
            "on-error-container": "#ffdad6",
            "surface-container-low": "#1b1b20",
            "error-container": "#93000a",
            "secondary-container": "#8d124d",
            "secondary": "#ffb0c8",
            "primary": "#ffb2ba",
            "surface": "#131318",
            "tertiary": "#ffb2bd",
            "on-tertiary-fixed": "#400014"
          },
          "borderRadius": {
            "DEFAULT": "0.125rem",
            "lg": "0.25rem",
            "xl": "0.5rem",
            "full": "0.75rem"
          },
          "spacing": {
            "space-xs": "0.25rem",
            "space-sm": "0.5rem",
            "margin": "3rem",
            "space-lg": "1.5rem",
            "gutter-mobile": "0.75rem",
            "space-xl": "2.5rem",
            "space-md": "1rem",
            "gutter": "1.5rem",
            "margin-mobile": "1rem"
          },
          "fontFamily": {
            "display-lg": ["Space Grotesk"],
            "label-md": ["JetBrains Mono"],
            "body-sm": ["Inter"],
            "headline-md": ["Space Grotesk"],
            "body-md": ["Inter"],
            "body-lg": ["Inter"],
            "headline-sm": ["Space Grotesk"],
            "label-sm": ["JetBrains Mono"],
            "headline-lg": ["Space Grotesk"],
            "display-lg-mobile": ["Space Grotesk"],
            "label-lg": ["JetBrains Mono"]
          },
          "fontSize": {
            "display-lg": ["48px", {"lineHeight": "56px", "letterSpacing": "-0.02em", "fontWeight": "700"}],
            "label-md": ["12px", {"lineHeight": "16px", "letterSpacing": "0.04em", "fontWeight": "500"}],
            "body-sm": ["12px", {"lineHeight": "16px", "letterSpacing": "0.01em", "fontWeight": "400"}],
            "headline-md": ["24px", {"lineHeight": "32px", "letterSpacing": "0em", "fontWeight": "600"}],
            "body-md": ["14px", {"lineHeight": "20px", "letterSpacing": "0em", "fontWeight": "400"}],
            "body-lg": ["16px", {"lineHeight": "24px", "letterSpacing": "0em", "fontWeight": "400"}],
            "headline-sm": ["20px", {"lineHeight": "28px", "letterSpacing": "0em", "fontWeight": "600"}],
            "label-sm": ["10px", {"lineHeight": "14px", "letterSpacing": "0.06em", "fontWeight": "500"}],
            "headline-lg": ["32px", {"lineHeight": "40px", "letterSpacing": "-0.01em", "fontWeight": "600"}],
            "display-lg-mobile": ["32px", {"lineHeight": "40px", "letterSpacing": "-0.01em", "fontWeight": "700"}],
            "label-lg": ["14px", {"lineHeight": "20px", "letterSpacing": "0.02em", "fontWeight": "500"}]
          }
        }
      }
    }
  </script>
</head>
<body class="bg-background font-body-md text-body-md text-on-surface min-h-screen flex flex-col antialiased selection:bg-primary selection:text-on-primary">

  <!-- Reusable SVG Logo Definition (Hand-drawn Brush Signature Style matching 1000013457.png) -->
  <svg width="0" height="0" class="hidden" aria-hidden="true">
    <defs>
      <g id="thanakit-signature-logo">
        <!-- Main Brush Text: THANAKIT -->
        <g fill="currentColor">
          <!-- T -->
          <path d="M12 46 C38 40, 75 36, 108 35 C112 35, 113 39, 107 41 C85 43, 68 45, 65 46 L52 96 C50 101, 43 100, 44 94 L55 47 C36 49, 18 52, 11 52 C7 52, 8 47, 12 46 Z"/>
          <!-- H -->
          <path d="M104 42 C105 38, 112 38, 111 43 L103 65 L134 61 L141 39 C142 35, 149 36, 148 41 L133 93 C131 98, 125 97, 126 92 L132 68 L101 72 L95 93 C94 98, 87 97, 88 92 L104 42 Z"/>
          <!-- A -->
          <path d="M174 37 C177 33, 183 34, 184 39 L194 92 C195 97, 188 98, 187 93 L184 76 L158 80 L150 94 C147 98, 141 95, 144 90 L174 37 Z M177 48 L162 73 L182 70 L177 48 Z"/>
          <!-- N -->
          <path d="M206 91 L219 40 C220 35, 226 35, 228 40 L246 77 L256 37 C257 32, 264 33, 263 38 L249 91 C248 96, 242 96, 240 91 L223 53 L213 92 C212 97, 205 96, 206 91 Z"/>
          <!-- A -->
          <path d="M289 33 C292 29, 298 30, 299 35 L309 88 C310 93, 303 94, 302 89 L299 72 L273 76 L265 90 C262 94, 256 91, 259 86 L289 33 Z M292 44 L277 69 L297 66 L292 44 Z"/>
          <!-- K -->
          <path d="M324 33 C325 28, 332 29, 331 34 L324 61 L354 32 C358 28, 363 33, 359 37 L333 62 L354 87 C358 91, 352 96, 348 92 L323 66 L317 90 C316 95, 309 94, 310 89 L324 33 Z"/>
          <!-- I -->
          <path d="M372 34 C373 29, 380 30, 379 35 L367 87 C366 92, 359 91, 360 86 L372 34 Z"/>
          <!-- T -->
          <path d="M374 28 C402 23, 438 19, 468 18 C473 18, 474 23, 467 25 C447 27, 431 28, 427 29 L413 83 C411 88, 404 87, 405 81 L418 30 C399 32, 380 35, 373 35 C369 35, 370 29, 374 28 Z"/>
          
          <!-- Brush Swoosh Underline under THANA -->
          <path d="M88 122 C125 117, 168 113, 198 112 C204 112, 205 117, 198 119 C165 123, 122 127, 89 128 C83 128, 83 123, 88 122 Z"/>
          
          <!-- Sub-text Brush Script: REMIXER -->
          <!-- R -->
          <path d="M223 95 C234 92, 248 91, 251 98 C253 103, 247 109, 238 112 L252 123 C255 125, 251 129, 247 126 L231 114 L225 115 L221 126 C220 129, 215 128, 216 124 L224 98 C220 99, 217 97, 223 95 Z M230 99 L227 110 C236 108, 244 104, 243 100 C242 97, 236 98, 230 99 Z"/>
          <!-- E -->
          <path d="M261 102 C269 100, 279 98, 285 98 C288 98, 288 102, 284 103 L266 106 L264 111 L280 109 C283 109, 283 113, 279 114 L263 116 L261 121 L282 119 C286 119, 286 123, 281 124 C272 125, 262 126, 256 126 C253 126, 253 123, 254 120 L261 102 Z"/>
          <!-- M -->
          <path d="M289 122 L297 98 C298 95, 302 95, 303 98 L308 112 L318 96 C320 93, 324 94, 323 98 L318 121 C317 124, 312 123, 313 120 L316 105 L308 118 C307 120, 304 120, 303 117 L299 106 L294 123 C293 126, 288 125, 289 122 Z"/>
          <!-- I -->
          <path d="M331 96 C332 93, 337 94, 336 97 L330 119 C329 122, 324 121, 325 118 L331 96 Z"/>
          <!-- X -->
          <path d="M342 95 C344 93, 347 94, 349 96 L355 104 L365 93 C367 91, 371 94, 368 97 L358 108 L366 118 C368 121, 364 124, 362 121 L354 111 L342 122 C340 124, 336 121, 339 118 L351 108 L343 99 C341 97, 341 96, 342 95 Z"/>
          <!-- E -->
          <path d="M376 94 C384 92, 394 90, 400 90 C403 90, 403 94, 399 95 L381 98 L379 103 L395 101 C398 101, 398 105, 394 106 L378 108 L376 113 L397 111 C401 111, 401 115, 396 116 C387 117, 377 118, 371 118 C368 118, 368 115, 369 112 L376 94 Z"/>
          <!-- R -->
          <path d="M407 90 C417 87, 430 86, 433 92 C435 97, 429 102, 421 105 L435 114 C438 116, 434 120, 430 117 L414 107 L409 108 L405 117 C404 120, 399 119, 400 115 L408 93 C404 94, 401 92, 407 90 Z M413 94 L410 103 C419 101, 426 98, 425 94 C424 91, 419 92, 413 94 Z"/>
        </g>
      </g>
    </defs>
  </svg>

  <!-- HEADER NAVIGATION (Replaced Brand Icon & Text with Custom Logo) -->
  <header class="fixed top-0 w-full z-50 bg-surface-dim/85 backdrop-blur-xl shadow-[0_1px_8px_rgba(0,0,0,0.4)]">
    <div class="h-20 max-w-7xl mx-auto px-gutter flex items-center justify-between gap-space-md">
      
      <!-- Brand Logo Block -->
      <div class="flex items-center gap-space-lg shrink-0">
        <a class="flex items-center group py-1" data-path="home" href="#" title="THANAKIT REMIXER">
          <svg viewBox="0 12 480 125" class="h-12 sm:h-14 w-auto text-white group-hover:text-primary logo-glow transition-colors duration-300" aria-label="THANAKIT REMIXER Logo">
            <use href="#thanakit-signature-logo"></use>
          </svg>
        </a>
      </div>

      <!-- Desktop Menu -->
      <nav class="hidden xl:flex items-center gap-space-xs" data-active-classes="bg-surface-container-high text-primary font-body-md">
        <a aria-current="page" class="px-space-md py-space-sm rounded transition-all bg-surface-container-high text-primary font-body-md" data-path="home" href="#">หน้าแรก</a>
        <a class="px-space-md py-space-sm rounded font-body-md text-body-md text-on-surface-variant hover:text-on-surface hover:bg-surface-container transition-all" data-path="loop-vault" href="#">คลังลูป/โปรเจค</a>
        <a class="px-space-md py-space-sm rounded font-body-md text-body-md text-on-surface-variant hover:text-on-surface hover:bg-surface-container transition-all" data-path="popular-packs" href="#">แพ็คเกจยอดนิยม</a>
        <a class="px-space-md py-space-sm rounded font-body-md text-body-md text-on-surface-variant hover:text-on-surface hover:bg-surface-container transition-all" data-path="contact" href="#">ติดต่อเรา</a>
      </nav>

      <!-- Header Search -->
      <div class="flex-1 max-w-xs hidden md:block mx-space-sm">
        <div class="relative flex items-center w-full">
          <span class="material-symbols-outlined absolute left-3 text-outline text-headline-sm pointer-events-none">search</span>
          <input class="w-full h-10 pl-10 pr-space-md bg-surface-container-low text-on-surface placeholder:text-outline/70 font-body-sm text-body-sm rounded focus:outline-none focus:ring-1 focus:ring-primary focus:bg-surface-container transition-all" placeholder="ค้นหาลูป, คีย์เพลง, BPM..." type="search"/>
        </div>
      </div>

      <!-- Right Controls & Avatar Badge -->
      <div class="flex items-center gap-space-sm shrink-0">
        <div class="hidden sm:flex items-center gap-space-xs">
          <a class="px-space-md py-2 font-label-md text-label-md text-on-surface-variant hover:text-on-surface hover:bg-surface-container rounded transition-all" data-path="auth" href="#">เข้าสู่ระบบ / สมัครสมาชิก</a>
        </div>
        <div class="flex items-center gap-space-sm pl-space-xs">
          <div class="hidden lg:flex flex-col text-right">
            <span class="font-label-sm text-label-sm text-primary tracking-wide">ONLINE</span>
            <span class="font-label-md text-label-md text-on-surface leading-none">Thanakit Sound</span>
          </div>
          <!-- Brand Avatar Emblem using the New Logo -->
          <div class="relative flex items-center justify-center w-10 h-10 rounded-full bg-black ring-1 ring-primary/50 shadow-[0_0_12px_rgba(255,178,186,0.25)] overflow-hidden p-1" title="Thanakit Remixer Official">
            <svg viewBox="0 12 480 125" class="w-full h-auto text-white">
              <use href="#thanakit-signature-logo"></use>
            </svg>
          </div>
        </div>
        <button class="xl:hidden p-2 rounded text-on-surface-variant hover:text-on-surface hover:bg-surface-container" type="button">
          <span class="material-symbols-outlined text-headline-sm">menu</span>
        </button>
      </div>
    </div>
  </header>

  <main class="w-full pt-20 bg-background flex-1">
    <div class="flex flex-col w-full">
      <!-- Dynamic Notification Toast Container -->
      <div class="fixed bottom-6 right-6 z-50 flex flex-col gap-space-xs pointer-events-none" id="toast-container"></div>

      <!-- Hero & Brand Showcase -->
      <section class="relative overflow-hidden bg-surface-container-lowest py-space-xl">
        <!-- Atmospheric Strawberry Neon Glow Orbs -->
        <div class="absolute -top-32 -left-20 w-96 h-96 rounded-full bg-primary/10 blur-[120px] pointer-events-none"></div>
        <div class="absolute top-1/2 -right-32 w-80 h-80 rounded-full bg-secondary-container/20 blur-[100px] pointer-events-none"></div>
        <div class="absolute bottom-0 left-1/3 w-72 h-72 rounded-full bg-primary-container/15 blur-[90px] pointer-events-none"></div>

        <div class="max-w-7xl mx-auto px-gutter relative z-10 flex flex-col gap-space-lg">
          <!-- Top Status Ribbon & User Quick Switcher Bar -->
          <div class="flex flex-wrap items-center justify-between gap-space-sm bg-surface-container/60 backdrop-blur-md p-space-sm rounded-lg shadow-sm">
            <div class="flex items-center gap-space-sm">
              <span class="inline-flex items-center justify-center w-2.5 h-2.5 rounded-full bg-primary animate-ping"></span>
              <span class="font-label-sm text-label-sm text-primary uppercase tracking-widest">OFFICIAL AUDIO REPOSITORY // BANGKOK UNDERGROUND</span>
              <span class="hidden md:inline text-outline/40">|</span>
              <span class="hidden md:inline font-body-sm text-body-sm text-on-surface-variant">FL Studio 21 &amp; Ableton Live 11+ Ready</span>
            </div>
            <div class="flex items-center gap-space-sm">
              <div class="flex items-center gap-2 px-space-sm py-1 rounded bg-surface-container-high text-on-surface-variant font-label-sm text-label-sm" id="auth-status-chip">
                <span class="material-symbols-outlined text-[16px] text-outline">account_circle</span>
                <span id="current-user-display">สถานะ: ผู้เยี่ยมชมทั่วไป (Guest)</span>
              </div>
              <!-- Quick Dev Toggle / Secret Switch Button for Testing -->
              <button class="flex items-center gap-1.5 px-space-sm py-1 rounded bg-surface-container-highest hover:bg-surface-bright text-on-surface font-label-sm text-label-sm transition-all" id="quick-toggle-admin-btn" title="ทดสอบสลับโหมดบัญชีแบบด่วน" type="button">
                <span class="material-symbols-outlined text-[14px] text-primary">swap_horiz</span>
                <span>สลับโหมดทดลอง (Guest / Account)</span>
              </button>
              <button class="flex items-center gap-1 px-space-md py-1 rounded bg-primary text-on-primary font-label-md text-label-md hover:bg-primary-fixed-dim transition-all shadow-md" id="open-auth-modal-btn" type="button">
                <span class="material-symbols-outlined text-[16px]">lock</span>
                <span id="auth-btn-text">เข้าสู่ระบบ / สมัคร</span>
              </button>
            </div>
          </div>

          <!-- Main Hero Split Grid -->
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-space-lg items-center">
            <!-- Left: High Impact Typography & Direct Value -->
            <div class="lg:col-span-7 flex flex-col gap-space-md">
              <div class="inline-flex items-center gap-space-xs px-space-sm py-0.5 rounded bg-surface-container-high self-start font-label-sm text-label-sm text-primary tracking-wider uppercase">
                <span class="material-symbols-outlined text-[14px]">bolt</span>
                <span>140 - 150 BPM SPECIAL DROP // REMIX VAULT</span>
              </div>
              <div class="flex flex-col gap-1">
                <h1 class="font-headline-lg text-headline-lg sm:font-display-lg sm:text-display-lg text-on-surface tracking-tight uppercase">
                  THANAKIT <span class="text-primary tracking-normal">REMIXER</span>
                </h1>
                <p class="font-body-lg text-body-lg text-on-surface-variant max-w-xl leading-relaxed">
                  แหล่งรวบรวมไฟล์เสียงลูปสายย่อ ลูปสามช่าแนวใหม่ โปรเจกต์เพลงสมบูรณ์แบบ (FL Studio / Ableton) และ Stem แพ็คเสียงสด สะอาด คมชัด สไตล์ Thanakit Sound ออกแบบสำหรับดีเจ ดีเจสตรีมเมอร์ และโปรดิวเซอร์ยุคดิจิทัล
                </p>
              </div>

              <!-- Real-time Stats Strip -->
              <div class="grid grid-cols-3 gap-space-sm pt-space-xs max-w-lg">
                <div class="p-space-sm rounded bg-surface-container-low flex flex-col">
                  <span class="font-display-lg-mobile text-display-lg-mobile text-primary font-bold">180+</span>
                  <span class="font-label-sm text-label-sm text-outline uppercase tracking-wider">Loops &amp; Stems</span>
                </div>
                <div class="p-space-sm rounded bg-surface-container-low flex flex-col">
                  <span class="font-display-lg-mobile text-display-lg-mobile text-on-surface font-bold">48+</span>
                  <span class="font-label-sm text-label-sm text-outline uppercase tracking-wider">Full DAW Projects</span>
                </div>
                <div class="p-space-sm rounded bg-surface-container-low flex flex-col">
                  <span class="font-display-lg-mobile text-display-lg-mobile text-tertiary font-bold">14.8k</span>
                  <span class="font-label-sm text-label-sm text-outline uppercase tracking-wider">Total Downloads</span>
                </div>
              </div>

              <!-- Official Social Quick Touchpoints -->
              <div class="flex flex-wrap items-center gap-space-sm pt-space-xs">
                <a class="flex items-center gap-space-xs px-space-md py-space-sm rounded bg-surface-container-high hover:bg-surface-container-highest text-on-surface font-label-md text-label-md transition-all group" href="https://youtube.com/@thanakit-rmx" rel="noopener noreferrer" target="_blank">
                  <span class="material-symbols-outlined text-primary group-hover:scale-110 transition-transform">smart_display</span>
                  <span>YouTube: @thanakit-rmx</span>
                  <span class="material-symbols-outlined text-[14px] text-outline">north_east</span>
                </a>
                <a class="flex items-center gap-space-xs px-space-md py-space-sm rounded bg-surface-container-high hover:bg-surface-container-highest text-on-surface font-label-md text-label-md transition-all group" href="https://www.facebook.com/thanakitrmxer2004" rel="noopener noreferrer" target="_blank">
                  <span class="material-symbols-outlined text-primary group-hover:scale-110 transition-transform">public</span>
                  <span>FB: thanakitrmxer2004</span>
                  <span class="material-symbols-outlined text-[14px] text-outline">north_east</span>
                </a>
              </div>
            </div>

            <!-- Right: Animated Visual Badge & Sounddeck Hologram (Updated with New Logo) -->
            <div class="lg:col-span-5 flex flex-col items-center justify-center relative">
              <div class="relative w-full max-w-md p-space-md rounded-xl bg-surface-container/90 backdrop-blur-xl shadow-xl flex flex-col gap-space-sm">
                <!-- Graphic Identity Header with New Signature Brand Logo -->
                <div class="relative w-full h-48 rounded-lg overflow-hidden bg-black flex items-center justify-center group border border-white/5 shadow-inner">
                  <!-- Subtle Radial Spotlight behind Logo -->
                  <div class="absolute inset-0 bg-[radial-gradient(circle_at_center,rgba(255,178,186,0.14)_0%,transparent_70%)] pointer-events-none"></div>
                  
                  <!-- Official White Brush Signature Logo -->
                  <svg viewBox="0 12 480 125" class="w-4/5 max-w-[300px] h-auto text-white logo-glow z-10" aria-label="Official Thanakit Remixer Signature Logo">
                    <use href="#thanakit-signature-logo"></use>
                  </svg>

                  <div class="absolute top-2.5 right-2.5 px-space-xs py-0.5 rounded bg-surface-container-high/90 backdrop-blur-sm font-label-sm text-label-sm text-primary border border-primary/20">
                    PRODUCER PASS
                  </div>
                  <div class="absolute bottom-2 left-3 font-label-sm text-[10px] text-outline/70 tracking-widest uppercase">
                    OFFICIAL BRAND IDENTITY
                  </div>
                </div>

                <!-- Mini Live Audio Visualizer Widget -->
                <div class="flex flex-col gap-space-xs p-space-sm rounded bg-surface-container-low">
                  <div class="flex items-center justify-between font-label-sm text-label-sm text-on-surface-variant">
                    <span class="flex items-center gap-1 text-primary">
                      <span class="material-symbols-outlined text-[16px] animate-pulse">equalizer</span>
                      LIVE PREVIEW ENGINE
                    </span>
                    <span class="text-outline" id="deck-status-text">Ready (Standby)</span>
                  </div>
                  <!-- Animated Equalizer Bars -->
                  <div class="flex items-end justify-between h-10 px-1 gap-1 bg-surface-container-lowest/80 rounded p-1">
                    <div class="w-1.5 bg-primary/40 rounded-sm h-3 transition-all duration-300 eq-bar"></div>
                    <div class="w-1.5 bg-primary/60 rounded-sm h-6 transition-all duration-200 eq-bar"></div>
                    <div class="w-1.5 bg-primary rounded-sm h-8 transition-all duration-150 eq-bar"></div>
                    <div class="w-1.5 bg-primary-container rounded-sm h-4 transition-all duration-300 eq-bar"></div>
                    <div class="w-1.5 bg-secondary rounded-sm h-9 transition-all duration-250 eq-bar"></div>
                    <div class="w-1.5 bg-primary rounded-sm h-5 transition-all duration-200 eq-bar"></div>
                    <div class="w-1.5 bg-primary/80 rounded-sm h-7 transition-all duration-300 eq-bar"></div>
                    <div class="w-1.5 bg-primary/50 rounded-sm h-2 transition-all duration-150 eq-bar"></div>
                    <div class="w-1.5 bg-secondary rounded-sm h-8 transition-all duration-250 eq-bar"></div>
                    <div class="w-1.5 bg-primary-container rounded-sm h-4 transition-all duration-100 eq-bar"></div>
                    <div class="w-1.5 bg-primary rounded-sm h-9 transition-all duration-300 eq-bar"></div>
                    <div class="w-1.5 bg-primary/40 rounded-sm h-3 transition-all duration-200 eq-bar"></div>
                  </div>
                  <div class="flex items-center justify-between font-label-sm text-label-sm pt-1">
                    <span class="text-on-surface-variant">Master: 48kHz / 24-Bit WAV</span>
                    <span class="text-primary font-bold">148.0 BPM</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Marketplace Interactive Command Center (Filters, Search, Add Item Action) -->
      <section class="w-full bg-surface py-space-lg">
        <div class="max-w-7xl mx-auto px-gutter flex flex-col gap-space-lg">
          <!-- Top Filter & Management Bar -->
          <div class="flex flex-col md:flex-row md:items-center justify-between gap-space-md bg-surface-container-low p-space-md rounded-xl shadow-md">
            <!-- Search & Filter Cluster -->
            <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-space-sm flex-1">
              <div class="relative flex-1 min-w-[240px]">
                <span class="material-symbols-outlined absolute left-3 top-2.5 text-outline text-[20px]">search</span>
                <input class="w-full h-11 pl-10 pr-space-md bg-surface-container text-on-surface placeholder:text-outline font-body-sm text-body-sm rounded focus:outline-none focus:bg-surface-container-high transition-all" id="market-search-input" placeholder="ค้นหาชื่อลูป, โปรเจค, BPM, คีย์เพลง (เช่น 145 BPM, F#m)..." type="search"/>
              </div>
              <!-- Category Select Filter -->
              <div class="relative">
                <select class="w-full sm:w-auto h-11 px-space-md pr-8 bg-surface-container text-on-surface font-body-sm text-body-sm rounded appearance-none focus:outline-none focus:bg-surface-container-high cursor-pointer" id="market-category-filter">
                  <option value="ALL">ทุกลูป &amp; โปรเจค (All Items)</option>
                  <option value="LOOP_YOR">ลูปสายย่อ / สามช่า (140-150 BPM)</option>
                  <option value="FL_STUDIO">FL Studio Project (.flp)</option>
                  <option value="ABLETON">Ableton Live Project</option>
                  <option value="STEMS">Acapella / Stem Pack</option>
                  <option value="FREE">แจกฟรี (Free Drops)</option>
                  <option value="PREMIUM">พรีเมียม (VIP Studio)</option>
                </select>
                <span class="material-symbols-outlined absolute right-2.5 top-3 text-outline text-[18px] pointer-events-none">expand_more</span>
              </div>
            </div>

            <!-- Right Side: Item Counter & Silent Admin Add Item Action -->
            <div class="flex items-center gap-space-sm justify-between sm:justify-end">
              <div class="font-label-sm text-label-sm text-on-surface-variant">
                แสดง <span class="text-primary font-bold" id="item-count-badge">0</span> รายการ
              </div>
              <!-- Hidden for guest, revealed when logged in as secret admin -->
              <button class="hidden items-center gap-1.5 px-space-md py-2.5 rounded bg-primary text-on-primary font-headline-sm text-body-md font-semibold hover:bg-primary-fixed-dim transition-all shadow-md" id="admin-add-item-btn" type="button">
                <span class="material-symbols-outlined text-[20px]">add_circle</span>
                <span>+ เพิ่มช่องโปรโมทขายใหม่</span>
              </button>
            </div>
          </div>

          <!-- Live Category Pill Selector -->
          <div class="flex items-center gap-space-xs overflow-x-auto pb-1 scrollbar-none" id="category-pills-bar">
            <button class="cat-pill active shrink-0 px-space-md py-1.5 rounded font-label-md text-label-md bg-primary text-on-primary font-semibold transition-all" data-cat="ALL">ทั้งหมด</button>
            <button class="cat-pill shrink-0 px-space-md py-1.5 rounded font-label-md text-label-md bg-surface-container text-on-surface-variant hover:text-on-surface hover:bg-surface-container-high transition-all" data-cat="LOOP_YOR">ลูปสายย่อ / สามช่า</button>
            <button class="cat-pill shrink-0 px-space-md py-1.5 rounded font-label-md text-label-md bg-surface-container text-on-surface-variant hover:text-on-surface hover:bg-surface-container-high transition-all" data-cat="FL_STUDIO">FL Studio (.flp)</button>
            <button class="cat-pill shrink-0 px-space-md py-1.5 rounded font-label-md text-label-md bg-surface-container text-on-surface-variant hover:text-on-surface hover:bg-surface-container-high transition-all" data-cat="ABLETON">Ableton Project</button>
            <button class="cat-pill shrink-0 px-space-md py-1.5 rounded font-label-md text-label-md bg-surface-container text-on-surface-variant hover:text-on-surface hover:bg-surface-container-high transition-all" data-cat="STEMS">Acapella / Stems</button>
            <button class="cat-pill shrink-0 px-space-md py-1.5 rounded font-label-md text-label-md bg-surface-container text-on-surface-variant hover:text-on-surface hover:bg-surface-container-high transition-all" data-cat="FREE">แจกฟรี (Free)</button>
          </div>

          <!-- Main Product Grid Container -->
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-space-lg" id="product-grid">
            <!-- Rendered by JavaScript dynamically -->
          </div>

          <!-- Empty State Container -->
          <div class="hidden flex-col items-center justify-center py-space-xl text-center bg-surface-container-low rounded-xl p-space-xl" id="empty-state">
            <span class="material-symbols-outlined text-outline text-[48px] mb-space-sm">library_music</span>
            <h3 class="font-headline-md text-headline-md text-on-surface">ไม่พบรายการเสียงหรือโปรเจคที่ค้นหา</h3>
            <p class="font-body-md text-body-md text-on-surface-variant max-w-md mt-1">ลองเปลี่ยนคำค้นหา หรือเลือกหมวดหมู่อื่นเพื่อค้นหาลูปและโปรเจคที่คุณต้องการ</p>
            <button class="mt-space-md px-space-md py-2 rounded bg-surface-container-high text-primary hover:bg-surface-bright font-label-md text-label-md transition-all" id="reset-filter-btn" type="button">
              ล้างตัวกรองทั้งหมด
            </button>
          </div>
        </div>
      </section>

      <!-- Sticky Bottom Global Audio Preview Player Bar -->
      <aside class="sticky bottom-0 w-full z-40 bg-surface-container-lowest/95 backdrop-blur-xl shadow-2xl transition-all duration-300" id="audio-preview-bar">
        <div class="max-w-7xl mx-auto px-gutter py-space-sm flex flex-col md:flex-row items-center justify-between gap-space-sm">
          <!-- Player Metadata Track Info -->
          <div class="flex items-center gap-space-sm min-w-0 w-full md:w-1/3">
            <button class="flex items-center justify-center w-11 h-11 rounded-full bg-primary text-on-primary hover:scale-105 transition-transform shrink-0 shadow-lg" id="player-main-toggle" type="button">
              <span class="material-symbols-outlined text-[24px]" id="player-main-icon">play_arrow</span>
            </button>
            <div class="flex flex-col min-w-0">
              <span class="font-headline-sm text-body-md font-semibold text-on-surface truncate" id="player-track-title">
                เลือกฟังตัวอย่างลูป (Select a preview)
              </span>
              <div class="flex items-center gap-2 font-label-sm text-label-sm text-outline">
                <span class="text-primary font-bold" id="player-track-bpm">--- BPM</span>
                <span>•</span>
                <span id="player-track-key">Key: --</span>
                <span>•</span>
                <span id="player-track-category">Thanakit Sound</span>
              </div>
            </div>
          </div>

          <!-- Scrub Waveform Simulator -->
          <div class="flex-1 w-full flex items-center gap-space-sm">
            <span class="font-label-sm text-label-sm text-outline w-10 text-right" id="player-current-time">0:00</span>
            <div class="relative flex-1 h-9 bg-surface-container-low rounded cursor-pointer overflow-hidden flex items-center px-1" id="waveform-scrub-bar">
              <div class="absolute inset-0 flex items-center justify-between px-2 gap-0.5 pointer-events-none opacity-40">
                <span class="w-1 bg-on-surface h-3 rounded"></span>
                <span class="w-1 bg-on-surface h-6 rounded"></span>
                <span class="w-1 bg-on-surface h-8 rounded"></span>
                <span class="w-1 bg-on-surface h-4 rounded"></span>
                <span class="w-1 bg-on-surface h-7 rounded"></span>
                <span class="w-1 bg-on-surface h-9 rounded"></span>
                <span class="w-1 bg-on-surface h-5 rounded"></span>
                <span class="w-1 bg-on-surface h-8 rounded"></span>
                <span class="w-1 bg-on-surface h-4 rounded"></span>
                <span class="w-1 bg-on-surface h-6 rounded"></span>
                <span class="w-1 bg-on-surface h-7 rounded"></span>
                <span class="w-1 bg-on-surface h-3 rounded"></span>
                <span class="w-1 bg-on-surface h-9 rounded"></span>
                <span class="w-1 bg-on-surface h-6 rounded"></span>
                <span class="w-1 bg-on-surface h-4 rounded"></span>
                <span class="w-1 bg-on-surface h-8 rounded"></span>
                <span class="w-1 bg-on-surface h-5 rounded"></span>
                <span class="w-1 bg-on-surface h-7 rounded"></span>
                <span class="w-1 bg-on-surface h-3 rounded"></span>
                <span class="w-1 bg-on-surface h-6 rounded"></span>
              </div>
              <div class="h-full bg-primary/30 rounded transition-all duration-100" id="player-progress-fill" style="width: 0%;"></div>
              <div class="absolute top-0 bottom-0 w-0.5 bg-primary transition-all duration-100" id="player-playhead" style="left: 0%;"></div>
            </div>
            <span class="font-label-sm text-label-sm text-outline w-10" id="player-total-time">0:30</span>
          </div>

          <!-- Action Button on Player Bar -->
          <div class="flex items-center gap-space-sm shrink-0 w-full md:w-auto justify-end">
            <a class="flex items-center gap-1.5 px-space-md py-2 rounded bg-primary text-on-primary font-label-md text-label-md font-semibold hover:bg-primary-fixed-dim transition-all shadow-md" href="#" id="player-direct-buy-btn" rel="noopener noreferrer" target="_blank">
              <span class="material-symbols-outlined text-[16px]">download</span>
              <span id="player-buy-label">ดาวน์โหลด / ซื้อ</span>
            </a>
          </div>
        </div>
      </aside>

      <!-- Community & Official Social Section -->
      <section class="w-full bg-surface-container-lowest py-space-xl">
        <div class="max-w-7xl mx-auto px-gutter flex flex-col gap-space-lg">
          <div class="flex flex-col gap-1 text-center items-center">
            <span class="font-label-sm text-label-sm text-primary uppercase tracking-widest">CONNECT WITH THANAKIT REMIXER</span>
            <h2 class="font-headline-lg text-headline-lg text-on-surface">ช่องทางติดตามและติดต่อสอบถามโปรเจคพิเศษ</h2>
            <p class="font-body-md text-body-md text-on-surface-variant max-w-xl">
              สามารถติดต่อสั่งทำเพลงพิเศษ ขอตัดต่อรีมิกซ์ หรือปรึกษาไฟล์โปรเจคได้โดยตรงผ่านโซเชียลมีเดียหลัก
            </p>
          </div>
          <div class="grid grid-cols-1 md:grid-cols-2 gap-space-lg max-w-4xl mx-auto w-full">
            <!-- YouTube Channel Card -->
            <a class="flex flex-col p-space-lg rounded-xl bg-surface-container-low hover:bg-surface-container transition-all group shadow-lg" href="https://youtube.com/@thanakit-rmx" rel="noopener noreferrer" target="_blank">
              <div class="flex items-center justify-between pb-space-sm">
                <div class="flex items-center gap-space-sm">
                  <span class="flex items-center justify-center w-12 h-12 rounded-lg bg-surface-container-high text-primary group-hover:scale-110 transition-transform">
                    <span class="material-symbols-outlined text-[28px]">smart_display</span>
                  </span>
                  <div class="flex flex-col">
                    <span class="font-headline-sm text-headline-sm text-on-surface">YouTube Official</span>
                    <span class="font-label-sm text-label-sm text-primary">@thanakit-rmx</span>
                  </div>
                </div>
                <span class="material-symbols-outlined text-outline group-hover:text-primary transition-colors">open_in_new</span>
              </div>
              <p class="font-body-sm text-body-sm text-on-surface-variant mt-2 leading-relaxed">
                รับฟังเดโมเพลงใหม่ล่าสุด สไตล์สามช่า รีมิกซ์สายย่อ และคลิปสอนเซ็ตติ้ง EQ เบสแน่นๆ สำหรับดีเจ
              </p>
              <div class="flex items-center gap-2 mt-4 pt-space-sm text-primary font-label-md text-label-md">
                <span>กดติดตามช่อง YouTube</span>
                <span class="material-symbols-outlined text-[16px] group-hover:translate-x-1 transition-transform">arrow_forward</span>
              </div>
            </a>

            <!-- Facebook Fanpage Card -->
            <a class="flex flex-col p-space-lg rounded-xl bg-surface-container-low hover:bg-surface-container transition-all group shadow-lg" href="https://www.facebook.com/thanakitrmxer2004" rel="noopener noreferrer" target="_blank">
              <div class="flex items-center justify-between pb-space-sm">
                <div class="flex items-center gap-space-sm">
                  <span class="flex items-center justify-center w-12 h-12 rounded-lg bg-surface-container-high text-primary group-hover:scale-110 transition-transform">
                    <span class="material-symbols-outlined text-[28px]">public</span>
                  </span>
                  <div class="flex flex-col">
                    <span class="font-headline-sm text-headline-sm text-on-surface">Facebook Page</span>
                    <span class="font-label-sm text-label-sm text-primary">thanakitrmxer2004</span>
                  </div>
                </div>
                <span class="material-symbols-outlined text-outline group-hover:text-primary transition-colors">open_in_new</span>
              </div>
              <p class="font-body-sm text-body-sm text-on-surface-variant mt-2 leading-relaxed">
                ติดต่อสอบถาม ซื้องานแพ็คเหมา สั่งทำเพลงสายย่อเฉพาะบุคคล หรือแจ้งปัญหาไฟล์ดาวน์โหลดได้ตลอด 24 ชม.
              </p>
              <div class="flex items-center gap-2 mt-4 pt-space-sm text-primary font-label-md text-label-md">
                <span>ส่งข้อความ Messenger</span>
                <span class="material-symbols-outlined text-[16px] group-hover:translate-x-1 transition-transform">arrow_forward</span>
              </div>
            </a>
          </div>
        </div>
      </section>

      <!-- ==================== MODALS & FORMS ==================== -->
      <!-- 1. Authentication Modal (Login / Register Tab) -->
      <div class="fixed inset-0 z-50 hidden flex items-center justify-center bg-black/80 backdrop-blur-md p-space-md" id="auth-modal">
        <div class="relative w-full max-w-md bg-surface-container-low p-space-xl rounded-xl shadow-2xl flex flex-col gap-space-md">
          <button class="absolute top-4 right-4 p-1 rounded hover:bg-surface-container-high text-outline hover:text-on-surface" id="close-auth-modal-btn" type="button">
            <span class="material-symbols-outlined">close</span>
          </button>
          <div class="flex flex-col gap-1">
            <span class="font-label-sm text-label-sm text-primary uppercase tracking-widest">THANAKIT SOUND ACCOUNT</span>
            <h2 class="font-headline-md text-headline-md text-on-surface" id="auth-modal-title">เข้าสู่ระบบสมาชิก</h2>
          </div>
          <div class="flex rounded bg-surface-container p-1 gap-1">
            <button class="flex-1 py-1.5 rounded font-label-md text-label-md bg-primary text-on-primary font-semibold transition-all" id="auth-tab-login" type="button">
              เข้าสู่ระบบ (Login)
            </button>
            <button class="flex-1 py-1.5 rounded font-label-md text-label-md text-on-surface-variant hover:text-on-surface transition-all" id="auth-tab-register" type="button">
              สมัครสมาชิก (Register)
            </button>
          </div>
          <form class="flex flex-col gap-space-sm" id="auth-form">
            <div class="flex flex-col gap-1">
              <label class="font-label-sm text-label-sm text-on-surface-variant">อีเมล (Email)</label>
              <input class="h-10 px-space-md bg-surface-container text-on-surface rounded font-body-sm text-body-sm focus:outline-none focus:bg-surface-container-high" id="auth-email-input" placeholder="user@gmail.com" required="" type="email"/>
            </div>
            <div class="flex flex-col gap-1">
              <div class="flex items-center justify-between">
                <label class="font-label-sm text-label-sm text-on-surface-variant">รหัสผ่าน (Password)</label>
                <span class="font-label-sm text-label-sm text-outline" id="auth-pwd-hint">รหัส 1 - 8 ตัวอักษร</span>
              </div>
              <input class="h-10 px-space-md bg-surface-container text-on-surface rounded font-body-sm text-body-sm focus:outline-none focus:bg-surface-container-high" id="auth-password-input" maxlength="8" minlength="1" placeholder="รหัสผ่าน 1 ถึง 8 ตัว" required="" type="password"/>
            </div>
            <div class="hidden text-error font-body-sm text-body-sm p-2 rounded bg-error-container/20" id="auth-error-msg"></div>
            <button class="mt-space-sm h-11 rounded bg-primary text-on-primary font-label-md text-label-md font-semibold hover:bg-primary-fixed-dim transition-all shadow-md" id="auth-submit-btn" type="submit">
              เข้าสู่ระบบ
            </button>
          </form>
          <p class="font-label-sm text-label-sm text-outline text-center leading-relaxed">
            ระบบรองรับการสมัครสมาชิกด้วยรหัสผ่าน 1-8 ตัว เพื่อความสะดวกในการดาวน์โหลดโปรเจค
          </p>
        </div>
      </div>

      <!-- 2. Product Add / Edit Modal (CRUD System) -->
      <div class="fixed inset-0 z-50 hidden flex items-center justify-center bg-black/80 backdrop-blur-md p-space-md overflow-y-auto" id="crud-modal">
        <div class="relative w-full max-w-xl my-8 bg-surface-container-low p-space-xl rounded-xl shadow-2xl flex flex-col gap-space-md">
          <button class="absolute top-4 right-4 p-1 rounded hover:bg-surface-container-high text-outline hover:text-on-surface" id="close-crud-modal-btn" type="button">
            <span class="material-symbols-outlined">close</span>
          </button>
          <div class="flex flex-col gap-1">
            <span class="font-label-sm text-label-sm text-primary uppercase tracking-widest">PRODUCT ITEM MANAGER</span>
            <h2 class="font-headline-md text-headline-md text-on-surface" id="crud-modal-title">เพิ่มรายการโปรโมท / ลูปใหม่</h2>
          </div>
          <form class="flex flex-col gap-space-sm" id="crud-form">
            <input id="crud-item-id" type="hidden" value=""/>
            <div class="flex flex-col gap-1">
              <label class="font-label-sm text-label-sm text-on-surface-variant">ชื่อลูป / ชื่อโปรเจกต์ (Title) *</label>
              <input class="h-10 px-space-md bg-surface-container text-on-surface rounded font-body-sm text-body-sm focus:outline-none focus:bg-surface-container-high" id="crud-title-input" placeholder="เช่น ลูปสามช่าโจ๊ะๆ 148 BPM (FL Studio Remixer)" required="" type="text"/>
            </div>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-space-sm">
              <div class="flex flex-col gap-1">
                <label class="font-label-sm text-label-sm text-on-surface-variant">หมวดหมู่ (Category) *</label>
                <select class="h-10 px-space-md bg-surface-container text-on-surface rounded font-body-sm text-body-sm focus:outline-none focus:bg-surface-container-high" id="crud-cat-input">
                  <option value="LOOP_YOR">ลูปสายย่อ / สามช่า</option>
                  <option value="FL_STUDIO">FL Studio Project (.flp)</option>
                  <option value="ABLETON">Ableton Live Project</option>
                  <option value="STEMS">Acapella / Stems</option>
                  <option value="FREE">แจกฟรี (Free Drop)</option>
                  <option value="PREMIUM">พรีเมียม (VIP Studio)</option>
                </select>
              </div>
              <div class="flex flex-col gap-1">
                <label class="font-label-sm text-label-sm text-on-surface-variant">ราคาขาย (Price) *</label>
                <input class="h-10 px-space-md bg-surface-container text-on-surface rounded font-body-sm text-body-sm focus:outline-none focus:bg-surface-container-high" id="crud-price-input" placeholder="เช่น แจกฟรี หรือ ฿290" required="" type="text"/>
              </div>
            </div>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-space-sm">
              <div class="flex flex-col gap-1">
                <label class="font-label-sm text-label-sm text-on-surface-variant">BPM &amp; คีย์เพลง (BPM / Key)</label>
                <input class="h-10 px-space-md bg-surface-container text-on-surface rounded font-body-sm text-body-sm focus:outline-none focus:bg-surface-container-high" id="crud-bpm-input" placeholder="เช่น 148 BPM - Em Key" type="text"/>
              </div>
              <div class="flex flex-col gap-1">
                <label class="font-label-sm text-label-sm text-on-surface-variant">ป้ายแท็กกำกับ (Badge)</label>
                <input class="h-10 px-space-md bg-surface-container text-on-surface rounded font-body-sm text-body-sm focus:outline-none focus:bg-surface-container-high" id="crud-badge-input" placeholder="เช่น [FL Studio Project] หรือ [HOT 150 BPM]" type="text"/>
              </div>
            </div>
            <div class="flex flex-col gap-1">
              <label class="font-label-sm text-label-sm text-on-surface-variant">ลิงก์สำหรับดาวน์โหลด / สั่งซื้อ (URL) *</label>
              <input class="h-10 px-space-md bg-surface-container text-on-surface rounded font-body-sm text-body-sm focus:outline-none focus:bg-surface-container-high" id="crud-link-input" placeholder="เช่น https://drive.google.com/... หรือ ลิงก์ร้านค้า Facebook" required="" type="url"/>
            </div>
            <div class="flex flex-col gap-1">
              <label class="font-label-sm text-label-sm text-on-surface-variant">ลิงก์รูปภาพหน้าปก (Cover Image URL) *</label>
              <div class="flex gap-space-xs">
                <input class="flex-1 h-10 px-space-md bg-surface-container text-on-surface rounded font-body-sm text-body-sm focus:outline-none focus:bg-surface-container-high" id="crud-image-input" placeholder="วาง URL รูปภาพปก..." required="" type="text"/>
                <button class="px-space-md py-2 rounded bg-surface-container-high text-on-surface font-label-sm text-label-sm hover:bg-surface-bright transition-all" id="crud-img-random-btn" title="ใช้รูปภาพพรีเซ็ตธีม Thanakit Sound" type="button">
                  สุ่มรูปพรีเซ็ต
                </button>
              </div>
            </div>
            <div class="flex flex-col gap-1">
              <span class="font-label-sm text-label-sm text-outline">ตัวอย่างภาพปก (Preview)</span>
              <div class="w-full h-36 rounded bg-surface-container flex items-center justify-center overflow-hidden">
                <img class="w-full h-full object-cover" id="crud-image-preview" src="https://images.unsplash.com/photo-1598488035139-bdbb2231ce04?auto=format&fit=crop&w=800&q=80" alt="Cover Preview"/>
              </div>
            </div>
            <div class="flex flex-col gap-1">
              <label class="font-label-sm text-label-sm text-on-surface-variant">รายละเอียดสั้นๆ (Description)</label>
              <textarea class="p-space-sm bg-surface-container text-on-surface rounded font-body-sm text-body-sm focus:outline-none focus:bg-surface-container-high" id="crud-desc-input" placeholder="รายละเอียดของไฟล์ เช่น มีไฟล์ลูปกลอง เบส และเมโลดี้ครบเซ็ต..." rows="2"></textarea>
            </div>
            <button class="mt-space-sm h-11 rounded bg-primary text-on-primary font-label-md text-label-md font-semibold hover:bg-primary-fixed-dim transition-all shadow-md" id="crud-submit-btn" type="submit">
              บันทึกข้อมูล
            </button>
          </form>
        </div>
      </div>

      <!-- 3. Change Image Quick Modal -->
      <div class="fixed inset-0 z-50 hidden flex items-center justify-center bg-black/80 backdrop-blur-md p-space-md" id="image-modal">
        <div class="relative w-full max-w-md bg-surface-container-low p-space-xl rounded-xl shadow-2xl flex flex-col gap-space-md">
          <button class="absolute top-4 right-4 p-1 rounded hover:bg-surface-container-high text-outline hover:text-on-surface" id="close-image-modal-btn" type="button">
            <span class="material-symbols-outlined">close</span>
          </button>
          <div class="flex flex-col gap-1">
            <span class="font-label-sm text-label-sm text-primary uppercase tracking-widest">QUICK IMAGE UPDATE</span>
            <h2 class="font-headline-md text-headline-md text-on-surface">เปลี่ยนรูปภาพปกสินค้า</h2>
          </div>
          <input id="image-target-id" type="hidden" value=""/>
          <div class="flex flex-col gap-space-sm">
            <label class="font-label-sm text-label-sm text-on-surface-variant">ใส่ URL ของรูปภาพใหม่</label>
            <input class="h-10 px-space-md bg-surface-container text-on-surface rounded font-body-sm text-body-sm focus:outline-none focus:bg-surface-container-high" id="quick-image-url-input" placeholder="https://..." type="text"/>
            <div class="flex gap-space-xs">
              <button class="flex-1 py-1.5 rounded bg-surface-container-high text-on-surface-variant font-label-sm text-label-sm hover:text-on-surface" id="quick-preset-1" type="button">ธีมสตูดิโอ 1</button>
              <button class="flex-1 py-1.5 rounded bg-surface-container-high text-on-surface-variant font-label-sm text-label-sm hover:text-on-surface" id="quick-preset-2" type="button">ธีมสตรอว์เบอร์รี่ 2</button>
            </div>
            <button class="mt-space-sm h-11 rounded bg-primary text-on-primary font-label-md text-label-md font-semibold hover:bg-primary-fixed-dim transition-all shadow-md" id="save-quick-image-btn" type="button">
              อัปเดตรูปภาพ
            </button>
          </div>
        </div>
      </div>

      <!-- 4. Delete Confirmation Modal -->
      <div class="fixed inset-0 z-50 hidden flex items-center justify-center bg-black/80 backdrop-blur-md p-space-md" id="delete-modal">
        <div class="relative w-full max-w-sm bg-surface-container-low p-space-lg rounded-xl shadow-2xl flex flex-col gap-space-md text-center items-center">
          <span class="flex items-center justify-center w-12 h-12 rounded-full bg-error/20 text-error">
            <span class="material-symbols-outlined text-[28px]">delete_forever</span>
          </span>
          <div class="flex flex-col gap-1">
            <h3 class="font-headline-md text-headline-md text-on-surface">ยืนยันการลบรายการนี้?</h3>
            <p class="font-body-sm text-body-sm text-on-surface-variant">
              รายการลูปหรือโปรเจกต์นี้จะถูกลบออกจากระบบทันทีและไม่สามารถกู้คืนได้
            </p>
          </div>
          <input id="delete-target-id" type="hidden" value=""/>
          <div class="flex items-center gap-space-sm w-full mt-space-sm">
            <button class="flex-1 h-10 rounded bg-surface-container text-on-surface font-label-md text-label-md hover:bg-surface-container-high transition-all" id="cancel-delete-btn" type="button">
              ยกเลิก
            </button>
            <button class="flex-1 h-10 rounded bg-error text-on-error font-label-md text-label-md font-semibold hover:bg-error/80 transition-all" id="confirm-delete-btn" type="button">
              ยืนยันการลบ
            </button>
          </div>
        </div>
      </div>
    </div>

    <!-- Client Logic & Reactive State Architecture -->
    <script>
      (function() {
        const ADMIN_CREDENTIALS = {
          email: "kuykuythanakitremixer@gmail.com",
          pass: "16022004"
        };

        const PRESET_IMAGES = [
          "https://images.unsplash.com/photo-1598488035139-bdbb2231ce04?auto=format&fit=crop&w=800&q=80",
          "https://images.unsplash.com/photo-1511671782779-c97d3d27a1d4?auto=format&fit=crop&w=800&q=80",
          "https://images.unsplash.com/photo-1514525253161-7a46d19cd819?auto=format&fit=crop&w=800&q=80",
          "https://images.unsplash.com/photo-1508700115892-45ecd05ae2ad?auto=format&fit=crop&w=800&q=80",
          "https://images.unsplash.com/photo-1470225620780-dba8ba36b745?auto=format&fit=crop&w=800&q=80"
        ];

        let productItems = [
          {
            id: "item_01",
            title: "ลูปสามช่าสายย่อ VIP Mega Drop 2024",
            category: "LOOP_YOR",
            price: "฿250",
            bpmKey: "148 BPM - Em",
            badge: "[Thai Remix Loop]",
            downloadUrl: "https://www.facebook.com/thanakitrmxer2004",
            imageUrl: PRESET_IMAGES[0],
            desc: "ลูปกลองสามช่ากระแทกหู พร้อมเบสสายย่อ 808 หนักแน่น เหมาะสำหรับงานเครื่องเสียงและผับ"
          },
          {
            id: "item_02",
            title: "FL Studio Project: เพลงแดนซ์ทรงซ้อ Full Stems",
            category: "FL_STUDIO",
            price: "฿390",
            bpmKey: "150 BPM - Am",
            badge: "[FL Studio 21]",
            downloadUrl: "https://www.facebook.com/thanakitrmxer2004",
            imageUrl: PRESET_IMAGES[1],
            desc: "โปรเจกต์เต็ม .flp พร้อมไฟล์มิกซ์ Master พร้อมปลั๊กอินมาตรฐาน เปิดแล้วเล่นสดได้ทันที"
          },
          {
            id: "item_03",
            title: "Free Pack: แคนสด & แซมเปิ้ลเครื่องเป่าพื้นบ้าน 145BPM",
            category: "FREE",
            price: "แจกฟรี",
            bpmKey: "145 BPM - Dm",
            badge: "[FREE DOWNLOAD]",
            downloadUrl: "https://youtube.com/@thanakit-rmx",
            imageUrl: PRESET_IMAGES[2],
            desc: "เสียงแคน พิณ และเสียงซาวด์เอฟเฟกต์หมอลำซิ่ง คลีนสัญญาณเสียง 24-bit ใช้งานฟรีไม่มีลิขสิทธิ์"
          },
          {
            id: "item_04",
            title: "Ableton Live Remixer Template: รถแห่พลังเสียง 2024",
            category: "ABLETON",
            price: "฿450",
            bpmKey: "146 BPM - Bm",
            badge: "[Ableton 11+]",
            downloadUrl: "https://www.facebook.com/thanakitrmxer2004",
            imageUrl: PRESET_IMAGES[3],
            desc: "เทมเพลตสำหรับเล่นสด ดีเจรถแห่ ดีเจสตรีมมิ่ง แมปปิ้งคอนโทรลเลอร์พร้อมใช้งาน"
          },
          {
            id: "item_05",
            title: "Vocal Chop & Female Acapella Drill-Thai Pack",
            category: "STEMS",
            price: "฿190",
            bpmKey: "142 BPM - G#m",
            badge: "[Vocals & Stems]",
            downloadUrl: "https://www.facebook.com/thanakitrmxer2004",
            imageUrl: PRESET_IMAGES[4],
            desc: "เสียงร้องคอรัสท่อนฮุค และเสียงพูดภาษาไทยสไตล์รีมิกซ์สายย่อ ปรับคีย์จูนเสียงคมกริบ"
          },
          {
            id: "item_06",
            title: "พรีเมียมแพ็ค รวม 50 ลูปเบสเด้งๆ ไม่ติดลิขสิทธิ์",
            category: "PREMIUM",
            price: "฿590",
            bpmKey: "145-152 BPM",
            badge: "[VIP Bundle]",
            downloadUrl: "https://www.facebook.com/thanakitrmxer2004",
            imageUrl: PRESET_IMAGES[0],
            desc: "ชุดรวมลูปเบสสามช่าและลูปสแนร์ที่ดีที่สุดของ Thanakit Remixer อัปเดตล่าสุด"
          }
        ];

        let currentUser = null;
        let currentFilter = "ALL";
        let searchQuery = "";
        let activePlayingItem = null;
        let isPlaying = false;
        let playbackInterval = null;
        let currentPlayProgress = 0;

        const productGrid = document.getElementById("product-grid");
        const emptyState = document.getElementById("empty-state");
        const itemCountBadge = document.getElementById("item-count-badge");
        const adminAddItemBtn = document.getElementById("admin-add-item-btn");
        const currentUserDisplay = document.getElementById("current-user-display");
        const openAuthModalBtn = document.getElementById("open-auth-modal-btn");
        const authBtnText = document.getElementById("auth-btn-text");
        const quickToggleAdminBtn = document.getElementById("quick-toggle-admin-btn");
        const marketSearchInput = document.getElementById("market-search-input");
        const marketCategoryFilter = document.getElementById("market-category-filter");
        const categoryPillsBar = document.getElementById("category-pills-bar");
        const resetFilterBtn = document.getElementById("reset-filter-btn");

        const authModal = document.getElementById("auth-modal");
        const closeAuthModalBtn = document.getElementById("close-auth-modal-btn");
        const authModalTitle = document.getElementById("auth-modal-title");
        const authTabLogin = document.getElementById("auth-tab-login");
        const authTabRegister = document.getElementById("auth-tab-register");
        const authForm = document.getElementById("auth-form");
        const authEmailInput = document.getElementById("auth-email-input");
        const authPasswordInput = document.getElementById("auth-password-input");
        const authErrorMsg = document.getElementById("auth-error-msg");
        const authSubmitBtn = document.getElementById("auth-submit-btn");

        const crudModal = document.getElementById("crud-modal");
        const closeCrudModalBtn = document.getElementById("close-crud-modal-btn");
        const crudModalTitle = document.getElementById("crud-modal-title");
        const crudForm = document.getElementById("crud-form");
        const crudItemId = document.getElementById("crud-item-id");
        const crudTitleInput = document.getElementById("crud-title-input");
        const crudCatInput = document.getElementById("crud-cat-input");
        const crudPriceInput = document.getElementById("crud-price-input");
        const crudBpmInput = document.getElementById("crud-bpm-input");
        const crudBadgeInput = document.getElementById("crud-badge-input");
        const crudLinkInput = document.getElementById("crud-link-input");
        const crudImageInput = document.getElementById("crud-image-input");
        const crudImagePreview = document.getElementById("crud-image-preview");
        const crudDescInput = document.getElementById("crud-desc-input");
        const crudImgRandomBtn = document.getElementById("crud-img-random-btn");

        const imageModal = document.getElementById("image-modal");
        const closeImageModalBtn = document.getElementById("close-image-modal-btn");
        const imageTargetId = document.getElementById("image-target-id");
        const quickImageUrlInput = document.getElementById("quick-image-url-input");
        const quickPreset1 = document.getElementById("quick-preset-1");
        const quickPreset2 = document.getElementById("quick-preset-2");
        const saveQuickImageBtn = document.getElementById("save-quick-image-btn");

        const deleteModal = document.getElementById("delete-modal");
        const deleteTargetId = document.getElementById("delete-target-id");
        const cancelDeleteBtn = document.getElementById("cancel-delete-btn");
        const confirmDeleteBtn = document.getElementById("confirm-delete-btn");

        const playerMainToggle = document.getElementById("player-main-toggle");
        const playerMainIcon = document.getElementById("player-main-icon");
        const playerTrackTitle = document.getElementById("player-track-title");
        const playerTrackBpm = document.getElementById("player-track-bpm");
        const playerTrackKey = document.getElementById("player-track-key");
        const playerTrackCategory = document.getElementById("player-track-category");
        const playerCurrentTime = document.getElementById("player-current-time");
        const playerProgressFill = document.getElementById("player-progress-fill");
        const playerPlayhead = document.getElementById("player-playhead");
        const playerDirectBuyBtn = document.getElementById("player-direct-buy-btn");
        const playerBuyLabel = document.getElementById("player-buy-label");
        const waveformScrubBar = document.getElementById("waveform-scrub-bar");
        const deckStatusText = document.getElementById("deck-status-text");

        function showToast(message, type = "info") {
          const container = document.getElementById("toast-container");
          const toast = document.createElement("div");
          toast.className = "pointer-events-auto flex items-center gap-2 px-space-md py-space-sm rounded bg-surface-container-high text-on-surface shadow-xl text-body-sm font-body-sm transition-all duration-300 transform translate-y-2 opacity-0";
          
          let icon = "info";
          if (type === "success") icon = "check_circle";
          if (type === "error") icon = "error";
          if (type === "admin") icon = "admin_panel_settings";

          toast.innerHTML = `
            <span class="material-symbols-outlined text-[18px] ${type === 'success' || type === 'admin' ? 'text-primary' : type === 'error' ? 'text-error' : 'text-outline'}">${icon}</span>
            <span>${message}</span>
          `;

          container.appendChild(toast);
          requestAnimationFrame(() => {
            toast.classList.remove("translate-y-2", "opacity-0");
          });

          setTimeout(() => {
            toast.classList.add("translate-y-2", "opacity-0");
            setTimeout(() => toast.remove(), 300);
          }, 3500);
        }

        function renderProducts() {
          const filtered = productItems.filter(item => {
            const matchCategory = (currentFilter === "ALL") || 
                                  (item.category === currentFilter) ||
                                  (currentFilter === "FREE" && item.price.includes("ฟรี"));
            
            const q = searchQuery.toLowerCase().trim();
            const matchSearch = !q || 
              item.title.toLowerCase().includes(q) || 
              item.bpmKey.toLowerCase().includes(q) || 
              item.desc.toLowerCase().includes(q) ||
              item.badge.toLowerCase().includes(q);

            return matchCategory && matchSearch;
          });

          itemCountBadge.textContent = filtered.length;

          if (filtered.length === 0) {
            productGrid.innerHTML = "";
            emptyState.classList.remove("hidden");
            emptyState.classList.add("flex");
            return;
          }

          emptyState.classList.add("hidden");
          emptyState.classList.remove("flex");

          const isAdmin = currentUser && currentUser.isAdmin;

          productGrid.innerHTML = filtered.map(item => {
            const isCurrentActive = activePlayingItem && activePlayingItem.id === item.id;
            const isFree = item.price.includes("ฟรี") || item.price.toLowerCase().includes("free");

            return `
              <div class="relative flex flex-col rounded-xl overflow-hidden bg-surface-container-low hover:bg-surface-container transition-all group shadow-md" data-id="${item.id}">
                <div class="relative w-full h-48 bg-surface-container-lowest overflow-hidden">
                  <img src="${item.imageUrl}" alt="${item.title}" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500" onerror="this.src='https://images.unsplash.com/photo-1598488035139-bdbb2231ce04?auto=format&fit=crop&w=800&q=80'" />
                  <div class="absolute inset-0 bg-gradient-to-t from-surface-container-low via-transparent to-black/40"></div>
                  <div class="absolute top-3 left-3 flex items-center gap-1">
                    <span class="px-2 py-0.5 rounded font-label-sm text-label-sm bg-surface-container-highest/90 backdrop-blur-sm text-primary font-semibold">
                      ${item.badge || item.category}
                    </span>
                    ${isFree ? `<span class="px-2 py-0.5 rounded font-label-sm text-label-sm bg-primary text-on-primary font-bold">FREE</span>` : ''}
                  </div>
                  <div class="absolute top-3 right-3 px-2.5 py-1 rounded bg-surface-dim/90 backdrop-blur-sm font-label-md text-label-md text-on-surface font-bold">
                    ${item.price}
                  </div>
                  <button type="button" class="card-play-btn absolute bottom-3 right-3 flex items-center justify-center w-11 h-11 rounded-full bg-primary text-on-primary shadow-lg hover:scale-110 active:scale-95 transition-transform" data-id="${item.id}">
                    <span class="material-symbols-outlined text-[24px]">
                      ${isCurrentActive && isPlaying ? 'pause' : 'play_arrow'}
                    </span>
                  </button>
                  ${isAdmin ? `
                    <button type="button" class="card-change-img-btn absolute bottom-3 left-3 flex items-center gap-1 px-2 py-1 rounded bg-surface-dim/80 backdrop-blur-sm text-on-surface hover:text-primary font-label-sm text-label-sm transition-colors" data-id="${item.id}" title="เปลี่ยนรูปภาพปก">
                      <span class="material-symbols-outlined text-[14px]">image</span>
                      <span>เปลี่ยนภาพ</span>
                    </button>
                  ` : ''}
                </div>
                <div class="flex flex-col flex-1 p-space-md gap-space-sm">
                  <div class="flex items-center justify-between font-label-sm text-label-sm text-outline">
                    <span class="text-primary font-semibold">${item.bpmKey || '148 BPM'}</span>
                    <span>Thanakit Sound</span>
                  </div>
                  <h3 class="font-headline-sm text-body-lg font-semibold text-on-surface line-clamp-2 leading-snug group-hover:text-primary transition-colors">
                    ${item.title}
                  </h3>
                  <p class="font-body-sm text-body-sm text-on-surface-variant line-clamp-2 leading-relaxed flex-1">
                    ${item.desc || 'ชุดลูปรีมิกซ์คุณภาพสูง บันทึกและปรับแต่งสำหรับเสียงเบสหนักแน่น'}
                  </p>
                  <div class="flex items-center gap-space-xs pt-space-xs">
                    <a href="${item.downloadUrl}" target="_blank" rel="noopener noreferrer" class="flex-1 flex items-center justify-center gap-1.5 h-10 rounded bg-surface-container-high hover:bg-primary hover:text-on-primary text-on-surface font-label-md text-label-md font-semibold transition-all">
                      <span class="material-symbols-outlined text-[16px]">download</span>
                      <span>${isFree ? 'ดาวน์โหลดฟรี' : 'สั่งซื้อ / ดาวน์โหลด'}</span>
                    </a>
                    <button type="button" class="card-play-btn p-2 rounded bg-surface-container-high hover:bg-surface-container-highest text-on-surface-variant hover:text-primary transition-colors" data-id="${item.id}" title="ฟังเสียงตัวอย่าง">
                      <span class="material-symbols-outlined text-[20px]">
                        ${isCurrentActive && isPlaying ? 'pause_circle' : 'volume_up'}
                      </span>
                    </button>
                  </div>
                  ${isAdmin ? `
                    <div class="flex items-center justify-between pt-2 border-t border-surface-container-highest/60 font-label-sm text-label-sm">
                      <div class="flex items-center gap-2">
                        <button type="button" class="card-edit-btn flex items-center gap-1 text-primary hover:underline" data-id="${item.id}">
                          <span class="material-symbols-outlined text-[14px]">edit</span>
                          <span>แก้ไข</span>
                        </button>
                        <button type="button" class="card-delete-btn flex items-center gap-1 text-error hover:underline" data-id="${item.id}">
                          <span class="material-symbols-outlined text-[14px]">delete</span>
                          <span>ลบ</span>
                        </button>
                      </div>
                      <span class="text-outline text-[10px]">ID: ${item.id}</span>
                    </div>
                  ` : ''}
                </div>
              </div>
            `;
          }).join("");

          attachCardEventListeners();
        }

        function attachCardEventListeners() {
          document.querySelectorAll(".card-play-btn").forEach(btn => {
            btn.addEventListener("click", (e) => {
              e.stopPropagation();
              togglePlayItem(btn.getAttribute("data-id"));
            });
          });
          document.querySelectorAll(".card-edit-btn").forEach(btn => {
            btn.addEventListener("click", (e) => {
              e.stopPropagation();
              openEditModal(btn.getAttribute("data-id"));
            });
          });
          document.querySelectorAll(".card-delete-btn").forEach(btn => {
            btn.addEventListener("click", (e) => {
              e.stopPropagation();
              openDeleteModal(btn.getAttribute("data-id"));
            });
          });
          document.querySelectorAll(".card-change-img-btn").forEach(btn => {
            btn.addEventListener("click", (e) => {
              e.stopPropagation();
              openImageModal(btn.getAttribute("data-id"));
            });
          });
        }

        function togglePlayItem(id) {
          const item = productItems.find(p => p.id === id);
          if (!item) return;

          if (activePlayingItem && activePlayingItem.id === id) {
            isPlaying = !isPlaying;
          } else {
            activePlayingItem = item;
            isPlaying = true;
            currentPlayProgress = 0;
          }

          updatePlayerUI();
          renderProducts();
        }

        function updatePlayerUI() {
          if (!activePlayingItem) {
            playerTrackTitle.textContent = "เลือกฟังตัวอย่างลูป (Select a preview)";
            playerTrackBpm.textContent = "--- BPM";
            playerTrackKey.textContent = "Key: --";
            playerTrackCategory.textContent = "Thanakit Sound";
            playerMainIcon.textContent = "play_arrow";
            playerProgressFill.style.width = "0%";
            playerPlayhead.style.left = "0%";
            deckStatusText.textContent = "Ready (Standby)";
            clearInterval(playbackInterval);
            return;
          }

          playerTrackTitle.textContent = activePlayingItem.title;
          playerTrackBpm.textContent = activePlayingItem.bpmKey || "148 BPM";
          playerTrackKey.textContent = activePlayingItem.badge || "Thai Remix";
          playerTrackCategory.textContent = activePlayingItem.category;
          playerDirectBuyBtn.href = activePlayingItem.downloadUrl;
          playerBuyLabel.textContent = activePlayingItem.price.includes("ฟรี") ? "ดาวน์โหลดฟรี" : "สั่งซื้อ / ดาวน์โหลด";

          if (isPlaying) {
            playerMainIcon.textContent = "pause";
            deckStatusText.textContent = `Playing [${activePlayingItem.bpmKey || '148 BPM'}]`;
            
            document.querySelectorAll(".eq-bar").forEach(b => {
              b.style.height = `${Math.floor(Math.random() * 28 + 6)}px`;
            });

            clearInterval(playbackInterval);
            playbackInterval = setInterval(() => {
              currentPlayProgress += 1;
              if (currentPlayProgress > 100) currentPlayProgress = 0;
              playerProgressFill.style.width = `${currentPlayProgress}%`;
              playerPlayhead.style.left = `${currentPlayProgress}%`;

              const currentSec = Math.floor((currentPlayProgress / 100) * 30);
              playerCurrentTime.textContent = `0:${currentSec < 10 ? '0' : ''}${currentSec}`;

              document.querySelectorAll(".eq-bar").forEach(b => {
                b.style.height = `${Math.floor(Math.random() * 32 + 4)}px`;
              });
            }, 300);
          } else {
            playerMainIcon.textContent = "play_arrow";
            deckStatusText.textContent = "Paused";
            clearInterval(playbackInterval);
          }
        }

        playerMainToggle.addEventListener("click", () => {
          if (!activePlayingItem && productItems.length > 0) {
            activePlayingItem = productItems[0];
            isPlaying = true;
            currentPlayProgress = 0;
          } else if (activePlayingItem) {
            isPlaying = !isPlaying;
          }
          updatePlayerUI();
          renderProducts();
        });

        waveformScrubBar.addEventListener("click", (e) => {
          if (!activePlayingItem) return;
          const rect = waveformScrubBar.getBoundingClientRect();
          const pct = Math.max(0, Math.min(100, ((e.clientX - rect.left) / rect.width) * 100));
          currentPlayProgress = pct;
          playerProgressFill.style.width = `${pct}%`;
          playerPlayhead.style.left = `${pct}%`;
          const currentSec = Math.floor((pct / 100) * 30);
          playerCurrentTime.textContent = `0:${currentSec < 10 ? '0' : ''}${currentSec}`;
        });

        function updateAuthUI() {
          if (!currentUser) {
            currentUserDisplay.textContent = "สถานะ: ผู้เยี่ยมชมทั่วไป (Guest)";
            authBtnText.textContent = "เข้าสู่ระบบ / สมัคร";
            adminAddItemBtn.classList.add("hidden");
            adminAddItemBtn.classList.remove("flex");
          } else {
            const displayName = currentUser.isAdmin ? "Thanakit (Studio)" : currentUser.email.split("@")[0];
            currentUserDisplay.textContent = `ยินดีต้อนรับ, ${displayName}`;
            authBtnText.textContent = "ออกจากระบบ";

            if (currentUser.isAdmin) {
              adminAddItemBtn.classList.remove("hidden");
              adminAddItemBtn.classList.add("flex");
            } else {
              adminAddItemBtn.classList.add("hidden");
              adminAddItemBtn.classList.remove("flex");
            }
          }
          renderProducts();
        }

        quickToggleAdminBtn.addEventListener("click", () => {
          if (!currentUser || !currentUser.isAdmin) {
            currentUser = { email: ADMIN_CREDENTIALS.email, isAdmin: true };
            showToast("เปิดใช้งานสิทธิ์จัดการคลังเพลงเรียบร้อย", "admin");
          } else {
            currentUser = null;
            showToast("สลับกลับเป็นผู้เยี่ยมชมทั่วไป (Guest Mode)", "info");
          }
          updateAuthUI();
        });

        let isRegisterTab = false;

        function openAuthModal() {
          if (currentUser) {
            currentUser = null;
            updateAuthUI();
            showToast("ออกจากระบบเรียบร้อยแล้ว", "info");
            return;
          }
          authModal.classList.remove("hidden");
          setAuthTab(false);
        }

        function closeAuthModal() {
          authModal.classList.add("hidden");
          authErrorMsg.classList.add("hidden");
          authForm.reset();
        }

        function setAuthTab(register) {
          isRegisterTab = register;
          authErrorMsg.classList.add("hidden");
          if (isRegisterTab) {
            authModalTitle.textContent = "สร้างบัญชีสมาชิกใหม่";
            authSubmitBtn.textContent = "สมัครสมาชิกทันที";
            authTabRegister.classList.add("bg-primary", "text-on-primary", "font-semibold");
            authTabRegister.classList.remove("text-on-surface-variant");
            authTabLogin.classList.remove("bg-primary", "text-on-primary", "font-semibold");
            authTabLogin.classList.add("text-on-surface-variant");
          } else {
            authModalTitle.textContent = "เข้าสู่ระบบสมาชิก";
            authSubmitBtn.textContent = "เข้าสู่ระบบ";
            authTabLogin.classList.add("bg-primary", "text-on-primary", "font-semibold");
            authTabLogin.classList.remove("text-on-surface-variant");
            authTabRegister.classList.remove("bg-primary", "text-on-primary", "font-semibold");
            authTabRegister.classList.add("text-on-surface-variant");
          }
        }

        openAuthModalBtn.addEventListener("click", openAuthModal);
        closeAuthModalBtn.addEventListener("click", closeAuthModal);
        authTabLogin.addEventListener("click", () => setAuthTab(false));
        authTabRegister.addEventListener("click", () => setAuthTab(true));

        authForm.addEventListener("submit", (e) => {
          e.preventDefault();
          const email = authEmailInput.value.trim();
          const password = authPasswordInput.value.trim();

          if (password.length < 1 || password.length > 8) {
            authErrorMsg.textContent = "กรุณากรอกรหัสผ่านความยาว 1 ถึง 8 ตัวอักษรเท่านั้น";
            authErrorMsg.classList.remove("hidden");
            return;
          }

          if (isRegisterTab) {
            currentUser = {
              email: email,
              isAdmin: (email === ADMIN_CREDENTIALS.email && password === ADMIN_CREDENTIALS.pass)
            };
            showToast("สมัครสมาชิกและเข้าสู่ระบบสำเร็จ!", "success");
            closeAuthModal();
            updateAuthUI();
          } else {
            if (email === ADMIN_CREDENTIALS.email && password === ADMIN_CREDENTIALS.pass) {
              currentUser = { email: email, isAdmin: true };
              showToast("เข้าสู่ระบบสำเร็จ ยินดีต้อนรับ", "success");
            } else {
              currentUser = { email: email, isAdmin: false };
              showToast(`เข้าสู่ระบบในชื่อ ${email.split('@')[0]} เรียบร้อย`, "success");
            }
            closeAuthModal();
            updateAuthUI();
          }
        });

        adminAddItemBtn.addEventListener("click", () => {
          crudForm.reset();
          crudItemId.value = "";
          crudModalTitle.textContent = "+ เพิ่มช่องโปรโมทขายใหม่";
          const randomPreset = PRESET_IMAGES[Math.floor(Math.random() * PRESET_IMAGES.length)];
          crudImageInput.value = randomPreset;
          crudImagePreview.src = randomPreset;
          crudModal.classList.remove("hidden");
        });

        closeCrudModalBtn.addEventListener("click", () => crudModal.classList.add("hidden"));

        crudImgRandomBtn.addEventListener("click", () => {
          const randomPreset = PRESET_IMAGES[Math.floor(Math.random() * PRESET_IMAGES.length)];
          crudImageInput.value = randomPreset;
          crudImagePreview.src = randomPreset;
        });

        crudImageInput.addEventListener("input", () => {
          crudImagePreview.src = crudImageInput.value || PRESET_IMAGES[0];
        });

        function openEditModal(id) {
          const item = productItems.find(p => p.id === id);
          if (!item) return;

          crudItemId.value = item.id;
          crudModalTitle.textContent = "แก้ไขข้อมูลลูป / โปรเจกต์";
          crudTitleInput.value = item.title;
          crudCatInput.value = item.category;
          crudPriceInput.value = item.price;
          crudBpmInput.value = item.bpmKey;
          crudBadgeInput.value = item.badge;
          crudLinkInput.value = item.downloadUrl;
          crudImageInput.value = item.imageUrl;
          crudImagePreview.src = item.imageUrl;
          crudDescInput.value = item.desc;

          crudModal.classList.remove("hidden");
        }

        crudForm.addEventListener("submit", (e) => {
          e.preventDefault();
          const existingId = crudItemId.value;

          if (existingId) {
            const index = productItems.findIndex(p => p.id === existingId);
            if (index !== -1) {
              productItems[index] = {
                ...productItems[index],
                title: crudTitleInput.value.trim(),
                category: crudCatInput.value,
                price: crudPriceInput.value.trim(),
                bpmKey: crudBpmInput.value.trim() || "148 BPM",
                badge: crudBadgeInput.value.trim() || `[${crudCatInput.value}]`,
                downloadUrl: crudLinkInput.value.trim(),
                imageUrl: crudImageInput.value.trim() || PRESET_IMAGES[0],
                desc: crudDescInput.value.trim()
              };
              showToast("อัปเดตข้อมูลลูปเรียบร้อย", "success");
            }
          } else {
            const newItem = {
              id: "item_" + Date.now(),
              title: crudTitleInput.value.trim(),
              category: crudCatInput.value,
              price: crudPriceInput.value.trim(),
              bpmKey: crudBpmInput.value.trim() || "148 BPM",
              badge: crudBadgeInput.value.trim() || `[${crudCatInput.value}]`,
              downloadUrl: crudLinkInput.value.trim(),
              imageUrl: crudImageInput.value.trim() || PRESET_IMAGES[0],
              desc: crudDescInput.value.trim()
            };
            productItems.unshift(newItem);
            showToast("เพิ่มรายการโปรโมทขายใหม่สำเร็จ!", "success");
          }

          crudModal.classList.add("hidden");
          renderProducts();
        });

        function openDeleteModal(id) {
          deleteTargetId.value = id;
          deleteModal.classList.remove("hidden");
        }

        cancelDeleteBtn.addEventListener("click", () => deleteModal.classList.add("hidden"));

        confirmDeleteBtn.addEventListener("click", () => {
          const id = deleteTargetId.value;
          productItems = productItems.filter(p => p.id !== id);
          if (activePlayingItem && activePlayingItem.id === id) {
            activePlayingItem = null;
            isPlaying = false;
            updatePlayerUI();
          }
          deleteModal.classList.add("hidden");
          showToast("ลบรายการออกจากคลังเรียบร้อย", "info");
          renderProducts();
        });

        function openImageModal(id) {
          const item = productItems.find(p => p.id === id);
          if (!item) return;
          imageTargetId.value = id;
          quickImageUrlInput.value = item.imageUrl;
          imageModal.classList.remove("hidden");
        }

        closeImageModalBtn.addEventListener("click", () => imageModal.classList.add("hidden"));
        quickPreset1.addEventListener("click", () => quickImageUrlInput.value = PRESET_IMAGES[0]);
        quickPreset2.addEventListener("click", () => quickImageUrlInput.value = PRESET_IMAGES[2]);

        saveQuickImageBtn.addEventListener("click", () => {
          const id = imageTargetId.value;
          const newUrl = quickImageUrlInput.value.trim();
          const item = productItems.find(p => p.id === id);
          if (item && newUrl) {
            item.imageUrl = newUrl;
            showToast("เปลี่ยนภาพหน้าปกสำเร็จ", "success");
            renderProducts();
          }
          imageModal.classList.add("hidden");
        });

        marketSearchInput.addEventListener("input", (e) => {
          searchQuery = e.target.value;
          renderProducts();
        });

        marketCategoryFilter.addEventListener("change", (e) => {
          currentFilter = e.target.value;
          syncCategoryPills(currentFilter);
          renderProducts();
        });

        categoryPillsBar.addEventListener("click", (e) => {
          const btn = e.target.closest(".cat-pill");
          if (!btn) return;
          const cat = btn.getAttribute("data-cat");
          currentFilter = cat;
          marketCategoryFilter.value = cat;
          syncCategoryPills(cat);
          renderProducts();
        });

        function syncCategoryPills(cat) {
          document.querySelectorAll(".cat-pill").forEach(p => {
            if (p.getAttribute("data-cat") === cat) {
              p.classList.add("bg-primary", "text-on-primary", "font-semibold");
              p.classList.remove("bg-surface-container", "text-on-surface-variant");
            } else {
              p.classList.remove("bg-primary", "text-on-primary", "font-semibold");
              p.classList.add("bg-surface-container", "text-on-surface-variant");
            }
          });
        }

        resetFilterBtn.addEventListener("click", () => {
          marketSearchInput.value = "";
          searchQuery = "";
          currentFilter = "ALL";
          marketCategoryFilter.value = "ALL";
          syncCategoryPills("ALL");
          renderProducts();
        });

        renderProducts();
        updateAuthUI();
      })();
    </script>
  </main>

  <!-- FOOTER (Replaced Brand Logo with New Signature Logo) -->
  <footer class="w-full bg-surface-container-lowest mt-auto border-t border-white/5">
    <div class="max-w-7xl mx-auto px-gutter py-space-xl">
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-space-xl pb-space-lg">
        
        <!-- Footer Brand Column -->
        <div class="flex flex-col gap-space-md">
          <div class="flex items-center group">
            <svg viewBox="0 12 480 125" class="h-12 w-auto text-white group-hover:text-primary logo-glow transition-colors" aria-label="THANAKIT REMIXER Footer Logo">
              <use href="#thanakit-signature-logo"></use>
            </svg>
          </div>
          <p class="font-body-sm text-body-sm text-on-surface-variant max-w-sm leading-relaxed">
            ศูนย์รวมคลังลูป เพลงรีมิกซ์ และโปรเจคไฟล์เสียงคุณภาพสูง สำหรับโปรดิวเซอร์และดีเจสายพลังเสียง พร้อมใช้งานในทุกการแสดงสดและสตูดิโอ
          </p>
          <div class="flex items-center gap-space-xs font-label-sm text-label-sm text-primary">
            <span class="w-2 h-2 rounded-full bg-primary-container animate-pulse"></span>
            STUDIO SERVER ONLINE
          </div>
        </div>

        <!-- Main Menu Column -->
        <div class="flex flex-col gap-space-sm">
          <h3 class="font-headline-sm text-headline-sm text-on-surface">เมนูหลัก</h3>
          <ul class="flex flex-col gap-2 font-body-md text-body-md">
            <li class="flex items-center gap-1.5 text-on-surface-variant hover:text-primary transition-colors"><span class="material-symbols-outlined text-label-sm">chevron_right</span><a data-path="home" href="#">หน้าแรก</a></li>
            <li class="flex items-center gap-1.5 text-on-surface-variant hover:text-primary transition-colors"><span class="material-symbols-outlined text-label-sm">chevron_right</span><a data-path="loop-vault" href="#">คลังลูป/โปรเจค</a></li>
            <li class="flex items-center gap-1.5 text-on-surface-variant hover:text-primary transition-colors"><span class="material-symbols-outlined text-label-sm">chevron_right</span><a data-path="popular-packs" href="#">แพ็คเกจยอดนิยม</a></li>
            <li class="flex items-center gap-1.5 text-on-surface-variant hover:text-primary transition-colors"><span class="material-symbols-outlined text-label-sm">chevron_right</span><a data-path="contact" href="#">ติดต่อเรา</a></li>
          </ul>
        </div>

        <!-- Social Media Column -->
        <div class="flex flex-col gap-space-sm">
          <h3 class="font-headline-sm text-headline-sm text-on-surface">ช่องทางการติดตาม</h3>
          <p class="font-body-sm text-body-sm text-on-surface-variant">รับชมคลิปรีมิกซ์ล่าสุดและอัปเดตไฟล์โปรเจคใหม่ได้ที่โซเชียลมีเดีย</p>
          <div class="flex flex-col gap-space-xs">
            <a class="flex items-center gap-space-sm p-space-sm rounded bg-surface-container-low hover:bg-surface-container hover:text-primary transition-all group" href="https://youtube.com/@thanakit-rmx" rel="noopener noreferrer" target="_blank">
              <span class="material-symbols-outlined text-primary group-hover:scale-110 transition-transform">smart_display</span>
              <div class="flex flex-col">
                <span class="font-label-md text-label-md text-on-surface group-hover:text-primary leading-tight">YouTube Official</span>
                <span class="font-label-sm text-label-sm text-outline">@thanakit-rmx</span>
              </div>
              <span class="material-symbols-outlined ml-auto text-label-sm text-outline">open_in_new</span>
            </a>
            <a class="flex items-center gap-space-sm p-space-sm rounded bg-surface-container-low hover:bg-surface-container hover:text-primary transition-all group" href="https://www.facebook.com/thanakitrmxer2004" rel="noopener noreferrer" target="_blank">
              <span class="material-symbols-outlined text-primary group-hover:scale-110 transition-transform">public</span>
              <div class="flex flex-col">
                <span class="font-label-md text-label-md text-on-surface group-hover:text-primary leading-tight">Facebook Page</span>
                <span class="font-label-sm text-label-sm text-outline">thanakitrmxer2004</span>
              </div>
              <span class="material-symbols-outlined ml-auto text-label-sm text-outline">open_in_new</span>
            </a>
          </div>
        </div>

        <!-- Contact Column -->
        <div class="flex flex-col gap-space-sm">
          <h3 class="font-headline-sm text-headline-sm text-on-surface">ข้อมูลติดต่อ</h3>
          <div class="flex flex-col gap-space-xs font-body-sm text-body-sm text-on-surface-variant">
            <div class="flex items-start gap-space-sm"><span class="material-symbols-outlined text-outline mt-0.5">mail</span><span>contact@thanakit-remixer.com</span></div>
            <div class="flex items-start gap-space-sm"><span class="material-symbols-outlined text-outline mt-0.5">location_on</span><span>Bangkok, Thailand (Audio Laboratory)</span></div>
            <div class="flex items-start gap-space-sm"><span class="material-symbols-outlined text-outline mt-0.5">support_agent</span><span>บริการซัพพอร์ตโปรเจคและคลังลูป 24/7</span></div>
          </div>
        </div>
      </div>

      <!-- Copyright Bar -->
      <div class="pt-space-md flex flex-col sm:flex-row items-center justify-between gap-space-sm text-center sm:text-left border-t border-white/5">
        <p class="font-label-sm text-label-sm text-outline">© 2024 Thanakit Remixer. สงวนลิขสิทธิ์ทุกประการ All rights reserved.</p>
        <div class="flex items-center gap-space-md font-label-sm text-label-sm text-outline">
          <a class="hover:text-on-surface transition-colors" href="#">ข้อกำหนดการใช้งาน</a>
          <a class="hover:text-on-surface transition-colors" href="#">นโยบายความเป็นส่วนตัว</a>
          <a class="hover:text-on-surface transition-colors" href="#">การอนุญาตใช้งานเสียง (Licenses)</a>
        </div>
      </div>
    </div>
  </footer>
</body>
</html>
