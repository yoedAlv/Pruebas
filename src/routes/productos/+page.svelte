<script>
  import ProductCard from '$lib/components/ui/ProductCard.svelte';

  const allProducts = [
    { id: 1,  name: 'Cheesecake de Chocolate',  description: 'Base de galleta, relleno cremoso con chocolate belga de primera calidad.',          image: '/images/cheesecakesChocolate.jpg', category: 'Cheesecakes'       },
    { id: 2,  name: 'Bellini Clásico',           description: 'Pastel en capas con crema ligera y frutos rojos frescos.',                          image: '/images/Bellinis.jpg',             category: 'Bellinis'          },
    { id: 3,  name: 'Cheesecake de Kiwi',        description: 'Sabor tropical con base crujiente y topping de kiwi natural.',                      image: '/images/cheesecakes Kiwi.webp',    category: 'Cheesecakes'       },
    { id: 4,  name: 'Cheesecake Banana',         description: 'Delicioso mix de plátano y queso crema premium artesanal.',                         image: '/images/cheesecakeBanana.webp',    category: 'Cheesecakes'       },
    { id: 5,  name: 'Pastel de Betabel',         description: 'Pastel húmedo con betabel natural, cobertura de queso crema y nuez caramelizada.',   image: '/images/PasteldeBtabel.jpg',       category: 'Pasteles'          },
    { id: 6,  name: 'Mini Blackberry Cheesecake',description: 'Formato individual ideal para vitrinas, con mora azul y lavanda.',                   image: '/images/MiniBlackberryLavenderCheesecakes.jpg', category: 'Cheesecakes' },
    { id: 7,  name: 'Pastel de Chocolate',       description: 'Pastel húmedo de chocolate intenso, perfecto para menús de restaurante.',           image: '/images/2pastel.jpg',              category: 'Pasteles'          },
    { id: 8,  name: 'Rebanada Gourmet',          description: 'Porciones individuales listas para vitrina, alta rentabilidad.',                    image: '/images/revanada.jpg',             category: 'Pasteles'          },
  ];

  const categories = ['Todos', 'Cheesecakes', 'Bellinis', 'Pasteles', 'Appetizers'];
  let activeFilter = $state('Todos');

  let filtered = $derived(
    activeFilter === 'Todos'
      ? allProducts
      : allProducts.filter(p => p.category === activeFilter)
  );
</script>

<svelte:head>
  <title>Catálogo de Productos — Cream &amp; Roll</title>
  <meta name="description" content="Explora el catálogo completo de Cream & Roll: cheesecakes, pasteles, bellinis y más para tu negocio." />
</svelte:head>

<div class="relative min-h-screen bg-stone-50 pb-24 overflow-hidden">
  <!-- Blobs decorativos -->
  <div class="fixed top-1/4 -left-40 w-96 h-96 bg-stone-300 rounded-full mix-blend-multiply filter blur-3xl opacity-20 pointer-events-none z-0"></div>
  <div class="fixed bottom-1/4 -right-20 w-80 h-80 bg-red-300 rounded-full mix-blend-multiply filter blur-3xl opacity-20 pointer-events-none z-0"></div>

  <!-- HEADER -->
  <section class="relative bg-stone-900 py-16 px-4 mb-12 z-10">
    <div class="max-w-7xl mx-auto text-center">
      <h1 class="text-4xl md:text-5xl font-heading font-bold text-white tracking-tight mb-4">
        Catálogo de Productos
      </h1>
      <p class="text-lg text-stone-400 max-w-2xl mx-auto">
        Encuentra la solución perfecta para tu negocio. Calidad y rentabilidad comprobada.
      </p>
    </div>
  </section>

  <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">

    <!-- FILTROS -->
    <div class="flex flex-wrap items-center justify-center gap-3 mb-12">
      {#each categories as cat}
        <button
          onclick={() => activeFilter = cat}
          class="px-6 py-2.5 rounded-full font-medium transition-all duration-200 {activeFilter === cat
            ? 'bg-brand text-white shadow-sm'
            : 'bg-white border border-stone-200 text-stone-800 hover:border-brand hover:text-brand'}"
        >
          {cat}
        </button>
      {/each}
    </div>

    <!-- GRID -->
    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-8">
      {#each filtered as product (product.id)}
        <ProductCard {product} />
      {/each}

      {#if filtered.length === 0}
        <div class="col-span-full py-20 text-center">
          <div class="w-24 h-24 bg-stone-100 rounded-full flex items-center justify-center mx-auto mb-6 text-stone-300">
            <svg class="w-12 h-12" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M20 13V6a2 2 0 00-2-2H6a2 2 0 00-2 2v7m16 0v5a2 2 0 01-2 2H6a2 2 0 01-2-2v-5m16 0h-2.586a1 1 0 00-.707.293l-2.414 2.414a1 1 0 01-.707.293h-3.172a1 1 0 01-.707-.293l-2.414-2.414A1 1 0 006.586 13H4"/>
            </svg>
          </div>
          <h3 class="text-xl font-bold text-stone-800 mb-2">Sin productos disponibles</h3>
          <p class="text-stone-400">Estamos actualizando nuestro catálogo virtual.</p>
        </div>
      {/if}
    </div>

    <!-- CTA -->
    <div class="text-center mt-16">
      <p class="text-stone-500 mb-6 text-lg">¿Buscas un pedido personalizado o en volumen?</p>
      <a
        href="/contacto"
        class="inline-flex items-center gap-2 bg-brand hover:bg-red-900 text-white px-10 py-4 rounded-full font-bold shadow-lg transition-all hover:scale-105 active:scale-95"
      >
        Solicitar cotización
        <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M14 5l7 7m0 0l-7 7m7-7H3"/>
        </svg>
      </a>
    </div>
  </div>
</div>
