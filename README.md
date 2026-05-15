# website-ulang-tahun-Dwi-2
<!doctype html>
<html lang="id" class="h-full">
 <head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Happy Birthday Dwi Nuraini</title>
  <script src="https://cdn.tailwindcss.com/3.4.17"></script>
  <script src="https://cdn.jsdelivr.net/npm/lucide@0.263.0/dist/umd/lucide.min.js"></script>
  <script src="/_sdk/element_sdk.js"></script>
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,700;1,400&amp;family=Lora:ital,wght@0,400;0,500;1,400&amp;display=swap" rel="stylesheet">
  <style>
    html, body { height: 100%; margin: 0; }
    body { font-family: 'Lora', serif; background: linear-gradient(180deg, #fff5f5 0%, #ffecd2 30%, #fff0f5 60%, #fce4ec 100%); }
    .playfair { font-family: 'Playfair Display', serif; }

    @keyframes float-heart {
      0%, 100% { transform: translateY(0) rotate(0deg); opacity: 0.3; }
      50% { transform: translateY(-20px) rotate(10deg); opacity: 0.6; }
    }
    @keyframes glow-pulse {
      0%, 100% { box-shadow: 0 0 20px rgba(255,182,193,0.3); }
      50% { box-shadow: 0 0 40px rgba(255,182,193,0.6); }
    }
    @keyframes fade-up {
      from { opacity: 0; transform: translateY(30px); }
      to { opacity: 1; transform: translateY(0); }
    }
    .animate-fade-up { animation: fade-up 1s ease forwards; }
    .glow-box { animation: glow-pulse 3s ease-in-out infinite; }
    .heart-float { animation: float-heart 4s ease-in-out infinite; }
    .heart-float-2 { animation: float-heart 5s ease-in-out 1s infinite; }

    .photo-placeholder {
      background: linear-gradient(135deg, #fce4ec, #f8bbd0, #ffecd2);
      border-radius: 12px;
      display: flex; align-items: center; justify-content: center;
      position: relative; overflow: hidden;
    }
    .photo-placeholder img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      border-radius: 12px;
    }
    .photo-placeholder::after {
      content: ''; position: absolute; inset: 0;
      background: linear-gradient(45deg, transparent 40%, rgba(255,255,255,0.2) 50%, transparent 60%);
      animation: shimmer 3s infinite;
    }
    @keyframes shimmer {
      0% { transform: translateX(-100%); }
      100% { transform: translateX(100%); }
    }

    .slide {
      display: none;
      min-height: 100vh;
      padding: 40px 20px;
      animation: fade-up 0.8s ease forwards;
    }
    .slide.active { display: flex; }
    .slide-content {
      width: 100%;
      max-width: 900px;
      margin: 0 auto;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      gap: 20px;
    }

    .nav-button {
      position: fixed;
      bottom: 20px;
      z-index: 50;
      width: 44px;
      height: 44px;
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      background: rgba(255,255,255,0.8);
      backdrop-filter: blur(10px);
      border: 1px solid #f8bbd0;
      cursor: pointer;
      transition: all 0.3s ease;
    }
    .nav-button:hover { background: rgba(255,255,255,0.95); transform: scale(1.1); }
    .nav-prev { left: 20px; }
    .nav-next { right: 20px; }

    .slide-counter {
      position: fixed;
      top: 20px;
      left: 50%;
      transform: translateX(-50%);
      background: rgba(255,255,255,0.8);
      backdrop-filter: blur(10px);
      padding: 8px 16px;
      border-radius: 20px;
      font-size: 14px;
      color: #9f1239;
      border: 1px solid #f8bbd0;
      z-index: 50;
    }

    .floating-hearts {
      position: fixed;
      inset: 0;
      pointer-events: none;
      overflow: hidden;
      z-index: 0;
    }
  </style>
  <style>body { box-sizing: border-box; }</style>
  <script src="/_sdk/data_sdk.js" type="text/javascript"></script>
 </head>
 <body class="h-full overflow-hidden">
  <!-- Floating Hearts Background -->
  <div class="floating-hearts">
   <span class="heart-float absolute text-2xl" style="top:10%;left:5%;">🤍</span> <span class="heart-float-2 absolute text-lg" style="top:25%;right:10%;">💕</span> <span class="heart-float absolute text-xl" style="top:50%;left:8%;">🤍</span> <span class="heart-float absolute text-sm" style="top:70%;right:15%;">💗</span> <span class="heart-float-2 absolute text-2xl" style="top:85%;left:20%;">🤍</span>
  </div><!-- Slide Counter -->
  <div class="slide-counter"><span id="currentSlide">1</span> / <span id="totalSlides">6</span>
  </div><!-- Slides Container -->
  <div class="relative z-10 h-full">
   <!-- Slide 1: Hero -->
   <div class="slide active" id="slide-1">
    <div class="slide-content">
     <div class="animate-fade-up">
      <p class="text-sm tracking-widest uppercase text-rose-400 mb-4">✦ A Love Letter ✦</p>
      <h1 id="mainTitle" class="playfair text-5xl md:text-6xl lg:text-7xl font-bold text-rose-800 leading-tight mb-6 text-center">Happy Birthday<br>
        Dwi Nuraini 🤍</h1>
     </div>
     <p id="subtitleText" class="text-base md:text-lg text-rose-600 max-w-md leading-relaxed italic mb-10 text-center">"21 tahun yang lalu lahir seseorang yang sekarang jadi alasan bahagiaku."</p>
     <div class="flex justify-center gap-3">
      <button onclick="nextSlide()" class="glow-box bg-rose-400 hover:bg-rose-500 text-white px-8 py-3 rounded-full text-sm tracking-wide transition-all duration-300 hover:scale-105"> Buka Cerita <i data-lucide="heart" style="width:14px;height:14px;display:inline;vertical-align:middle;margin-left:4px;"></i> </button>
     </div>
    </div>
   </div><!-- Slide 2: About -->
   <div class="slide" id="slide-2">
    <div class="slide-content">
     <div class="text-center mb-8">
      <p class="text-rose-400 text-sm tracking-widest uppercase mb-2">Chapter One</p>
      <h2 class="playfair text-4xl md:text-5xl text-rose-800 font-bold">Tentang Dwi Nuraini</h2>
     </div>
     <div class="grid md:grid-cols-2 gap-8 w-full items-center">
      <div class="space-y-6">
       <p class="text-rose-700 leading-relaxed text-base">Kamu adalah sosok yang paling indah yang pernah aku kenal. Senyummu, tawamu, bahkan cara kamu diam — semuanya bikin aku jatuh cinta berkali-kali.</p>
       <p class="text-rose-700 leading-relaxed text-base">Di umur 21 ini, aku harap kamu tahu betapa berartinya kamu buat aku. Kamu bukan cuma pacar, kamu adalah rumah yang selalu bikin aku tenang.</p>
       <p class="text-rose-600 italic text-sm">"Dari sekian banyak orang di dunia ini, aku bersyukur yang aku temukan adalah kamu."</p>
      </div>
      <div class="space-y-4">
       <div class="photo-placeholder h-64 w-full"><img src="data:image/jpeg;base64,/9j/4AAQSkZJRgABAQEAYABgAAD/2wBDAAgGBgcGBQgHBwcJCQgKDBQNDAsLDBkSEw8UHRofHh0aHBwgJC4nICIsIxwcKDcpLDAxNDQ0Hyc5PTgyPC4zNDL/2wBDAQkJCQwLDBgNDRgyIRwhMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjL/wAARCAAKAAoDASIAAhEBAxEB/8QAFQABAQAAAAAAAAAAAAAAAAAAAAv/xAAUEAEAAAAAAAAAAAAAAAAAAAAA/8VAFQEBAQAAAAAAAAAAAAAAAAAAAAX/xAAUEQEAAAAAAAAAAAAAAAAAAAAA/9oADAMBAAIRAxEAPwCwAA8A/9k=" alt="Dwi Nuraini"></div>
       <div class="photo-placeholder h-40 w-full"><img src="data:image/jpeg;base64,/9j/4AAQSkZJRgABAQEAYABgAAD/2wBDAAgGBgcGBQgHBwcJCQgKDBQNDAsLDBkSEw8UHRofHh0aHBwgJC4nICIsIxwcKDcpLDAxNDQ0Hyc5PTgyPC4zNDL/2wBDAQkJCQwLDBgNDRgyIRwhMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjL/wAARCAAKAAoDASIAAhEBAxEB/8QAFQABAQAAAAAAAAAAAAAAAAAAAAv/xAAUEAEAAAAAAAAAAAAAAAAAAAAA/8VAFQEBAQAAAAAAAAAAAAAAAAAAAAX/xAAUEQEAAAAAAAAAAAAAAAAAAAAA/9oADAMBAAIRAxEAPwCwAA8A/9k=" alt="Dwi Nuraini"></div>
      </div>
     </div>
    </div>
   </div><!-- Slide 3: Memories -->
   <div class="slide" id="slide-3">
    <div class="slide-content">
     <div class="text-center mb-8">
      <p class="text-rose-400 text-sm tracking-widest uppercase mb-2">Chapter Two</p>
      <h2 class="playfair text-4xl md:text-5xl text-rose-800 font-bold">Our Memories</h2>
     </div>
     <div class="max-w-5xl w-full grid grid-cols-2 md:grid-cols-3 gap-4">
      <div class="photo-placeholder h-48 col-span-2 md:col-span-1"><img src="data:image/jpeg;base64,/9j/4AAQSkZJRgABAQEAYABgAAD/2wBDAAgGBgcGBQgHBwcJCQgKDBQNDAsLDBkSEw8UHRofHh0aHBwgJC4nICIsIxwcKDcpLDAxNDQ0Hyc5PTgyPC4zNDL/2wBDAQkJCQwLDBgNDRgyIRwhMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjL/wAARCAAKAAoDASIAAhEBAxEB/8QAFQABAQAAAAAAAAAAAAAAAAAAAAv/xAAUEAEAAAAAAAAAAAAAAAAAAAAA/8VAFQEBAQAAAAAAAAAAAAAAAAAAAAX/xAAUEQEAAAAAAAAAAAAAAAAAAAAA/9oADAMBAAIRAxEAPwCwAA8A/9k=" alt="Memory 1"></div>
      <div class="photo-placeholder h-48"><img src="data:image/jpeg;base64,/9j/4AAQSkZJRgABAQEAYABgAAD/2wBDAAgGBgcGBQgHBwcJCQgKDBQNDAsLDBkSEw8UHRofHh0aHBwgJC4nICIsIxwcKDcpLDAxNDQ0Hyc5PTgyPC4zNDL/2wBDAQkJCQwLDBgNDRgyIRwhMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjL/wAARCAAKAAoDASIAAhEBAxEB/8QAFQABAQAAAAAAAAAAAAAAAAAAAAv/xAAUEAEAAAAAAAAAAAAAAAAAAAAA/8VAFQEBAQAAAAAAAAAAAAAAAAAAAAX/xAAUEQEAAAAAAAAAAAAAAAAAAAAA/9oADAMBAAIRAxEAPwCwAA8A/9k=" alt="Memory 2"></div>
      <div class="photo-placeholder h-48"><img src="data:image/jpeg;base64,/9j/4AAQSkZJRgABAQEAYABgAAD/2wBDAAgGBgcGBQgHBwcJCQgKDBQNDAsLDBkSEw8UHRofHh0aHBwgJC4nICIsIxwcKDcpLDAxNDQ0Hyc5PTgyPC4zNDL/2wBDAQkJCQwLDBgNDRgyIRwhMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjL/wAARCAAKAAoDASIAAhEBAxEB/8QAFQABAQAAAAAAAAAAAAAAAAAAAAv/xAAUEAEAAAAAAAAAAAAAAAAAAAAA/8VAFQEBAQAAAAAAAAAAAAAAAAAAAAX/xAAUEQEAAAAAAAAAAAAAAAAAAAAA/9oADAMBAAIRAxEAPwCwAA8A/9k=" alt="Memory 3"></div>
      <div class="photo-placeholder h-48"><img src="data:image/jpeg;base64,/9j/4AAQSkZJRgABAQEAYABgAAD/2wBDAAgGBgcGBQgHBwcJCQgKDBQNDAsLDBkSEw8UHRofHh0aHBwgJC4nICIsIxwcKDcpLDAxNDQ0Hyc5PTgyPC4zNDL/2wBDAQkJCQwLDBgNDRgyIRwhMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjL/wAARCAAKAAoDASIAAhEBAxEB/8QAFQABAQAAAAAAAAAAAAAAAAAAAAv/xAAUEAEAAAAAAAAAAAAAAAAAAAAA/8VAFQEBAQAAAAAAAAAAAAAAAAAAAAX/xAAUEQEAAAAAAAAAAAAAAAAAAAAA/9oADAMBAAIRAxEAPwCwAA8A/9k=" alt="Memory 4"></div>
      <div class="photo-placeholder h-48 col-span-2 md:col-span-1"><img src="data:image/jpeg;base64,/9j/4AAQSkZJRgABAQEAYABgAAD/2wBDAAgGBgcGBQgHBwcJCQgKDBQNDAsLDBkSEw8UHRofHh0aHBwgJC4nICIsIxwcKDcpLDAxNDQ0Hyc5PTgyPC4zNDL/2wBDAQkJCQwLDBgNDRgyIRwhMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjL/wAARCAAKAAoDASIAAhEBAxEB/8QAFQABAQAAAAAAAAAAAAAAAAAAAAv/xAAUEAEAAAAAAAAAAAAAAAAAAAAA/8VAFQEBAQAAAAAAAAAAAAAAAAAAAAX/xAAUEQEAAAAAAAAAAAAAAAAAAAAA/9oADAMBAAIRAxEAPwCwAA8A/9k=" alt="Memory 5"></div>
      <div class="photo-placeholder h-48"><img src="data:image/jpeg;base64,/9j/4AAQSkZJRgABAQEAYABgAAD/2wBDAAgGBgcGBQgHBwcJCQgKDBQNDAsLDBkSEw8UHRofHh0aHBwgJC4nICIsIxwcKDcpLDAxNDQ0Hyc5PTgyPC4zNDL/2wBDAQkJCQwLDBgNDRgyIRwhMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjL/wAARCAAKAAoDASIAAhEBAxEB/8QAFQABAQAAAAAAAAAAAAAAAAAAAAv/xAAUEAEAAAAAAAAAAAAAAAAAAAAA/8VAFQEBAQAAAAAAAAAAAAAAAAAAAAX/xAAUEQEAAAAAAAAAAAAAAAAAAAAA/9oADAMBAAIRAxEAPwCwAA8A/9k=" alt="Memory 6"></div>
     </div>
    </div>
   </div><!-- Slide 4: Wishes Part 1 -->
   <div class="slide" id="slide-4">
    <div class="slide-content">
     <p class="text-rose-400 text-sm tracking-widest uppercase mb-4">Chapter Three</p>
     <h2 class="playfair text-4xl md:text-5xl text-rose-800 font-bold mb-12">Birthday Wishes</h2>
     <div class="max-w-2xl w-full space-y-8">
      <div class="bg-white/60 backdrop-blur-sm rounded-2xl p-8 glow-box">
       <p class="text-rose-700 text-lg italic leading-relaxed">"Terima kasih sudah hadir di hidup aku."</p>
      </div>
     </div>
    </div>
   </div><!-- Slide 5: Wishes Part 2 -->
   <div class="slide" id="slide-5">
    <div class="slide-content">
     <p class="text-rose-400 text-sm tracking-widest uppercase mb-4">Chapter Three (Lanjutan)</p>
     <h2 class="playfair text-4xl md:text-5xl text-rose-800 font-bold mb-12">Birthday Wishes</h2>
     <div class="max-w-2xl w-full space-y-8">
      <div class="bg-white/60 backdrop-blur-sm rounded-2xl p-8 glow-box">
       <p class="text-rose-700 text-lg italic leading-relaxed">"Semoga semua hal baik selalu datang buat kamu."</p>
      </div>
      <div class="bg-white/60 backdrop-blur-sm rounded-2xl p-8 glow-box" style="animation-delay:0.5s;">
       <p class="text-rose-700 text-lg italic leading-relaxed">"Dan semoga aku tetap jadi bagian dari cerita panjang hidup kamu."</p>
      </div>
     </div>
    </div>
   </div><!-- Slide 6: Ending -->
   <div class="slide" id="slide-6">
    <div class="slide-content">
     <div class="text-5xl mb-8">
      🤍
     </div>
     <h2 class="playfair text-4xl md:text-5xl text-rose-800 font-bold leading-tight mb-6 text-center">Thank you for existing,<br>
       Dwi Nuraini.</h2>
     <p id="senderName" class="text-rose-600 text-xl italic mt-8">— from Aji 🤍</p>
     <div class="mt-12 flex justify-center gap-4">
      <span class="text-2xl heart-float">💗</span> <span class="text-2xl heart-float-2">🤍</span> <span class="text-2xl heart-float">💕</span>
     </div>
    </div>
   </div>
  </div><!-- Navigation Buttons --> <button class="nav-button nav-prev" onclick="prevSlide()" id="prevBtn" style="display:none;"> <i data-lucide="chevron-left" style="width:20px;height:20px;color:#e11d48;"></i> </button> <button class="nav-button nav-next" onclick="nextSlide()" id="nextBtn"> <i data-lucide="chevron-right" style="width:20px;height:20px;color:#e11d48;"></i> </button> <!-- Music Control --> <button id="musicBtn" onclick="toggleMusic()" class="fixed top-6 right-6 z-50 bg-white/80 backdrop-blur-sm rounded-full w-12 h-12 flex items-center justify-center shadow-lg hover:scale-110 transition-transform border border-rose-200"> <i data-lucide="music" style="width:20px;height:20px;color:#e11d48;"></i> </button>
  <script>
    let currentSlide = 1;
    const totalSlides = 6;
    let audioCtx, isPlaying = false;

    function showSlide(n) {
      const slides = document.querySelectorAll('.slide');
      if (n > totalSlides) currentSlide = totalSlides;
      if (n < 1) currentSlide = 1;
      
      slides.forEach(s => s.classList.remove('active'));
      document.getElementById(`slide-${currentSlide}`).classList.add('active');
      
      document.getElementById('currentSlide').textContent = currentSlide;
      document.getElementById('prevBtn').style.display = currentSlide === 1 ? 'none' : 'flex';
      document.getElementById('nextBtn').style.display = currentSlide === totalSlides ? 'none' : 'flex';
      
      lucide.createIcons();
    }

    function nextSlide() { currentSlide++; showSlide(currentSlide); }
    function prevSlide() { currentSlide--; showSlide(currentSlide); }

    function createMelody() {
      audioCtx = new (window.AudioContext || window.webkitAudioContext)();
      const gainNode = audioCtx.createGain();
      gainNode.gain.value = 0.08;
      gainNode.connect(audioCtx.destination);

      const notes = [523.25, 587.33, 659.25, 698.46, 783.99, 659.25, 587.33, 523.25];
      let time = audioCtx.currentTime;

      function playLoop() {
        notes.forEach((freq, i) => {
          const osc = audioCtx.createOscillator();
          const noteGain = audioCtx.createGain();
          osc.type = 'sine';
          osc.frequency.value = freq;
          noteGain.gain.setValueAtTime(0.08, time + i * 0.6);
          noteGain.gain.exponentialRampToValueAtTime(0.001, time + i * 0.6 + 0.55);
          osc.connect(noteGain);
          noteGain.connect(gainNode);
          osc.start(time + i * 0.6);
          osc.stop(time + i * 0.6 + 0.6);
        });
        time += notes.length * 0.6;
        if (isPlaying) setTimeout(playLoop, notes.length * 600);
      }
      playLoop();
    }

    function toggleMusic() {
      if (!isPlaying) {
        isPlaying = true;
        createMelody();
        document.getElementById('musicBtn').style.background = 'rgba(255,182,193,0.8)';
      } else {
        isPlaying = false;
        if (audioCtx) audioCtx.close();
        document.getElementById('musicBtn').style.background = 'rgba(255,255,255,0.8)';
      }
    }

    // Keyboard navigation
    document.addEventListener('keydown', (e) => {
      if (e.key === 'ArrowRight') nextSlide();
      if (e.key === 'ArrowLeft') prevSlide();
    });

    lucide.createIcons();

    // Element SDK
    const defaultConfig = {
      main_title: "Happy Birthday\nDwi Nuraini 🤍",
      subtitle_text: "21 tahun yang lalu lahir seseorang yang sekarang jadi alasan bahagiaku.",
      sender_name: "Aji"
    };

    function applyConfig(config) {
      const t = document.getElementById('mainTitle');
      if (t) t.innerHTML = (config.main_title || defaultConfig.main_title).replace(/\n/g, '<br>');
      const s = document.getElementById('subtitleText');
      if (s) s.textContent = '"' + (config.subtitle_text || defaultConfig.subtitle_text) + '"';
      const sn = document.getElementById('senderName');
      if (sn) sn.textContent = '— from ' + (config.sender_name || defaultConfig.sender_name) + ' 🤍';
    }

    window.elementSdk.init({
      defaultConfig,
      onConfigChange: async (config) => applyConfig(config),
      mapToCapabilities: () => ({
        recolorables: [],
        borderables: [],
        fontEditable: undefined,
        fontSizeable: undefined
      }),
      mapToEditPanelValues: (config) => new Map([
        ["main_title", config.main_title || defaultConfig.main_title],
        ["subtitle_text", config.subtitle_text || defaultConfig.subtitle_text],
        ["sender_name", config.sender_name || defaultConfig.sender_name]
      ])
    });
  </script>
 </body>
</html>
