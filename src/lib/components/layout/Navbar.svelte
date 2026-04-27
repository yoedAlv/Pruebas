<script>
  import { page } from '$app/stores';

  let menuOpen = $state(false);
  let scrolled = $state(false);

  const navLinks = [
    { href: '/',          label: 'Inicio' },
    { href: '/nosotros',  label: 'Quiénes Somos' },
    { href: '/servicios', label: 'Servicios' },
    { href: '/creditos',  label: 'Créditos' },
    { href: '/fianzas',   label: 'Fianzas' },
    { href: '/contacto',  label: 'Contacto' },
  ];

  $effect(() => {
    const onScroll = () => { scrolled = window.scrollY > 30; };
    window.addEventListener('scroll', onScroll);
    return () => window.removeEventListener('scroll', onScroll);
  });

  function isActive(href) {
    if (href === '/') return $page.url.pathname === '/';
    return $page.url.pathname.startsWith(href);
  }
</script>

<header
  class="fixed top-0 left-0 right-0 z-50 transition-all duration-500"
  style="
    background: {scrolled ? 'rgba(27,40,56,0.97)' : 'rgba(27,40,56,0.5)'};
    backdrop-filter: blur(20px);
    -webkit-backdrop-filter: blur(20px);
    border-bottom: 1px solid {scrolled ? 'rgba(0,174,239,0.2)' : 'rgba(0,174,239,0.08)'};
    box-shadow: {scrolled ? '0 4px 40px rgba(0,0,0,0.5)' : 'none'};
  "
>
  <div class="max-w-7xl mx-auto flex items-center justify-between px-4 md:px-8 py-3 gap-6">

    <!-- LOGO -->
    <a href="/" class="flex items-center gap-3 shrink-0">
      <img
        src="/images/Logo-png.png"
        class="h-10 md:h-12 w-auto object-contain"
        alt="La Fontaine Corporativo"
        style="filter: drop-shadow(0 2px 8px rgba(0,174,239,0.3));"
      />
      <div class="leading-tight hidden sm:block">
        <span
          class="block font-heading text-white font-black text-base leading-none uppercase tracking-wide"
        >La Fontaine</span>
        <span
          class="block text-[10px] font-heading font-bold uppercase tracking-[0.28em] mt-0.5"
          style="color: var(--cyan);"
        >Corporativo</span>
      </div>
    </a>

    <!-- NAV DESKTOP -->
    <nav class="hidden lg:flex items-center gap-7 text-xs font-heading font-bold text-white/65 uppercase tracking-widest">
      {#each navLinks as link}
        <a
          href={link.href}
          class="relative py-1.5 transition-all duration-200 hover:text-white"
          style={isActive(link.href) ? 'color: var(--cyan);' : ''}
        >
          {link.label}
          {#if isActive(link.href)}
            <span
              class="absolute -bottom-0.5 left-0 right-0 h-[2px] rounded-full"
              style="background: linear-gradient(90deg, var(--cyan), var(--blue));"
            ></span>
          {/if}
        </a>
      {/each}
    </nav>

    <!-- CTA DESKTOP -->
    <a
      href="/contacto"
      class="hidden lg:inline-flex btn-gold"
      style="padding: 0.55rem 1.4rem; font-size: 0.75rem;"
    >
      Consulta Gratuita
    </a>

    <!-- MOBILE MENU BUTTON -->
    <button
      class="p-2 rounded-lg lg:hidden transition-colors"
      style="color: var(--cyan);"
      onclick={() => menuOpen = !menuOpen}
      aria-label="Menú"
    >
      {#if menuOpen}
        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
        </svg>
      {:else}
        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-width="2" d="M5 7h14M5 12h14M5 17h14" />
        </svg>
      {/if}
    </button>
  </div>

  <!-- NAV MOBILE -->
  {#if menuOpen}
    <nav
      class="lg:hidden px-4 py-5 space-y-1"
      style="background: rgba(20,32,46,0.98); border-top: 1px solid rgba(0,174,239,0.12);"
    >
      {#each navLinks as link}
        <a
          href={link.href}
          class="flex items-center gap-3 px-4 py-3 rounded-lg text-sm font-heading font-bold uppercase tracking-wider transition-all"
          style="color: {isActive(link.href) ? 'var(--cyan)' : 'rgba(232,237,244,0.75)'};
                 background: {isActive(link.href) ? 'rgba(0,174,239,0.08)' : 'transparent'};"
          onclick={() => menuOpen = false}
        >
          {link.label}
        </a>
      {/each}
      <div class="pt-4">
        <a
          href="/contacto"
          class="btn-gold w-full justify-center"
          onclick={() => menuOpen = false}
        >Consulta Gratuita</a>
      </div>
    </nav>
  {/if}
</header>

<div class="h-16 md:h-20"></div>
