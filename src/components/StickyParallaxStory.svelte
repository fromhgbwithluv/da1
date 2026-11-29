<script lang="ts">
  import { onMount } from "svelte";
  import { openPostJobModal, openAuthModal, currentUser } from "../stores/auth";
  import { url } from "../utils/url";
  import {
    initSmoothScroll,
    gsap,
    ScrollTrigger,
  } from "../utils/smoothScroll";

  // =========================================================================
  // REAL CONTENT DATA FOR ALL 3 ACTS
  // =========================================================================
  const STAGE1_LOGOS = [
    { name: "ITviec", src: "/images/logos/itviec.png" },
    { name: "CareerViet", src: "/images/logos/careerviet.png" },
    { name: "TopCV", src: "/images/logos/topcv.png" },
  ];

  const STAGE1_POSTS = [
    {
      title: "Facebook Group",
      tag: "Rải rác khắp nơi",
      src: "/images/posts/fb-post-1.jpg",
    },
    {
      title: "Threads Post",
      tag: "Thông tin mập mờ",
      src: "/images/posts/threads-post-1.png",
    },
    {
      title: "Instagram Post",
      tag: "Cọc phí đào tạo/đồng phục",
      src: "/images/posts/ig-post-1.png",
    },
  ];

  const STAGE1_PAINS = [
    {
      title: "Nền tảng truyền thống",
      sub: "Khó tiếp cận với sinh viên chưa nhiều kinh nghiệm",
    },
    {
      title: "Rải rác khắp kênh",
      sub: "Thông tin phân mảnh giữa Facebook, Threads, sàn đại trà",
    },
    {
      title: "Thu cọc / Đa cấp",
      sub: "Đòi giữ CCCD gốc, thu phí đồng phục & đào tạo",
    },
    {
      title: "Xung đột lịch học",
      sub: "Ca làm cố định cứng nhắc, khó xoay theo giờ giảng đường",
    },
  ];

  // The 3 Hero Cards that flip 180° in Act 2 and then glide onto the orbit in Act 3
  const STORY_CARDS = [
    {
      num: "01",
      link: "/jobs",
      frontTag: "THỰC TRẠNG",
      frontTitle: "Rải rác & Khó tiếp cận",
      frontSub:
        "Tin tuyển dụng nằm phân mảnh khắp các kênh, không phân loại theo năng lực năm học.",
      backTag: "VIỆC LÀM PHÂN TẦNG",
      backTitle: "Phân tầng 3 nhóm SV",
      backSub:
        "Năm 1-2 Part-time linh hoạt • Năm 3-4 Thực tập có dấu mộc • Fresher chuyên nghiệp.",
      accent: "#70ffaf",
      rowX: -485,
      orbitBaseDeg: 205, // Smooth glide from left row to lower-left orbit
    },
    {
      num: "02",
      link: "/about",
      frontTag: "THỰC TRẠNG",
      frontTitle: "Thu cọc & Mập mờ lương",
      frontSub:
        "Nguy cơ bẫy đa cấp, giữ giấy tờ gốc và mô tả công việc giấu mức lương thực tế.",
      backTag: "100% MINH BẠCH",
      backTitle: "Xác thực 2 chiều • 0đ cọc",
      backSub:
        "100% doanh nghiệp xác minh MST, minh bạch thu nhập & bảo chứng dấu mộc thực tập.",
      accent: "#47e690",
      rowX: 0,
      orbitBaseDeg: 90, // Lifts straight up to uncover the ArtCraft-style TopSiVi center!
    },
    {
      num: "03",
      link: "/jobs",
      frontTag: "THỰC TRẠNG",
      frontTitle: "Xung đột lịch học",
      frontSub:
        "Ca làm cố định khiến sinh viên chật vật cân bằng giữa việc làm thêm và giảng đường.",
      backTag: "LỊCH HỌC LINH HOẠT",
      backTitle: "Lọc theo lịch rảnh",
      backSub:
        "Lọc việc làm theo thời gian rảnh của bạn, lựa chọn đa dạng phù hợp với thời gian của bản thân.",
      accent: "#adf0cb",
      rowX: 485,
      orbitBaseDeg: 335, // Smooth glide from right row to lower-right orbit
    },
  ];

  // Subtle decorative satellites on outer ArtCraft-style rings (gives rich ecosystem depth)
  const AMBIENT_SATELLITES = [
    { label: "0đ cọc", baseDeg: 28, rx: 815, ry: 435, speedMult: -0.65 },
    { label: "MST Verified", baseDeg: 148, rx: 815, ry: 435, speedMult: -0.65 },
    { label: "CV ATS 29k", baseDeg: 268, rx: 815, ry: 435, speedMult: -0.65 },
    { label: "When2Meet", baseDeg: 62, rx: 895, ry: 485, speedMult: 0.45 },
    { label: "Dấu mộc chuẩn", baseDeg: 242, rx: 895, ry: 485, speedMult: 0.45 },
  ];

  // =========================================================================
  // SCROLL & CONTINUOUS AUTO-ROTATION STATE
  // =========================================================================
  let trackEl: HTMLElement | undefined = $state();
  let viewportWidth = $state(1440);
  let viewportHeight = $state(900);
  let isDesktopParallax = $state(true);

  let targetProgress = 0; // Plain non-reactive variable to avoid Svelte 5 state_unsafe_mutation
  let smoothProgress = $state(0);
  let ambientOrbitDeg = $state(0);
  let isHoveringOrbitCard = false;

  // Mobile Idea 1: Swipeable Flashcard Stack for Act 1 + 3D Flip Cards for Act 2
  let mobileDeckOrder = $state<number[]>([0, 1, 2]);
  let flashDragX = $state(0);
  let isFlashDragging = $state(false);
  let isFlashFlinging = $state(false);
  let flashFlingDir = $state<1 | -1>(-1);
  let flashStartX = 0;

  function flingTopFlashcard(dir: 1 | -1 = -1) {
    if (isFlashFlinging) return;
    isFlashFlinging = true;
    flashFlingDir = dir;
    flashDragX = dir * 360;
    setTimeout(() => {
      const [first, ...rest] = mobileDeckOrder;
      mobileDeckOrder = [...rest, first];
      flashDragX = 0;
      isFlashFlinging = false;
    }, 240);
  }

  function handleFlashTouchStart(e: TouchEvent) {
    if (isFlashFlinging) return;
    isFlashDragging = true;
    flashStartX = e.touches[0]?.clientX ?? 0;
  }

  function handleFlashTouchMove(e: TouchEvent) {
    if (!isFlashDragging || isFlashFlinging) return;
    const x = e.touches[0]?.clientX ?? flashStartX;
    flashDragX = x - flashStartX;
  }

  function handleFlashTouchEnd() {
    if (!isFlashDragging || isFlashFlinging) return;
    isFlashDragging = false;
    if (Math.abs(flashDragX) > 65) {
      flingTopFlashcard(flashDragX < 0 ? -1 : 1);
    } else {
      flashDragX = 0;
    }
  }

  let mobileFlipped = $state<boolean[]>([false, false, false]);
  let mobileManualOverride = [false, false, false];
  let mobileCardEls: (HTMLElement | null)[] = [null, null, null];

  function toggleMobileFlip(idx: number) {
    mobileManualOverride[idx] = true;
    mobileFlipped[idx] = !mobileFlipped[idx];
  }

  const clamp01 = (v: number) => Math.max(0, Math.min(1, v));

  // Reference 1920x1080 artboard uniformly scaled to fit the exact visible area below the fixed Navbar,
  // ensuring identical proportions across every screen resolution & DPI (100%, 125%, 150%, 200%, 4K)
  const REF_WIDTH = 1920;
  const REF_HEIGHT = 1080;
  let navbarHeight = $state(72);
  let stageScale = $derived(
    Math.min(
      viewportWidth / REF_WIDTH,
      Math.max(360, viewportHeight - navbarHeight) / REF_HEIGHT,
    ),
  );

  let p = $derived(clamp01(smoothProgress));
  let activeStage = $derived(p < 0.32 ? 0 : p < 0.67 ? 1 : 2);

  // Act 1: 0.00 -> 0.33 (drifts smoothly, holds briefly to read, then transitions out)
  let act1P = $derived(clamp01(p / 0.33));
  let act1Opacity = $derived(p < 0.26 ? 1 : clamp01(1 - (p - 0.26) / 0.07));

  // Act 2 + Act 3 unified stage: fades in 0.28 -> 0.34
  // -> Front-face reading pause (delay đầu Hồi 2): 0.34 -> 0.43
  // -> Domino 3D flip: 0.43 -> 0.59
  // -> Back-face reading pause (delay cuối Hồi 2): 0.59 -> 0.66
  // -> Morph to ArtCraft orbit: 0.66 -> 0.78
  // -> Act 3 hold & auto-orbit: 0.78 -> 1.00
  let cardsStageOpacity = $derived(p < 0.28 ? 0 : clamp01((p - 0.28) / 0.06));

  let morphRaw = $derived(clamp01((p - 0.66) / 0.12));
  let morph = $derived(
    morphRaw < 0.5
      ? 4 * morphRaw * morphRaw * morphRaw
      : 1 - Math.pow(-2 * morphRaw + 2, 3) / 2,
  );

  // Scroll-driven rotation + continuous gentle idle auto-rotation!
  let scrollOrbitDeg = $derived(clamp01((p - 0.75) / 0.25) * 90);
  let totalOrbitDeg = $derived(scrollOrbitDeg + ambientOrbitDeg * morph);

  // Compute live position, 3D flip angle, and depth scale for the 3 hero cards
  let renderedStoryCards = $derived.by(() => {
    // Wide ellipse leaving generous clearance (+106px vertical, +178px horizontal) around center Hero + CTA
    const rx = 740;
    const ry = 395;

    return STORY_CARDS.map((card, idx) => {
      // Domino 3D flip starts at p = 0.43 (after a clear front-face hold from 0.34 -> 0.43)
      const flipStart = 0.43 + idx * 0.045;
      const flipP = clamp01((p - flipStart) / 0.07);
      const rotY = flipP * 180;

      // Target orbit coordinates around (0, 0)
      const deg = card.orbitBaseDeg + totalOrbitDeg;
      const rad = (deg * Math.PI) / 180;
      const orbitX = Math.cos(rad) * rx;
      const orbitY = -Math.sin(rad) * ry;

      // Seamless morph from horizontal row -> wide circular/elliptical orbit
      const x = card.rowX * (1 - morph) + orbitX * morph;
      const y = 30 * (1 - morph) + orbitY * morph;

      // Subtle depth scaling (0.85x on orbit so cards NEVER touch center Hero/CTA at any angle)
      const depth = -Math.sin(rad); // -1 at top, +1 at bottom
      const scale = 1 - morph * 0.15 + morph * depth * 0.03;
      const zIndex = Math.round(25 + morph * depth * 8);

      return { ...card, rotY, x, y, scale, zIndex };
    });
  });

  // Compute live positions for subtle outer satellites
  let renderedSatellites = $derived.by(() => {
    return AMBIENT_SATELLITES.map((sat) => {
      const deg = sat.baseDeg + totalOrbitDeg * sat.speedMult;
      const rad = (deg * Math.PI) / 180;
      return {
        ...sat,
        x: Math.cos(rad) * sat.rx,
        y: -Math.sin(rad) * sat.ry,
      };
    });
  });

  function handleRecruitClick() {
    if ($currentUser) {
      openPostJobModal();
    } else {
      openAuthModal("login");
    }
  }

  onMount(() => {
    initSmoothScroll();

    let st: ScrollTrigger | null = null;
    let tickerCallback: ((time: number, deltaTime: number) => void) | null = null;

    const teardown = () => {
      if (st) {
        st.kill();
        st = null;
      }
      if (tickerCallback) {
        gsap.ticker.remove(tickerCallback);
        tickerCallback = null;
      }
    };

    const setup = () => {
      if (!trackEl || st) return;

      st = ScrollTrigger.create({
        trigger: trackEl,
        start: "top top",
        end: "bottom bottom",
        onUpdate: (self) => {
          targetProgress = self.progress;
        },
      });

      targetProgress = st.progress;
      smoothProgress = st.progress;

      tickerCallback = (_time: number, deltaTime: number) => {
        // 1. Smoothly lerp scroll progress
        const diff = targetProgress - smoothProgress;
        if (Math.abs(diff) > 0.0001) {
          smoothProgress += diff * 0.14;
        } else {
          smoothProgress = targetProgress;
        }

        // 2. Continuous gentle auto-rotation when in/entering Act 3 (pauses smoothly on card hover)
        if (smoothProgress > 0.66 && !isHoveringOrbitCard) {
          const dtSec = Math.min(deltaTime, 50) / 1000;
          ambientOrbitDeg = (ambientOrbitDeg + dtSec * 6.5) % 360;
        }
      };

      gsap.ticker.add(tickerCallback);
      ScrollTrigger.refresh();
    };

    const handleResize = () => {
      viewportWidth = window.innerWidth;
      viewportHeight = window.innerHeight;
      const navEl = document.querySelector("header, nav") as HTMLElement | null;
      navbarHeight = navEl ? navEl.offsetHeight : 72;
      isDesktopParallax =
        window.innerWidth >= 1024 && window.innerWidth >= window.innerHeight;

      if (!isDesktopParallax) {
        teardown();
      } else if (st) {
        ScrollTrigger.refresh();
      } else {
        requestAnimationFrame(() => setup());
      }
    };

    const handleMobileScroll = () => {
      if (isDesktopParallax) return;
      const triggerY = window.innerHeight * 0.62;
      mobileCardEls.forEach((el, idx) => {
        if (!el || mobileManualOverride[idx]) return;
        const rect = el.getBoundingClientRect();
        const shouldFlip = rect.top + rect.height * 0.45 < triggerY;
        if (mobileFlipped[idx] !== shouldFlip) {
          mobileFlipped[idx] = shouldFlip;
        }
      });
    };

    handleResize();
    handleMobileScroll();
    window.addEventListener("resize", handleResize, { passive: true });
    window.addEventListener("orientationchange", handleResize, { passive: true });
    window.addEventListener("scroll", handleMobileScroll, { passive: true });

    return () => {
      window.removeEventListener("resize", handleResize);
      window.removeEventListener("orientationchange", handleResize);
      window.removeEventListener("scroll", handleMobileScroll);
      teardown();
    };
  });
</script>

<div id="cau-chuyen-topsivi">
<!-- ======================================================================= -->
<!-- DESKTOP INTERACTIVE 3-ACT PARALLAX + ARTCRAFT ORBITAL CTA FINALE        -->
<!-- ======================================================================= -->
<section
  bind:this={trackEl}
  class="{isDesktopParallax ? 'hidden lg:block' : 'hidden'} relative w-full bg-obsidian-900 text-alabaster-50 select-none"
  style="height: 580vh; max-height: 6200px;"
>
  <div
    class="sticky top-0 h-screen w-full overflow-hidden bg-obsidian-900 bg-organic-grid-dark"
  >
    <!-- Ambient Radial Glows (ArtCraft-style soft atmospheric depth) -->
    <div
      class="pointer-events-none absolute inset-0"
      style="transform: translate3d({(0.5 - p) * 120}px, {(0.5 - p) * 40}px, 0);"
    >
      <div
        class="absolute top-1/4 left-1/4 h-[460px] w-[460px] rounded-full bg-mint/[0.08] blur-[150px]"
      ></div>
      <div
        class="absolute bottom-1/4 right-1/4 h-[420px] w-[420px] rounded-full bg-mint/[0.07] blur-[140px]"
      ></div>
      <div
        class="absolute left-1/2 top-1/2 -translate-x-1/2 -translate-y-1/2 h-[520px] w-[720px] rounded-full bg-mint/[0.06] blur-[160px] transition-opacity duration-500"
        style="opacity: {morph};"
      ></div>
    </div>

    <!-- PROPORTIONALLY SCALED 1920x1080 ARTBOARD (Locked proportions below Navbar on all DPIs) -->
    <div
      class="absolute left-1/2 overflow-visible"
      style="
        top: calc({navbarHeight}px + (100vh - {navbarHeight}px) / 2);
        width: {REF_WIDTH}px;
        height: {REF_HEIGHT}px;
        transform: translate(-50%, -50%) scale({stageScale});
        transform-origin: center center;
        perspective: 1400px;
      "
    >
      <!-- =============================================================== -->
      <!-- HỒI 1: THỰC TRẠNG — CUỘN NGANG ĐA LỚP (Hỗn loạn & Phân mảnh)    -->
      <!-- =============================================================== -->
      {#if act1Opacity > 0.01}
        <div
          class="absolute inset-0 flex items-center justify-center px-24"
          style="
            opacity: {act1Opacity};
            transform: translate3d(0, 0, {act1P > 0.78 ? (act1P - 0.78) * 1100 : 0}px);
            pointer-events: {act1Opacity > 0.5 ? 'auto' : 'none'};
            will-change: transform, opacity;
          "
        >
          <div class="relative max-w-[1520px] w-full grid grid-cols-12 gap-14 items-center">
            <!-- Left Narrative + Legacy Logos + Pain Cards -->
            <div
              class="col-span-5 space-y-6"
              style="transform: translate3d({(0.2 - act1P) * 120}px, 0, 0);"
            >
              <span class="inline-flex items-center gap-2 rounded-full border border-mint/40 bg-mint/10 px-4 py-1.5 font-mono text-sm font-bold text-mint">
                01 / 03 • THỰC TRẠNG
              </span>
              <h2 class="font-display text-6xl font-black tracking-tight leading-[1.12]">
                Sinh viên tìm việc giữa <span class="text-mint">ma trận phân mảnh</span>
              </h2>

              <!-- Legacy platform logos -->
              <div class="flex items-center gap-4 pt-1">
                {#each STAGE1_LOGOS as logo}
                  <div class="flex items-center gap-2.5 rounded-2xl border border-obsidian-600 bg-obsidian-800/90 px-4 py-2.5 shadow-lg">
                    <div class="h-9 w-9 rounded-xl bg-white p-1.5 flex items-center justify-center">
                      <img src={url(logo.src)} alt={logo.name} class="h-full w-full object-contain" />
                    </div>
                    <span class="font-display text-sm font-bold text-alabaster-100">{logo.name}</span>
                  </div>
                {/each}
              </div>

              <!-- 4 Pain Point Cards -->
              <div class="grid grid-cols-2 gap-4 pt-2">
                {#each STAGE1_PAINS as pain}
                  <div class="rounded-2xl border border-mint/40 bg-obsidian-800/90 p-5 backdrop-blur-md">
                    <p class="font-display text-xl font-extrabold text-mint">{pain.title}</p>
                    <p class="text-lg text-alabaster-300 mt-1.5 leading-snug">{pain.sub}</p>
                  </div>
                {/each}
              </div>
            </div>

            <!-- Right Multi-Speed Drifting Social Posts -->
            <div class="col-span-7 relative h-[640px]">
              <div
                class="absolute left-0 top-10 w-[370px] rounded-3xl border-2 border-alabaster-100/85 bg-obsidian-800 p-3.5 shadow-2xl"
                style="transform: translate3d({(0.5 - act1P) * 340}px, 0, 0) rotate(-4deg);"
              >
                <img
                  src={url(STAGE1_POSTS[0].src)}
                  alt={STAGE1_POSTS[0].title}
                  class="w-full h-[310px] object-cover rounded-2xl"
                />
                <div class="flex items-center justify-between gap-2 px-2 pt-3 font-mono text-sm">
                  <span class="font-bold text-mint shrink-0">{STAGE1_POSTS[0].title}</span>
                  <span class="text-alabaster-400 truncate">{STAGE1_POSTS[0].tag}</span>
                </div>
              </div>

              <div
                class="absolute right-2 top-0 w-[370px] rounded-3xl border-2 border-mint/85 bg-obsidian-800 p-3.5 shadow-mint-glow"
                style="transform: translate3d({(act1P - 0.5) * 280}px, 0, 0) rotate(3deg);"
              >
                <img
                  src={url(STAGE1_POSTS[1].src)}
                  alt={STAGE1_POSTS[1].title}
                  class="w-full h-[310px] object-cover rounded-2xl"
                />
                <div class="flex items-center justify-between gap-2 px-2 pt-3 font-mono text-sm">
                  <span class="font-bold text-mint shrink-0">{STAGE1_POSTS[1].title}</span>
                  <span class="text-alabaster-400 truncate">{STAGE1_POSTS[1].tag}</span>
                </div>
              </div>

              <div
                class="absolute left-[215px] bottom-0 w-[385px] rounded-3xl border-2 border-alabaster-200/85 bg-obsidian-800 p-3.5 shadow-2xl"
                style="transform: translate3d({(0.5 - act1P) * 180}px, 0, 0) rotate(1.5deg);"
              >
                <img
                  src={url(STAGE1_POSTS[2].src)}
                  alt={STAGE1_POSTS[2].title}
                  class="w-full h-[265px] object-cover rounded-2xl"
                />
                <div class="flex items-center justify-between gap-2 px-2 pt-3 font-mono text-sm">
                  <span class="font-bold text-mint shrink-0">{STAGE1_POSTS[2].title}</span>
                  <span class="text-alabaster-400 truncate">{STAGE1_POSTS[2].tag}</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      {/if}

      <!-- =============================================================== -->
      <!-- HỒI 2 (LẬT 3D DOMINO) -> HỒI 3 (ARTCRAFT ORBITAL + MERGED CTA)  -->
      <!-- =============================================================== -->
      {#if cardsStageOpacity > 0.01}
        <div
          class="absolute inset-0 flex items-center justify-center"
          style="
            opacity: {cardsStageOpacity};
            pointer-events: {cardsStageOpacity > 0.5 ? 'auto' : 'none'};
            will-change: opacity;
          "
        >
          <!-- Act 2 Header (fades out cleanly as Act 3 Center Hero emerges!) -->
          {#if morph < 0.85}
            <div
              class="pointer-events-none absolute top-[110px] left-1/2 -translate-x-1/2 text-center w-full max-w-4xl"
              style="
                opacity: {clamp01(1 - morph * 1.4)};
                transform: translate(-50%, {-morph * 40}px);
              "
            >
              <span class="inline-flex items-center gap-2 rounded-full border border-mint/40 bg-mint/10 px-4 py-1.5 font-mono text-sm font-bold text-mint mb-3">
                02 / 03 • SUY NGHĨ
              </span>
              <h2 class="font-display text-6xl font-black tracking-tight">
                Lật ngược <span class="text-mint">3 nút thắt</span> thị trường
              </h2>
            </div>
          {/if}

          <!-- WIDE CONCENTRIC ARTCRAFT-STYLE ORBITAL RINGS + BEAMS -->
          {#if morph > 0.02}
            <svg
              class="pointer-events-none absolute inset-0 h-full w-full overflow-visible"
              viewBox="-960 -540 1920 1080"
              style="opacity: {morph};"
            >
              <defs>
                <linearGradient id="orbitGrad1" x1="0%" y1="0%" x2="100%" y2="100%">
                  <stop offset="0%" stop-color="#70ffaf" stop-opacity="0.55" />
                  <stop offset="50%" stop-color="#47e690" stop-opacity="0.12" />
                  <stop offset="100%" stop-color="#70ffaf" stop-opacity="0.45" />
                </linearGradient>
                <linearGradient id="orbitGrad2" x1="100%" y1="0%" x2="0%" y2="100%">
                  <stop offset="0%" stop-color="#adf0cb" stop-opacity="0.35" />
                  <stop offset="50%" stop-color="#70ffaf" stop-opacity="0.06" />
                  <stop offset="100%" stop-color="#179954" stop-opacity="0.3" />
                </linearGradient>
              </defs>

              <!-- Inner ring widened around center Hero + CTA -->
              <ellipse
                cx="0"
                cy="0"
                rx="490"
                ry="255"
                fill="none"
                stroke="#70ffaf"
                stroke-width="1"
                stroke-opacity="0.16"
              />
              <!-- Main Hero Card Orbit Ring (Wide clearance so rotating cards never overlap center) -->
              <ellipse
                cx="0"
                cy="0"
                rx="740"
                ry="395"
                fill="none"
                stroke="url(#orbitGrad1)"
                stroke-width="1.8"
              />
              <!-- Outer Ambient Ring 1 -->
              <ellipse
                cx="0"
                cy="0"
                rx="830"
                ry="445"
                fill="none"
                stroke="url(#orbitGrad2)"
                stroke-width="1.2"
                stroke-dasharray="6 10"
              />
              <!-- Outer Ambient Ring 2 -->
              <ellipse
                cx="0"
                cy="0"
                rx="910"
                ry="495"
                fill="none"
                stroke="#70ffaf"
                stroke-width="1"
                stroke-opacity="0.09"
              />
            </svg>

            <!-- SUBTLE OUTER FLOATING SATELLITE PILLS (ArtCraft-style ambient icons) -->
            {#each renderedSatellites as sat}
              <div
                class="pointer-events-none absolute left-1/2 top-1/2 rounded-full border border-mint/25 bg-obsidian-800/75 px-4 py-1.5 font-mono text-sm font-semibold text-mint/70 backdrop-blur-sm whitespace-nowrap"
                style="
                  transform: translate(calc(-50% + {sat.x}px), calc(-50% + {sat.y}px));
                  opacity: {morph * 0.72};
                "
              >
                ✦ {sat.label}
              </div>
            {/each}

            <!-- ========================================================= -->
            <!-- ARTCRAFT-STYLE CENTERPIECE: LOGO + HEADLINE + MERGED CTA  -->
            <!-- ========================================================= -->
            <div
              class="absolute left-1/2 top-1/2 z-30 w-[780px] text-center"
              style="
                transform: translate(-50%, -50%) scale({0.82 + morph * 0.18});
                opacity: {morph};
                pointer-events: {morph > 0.55 ? 'auto' : 'none'};
                will-change: transform, opacity;
              "
            >
              <!-- Center Brand Logo -->
              <div class="inline-flex items-center justify-center mb-5">
                <img
                  src={url("/topsivi.png")}
                  alt="TopSiVi"
                  class="h-16 w-auto object-contain drop-shadow-[0_0_28px_rgba(112,255,175,0.45)]"
                />
              </div>

              <!-- Bold ArtCraft-style Headline -->
              <h2 class="font-display text-5xl font-black tracking-tight text-alabaster-50 leading-[1.15]">
                Nền tảng việc làm phân tầng cho sinh viên.
              </h2>

              <p class="mt-4 mx-auto max-w-2xl text-xl text-alabaster-300 leading-relaxed">
                TopSiVi kết nối sinh viên tài năng với doanh nghiệp minh bạch — chuẩn hóa lộ trình từ Part-time, Thực tập có dấu mộc đến Fresher.
              </p>

              <!-- MERGED DUAL CTA BUTTONS ("Tìm việc ngay" & "Đăng tuyển ngay") -->
              <div class="mt-8 flex items-center justify-center gap-4">
                <a
                  href={url("/jobs")}
                  class="group inline-flex min-w-[230px] items-center justify-center gap-3 rounded-2xl border-2 border-mint bg-mint px-8 py-4 font-display text-xl font-extrabold text-obsidian-900 shadow-mint-glow transition-all duration-200 hover:-translate-y-0.5 hover:bg-mint-400"
                >
                  <span>Tìm việc ngay</span>
                  <span class="transition-transform duration-200 group-hover:translate-x-1">→</span>
                </a>

                <button
                  type="button"
                  onclick={handleRecruitClick}
                  class="group inline-flex min-w-[230px] items-center justify-center gap-3 rounded-2xl border-2 border-alabaster-200/80 bg-obsidian-800/90 px-8 py-4 font-display text-xl font-extrabold text-alabaster-50 backdrop-blur-md transition-all duration-200 hover:-translate-y-0.5 hover:border-mint hover:text-mint"
                >
                  <span>Đăng tuyển ngay</span>
                  <span class="transition-transform duration-200 group-hover:translate-x-1">→</span>
                </button>
              </div>

              <!-- Trust Meta Strip (like ArtCraft's bottom spec bar) -->
              <div class="mt-7 flex items-center justify-center gap-4 font-mono text-sm font-semibold uppercase tracking-wider text-alabaster-400">
                <span>0đ cọc</span>
                <span>•</span>
                <span>100% Xác minh MST</span>
                <span>•</span>
                <span>Cam kết dấu mộc</span>
                <span>•</span>
                <span>327+ Trường ĐH</span>
              </div>
            </div>
          {/if}

          <!-- =========================================================== -->
          <!-- THE 3 HERO CARDS: FLIP IN PLACE (ACT 2) -> AUTO-ORBIT (ACT 3) -->
          <!-- =========================================================== -->
          {#each renderedStoryCards as card (card.num)}
            <div
              class="absolute left-1/2 top-1/2 w-[430px] h-[310px]"
              role="group"
              onmouseenter={() => (isHoveringOrbitCard = true)}
              onmouseleave={() => (isHoveringOrbitCard = false)}
              style="
                transform: translate(calc(-50% + {card.x}px), calc(-50% + {card.y}px)) scale({card.scale});
                z-index: {card.zIndex};
                perspective: 1100px;
                will-change: transform;
              "
            >
              <div
                class="relative h-full w-full"
                style="transform-style: preserve-3d; transform: rotateY({card.rotY}deg); will-change: transform;"
              >
                <!-- FRONT FACE: Problem (Act 2 before flip) -->
                <div
                  class="absolute inset-0 rounded-3xl border-2 border-obsidian-600 bg-obsidian-800 p-7 flex flex-col justify-between shadow-2xl"
                  style="backface-visibility: hidden; -webkit-backface-visibility: hidden; opacity: {card.rotY >= 90 ? 0 : 1};"
                >
                  <div class="flex items-center justify-between">
                    <span class="rounded-full border border-alabaster-400/30 bg-obsidian-900 px-3.5 py-1 font-mono text-sm font-bold text-alabaster-300">
                      ✕ {card.frontTag}
                    </span>
                    <span class="font-mono text-base font-bold text-obsidian-500">{card.num}</span>
                  </div>
                  <div>
                    <h3 class="font-display text-[28px] font-black text-alabaster-100 leading-tight">
                      {card.frontTitle}
                    </h3>
                    <p class="text-lg text-alabaster-400 mt-2 leading-relaxed">
                      {card.frontSub}
                    </p>
                  </div>
                  <span class="font-mono text-sm text-alabaster-400">
                    Cuộn tiếp để lật giải pháp ↻
                  </span>
                </div>

                <!-- BACK FACE: Solution Product Card (Act 2 flipped -> Auto-orbiting around TopSiVi in Act 3!) -->
                <a
                  href={url(card.link)}
                  class="group absolute inset-0 rounded-3xl border-2 border-mint/85 bg-obsidian-900 p-7 flex flex-col justify-between shadow-mint-glow hover:border-mint hover:bg-obsidian-800 transition-colors"
                  style="backface-visibility: hidden; -webkit-backface-visibility: hidden; transform: rotateY(180deg); opacity: {card.rotY < 90 ? 0 : 1};"
                >
                  <div class="flex items-center justify-between">
                    <span class="rounded-full bg-mint px-3.5 py-1 font-mono text-xs font-black text-obsidian-900">
                      ✓ {card.backTag}
                    </span>
                    <span class="font-mono text-base font-bold text-mint">{card.num}</span>
                  </div>
                  <div>
                    <h3 class="font-display text-[28px] font-black text-mint leading-tight">
                      {card.backTitle}
                    </h3>
                    <p class="text-lg text-alabaster-200 mt-2 leading-relaxed">
                      {card.backSub}
                    </p>
                  </div>
                  <div class="flex items-center justify-between font-mono text-sm font-bold text-mint">
                    <span>Khám phá ngay</span>
                    <span class="transition-transform group-hover:translate-x-1">→</span>
                  </div>
                </a>
              </div>
            </div>
          {/each}
        </div>
      {/if}
    </div>

    <!-- Subtle Bottom-Right Stage Index (Scaled uniformly with stageScale to match all devices) -->
    <div
      class="pointer-events-none absolute bottom-7 right-8 z-40 flex flex-col items-end gap-1 font-mono text-[13px] tracking-widest uppercase origin-bottom-right"
      style="transform: scale({stageScale});"
    >
      <span class="{activeStage === 0 ? 'text-mint font-bold' : 'text-alabaster-400/50'} transition-colors">
        01 • Thực trạng
      </span>
      <span class="{activeStage === 1 ? 'text-mint font-bold' : 'text-alabaster-400/50'} transition-colors">
        02 • Suy nghĩ
      </span>
      <span class="{activeStage === 2 ? 'text-mint font-bold' : 'text-alabaster-400/50'} transition-colors">
        03 • Sản phẩm
      </span>
    </div>
  </div>
</section>

<!-- ======================================================================= -->
<!-- MOBILE / PORTRAIT EXPERIENCE: IDEA 1 (CAROUSEL + 3D FLIP) + ORIGINAL CTA -->
<!-- ======================================================================= -->
<div class="{isDesktopParallax ? 'block lg:hidden' : 'block'} bg-obsidian-900 text-alabaster-50">
  <!-- Part 1 & 2: Swipeable Reality Carousel + Auto/Tap 3D Flip Solution Cards -->
  <section class="relative bg-obsidian-900 bg-organic-grid-dark py-14 px-4 sm:px-6 overflow-hidden">
    <div class="mx-auto max-w-xl space-y-14">
      <!-- ACT 1: Thực trạng -->
      <div class="space-y-4">
        <div>
          <span class="inline-block rounded-full border border-mint/40 bg-mint/10 px-3 py-1 font-mono text-[11px] font-bold text-mint mb-2">
            01 / 03 • THỰC TRẠNG
          </span>
          <h2 class="font-display text-2xl sm:text-3xl font-black leading-tight">
            Sinh viên tìm việc giữa <span class="text-mint">ma trận phân mảnh</span>
          </h2>
        </div>

        <!-- Legacy Logos Strip -->
        <div class="flex items-center gap-2 overflow-x-auto pb-1 [scrollbar-width:none] [&::-webkit-scrollbar]:hidden">
          {#each STAGE1_LOGOS as logo}
            <div class="flex items-center gap-2 rounded-xl border border-obsidian-700 bg-obsidian-800/90 px-3 py-1.5 shrink-0">
              <div class="h-6 w-6 rounded-md bg-white p-0.5 flex items-center justify-center">
                <img src={url(logo.src)} alt={logo.name} class="h-full w-full object-contain" />
              </div>
              <span class="font-display text-xs font-bold text-alabaster-100">{logo.name}</span>
            </div>
          {/each}
        </div>

        <!-- Tactile Swipeable Flashcard Stack (Swipe or Tap to fling top card to back) -->
        <div class="space-y-3 pt-1">
          <div class="relative mx-auto h-[340px] sm:h-[360px] w-full max-w-[330px]">
            {#each mobileDeckOrder as postIdx, stackPos (postIdx)}
              {@const post = STAGE1_POSTS[postIdx]}
              {@const isTop = stackPos === 0}
              {@const tx = isTop ? flashDragX : stackPos === 1 ? 10 : -10}
              {@const ty = isTop ? Math.abs(flashDragX) * 0.04 : stackPos * 10}
              {@const rot = isTop ? flashDragX * 0.045 : stackPos === 1 ? 3.5 : -3.5}
              {@const sc = isTop ? 1 : stackPos === 1 ? 0.95 : 0.9}
              {@const op = isTop && isFlashFlinging ? 0 : isTop ? 1 : stackPos === 1 ? 0.85 : 0.6}
              <div
                class="absolute inset-0 rounded-3xl border-2 bg-obsidian-800 p-3 shadow-2xl select-none {isTop
                  ? 'border-mint/85 cursor-grab active:cursor-grabbing'
                  : 'border-obsidian-600 pointer-events-none'}"
                role={isTop ? "button" : undefined}
                tabindex={isTop ? 0 : -1}
                aria-label={isTop ? `Lật flashcard ${post.title}` : undefined}
                onclick={() => isTop && Math.abs(flashDragX) < 10 && flingTopFlashcard(-1)}
                ontouchstart={(e) => isTop && handleFlashTouchStart(e)}
                ontouchmove={(e) => isTop && handleFlashTouchMove(e)}
                ontouchend={() => isTop && handleFlashTouchEnd()}
                onkeydown={(e) => {
                  if (isTop && (e.key === "Enter" || e.key === " " || e.key === "ArrowRight")) {
                    e.preventDefault();
                    flingTopFlashcard(-1);
                  }
                }}
                style="
                  z-index: {30 - stackPos * 10};
                  transform: translate3d({tx}px, {ty}px, 0) rotate({rot}deg) scale({sc});
                  opacity: {op};
                  transition: {isTop && isFlashDragging ? 'none' : 'transform 0.26s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.24s ease'};
                  will-change: transform, opacity;
                "
              >
                <div class="flex items-center justify-between px-1 mb-2 font-mono text-[11px]">
                  <span class="font-bold text-mint">{post.title}</span>
                  <span class="rounded-full bg-mint/15 border border-mint/40 px-2.5 py-0.5 text-[10px] font-bold text-mint truncate max-w-[175px]">
                    {post.tag}
                  </span>
                </div>
                <div class="overflow-hidden rounded-2xl bg-obsidian-900 h-[255px] sm:h-[275px]">
                  <img
                    src={url(post.src)}
                    alt={post.title}
                    class="h-full w-full object-cover pointer-events-none"
                    draggable="false"
                  />
                </div>
              </div>
            {/each}
          </div>

          <div class="flex flex-col items-center gap-1.5">
            <div class="flex items-center gap-1.5">
              {#each STAGE1_POSTS as _, idx}
                <span
                  class="h-1.5 rounded-full transition-all duration-300 {mobileDeckOrder[0] === idx ? 'w-6 bg-mint' : 'w-1.5 bg-obsidian-600'}"
                ></span>
              {/each}
            </div>
            <p class="font-mono text-[10px] text-alabaster-400">
              Vuốt hoặc chạm thẻ để lật sang bài tiếp theo ({mobileDeckOrder[0] + 1}/{STAGE1_POSTS.length})
            </p>
          </div>
        </div>

        <!-- 2x2 Pain Grid -->
        <div class="grid grid-cols-2 gap-2.5">
          {#each STAGE1_PAINS as pain}
            <div class="rounded-2xl border border-mint/35 bg-obsidian-800/90 p-3.5">
              <p class="font-display text-xs sm:text-sm font-extrabold text-mint">{pain.title}</p>
              <p class="text-[11px] sm:text-xs text-alabaster-300 mt-1 leading-snug">{pain.sub}</p>
            </div>
          {/each}
        </div>
      </div>

      <!-- ACT 2: 3D Flip Cards (Auto-flip on scroll + Tap to toggle) -->
      <div class="space-y-4">
        <div>
          <span class="inline-block rounded-full border border-mint/40 bg-mint/10 px-3 py-1 font-mono text-[11px] font-bold text-mint mb-2">
            02 / 03 • SUY NGHĨ & GIẢI PHÁP
          </span>
          <h2 class="font-display text-2xl sm:text-3xl font-black leading-tight">
            Lật ngược <span class="text-mint">3 nút thắt</span> thị trường
          </h2>
          <p class="font-mono text-[11px] text-alabaster-400 mt-1">
            Cuộn xuống để tự lật — hoặc chạm vào thẻ để xem 2 mặt
          </p>
        </div>

        <div class="space-y-4">
          {#each STORY_CARDS as card, idx}
            <div
              bind:this={mobileCardEls[idx]}
              class="h-[215px] w-full cursor-pointer"
              style="perspective: 1000px;"
              role="button"
              tabindex="0"
              onclick={() => toggleMobileFlip(idx)}
              onkeydown={(e) => (e.key === "Enter" || e.key === " ") && toggleMobileFlip(idx)}
            >
              <div
                class="relative h-full w-full transition-transform duration-700"
                style="transform-style: preserve-3d; transform: rotateY({mobileFlipped[idx] ? 180 : 0}deg);"
              >
                <!-- Front: Problem -->
                <div
                  class="absolute inset-0 rounded-3xl border-2 border-obsidian-600 bg-obsidian-800 p-5 flex flex-col justify-between shadow-xl"
                  style="backface-visibility: hidden; -webkit-backface-visibility: hidden; opacity: {mobileFlipped[idx] ? 0 : 1}; transition: opacity 0.25s;"
                >
                  <div class="flex items-center justify-between">
                    <span class="rounded-full border border-alabaster-400/30 bg-obsidian-900 px-2.5 py-0.5 font-mono text-[10px] font-bold text-alabaster-300">
                      ✕ {card.frontTag}
                    </span>
                    <span class="font-mono text-xs font-bold text-obsidian-500">{card.num}</span>
                  </div>
                  <div>
                    <h3 class="font-display text-lg sm:text-xl font-black text-alabaster-100 leading-tight">
                      {card.frontTitle}
                    </h3>
                    <p class="text-xs sm:text-sm text-alabaster-400 mt-1.5 leading-relaxed">
                      {card.frontSub}
                    </p>
                  </div>
                  <span class="font-mono text-[10px] text-alabaster-400">
                    Chạm hoặc cuộn để lật giải pháp ↻
                  </span>
                </div>

                <!-- Back: Solution -->
                <div
                  class="absolute inset-0 rounded-3xl border-2 border-mint bg-obsidian-900 p-5 flex flex-col justify-between shadow-mint-glow"
                  style="backface-visibility: hidden; -webkit-backface-visibility: hidden; transform: rotateY(180deg); opacity: {mobileFlipped[idx] ? 1 : 0}; transition: opacity 0.25s;"
                >
                  <div class="flex items-center justify-between">
                    <span class="rounded-full bg-mint px-2.5 py-0.5 font-mono text-[10px] font-black text-obsidian-900">
                      ✓ {card.backTag}
                    </span>
                    <span class="font-mono text-xs font-bold text-mint">{card.num}</span>
                  </div>
                  <div>
                    <h3 class="font-display text-lg sm:text-xl font-black text-mint leading-tight">
                      {card.backTitle}
                    </h3>
                    <p class="text-xs sm:text-sm text-alabaster-200 mt-1.5 leading-relaxed">
                      {card.backSub}
                    </p>
                  </div>
                  <a
                    href={url(card.link)}
                    onclick={(e) => e.stopPropagation()}
                    class="inline-flex items-center justify-between font-mono text-xs font-bold text-mint"
                  >
                    <span>Khám phá ngay</span>
                    <span>→</span>
                  </a>
                </div>
              </div>
            </div>
          {/each}
        </div>
      </div>
    </div>
  </section>

  <!-- Final CTA Section (Kept exactly as original mobile UI) -->
  <section
    class="relative border-t border-obsidian-700 bg-obsidian-900 py-20 sm:py-28 text-alabaster-50 overflow-hidden"
  >
    <div
      class="pointer-events-none absolute inset-0 bg-organic-dots-dark opacity-40"
    ></div>
    <div
      class="pointer-events-none absolute left-1/2 top-1/2 -translate-x-1/2 -translate-y-1/2 h-64 w-[500px] rounded-full bg-mint/10 blur-3xl"
    ></div>

    <div class="relative z-10 mx-auto max-w-4xl px-4 text-center sm:px-6 lg:px-8">
      <p
        class="font-mono text-xs font-bold uppercase tracking-widest text-mint mb-3"
      >
        SẴN SÀNG BẮT ĐẦU CÙNG TOPSIVI
      </p>
      <h2
        class="font-display text-2xl sm:text-4xl font-extrabold text-alabaster-50 tracking-tight mb-10"
      >
        Kết nối sinh viên tài năng & doanh nghiệp minh bạch
      </h2>

      <!-- Dual Action Buttons matching Sketch 5 ("Tìm việc ngay" & "Đăng tuyển ngay") -->
      <div
        class="flex flex-col sm:flex-row items-center justify-center gap-6 sm:gap-12"
      >
        <a
          href={url("/jobs")}
          class="group relative inline-flex min-w-[220px] items-center justify-center gap-3 rounded-2xl border-2 border-mint bg-mint px-8 py-4 font-display text-base sm:text-lg font-extrabold text-obsidian-900 shadow-mint-glow transition-all duration-200 hover:-translate-y-0.5 hover:bg-mint-400"
        >
          <span>Tìm việc ngay</span>
          <span
            class="transition-transform duration-200 group-hover:translate-x-1"
            >→</span
          >
        </a>

        <button
          type="button"
          onclick={handleRecruitClick}
          class="group relative inline-flex min-w-[220px] items-center justify-center gap-3 rounded-2xl border-2 border-alabaster-100 bg-obsidian-800 px-8 py-4 font-display text-base sm:text-lg font-extrabold text-alabaster-50 transition-all duration-200 hover:-translate-y-0.5 hover:border-mint hover:text-mint"
        >
          <span>Đăng tuyển ngay</span>
          <span
            class="transition-transform duration-200 group-hover:translate-x-1"
            >→</span
          >
        </button>
      </div>
    </div>
  </section>
</div>
</div>
