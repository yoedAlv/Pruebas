<svelte:head>
  <title>Portal de Distribuidores — Cream &amp; Roll</title>
  <meta name="description" content="Únete a la red B2B de Cream & Roll. Lleva repostería premium a tu región con altos márgenes y soporte comercial." />
</svelte:head>

<div class="min-h-screen bg-stone-50 pt-0 pb-24">

  <!-- HEADER -->
  <section class="relative bg-brand py-20 px-4 mb-12 overflow-hidden">
    <div class="absolute inset-0 z-0">
      <div class="absolute inset-0 bg-stone-900/50 mix-blend-multiply"></div>
      <img
        src="/images/cheesecakesChocolate.jpg"
        class="w-full h-full object-cover filter blur-[2px] mix-blend-overlay"
        alt="Distribución Cream & Roll"
      />
    </div>
    <div class="max-w-7xl mx-auto text-center relative z-10">
      <h1 class="text-4xl md:text-6xl font-heading font-bold text-white tracking-tight mb-6">
        Portal de Distribuidores
      </h1>
      <p class="text-xl text-white max-w-3xl mx-auto font-medium">
        Únete a la red B2B más rentable. Lleva Cream &amp; Roll a tu región y consolida tus ventas
        institucionales con nuestros beneficios exclusivos.
      </p>
    </div>
  </section>

  <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">

    <!-- PROPUESTA DE VALOR -->
    <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 items-center mb-20">

      <div>
        <h2 class="text-3xl font-heading font-bold text-brand mb-6">Un modelo diseñado para escalar</h2>
        <p class="text-stone-500 text-lg mb-6 leading-relaxed">
          Ser distribuidor Cream &amp; Roll no se trata sólo de revender postres. Te entregamos un modelo de
          negocio completo y estandarizado con altos márgenes de utilidad para proveer a cafeterías,
          restaurantes y comedores industriales en tu ciudad.
        </p>

        <ul class="space-y-4 mb-8">
          {#each [
            { title: 'Inventario Resguardado', desc: 'Productos ultracongelados con vida extendida hasta por 6 meses.' },
            { title: 'Márgenes Atractivos',   desc: 'Estructura de precios "Tier" que permite alta rentabilidad local.' },
            { title: 'Apoyo Comercial',        desc: 'Materiales POP, brochures y asesoría para prospectar cafeterías.' },
          ] as item}
            <li class="flex items-start">
              <span class="flex-shrink-0 w-6 h-6 rounded-full bg-red-50 text-brand flex items-center justify-center mr-3 mt-1">
                <svg class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
                </svg>
              </span>
              <div class="text-stone-800">
                <strong>{item.title}:</strong> {item.desc}
              </div>
            </li>
          {/each}
        </ul>
      </div>

      <!-- IMAGEN -->
      <div class="bg-white p-4 rounded-3xl shadow-xl border border-stone-200 transform rotate-2 hover:rotate-0 transition-transform duration-500">
        <img src="/images/cheesecakes Kiwi.webp" class="w-full h-auto rounded-2xl object-cover" alt="Distribuidores" />
      </div>
    </div>

    <!-- CTA PANEL -->
    <div class="bg-stone-900 rounded-3xl overflow-hidden shadow-2xl">
      <div class="grid grid-cols-1 lg:grid-cols-2">
        <div class="px-8 py-16 lg:p-16 flex flex-col justify-center text-center lg:text-left">
          <h2 class="text-3xl font-heading font-bold text-white mb-6">¿Estás listo para aplicar?</h2>
          <p class="text-stone-400 text-lg mb-8">
            Requerimos información básica de tu infraestructura actual (rutas, vehículos de enfriamiento o
            almacén) para asignarte a un gerente de zona comercial.
          </p>
          <div>
            <a
              href="/contacto"
              class="inline-flex items-center justify-center lg:justify-start px-8 py-4 bg-brand hover:bg-red-900 text-white rounded-xl font-bold text-lg transition-all hover:scale-105 active:scale-95 shadow-lg"
            >
              Llenar solicitud de distribución
            </a>
          </div>
        </div>

        <div class="hidden lg:flex items-center justify-center p-12 bg-stone-50">
          <div class="text-center">
            <div class="text-brand text-8xl font-heading font-black mb-4">B2B</div>
            <p class="text-stone-500 font-medium">Programa de Distribuidores</p>
            <p class="text-brand font-bold mt-2">Cream &amp; Roll México</p>
          </div>
        </div>
      </div>
    </div>

    <!-- STATS -->
    <div class="mt-20 grid grid-cols-1 md:grid-cols-3 gap-8 text-center">
      {#each [
        { value: '+50', label: 'Distribuidores activos' },
        { value: '6 meses', label: 'Vida útil del producto' },
        { value: '48h', label: 'Tiempo de surtido' },
      ] as stat}
        <div class="bg-white rounded-3xl p-10 shadow-sm border border-stone-100 hover:shadow-md transition-shadow">
          <span class="block text-5xl font-black text-brand mb-3">{stat.value}</span>
          <span class="text-stone-500 font-medium uppercase tracking-widest text-sm">{stat.label}</span>
        </div>
      {/each}
    </div>
  </div>
</div>
