<script>
  /**
   * @typedef {{ name: string, image?: string, url?: string }} Category
   * @type {{ categories: Category[], title?: string, subtitle?: string }}
   */
  let {
    categories = [],
    title = 'Explora Nuestras <span class="text-brand italic font-light">Categorías</span>',
    subtitle = 'Nuestras Especialidades'
  } = $props();

  function spanClass(index, total) {
    if (total === 4) {
      switch (index) {
        case 0: return 'lg:col-span-2 lg:row-span-2';
        case 1: return 'lg:col-span-2 lg:row-span-1';
        case 2: return 'lg:col-span-1 lg:row-span-1';
        case 3: return 'lg:col-span-1 lg:row-span-1';
      }
    }
    if (total === 3) {
      switch (index) {
        case 0: return 'lg:col-span-2 lg:row-span-2';
        case 1: return 'lg:col-span-2 lg:row-span-1';
        case 2: return 'lg:col-span-2 lg:row-span-1';
      }
    }
    const p = index % 6;
    const map = ['lg:col-span-2','lg:col-span-1','lg:row-span-2 lg:col-span-1','lg:col-span-2','lg:col-span-1','lg:col-span-4 h-[250px]'];
    return map[p] ?? '';
  }

  function isLarge(cls) {
    return cls.includes('row-span-2') || cls.includes('col-span-4');
  }
</script>

<section class="py-20 bg-white border-y border-stone-200/30">
  <div class="max-w-7xl mx-auto px-4">
    <div class="mb-12">
      {#if subtitle}
        <span class="text-brand font-bold tracking-widest uppercase text-xs mb-3 block">{subtitle}</span>
      {/if}
      <h2 class="text-3xl md:text-5xl font-heading font-black text-heading tracking-tighter uppercase">
        {@html title}
      </h2>
    </div>

    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-4 auto-rows-[240px] grid-flow-dense">
      {#each categories as cat, i}
        {@const cls = spanClass(i, categories.length)}
        <div class="relative group overflow-hidden rounded-[2.5rem] border border-stone-200/50 shadow-sm hover:shadow-2xl transition-all duration-700 {cls}">
          {#if cat.image}
            <img
              src={cat.image}
              alt={cat.name}
              class="absolute inset-0 w-full h-full object-cover transition-transform duration-1000 group-hover:scale-110"
            />
          {:else}
            <div class="absolute inset-0 bg-stone-200"></div>
          {/if}

          <!-- Gradient overlay -->
          <div class="absolute inset-0 bg-gradient-to-t from-black/80 via-black/20 to-transparent opacity-70 group-hover:opacity-60 transition-opacity duration-500"></div>

          <div class="absolute bottom-8 left-8 z-10 transition-transform duration-500 group-hover:-translate-y-2">
            <h3 class="text-white {isLarge(cls) ? 'text-3xl' : 'text-2xl'} font-black uppercase leading-tight drop-shadow-xl tracking-tight">
              {cat.name}
            </h3>
            <div class="w-8 h-1 bg-brand rounded-full mt-2 transform origin-left scale-x-0 group-hover:scale-x-100 transition-transform duration-500"></div>
          </div>

          <a href={cat.url ?? '/productos'} class="absolute inset-0 z-20" aria-label="Ver categoría {cat.name}"></a>

          <!-- Shine effect -->
          <div class="absolute inset-0 opacity-0 group-hover:opacity-10 transition-opacity duration-1000 pointer-events-none bg-gradient-to-tr from-transparent via-white to-transparent -translate-x-full group-hover:translate-x-full transform"></div>
        </div>
      {/each}
    </div>
  </div>
</section>
