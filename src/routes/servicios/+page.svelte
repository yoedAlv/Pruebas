<svelte:head>
  <title>Servicios Jurídicos — La Fontaine Corporativo</title>
  <meta name="description" content="Servicios jurídicos especializados en gestión de créditos hipotecarios, fianzas, asesoría empresarial y derecho inmobiliario. La Fontaine Corporativo, Toluca." />
</svelte:head>

<!-- HERO -->
<section class="relative min-h-[70vh] flex items-center overflow-hidden">
  <div class="absolute inset-0 animate-slow-zoom" style="background-image: url('/images/servicios-bg.png'); background-size: cover; background-position: center; opacity: 0.3;"></div>
  <div class="absolute inset-0" style="background: linear-gradient(120deg, rgba(9,17,28,0.98) 0%, rgba(15,28,46,0.85) 100%);"></div>
  <div class="absolute left-0 top-1/4 bottom-1/4 w-[3px] hidden lg:block" style="background: linear-gradient(180deg, transparent, var(--cyan), transparent);"></div>

  <div class="relative z-10 max-w-5xl mx-auto px-4 md:px-8 py-24 w-full animate-fade-in-up">
    <span class="section-badge mb-8">Servicios</span>
    <h1 class="font-heading text-5xl md:text-7xl font-bold text-white leading-tight mt-6" style="letter-spacing:-0.02em;">
      Servicios <span class="gradient-text">Jurídicos</span>
    </h1>
    <p class="text-lg mt-8 max-w-2xl leading-relaxed" style="color: rgba(232,237,242,0.75);">
      Soluciones integrales para proteger tus intereses, gestionar tu crédito y blindar tus contratos.
    </p>
  </div>
</section>

<!-- SERVICIOS GRID -->
<section class="py-24">
  <div class="max-w-6xl mx-auto px-4 md:px-8">
    <div class="space-y-8">

      {#each [
        {
          number: '01',
          title: 'Gestión y Asesoría de Créditos',
          description: 'Accede al mejor crédito hipotecario, bancario o institucional del mercado. Comparamos 14 instituciones financieras para encontrar la mejor opción para tu perfil. Pre-autorizaciones en 24 horas.',
          tags: ['Hipotecario', 'Bancario', 'Infonavit', 'PyME', 'Cofinavit'],
          href: '/creditos',
          cta: 'Ver productos de crédito',
        },
        {
          number: '02',
          title: 'Fianzas y Garantías',
          description: 'Protegemos tus contratos comerciales y compromisos con servicios de afianzamiento profesional. Fianzas de fidelidad, cumplimiento, anticipo y administración.',
          tags: ['Cumplimiento', 'Fidelidad', 'Anticipo', 'Administración'],
          href: '/fianzas',
          cta: 'Más sobre fianzas',
        },
        {
          number: '03',
          title: 'Derecho Inmobiliario',
          description: 'Asesoría jurídica especializada en compraventa de inmuebles, elaboración de contratos, due diligence inmobiliario y regularización de propiedades.',
          tags: ['Compraventa', 'Contratos', 'Regularización'],
          href: '/contacto',
          cta: 'Consultar',
        },
        {
          number: '04',
          title: 'Asesoría Empresarial',
          description: 'Acompañamos a empresas y emprendedores en sus necesidades de financiamiento, constitución de sociedades y gestión de créditos productivos.',
          tags: ['PyME', 'Constitución', 'Financiamiento'],
          href: '/contacto',
          cta: 'Consultar',
        },
      ] as svc}
        <div
          class="glass-card p-8 md:p-10 rounded-2xl flex flex-col md:flex-row gap-8 hover:border-cyan-500/50 transition-all duration-300 group"
          style="border-color: rgba(0,174,239,0.15);"
        >
          <!-- Number -->
          <div class="shrink-0">
            <span class="font-heading font-bold text-6xl leading-none select-none" style="color: rgba(0,174,239,0.15);">
              {svc.number}
            </span>
          </div>
          <!-- Content -->
          <div class="flex-1">
            <h2 class="font-heading font-bold text-white text-2xl md:text-3xl mb-4 group-hover:text-cyan-400 transition-colors duration-300">
              {svc.title}
            </h2>
            <p class="text-sm leading-relaxed mb-6" style="color: var(--text-muted);">{svc.description}</p>
            <div class="flex flex-wrap gap-2 mb-6">
              {#each svc.tags as tag}
                <span class="text-xs px-3 py-1 rounded-full" style="background: rgba(0,174,239,0.08); color: var(--cyan); border: 1px solid rgba(0,174,239,0.18);">
                  {tag}
                </span>
              {/each}
            </div>
            <a href={svc.href} class="inline-flex items-center gap-2 text-sm font-semibold" style="color: var(--cyan);">
              {svc.cta}
              <svg class="w-4 h-4 transition-transform group-hover:translate-x-1" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M14 5l7 7m0 0l-7 7m7-7H3"/>
              </svg>
            </a>
          </div>
        </div>
      {/each}
    </div>
  </div>
</section>

<!-- CTA -->
<section class="py-20 text-center" style="border-top: 1px solid rgba(0,174,239,0.12);">
  <div class="max-w-2xl mx-auto px-4">
    <h2 class="font-heading text-3xl md:text-4xl font-bold text-white mb-6">
      ¿Necesitas un servicio <span class="gradient-text">personalizado?</span>
    </h2>
    <p class="mb-10" style="color: var(--text-muted);">Contáctanos y cuéntanos tu caso. Encontraremos la solución jurídica adecuada para ti.</p>
    <a href="/contacto" class="btn-gold text-base">Agenda una consulta gratuita</a>
  </div>
</section>
