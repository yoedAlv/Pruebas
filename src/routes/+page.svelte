<script>
  import StatCounter from '$lib/components/ui/StatCounter.svelte';
  import ServiceCard from '$lib/components/ui/ServiceCard.svelte';
  import BankGrid from '$lib/components/ui/BankGrid.svelte';
  import ProcessTimeline from '$lib/components/ui/ProcessTimeline.svelte';

  const services = [
    {
      icon: '<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"/>',
      title: 'Crédito Hipotecario',
      description: 'Te acompañamos en todo el proceso para adquirir tu vivienda, terreno o construcción con las mejores condiciones del mercado.',
      tags: ['Vivienda', 'Terreno', 'Construcción'],
      href: '/creditos',
    },
    {
      icon: '<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8c-1.657 0-3 .895-3 2s1.343 2 3 2 3 .895 3 2-1.343 2-3 2m0-8c1.11 0 2.08.402 2.599 1M12 8V7m0 1v8m0 0v1m0-1c-1.11 0-2.08-.402-2.599-1M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/>',
      title: 'Gestión y Reestructura',
      description: 'Mejoramos tu hipoteca existente, liquidamos pasivos y te ofrecemos opciones de liquidez con respaldo inmobiliario.',
      tags: ['Mejora Hipoteca', 'Pasivos', 'Liquidez'],
      href: '/creditos',
    },
    {
      icon: '<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 21V5a2 2 0 00-2-2H7a2 2 0 00-2 2v16m14 0h2m-2 0h-5m-9 0H3m2 0h5M9 7h1m-1 4h1m4-4h1m-1 4h1m-2 10v-5a1 1 0 011-1h2a1 1 0 011 1v5m-4 0h4"/>',
      title: 'Crédito Empresarial',
      description: 'Impulsamos tu empresa con financiamiento para PyMEs, proyectos inmobiliarios y créditos de preventa.',
      tags: ['PyME', 'Preventa', 'Cofinavit'],
      href: '/creditos',
    },
    {
      icon: '<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z"/>',
      title: 'Fianzas',
      description: 'Protegemos tus contratos y compromisos comerciales con servicios de afianzamiento profesional y personalizado.',
      tags: ['Contratos', 'Garantías'],
      href: '/fianzas',
    },
  ];

  const stats = [
    { value: 14,  suffix: '+', label: 'Bancos Aliados',     description: 'Las mejores instituciones financieras del país' },
    { value: 1,   suffix: ' día',  label: 'Pre-autorización', description: 'Respuesta en tiempo récord' },
    { value: 30,  suffix: '%+', label: 'Ahorro Promedio',   description: 'vs. gestión directa con el banco' },
    { value: 500, suffix: '+', label: 'Clientes Atendidos', description: 'Confianza construida caso a caso' },
  ];
</script>

<svelte:head>
  <title>La Fontaine Corporativo — Asesoría Jurídica y Gestión de Créditos</title>
  <meta name="description" content="Despacho jurídico especializado en gestión de créditos hipotecarios, bancarios y empresariales. Pre-autorizaciones en 24 horas. Toluca, Estado de México." />
  <meta name="keywords" content="asesoría jurídica, gestión de créditos, crédito hipotecario, fianzas, despacho de abogados, Toluca, Estado de México" />
  <meta name="robots" content="index, follow" />
  <meta property="og:title" content="La Fontaine Corporativo — Asesoría Jurídica y Gestión de Créditos" />
  <meta property="og:description" content="Gestión de créditos hipotecarios y bancarios. Pre-autorización en 1 día. 14 bancos aliados. Despacho experto en Toluca." />
  <meta property="og:type" content="website" />
  <meta property="og:url" content="https://www.lafontainecorporativo.com" />
  <meta property="og:image" content="/images/LogoLF.png" />
</svelte:head>

<!-- ══════════════════════════════════════════════ -->
<!-- HERO -->
<!-- ══════════════════════════════════════════════ -->
<section
  id="inicio"
  class="relative min-h-[92vh] flex items-center overflow-hidden"
>
  <!-- Cinematic bg image -->
  <div
    class="absolute inset-0 animate-slow-zoom"
    style="
      background-image: url('/images/hero-bg.png');
      background-size: cover;
      background-position: center;
      opacity: 0.25;
    "
  ></div>

  <!-- Gradient overlay -->
  <div
    class="absolute inset-0"
    style="background: linear-gradient(120deg, rgba(9,17,28,0.97) 0%, rgba(15,28,46,0.80) 60%, rgba(15,28,46,0.50) 100%);"
  ></div>

  <!-- Left accent line -->
  <div
    class="absolute left-0 top-[20%] bottom-[20%] w-[3px] hidden lg:block"
    style="background: linear-gradient(180deg, transparent, var(--cyan), transparent);"
  ></div>

  <div class="relative z-10 max-w-7xl mx-auto px-4 md:px-8 w-full py-20">
    <div class="max-w-3xl animate-fade-in-up">

      <!-- Eyebrow -->
      <span class="section-badge mb-8">Despacho Jurídico Especializado</span>

      <!-- H1 -->
      <h1
        class="font-heading text-5xl md:text-7xl lg:text-8xl font-bold text-white leading-[1.05] mt-6"
        style="letter-spacing: -0.02em;"
      >
        Tu crédito,<br />
        <span class="gradient-text">nuestra misión.</span>
      </h1>

      <!-- Subtitle -->
      <p class="text-lg md:text-xl mt-8 max-w-xl leading-relaxed" style="color: rgba(232,237,242,0.75);">
        Gestionamos créditos hipotecarios y bancarios con acceso a
        <strong class="text-white font-semibold">14 instituciones financieras</strong>.
        Pre-autorización en <strong class="text-white font-semibold">24 horas</strong>, escrituras en 30 días.
      </p>

      <!-- CTAs -->
      <div class="mt-12 flex flex-wrap gap-4">
        <a href="/creditos" class="btn-gold text-base">
          Solicitar Asesoría Gratuita
          <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M14 5l7 7m0 0l-7 7m7-7H3"/>
          </svg>
        </a>
        <a href="/nosotros" class="btn-outline-gold text-base">
          Conocer el Despacho
        </a>
      </div>

      <!-- Quick trust badges -->
      <div class="flex flex-wrap gap-6 mt-14">
        {#each [
          { icon: '⚡', text: 'Pre-autorización en 24h' },
          { icon: '🏦', text: '14 bancos aliados' },
          { icon: '✅', text: 'Sin costo de consulta' },
        ] as badge}
          <div class="flex items-center gap-2">
            <span class="text-base">{badge.icon}</span>
            <span class="text-sm font-semibold" style="color: var(--text-muted);">{badge.text}</span>
          </div>
        {/each}
      </div>
    </div>
  </div>

  <!-- Scroll indicator -->
  <div class="absolute bottom-8 left-1/2 -translate-x-1/2 flex flex-col items-center gap-2 opacity-40">
    <span class="text-xs uppercase tracking-widest text-white">Descubrir</span>
    <div class="w-[1px] h-10" style="background: linear-gradient(180deg, var(--cyan), transparent);"></div>
  </div>
</section>

<!-- ══════════════════════════════════════════════ -->
<!-- STATS -->
<!-- ══════════════════════════════════════════════ -->
<section
  class="py-16 relative"
  style="background: linear-gradient(180deg, rgba(11,20,32,0.9) 0%, rgba(27,40,56,0.5) 100%); border-top: 1px solid rgba(0,174,239,0.12); border-bottom: 1px solid rgba(0,174,239,0.12);"
>
  <div class="max-w-5xl mx-auto px-4 md:px-8">
    <div class="grid grid-cols-2 lg:grid-cols-4 gap-8 lg:gap-0 divide-y lg:divide-y-0 lg:divide-x" style="divide-color: rgba(0,174,239,0.12);">
      {#each stats as stat}
        <div class="py-6 lg:px-8 first:pl-0 last:pr-0">
          <StatCounter value={stat.value} suffix={stat.suffix} label={stat.label} description={stat.description} />
        </div>
      {/each}
    </div>
  </div>
</section>

<!-- ══════════════════════════════════════════════ -->
<!-- SERVICIOS -->
<!-- ══════════════════════════════════════════════ -->
<section id="servicios" class="py-24 relative">
  <div class="max-w-7xl mx-auto px-4 md:px-8">

    <div class="text-center mb-16">
      <span class="section-badge mb-6">Nuestros Servicios</span>
      <h2 class="font-heading text-3xl md:text-5xl font-bold text-white mt-4 mb-4">
        Soluciones jurídicas <span class="gradient-text">integrales</span>
      </h2>
      <p class="max-w-xl mx-auto" style="color: var(--text-muted);">
        Desde la primera asesoría hasta la firma de escrituras, te acompañamos en cada paso con transparencia y eficiencia comprobada.
      </p>
    </div>

    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
      {#each services as service}
        <ServiceCard
          icon={service.icon}
          title={service.title}
          description={service.description}
          tags={service.tags}
          href={service.href}
        />
      {/each}
    </div>
  </div>
</section>

<!-- ══════════════════════════════════════════════ -->
<!-- PROCESO -->
<!-- ══════════════════════════════════════════════ -->
<ProcessTimeline />

<!-- ══════════════════════════════════════════════ -->
<!-- ALIADOS BANCARIOS -->
<!-- ══════════════════════════════════════════════ -->
<BankGrid />



<!-- ══════════════════════════════════════════════ -->
<!-- CTA FINAL -->
<!-- ══════════════════════════════════════════════ -->
<section
  class="py-24 relative overflow-hidden"
  style="background: linear-gradient(135deg, rgba(0,174,239,0.06) 0%, rgba(15,28,46,0.2) 100%); border-top: 1px solid rgba(0,174,239,0.15);"
>
  <!-- Decorative circles -->
  <div
    class="absolute -right-32 -top-32 w-96 h-96 rounded-full opacity-10 pointer-events-none"
    style="background: radial-gradient(circle, var(--cyan) 0%, transparent 70%);"
  ></div>
  <div
    class="absolute -left-32 -bottom-32 w-96 h-96 rounded-full opacity-10 pointer-events-none"
    style="background: radial-gradient(circle, var(--cyan) 0%, transparent 70%);"
  ></div>

  <div class="relative z-10 max-w-3xl mx-auto px-4 md:px-8 text-center">
    <span class="section-badge mb-8">Agenda Tu Consulta</span>
    <h2 class="font-heading text-4xl md:text-6xl font-bold text-white mt-6 mb-6 leading-tight">
      ¿Listo para hacer<br /><span class="gradient-text">realidad tu crédito?</span>
    </h2>
    <p class="text-lg mb-12" style="color: var(--text-muted);">
      Habla con un especialista sin costo. Evaluamos tu caso y te decimos en qué tiempo podemos tener una autorización.
    </p>
    <div class="flex flex-col sm:flex-row gap-4 justify-center">
      <a href="/contacto" class="btn-gold text-base justify-center">
        Consulta Gratuita
        <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M14 5l7 7m0 0l-7 7m7-7H3"/>
        </svg>
      </a>
      <a
        href="https://wa.me/5217291620069?text=Hola%2C%20me%20gustar%C3%ADa%20una%20asesor%C3%ADa%20sobre%20gesti%C3%B3n%20de%20cr%C3%A9ditos."
        target="_blank"
        rel="noopener noreferrer"
        class="btn-outline-gold text-base justify-center"
      >
        <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
          <path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413Z"/>
        </svg>
        WhatsApp
      </a>
    </div>
  </div>
</section>
