<script>
  /** @type {{ items: Array<{title:string, description?:string, image?:string, cta?:string, label?:string, url?:string}>, title?:string, subtitle?:string }} */
  let { items = [], title = 'Nuestras <span class="text-brand">Promociones</span>', subtitle = 'Destacados de la semana' } = $props();

  let slide = $state(0);
  let interval;

  $effect(() => {
    interval = setInterval(() => {
      slide = (slide + 1) % items.length;
    }, 5000);
    return () => clearInterval(interval);
  });

  function prev() { slide = (slide - 1 + items.length) % items.length; }
  function next() { slide = (slide + 1) % items.length; }
</script>

<section class="py-16 md:py-24 relative overflow-hidden bg-white">
  <div class="max-w-7xl mx-auto px-4 relative z-10">

    {#if title || subtitle}
      <div class="text-center mb-12">
        {#if subtitle}
          <span class="text-brand font-bold tracking-widest uppercase text-xs mb-3 block px-4 py-1.5 rounded-full bg-white shadow-sm w-fit mx-auto border border-stone-200">
            {subtitle}
          </span>
        {/if}
        {#if title}
          <h3 class="text-3xl md:text-5xl font-heading font-extrabold text-heading">
            {@html title}
          </h3>
        {/if}
      </div>
    {/if}

    <div class="relative group rounded-[3rem] overflow-hidden shadow-2xl border border-stone-200/50 bg-slate-900">

      <!-- SLIDES TRACK -->
      <div
        class="flex transition-transform duration-1000 ease-out h-[300px] md:h-[480px]"
        style="transform: translateX(-{slide * 100}%)"
      >
        {#each items as item, i}
          <div class="relative w-full shrink-0 h-full">
            {#if item.image}
              <img src={item.image} alt={item.title} class="w-full h-full object-cover" />
            {/if}
            <!-- Overlay -->
            <div class="absolute inset-0 bg-gradient-to-r from-black/90 via-black/40 to-transparent flex items-center">
              <div
                class="px-8 md:px-20 text-white max-w-2xl transform transition-all duration-700 {slide === i ? 'translate-x-0 opacity-100' : '-translate-x-10 opacity-0'}"
              >
                {#if item.label}
                  <span class="text-brand font-bold tracking-[0.3em] uppercase text-xs mb-4 block">
                    {item.label}
                  </span>
                {/if}

                <h3 class="text-4xl md:text-6xl font-heading font-black mb-6 drop-shadow-2xl leading-none">
                  {@html item.title}
                </h3>

                {#if item.description}
                  <p class="mb-10 text-base md:text-xl text-white/80 max-w-lg leading-relaxed drop-shadow-md">
                    {item.description}
                  </p>
                {/if}

                <a
                  href={item.url ?? '/productos'}
                  class="inline-flex items-center gap-3 bg-brand hover:bg-brand-hover active:scale-95 text-white px-10 py-4 rounded-2xl text-base font-black shadow-[0_10px_30px_rgba(185,28,28,0.4)] transition-all duration-300 uppercase tracking-widest"
                >
                  <span>{item.cta ?? 'Ver más'}</span>
                  <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="3" d="M14 5l7 7m0 0l-7 7m7-7H3"/>
                  </svg>
                </a>
              </div>
            </div>
          </div>
        {/each}
      </div>

      <!-- CONTROLS -->
      <button
        onclick={prev}
        class="absolute left-6 top-1/2 -translate-y-1/2 bg-white/10 hover:bg-white backdrop-blur-md text-white hover:text-brand rounded-full w-14 h-14 flex items-center justify-center shadow-2xl opacity-0 group-hover:opacity-100 transition-all duration-500 active:scale-90 border border-white/20"
        aria-label="Anterior"
      >
        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="4" d="M15 19l-7-7 7-7"/>
        </svg>
      </button>

      <button
        onclick={next}
        class="absolute right-6 top-1/2 -translate-y-1/2 bg-white/10 hover:bg-white backdrop-blur-md text-white hover:text-brand rounded-full w-14 h-14 flex items-center justify-center shadow-2xl opacity-0 group-hover:opacity-100 transition-all duration-500 active:scale-90 border border-white/20"
        aria-label="Siguiente"
      >
        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="4" d="M9 5l7 7-7 7"/>
        </svg>
      </button>

      <!-- BULLETS -->
      <div class="absolute bottom-10 inset-x-0 flex justify-center gap-3">
        {#each items as _, i}
          <button
            onclick={() => slide = i}
            class="h-2 rounded-full transition-all duration-500 shadow-sm {slide === i ? 'w-12 bg-brand' : 'w-4 bg-white/30 hover:bg-white/60'}"
            aria-label="Ir a slide {i + 1}"
          ></button>
        {/each}
      </div>
    </div>
  </div>
</section>
