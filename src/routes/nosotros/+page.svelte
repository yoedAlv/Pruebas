<svelte:head>
  <title>Quiénes Somos — La Fontaine Corporativo</title>
  <meta name="description" content="Conoce al equipo de La Fontaine Corporativo. Especialistas en gestión de créditos, fianzas y derecho inmobiliario en Toluca, Estado de México." />
</svelte:head>

<!-- HERO -->
<section class="relative min-h-[70vh] flex items-center overflow-hidden">
  <div class="absolute inset-0 animate-slow-zoom" style="background-image: url('/images/nosotros-bg.png'); background-size: cover; background-position: center; opacity: 0.3;"></div>
  <div class="absolute inset-0" style="background: linear-gradient(120deg, rgba(9,17,28,0.98) 0%, rgba(15,28,46,0.85) 100%);"></div>
  <div class="absolute left-0 top-1/4 bottom-1/4 w-[3px] hidden lg:block" style="background: linear-gradient(180deg, transparent, var(--cyan), transparent);"></div>

  <div class="relative z-10 max-w-5xl mx-auto px-4 md:px-8 py-24 w-full">
    <div class="animate-fade-in-up">
      <span class="section-badge mb-8">Nosotros</span>
      <h1 class="font-heading text-5xl md:text-7xl font-bold text-white leading-tight mt-6" style="letter-spacing:-0.02em;">
        El despacho que<br/><span class="gradient-text">trabaja por ti</span>
      </h1>
      <p class="text-lg mt-8 max-w-2xl leading-relaxed" style="color: rgba(232,237,242,0.75);">
        Desde 2010, La Fontaine Corporativo ha sido el aliado de familias, empresarios y profesionistas
        en la consecución de su patrimonio.
      </p>
    </div>
  </div>
</section>

<!-- MISIÓN / VISIÓN / VALORES -->
<section class="py-24">
  <div class="max-w-6xl mx-auto px-4 md:px-8">
    <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
      {#each [
        {
          title: 'Misión',
          icon: '<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z"/>',
          text: 'Facilitar el acceso al crédito con una asesoría transparente, honesta y efectiva, colocando siempre los intereses del cliente al centro de cada decisión.',
        },
        {
          title: 'Visión',
          icon: '<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"/><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M2.458 12C3.732 7.943 7.523 5 12 5c4.478 0 8.268 2.943 9.542 7-1.274 4.057-5.064 7-9.542 7-4.477 0-8.268-2.943-9.542-7z"/>',
          text: 'Ser el despacho jurídico líder en gestión crediticia del Estado de México, reconocido por su velocidad, transparencia y resultados comprobados.',
        },
        {
          title: 'Valores',
          icon: '<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4.318 6.318a4.5 4.5 0 000 6.364L12 20.364l7.682-7.682a4.5 4.5 0 00-6.364-6.364L12 7.636l-1.318-1.318a4.5 4.5 0 00-6.364 0z"/>',
          text: 'Integridad, transparencia, excelencia, eficiencia y compromiso genuino con cada cliente que confía en nosotros su proyecto de vida.',
        },
      ] as item}
        <div class="glass-card p-8 rounded-2xl">
          <div class="w-12 h-12 rounded-xl flex items-center justify-center mb-6" style="background: rgba(0,174,239,0.1);">
            <svg class="w-6 h-6" style="color:var(--cyan);" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              {@html item.icon}
            </svg>
          </div>
          <h3 class="font-heading font-bold text-white text-2xl mb-4">{item.title}</h3>
          <p class="text-sm leading-relaxed" style="color: var(--text-muted);">{item.text}</p>
        </div>
      {/each}
    </div>
  </div>
</section>

<!-- EQUIPO -->
<section class="py-20 relative" style="background: rgba(8,15,26,0.5); border-top: 1px solid rgba(0,174,239,0.1); border-bottom: 1px solid rgba(0,174,239,0.1);">
  <div class="max-w-6xl mx-auto px-4 md:px-8">
    <div class="text-center mb-16">
      <span class="section-badge mb-6">Equipo</span>
      <h2 class="font-heading text-3xl md:text-5xl font-bold text-white mt-4">
        Expertos que <span class="gradient-text">te respaldan</span>
      </h2>
    </div>

    <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
      {#each [
        { name: 'Lic. Carlos La Fontaine', role: 'Director General', spec: 'Derecho Inmobiliario · 15+ años' },
        { name: 'Lic. Andrea Morales', role: 'Directora Financiera', spec: 'Gestión de Créditos · Banca Privada' },
        { name: 'Lic. Roberto Salinas', role: 'Asesor Senior', spec: 'Infonavit · Hipotecas · PyME' },
      ] as member}
        <div class="text-center group">
          <div
            class="relative mx-auto w-36 h-36 rounded-full overflow-hidden mb-6 transition-all duration-400 group-hover:scale-105"
            style="border: 2px solid rgba(0,174,239,0.28); box-shadow: 0 0 30px rgba(0,174,239,0.1);"
          >
            <img src="/images/team.png" alt={member.name} class="w-full h-full object-cover" />
          </div>
          <h3 class="font-heading font-bold text-white text-lg">{member.name}</h3>
          <p class="text-sm font-semibold mt-1" style="color: var(--cyan);">{member.role}</p>
          <p class="text-xs mt-2" style="color: var(--text-muted);">{member.spec}</p>
        </div>
      {/each}
    </div>
  </div>
</section>

<!-- CTA -->
<section class="py-24 text-center">
  <div class="max-w-2xl mx-auto px-4">
    <h2 class="font-heading text-3xl md:text-5xl font-bold text-white mb-6">
      Cuéntanos tu <span class="gradient-text">caso</span>
    </h2>
    <p class="mb-10" style="color: var(--text-muted);">
      Agenda una consulta gratuita y con gusto te orientamos sobre la mejor opción para ti.
    </p>
    <a href="/contacto" class="btn-gold text-base">Contactar al equipo</a>
  </div>
</section>
