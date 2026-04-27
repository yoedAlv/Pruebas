<script>
  const galleryItems = [
    { image: '/images/cheesecakesChocolate.jpg', title: 'Buffet Corporativo',   desc: 'Presentación ideal para alto volumen.' },
    { image: '/images/Bellinis.jpg',             title: 'Pastel Firma',         desc: 'Emplatado premium para restaurantes.' },
    { image: '/images/cheesecakes Kiwi.webp',    title: 'Pasteles de Vitrina',  desc: 'Atracción visual inmediata en cafeterías.' },
    { image: '/images/PasteldeBtabel.jpg',       title: 'Mesas de Postre',      desc: 'Detalles para eventos sociales.' },
    { image: '/images/MiniBlackberryLavenderCheesecakes.jpg', title: 'Porciones Gourmet', desc: 'Formato individual para máxima rentabilidad.' },
    { image: '/images/cheesecakeBanana.webp',    title: 'Sabores de Temporada', desc: 'Rotación de catálogo con ingredientes frescos.' },
  ];
</script>

<svelte:head>
  <title>Galería de Ideas — Cream &amp; Roll</title>
  <meta name="description" content="Inspiración visual de cómo los productos Cream & Roll transforman eventos y vitrinas comerciales." />
</svelte:head>

<div class="min-h-screen bg-stone-50 pb-24">

  <!-- HEADER -->
  <section class="bg-stone-900 py-16 px-4 mb-12">
    <div class="max-w-7xl mx-auto text-center">
      <h1 class="text-4xl md:text-5xl font-heading font-bold text-white tracking-tight mb-4">
        Galería de Ideas
      </h1>
      <p class="text-lg text-stone-400 max-w-2xl mx-auto">
        Inspiración visual de cómo nuestros productos transforman eventos y vitrinas comerciales.
      </p>
    </div>
  </section>

  <!-- GRID -->
  <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
    <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-6">
      {#each galleryItems as item}
        <div class="group relative aspect-square bg-white rounded-2xl overflow-hidden shadow-sm hover:shadow-xl transition-shadow border border-stone-200 cursor-pointer">
          <img
            src={item.image}
            alt={item.title}
            class="w-full h-full object-cover brightness-90 group-hover:brightness-100 group-hover:scale-110 transition-all duration-700"
          />
          <div class="absolute inset-x-0 bottom-0 bg-gradient-to-t from-stone-900/90 to-transparent p-6 opacity-0 group-hover:opacity-100 transition-opacity duration-300">
            <h3 class="text-white font-bold text-lg">{item.title}</h3>
            <p class="text-stone-300 text-sm mt-1">{item.desc}</p>
          </div>
        </div>
      {/each}
    </div>

    <!-- CTA -->
    <div class="mt-16 text-center">
      <h2 class="text-2xl font-heading font-bold text-stone-800 mb-6">¿Imaginas esto en tu negocio?</h2>
      <a
        href="/contacto"
        class="inline-block px-8 py-3.5 bg-brand hover:bg-red-900 text-white rounded-xl font-semibold text-lg transition-all shadow-lg hover:scale-105 active:scale-95"
      >
        Quiero una cotización
      </a>
    </div>
  </div>
</div>
