<svelte:head>
  <title>Soporte — Cream &amp; Roll</title>
  <meta name="description" content="Canales de atención al cliente de Cream & Roll. Llámanos, escríbenos o consulta las preguntas frecuentes." />
</svelte:head>

<div class="max-w-7xl mx-auto px-4 py-16 space-y-20">

  <!-- HERO -->
  <section class="text-center space-y-4">
    <h1 class="text-3xl md:text-4xl font-heading font-bold text-brand">
      Soporte y Atención
    </h1>
    <p class="text-stone-500 max-w-2xl mx-auto">
      ¿Necesitas ayuda? Nuestro equipo está disponible para resolver tus dudas sobre pedidos, distribución o catálogo.
    </p>
  </section>

  <!-- CANALES -->
  <section class="space-y-10">
    <h2 class="text-center text-2xl font-heading font-semibold text-brand">
      ¿Cómo podemos asistirte?
    </h2>

    <div class="grid grid-cols-1 md:grid-cols-3 gap-8">

      <!-- LLÁMANOS -->
      <article class="bg-white rounded-3xl shadow-sm p-8 text-center space-y-4 hover:shadow-lg transition-shadow border border-stone-100">
        <div class="w-14 h-14 bg-red-50 rounded-2xl flex items-center justify-center mx-auto">
          <svg class="w-7 h-7 text-brand" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/>
          </svg>
        </div>
        <h3 class="font-heading font-semibold text-xl text-brand">Llámanos</h3>
        <p class="text-stone-500 text-sm">
          Centro de atención disponible de lunes a viernes de 9 AM a 6 PM.
        </p>
        <a href="tel:+527228220821" class="block text-sm font-bold text-stone-800 hover:text-brand transition-colors">
          +52 (722) 822 0821
        </a>
      </article>

      <!-- CORREO -->
      <article class="bg-white rounded-3xl shadow-sm p-8 text-center space-y-4 hover:shadow-lg transition-shadow border border-stone-100">
        <div class="w-14 h-14 bg-red-50 rounded-2xl flex items-center justify-center mx-auto">
          <svg class="w-7 h-7 text-brand" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"/>
          </svg>
        </div>
        <h3 class="font-heading font-semibold text-xl text-brand">Correo Electrónico</h3>
        <p class="text-stone-500 text-sm">Escríbenos y responderemos a la brevedad.</p>
        <a href="mailto:ventas@creamandroll.com.mx" class="block text-sm font-bold text-stone-800 hover:text-brand transition-colors">
          ventas@creamandroll.com.mx
        </a>
      </article>

      <!-- OTRAS OPCIONES -->
      <article class="bg-white rounded-3xl shadow-sm p-8 text-center space-y-4 hover:shadow-lg transition-shadow border border-stone-100">
        <div class="w-14 h-14 bg-red-50 rounded-2xl flex items-center justify-center mx-auto">
          <svg class="w-7 h-7 text-brand" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 12h.01M12 12h.01M16 12h.01M21 12c0 4.418-4.03 8-9 8a9.863 9.863 0 01-4.255-.949L3 20l1.395-3.72C3.512 15.042 3 13.574 3 12c0-4.418 4.03-8 9-8s9 3.582 9 8z"/>
          </svg>
        </div>
        <h3 class="font-heading font-semibold text-xl text-brand">Otras Opciones</h3>
        <p class="text-stone-500 text-sm">
          Consulta nuestras preguntas frecuentes o contáctanos por WhatsApp.
        </p>
        <div class="flex flex-col gap-3 pt-2">
          <a
            href="/contacto"
            class="inline-flex justify-center items-center px-4 py-2 rounded-lg bg-brand text-white text-sm font-bold hover:bg-red-900 transition"
          >
            Ir a Contacto
          </a>
          <a
            href="https://wa.me/5217228220821"
            target="_blank"
            rel="noopener noreferrer"
            class="inline-flex justify-center items-center px-4 py-2 rounded-lg border border-brand text-brand text-sm font-bold hover:bg-red-50 transition"
          >
            WhatsApp
          </a>
        </div>
      </article>
    </div>
  </section>

  <!-- FAQ PREVIEW -->
  <section class="bg-white rounded-3xl p-10 shadow-sm border border-stone-100">
    <h2 class="text-2xl font-heading font-bold text-stone-900 mb-8">Preguntas Frecuentes</h2>
    <div class="space-y-6">
      {#each [
        { q: '¿Cuál es el pedido mínimo?',           a: 'Para distribuidores el mínimo es de $3,000 MXN por pedido. Para compras menores contáctanos.' },
        { q: '¿Cómo se manejan los tiempos de entrega?', a: 'El tiempo estándar es de 48 horas. Contamos con rutas de distribución en CDMX y área metropolitana.' },
        { q: '¿Los productos requieren cadena de frío?', a: 'Sí, todos nuestros productos se entregan y deben almacenarse en congelación a -18°C.' },
      ] as faq}
        <details class="group border-b border-stone-100 pb-6">
          <summary class="flex justify-between items-center cursor-pointer list-none font-bold text-stone-800 hover:text-brand transition-colors">
            {faq.q}
            <svg class="w-5 h-5 shrink-0 transition-transform group-open:rotate-180" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"/>
            </svg>
          </summary>
          <p class="mt-4 text-stone-500 leading-relaxed">{faq.a}</p>
        </details>
      {/each}
    </div>
  </section>
</div>
