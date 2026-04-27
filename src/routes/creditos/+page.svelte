<script>
  import ProcessTimeline from '$lib/components/ui/ProcessTimeline.svelte';
  import BankGrid from '$lib/components/ui/BankGrid.svelte';

  const productos = [
    {
      cat: 'Adquisición de Inmuebles',
      items: [
        { name: 'Compra de Vivienda', desc: 'Financiamiento para la adquisición de casa habitación con las mejores tasas del mercado.' },
        { name: 'Compra de Terreno', desc: 'Crédito para adquirir terreno urbano o rural con o sin construcción.' },
        { name: 'Terreno + Construcción', desc: 'Un solo crédito que cubre la compra del terreno y la edificación de tu proyecto.' },
        { name: 'Crédito Preventa', desc: 'Obtén financiamiento en etapa de preventa con condiciones preferenciales.' },
      ]
    },
    {
      cat: 'Reestructura y Liquidez',
      items: [
        { name: 'Mejora de Hipoteca', desc: 'Subrogamos tu crédito actual a mejores condiciones: menor tasa, menor mensualidad.' },
        { name: 'Pago de Pasivos', desc: 'Consolida tus deudas y liquida obligaciones con un crédito respaldado en inmueble.' },
        { name: 'Liquidez', desc: 'Obtén efectivo respaldando tu patrimonio inmobiliario ya pagado.' },
        { name: 'Construcción y Remodelación', desc: 'Financia ampliaciones, acabados o construcción desde cero.' },
      ]
    },
    {
      cat: 'Créditos Institucionales',
      items: [
        { name: 'Crédito Infonavit Total', desc: 'Combinamos tu saldo Infonavit con financiamiento bancario para maximizar tu poder de compra.' },
        { name: 'Cofinavit', desc: 'Esquema que complementa crédito bancario con ahorro Infonavit sin tocarlo.' },
        { name: 'FOVISSSTE', desc: 'Gestión especializada para trabajadores al servicio del Estado.' },
        { name: 'Crédito PyME', desc: 'Financiamiento para micro y pequeñas empresas con aval inmobiliario.' },
      ]
    },
  ];

  const faqs = [
    {
      q: '¿Cuánto cuesta la asesoría inicial?',
      a: 'La consulta inicial es completamente gratuita y sin compromiso. Solo cobramos comisión de éxito una vez que tu crédito está autorizado.',
    },
    {
      q: '¿Qué necesito para iniciar el trámite?',
      a: 'Para empezar necesitamos: identificación oficial, CURP, comprobante de ingresos (estados de cuenta o declaración fiscal), y datos del inmueble de interés. Te guiamos en cada documento.',
    },
    {
      q: '¿Trabajan con personas con historial crediticio complicado?',
      a: 'Sí. Analizamos cada caso individualmente y buscamos la institución más adecuada a tu perfil. Incluso en casos con historial en Buró de Crédito existen alternativas.',
    },
    {
      q: '¿Puedo tramitar un crédito siendo trabajador independiente?',
      a: 'Absolutamente. Tenemos amplia experiencia con profesionistas independientes, empresarios y personas con ingresos mixtos. El proceso puede tomar hasta 6 días hábiles para la autorización.',
    },
    {
      q: '¿Trabajan solo en Toluca o a nivel nacional?',
      a: 'Nuestro despacho está en Toluca, pero gestionamos créditos en todo el Estado de México y trabajamos de forma remota con clientes en otras ciudades de la República.',
    },
    {
      q: '¿Cuál es la diferencia entre trabajar con ustedes vs. ir directamente al banco?',
      a: 'Nosotros cotizamos tu perfil con múltiples bancos simultáneamente, negociamos la tasa y condiciones a tu favor, y manejamos toda la documentación. Ahorra tiempo, dinero y estrés.',
    },
  ];

  let openFaq = $state(null);

  function toggleFaq(i) {
    openFaq = openFaq === i ? null : i;
  }
</script>

<svelte:head>
  <title>Asesoría y Gestión de Créditos — La Fontaine Corporativo</title>
  <meta name="description" content="Gestión profesional de créditos hipotecarios, bancarios y empresariales en Toluca. Pre-autorización en 24 horas. 14 bancos aliados. La Fontaine Corporativo." />
  <meta name="keywords" content="crédito hipotecario Toluca, gestión de créditos, crédito Infonavit, crédito empresa, despacho jurídico" />
</svelte:head>

<!-- HERO -->
<section
  class="relative min-h-[70vh] flex items-center overflow-hidden"
>
  <div
    class="absolute inset-0 animate-slow-zoom"
    style="background-image: url('/images/creditos-bg.png'); background-size: cover; background-position: center; opacity: 0.3;"
  ></div>
  <div
    class="absolute inset-0"
    style="background: linear-gradient(120deg, rgba(9,17,28,0.97) 0%, rgba(15,28,46,0.75) 100%);"
  ></div>
  <!-- Left accent -->
  <div class="absolute left-0 top-1/4 bottom-1/4 w-[3px] hidden lg:block" style="background: linear-gradient(180deg, transparent, var(--cyan), transparent);"></div>

  <div class="relative z-10 max-w-5xl mx-auto px-4 md:px-8 w-full py-24">
    <div class="animate-fade-in-up">
      <span class="section-badge mb-8">Gestión de Créditos</span>
      <h1
        class="font-heading text-5xl md:text-7xl font-bold text-white leading-tight mt-6"
        style="letter-spacing: -0.02em;"
      >
        Asesoría y Gestión<br />
        <span class="gradient-text">de Créditos</span>
      </h1>
      <p class="text-lg md:text-xl mt-8 max-w-2xl leading-relaxed" style="color: rgba(232,237,242,0.75);">
        Accede al mejor crédito del mercado con el respaldo de un despacho jurídico experto.
        Comparamos todas las opciones bancarias para darte la mejor solución.
      </p>
      <div class="flex flex-wrap gap-4 mt-10">
        <a href="/contacto" class="btn-gold text-base">
          Solicitar Asesoría Gratuita
          <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M14 5l7 7m0 0l-7 7m7-7H3"/>
          </svg>
        </a>
        <a href="#productos" class="btn-outline-gold text-base">Ver Productos</a>
      </div>
    </div>
  </div>
</section>

<!-- PRODUCTOS CREDITICIOS -->
<section id="productos" class="py-24 relative">
  <div class="max-w-7xl mx-auto px-4 md:px-8">
    <div class="text-center mb-16">
      <span class="section-badge mb-6">Productos</span>
      <h2 class="font-heading text-3xl md:text-5xl font-bold text-white mt-4 mb-4">
        Todos los créditos <span class="gradient-text">que necesitas</span>
      </h2>
      <p class="max-w-xl mx-auto" style="color: var(--text-muted);">
        Contamos con acceso a una amplia gama de productos crediticios adaptados a tu situación.
      </p>
    </div>

    <div class="space-y-14">
      {#each productos as cat}
        <div>
          <!-- Category header -->
          <div class="flex items-center gap-4 mb-8">
            <span class="text-sm font-bold uppercase tracking-widest" style="color: var(--cyan);">{cat.cat}</span>
            <div class="flex-1 h-[1px]" style="background: rgba(0,174,239,0.18);"></div>
          </div>
          <!-- Products grid -->
          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-5">
            {#each cat.items as item}
              <div
                class="glass-card p-6 rounded-xl hover:border-cyan-500/50 transition-all duration-300 hover:translate-y-[-4px]"
                style="border-color: rgba(0,174,239,0.15);"
              >
                <div class="w-8 h-8 rounded-lg mb-4 flex items-center justify-center" style="background: rgba(0,174,239,0.1);">
                  <svg class="w-4 h-4" style="color: var(--cyan);" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
                  </svg>
                </div>
                <h3 class="font-heading font-bold text-white text-base mb-2">{item.name}</h3>
                <p class="text-xs leading-relaxed" style="color: var(--text-muted);">{item.desc}</p>
              </div>
            {/each}
          </div>
        </div>
      {/each}
    </div>
  </div>
</section>

<!-- PROCESO -->
<ProcessTimeline />

<!-- BANCOS -->
<BankGrid />

<!-- FAQ -->
<section id="faq" class="py-24 relative">
  <div class="max-w-3xl mx-auto px-4 md:px-8">
    <div class="text-center mb-16">
      <span class="section-badge mb-6">FAQ</span>
      <h2 class="font-heading text-3xl md:text-5xl font-bold text-white mt-4">
        Preguntas <span class="gradient-text">frecuentes</span>
      </h2>
    </div>

    <div class="space-y-3">
      {#each faqs as faq, i}
        <div
          class="rounded-xl overflow-hidden transition-all duration-300"
          style="border: 1px solid {openFaq === i ? 'rgba(0,174,239,0.4)' : 'rgba(0,174,239,0.12)'};
                 background: {openFaq === i ? 'rgba(201,168,76,0.04)' : 'rgba(27,40,56,0.4)'};"
        >
          <button
            class="w-full flex items-center justify-between px-6 py-5 text-left gap-4"
            onclick={() => toggleFaq(i)}
          >
            <span class="font-semibold text-white text-sm md:text-base leading-snug">{faq.q}</span>
            <svg
              class="w-5 h-5 shrink-0 transition-transform duration-300 {openFaq === i ? 'rotate-45' : ''}"
              style="color: var(--cyan);"
              fill="none" stroke="currentColor" viewBox="0 0 24 24"
            >
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4v16m8-8H4"/>
            </svg>
          </button>
          {#if openFaq === i}
            <div class="px-6 pb-6 text-sm leading-relaxed" style="color: var(--text-muted);">
              {faq.a}
            </div>
          {/if}
        </div>
      {/each}
    </div>

    <!-- Bottom CTA -->
    <div class="mt-16 text-center">
      <p class="mb-6" style="color: var(--text-muted);">¿No encuentras lo que buscas? Contáctanos directamente.</p>
      <a href="/contacto" class="btn-gold">Hablar con un especialista</a>
    </div>
  </div>
</section>
