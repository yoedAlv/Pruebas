<footer
  class="relative text-white overflow-hidden"
  style="background: linear-gradient(180deg, #1e2f42 0%, #111d2b 100%);
         border-top: 1px solid rgba(0,174,239,0.18);"
>
  <!-- Cyan top line -->
  <div class="gold-divider"></div>

  <!-- Background pattern -->
  <div
    class="absolute inset-0 opacity-[0.025] pointer-events-none"
    style="background-image: radial-gradient(circle, #00aeef 1px, transparent 0); background-size: 36px 36px;"
  ></div>

  <div class="relative z-10 max-w-7xl mx-auto px-4 md:px-8 py-16">
    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-12">

      <!-- Col 1: Brand -->
      <div class="lg:col-span-2">
        <div class="flex items-center gap-4 mb-6">
          <img
            src="/images/Logo-png.png"
            class="h-14 w-auto object-contain"
            alt="La Fontaine Corporativo"
            style="filter: drop-shadow(0 2px 12px rgba(0,174,239,0.35));"
          />
          <div>
            <span class="block font-heading text-white font-black text-xl uppercase tracking-wide">La Fontaine</span>
            <span class="block text-[11px] font-heading font-bold uppercase tracking-[0.3em] mt-0.5" style="color:var(--cyan);">Corporativo</span>
          </div>
        </div>
        <p class="text-sm leading-relaxed max-w-sm" style="color: var(--text-muted);">
          Somos un despacho jurídico especializado en la gestión y asesoría de créditos hipotecarios,
          bancarios y empresariales. Transformamos tus metas financieras en realidades concretas.
        </p>
        <!-- Social -->
        <div class="flex gap-4 mt-8">
          {#each [
            {
              href: 'https://www.facebook.com/lafontainecorporativo',
              label: 'Facebook',
              path: 'M22 12c0-5.52-4.48-10-10-10S2 6.48 2 12c0 4.99 3.66 9.13 8.44 9.88v-6.99H7.9V12h2.54V9.8c0-2.5 1.49-3.89 3.78-3.89 1.1 0 2.24.2 2.24.2v2.46h-1.26c-1.24 0-1.63.77-1.63 1.56V12h2.77l-.44 2.89h-2.33v6.99C18.34 21.13 22 16.99 22 12z',
            },
            {
              href: 'https://www.instagram.com/lafontainecorporativo',
              label: 'Instagram',
              path: 'M7 2C4.24 2 2 4.24 2 7v10c0 2.76 2.24 5 5 5h10c2.76 0 5-2.24 5-5V7c0-2.76-2.24-5-5-5H7zm10 2a3 3 0 013 3v10a3 3 0 01-3 3H7a3 3 0 01-3-3V7a3 3 0 013-3h10zm-5 3a5 5 0 100 10 5 5 0 000-10zm0 2a3 3 0 110 6 3 3 0 010-6zm4.5-.9a1.1 1.1 0 110 2.2 1.1 1.1 0 010-2.2z',
            },
            {
              href: 'https://www.linkedin.com/company/lafontainecorporativo',
              label: 'LinkedIn',
              path: 'M20.447 20.452h-3.554v-5.569c0-1.328-.027-3.037-1.852-3.037-1.853 0-2.136 1.445-2.136 2.939v5.667H9.351V9h3.414v1.561h.046c.477-.9 1.637-1.85 3.37-1.85 3.601 0 4.267 2.37 4.267 5.455v6.286zM5.337 7.433a2.062 2.062 0 01-2.063-2.065 2.064 2.064 0 112.063 2.065zm1.782 13.019H3.555V9h3.564v11.452zM22.225 0H1.771C.792 0 0 .774 0 1.729v20.542C0 23.227.792 24 1.771 24h20.451C23.2 24 24 23.227 24 22.271V1.729C24 .774 23.2 0 22.222 0h.003z',
            },
          ] as soc}
            <a
              href={soc.href}
              target="_blank"
              rel="noopener noreferrer"
              class="w-10 h-10 rounded-full flex items-center justify-center transition-all hover:scale-110"
              style="border: 1px solid rgba(0,174,239,0.25); color: var(--text-muted);"
              onmouseenter={e => { e.currentTarget.style.borderColor='rgba(0,174,239,0.6)'; e.currentTarget.style.color='var(--cyan)'; e.currentTarget.style.background='rgba(0,174,239,0.08)'; }}
              onmouseleave={e => { e.currentTarget.style.borderColor='rgba(0,174,239,0.25)'; e.currentTarget.style.color='var(--text-muted)'; e.currentTarget.style.background='transparent'; }}
              aria-label={soc.label}
            >
              <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
                <path d={soc.path}/>
              </svg>
            </a>
          {/each}
        </div>
      </div>

      <!-- Col 2: Navigation -->
      <div>
        <h3 class="font-heading font-black text-white mb-6 text-sm uppercase tracking-widest">Navegación</h3>
        <ul class="space-y-3">
          {#each [
            { href: '/', label: 'Inicio' },
            { href: '/nosotros', label: 'Quiénes Somos' },
            { href: '/servicios', label: 'Servicios Jurídicos' },
            { href: '/creditos', label: 'Gestión de Créditos' },
            { href: '/fianzas', label: 'Fianzas' },
            { href: '/contacto', label: 'Contacto' },
          ] as link}
            <li>
              <a
                href={link.href}
                class="text-sm transition-colors"
                style="color: var(--text-muted);"
                onmouseenter={e => e.target.style.color = 'var(--cyan)'}
                onmouseleave={e => e.target.style.color = 'var(--text-muted)'}
              >{link.label}</a>
            </li>
          {/each}
        </ul>
      </div>

      <!-- Col 3: Contact -->
      <div>
        <h3 class="font-heading font-black text-white mb-6 text-sm uppercase tracking-widest">Contacto</h3>
        <ul class="space-y-4 text-sm" style="color: var(--text-muted);">
          {#each [
            {
              icon: '<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/>',
              text: '729 162 0069',
            },
            {
              icon: '<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"/>',
              text: 'contacto@lafontainecorporativo.com',
            },
            {
              icon: '<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"/><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"/>',
              text: 'Av. Marie Curie 621, Residencial Los Científicos, 50075 Toluca de Lerdo, Mex.',
            },
          ] as info}
            <li class="flex gap-3">
              <svg class="w-4 h-4 mt-0.5 shrink-0" style="color:var(--cyan);" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                {@html info.icon}
              </svg>
              <span class="leading-relaxed">{info.text}</span>
            </li>
          {/each}
        </ul>
      </div>
    </div>

    <!-- Bottom -->
    <div class="mt-16 pt-8" style="border-top: 1px solid rgba(0,174,239,0.12);">
      <div class="flex flex-col md:flex-row items-center justify-between gap-4 text-xs" style="color: rgba(143,163,184,0.45);">
        <p>&copy; {new Date().getFullYear()} La Fontaine Corporativo. Todos los derechos reservados.</p>
        <p class="font-heading uppercase tracking-widest text-[10px]">Excelencia Jurídica</p>
      </div>
    </div>
  </div>
</footer>
