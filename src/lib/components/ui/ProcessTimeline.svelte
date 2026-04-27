<script>
  const steps = [
    {
      number: '01',
      time: '1 día',
      title: 'Pre-autorización',
      description: 'En tan solo 24 horas evaluamos tu perfil crediticio y te entregamos una pre-autorización bancaria sin compromisos.',
      icon: '<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"/>',
    },
    {
      number: '02',
      time: '4 días',
      title: 'Autorización (Asalariado)',
      description: 'Para trabajadores con nómina bancaria, logramos la autorización formal del crédito en solo 4 días hábiles.',
      icon: '<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z"/>',
    },
    {
      number: '03',
      time: '6 días',
      title: 'Autorización (Independiente)',
      description: 'Para trabajadores independientes o empresarios, gestionamos la autorización en un plazo de 6 días hábiles.',
      icon: '<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 13.255A23.931 23.931 0 0112 15c-3.183 0-6.22-.62-9-1.745M16 6V4a2 2 0 00-2-2h-4a2 2 0 00-2 2v2m4 6h.01M5 20h14a2 2 0 002-2V8a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"/>',
    },
    {
      number: '04',
      time: '30 días',
      title: 'Firma de Escrituras',
      description: 'Coordinamos todo el proceso notarial y de firma de escrituras en un máximo de 30 días hábiles desde la autorización.',
      icon: '<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z"/>',
    },
  ];
</script>

<section id="proceso" class="py-20 relative">
  <div class="max-w-6xl mx-auto px-4 md:px-8">

    <!-- Header -->
    <div class="text-center mb-16">
      <span class="section-badge mb-6">Nuestro Proceso</span>
      <h2 class="font-heading text-3xl md:text-5xl font-bold text-white mt-4 mb-4">
        De la solicitud al <span class="gradient-text">hogar propio</span>
      </h2>
      <p class="max-w-xl mx-auto" style="color: var(--text-muted);">
        Tiempos de respuesta reales y verificables. Sin promesas vacías.
      </p>
    </div>

    <!-- Timeline -->
    <div class="relative">

      <!-- Connector line (desktop) -->
      <div
        class="hidden lg:block absolute top-[3.5rem] left-0 right-0 h-[2px]"
        style="background: linear-gradient(90deg, transparent 0%, var(--blue) 10%, var(--cyan) 50%, var(--blue) 90%, transparent 100%); margin: 0 calc(100%/8);"
      ></div>

      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-8 lg:gap-6">
        {#each steps as step, i}
          <div class="flex flex-col items-center text-center relative group">

            <!-- Time badge at top (desktop only) -->
            <div
              class="hidden lg:block text-xs font-bold mb-4 px-3 py-1 rounded-full"
              style="color: var(--cyan); border: 1px solid rgba(0,174,239,0.28); background: rgba(0,174,239,0.06);"
            >
              {step.time}
            </div>

            <!-- Step circle -->
            <div
              class="w-24 h-24 rounded-full flex flex-col items-center justify-center mb-6 relative z-10 transition-all duration-400 group-hover:scale-110"
              style="background: linear-gradient(135deg, var(--surface) 0%, var(--surface-light) 100%);
                     border: 2px solid rgba(0,174,239,0.4);
                     box-shadow: 0 0 30px rgba(0,174,239,0.1);"
            >
              <span class="font-heading font-bold text-xs mb-1" style="color: var(--blue);">{step.number}</span>
              <svg class="w-7 h-7" style="color: var(--cyan);" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                {@html step.icon}
              </svg>
            </div>

            <!-- Mobile time badge -->
            <div
              class="lg:hidden text-xs font-bold mb-3 px-3 py-1 rounded-full"
              style="color: var(--cyan); border: 1px solid rgba(0,174,239,0.28); background: rgba(0,174,239,0.06);"
            >
              {step.time}
            </div>

            <h3 class="font-heading font-bold text-white text-lg mb-2 leading-snug">{step.title}</h3>
            <p class="text-sm leading-relaxed" style="color: var(--text-muted);">{step.description}</p>
          </div>
        {/each}
      </div>
    </div>

  </div>
</section>
