<script>
  /** @type {{ product: { id?: number|string, name: string, description?: string, image?: string, category?: string } }} */
  let { product } = $props();
</script>

<article class="bg-white/50 backdrop-blur-xl rounded-3xl border border-white/60 shadow-[0_8px_30px_rgb(0,0,0,0.04)] hover:shadow-[0_8px_30px_rgb(0,0,0,0.12)] hover:-translate-y-2 transition-all duration-300 flex flex-col group overflow-hidden">
  <a href="/contacto" class="flex flex-col flex-1">

    <!-- IMAGE CONTAINER -->
    <div class="relative w-full aspect-square overflow-hidden bg-stone-100">
      <img
        src={product.image ?? '/images/cheesecakesChocolate.jpg'}
        alt={product.name}
        class="w-full h-full object-cover group-hover:scale-110 transition-transform duration-700 ease-in-out"
      />
      <!-- Subtle Overlay -->
      <div class="absolute inset-0 bg-black/5 group-hover:bg-transparent transition-colors duration-500"></div>
    </div>

    <!-- BODY -->
    <div class="p-6 flex flex-col flex-1 bg-white/20">
      {#if product.category}
        <span class="text-xs font-semibold uppercase tracking-wider text-brand mb-2 drop-shadow-sm">
          {product.category}
        </span>
      {/if}

      <h3 class="text-lg font-bold text-stone-900 mb-2 line-clamp-2">{product.name}</h3>

      {#if product.description}
        <p class="text-stone-500/80 text-sm line-clamp-2 mb-4 flex-1">{product.description}</p>
      {:else}
        <p class="text-stone-500/80 text-sm mb-4 flex-1">Excelente opción para tu menú institucional.</p>
      {/if}

      <!-- CTA -->
      <div class="mt-auto pt-4 border-t border-stone-200/50 flex items-center justify-between">
        <span class="text-sm font-bold text-stone-900">Detalles &rsaquo;</span>
        <span class="w-8 h-8 rounded-full bg-brand text-white flex items-center justify-center shadow-lg shadow-red-800/30 group-hover:bg-red-900 transition-colors">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4v16m8-8H4"/>
          </svg>
        </span>
      </div>
    </div>
  </a>
</article>
