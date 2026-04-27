<svelte:head>
  <title>Fianzas — La Fontaine Corporativo</title>
  <meta name="description" content="Servicios de afianzamiento profesional. Fianzas de cumplimiento, fidelidad, anticipo y administración. La Fontaine Corporativo, Toluca." />
</svelte:head>

<section class="relative min-h-[70vh] flex items-center overflow-hidden">
  <div class="absolute inset-0 animate-slow-zoom" style="background-image: url('/images/fianzas-bg.png'); background-size: cover; background-position: center; opacity: 0.3;"></div>
  <div class="absolute inset-0" style="background: linear-gradient(120deg, rgba(9,17,28,0.98) 0%, rgba(15,28,46,0.85) 100%);"></div>
  <div class="absolute left-0 top-1/4 bottom-1/4 w-[3px] hidden lg:block" style="background: linear-gradient(180deg, transparent, var(--cyan), transparent);"></div>
  <div class="relative z-10 max-w-5xl mx-auto px-4 md:px-8 py-24 w-full animate-fade-in-up">
    <span class="section-badge mb-8">Fianzas</span>
    <h1 class="font-heading text-5xl md:text-7xl font-bold text-white leading-tight mt-6" style="letter-spacing:-0.02em;">
      Fianzas y <span class="gradient-text">Garantías</span>
    </h1>
    <p class="text-lg mt-8 max-w-2xl leading-relaxed" style="color: rgba(232,237,242,0.75);">
      Protegemos tus contratos y compromisos comerciales con servicios de afianzamiento profesional y confiable.
    </p>
  </div>
</section>

<section class="py-24">
  <div class="max-w-6xl mx-auto px-4 md:px-8">
    <div class="grid grid-cols-1 md:grid-cols-2 gap-6 mb-16">
      {#each [
        {
          title: 'Fianza de Cumplimiento',
          desc: 'Garantiza que el contratista o proveedor cumplirá con las obligaciones pactadas en tiempo y forma. Aplicable a obras, suministros y servicios.',
          icon: '<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z"/>',
        },
        {
          title: 'Fianza de Fidelidad',
          desc: 'Protege a las empresas ante pérdidas económicas causadas por actos deshonestos de sus empleados, como robo, fraude o malversación.',
          icon: '<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z"/>',
        },
        {
          title: 'Fianza de Anticipo',
          desc: 'Respalda la correcta aplicación de los anticipos entregados al proveedor o contratista antes de que se realicen los trabajos o entregas.',
          icon: '<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8c-1.657 0-3 .895-3 2s1.343 2 3 2 3 .895 3 2-1.343 2-3 2m0-8c1.11 0 2.08.402 2.599 1M12 8V7m0 1v8m0 0v1m0-1c-1.11 0-2.08-.402-2.599-1M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/>',
        },
        {
          title: 'Fianza de Administración',
          desc: 'Garantiza la correcta gestión y manejo de fondos por parte de quienes administran recursos de terceros, como síndicos, administradores y fideicomisarios.',
          icon: '<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z"/>',
        },
      ] as f}
        <div class="glass-card p-8 rounded-2xl hover:border-cyan-500/50 transition-all duration-300 group" style="border-color: rgba(0,174,239,0.15);">
          <div class="w-12 h-12 rounded-xl flex items-center justify-center mb-6" style="background: rgba(0,174,239,0.1);">
            <svg class="w-6 h-6" style="color:var(--cyan);" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              {@html f.icon}
            </svg>
          </div>
          <h3 class="font-heading font-bold text-white text-xl mb-3 group-hover:text-cyan-400 transition-colors">{f.title}</h3>
          <p class="text-sm leading-relaxed" style="color: var(--text-muted);">{f.desc}</p>
        </div>
      {/each}
    </div>

    <!-- CTA -->
    <div class="text-center">
      <a href="/contacto" class="btn-gold text-base">Solicitar una fianza</a>
    </div>
  </div>
</section>
